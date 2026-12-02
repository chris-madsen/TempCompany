# TempCompany — extended architectural solution (edition before stage-aware roadmap)

> **Key point first.** Archive retained for decision history. Its option labels are obsolete: consult ADR-0001 for current A1/A2/B rather than retrospectively editing history.
>
> **Language:** English · [Russian edition](../../../RU/docs/archive/2026-12-01-full-design.md) · [Abbreviations](../ABBREVIATIONS.md). All original decisions, calculations and unapproved assumptions below are preserved.


> **ARCHIVE, obsolete A/B labels:** use [ADR-0001](../adr/0001-managed-vs-oss.md) and [A1/A2/B](../architecture/13-paid-options-and-oss-economics.md); old A=OSS/B=AWS below are preserved for history.

**Architectural solution for the fictional scenario in the Brokeree assignment.** This is a design proposal, not a description of a real employer's infrastructure.  

> Archived edition of the main presentation; current navigation and annual roadmap are in [README](../../README.md) and [roadmap](../roadmap/00-year-plan.md). Content retained for historical decision traceability.
**Date:** December 1, 2026.  
**Main focus:** reliable event ingestion, limiting blast radius, secure operations, reproducible releases.  
**Recommendation:** for first hosted B2B release select option A (managed services); retain option B (only open source on VMs) as full alternative with higher operations burden.  
**AI and methodology:** AI used for analysis, technical editing in Russian and document preparation. GrillMe / Grill With Docs methodology used to record questions and domain decisions. Decisions remain subject to approval: fictional customer's silence does not mean acceptance of assumptions; personal experience is not supplemented with invented achievements.

> Document designed for 5–10-minute presentation and subsequent discussion. Detailed requirements, scenarios and unresolved questions are in [hosted-launch PRD](../../docs/prd/01-hosted-b2b.md), [operational readiness PRD](../../docs/prd/02-production-readiness.md) and [SDD specification](../../specs/001-hosted-foundation/spec.md). These documents are **drafts for approval**, not approved employer requirements.

## 0. Business problem and priorities

For three years company has sold B2B product installed at customer premises: around **200 installations and 8,000 users total**. In six months must launch first version hosted by company itself, then B2C with target **100,000 active users in a year**. Company has no experience operating customer production.

Today one TempCore (.NET, Windows Service) simultaneously receives events from desktop agents, serves web dashboard and generates AI reports. MySQL 8.0 runs on single Windows VM; nightly dump saved on same disk. TeamCity builds artifact, but release performed manually over RDP. Almost no observability.

**Main risk:** failure of one shared dependency (e.g. MySQL connection pool) can stop all functions and all hosted customers simultaneously.

Priorities:
1. **P0:** receive and reliably acknowledge events, survive temporary DB unavailability.
2. **P0:** reduce blast radius: manage ingestion, web and AI jobs load separately.
3. **P0:** eliminate risks of customer data, secrets and backups.
4. **P0:** introduce automated releases, diagnostics, recovery and accountability.
5. **P1:** after hosted B2B pilot enable path to B2C; do not build full subscription platform now.

## 1. Functional requirements

| Code | Priority | System behavior |
|---|---|---|
| F-01 | P0 | Agent sends event batch; API identifies user and tenant, verifies permissions. |
| F-02 | P0 | System acknowledges receipt only after durable batch persistence. Retry with same identifier does not produce duplicate records. |
| F-03 | P0 | User views own activity, categories and generated reports via web dashboard. |
| F-04 | P0 | AI reports generated in background and do not block ingestion. |
| F-05 | P0 | Data of different organizations isolated on all write and read paths. |
| F-06 | P0 | Hosted deployment automated, verifiable and supports application rollback. |
| F-07 | P1 | Separate boxed delivery and compatibility of agreed contracts preserved. |
| F-08 | P1 | B2C supports quotas and usage limits; full billing outside this stage. |

