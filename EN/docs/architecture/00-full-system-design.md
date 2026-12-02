# TempCompany — full System Design: target architecture and operating model

> **How to read this document.** Full architectural explanation: what the product does, where failures arise, how services can be separated, how to deploy them safely in stages, and which tests confirm the outcome.
>
> **Language:** English · [Russian edition](../../../RU/docs/architecture/00-full-system-design.md) · [Abbreviations](../ABBREVIATIONS.md).
>
> Statuses, assignment facts, hypotheses, calculations and technical constraints are preserved. Links to verifiable requirements lead to the corresponding specification sections.


**Material status:** these are preliminary architectural ideas and exploration of options, not approved requirements, running infrastructure or load-test results. Details are deliberately retained for interview discussion; decisions are confirmed by stage and only after PoC/owner approval.


> **Update after independent design reviews on 01.12.2026:** topology depends on stage. Source of truth about AWS/on-prem resources is [ARCH-STAGES](11-stage-aware-architecture.md). **S0** existing Windows VMs, **S1** IAM/GHA/landing zone without runtime, **S2** Staging (2 AZ network, app/RDS Single-AZ) with Entra SAML Client VPN directly into staging VPC and Redis single-node, **S3** Prod AWS 2AZ + RDS/Redis HA and limited B2B cohort, **S4–S5** B2C and measured scaling. **TGW/Network account/Site-to-Site are optional** if routing between several VPCs/office servers is not needed. Infrastructure controls are PLANNED, not VERIFIED.


**Architectural solution for the fictional scenario in the Brokeree assignment.** This is a design proposal, not a description of a real employer's infrastructure.  

> **Main current architecture document.** Contains functional and non-functional requirements, assumptions, load estimate, data flows, incident, two alternative architectures, access and operations, migration, acceptance criteria and solution boundaries. Detailed technical sections are in separate files under `docs/architecture/`, while [README](../../README.md) serves as a concise introduction. [Original historical edition](../archive/2026-12-01-full-design.md) is retained unchanged.
**Date:** December 1, 2026.  
**Main focus:** reliable event ingestion, limiting blast radius, secure operations, reproducible releases.  
**Recommendation:** select **option A2 — paid Hybrid AWS** (existing Dev/QA VMs on-prem, Staging and Production in separate AWS accounts with managed services), retain **A1 — paid Self-hosted OSS** and **B — strict OSS** as alternatives with paid external support and fully self-operated operations respectively.

**Labels:** A — paid services (A2 Hybrid AWS recommended; A1 self-hosted OSS with paid support fallback), B — fully OSS on own/unmanaged VMs. These labels match PDF.
**AI and methodology:** AI used for analysis, technical editing in Russian and document preparation. GrillMe / Grill With Docs methodology used to record questions and domain decisions. Decisions remain subject to approval: fictional customer's silence does not mean acceptance of assumptions; personal experience is not supplemented with invented achievements.

> For a 5–10-minute presentation use README; this document is preliminary detailed thinking for subsequent discussion. Detailed requirements, scenarios and unresolved questions are in [hosted-launch PRD](../prd/01-hosted-b2b.md), [operational readiness PRD](../prd/02-production-readiness.md) and [SDD specification](../../specs/001-hosted-foundation/spec.md). These documents are **drafts for approval**, not approved employer requirements.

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

External participants: desktop agents, web dashboard users, external LLM API, operator and GitHub Actions for cloud delivery; TeamCity remains for current on-prem Dev/QA. Internal responsibilities: ingestion, durable buffering, processing, reading, AI job, DB and diagnostics.

```mermaid
flowchart TD
  A["Desktop agents"] -->|HTTPS: event batches| L["Load balancer / WAF"]
  U["Web dashboard users"] -->|HTTPS| L
  L --> I["Event ingestion API — stateless"]
  L --> W["Web API / TempCore — separate from ingestion"]
  I -->|Acknowledged durable write| Q[("Durable queue")]
  Q --> E["Event processors — bounded concurrency"]
  E --> D[("MySQL — tenants, events, aggregates")]
  W -->|Tenant-aware aggregate read/cache-aside| C[("Redis cache + quotas (TTL)")] 
  C -.->|cache miss → bounded fallback| D
  W -->|Authoritative tenant-scoped read| D
  D --> R["Background AI report generation"]
  R -->|Limits and quotas| X["External LLM API"]
  R --> D
  D -.-> B[("Backups / archive with retention policy")]
  I -.-> O["Metrics, logs, traces, alerts"]
  E -.-> O
  W -.-> O
  R -.-> O
```

