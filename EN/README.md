# TempCompany — an infrastructure design proposal for the Brokeree exercise

> **English editorial edition · 2 December 2026.** This is a proposed design, not an already deployed platform, a verified service-level agreement (SLA), or a confirmed AWS quote. The primary presentation should take roughly 5–10 minutes; the linked documents provide the evidence, trade-offs and engineering detail.

**Read next:** [Incident and remediation](docs/architecture/01-incident-remediation.md) · [The complete system design](docs/architecture/00-full-system-design.md) · [Stage-by-stage architecture](docs/architecture/11-stage-aware-architecture.md) · [Cost model](docs/finops/2026-12-cost-model.md) · [One-year roadmap](docs/roadmap/00-year-plan.md) · [Acronyms explained](docs/ABBREVIATIONS.md) · [Русская версия](../RU/README.md).

## 1. The problem I am solving

TempCompany has roughly **200 on-premises business customers** and approximately **8,000 end users**. It wants to operate its own hosted B2B service within about six months, then offer a freemium B2C service targeting around **100,000 active users within a year**. The indicative infrastructure budget is only a few thousand US dollars per month.

Today, TempCore is a single **.NET Windows Service** responsible for desktop-agent ingestion, the web dashboard and AI-generated reports. The company's four existing Windows virtual machines run development and test environments. MySQL backups reside on the same host as the database; non-production copies contain sensitive customer activity data and secrets. Deployments involve Jira hand-offs and interactive RDP, with a **one-to-two-day delay**.

Crucially, the Monday outage described in the exercise happened **on a customer's packaged installation**, not in a hosted production environment that already exists. MySQL connection resources were exhausted and all three business paths became unavailable. We do not have enough evidence to assert one specific root cause.

My priorities are therefore: **protect customer data and establish recovery → give developers and QA reliable self-service deployments on the existing VMs → isolate ingestion, web access and AI work → launch a tightly controlled hosted pilot**.

For the first pilot, I lean towards **A2: paid Hybrid AWS**. A small team would otherwise have to build and operate a highly available MySQL cluster, message broker, Redis and an inference stack at the same time. This is a conditional choice, not a blanket endorsement of managed services. Capacity, recoverability, security, cost and actual on-call coverage must be tested.

## 2. What changes after the MySQL incident

The symptom was exhausted connection capacity. Possible explanations include a saturated ADO.NET client pool, MySQL \`max_connections\`, slow SQL, long-lived transactions, lock contention or a retry storm. We would work with the customer's administrator to recover whatever evidence still exists, record confidence and unknowns, and run a reproducible fault test on company-controlled infrastructure. Missing historical logs do **not** prevent the rest of the safety work.

The **target design from S3**, not the current installation, separates the path that accepts events from the path that processes them:

```mermaid
flowchart LR
  A["Desktop agents"] --> I["HTTPS ingestion"]
  I --> Q[("Durable event queue")]
  Q --> C["Bounded, idempotent consumers"]
  C --> D[("MySQL")]
  U["Web users"] --> W["Web/API"]
  W --> D
  W --> R[("Redis cache")]
  R -.->|"bounded cache miss"| D
  W --> J["Asynchronous AI jobs"]
  J --> L["LLM"]
  J --> D
