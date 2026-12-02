# WAFR-001. AWS Well-Architected gap review — 6 pillars

> **Key point first.** The six AWS Well-Architected pillars help check design completeness, but the document is not confirmation of actual cloud operations or official review.
>
> **Language:** English · [Russian edition](../../../RU/docs/architecture/07-aws-well-architected-review.md) · [Abbreviations](../ABBREVIATIONS.md). All figures, hypotheses and limitations below retain their original status.


> **Update after independent design reviews on 01.12.2026:** topology depends on stage. Source of truth about AWS/on-prem resources is [stage architecture](11-stage-aware-architecture.md). **S0** existing Windows VMs, **S1** IAM/GHA/landing zone without runtime, **S2** Staging (2 AZ network, app/RDS Single-AZ) with Entra SAML Client VPN directly into staging VPC and single-node Redis, **S3** Prod AWS 2AZ + RDS/Redis HA and limited B2B cohort, **S4–S5** B2C and measured scaling. **TGW/Network account/Site-to-Site are optional** if routing between several VPCs/office servers is not needed. Infrastructure controls are PLANNED, not VERIFIED.


**Date:** 2026-12-01. **Status:** **DESIGN REVIEW / formal AWS Well-Architected Review NOT PASSED**. Separate recent AWS skill-based pass: [finding log](../reviews/2026-12-01-aws-well-architected-design-pass.md), BMAD — [findings](../reviews/2026-12-01-bmad-infrastructure-checklist-pass.md). This is an expert gap analysis of the architectural proposal based on [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/userguide/waf.html), not an examination of an actually running AWS workload. Account topology and control examples — [AWS Multi-Account](04-aws-accounts-and-terraform.md).

**Scale:** HRI (High Risk Issue) / MRI (Medium Risk Issue) — preliminary classification by nature of risk, not official AWS WA Tool label. For official review create workload in AWS Well-Architected Tool, answer questions, save milestone and improvement plan.

## 1. Six-pillar matrix

| Pillar | What TempCompany specifically requires | Solution and artifact | Current gaps |
| --- | --- | --- | --- |
| **Operational Excellence** | Who deploys, who receives nighttime alert, how to act during MySQL saturation | [Runbook](01-incident-remediation.md), [Observability](05-observability-autoscaling.md), CI/CD + Terragrunt | **HRI:** currently no on-call, automated deployment, centralized metrics/logs, rehearsal |
| **Security** | Employee activity data and LLM key, tenant isolation, trusted origin and IAM | [Security/Cloudflare/DevSecOps](06-security-devsecops.md), multi-account, SSO/SCP/GuardDuty, WAF | **HRI:** customer dumps in Dev/QA, secrets in appsettings, privacy/tenant model unverified |
| **Reliability** | Failure of one TempCore/MySQL does not shut down all tenants; verifiable restore/DR | Ingest→queue→consumers, RDS Multi-AZ, 2 AZ app, SQS DLQ, [incident](01-incident-remediation.md) | **HRI:** current single-VM DB and backup on same VM, no tests, zero-loss after DB restore not guaranteed |
| **Performance Efficiency** | Load with 100k active users, batch burst, RPS vs events/s, LLM concurrency | [Capacity model](00-capacity-and-system-design-checklist.md), [Scaling](05-observability-autoscaling.md) | **HRI/MRI:** concurrency, batch size, SQL throughput, Windows warmup not measured |
| **Cost Optimization** | Several thousand $/month with growing data and evening LLM | [FinOps model](../finops/2026-12-cost-model.md), budgets/tags, idle staging, retention, rightsizing | **MRI/HRI at launch:** model conditional, excludes Cloudflare/WAF/some security and actual LLM, 100k not estimated |
| **Sustainability** | Do not keep unnecessary capacity 24×7, do not move excessive data unnecessarily | Scheduled staging shutdown, correct sizing, data retention, autoscaling, Spot for retry-safe tasks | **MRI:** no measurements of EC2 utilization, data growth and stale archives |

**Conclusion:** current architecture does **not yet meet "verified" criteria** for any pillar because there is no deployed workload or test reports. Selected solutions may reduce risk after implementation.

## 2. Scope and architecture evaluated as workload