**Feasibility boundary:** original system has only one .NET Windows Service. Separating ingestion / web / jobs requires actual code changes; deploying several VMs alone does not solve problem. No full microservice refactor proposed.

### Write path (happy path)

1. Agent creates tenant/agent/batch/event identifiers and event sequence; sends batch via HTTPS. Tenant determined by server authorization, not trusted from submitted field.
2. Ingestion verifies access, format, size and rate limits; saves batch to **durable queue**; only after successful write returns **202 Accepted**.
3. Consumer receives record, verifies idempotency by composite key, atomically commits events to MySQL and acknowledges message processing only after commit.
4. During MySQL unavailability messages stay in queue, backoff/retry applied; malformed messages go to DLQ and trigger investigation. Maximum message retention must be monitored.
5. If agent does not receive response, retries with same batch_id, using jittered delay. Retry creates no data duplicates.

### Read and AI path

Web API checks user permissions within tenant and reads prepared aggregates through **Redis cache-aside** with TTL and tenant-scoped versioned keys, preferably without heavy raw event operations. On Redis miss/failover only bounded fallback to MySQL permitted to avoid repeating connection pool incident. Redis does not store acknowledged batches, source of truth or durable DLQ. AI reports generated separately with concurrency limits, timeouts, token quotas and cost monitoring. Sensitive data minimization required before sending to external LLM.

## 5. Incident analysis: Monday, MySQL connection exhaustion

**Separate detailed document with diagnostics, runbook, verifiable hypotheses and fault tests:** [IR-001 — TempCore/MySQL failure](01-incident-remediation.md).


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

## 6. Option A (paid services: A1 and A2) versus B (strict OSS)

**Labels match original PDF: A — paid/managed services allowed, B — fully Open Source without paid licenses and consumed managed services.** Option **A** is represented by two infrastructure alternatives: **A1 = self-hosted OSS runtime on VMs with paid external support/backup/edge/LLM**, **A2 = Hybrid AWS managed**. Option **B** — self-operated OSS stack on unmanaged own or rented VMs, including **own LLM inference**. A1/A2 retain external paid LLM API. These are **three competing implementations of two business modes** (A paid, B free-software), not three options instead of two.

**Full set of diagrams, costs, licenses, B monetization and stages:** [ARCH-OPTIONS-002](13-paid-options-and-oss-economics.md). [S0–S5 architecture](11-stage-aware-architecture.md) describes when each component appears; **following diagrams are only S3 target**, not S0/S1. [DDD/DFD](02-ddd-and-dfd.md), [IaC](04-aws-accounts-and-terraform.md).

Shared ingest backbone: HTTPS ingress → durable queue → bounded idempotent consumer → MySQL, separate Web/API + Redis and AI reports. At S0 still **one Windows Service**, cannot split without .NET PoC.

### Option A1 — paid services: Self-hosted OSS runtime + commercial support

Keep MySQL Community, RabbitMQ quorum, Redis OSS HA, HAProxy, apps and OTel on **own/rented VMs**; do not buy RDS/SQS/ElastiCache. **Pay for external expert/operational service and SLA**: e.g. contracted DBA/on-call, managed off-site backup storage, DDoS/edge or commercial security/observability service, support of critical OSS components. External LLM API remains. "Self-hosted OSS" describes **where and with what software runtime executes**; paid services make option **A**, not B.

| Paid A1 component | Why | Responsibility boundary / risk |
| --- | --- | --- |
| DBA/HA support 8×5 or 24×7 by contract | Group Replication, slow queries, PITR, replays | Provider will not fix incorrect TempCore; on-call schedule and response confirmed by contract |
| External off-site backup / DR service | Independent failure domain from primary VMs | PII leakage, recovery delays, storage and restore drill costs |
| Managed DDoS/WAF/monitoring (if selected) | Edge protection, alerts, fewer own services | SLA/lock-in, false 429 for agents, origin protection |
| External LLM API | Avoid maintaining own GPU inference before B2C | Variable cost, privacy/retention, external rate limits |

