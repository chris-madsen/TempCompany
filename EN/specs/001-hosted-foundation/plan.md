# SDD technical plan: TempCompany hosted foundation

> **Key point first.** The technical plan explains the sequence of developing and verifying requirements, how to maintain backward compatibility and what blocks the release.
>
> **Language:** English · [Russian edition](../../../RU/specs/001-hosted-foundation/plan.md) · [Abbreviations](../../docs/ABBREVIATIONS.md). Test meaning and original limitations remain unchanged.


**Status:** design draft, not approved. **Sources:** Brokeree assignment (fictional scenario), [PRD-01](../../docs/prd/01-hosted-b2b.md), [PRD-02](../../docs/prd/02-production-readiness.md). **Specification:** [TC-001—TC-032](spec.md). **Date:** 2026-12-01.

## Detailed design

- [IR-001: incident and acceptance fault tests](../../docs/architecture/01-incident-remediation.md)
- [DDD and DFD](../../docs/architecture/02-ddd-and-dfd.md)
- [Two self-hosted OSS / Hybrid AWS diagrams](../../docs/architecture/03-variants-selfhosted-hybrid.md)
- [AWS Organization, VPN, Terraform/Terragrunt](../../docs/architecture/04-aws-accounts-and-terraform.md)
- [Cost model, FinOps and Spot](../../docs/finops/2026-12-cost-model.md)

## 1. Goal and design principle

Prepare the first hosted B2B pilot in ~6 months on a budget of "several thousand dollars/month" and without an actual operational readiness track record. Main focus: reliable event acknowledgement, limiting blast radius, cost control, safe data, reproducible updates and verifiable recovery.

**Principle:** do not rewrite all TempCore into microservices. First confirm technical feasibility of extracting ingestion and background processing into separate processes while preserving client contracts. Without .NET code changes, a load balancer, standby VM and queue alone do not eliminate coupling between ingestion, dashboard and LLM.

## 2. Known facts and unknowns

**Facts:** .NET TempCore as Windows Service; TeamCity + Jira; manual updates via RDP; MySQL 8.0 ~300 GB, single Windows VM, nightly dump on same machine; Dev/QA copies of sensitive customer data; secrets in plaintext config; no metrics or alerts; 2 teams of 5 developers, 3 QA, PO and 2 sysadmins. An incident during morning sync resulted in both TempCore instances hanging. 1 million events/hour at peak is stated for the 100,000-user horizon.

**Unknowns:** actual share of concurrently active agents, p95 batch size, client retry specifics, SQL profile, retention, data-protection requirements, expected AI report completion times, Windows-only dependencies, on-call schedule, whether LLM is included in budget. See [QUESTIONS](../../docs/QUESTIONS.md).

## 3. Architectural boundaries and main flows

~~~mermaid
flowchart TD
  A["Desktop agents"] -->|HTTPS| LB["Load balancer and entry point"]
  U["Web dashboard user"] -->|HTTPS| LB
  LB --> I["Event ingestion: tenant, size and access validation"]
  LB --> W["Web API / TempCore: reads and dashboard"]
  I -->|acknowledgement after durable write| Q[("Durable queue")]
  Q --> C["Idempotent consumers with bounded concurrency"]
  C --> DB[("MySQL: events and aggregates")]
  W --> DB
  DB --> AI["Background AI reports and quotas"]
  AI --> L["External LLM API"]
  AI --> DB
  DB -.-> B[("Independent backups / log")]
  I -.-> O["Logs / metrics / alerts"]
  C -.-> O
  W -.-> O
  AI -.-> O
~~~

### Write path

1. Server determines tenant based on verified agent identity and checks payload/limits; does not trust tenant_id from body.
2. Successful response to client is sent **after** durable write to queue (not after all SQL writes finish). Client retry and local buffering contract must be verified.
3. Consumer transactionally saves events to MySQL with unique tenant/agent/event keys, acknowledges queue message after commit. Redelivery is safe.
4. When MySQL fails, messages remain in queue; consumers slow down. When queue capacity is exhausted, ingestion returns an error and operator receives an alert.

### Read path

Web API validates tenant + user access; obtains aggregates separately from heavy raw event writes if measurement indicates a need. Cannot promise web is always available when MySQL fails: without read replica/cache it may enter limited mode. **Workload isolation** reduces blast radius but does not make the DB irrelevant.