Original assignment does not define exact APIs, authorization model and billing requirements. Corresponding details below are **design proposals**, not established facts.

## 2. Non-functional requirements — proposed targets

| Area | Initial target / constraint |
|---|---|
| Availability | Hypothetical SLO **99.9% for event ingestion during customer working hours**. Calendar and time zones unknown. For 176 hours/month this is about **10.6 min** downtime. |
| Durability | Do not acknowledge event until durably placed in queue/log. During DB unavailability already acknowledged batches retained until recovery or queue retention expiry. Zero RPO for regional disaster not separately promised. |
| Delivery semantics | **At-least-once + idempotent** processing, not unverifiable "exactly once" from agent to DB. |
| Performance | Ingestion does not wait for AI report completion; measure p95/p99 ingestion latency and queue message age. |
| Scale | Morning peak sync, weekend backlog and growth to B2C must pass load testing. |
| Security | TLS, encryption at rest, tenant isolation, least privilege, key rotation, no actual unsanitized dumps in Dev/QA. |
| Recovery | Backups outside original VM, transaction log, recovery checks. **Working hypotheses:** RTO ≤1 hour, DB RPO ≤15 minutes; recovery from old copy may lose already processed messages without independent event archive. |
| Operations | Centralized logs, metrics, tracing, alerts, runbooks, assigned owners and clear escalation. |
| Cost | Several thousand dollars/month; **assumption:** external LLM API expenses accounted separately. If not, AI quotas/economics become P0. |

## 3. Open questions and explicit assumptions

| What to ask | Our assumption | Consequence of opposite answer |
|---|---|---|
| Do all 100,000 users work simultaneously? | No; exact active share unknown. | At full concurrency incoming flow much higher than average estimate. |
| How many events and bytes in a batch? | Unknown; use 1 KiB/event as example. | Network, buffer, storage and cost calculations change. |
| Can TempCore be modified? | Yes, gradually, preserving boxed version. | With immutable monolith full failure isolation unattainable without qualifications. |
| Is strict global ordering needed? | No; reconstruct per-agent order by timestamp and sequence. | Strict ordering requires different queue guarantees and concurrency limits. |
| Must report be ready instantly? | No; evening batch mode acceptable. | AI latency and compute priorities change. |
| What are GDPR, residency and retention requirements? | Example EU region; periods determined by contracts. | Affects storage architecture and security requirements. |
| Are LLM calls included in ~$4k USD budget? | No, separately, with token limit. | If included, first reconsider freemium economics and quotas. |
| Can TempCore run on Linux? | Not proven. A retains Windows, B requires PoC. | Windows-only dependencies may make OSS option impossible without application changes. |

### Preliminary load estimate

From assignment: **1,000,000 events per hour at peak**, i.e. **≈278 events/s averaged over peak hour**.

But 100,000 concurrently active agents sending batches every 30 seconds give **≈3,333 HTTP requests/s** independent of number of events inside batch. Simultaneous sync over 10 seconds produces short load **up to 10,000 requests/s**.

This is not a proven contradiction: share of concurrently active agents, batch size, empty sends and resynchronization scheme unknown. **Events/s cannot be substituted for HTTP RPS.**

If purely hypothetically 1 million events/hour arrive for 8 hours, and one event occupies 1 KiB, day yields **≈7.6 GiB raw data**, 90 such days **≈687 GiB** *excluding indexes, replicas, backups and overhead*. Therefore retention and archive policy directly affect budget.

**Scaling input criterion:** measure p50/p95 batch size, active concurrency, burst RPS, DB requests per event, actual storage growth; perform morning sync, Monday backlog and failure tests.

## 4. System boundaries and data flows

External participants: desktop agents, web dashboard users, external LLM API, TeamCity and operator. Internal responsibilities: ingestion, durable buffering, processing, reading, AI job, DB and diagnostics.

