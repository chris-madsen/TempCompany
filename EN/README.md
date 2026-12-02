# TempCompany — response to the Brokeree exercise

> **How to read this document.** This is the response to the exercise: first the problem and incident, then the choice between paid solutions A1/A2 and the strict open-source option B, costs, first steps and limits of evidence.
>
> **Language:** English · [Русская версия](../RU/README.md) · [Acronyms explained](docs/ABBREVIATIONS.md).
>
> Statuses, exercise facts, hypotheses, calculations and technical constraints are preserved. Links to verifiable requirements lead to the corresponding specification sections.


**Preliminary architectural thinking, 1 December 2026.** This is a proposed design, not deployed infrastructure or verified SLAs. The main answer is intended for a 5–10-minute presentation. Detailed material is retained for discussion: [incident analysis](docs/architecture/01-incident-remediation.md), [comparable economics](docs/finops/2026-12-cost-model.md), [full System Design](docs/architecture/00-full-system-design.md), [S0–S5 architecture](docs/architecture/11-stage-aware-architecture.md), [one-year roadmap](docs/roadmap/00-year-plan.md).

## 1. The problem we are solving

The company sells around 200 boxed B2B installations (~8,000 users), but for the first time must operate a hosted product itself: a limited B2B pilot in ~6 months, then B2C/freemium and growth towards 100,000 active users within a year. The budget is a few thousand dollars per month.

Today TempCore is a .NET Windows Service combining ingestion, the web dashboard and AI reports. The company's own environments comprise four Windows VMs, MySQL, backups on the source machine, sensitive customer dumps and secrets, and manual Jira/RDP deployments with a 1–2-day wait. The Monday incident occurred **on a boxed customer's server**, not in the future hosted environment: MySQL connection resources were exhausted and all three user paths failed.

**My priority:** security and data recovery → self-service delivery to existing environments → isolation of ingestion/web/AI → a limited hosted pilot. My preliminary choice is **A2 (option A — paid managed services)** so that a small team does not have to build its own HA MySQL, queue and cache simultaneously. The decision is conditional: load, recovery, security, cost and on-call coverage must be demonstrated.

## 2. Incident and target data path

It is unknown whether the ADO.NET pool or server-side max_connections was exhausted, or whether the cause was slow SQL, long transactions, locks or a retry storm. We gather available evidence with the customer's administrator and record symptoms, hypotheses and limits of confidence. Logs lost after restart **do not block** work on our own VMs.

```mermaid
flowchart LR
  AG["Desktop agents"] --> IN["HTTPS ingestion"]
  IN --> Q[("Durable queue")]
  Q --> C["Bounded idempotent consumers"]
  C --> DB[("MySQL")]
  Q -.->|"durable write confirmed"| IN
  IN -.->|"HTTP ACK"| AG
  U["Web users"] --> W["Web/API"]
  W --> DB
  W --> R[("Redis cache")]
  R -.->|"bounded miss"| DB
  W --> J["Async AI jobs"]
  J --> L["LLM"]
  J --> DB
```

**S3 logical design, not current infrastructure.** HTTP success only follows durable enqueue; the consumer deletes the message after SQL commit. A unique tenant/agent/event ID protects against redelivery; separate pools, bounded consumers and backpressure prevent AI or a burst from exhausting the shared DB budget. If MySQL is unavailable, intake continues accepting events within queue capacity, otherwise returns an explicit failure; the web path degrades in a controlled manner, and AI jobs wait. Redis is a cache, not the source of truth. PITR to a point before a message was deleted from the queue requires separately agreed RPO/replay.

**Mandatory S2→S3 test:** burst + 15–20 minutes of MySQL outage, reconciliation of acknowledged batch/event IDs against final rows, no gaps/duplicates in this test, queue drain to an agreed threshold, alert delivered to the assigned on-call engineer. Failure means NO-GO. [IR-001: diagnostics, customer actions, RCA, fault tests](docs/architecture/01-incident-remediation.md).

### Load: input figures are not sizing

| Model | Flow |
| --- | ---: |
| 1 million events in a peak hour | 277.8 events/s averaged over that hour |
| 10 events per batch | 27.8 HTTP batches/s |
| 100,000 concurrently active agents, one batch / 30 sec | 3,333 batches/s |
| With 10 events per batch in the last scenario | 120 million events/h |

