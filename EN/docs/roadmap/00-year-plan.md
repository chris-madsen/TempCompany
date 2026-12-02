# TempCompany — infrastructure roadmap (12 months)

> **The key point first.** The plan is divided into S0–S5 with admission criteria. The next stage does not start merely because its date has arrived.
>
> **Language:** English · [Russian edition](../../../RU/docs/roadmap/00-year-plan.md) · [Acronyms](../ABBREVIATIONS.md). Original conclusions and criteria are unchanged.

**Planning date:** 2026-12-01. **Status:** proposal for exercise defence; not an approved or started implementation plan. **Source:** Brokeree test.pdf (fictional scenario). **Business milestones:** hosted B2B in about 6 months; B2C/freemium and target ~100,000 active users within a year. **Chosen focus:** P0 security → incident remediation → reproducible infrastructure and monitoring → pilot → B2C after measurement.

> **Canonical architecture:** [Full System Design — requirements, data flows, two variants, migration and acceptance criteria](../architecture/00-full-system-design.md). This roadmap describes implementation sequence, not a substitute for architecture.

> **Main prioritisation principle:** implementing a 12-month roadmap must NOT replace the short exercise answer (45–90 min). For interview read [short README](../../README.md), [incident](../architecture/01-incident-remediation.md), [A/B diagrams](../architecture/03-variants-selfhosted-hybrid.md) and first three stages. The rest is an extension, not required scope.

## Architecture baseline and A1/A2/B choice according to original PDF

**Read first:** [ARCH-OPTIONS-002: A1 paid self-hosted OSS, A2 paid Hybrid AWS, B strict OSS and B monetisation](../architecture/13-paid-options-and-oss-economics.md), [ARCH-STAGES](../architecture/11-stage-aware-architecture.md), [diagrams and detailed System Design](../architecture/00-full-system-design.md). [AWS design review](../reviews/2026-12-01-aws-well-architected-design-pass.md) and [BMAD checklist](../reviews/2026-12-01-bmad-infrastructure-checklist-pass.md) are historical reviews of previous classification; current A1/A2/B is reflected here.

**PDF modes:** **A — paid services**, implementations **A1** own OSS runtime VMs with paid DBA/backup/edge/LLM, **A2** Hybrid AWS managed; **B — 100% OSS** without paid licences/managed services on unmanaged VMs, including **own AI inference**. No reversed numbering. **A2 remains preliminary favourite**, A1 is paid self-hosted alternative, B is fully OSS pending proof of Linux compatibility, OSS CI/IaC, AI model and on-call.

**Stage principles:** S0=original 4 VMs/customer incident and security; S1=A2 AWS baseline without workload, A1/B Linux+licences/support PoC; S2=A2 AWS Staging (2 AZ network, app/RDS Single-AZ) with Redis/SQS/RDS, A1/B VM staging; S3=A2 Prod AWS 2AZ B2B limited pilot, A1 paid-service VM HA pilot, B self-operated OSS VM HA+local LLM; S4 B2C beta, S5 measured scaling. **Do not treat the client-owned incident as an AWS operational incident**. TGW/Network account/Site-to-Site optional; Cloud Client VPN Entra SAML — A2 Stage only.

**FinOps:** S3 A2 assumed ≈$3,932/month with 25% contingency **before some WAF/security/LLM**; A1 VM TCO **plus** external DBA/edge/LLM quotes; B VM TCO **plus** own AI inference/24×7 from measurements. B can earn support/implementation/training and B2C freemium revenue; service revenue, not free operations.

## 1. Stage map

| Stage | Time | Goal and main result | Gate / what opens next stage |
| --- | --- | --- | --- |
| **0. Stabilize & Discover** | Weeks 1–2 | Secrets/dumps, backup+restore, MySQL investigation, agent/TempCore verification, load baseline | P0 privacy/secrets/restore closed; RCA with hypotheses and confidence; lost logs do not block S1 |
| **1. Foundation & Guardrails** | Weeks 3–8 | IaC, AWS Organizations multi-account, networking/VPN, CI/CD, SAST/SCA, basic SLO/alarms | QA independently installs and rolls back on current QA; Dev/Demo RBAC, lead time; A2 CloudTrail/IAM/OIDC foundation |
| **2. Architecture & Staging** | Months 3–4 | Staging: A2 AWS (2 AZ network, app/RDS Single-AZ), A1/B VM; ingestion→durable queue→consumer, DB, web/AI, load/chaos, DAST, edge | Agent compatibility, tenant isolation, load, burst/DB outage, ACK reconciliation, drain and alert tested in environment |
| **3. Hosted B2B Pilot** | Months 5–6 | Production of selected option: A2 AWS 2 AZ / A1/B VM HA, canary of several B2B, DR/backup/FinOps/on-call and security review | Owner accepts risk register/SLO and approves expansion in writing |
| **4. B2C Beta** | Months 7–9 | Freemium eligibility/quotas, small cohorts, anti-abuse, AI unit economics, data rights | SLO, security and cost per tenant confirmed by real cohort data |
| **5. Scale & Optimize** | Months 10–12 | Controlled growth towards **target** ~100k active users, load-driven scale, retention/FinOps/DR | Growth no higher than proven capacity; budget approved for new load |