~~~mermaid
flowchart TD
  A["Desktop agents"] -->|HTTPS: event batches| L["Load balancer / WAF"]
  U["Web dashboard users"] -->|HTTPS| L
  L --> I["Event ingestion API — stateless"]
  L --> W["Web API / TempCore — separate from ingestion"]
  I -->|Acknowledged durable write| Q[("Durable queue")]
  Q --> E["Event processors — bounded concurrency"]
  E --> D[("MySQL — tenants, events, aggregates")]
  W -->|Read with tenant verification| D
  D --> R["Background AI report generation"]
  R -->|Limits and quotas| X["External LLM API"]
  R --> D
  D -.-> B[("Backups / archive with retention policy")]
  I -.-> O["Metrics, logs, traces, alerts"]
  E -.-> O
  W -.-> O
  R -.-> O
~~~

**Feasibility boundary:** original system has only one .NET Windows Service. Separating ingestion / web / jobs requires actual code changes; deploying several VMs alone does not solve problem. No full microservice refactor proposed.

### Write path (happy path)

1. Agent creates tenant/agent/batch/event identifiers and event sequence; sends batch via HTTPS. Tenant determined by server authorization, not trusted from submitted field.
2. Ingestion verifies access, format, size and rate limits; saves batch to **durable queue**; only after successful write returns **202 Accepted**.
3. Consumer receives record, verifies idempotency by composite key, atomically commits events to MySQL and acknowledges message processing only after commit.
4. During MySQL unavailability messages stay in queue, backoff/retry applied; malformed messages go to DLQ and trigger investigation. Maximum message retention must be monitored.
5. If agent does not receive response, retries with same batch_id, using jittered delay. Retry creates no data duplicates.

### Read and AI path

Web API checks user permissions within tenant and reads prepared aggregates, preferably without heavy raw event operations. AI reports generated separately with concurrency limits, timeouts, token quotas and cost monitoring. Sensitive data minimization required before sending to external LLM.

## 5. Incident analysis: Monday, MySQL connection exhaustion

**Separate detailed document with diagnostics, runbook, verifiable hypotheses and fault tests:** [IR-001 — TempCore/MySQL failure](../../docs/architecture/01-incident-remediation.md).


**Known from assignment:** after weekend one large customer synchronized accumulated events at once. MySQL connection resources insufficient, both TempCore instances hung; event ingestion, web dashboard and reports disappeared simultaneously. Engineer investigated via RDP for 40 minutes without metrics; actual cause established around a week after restart.

**What we do not know:** whether connections exhausted on MySQL server (max_connections), ADO.NET client pool or free connections unavailable due to long queries/transactions. No proof of specific leak, locks or incorrect pool size.

**Hypothetical chain:** weekend backlog → synchronous burst → uncontrolled DB writes/slow queries → waiting for connections → TempCore thread exhaustion → shared function failure → manual restart.

| Action | Proposed measure | How to verify |
|---|---|---|
| Prevent | Durable queue, bounded consumer parallelism, batch limit, tenant fairness, exponential backoff+jitter. | Post-weekend load test; queue absorbs short burst. |
| Localize | Independent workloads, timeouts, circuit breaker, separate connection budgets, backpressure. | When DB stopped ingestion stays operational while queue available. |
| Detect | max_connections/Threads_connected, .NET connection wait, SQL slow query/lock time, 5xx, p95 ingestion, queue age, DLQ. | Alert triggers before total outage, engineer sees cause. |
| Recover | Runbook: reduce parallelism, preserve ingestion, resolve locks, check backlog and replay, write postmortem. | Controlled recovery test without losing acknowledged messages. |

**Simply increasing max_connections cannot be considered root-cause remediation.** First measure total connection budget: sum (pool size per instance × instance count) plus reserve for admin connections and related tasks. Then compare with MySQL capabilities and cap consumer count.

If queue unavailable, **do not return false 202**: agent stores batch locally and retries later. If queue available but MySQL down, newly acknowledged messages should wait for processing until queue retention limit expires.

## 6. Two implementation options