**Stage A1:** S0 legacy VMs → S1 Linux/HA PoC and contracted SLA → S2 self-hosted staging OSS with paid service integrations → S3 own-VM HA B2B pilot + verified contractor → S4/5 B2C based on actual load. Shared HA runtime in A1 resembles B, but **part of operational burden purchased** instead of carrying it entirely ourselves.

```mermaid
flowchart LR
  AG["Agents / users"] --> LB["Self-hosted HAProxy / optional paid edge"]
  LB --> APP["Linux VM: ingest and web"]
  APP --> Q[("RabbitMQ quorum + DLQ")]
  Q --> WORK["Bounded consumers"]
  WORK --> DB[("MySQL Community cluster")]
  APP --> RC[("Redis OSS HA")]
  RC -.-> DB
  DB --> AI["Async AI job"]
  AI --> LLM["External paid LLM API"]
  SUPPORT["Paid DBA/on-call/offsite backup service"] -.-> DB
  SUPPORT -.-> Q
```

### Option A2 — paid services: Hybrid AWS (recommended for first hosted pilot)

| Need | Implementation | What we pay for / residual risk |
|---|---|---|
| Dev/QA/Demo | Existing VMs remain on-prem, synthetic/anonymized data only | Drift control and secure secret migration needed |
| Production | Separate AWS account/VPC, Windows EC2 ASG in 2 AZs for TempCore (until PoC), ALB + WAF | Windows compute and need to change TempCore for workload separation |
| Staging | Independent account and VPC, reduced RDS/Redis, integration and fault tests | Not equal to prod HA in resources, but verifies contracts |
| Queue | SQS Standard + DLQ with durable ACK, at-least-once and idempotent consumers | Retention, redelivery, undefined ordering |
| DB | RDS MySQL Multi-AZ, backup/PITR and DB connection limits | Managed HA does not fix SQL saturation and schema bugs |
| Redis | **Amazon ElastiCache Redis OSS**, 2 AZ in prod; separate single-node cache staging | Paid cache nodes, bounded SQL fallback on failover |
| Cloud CI/CD | **GitHub Actions** + OIDC/STS + GitHub Environment reviewers, one immutable artifact, SSM/AMI rollout | Incorrect IAM trust policy/failed release gates |
| DB migrations | **Expand → Migrate → Switch → Contract**, N−1/N application version compatible with expanded MySQL schema | Destructive CONTRACT only in separately approved release |
| Engineer VPN | **AWS Client VPN + Microsoft Entra ID SAML/MFA** to staging **directly in Staging account/VPC (S2)**; Network/TGW and Site-to-Site IPsec only if needed | SAML not applicable to Site-to-Site; production IAM/SSM only |
| Observability | CloudWatch + OTel, traces, logs, alerts **Golden Signals, SLO burn rates** | Metrics/logs cost; code correctness remains team's responsibility |
| Security/Logs | Separate Security/Log Archive accounts, CloudTrail/GuardDuty, IAM Identity Center | Configuring boundaries, tenant isolation and privacy |
| AI | Async job queues, token budgets, retries; Spot only for safe-to-retry worker | LLM cost and external dependency |

```mermaid
flowchart TD
  USER["Internet: desktop agents / web users"] --> ALB["Prod account: ALB + WAF / TLS"]
  ALB --> ING["EC2 ingestion ASG / 2 AZ"]
  ING --> SQS[("SQS + DLQ")]
  SQS --> CON["Bounded idempotent consumers"]
  CON --> RDS[("RDS MySQL Multi-AZ")]
  ALB --> WEB["EC2 web ASG / 2 AZ"]
  WEB --> REDIS[("ElastiCache Redis OSS / Multi-AZ")]
  REDIS -.->|"miss / bounded fallback"| RDS
  WEB --> RDS
  RDS --> AI["Async AI jobs / optional Spot"]
  AI --> LLM["External LLM API"]
  DEV["On-prem Dev/QA/Demo"] -.-> STG["Staging AWS account + separate RDS/Redis"]
  ENG["Engineer"] -->|"Entra SAML/MFA"| VPN["S2: Staging account Client VPN"]
  VPN -->|"direct VPC association; no TGW by default"| STG
  GA["GitHub Actions OIDC + approval"] --> STG
  GA -->|"STS prod role; same artifact digest"| ALB
  AUD["Security / Log Archive accounts"] -.-> ALB
```