**No automatic calendar-based progression:** if a stage gate fails, limit rollout, record blocker and remediate. An open security/data-loss risk does not disappear because the deadline arrives.

## 2. Dependencies and boundaries

```mermaid
flowchart LR
  P0["0: Stabilize<br/>privacy, incident, baseline"] --> P1["1: Foundation<br/>accounts, IaC, CI/security"]
  P1 --> P2["2: Staging<br/>split TempCore, scale tests"]
  P2 --> P3["3: Hosted B2B pilot<br/>prod, canary, DR"]
  P3 --> P4["4: B2C beta<br/>quotas, abuse, LLM costs"]
  P4 --> P5["5: Scale toward 100k<br/>measured load + cost"]
  P2 -.->|"if TempCore split PoC fails"| BL["BLOCKED: cannot promise independent ingestion"]
  P3 -.->|"if privacy, SLO or DR gate fails"| ST["STOP rollout"]
```

### Main architecture artifacts and where they are used

| Document / capability | Stages | What it provides |
| --- | --- | --- |
| [CAP-001: load estimate and System Design checklist](../architecture/00-capacity-and-system-design-checklist.md) | 0, 2, 4, 5 | Load, storage, worst-case, sizing guardrails |
| [IR-001: MySQL incident](../architecture/01-incident-remediation.md) | 0, 2, 3 | Fault tree, RCA, runbook, chaos acceptance |
| [DDD/C4/DFD](../architecture/02-ddd-and-dfd.md) | 0, 2 | Data, boundaries, privacy and ownership |
| [A/B: Self-hosted and Hybrid AWS](../architecture/03-variants-selfhosted-hybrid.md) | 0, 1, 2 | Choice with money/operations burden |
| [AWS accounts/IaC](../architecture/04-aws-accounts-and-terraform.md) | 1, 2, 3 | Network/VPN, prod/stage separation, Terraform/Terragrunt |
| [SAML + Entra VPN](../architecture/08-identity-and-vpn.md) | 1 | AWS Client VPN user SAML vs IPsec Site-to-Site |
| [GitHub Actions and SQL](../architecture/09-github-actions-and-db-migrations.md) | 1–3 | AWS cloud release OIDC and N−1/N schema migrations |
| [Redis](../architecture/10-redis-role-and-failure.md) | 2–5 | Redis OSS / ElastiCache, cache TTL/failover and SQL fallback |
| [OBS-001: metrics and autoscaling](../architecture/05-observability-autoscaling.md) | 1–5 | SLI/SLO, scale by workload, DB guardrail |
| [SEC-001: Security/DevSecOps](../architecture/06-security-devsecops.md) | 0–5 | Cloudflare/WAF, GuardDuty, SAST/DAST/SCA |
| [WAFR-001: Well-Architected review](../architecture/07-aws-well-architected-review.md) | 1, 3, 5 | Six pillars, risk register, evidence |
| [FinOps model](../finops/2026-12-cost-model.md) | 1–5 | Pilot estimate vs B2C forecast, Spot, cost optimisation |
| [PRD-01/02](../prd/01-hosted-b2b.md) · [SDD spec](../../specs/001-hosted-foundation/spec.md) | 0–3 | Acceptance scenarios |
| [SDD tasks](../../specs/001-hosted-foundation/tasks.md) | 0–3 | Dependent engineering tasks (not implemented) |
| [Questions/Assumptions](../QUESTIONS.md) | 0–5 | Unapproved decisions, open risks |

## 3. Stages: outcome, owners, decisions

### 0 — Stabilize & Discover (first two weeks)

**Tasks:** rotate passwords/LLM keys; delete real customer dumps from Dev/QA; move backup off DB VM and restore; collect .NET pool/MySQL telemetry; record symptom, hypotheses and confidence limit of historical RCA; reproduce burst/DB outage in S2. Verify agent retry/batch events and Linux compatibility. **Output:** documented symptoms, competing hypotheses, confidence (lost logs do not block S1), bytes/batch/RPS/SQL baseline, staging fixtures, independent backups. **Owners:** .NET lead + DevOps owner + sysadmins, QA verifies.