**Detailed comparison with diagrams:** [Self-hosted OSS and Hybrid AWS](../../docs/architecture/03-variants-selfhosted-hybrid.md). **Domain boundaries and data:** [DDD + DFD](../../docs/architecture/02-ddd-and-dfd.md). **AWS multi-account, VPN, IaC modules:** [Terraform + Terragrunt](../../docs/architecture/04-aws-accounts-and-terraform.md).

### Option A — Hybrid AWS (Dev/QA on-prem, Staging/Prod AWS; preferred)

| Need | Implementation | What we pay for |
|---|---|---|
| Runtime | Windows EC2 in two AZs to preserve TempCore compatibility; separate ingestion/web/worker processes; ALB. | No urgent rewrite for Linux, two failure domains. |
| Queue | Amazon SQS Standard + DLQ. | Managed reliable queue without own RabbitMQ cluster; account for duplicates and lack of ordering. |
| DB | Amazon RDS MySQL Multi-AZ, private subnets, backup/PITR. | Redundancy, recovery and reduced DBA load (but not automatic SQL optimization). |
| Secrets | Secrets Manager, IAM roles. | Remove passwords from copied appsettings.json. |
| Observability | CloudWatch, structured logs, metrics and alerts. | Quick start without own monitoring cluster. |
| Delivery | TeamCity → versioned artifact → SSM/CodeDeploy; controlled rollout, health probes, rollback. | Eliminate manual RDP deploys and configuration drift. |
| Data | MySQL for current reads; S3 for archive only after necessary app changes. | Managed storage cost long term. |

**Initial FinOps model:** around **$2,891/month** for hybrid pilot at illustrative unit rates and **$3,614 with 25% reserve** — NOT confirmed AWS cost. Development and QA environments remain on existing VMs, staging and production in separate AWS accounts. Detailed formulas and sensitivity to RPS/retention/Spot in [FinOps model](../../docs/finops/2026-12-cost-model.md). AWS Pricing Calculator quote and budget approval mandatory; assumption external LLM API paid separately.

**Residual risks:** TempCore modification complexity, cross-tenant access, cloud dependencies, SQL issues, growing logs/LLM/storage, queue retention expiry, no cross-region DR.

### Option B — only OSS, on own/rented VMs

| Need | Implementation | What we pay with |
|---|---|---|
| Runtime | Linux + .NET systemd, minimum two independent VMs **after Linux compatibility PoC**. | App modifications, OS patches, monitoring. |
| Load balancing | HAProxy on two nodes. | HA/failover configuration and hoster network dependencies. |
| Queue | RabbitMQ, 3 nodes quorum queues, DLQ/retry. | Quorum, disks, network partitions, updates, operations. |
| DB | MySQL Community, primary/replica, binlogs/PITR, controlled failover. | Replication lag, split-brain prevention, backups, restore drills. |
| CI/CD | Jenkins + OSS Git (Forgejo/Gitea), Ansible and OpenTofu. | Runner, secrets, CI resilience maintenance. |
| Observability | Prometheus + Alertmanager + Grafana OSS + Loki. | Maintain disks, retention, versions and alerts ourselves. |
| Secrets | OpenBao or other verified OSS mechanism. | Keys, access policy, recovery procedure, store availability itself. |
| Backups | Encrypted storage outside primary VM/failure domain, recovery checks. | All operations, tests and responsibility inside company. |

**Critical B blocker:** .NET Windows Service may have Windows-only dependencies. If Linux migration PoC fails, "only OSS without paid licenses" option is not ready to launch on proposed schedule. Two sysadmins maintaining VMs do not automatically become DBAs and RabbitMQ operations engineers.

**Comparison point:** lower VM bill ≠ lower total cost of ownership. Pay with engineering time, operational risk and additional on-call. A more reasonable for six-month hosted launch.

## 7. Responsibility, permissions and on-call