```

An HTTP success response is sent **only after the queue confirms durable storage**. Consumers remove a message **only after the MySQL transaction commits**. Tenant, agent and event identifiers support de-duplication, while separate resource pools and bounded consumers protect database capacity. If MySQL goes down, the queue buffers work within its storage and retention limits; when these limits are reached, ingestion must fail explicitly rather than acknowledge data it may lose. Redis is a cache, not the source of truth. A point-in-time database restore must be reconciled against already acknowledged/deleted queue messages; zero loss cannot be promised without a recovery/replay design.

**Release gate:** test a traffic burst and **15–20 minutes of MySQL unavailability**, then reconcile acknowledged batch/event identifiers against stored records, confirm that no duplicates or gaps occur *in this test*, measure queue drain time, and verify that an accountable engineer receives the alert. Failure blocks the S3 pilot. See [the incident runbook](docs/architecture/01-incident-remediation.md) and acceptance criteria [TC-002](specs/001-hosted-foundation/spec.md#tc-002), [TC-003](specs/001-hosted-foundation/spec.md#tc-003), [TC-006](specs/001-hosted-foundation/spec.md#tc-006), [TC-013](specs/001-hosted-foundation/spec.md#tc-013), [TC-036](specs/001-hosted-foundation/spec.md#tc-036).

### Do not size the system from the wrong number

| Scenario | Calculated flow |
| --- | ---: |
| 1,000,000 events in the peak hour | **277.8 events/s averaged across that hour** |
| Ten events per HTTP batch at that hourly event rate | **27.8 HTTP batches/s** |
| 100,000 simultaneously connected/active agents sending every 30 seconds | **3,333 HTTP batches/s** |
| Ten events per batch in that last scenario | **120 million events/hour** |

**100,000 active users is not the same as 100,000 concurrent agents.** Measure concurrent agents, batch sizes and payloads, burst/retry patterns, MySQL writes/s, retention, queue age and p95/p99 latency. Only then choose EC2/VM capacity and database sizing. [Capacity model](docs/architecture/00-capacity-and-system-design-checklist.md) · [TC-018](specs/001-hosted-foundation/spec.md#tc-018).

## 3. The exercise's A and B options — with an important distinction

The original assignment calls **A paid services** and **B entirely open-source software**. We retain those letters. A is split into **A1** and **A2**, because self-hosting an OSS runtime does not prevent a company from buying professional support.

| Decision | **A2 — paid Hybrid AWS (preferred pilot)** | **B — strictly self-operated OSS** |
| --- | --- | --- |
| Where it runs | Dev/QA remain on existing VMs; AWS staging at S2, isolated production account at S3 | Separate self-hosted/unmanaged VMs; Linux/.NET portability requires a proof of concept |
| Event storage | SQS and dead-letter queue, RDS MySQL Multi-AZ, ElastiCache Redis HA at S3 | RabbitMQ quorum/DLQ, MySQL Community HA, Redis OSS HA, own backups and failover |
| Infrastructure delivery | Terraform/Terragrunt, GitHub Actions with OpenID Connect (OIDC), Systems Manager, Entra Client VPN for staging if justified | OpenTofu/Terragrunt, OSS CI and identity/VPN tooling |
| Security and operations | AWS or Cloudflare WAF, IAM/SCP, CloudTrail/GuardDuty, CloudWatch/OpenTelemetry | OSS proxy/WAF, Prometheus/Grafana/Loki/OpenTelemetry, in-house patching and on-call |
| AI | External LLM API with data-protection review and quotas | Self-hosted OSS model **and** permitted OSS inference stack with verified licence, quality and cost |
| Principal risk | AWS spending, vendor dependence and a required TempCore refactor | Linux compatibility, OSS/AI licence and capacity proof, much greater day-two operational work |

**A1**, the fallback inside paid option A, keeps MySQL/RabbitMQ/Redis on the company's VMs but **buys** DBA/on-call, off-site backup, protection, support or external LLM services. It is not the same as strict B. [Full A1/A2/B comparison](docs/architecture/13-paid-options-and-oss-economics.md) · [ADR-0001](docs/adr/0001-managed-vs-oss.md) · [TC-033](specs/001-hosted-foundation/spec.md#tc-033), [TC-034](specs/001-hosted-foundation/spec.md#tc-034).

### Costs: comparable scope before making a claim

For one limited S3 pilot, match the number of users and reports, concurrency, storage retention, RPO/RTO, support coverage and staging+production scope in all comparisons.

| Item | A2 Hybrid AWS | B strict OSS |
| --- | ---: | ---: |
| Illustrative direct monthly resources before AI | **$3,145.45**, incomplete: WAF, some security, EBS, transfer, support remain to price | **$1,040–$3,060** for VMs/storage/traffic/off-site, subject to staging/shared coverage |
| Operating staff | \`H_A2 × hourly rate\`, **not zero** | 40–100 extra hours × $45–90 = **$1,800–$9,000**; avoid double counting |
| AI | Reports × attempts × input/output tokens × supplier rates | Reports × attempts × compute time/rate **plus** provisioned idle capacity, energy/storage and comparable quality |
| Incomplete subtotal before AI | **$3,145.45 + labour** | **$2,840–$12,060**, plus any uncounted staging/shared resources |
| Comparable total cost of ownership | **Unknown until measurement and quotes** | **Unknown until self-hosted inference is measured** |

The A2 resource estimate plus a hypothetical 25% contingency is **$3,931.81**. If the indicative spending cap were **$4,000**, that leaves just **$68.19**, before missing items. This is an argument for limiting the pilot, checking AWS Pricing Calculator and AI usage, and obtaining approval — *not* for removing HA or security without saying so. Revenue from paid OSS support is not deducted from infrastructure costs. [Full FinOps assumptions and formulas](docs/finops/2026-12-cost-model.md) · [TC-016](specs/001-hosted-foundation/spec.md#tc-016).

## 4. First three steps and the rest of the year

| Stage | What we can actually demonstrate |
| --- | --- |
| **S0 — weeks 1–2** | Rotate secrets, replace real customer dumps with safe fixtures, move backups off-host and perform a restore, instrument .NET/MySQL, document the customer's historical incident honestly. Start the existing TeamCity deployment proof of concept. **No AWS workload yet.** |
| **S1 — weeks 3–8** | Developers and QA can deploy and roll back immutable builds to *their own* Windows environments without waiting for RDP. Environment-specific permissions, smoke tests and audit trail are in place. For A2, create only the minimal AWS foundation and OIDC roles. For A1/B, test Linux compatibility; for B, verify the strict OSS/AI path. |
| **S2–S3 — months 3–6** | S2 staging: test separate ingestion, queue, SQL, diagnostics and failure handling on synthetic data. A2 starts with single application capacity, RDS Single-AZ and single-node Redis — **not high availability**. S3 introduces the selected production HA topology, a small B2B cohort and signed security/DR/budget/on-call gates. |
| **S4–S5 — months 7–12** | B2C beta cohorts, freemium and tenant quotas, AI unit economics, then scale only when measured. Cell architecture, TGW and multi-region DR require separate evidence and approval. |

Existing on-premises environments continue to use **TeamCity**, while cloud deployments in A2 use **GitHub Actions OIDC**. Database migrations must follow Expand → Migrate → Switch → Contract, supporting the current and previous application versions during the migration. Binary rollback is not a promise of an automatic SQL downgrade. The 200 boxed customers are not migrated in one go. [Legacy Windows delivery](docs/architecture/14-legacy-windows-delivery.md) · [Year roadmap](docs/roadmap/00-year-plan.md) · [TC-027](specs/001-hosted-foundation/spec.md#tc-027), [TC-035](specs/001-hosted-foundation/spec.md#tc-035).

## 5. Who is responsible

Developers, QA and the demo owner deploy only to their authorised environments. A release owner approves production promotion; a pipeline executes it. The .NET lead owns SQL schema, application behaviour and correctness. Under A2, AWS operates the managed database service, but **the team still owns restoration and data validation**. Under A1/B, a named DBA also manages topology and failover, with optional contracted support in A1. A real production on-call rota must exist; a diagram cannot substitute for staffing.

Observability uses latency, traffic, errors and saturation; separate ingestion from AI deadlines; scale consumers by queue backlog *with a MySQL connection limit*, not blindly by CPU. Desktop technical diagnostics are separate from employee activity. AI traces must not capture raw URLs, window titles or prompts. [Operational metrics](docs/architecture/05-observability-autoscaling.md) · [Client and GenAI observability](docs/architecture/12-client-and-ai-observability.md).

## 6. My relevant experience and what I would not claim

**Infrastructure as Code (IaC) is my strongest discipline.** I have designed reusable AWS CDK components across accounts, taking environment provisioning from weeks to hours; I have coordinated a five-person IaC group and used Terraform and Ansible. I also build and use AI tools for engineering work. On previous projects I have reduced AWS costs by up to 40–50%, but I do not attribute an unverified mechanism to that result. Terragrunt is a **proposal here**, not an invented item of production experience.

I am deliberately **not** starting with Kubernetes, blanket microservices, MySQL sharding, multi-region active-active or local LLM hosting for A1/A2. Those choices require evidence. Strict B, however, **does require** a viable self-hosted OSS AI path. The most fragile assumptions are splitting TempCore, MySQL throughput, point-in-time recovery/replay, AI quality and cost, and genuine on-call coverage.

This material was prepared with AI-assisted analysis and editing. The load, disaster recovery and security tests, real pricing and official AWS Well-Architected review **have not been run**. [The acceptance specification — TC-001 through TC-036](specs/001-hosted-foundation/spec.md) · [Engineering tasks](specs/001-hosted-foundation/tasks.md). Any time-limit claim for the exercise must be based on the candidate's actual time, not invented from repository metadata.