**Stop conditions:** safe backup not proven; real sensitive dumps continue spreading; no incident owner.

### 1 — Foundation & Guardrails (weeks 3–8)

**Tasks:** choose mode A (A1 paid self-hosted OSS or A2 paid Hybrid AWS) or B (strict OSS) and provisional cost envelope; AWS Organizations minimal baseline (Management, Security, Log Archive, empty Staging), IAM Identity Center/MFA, SCP/CloudTrail/GuardDuty subject to cost, Terraform/Terragrunt state and policy. GitHub Actions OIDC roles for future staging, PR security checks and current VM monitoring. **Code is not deployed to AWS yet**: Entra SAML Client VPN and full stage release only S2; Prod ASG/RDS and prod environment approval only S3; TGW/Network/Tooling accounts optional when needed later.

**Output:** staging account/bootstrap and IAM/OIDC available, organisational audit verified; no cloud application/Prod runtime. In S1 QA independently installs and rolls back TeamCity build on current Windows QA; Dev/Demo have separate rights, smoke and audit; lead time measured against 1–2 days. Cloud deployment/rollback tests — S2. [Legacy delivery](../architecture/14-legacy-windows-delivery.md). **Owners:** platform owner, security reviewer, release owner, sysadmins. **Gate:** P0 IAM/secrets/network findings resolved.

### 2 — Architecture & Staging (months 3–4)

**Tasks:** TempCore split PoC, ingress→durable SQS→bounded idempotent consumer→MySQL; **Redis read-cache/tenant quotas**, test failover/SQL fallback; background AI workload; SLO and autoscaling by batches/s and backlog/worker; cross-tenant negative tests; WAF/Cloudflare origin lock; ZAP DAST in staging. Run capacity baseline 1M events/hour + burst 2k/10k requests/s as separate stress test, DB outage 15–20 min, DLQ/replay.

**Output:** test record of ACK reconciliation, SQL throughput, N-1 capacity, scaling + DB connection guardrails, privacy proof. **Gate:** reproducible burst/DB outage, reconcile ACK batch IDs with MySQL, no duplicates in test, drain and alert to on-call proven; otherwise no hosted launch. Exact historical RCA is not mandatory.

### 3 — Hosted B2B Pilot (months 5–6)

**Tasks:** production private EC2 Windows 2 AZ + ALB/edge + SQS/RDS Multi-AZ + ElastiCache Redis OSS Multi-AZ; **GitHub Actions release approvals and N−1/N backward-compatible SQL migrations**, canary rollout across several organisations; DR restore/PITR, alert-to-on-call, cost anomalies, AWS Well-Architected review and risks with owner; agree support hours, retention, privacy/LLM DPA.

**Output:** limited B2B pilot, weekly SLO reports, budget dashboard; ability to stop rollout. **Gate:** owner approval for expansion, verified RTO/RPO and working security controls. **Do not migrate 200 companies at once**.

### 4 — B2C Beta (months 7–9)

**Tasks:** freemium quota/authorisation, isolation of individual users/teams, tenancy and billing **through a verified provider** (not own payment system); WAF anti-abuse, bot, 429-safe agent behaviour; LLM token/cost budgeting and per-cohort reporting. Increase load in stages while meeting p95 ack/queue age. **Output:** working beta with measured economics and retention estimate. **Gate:** negative security tests and actual cost per active user do not violate approved budget.

### 5 — Scale & Optimize (months 10–12)

**Tasks:** increase users only with canary + performance/cost gates; load profiles towards 100k active (not equivalent to concurrent); rightsizing, Windows→Linux optimisation where proven compatible, Hot/Cold retention, Spot for retry-safe jobs, HA/DR improvements if needed. Quarterly Well-Architected + chaos + cross-account audit. **Output:** capacity + unit-economics envelope with evidence, next-year roadmap.

**Important:** 100,000 is a business target, not engineer promise. If cost forecast exceeds several thousand dollars, change product quotas/retention/growth plan or obtain a separate budget.

## 4. Who owns the decision and who has authority to act

| Area | Responsible | Change authority |
| --- | --- | --- |
| Product/priorities, pricing, data retention | Product owner | Accepts B2B/B2C scope, quotas, risk/budget |
| TempCore/.NET/API/data | Backend tech lead | Approves contract and DB schema changes, review |
| Infrastructure/network/IaC/SLO | DevOps/platform owner | Terraform plan/review, observability, SSM and alarms |
| Hosts/non-prod and on-prem VPN | Sysadmins | Network access, OS, backups with platform owner |
| Quality/load/DAST | QA + .NET + DevOps | Evidence test execution, negative tenant tests |
| Security/Privacy | Appointed security/data owner (UNKNOWN) | Approves threat/privacy decisions, exceptions |
| Release/on-call | Appointed release owner, on-call rota (UNKNOWN) | Product release and incident escalation |