```mermaid
flowchart LR
  AG["Desktop agents / users"] --> E["Edge: Cloudflare WAF or AWS WAF"]
  E --> ALB["Prod account: ALB / TLS"]
  ALB --> ING["Private Ingestion Windows EC2 ASG, 2 AZ"]
  ING --> Q[("SQS + DLQ")]
  Q --> C["Idempotent consumers"]
  C --> DB[("RDS MySQL Multi-AZ")]
  ALB --> WEB["Private Web EC2 ASG, 2 AZ"]
  WEB --> DB
  C --> AI["Async AI job queue / workers"]
  AI --> LLM["External LLM API"]
  DC["On-prem Dev/QA/Test"] -->|"VPN → Stage ONLY"| ST["Staging AWS account"]
  SEC["Security / Log Archive accounts"] -.-> ING
  SEC -.-> DB
```

**Risk boundaries:** Cloudflare is a separate external dependency; internet-facing ALB origin must be protected against bypass. VPN/on-prem test must not give access to prod. Application cannot be considered resilient solely because of RDS HA if SQL and .NET remain mutually blocking.

## 3. Operational Excellence

**Short-term P0:** GitHub Actions immutable artifact + OIDC IAM roles, Entra SAML Client VPN only to staging, IaC pull-request review, staging acceptance, rollback code, DB migrations Expand/Migrate/Switch/Contract with N−1/N compatibility and separate contract approval, incident owner, on-call rota, metric-based alerts, postmortem and runbooks. **Mandatory:** alert actually reaches assigned person and is verified in drill. For production — non-peak release window and canary/rolling without active RDP.

**Review evidence:** ingestion/DB dashboard, deploy record with commit/artifact SHA, incident drill timeline, assigned owners, rollback execution. **Unacceptable status:** "configured CloudWatch" without working notification.

## 4. Security

**P0:** remove dumps and secrets, IAM Identity Center/MFA, prohibit prod direct RDP/SSH, SCP guardrails, CloudTrail org trail in Log Archive, GuardDuty delegated admin and Security Hub findings; AWS Config/Access Analyzer as budget permits. Verify TLS, Data Protection, tenant auth, outbound LLM redaction/privacy, SAST/DAST/SCA/IaC policy gates.

**WAF choice:** either Cloudflare proxied DNS/Managed Rules + origin lock down, or AWS WAF Web ACL on ALB; both allow defense-in-depth, but do **not** make dual purchase mandatory. Selected option passes origin-bypass and false-positive testing, including desktop agent API. See [security](06-security-devsecops.md).

**Review evidence:** IAM policy tests, actual CloudTrail delivery, synthetic GuardDuty finding, CF origin bypass denied, negative cross-tenant API tests, SBOM, ZAP staging report and absence of real dumps/keys.

## 5. Reliability

**P0:** API 202 only after durability, idempotency, SQS backlog, DLQ and poison messages, maximum consumer connection budgets, RDS Multi-AZ + PITR, S3/backup independence, AZ separation and capacity N-1 during working hours. **P1:** automatic recovery, stricter RPO if corresponding business requirement exists.

**Nuance:** RDS Multi-AZ standby is not read replica. Failover does not mean absence of latency spikes and does not resolve "MySQL connections exhausted". DB loss, restore from old PITR and messages already deleted from SQS violate zero-loss promise — zero RPO requires separate durable event archive/replay.

**Review evidence:** MySQL shutdown 15–20 min, AZ outage simulation, full worker evacuation, duplicate replay, restore in another environment with actual RTO/RPO and data verification.

## 6. Performance Efficiency

**P0:** separately events/s, RPS, batch/event, active agents, payload size, SQL throughput and p95 ack latency. For 1 million events/h, honest EC2/RDS choice is impossible without required data.

**Scale:** ingestion/web on RequestCountPerTarget/measured batches/s per target with CPU/memory guardrails, consumers on SQS backlog per worker and DB headroom; LLM on provider quota, queue and deadline; DatabaseConnections/SQL locks are alert/consumer limit, not a reason to endlessly add EC2.

**Review evidence:** 1 million events/hour baseline, burst up to 2k/10k batches/s *as stress*, N-1 capacity test, ASG boot/warmup, SQL index profiling, verified max concurrency.

## 7. Cost Optimization