| Area | Who owns | Authority boundary |
|---|---|---|
| TempCore code, tenant isolation, idempotency | .NET product team + tech lead | Contracts, data correctness, application migrations. |
| Platform, IaC, CI/CD, SLO, metrics | DevOps / platform owner | Infrastructure standards, access, delivery and runbooks. |
| SQL schemas and queries | Backend lead together with platform owner | SQL changes reviewed and load-tested. |
| MySQL availability/backup/restore | Platform owner (A), together with sysadmins (B) | Verifiable recovery procedures, escalation and RPO/RTO. |
| OS, VMs, network, base hosts | Two sysadmins | Host infrastructure; do not become sole owners of product incidents. |
| Release | Code owner + QA check; automated pipeline executes; release owner authorizes production | No routine RDP deploy. Break-glass limited and audited. |
| AI priorities and cost | Product owner | Trade-off between report quality, speed, quotas and cost. |
| On-call | Product team on-call — app; platform owner — queue/DB/cloud; sysadmins — hosts | Nighttime call only at risk of data loss, security or severe failure; noncritical AI reports next working period. |

**Release rule:** outside peak hours, canary/rolling, compatible DB migrations via expand/contract, automatic code rollback. Rollback of destructive schema migration not guaranteed by default. Dev/QA get synthetic or anonymized data; production access and secrets separate.

## 8. First three migration stages

1. **Weeks 1–2: immediate risks.** Rotate secrets, remove non-anonymized dumps from Dev/QA, move backup off original VM and test restore. Add DB/.NET metrics, reproduce Monday incident and document runbook. Assign incident owner.
2. **Weeks 3–8: reproducibility and release control.** IaC, consistent environments, automated deployment from TeamCity with rollback. Remove manual RDP, add health checks and controlled DB migrations, metrics and alerts. Start ingestion/worker extraction PoC.
3. **Months 3–6: hosted B2B pilot.** Extract ingestion → durable queue → bounded idempotent consumers; isolate web and AI jobs. Launch small tenant group, test load, tenant isolation, backup recovery, queue and on-call. After criteria passed gradually expand audience.

**Do not migrate all 200 B2B customers at once.** Existing boxed installations continue operating. Perform switches outside peak time unless zero-downtime migration proven.

## 9. Acceptance criteria

- Load for one hour: **1 million events/hour**, plus separate Monday burst and client retry scenarios. No acknowledged events lost in *tested scenarios*; queue age after peak decreases to agreed threshold.
- Consumer stopped, app VM rebooted, MySQL unavailable 15–20 min: ingestion works while queue can persist messages; after recovery no duplicate records.
- Poison message: bounded retries, message to DLQ, alert; other tenants served.
- Two tenants with overlapping identifiers: no foreign data reads/writes; production secrets and original customer dumps absent in non-prod.
- Isolated MySQL recovery from backup + binlogs/PITR within accepted RTO/RPO; alert reaches assigned engineer and includes runbook.
- Delivery rehearsal: version-bound build, automated deployment, health probes, application rollback; DB migration checked separately.

Exact p95 latency, backlog drain, error budget and budget/tenant thresholds determined by load test; see [SDD](../../specs/001-hosted-foundation/spec.md).

## 10. What I actually did: confirmed CV examples

> **Infrastructure as Code.** I created multi-account AWS infrastructure using reusable AWS CDK components. Deployment of new environment reduced **from weeks to hours**. Hence I prioritize reproducible provisioning and CI/CD over manual VM operations here.

> **Cost optimization.** In different projects I reduced AWS expenses **by up to 40% and up to 50%**. Here I would not purchase servers based on "100,000 users": first measure activity, batch size and retention, then choose smallest option meeting SLO.

> **Cross-team delivery.** I coordinated an IaC group of five engineers. Therefore I separately describe authority boundaries of .NET developers, platform and sysadmins, so DevOps does not become only person capable of release or incident investigation.

**Strongest area:** AWS architecture, IaC, platform automation accounting for budget. TempCore code changes need .NET team participation; retention and data minimization need business owner and privacy owners.