100k active ≠ 100k concurrent. Measure batch size/payload, retry bursts, SQL writes/s, retention, backlog age, p95/p99 and actual drain rate. Select the number of EC2 instances/VMs and MySQL size based on the results. [Capacity model](docs/architecture/00-capacity-and-system-design-checklist.md).

## 3. The exercise's two options A/B

| Criterion | A — paid services (A2 Hybrid AWS, recommended) | B — entirely OSS on own/rented unmanaged VMs |
| --- | --- | --- |
| Placement | Dev/QA remain on-prem; S2 Staging and S3 Prod in separate AWS accounts | Linux/.NET after PoC; independent staging/prod VMs |
| Data and queue | RDS MySQL Multi-AZ, SQS/DLQ, ElastiCache Redis HA at S3 | MySQL Community HA, RabbitMQ quorum/DLQ, Redis OSS HA; own failover/backup |
| CI/IaC | GitHub Actions OIDC, Terraform/Terragrunt, SSM; Entra Client VPN for staging only if necessary | OSS CI, OpenTofu/Terragrunt, own OSS IdP/VPN |
| Security/observability | ALB/WAF (AWS or Cloudflare), IAM/SCP, CloudTrail/GuardDuty, CloudWatch/OTel | OSS HAProxy/WAF, Prometheus/Grafana/Loki/OTel; own patching and on-call |
| AI | External LLM API with quotas and privacy review | Own OSS inference, verified model/stack licence, quality and cost |
| Principal risk | AWS bill, vendor dependencies and the need to change TempCore | Linux/OSS/AI PoC, HA complexity and lack of verified 24×7 expertise |

**A1 — fallback paid path within A:** OSS runtime on own VMs (MySQL/RabbitMQ/Redis) with paid DBA/on-call/backup/edge/LLM. If control of own servers is required, compare quotes; this is not strict B. [All three implementations, diagrams, licences and B monetisation](docs/architecture/13-paid-options-and-oss-economics.md).

### Economics of one S3 pilot, USD/month

Compare identical staging+prod, pilot cohort, load, retention, RPO/RTO, support hours and R reports of the same required quality.

| Item | A2 | B |
| --- | --- | --- |
| Direct costs before AI | $3,145.45, staging+prod; WAF/some security/EBS/transfer and support not fully included | $1,040–3,060, VMs + disks/traffic/offsite; verify staging/shared coverage |
| Labour | H_A2 hours × rate c: app/SQL/releases/DR/on-call; unknown, **not zero** | 40–100 h × $45–90 = $1,800–9,000; verify staging/on-call coverage |
| AI | R × attempts × input/output tokens × tariff | Same R × attempts × machine hours × machine rate + idle/energy/storage |
| Incomplete subtotal before AI | $3,145.45 + H_A2 × c | $2,840–12,060 + uncovered staging/shared |
| Full comparable TCO | Undetermined | Undetermined |

**A2 with a 25% contingency — $3,931.81; with a hypothetical $4,000 cap, $68.19 remains** before unaccounted costs. This is a signal to limit the cohort and report count, verify an actual AWS Pricing Calculator estimate and contracts, not to declare the budget met. Treat common legacy costs and one-off migrations equally, and do not mix cash budget with TCO. A1 needs separate quotes; B needs own inference costs. B support revenue does not reduce calculated pilot cost. [FinOps: common model, formulas, all stages and B support revenue](docs/finops/2026-12-cost-model.md).

## 4. First three steps and the rest of the year

| Step / stage | Actual outcome |
| --- | --- |
| 1 — S0, weeks 1–2 | Rotate keys, safe fixtures instead of dumps, independent backup + restore, basic metrics. Record historical RCA with uncertainty, start TeamCity PoC and measure deployment lead time. No AWS workload. |
| 2 — S1, weeks 3–8 | **QA independently installs and rolls back a build** in QA without waiting for RDP; Dev initiates Dev, Demo owner approves the window. Immutable artifact, environment configuration, smoke, scoped RBAC, audit. Measure lead time against 1–2 days. For A2 — AWS foundation/OIDC without app runtime; for A1/B — Linux PoC, B OSS licence/AI feasibility. |
| 3 — S2/S3, months 3–6 | S2 — staging and fault/security/load tests; A2 ALB and DB subnet group across two AZs, but one app EC2, RDS Single-AZ, single-node Redis. A1/B — VM staging. S3 — HA for the selected option only, limited B2B cohort after signed cost/DR/security/on-call gates. |
| S4/S5, months 7–12 | B2C beta cohorts, freemium/tenant quotas and AI economics; scaling based on actual load. Cells, TGW, multi-region — only when proven necessary. |

