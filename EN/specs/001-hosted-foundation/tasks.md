# SDD: plan of verifiable tasks

> **Key point first.** A list of engineering work tied to requirements and stages. Unfinished work is not considered completed merely because it is documented.
>
> **Language:** English · [Russian edition](../../../RU/specs/001-hosted-foundation/tasks.md) · [Abbreviations](../../docs/ABBREVIATIONS.md). Test meaning and original limitations remain unchanged.


**Status:** planning / NOT STARTED. **Source:** [specification TC-001—TC-017](spec.md), [technical plan](plan.md), two PRDs. **Date:** 2026-12-01.

Each task implies a separate engineering result, test oracle and evidence. A task may be marked complete **only** after demonstrating a working solution and review. Tasks do not authorize deployment of infrastructure, changes to production, or treating proposed assumptions as owner-approved.

## Stage 0. Discovery and blockers (weeks 1–2)

- [ ] **T-00.1.** Verify the agent client contract: batch and event identifiers, retries, storage when the server is unavailable, backward compatibility. **[TC-001](spec.md#tc-001), [TC-002](spec.md#tc-002), [TC-003](spec.md#tc-003), [TC-009](spec.md#tc-009).** Evidence: contract, set of fixed clients and test results. **Blocker:** Q-02/Q-09.
- [ ] **T-00.2.** Capture MySQL and .NET baseline for the Monday incident: active/idle/waiting connections, max_connections, ADO.NET pool wait, long transactions, slow queries, retries, HTTP RPS. **[TC-006](spec.md#tc-006), [TC-012](spec.md#tc-012), [TC-015](spec.md#tc-015).** Evidence: reproducible scenario and pre-change report.
- [ ] **T-00.3.** Verify event size, batch p50/p95 size, concurrency, burst, read profile and data growth. **[TC-006](spec.md#tc-006), [TC-016](spec.md#tc-016), [TC-017](spec.md#tc-017).** Evidence: input dataset, scenarios and load-test result. **Blocker:** Q-06/Q-08.
- [ ] **T-00.4.** Prototype separating ingestion/AI from TempCore while preserving the on-prem contract. **[TC-005](spec.md#tc-005), [TC-009](spec.md#tc-009).** Evidence: working PoC or honest BLOCKED status.
- [ ] **T-00.5.** Verify TempCore Linux compatibility and Windows dependencies for A1/B self-hosted OSS. **[TC-009](spec.md#tc-009), [TC-010](spec.md#tc-010).** Evidence: dependency audit/PoC. Until verified, A1/B cannot be declared ready.

## Stage 1. Remediate existing risks (weeks 1–2)

- [ ] **T-01.1.** Remove non-anonymized customer dumps from Dev/QA, replace with safe fixtures, define permissible anonymization procedure. **[TC-011](spec.md#tc-011), [TC-014](spec.md#tc-014).** Evidence: scan/negative test + cleanup log.
- [ ] **T-01.2.** Rotate DB and LLM passwords/keys, remove shared appsettings.json containing secrets, separate access. **[TC-014](spec.md#tc-014).** Evidence: permission tests and rotation log without secrets.
- [ ] **T-01.3.** Move MySQL backups outside the same VM; restore a copy in a separate environment and measure RTO/RPO. **[TC-013](spec.md#tc-013).** Evidence: restore drill, backup identifier and measurements.

## Stage 2. Controlled delivery and operations (weeks 3–8)

- [ ] **T-02.1.** Describe infrastructure and configuration as code, eliminate manual environment edits. **[TC-011](spec.md#tc-011).** Evidence: change plan + drift check.
- [ ] **T-02.2.** Configure **GitHub Actions** cloud deployment with OIDC/STS, GitHub Environments approval, immutable artifact, healthy rollout and code rollback. TeamCity on legacy Windows Dev/QA/Demo performs self-service deploy/rollback according to [TC-035](spec.md#tc-035); AWS pipeline only A2 S2/S3. Backward-compatible MySQL EXPAND/MIGRATE/SWITCH/CONTRACT with N−1/N and separate contract gate. **[TC-010](spec.md#tc-010).** Evidence: deployment and rollback rehearsal.
- [ ] **T-02.3.** Implement logs, metrics, tracing, DB saturation, queue backlog and cost metrics; configure alerts. **[TC-012](spec.md#tc-012), [TC-016](spec.md#tc-016).** Evidence: dashboard + synthetic alert.
- [ ] **T-02.4.** Approve ownership boundaries and perform incident drill (including nighttime escalation). **[TC-015](spec.md#tc-015).** Evidence: drill with time log and corrective actions. **Blocker:** Q-12.

## Stage 3. Reliable event flow (months 3–5)

- [ ] **T-03.1.** Implement ingestion with server-side tenant binding, limits and authorization. **[TC-001](spec.md#tc-001), [TC-007](spec.md#tc-007).** RED: foreign tenant and invalid credentials must be rejected; GREEN: authorized batch passes.
- [ ] **T-03.2.** Introduce durable queue and acknowledgement contract after durable write. **[TC-002](spec.md#tc-002), [TC-006](spec.md#tc-006).** RED: queue failure must not result in 2xx; GREEN: message is acknowledged only after persistence.
- [ ] **T-03.3.** Implement bounded consumers, transactional writes and idempotency, DLQ and backpressure. **[TC-003](spec.md#tc-003), [TC-006](spec.md#tc-006), [TC-017](spec.md#tc-017).** RED: retry creates duplicates or message status is unknown; GREEN: no duplicates and poison message isolated.
- [ ] **T-03.4.** Separate web and AI jobs from ingestion; introduce quotas/retry/timeouts for LLM and safe read path. **[TC-004](spec.md#tc-004), [TC-005](spec.md#tc-005), [TC-007](spec.md#tc-007).** RED: LLM outage blocks ingestion or foreign tenant is readable; GREEN: isolation proven.
- [ ] **T-03.5.** Verify boxed compatibility of updated code and gradual delivery. **[TC-009](spec.md#tc-009).** Evidence: regression/contract test suite.

## Stage 4. Hosted pilot (months 5–6)

- [ ] **T-04.1.** Create gated onboarding only for selected B2B tenants and ability to stop expansion. **[TC-008](spec.md#tc-008).** Evidence: allowlist/kill-switch e2e.
- [ ] **T-04.2.** Run load test: 1 million events/h, separate burst profiles and prolonged backlog. **[TC-002](spec.md#tc-002), [TC-003](spec.md#tc-003), [TC-006](spec.md#tc-006), [TC-017](spec.md#tc-017).** Evidence: compare acknowledged event set and DB rows; queue age graphs.
- [ ] **T-04.3.** Perform failover/restore, LLM shutdown, queue overflow, MySQL down 15–20 min tests and operational drill. **[TC-005](spec.md#tc-005), [TC-006](spec.md#tc-006), [TC-012](spec.md#tc-012), [TC-013](spec.md#tc-013), [TC-015](spec.md#tc-015), [TC-017](spec.md#tc-017).** Evidence: reports with actual measurements, not assumed RTO/RPO.
- [ ] **T-04.4.** Create actual A/B estimate with infrastructure, reserve, LLM and person-hours; obtain owner launch decision. **[TC-016](spec.md#tc-016).** Evidence: cost worksheet and explicit approval, if actually given.

## Tasks for clarifications — identity, CI, Redis, schema, Golden Signals

- [ ] **T-06.1.** S2: AWS Client VPN **in Staging account** + Microsoft Entra ID SAML, groups and MFA, target subnet association **without TGW**; negative prod reachability. Network account/TGW and Site-to-Site IPsec only if private multi-VPC/office VM routing is confirmed (S4/S5). **[TC-024](spec.md#tc-024)**. Evidence: SSO events and deny/allow networking tests.
- [ ] **T-06.2.** Configure AWS cloud CI/CD on GitHub Actions, GitHub Environments+reviewers, OIDC narrow trust, build once/promote digest, AWS SSM/AMI rollout. **[TC-010](spec.md#tc-010), [TC-025](spec.md#tc-025)**. Evidence: STS deny/allow, smoke and code rollback.
- [ ] **T-06.3.** Redis in both options: A Redis OSS 8 primary/replica/Sentinel; B ElastiCache Redis OSS prod Multi-AZ + separate stage. Redis is not source of truth. **[TC-026](spec.md#tc-026)**. Evidence: failover, cache stampede and bounded MySQL fallback.
- [ ] **T-06.4.** Implement N−1/N compatible DB migrations: expand, dual-read/write & idempotent backfill, switch/feature flag, contract later with approval; Redis key versioning. **[TC-027](spec.md#tc-027)**. Evidence: 2×2 compatibility matrix, SQL lock/lag traces and rollback binary without schema rollback.
- [ ] **T-06.5.** Implement explicit four Golden Signals for critical user paths, SLI/SLO and burn-rate alerts, include Redis and Client VPN. **[TC-028](spec.md#tc-028)**. Evidence: reproduced fault tests, dashboard, synthetic page delivery.
- [ ] **T-06.6.** Update FinOps with Redis and Client VPN, approve budget if assumed $4k/month is exceeded. **[TC-016](spec.md#tc-016), [TC-023](spec.md#tc-023)**. Evidence: AWS Pricing Calculator workbook and owner decision.

## Dependency order

~~~mermaid
flowchart LR
  D["Discovery/PoC"] --> S["Security and restore"]
  D --> C["CI/CD and observability"]
  S --> I["Ingestion and queue"]
  C --> I
  I --> P["Pilot and tests"]
~~~

**Boundaries:** tasks cannot be deemed complete based on Markdown alone. OpenSpec CLI, structural validators, cloud execution and actual tests **were not run**. This is a task design for subsequent implementation and verification, not confirmation of production readiness.


## Stage 5. Infra Security / Well-Architected and expansion (weeks 3 — month 12)

- [ ] **T-05.1** Measure batches/s, events/s, payload percentiles, concurrency and storage, verify 1M/h and separate bursts, prepare financially bounded sizing. **[TC-018](spec.md#tc-018)**. Evidence: reproducible generator, results and assumptions.
- [ ] **T-05.2** Only after benchmark, enable EC2 autoscaling on validated HTTP target metric and consumers on SQS backlog per worker with DB max_connections and N-1 safeguards. **[TC-019](spec.md#tc-019)**. Evidence: scale/load + saturation drills.
- [ ] **T-05.3** Choose Cloudflare WAF or AWS WAF, restrict origin bypass, verify no CAPTCHA for agent and negative tenant access tests. **[TC-020](spec.md#tc-020)**. Evidence: origin-bypass and false-positive/429 test.
- [ ] **T-05.4** Configure blocking CI checks SAST, SCA, DAST staging, SBOM, secret scan and Terraform security policy, and exception process with expiry. **[TC-021](spec.md#tc-021)**. Evidence: test unsafe changes do not pass.
- [ ] **T-05.5** Configure AWS Organizations log archive, Staging Client VPN VPC-only route (S2), GuardDuty/Security Hub findings, negative IAM/route tests. Network account/TGW only after architectural justification. **[TC-022](spec.md#tc-022)**. Evidence: CloudTrail receipt, access denied, finding event.
- [ ] **T-05.6** At B2B/B2C gate perform actual Well-Architected review, FinOps forecast, SLO/DR evidence and formal owner approval. **[TC-023](spec.md#tc-023)**. Evidence: signed gate report with limits and risks.

**Monthly plan and owners:** [12-month roadmap](../../docs/roadmap/00-year-plan.md). All tasks **NOT STARTED**, checks **NOT RUN**.


## Stage 6. Client and GenAI observability by stage (NOT STARTED)

- [ ] **T-06.1 / S0 (W1–2):** inventory existing client errors/buffer/last sync, verify local retry and diagnostics without a new cloud pipeline. **[TC-029](spec.md#tc-029).** Evidence: synthetic offline/retry trace, available field register, data classification.
- [ ] **T-06.2 / S1 (W3–8):** approve versioned diagnostics schema, PII allowlist, prohibited payload, local buffer limits and privacy/legal; PoC client `ActivitySource`/`Meter` or SDK in actual stack. **[TC-029](spec.md#tc-029), [TC-030](spec.md#tc-030), [TC-032](spec.md#tc-032).** Evidence: privacy sign-off + redaction unit tests, fail-open diagnostics.
- [ ] **T-06.3 / S2 (M3–4):** implement `/api/diagnostics` behind **existing staging ALB**, auth/quotas/redaction, private Collector/backend, W3C context and SQS Span Links in synthetic flow; test Collector outage and header tampering. **[TC-029](spec.md#tc-029), [TC-030](spec.md#tc-030), [TC-032](spec.md#tc-032).** Evidence: DO-01—DO-05.
- [ ] **T-06.4 / S2–S3 (M3–6):** server-side GenAI spans/metrics tokens, model, template version, error, latency, cost; prohibit raw prompt/output. **[TC-031](spec.md#tc-031).** Evidence: fake-provider 429/5xx and absence of sensitive fields.
- [ ] **T-06.5 / S3 (M5–6):** enable *minimal* client diagnostics only for pilot tenants in Prod account, sampled traces and alert for widespread sync degradation; do not block Activity Collection on telemetry failure. **[TC-029](spec.md#tc-029), [TC-030](spec.md#tc-030), [TC-032](spec.md#tc-032).** Evidence: S3 controlled drill + bill estimate.
- [ ] **T-06.6 / S4 (M7–9):** beta cohort opt-in support mode under approved policy, agent version, synthetic AI evaluations and report-quality/cost dashboards. **[TC-031](spec.md#tc-031)/032.** Evidence: privacy and product review + cost per active cohort.
- [ ] **T-06.7 / S5 (M10–12):** sample budget, high-cardinality guards, short debug retention and worst-case load test of 100k simultaneously online clients *as stress*, calculate `requests/s`, network/log costs. **[TC-032](spec.md#tc-032).** Evidence: DO-07, unit economics and approved caps.

**Design and verification:** [OBS-CLIENT-001](../../docs/architecture/12-client-and-ai-observability.md). Self-hosted OSS uses the same logic and test gates, but Prometheus/Grafana/Loki/Tempo telemetry backend without mandatory AWS. All tasks **NOT STARTED / NOT TESTED**.


## Stage 7. A1/A2/B classification, strict OSS and monetization (NOT STARTED)

- [ ] **T-07.1 / S0–S1:** PRD/ADR/README/diagrams use original labels **A paid** (A1 Self-hosted OSS with paid support, A2 Hybrid AWS) and **B strict OSS**; ensure no stage shows runtime earlier than S2/S3. **[TC-033](spec.md#tc-033)**. Evidence: static docs review/cross-links and owner sign-off.
- [ ] **T-07.2 / S1–S2:** PoC Linux TempCore, OSS license audit (OS/CI/OpenTofu/WAF/IdP/Redis/AI model) and self-hosted OSS inference benchmark on synthetic reports. B has no paid managed components/external LLM. **[TC-034](spec.md#tc-034)**. Evidence: bill of materials, license matrix, quality/latency/CPU/GPU cost.
- [ ] **T-07.3 / S2–S3:** estimate A1 SLA contract DBA/backup/edge/LLM, A2 AWS Pricing Calculator before pilot launch, B self-operated HA+inference TCO; common load and DR profile. **[TC-033](spec.md#tc-033), [TC-034](spec.md#tc-034)**. Evidence: signed quotes and acceptance gates; no PASS without quote.
- [ ] **T-07.4 / S3–S4:** justify OSS revenue support tiers (8×5/24×7), implementation, migration, B2C freemium without license violations, separate projected revenue from cloud/VM costs. **[TC-034](spec.md#tc-034)**. Evidence: product owner-approved pricing and gross-margin sensitivity, zero invented sales.

**Main design:** [A1/A2/B and OSS monetization](../../docs/architecture/13-paid-options-and-oss-economics.md), [S0–S5 evolution](../../docs/architecture/11-stage-aware-architecture.md). All tasks are PLAN only, not runtime evidence.


## Review additions — NOT STARTED

- [ ] **T-08.1 / S0–S1, [TC-035](spec.md#tc-035), [TC-010](spec.md#tc-010)/011:** baseline 1–2 days, TeamCity immutable artifact, Dev/QA/Demo scoped RBAC, versioned deploy, smoke/audit/rollback; QA independently installs and rolls back, measure lead time. [DELIVERY-LEGACY](../../docs/architecture/14-legacy-windows-delivery.md).
- [ ] **T-08.2 / S0, [TC-036](spec.md#tc-036):** RCA with symptoms, hypotheses, confidence, available evidence and owner; missing historical logs do not block S1, privacy/secrets/restore gates mandatory.
- [ ] **T-08.3 / S2–S3, [TC-036](spec.md#tc-036):** burst + 15–20 min MySQL outage, ACK ID reconciliation, drain, alert and runbook. NO-GO S3 on failure; PITR/replay separate test.
- [ ] **T-08.4 / S2 A2, [TC-022](spec.md#tc-022)/033:** verify IaC topology — ALB and private DB subnet group in two AZs, app/RDS single-instance, Redis single-node.