## 11. What we deliberately do not design

- Full transition to microservices, Kafka/event-sourcing and Kubernetes for their own sake: necessity not proven, schedule limited.
- Replacing/sharding MySQL before analyzing queries, indexes and actual data growth.
- Own LLM hosting with existing external API: quotas and transparent cost first.
- Full B2C billing and marketing: next product stage.
- Zero downtime/zero loss promises in regional disaster without funded cross-region DR.

## 12. Conclusion and interview presentation structure

**Choose A for first hosted release.** Reduces operational risk while team resolves actual coupling of TempCore functions. Main improvement is not service names but **reliable event acknowledgement, controlled asynchronous processing, isolation of reads and AI, observability, verifiable recovery and clear owners**.

5–10-minute presentation plan:
1. **Problem (1 min):** from separate on-prem installations to common production; Monday incident becomes all customers' problem.
2. **Assumptions/figures (1 min):** 278 events/s ≠ 278 HTTP RPS; need concurrency, batch size, retention.
3. **Architecture/incident (3 min):** ingress, durable queue, bounded consumers, idempotency, separate workloads, alerts/rollback.
4. **A vs B (2 min):** managed removes some operational tasks; OSS consumes team time; Windows compatibility constraint.
5. **First steps and weaknesses (1–2 min):** security/backup/monitoring → CI/CD → limited pilot; explicitly name risks and boundaries.

If inputs change:
- **LLM within budget:** report limits and economics become P0.
- **All 100,000 concurrently active:** load scenario ≥3,333 RPS, possibly 10,000 in burst; queue does not make ingress infinitely scalable.
- **TempCore cannot change:** cannot honestly promise full failure isolation; need compatible ingestion adapter or explicit SLO reduction.
- **Strict zero-loss including regional failure:** need separate log/archive, cross-region DR or verified local agent buffer, changing cost and complexity.

---

## Documents for specification-driven development (SDD)

- [PRD-01: hosted B2B and reliable event ingestion](../../docs/prd/01-hosted-b2b.md)
- [PRD-02: operational readiness and releases](../../docs/prd/02-production-readiness.md)
- [SDD specification](../../specs/001-hosted-foundation/spec.md)
- [Technical plan](../../specs/001-hosted-foundation/plan.md)
- [Verifiable tasks](../../specs/001-hosted-foundation/tasks.md)
- [Question and assumption register](../../docs/QUESTIONS.md)
- [Shared glossary](../../docs/GLOSSARY.md)
- [ADR-0001: platform choice](../../docs/adr/0001-managed-vs-oss.md)
- [IR-001 incident analysis](../../docs/architecture/01-incident-remediation.md)
- [DDD and DFD](../../docs/architecture/02-ddd-and-dfd.md)
- [Self-hosted and hybrid AWS diagrams](../../docs/architecture/03-variants-selfhosted-hybrid.md)
- [AWS accounts, VPN, Terraform/Terragrunt](../../docs/architecture/04-aws-accounts-and-terraform.md)
- [FinOps and Spot calculations](../../docs/finops/2026-12-cost-model.md)
- [GrillMe and Grill With Docs design skills](../../../.agents/SKILLS-SOURCE.md)

### Approval status

This is **an architectural proposal for a training scenario**, not deployed product. PRD and SDD contain verifiable criteria, but owner approval, TempCore source, actual metrics, load-test reports and acceptance evidence are absent. Unknown decisions listed in question register; original document expressly permits explicit assumptions instead of interviewer answers.

Design skills from `Hybrid-RAG` added to `.agents/skills/` with license and provenance. This is **installation for agents that discover skills in repository**, not confirmation of their registration in ChatGPT UI or execution of interactive GrillMe round.

**Technology verification references:** [SQS Standard](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues.html), [RDS Multi-AZ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html), [AWS Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/run-command.html), [.NET Worker Services](https://learn.microsoft.com/en-us/dotnet/core/extensions/workers).