On existing VMs, TeamCity builds one versioned artifact, the deploy runner performs approved actions only for the target environment, and Jira records the outcome without requiring a manual operator. If smoke tests fail, restore the previous compatible binary and configuration; SQL downgrade is not automated, migrations follow Expand/Migrate/Switch/Contract with N−1/N. Demo/critical releases outside peak hours/presentations; boxed customers continue operating, and we do not migrate all 200 at once.

[Windows self-service delivery](docs/architecture/14-legacy-windows-delivery.md) · [Stage-by-stage architecture](docs/architecture/11-stage-aware-architecture.md) · [Roadmap](docs/roadmap/00-year-plan.md).

## 5. Who acts and who is accountable

| Action | Responsible |
| --- | --- |
| Dev / QA / Demo | Developer / QA / Demo owner initiate only their own environment; TeamCity executes and records |
| Hosted Prod | QA and code owner verify, release owner approves, automated pipeline executes |
| SQL schema, queries, data correctness | Backend lead / .NET team in all options |
| MySQL restore and failover | A2: platform owner initiates restore with backend lead and verifies the result; AWS operates managed infrastructure. A1/B: the assigned MySQL engineer also switches nodes and maintains replication; A1 may engage a contractor under SLA. Backend lead reconciles data |
| Night-time critical alert | Assigned product/platform on-call follows runbook; sysadmins own host/network. DBA and backend lead provide escalation according to failure type. Do not promise an SLA without actual coverage |

Golden Signals: latency p95/p99, traffic, errors, saturation; SQS backlog per worker and age (A2) with DB connection cap; equivalent RabbitMQ metrics for B. Alert for threats to data, security or critical unavailability; AI deadline is a separate SLO. Client technical diagnostics and GenAI traces are separate from activity data, without raw URLs/window titles/prompts; telemetry failure does not block ingestion. [Observability](docs/architecture/05-observability-autoscaling.md) · [Client/GenAI](docs/architecture/12-client-and-ai-observability.md) · [DevSecOps](docs/architecture/06-security-devsecops.md).

## 6. Personal experience, deliberate constraints and presentation

**IaC — my strongest discipline:** I built multi-account AWS infrastructure using reusable AWS CDK components, reducing environment deployment **from weeks to hours**. That is why I propose reproducible provisioning and self-service delivery here. I also build and use AI tools for engineering tasks.

**FinOps:** in projects I reduced AWS costs by up to 40–50%. Here I apply the principle of measuring workload before sizing; I do not attribute an unverified mechanism to past savings. I coordinated a five-person IaC group; I do not present team size as a measured outcome. Terraform/Ansible are part of my experience, Terragrunt is a proposed solution.

**Not doing now:** EKS/microservices for architecture's sake, MySQL sharding and multi-region DR without proven need. Own LLM hosting is deferred for A1/A2 but mandatory for strict B. The most fragile points are separating TempCore, SQL capacity, PITR/replay, AI quality/cost and real on-call coverage. B can earn revenue from support/implementation/training and freemium; this is a separate [business hypothesis](docs/architecture/13-paid-options-and-oss-economics.md), not a verified source of pilot funding.

| Presentation time | Content |
| --- | --- |
| 0:00–1:00 | Hosted responsibility and customer incident |
| 1:00–2:30 | Batch diagram, durable ACK, DB failure, capacity |
| 2:30–4:00 | A/B, A1 as fallback, comparable economics and A2 selection |
| 4:00–6:00 | Three steps: security/restore, Windows self-service, limited pilot |
| 6:00–7:00 | IaC experience, deliberate exclusions, residual risk |

**Method and status:** AI was used for analysis, questions and technical editing. Documentation is preliminary thinking; load/DR/security/CI tests, AWS Pricing Calculator and the official Well-Architected Tool **have not been run**. [SDD TC-001–TC-036](specs/001-hosted-foundation/spec.md) · [Tasks](specs/001-hosted-foundation/tasks.md) · [PRD](docs/prd/02-production-readiness.md). Actual preparation time cannot be established from the repository: the candidate states the real time before submission, without inventing compliance with the 45–90-minute limit.