**P0:** Cost Allocation Tags, budget + forecast/anomalies, max-ASG limit, LLM cost/tenant, payload/retention, stable baseline On-Demand; Spot only for additional idempotent jobs. Before launch, clarify AWS quote for Windows EC2, RDS, EBS, NAT, TGW, WAF/Cloudflare, security detections, LLM and backoffice.

**Pilot estimate:** earlier $2,891/$3,614 did not include Redis and Client VPN; new S3 model ≈$3,145/month and ≈$3,932 with 25% reserve **without optional TGW/Site-to-Site**, before WAF/GuardDuty/LLM and quote. **Not full B2C price.** Security, WAF and LLM require additional scenario in FinOps. If over budget, change scope/retention/scale, do not silently lower security requirements.

## 8. Sustainability

- Configure horizontal scaling properly, rather than keep 100% of potential load continuously.
- Use scheduled off for non-prod in absence of overnight tests, and account for RDS/ALB/NAT fixed fees.
- Define data lifecycle and delete unnecessary personal data; reduce log volume and AI input tokens without losing investigability.
- Eliminate unused EC2/EBS/snapshots and repeated overprovision.
- Measure utilization, payload/tenant, storage/GiB per 1 million events, compute-hour per 1 million events.

## 9. Review conditions by stage

| When | What to verify | Exit gate |
| --- | --- | --- |
| W0–2 | Incident/security high risks and assumptions | Owners, safe test data, diagnostics present |
| Month 1–2 | Landing zone + IAM/SCP/CloudTrail + deploy + observability baseline | Network access restricted, logging, CI gates |
| Month 3–4 | Staging load/chaos, DAST, RDS backup/restore, SLO math | Confirmed P0 gaps remediated |
| Month 5–6 | Pilot readiness, cost and incident drills, Well-Architected Tool review | **No unexplained P0/HRI**, owner agrees remaining risks |
| Month 7–9 | B2C beta cohorts and quarterly architecture review | SLO and unit economics verified by measurements |
| Month 10–12 | B2C ramp and sustainability/cost re-review | Scale only by observed demand, new cost envelope approved |

**Do not present textual gap review as official AWS Well-Architected review.** Review tool milestone statuses: **NOT RUN**; security scanners, Terraform and cloud performance tests: **NOT RUN**.

**Official sources:** [six pillars](https://docs.aws.amazon.com/wellarchitected/latest/userguide/waf.html); [AWS Well-Architected Tool](https://docs.aws.amazon.com/wellarchitected/latest/userguide/tool.html); [AWS Security Reference Architecture](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/security-tooling.html).


**Updated Well-Architected assessment (2026-12-01):** Redis ElastiCache OSS in production must have Multi-AZ failover, staging may be Single-AZ with agreed risk; when cache fails bounded MySQL fallback prevents recurring connection saturation. Golden Signals for client paths + error budget burn alerts mandatory. Site-to-Site IPsec and Client VPN SAML Entra are different mechanisms. Pilot budget recalculated in [FinOps](../finops/2026-12-cost-model.md), historical all-options forecast ≈$4,099/month; new staged default S3 ≈$3,932/month with 25% reserve before WAF/LLM/security and without optional TGW/Site-to-Site. Budget **NOT approved**.


## 10. Cross-cutting risk: client observability and GenAI

[OBS-CLIENT-001](12-client-and-ai-observability.md) relates to several pillars:

- **Operational Excellence:** client sync health → safe request/queue/DB correlation, measurable SLO, support diagnostics.
- **Security:** privacy allowlist/retention, no raw URLs/windows, prompt content, tenant auth, untrusted traceparent, Collector not directly accessible from internet.
- **Reliability:** diagnostics failure does not block primary activity ingestion, local diagnostics buffer bounded and yields to business queue.
- **Performance:** diagnostics stream load calculated separately from events/hour (100k online × 1/300 sec ≈333 additional RPS if separate heartbeat selected).
- **Cost Optimization:** sampling, cardinality and retention, CloudWatch/Collector/Storage expenses and AI report cost/tenant.
- **Sustainability:** do not export millions of identical successful logs and 100% traces.

**Stage evidence:** S0 local inventory only; S1 schema/PoC; S2 synthetic Staging; S3 pilot-only Prod; S4 beta cohorts; S5 measured capacity/FinOps. **Actual Well-Architected Tool review and tests have not yet been performed.**
