# PRD-02. Operational readiness, delivery and recovery

> **The key point first.** Operational readiness is not just green server status: reproducible releases, data recovery, security checks and real accountable owners are needed.
>
> **Language:** English · [Russian edition](../../../RU/docs/prd/02-production-readiness.md) · [Acronyms](../ABBREVIATIONS.md). All original decisions, calculations and unapproved assumptions below are preserved.

**Status:** draft requirements. **Source:** fictional Brokeree test.pdf, pages 1–4. **Criteria:** [TC-010—TC-017](../../specs/001-hosted-foundation/spec.md). **Date:** 2026-12-01.

## 1. Problem

Today TeamCity builds an artifact, Jira records build number, and a sysadmin manually updates via RDP. Ticket queues cause configuration drift between environments. MySQL has one VM and nightly local mysqldump; observability is limited to Event Viewer. Test environments contain copies of customer dumps and plaintext passwords/keys in appsettings.json.

For customer hosted production this is unacceptable: nobody sees symptoms in advance during incidents, and critical actions depend on one particular person.

## 2. Goal and boundary

**Goal:** make delivery and operations secure, reproducible and verifiable before the first hosted pilot. Do not propose a fictional headcount expansion plan: the exercise requires defining **who owns a component, who can change it and who responds to an alert** in the existing team.

Scope includes access control, version delivery, configuration drift remediation, observability, on-call, safe data copies, backup and recovery; cost management and quality verification.

## 3. Roles and permissions

| Area | Owner | Who can do what |
| --- | --- | --- |
| TempCore source and contracts | .NET development lead and product teams | Merge only via review and CI; developers own processing and migration correctness. |
| Infrastructure and CI/CD | DevOps / platform owner | Infrastructure changes via IaC + review, releases via pipeline; no permanent manual RDP. |
| MySQL: schema and queries | Backend lead with platform owner | Schema changes through approved migration pipeline; production DB privileges restricted. |
| MySQL: availability, backups, restore | Platform owner; in option A (Self-hosted OSS) jointly with sysadmins | Backup control, restore tests, runbook, escalation. |
| OS, VMs, network | Two sysadmins | Patches, host and network incidents; not sole application owners. |
| Production release | Release owner on approved schedule | Approves launch; pipeline executes, records and allows abort/stop. |
| AI reports and LLM budget | Product owner with team | Approve quota, latency and cost constraints. |
| Alerts and on-call | Product-team on-call; platform owner for infrastructure | Night page only for agreed critical symptoms; others during working hours. |

Particular people, on-call schedule and release-owner authority **not appointed** yet.

## 4. Requirements, stories and acceptance