**FinOps A2:** previous all-options calculation with Redis, Client VPN and optional TGW/Site-to-Site — **$3,278.85/month before reserve, $4,098.56 with 25% reserve**. **S3 default without TGW/Site-to-Site** at same conditional rates — **$3,145.45/month before reserve and $3,931.81 with reserve** (with staging Client VPN enabled). S0/S1/S2 and B2C have separate stages and estimates in FinOps §0; WAF/LLM/security and actual prices still require recalculation. Calculation uses *illustrative*, not AWS Pricing Calculator-verified rates; 100k B2C capacity not calculated separately. AWS Pricing Calculator, actual retention, VPN hours, Windows/RDS, security/edge and LLM require verification; if over budget reconsider pilot/service obligations, not silently disable HA. [Detailed FinOps model](../finops/2026-12-cost-model.md).

**Residual risks:** TempCore modification complexity, DB hotspots, tenant isolation, cache stampede and Redis dependency, increasing LLM and event storage cost, SQS delivery semantics, single AWS region, support budget. GitHub Actions and Entra Client VPN improve manageability but do not automatically make system resilient.

### Option B — fully Open Source, self-operated

| Need | Implementation | Risk and cost of responsibility |
|---|---|---|
| Runtime | Linux + .NET systemd, 2+ independent nodes **only after Windows dependency check**; separate ingestion/web/worker processes | Portability PoC, manual responsibility for OS, capacity, HA |
| Load balancing | 2× HAProxy, network failover, OSS TLS/WAF | Independent physical fault domains and verified VIP/DNS |
| Queue | RabbitMQ 3× quorum + DLQ/retries | Own quorum configuration, recovery and disk limits |
| DB | MySQL Community cluster/Group Replication or primary/replica after proving HA + independent backup/binlogs | Failover, split-brain prevention, restore/lock and SQL tuning |
| Redis | **Redis Open Source 8 under AGPLv3**, primary+replica and Sentinel HA | ACL/TLS, eviction, cache-miss stampede guard, legal AGPL verification |
| CI/CD | Forgejo/Jenkins, Ansible, **OpenTofu + OSS Terragrunt** (not modern BUSL Terraform) | Maintain CI runners, artifacts, secrets |
| Observability | OpenTelemetry, Prometheus/Grafana/Loki/Alertmanager | Own HA telemetry and on-call; **Golden Signals/SLO without concessions** |
| Secrets | OpenBao/SOPS and limited service identities | Unseal/rotation and availability of own store |
| Backup/PITR | Off-site encrypted backup + binlogs + regular restore drill | No managed RTO, operator must prove everything |
| Administration | Isolated OSS VPN/IdP if needed | Do not mistake remote reachability for production IAM |

```mermaid
flowchart LR
  AG["Agents / Users"] --> HAP["HAProxy pair + TLS"]
  HAP --> ING["Ingestion VM pool"]
  ING --> Q[("RabbitMQ quorum + DLQ")]
  Q --> WORK["Bounded idempotent workers"]
  WORK --> DB[("MySQL Community cluster + off-site PITR")]
  HAP --> WEB["Web/API VM pool"]
  WEB --> CACHE[("Redis OSS 8 + Sentinel")]
  CACHE -.->|"bounded cache miss"| DB
  WEB --> DB
  DB --> AI["Async AI worker"]
  AI --> LLM["Self-hosted OSS LLM inference on VM/CPU/GPU"]
  P["Prometheus/Grafana/Loki"] -.-> ING
  P -.-> DB
  P -.-> CACHE
```

**B blocker:** Windows→Linux PoC, OSS licenses CI/IaC/WAF/Redis, **replace external LLM API with self-hosted OSS inference** (OSS model/license/hardware verification). If TempCore source itself must also be open, rights holder decides separately. Merely renting unmanaged VMs does not violate B. Two existing sysadmins do not automatically become DBA/SRE, so low VM bill does not equal low TCO. [Expanded option A](03-variants-selfhosted-hybrid.md).

### Comparison of three implementations