### AI path

AI jobs produce reports outside critical ingestion path, apply concurrency limits, budgets, timeouts and retries with backoff. Only data permitted by privacy policy is sent to LLM; temporary provider unavailability does not block ingestion.

## 4. Incident analysis and corrective actions

**Observations:** sync burst after weekend; connection exhaustion; two TempCore instances hanging; ingestion, dashboard and AI outage; 40 minutes of RDP investigation; cause established later.

**Not proven:** whether MySQL max_connections or .NET client pool was exhausted; long transactions, lock contention, slow queries, connection leaks or uncontrolled retries are possible. Therefore "raise max_connections" is not a proven fix.

**Working hypothesis:** incoming load directly competes for SQL connections with web and jobs, and absence of backpressure lets one overloaded path occupy resources of the whole process.

**Before changes:** capture baseline active/idle/waiting connections, .NET thread pool and latency, slow queries, lock waits, SQL transactions, retry frequency and burst. Reproduce on anonymized test data.

**Remediation:** bounded consumers, connections with timeout, tenant fairness, circuit breaker/limits, independent ingestion/web/AI processes, saturation monitoring and runbook. Infinite retries prohibited; poison message goes to DLQ for analysis. Any retry policy must account for preservation of acknowledged events.

**Verification ([TC-006](spec.md#tc-006), [TC-012](spec.md#tc-012), [TC-015](spec.md#tc-015), [TC-017](spec.md#tc-017)):** simulate Monday burst and MySQL downtime for 15–20 minutes. With available queue, acknowledged batches are retained; after recovery no duplicates, backlog drains at bounded rate. When queue unavailable — refusal without 2xx. These tests do not prove zero-loss for regional DR.

## 5. Two options of original assignment: A paid (A1/A2), B full OSS

**Canonical employer PDF labels:** **A — paid services permitted** (two implementations: **A1** OSS runtime on self-hosted VMs **with paid external support/backup/edge/LLM**, **A2** Hybrid AWS managed). **B — Open Source only** on unmanaged own/rented VM without paid licenses or consumed managed services; B requires **own OSS LLM inference instead of external LLM API**, OpenTofu/OSS CI/IdP/WAF. If "whole product OSS" is interpreted differently, TempCore source and license must be separately agreed with owner. **No letter inversion.**

| Solution | A1: paid Self-hosted OSS | A2: paid Hybrid AWS (choice) | B: strict OSS |
| --- | --- | --- | --- |
| Runtime | Linux VM/systemd after .NET PoC, paid DBA/on-call/backup contract | Windows EC2 ASG 2 AZ as first permissible step, only from S3 | Linux VM/systemd after PoC; **no paid OS/runtime** |
| Incoming traffic | HAProxy OSS + optional paid WAF/edge | ALB / WAF and private EC2 | HAProxy + OSS WAF/firewall, self-operated |
| Queue | RabbitMQ quorum + DLQ, external expert support | SQS Standard + DLQ, at-least-once | RabbitMQ quorum + DLQ self-operated |
| DB | MySQL Community + binlogs/PITR, paid DBA/SRE contract | RDS MySQL Multi-AZ (standby is not read replica) | MySQL Community + binlogs/PITR, self-managed HA |
| Redis | Redis OSS 8 AGPLv3, primary/replica/Sentinel | ElastiCache Redis OSS with Multi-AZ Prod, Staging single-node | Redis OSS 8 under AGPLv3, self-managed Sentinel |
| CI/CD | Terraform/Terragrunt or OSS tooling; commercial CI permitted | GitHub Actions OIDC/STS + Environments, immutable artifact→stage/prod via SSM/AMI | **OpenTofu + OSS Terragrunt/Ansible, Forgejo/Jenkins**, not hosted CI/BUSL Terraform |
| Identity/VPN | OSS or paid managed identity/monitoring (if selected) | Entra ID SAML AWS Client VPN for staging engineers; Site-to-Site optional | OSS IdP/WireGuard and own permissions |
| AI reports | External paid LLM API, quotas and privacy review | External paid LLM API, quotas, Spot after retry PoC | **Self-hosted OSS LLM serving**, separately verify model/driver licenses and inference cost |
| Deploy/schema | Expand/Migrate/Switch/Contract, N−1/N backwards compatibility | Same, Prod GHA OIDC approval | Same via OSS CI, manual break-glass procedures |
| Observability | OTel/Prometheus/Grafana + optional paid SaaS/on-call | CloudWatch/OTel/GuardDuty, Golden Signals/SLO | OTel/Prometheus/Grafana/Loki+Alertmanager, all on own VMs |
| Risk | Paid SLA does not eliminate code failures/HA risk | Managed services do not fix SQL overload or PII | High self-managed burden, Linux/AI/gpu P0 |

**Stages:** **S0** existing Windows VMs at TempCompany, boxed-product incident occurred **on customer server**, **S1** A1 contract+PoC / A2 AWS bootstrap+OIDC / B licenses+Linux+LLM PoC, **S2** A1/B VM staging and A2 AWS staging, **S3** selected production HA pilot, **S4–S5** B2C beta/load growth by gates. For B target state cannot include third-party managed LLM, SaaS CI, Windows or BUSL Terraform. Redis in A1/A2/B is cache/quotas, not durable event log.

**A2 recommendation:** for first hosted B2B S3, managed RDS/SQS/ElastiCache reduce infrastructure operations with small team, but illustrative S3 estimate ≈$3.93k with 25% reserve **before WAF/security/LLM**, so choice requires actual budget approval. A1 is alternative paid route with support contract, B is honest OSS alternative if OSS AI inference, staff and licenses proven.

**B monetization model (business hypothesis, not PDF fact):** paid 8×5/24×7 support contracts, implementation/migration, training, integrations, B2C freemium **on own OSS servers**; revenue is not profit and does not make paid managed runtime an acceptable B component. Detailed economics in [ARCH-OPTIONS](../../docs/architecture/13-paid-options-and-oss-economics.md).

**Detailed technical documents:** [A1/A2/B and revenue](../../docs/architecture/13-paid-options-and-oss-economics.md), [stage-aware architecture](../../docs/architecture/11-stage-aware-architecture.md), [CI/DB migrations](../../docs/architecture/09-github-actions-and-db-migrations.md), [Redis/cache failure](../../docs/architecture/10-redis-role-and-failure.md), [Client/GenAI observability](../../docs/architecture/12-client-and-ai-observability.md).

## 6. Preliminary economics and selection criterion

Original budget is "several thousand dollars per month", no exact figure. **~$4,000/month hypothesis** is used only as guidance, not spending authorization.

- **A1:** actual VM/offsite backup quotes + paid support SLA/DBA + edge/monitoring + external LLM, minus double-counted labor considering 8×5/24×7.
- **A2:** AWS EC2 Windows, RDS Multi-AZ, SQS/DLQ, ElastiCache, ALB/WAF, Security/Log Archive, optional Client VPN and external LLM. Illustrative S3 total ~$3,145/month without reserve, ~$3,932 with reserve — **not a confirmed price**.
- **B:** same classes of own VM/disks/traffic/HA plus own DBA/SRE/on-call, OSS CI/OpenTofu/WAF/IdP and **CPU/GPU cost of local AI inference**; previous OSS VM TCO **$2,840–12,060/month excludes inference**. Do not consider B cheap without benchmark.
- **B monetization:** separately support revenue/month, one-off implementation fees, B2C subscriptions and support expenses, OSS obligations; **do not deduct projected revenue from infrastructure cost before confirmed sales**.

**Acceptance condition:** VM/RDS/DB connections/Redis sizes and AI worker quota are selected using measured batches/s, events/s, concurrency, LLM costs, hot retention, actual RPO/RTO, not "100k users". If budgets do not match, reduce pilot scope or agree new economics, do not secretly disable HA/security.

## 7. Permissions, operations and safe releases

- **Code owner .NET:** business correctness, authorization, idempotency, SQL/contracts, code review.
- **DevOps/platform owner:** CI/CD, IaC, environments, alerting, access, emergency documentation, infrastructure incidents.
- **Sysadmins:** VMs, patches, host network, infrastructure backups; product incidents are not dumped onto two administrators.
- **QA:** load, recovery, compatibility and isolation scenarios.
- **Release owner (appoint):** rollout permission in agreed off-peak window; pipeline executes and records.
- **On-call (appoint):** product team owns application, platform owner — queue/DB/cloud, sysadmins — hosts. Cannot promise 24×7 without rota and compensation.
- **DB schema:** backend lead + platform owner, mandatory N−1/N backward compatibility via EXPAND/MIGRATE/SWITCH/CONTRACT, destructive contract separately; code rollback without SQL downgrade.

Non-sensitive test fixtures instead of non-anonymized dumps; secrets via controlled store; tokens and passwords must not appear in CI logs/artifacts. Any direct production access via break-glass follows auditable procedure.

## 8. Migration without business downtime

1. **Weeks 1–2: stop risk growth.** Remove actual non-anonymized dumps from Dev/QA, rotate keys, perform independent backup/restore test, connect DB/.NET baseline and reproduce saturation. Appoint incident owner.
2. **Weeks 3–8: release control.** IaC, uniform environments, automated GitHub Actions OIDC rollout for AWS staging/prod, N−1/N schema migrations, health probes/rollback, monitoring and access; begin compatible ingestion-extraction PoC without abandoning boxed product.
3. **Months 3–6: limited hosted pilot.** Launch separate ingress/queue/consumers, restricted tenant access, fault injection, load and recovery test, LLM budget validation, gradual customer onboarding. Switch outside critical working hours; do not migrate 200 companies at once.

## 9. Fragility and stop conditions

- **Q-02/Q-09:** TempCore may be difficult to split; diagram is conceptual, not "just deploy a container".
- **Q-06:** 1 million events/hour ≈278 events/s averaged over hour, but HTTP RPS depends on active agent count and batch size; 100,000/30 ≈3,333 RPS at full concurrent activity. Burst may be higher.
- **Q-07/Q-08:** global ordering, retention, residency, privacy not approved.
- **Q-10/Q-13:** RTO/RPO and zero loss of acknowledged events during DR are not equivalent. Messages deleted from queue after SQL commit cannot be recovered from outdated DB copy without separate archive.
- **Q-11:** A Linux migration depends on PoC.
- **Q-12:** on-call cannot be declared responsible without assigning actual owners.

## 10. Link to specification and implementation

| Area | Acceptance IDs | Planned verification |
| --- | --- | --- |
| Access and data | [TC-001](spec.md#tc-001), [TC-004](spec.md#tc-004), [TC-007](spec.md#tc-007), [TC-014](spec.md#tc-014) | Multi-tenant API/security e2e; no non-prod leak |
| Ingestion / queue / failures | [TC-002](spec.md#tc-002), [TC-003](spec.md#tc-003), [TC-006](spec.md#tc-006), [TC-017](spec.md#tc-017) | Integration + repeated events + MySQL downtime |
| Web / AI | [TC-004](spec.md#tc-004), [TC-005](spec.md#tc-005) | Fault injection LLM; latency isolation |
| Pilot / compatibility | [TC-008](spec.md#tc-008), [TC-009](spec.md#tc-009) | Feature gate + on-prem regression |
| CI/CD and security | [TC-010](spec.md#tc-010), [TC-011](spec.md#tc-011) | Deployment drill + drift/secret scan |
| Operations | [TC-012](spec.md#tc-012), [TC-013](spec.md#tc-013), [TC-015](spec.md#tc-015), [TC-016](spec.md#tc-016) | Alert routing, restore drill, incident drill, cost report |

**Architect's example decisions are proposed but not owner-approved. Absence of approvals is not PASS. No infrastructure is deployed.**


## Appendix — Client / GenAI Observability design

[OBS-CLIENT-001](../../docs/architecture/12-client-and-ai-observability.md) adds an independent flow of client technical diagnostics (not business Activity Ledger), W3C/OTel tracing through SQS→SQL, server-side GenAI tokens/model/cost/errors and new checks [TC-029](spec.md#tc-029)—[TC-032](spec.md#tc-032). No cloud endpoint in S0/S1; S2 synthetic Staging; S3 B2B pilot-only; S4 cohort evaluation; S5 sampling/cost scaling. **Fail-open diagnostics**, privacy redaction and absence of raw prompts in traces are mandatory for approval.


**Review clarification [TC-035](spec.md#tc-035)/036:** S0 RCA with uncertainty, do not block S1 because of lost customer logs; mandatory S1 self-service TeamCity Dev/QA/Demo deploy and rollback on current Windows VMs, scoped RBAC, smoke, lead time. S2 fault gate — ACK IDs, drain, alert, then S3. A2 Staging ALB and DB subnet group in two AZs, app/RDS single-instance. [Legacy pipeline](../../docs/architecture/14-legacy-windows-delivery.md).