| ID | Story | External result |
| --- | --- | --- |
| [TC-010](../../specs/001-hosted-foundation/spec.md#tc-010) | As developer, I want to deploy a version safely without manual RDP. | Reproducible release from fixed artifact, health check, code rollback. |
| [TC-011](../../specs/001-hosted-foundation/spec.md#tc-011) | As QA, I want consistent environments and configurations. | Drift detected automatically; no sensitive production data or secrets in Dev/QA. |
| [TC-012](../../specs/001-hosted-foundation/spec.md#tc-012) | As operator, I want early visibility of DB saturation and queue delay. | Metrics, logs and alerts delivered to designated owner with runbook. |
| [TC-013](../../specs/001-hosted-foundation/spec.md#tc-013) | As DB owner, I want recovery after VM loss. | Restore from independent backup in separate environment measures RTO/RPO. |
| [TC-014](../../specs/001-hosted-foundation/spec.md#tc-014) | As security engineer, I want least privilege and key protection. | Secret rotation; no plaintext passwords in files/logs; access audit. |
| [TC-015](../../specs/001-hosted-foundation/spec.md#tc-015) | As on-call engineer, I want clear incident procedure. | During rehearsal engineer identifies symptoms without guesswork and escalates according to owner map. |
| [TC-016](../../specs/001-hosted-foundation/spec.md#tc-016) | As product owner, I want transparent costs. | Infrastructure, storage, observability, LLM and team workload separately visible. |
| [TC-017](../../specs/001-hosted-foundation/spec.md#tc-017) | As team, I want to understand architectural faults. | Incident test verifies DB failure does not stop ingestion until queue exhausted; exceeding limit produces honest failure. |

## 4.1. Acceptance criteria additions requested 01.12.2026

**New requirements proposed, not agreed:**

| ID | Verifiable need | Basis |
| --- | --- | --- |
| [TC-018](../../specs/001-hosted-foundation/spec.md#tc-018) | Capacity using actual batch/RPS/concurrency model, not just events/hour | [CAP-001](../architecture/00-capacity-and-system-design-checklist.md) |
| [TC-019](../../specs/001-hosted-foundation/spec.md#tc-019) | HTTP/consumer autoscaling by load signals with protective DB connection budget | [OBS-001](../architecture/05-observability-autoscaling.md) |
| [TC-020](../../specs/001-hosted-foundation/spec.md#tc-020) | Cloudflare or AWS WAF with origin bypass prevention and verified desktop-agent API | [SEC-001](../architecture/06-security-devsecops.md) |
| [TC-021](../../specs/001-hosted-foundation/spec.md#tc-021) | SAST/DAST/SCA/secret/IaC/SBOM and blocking CI gates | [SEC-001](../architecture/06-security-devsecops.md) |
| [TC-022](../../specs/001-hosted-foundation/spec.md#tc-022) | AWS account guardrails, VPN only staging, CloudTrail/GuardDuty aggregation | [AWS IaC](../architecture/04-aws-accounts-and-terraform.md) |
| [TC-023](../../specs/001-hosted-foundation/spec.md#tc-023) | Well-Architected, backup/SLO evidence and FinOps/LLM budget before B2C expansion | [Well-Architected](../architecture/07-aws-well-architected-review.md), [Roadmap](../roadmap/00-year-plan.md) |

Test scenarios and negative checks: [SDD spec](../../specs/001-hosted-foundation/spec.md). Year stages do not change original ~6-month B2B deadline: new B2C features and scaling towards 100k follow pilot and only after verified load tests.

### Additional criteria: authorisation, deployment, Redis, compatibility and Golden Signals

| ID | Verifiable need | Source |
| --- | --- | --- |
| [TC-024](../../specs/001-hosted-foundation/spec.md#tc-024) | Entra ID SAML / AWS Client VPN for engineering staging, separate Site-to-Site IPsec and no prod route | [VPN/SSO](../architecture/08-identity-and-vpn.md) |
| [TC-025](../../specs/001-hosted-foundation/spec.md#tc-025) | Staging/prod AWS releases only GitHub Actions OIDC, GitHub Environment approvals, same artifact digest | [CI/CD](../architecture/09-github-actions-and-db-migrations.md) |
| [TC-026](../../specs/001-hosted-foundation/spec.md#tc-026) | Redis OSS/ElastiCache mandatory; failure does not cause MySQL stampede or durable event loss | [Redis](../architecture/10-redis-role-and-failure.md) |
| [TC-027](../../specs/001-hosted-foundation/spec.md#tc-027) | DB schema compatible with N−1/N: EXPAND/MIGRATE/SWITCH/CONTRACT and separate destructive gates | [Migrations](../architecture/09-github-actions-and-db-migrations.md) |
| [TC-028](../../specs/001-hosted-foundation/spec.md#tc-028) | Full Golden Signals matrix for ingestion/web/queue/Redis/AI/VPN plus SLO burn alerts | [Observability](../architecture/05-observability-autoscaling.md) |

**PDF terminology (common to active documents):** A = paid services, including **A1 paid Self-hosted OSS** and **A2 paid Hybrid AWS**; B = strict OSS without paid licences/managed services and with own OSS inference. [ARCH-OPTIONS](../architecture/13-paid-options-and-oss-economics.md).

## 5. Risk remediation order

1. **Immediately:** stop using non-anonymised customer dumps in Dev/QA, rotate secrets, create independent backups and verify restore; add basic DB/.NET metrics; record symptoms, connection exhaustion hypotheses and confidence limits; lost historical evidence does not block S1.
2. **Then:** define environments as code, implement TeamCity self-service deployment/rollback Dev/QA/Demo in S1 with separate rights, smoke and audit rather than manual Jira/RDP queue, configure alert routing and runbooks.
3. **Before pilot:** test DB/worker failure, queue overflow, duplicate delivery, tenant isolation, application rollback and data recovery. Design DB migrations as expand/contract; application rollback is not schema rollback.

No critical deployments during working-hour peaks until safe non-disruptive delivery is proven.

## 6. Target metrics (subject to approval)

- Ingestion SLO — proposed 99.9% in defined working hours; do not extend automatically to AI reports.
- Metrics: DB connection wait / saturation, queue and message age, processing errors, recovery time and cost.
- RTO ≤1h and RPO ≤15 min hypotheses require repeatable verification. If data lost after queue messages are deleted, these figures do not mean "no acknowledged event will disappear".
- Night pages only for risk of data loss, security or critical unavailability; warnings and delayed reports may wait if agreed.

## 7. Risks and exclusions

Several-thousand-dollar budget not confirmed by estimate. Option B (strict OSS) has no paid licences or managed services but significant internal support costs. TempCore Linux compatibility unproven. Full regional disaster-recovery architecture and separate DBA/on-call headcount are excluded from first stage unless business changes requirements.

**Owner decision:** NOT RECEIVED. Until approved these are proposed requirements, not customer SLA.

## 8. Extension to client telemetry and GenAI requirements (not approved)

| ID | Observable behaviour / requirement | Acceptance |
| --- | --- | --- |
| **[TC-029](../../specs/001-hosted-foundation/spec.md#tc-029)** | Bounded buffer and safe desktop agent diagnostics events that do not block primary activity collection | Offline/collector-down fail-open, redaction and controlled volume |
| **[TC-030](../../specs/001-hosted-foundation/spec.md#tc-030)** | Client HTTP attempt → Ingestion → SQS → Consumer → SQL with safe trace contexts and retries | Synthetic batch trace; negative tests for forged `traceparent` / baggage |
| **[TC-031](../../specs/001-hosted-foundation/spec.md#tc-031)** | Server AI/LLM metrics model, tokens, latency, errors, retries, cost and completion deadlines | Fake LLM throttling; no raw prompts/outputs |
| **[TC-032](../../specs/001-hosted-foundation/spec.md#tc-032)** | Protected Diagnostics API, private Collector and cost/privacy budgets in S2+, no new AWS workload in S0 | Flood, PII leak, collector outage, cost-per-agent stress |

**Priority:** S0 study existing client, S1 agree schema and privacy, S2 demonstrate end-to-end on synthetic staging, S3 pilot small scope, S4/S5 gradually expand with confirmed cost. **Sources:** [OBS-CLIENT-001](../architecture/12-client-and-ai-observability.md), [SDD spec](../../specs/001-hosted-foundation/spec.md). Legal basis for processing technical user logs is not assumed to be granted.

## 9. Options A and B: boundary and revenue control (proposal)

**[TC-033](../../specs/001-hosted-foundation/spec.md#tc-033) and [TC-034](../../specs/001-hosted-foundation/spec.md#tc-034):** verify PDF modes, A1 paid self-hosted (paid DBA/support/backup/edge), A2 paid Hybrid AWS (RDS/SQS/ElastiCache/GHA) and B strict OSS (Linux/CI/OpenTofu/MySQL/Rabbit/Redis/AI inference self-hosted). External LLM permitted in A1/A2 subject to privacy/cost; in B **third-party managed LLM API prohibited** unless business approves exception and stops calling solution strict B.

**Checks:** S1 licence/Windows Linux PoC + contract scope; S2 fault/load/self-LLM quality; S3 on-call/DR/SLA/cost gate, S4/S5 staged beta. For B paid support/implementation/training is **monetisation of TempCompany itself**, not paid licence; do not mix gross revenue and operating expenses. [ARCH-OPTIONS](../architecture/13-paid-options-and-oss-economics.md), [TC-033, TC-034](../../specs/001-hosted-foundation/spec.md). All DRAFT, NOT IMPLEMENTED.

## 10. Clarifications after review

**[TC-035](../../specs/001-hosted-foundation/spec.md#tc-035):** S1 QA independently installs and rolls back immutable build on QA; Dev/Demo have own initiators and roles; verify smoke, RBAC and lead time vs 1–2 days. [Process](../architecture/14-legacy-windows-delivery.md).

**[TC-036](../../specs/001-hosted-foundation/spec.md#tc-036):** S0 RCA records symptoms, hypotheses and uncertainty; lack of historical material does not block S1. S3 pilot only after S2 burst/DB outage, reconciliation of accepted batch IDs with MySQL, drain and alert delivery to on-call. [IR-001](../architecture/01-incident-remediation.md).

**DB ownership:** backend lead owns SQL in all options; A2 platform owner + backend lead restore and reconcile data; A1/B designated MySQL engineer handles failover/replication; A1 allows contracted support. Night alerts go to designated on-call, not an abstract team.