| Criterion | A1 — paid Self-hosted OSS | A2 — paid Hybrid AWS (first choice) | B — fully OSS |
| --- | --- | --- | --- |
| Runtime | OSS on self-managed VM, contracted support/backup/edge | Windows EC2 + managed RDS/SQS/ElastiCache | OSS on self-managed Linux VM, OSS CI/IaC/IdP/WAF |
| LLM | External API | External API | Self-hosted OSS inference; separate software/model/driver audit |
| DB/queue/Redis team | Own ops + paid experts | Managed part of infrastructure, own app SRE | All HA/patch/restore/on-call own |
| What we pay for | VM + SLA/backup/edge + external LLM | AWS bill + Security/WAF + external LLM | VM/storage/bandwidth + own experts + inference compute, **without paid licenses/managed** |
| Main blocker | Money for operational SLA ≠ actual resilience | AWS bill can exceed budget and TempCore refactor mandatory | Linux portability, tool and OS licenses, local LLM quality/cost |
| Pilot in 6 months | Feasibility depends on verified contractor and .NET PoC | **Preferred** after measurements, DR/security/cost gates | Highest operational risk; NO-GO without PoC and personnel |
| B monetization | Does not apply to A1 | Does not apply to A2 | Paid OSS-support, implementation/migration, training, paid B2C tiers; [details](13-paid-options-and-oss-economics.md#4-b-monetisation-oss--free-for-customers) |

**Recommendation: A2 for limited B2B pilot, A1 as paid self-hosted alternative when VM control required, B as strict OSS path after proving Linux/AI/operational readiness.** Schedules and SLA not guaranteed by documents. A1 and B prices not confirmed by commercial quotes; A2 FinOps scenario calculation only before WAF/LLM/security. Support and freemium are proposed product models, revenue unconfirmed.

## 7. Responsibility, permissions and on-call

| Area | Who owns | Authority boundary |
|---|---|---|
| TempCore code, tenant isolation, idempotency | .NET product team + tech lead | Contracts, data correctness, application migrations. |
| Platform, IaC, CI/CD, SLO, metrics | DevOps / platform owner | Infrastructure standards, access, delivery and runbooks. |
| SQL schemas and queries (A1/A2/B) | Backend lead / application team | Own schema, queries, migrations; platform owner agrees limits and recovery. |
| MySQL availability/backup/restore | A2: platform owner + backend lead; A1/B: assigned DBA/MySQL engineer + platform owner and backend lead | A2: AWS maintains managed infrastructure, team initiates PITR/restore and verifies data; A1/B: assigned engineer switches nodes, maintains replication and recovery. A1 can engage contractor under SLA; B own staff. Backend lead verifies integrity in all options. |
| OS, VMs, network, base hosts | Two sysadmins | Host infrastructure; do not become sole owners of product incidents. |
| Release | S1: developer — Dev, QA — QA, Demo owner — Demo; TeamCity executes. S3: release owner authorizes production | Rights only to own environment, install/rollback and smoke without Jira queue. Break-glass limited and audited. |
| AI priorities and cost | Product owner | Trade-off between report quality, speed, quotas and cost. |
| On-call | Product team on-call — app; platform owner — queue/DB/cloud; sysadmins — hosts | Nighttime call only at risk of data loss, security or severe failure; noncritical AI reports next working period. |

**Release rule:** outside peak hours, canary/rolling, compatible DB migrations via **Expand → Migrate → Switch → Contract** with N−1/N compatibility, automatic code rollback without SQL downgrade. Rollback of destructive schema migration not guaranteed by default. Dev/QA get synthetic or anonymized data; production access and secrets separate.

## 8. First three migration stages

1. **Weeks 1–2: immediate risks.** Rotate secrets, remove non-anonymized dumps from Dev/QA, move backup off original VM and test restore. Add DB/.NET metrics, record known symptoms, hypotheses and RCA confidence; if historical data unavailable, continue work on internal environments. Plan reproducible burst/DB outage test at S2 and document runbook. Assign incident owner.
2. **Weeks 3–8: reproducibility and release control.** Give Dev/QA/Demo self-service TeamCity deploy/rollback on current Windows VMs: immutable build, environment config, smoke, permissions on own environment. QA independently installs and rolls back build; measure lead time against 1–2 days. For A2 — AWS foundation/OIDC without app runtime, cloud staging deploy only S2, prod S3. For A1/B — Linux/OSS PoC; B replaces legacy CI with OSS target. [Process](14-legacy-windows-delivery.md).
3. **Months 3–6: hosted B2B pilot.** Extract ingestion → durable queue → bounded idempotent consumers; isolate web and AI jobs. Launch small tenant group, test load, tenant isolation, backup recovery, queue and on-call. After criteria passed gradually expand audience.

**Do not migrate all 200 B2B customers at once.** Existing boxed installations continue operating. Perform switches outside peak time unless zero-downtime migration proven.

## 9. Acceptance criteria

- Load for one hour: **1 million events/hour**, plus separate Monday burst and client retry scenarios. No acknowledged events lost in *tested scenarios*; queue age after peak decreases to agreed threshold.
- Consumer stopped, app VM rebooted, MySQL unavailable 15–20 min: ingestion works while queue can persist messages; after recovery no duplicate records.
- Poison message: bounded retries, message to DLQ, alert; other tenants served.
- Two tenants with overlapping identifiers: no foreign data reads/writes; production secrets and original customer dumps absent in non-prod.
- Isolated MySQL recovery from backup + binlogs/PITR within accepted RTO/RPO; alert reaches assigned engineer and includes runbook.
- Delivery rehearsal: version-bound build, automated deployment, health probes, application rollback; DB migration checked separately.

**Additionally [TC-024](../../specs/001-hosted-foundation/spec.md#tc-024)–[TC-028](../../specs/001-hosted-foundation/spec.md#tc-028):** Entra SAML Client VPN with negative tests of prod routes; GitHub Actions OIDC repo/environment IAM restrictions and immutable digest; Redis failover/cache-miss stampede without DB overload; N−1/N DB migration matrix; **four Golden Signals by user paths** and tested SLO/error-budget alerts. Exact p95 latency, backlog drain, error budget and budget/tenant thresholds determined by load test; see [SDD](../../specs/001-hosted-foundation/spec.md).

## 10. What I actually did: confirmed CV examples

> **Infrastructure as Code.** I created multi-account AWS infrastructure using reusable AWS CDK components. Deployment of new environment reduced **from weeks to hours**. Hence I prioritize reproducible provisioning and CI/CD over manual VM operations here.

> **Cost optimization.** In different projects I reduced AWS expenses **by up to 40% and up to 50%**. Here I would not purchase servers based on "100,000 users": first measure activity, batch size and retention, then choose smallest option meeting SLO.

> **Cross-team delivery.** I coordinated an IaC group of five engineers. Therefore I separately describe authority boundaries of .NET developers, platform and sysadmins, so DevOps does not become only person capable of release or incident investigation.

**My strengths:** **Infrastructure as Code (IaC)** — reproducible modular AWS infrastructure and lifecycle automation; **creating and practically using AI tools** for engineering tasks. AWS architecture, CI/CD, Security, FinOps and observability are related competencies. Also used Microsoft Entra ID SSO and GitHub Actions (confirmed by CV); SAML for VPN and backward-compatible DB migration experience clarified separately by candidate. TempCore code changes need .NET team participation; retention and data minimization need business owner and privacy owners.

## 11. What we deliberately do not design

- Full transition to microservices, Kafka/event-sourcing and Kubernetes for their own sake: necessity not proven, schedule limited.
- Replacing/sharding MySQL before analyzing queries, indexes and actual data growth.
- Own LLM hosting deferred only for A1/A2 with external API: quotas and transparent cost first. In B local OSS inference, licenses and quality/cost PoC mandatory at S1/S2, otherwise B pilot NO-GO.
- Full B2C billing and marketing: next product stage.
- Zero downtime/zero loss promises in regional disaster without funded cross-region DR.

## Appendix: client diagnostics, distributed tracing and GenAI observability

**New proposed layer absent from original assignment data:** desktop agent remains time-tracking client, while **server-side** AI Reports calls LLM. Therefore do not depict reasoning/tool traces of local AI agent absent in PDF.

- Activity data: windows/URLs/times → business channel with durable ACK and MySQL.
- Client technical diagnostics: sync latency/errors, local pending batches, version and update problems → separately via authenticated diagnostics API and private Collector; PII allowlist, sampling, retention.
- Distributed tracing: W3C trace context from client sync attempt, then ingress/SQS consumer/SQL with span links, stable batch_id and no trust of user traceparent as identity.
- GenAI server telemetry: model, template, latency, errors, retries, token usage, report costs and readiness; **do not store raw prompts/outputs by default**.
- **Stages:** S0 existing on-prem logs; S1 contract/PoC; S2 Staging and synthetic traces; S3 minimal B2B pilot; S4 cohorts/evals; S5 sampling+scale+FinOps. Diagnostics failure does not affect business ACK.

**Full document with DFD and different S0–S5 topologies:** [OBS-CLIENT-001](12-client-and-ai-observability.md). **SDD:** [TC-029—TC-032](../../specs/001-hosted-foundation/spec.md). **Stage inventory:** [ARCH-STAGES](11-stage-aware-architecture.md).

## 12. Conclusion and interview presentation structure

**Choose A2 — Hybrid AWS for first hosted release.** Reduces operational risk while team resolves actual coupling of TempCore functions. Main improvement is not service names but **reliable event acknowledgement, controlled asynchronous processing, isolation of reads and AI, observability, verifiable recovery and clear owners**.

5–10-minute presentation plan:
1. **Problem (1 min):** from separate on-prem installations to common production; Monday incident becomes all customers' problem.
2. **Assumptions/figures (1 min):** 278 events/s ≠ 278 HTTP RPS; need concurrency, batch size, retention.
3. **Architecture/incident (3 min):** ingress, durable queue, bounded consumers, idempotency, separate workloads, alerts/rollback.
4. **A vs B (2 min):** A1 paid self-hosted with support; A2 managed AWS; B strict OSS bears own DB/queue/AI/on-call; TempCore Linux compatibility constraint for A1/B.
5. **First steps and weaknesses (1–2 min):** security/backup/monitoring → independent TeamCity deploy/rollback by QA on existing Windows VMs → S2 fault/load test → limited pilot; explicitly name risks and boundaries.

If inputs change:
- **LLM within budget:** report limits and economics become P0.
- **All 100,000 concurrently active:** load scenario ≥3,333 RPS, possibly 10,000 in burst; queue does not make ingress infinitely scalable.
- **TempCore cannot change:** cannot honestly promise full failure isolation; need compatible ingestion adapter or explicit SLO reduction.
- **Strict zero-loss including regional failure:** need separate log/archive, cross-region DR or verified local agent buffer, changing cost and complexity.

---

## Documents for specification-driven development (SDD)

- [PRD-01: hosted B2B and reliable event ingestion](../prd/01-hosted-b2b.md)
- [PRD-02: operational readiness and releases](../prd/02-production-readiness.md)
- [SDD specification](../../specs/001-hosted-foundation/spec.md)
- [Technical plan](../../specs/001-hosted-foundation/plan.md)
- [Verifiable tasks](../../specs/001-hosted-foundation/tasks.md)
- [Question and assumption register](../QUESTIONS.md)
- [Shared glossary](../GLOSSARY.md)
- [ADR-0001: platform choice](../adr/0001-managed-vs-oss.md)
- [IR-001 incident analysis](01-incident-remediation.md)
- [DDD and DFD](02-ddd-and-dfd.md)
- [Self-hosted and hybrid AWS diagrams](03-variants-selfhosted-hybrid.md)
- [AWS accounts, VPN, Terraform/Terragrunt](04-aws-accounts-and-terraform.md)
- [AWS Client VPN + Microsoft Entra SAML](08-identity-and-vpn.md)
- [TeamCity self-service deployment Windows Dev/QA/Demo (S0–S1)](14-legacy-windows-delivery.md)
- [GitHub Actions OIDC, DB migrations Expand/Migrate/Switch/Contract](09-github-actions-and-db-migrations.md)
- [Redis OSS / Amazon ElastiCache](10-redis-role-and-failure.md)
- [Golden Signals, SLI/SLO and autoscaling](05-observability-autoscaling.md)
- [FinOps and Spot calculations](../finops/2026-12-cost-model.md)
- [GrillMe and Grill With Docs design skills](../../../.agents/SKILLS-SOURCE.md)

### Approval status

This is **an architectural proposal for a training scenario**, not deployed product. PRD and SDD contain verifiable criteria, but owner approval, TempCore source, actual metrics, load-test reports and acceptance evidence are absent. Unknown decisions listed in question register; original document expressly permits explicit assumptions instead of interviewer answers.

Design skills from `Hybrid-RAG` added to `.agents/skills/` with license and provenance. This is **installation for agents that discover skills in repository**, not confirmation of their registration in ChatGPT UI or execution of interactive GrillMe round.

**Technology verification references:** [SQS Standard](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues.html), [RDS Multi-AZ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html), [AWS Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/run-command.html), [.NET Worker Services](https://learn.microsoft.com/en-us/dotnet/core/extensions/workers).