No fictitious "24×7 DevOps" without appointed rota; night incidents and response rules must match actual staffing.

## 5. KPI, gate and honest uncertainty tracking

**Main KPIs:** Golden Signals (Latency/Traffic/Errors/Saturation) for ingestion/web+Redis/queue/AI, SLO burn rates, valid durable ACK success %, p95 ack latency, SQS oldest age / drain time, incidents MTTR, DB connection waits, lost-or-duplicated acknowledged events in drills, cost per million accepted events, AI cost per generated report, lead time to deploy, change failure rate, restored RTO/RPO.

**Weekly:** SLO and cost review + risk register. **Monthly:** gate checklist, security scanner exceptions, forecast. **Quarterly:** Well-Architected, backup restore, chaos exercise.

**Do not declare a gate passed** merely because documentation exists. All stages here **NOT STARTED**, PoC and tests **NOT RUN**, owner approval **NOT RECEIVED**. Numbers (e.g. SLO 99.9%, RTT p95 <500 ms, RTO/RPO) are hypotheses before measurement.

## 6. What we deliberately do not do before Pilot

EKS/Kubernetes on all workloads for its own sake, full TempCore rewrite, Kafka, global event sourcing, own LLM hosting, cross-region active-active, full B2C billing and migration of all customers. These decisions add cost and risk without evidence they are needed by month 6.

**Stage documentation:** [Stage 0](01-stage-0-stabilize.md) → [Stage 1](02-stage-1-foundation.md) → [Stage 2](03-stage-2-staging.md) → [Stage 3](04-stage-3-pilot.md) → [Stage 4](05-stage-4-b2c-beta.md) → [Stage 5](06-stage-5-scale.md).

**Final PDF terminology:** A = paid services (**A1 self-hosted OSS with paid support/backup/edge/LLM**, **A2 Hybrid AWS managed**), B = strict OSS on self-operated VMs with own OSS inference. Historical A2 scenario with TGW/Site-to-Site: ≈$4,099 with contingency; default A2 S3 without optional TGW/Site-to-Site: ≈$3,932 with 25% contingency **before** WAF/LLM/new security costs. S2 ≈$836 assumed, S4/S5 not estimated; AWS Pricing Calculator and budget cap approval needed. GitHub Actions OIDC — **A2 cloud only**; strict B OSS CI/OpenTofu. [Full table](../architecture/13-paid-options-and-oss-economics.md).

## 7. Cross-cutting roadmap: client technical diagnostics and AI observability

**Design:** [OBS-CLIENT-001](../architecture/12-client-and-ai-observability.md). This is a new proposed requirement, not a claim that the original desktop agent is an autonomous LLM agent. Server-side LLM operates in AI Reports context.

| When | Mandatory result | Deferred |
| --- | --- | --- |
| S0 (W1–2) | Inventory existing agent logs, last sync, retries, privacy fields; no new services | Cloud diagnostics gateway |
| S1 (W3–8) | Versioned diagnostics schema, bounded local buffer, privacy review, client→server tracing PoC | Production exporters |
| S2 (M3–4) | Staging `/api/diagnostics` + private OTel gateway, synthetic trace via SQS, GenAI metrics; PII/failure tests | Mass customer rollout |
| S3 (M5–6) | Minimal prod diagnostics **only** for B2B pilot tenants, sampled traces, AI token/cost/errors and on-call | Full prompts/outputs and debug uploads |
| S4 (M7–9) | B2C cohort health, controlled support mode, synthetic AI report evaluations, unit economics | Permanent 100% trace capture |
| S5 (M10–12) | Real-world telemetry capacity, cardinality/sampling/retention budgets; worst-case 100k online stress | Hidden additional activity tracking |

**Stage gate:** telemetry failure must not deny durable ACK of business events; no raw URL/window titles, tokens, full prompt/output in metrics/logs/traces. Implementation requires privacy-owner approval, telemetry cost and actual test. **SDD:** [TC-029—TC-032](../../specs/001-hosted-foundation/spec.md), [tasks](../../specs/001-hosted-foundation/tasks.md). Status **NOT STARTED**.

**Common gate clarifications:** S0 — historical RCA with uncertainty, P0 security/restore mandatory; S1 — self-service Dev/QA/Demo ([TC-035](../../specs/001-hosted-foundation/spec.md#tc-035)); S2→S3 — testable fault scenario ([TC-036](../../specs/001-hosted-foundation/spec.md#tc-036)). A2 S2 network spans two AZs but app/RDS single-instance. [Stage architecture](../architecture/11-stage-aware-architecture.md).
