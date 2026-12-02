# Incident IR-001 — TempCore and MySQL outage after synchronisation

> **The main point first.** This document does not claim that the cause of the MySQL outage has already been found. It shows how to distinguish a shortage of connections from slow queries and how to restore service safely.
>
> **Language:** English · [Русская версия](../../../RU/docs/architecture/01-incident-remediation.md) · [Acronyms explained](../ABBREVIATIONS.md). The technical calculations and open questions below retain their original values.


**Status:** proposed investigation and runbook. **Source:** fictional Brokeree exercise, p. 2. **Priority:** P0 before hosted launch. **Related requirements:** [TC-002](../../specs/001-hosted-foundation/spec.md#tc-002), [TC-003](../../specs/001-hosted-foundation/spec.md#tc-003), [TC-006](../../specs/001-hosted-foundation/spec.md#tc-006), [TC-012](../../specs/001-hosted-foundation/spec.md#tc-012), [TC-013](../../specs/001-hosted-foundation/spec.md#tc-013), [TC-015](../../specs/001-hosted-foundation/spec.md#tc-015), [TC-017](../../specs/001-hosted-foundation/spec.md#tc-017). **Date:** 2026-12-01.

## 1. What the exercise actually tells us

On Monday, desktop agents at a large **on-premises B2B customer** synchronised activity accumulated over the weekend. The exercise says that MySQL ran out of connection-pool capacity. **Both TempCore instances became unresponsive**, so event ingestion, the web dashboard and AI reports were all unavailable. An engineer investigated over Remote Desktop Protocol (**RDP**) for about **40 minutes** before the service was restarted. An explanation for the outage emerged only about a week later. There were no centralised logs, metrics or alerts.

### Whose servers failed — and why that matters

This happened on **one customer's packaged installation**, not on TempCompany's development, QA, demo or database virtual machines (VMs). The facts about TempCompany's internal demo/test environment — its roughly 300 GB database and a MySQL dump stored on the same machine and the absence of a standby replica — **must not be attributed to the customer installation without evidence**.

TempCompany does not automatically have authority to change the customer's MySQL settings, kill sessions, stop their desktop agents or capture process dumps. The first operational step is to contact the customer's administrator, agree on access and a diagnostic window, and preserve any remaining evidence **before another restart**. A compatible change can then reach the packaged product through its normal quarterly release or a separately approved hotfix.

The existing boxed customers continue operating independently of a future hosted service. The hosted version, however, can expose multiple customers to **one shared failure**. That is why the architectural protections below must be tested before the S3 production pilot.

**The exact root cause is not established by the exercise.** In particular, we cannot tell whether MySQL reached \`max_connections\`, the application exhausted an ADO.NET connection pool, queries or transactions ran for too long, locks blocked progress, connections leaked, the .NET thread pool became starved, or retries amplified the burst.

## 2. Diagnostic decision table

| Possible cause | Evidence to collect | Why it matters | How we fix it — in plain English |
| --- | --- | --- | --- |
| **H1. MySQL reached its server-side connection limit** | \`Threads_connected\`, \`Max_used_connections\`, \`max_connections\`, "Too many connections" errors and \`SHOW FULL PROCESSLIST\` | Shows whether the database itself was at its connection limit | Identify which workloads hold too many connections; release unnecessary ones and cap concurrent requests. Increase MySQL's limit **only if** memory and workload capacity support it. |
| **H2. TempCore exhausted its .NET connection pool** | Connection strings, \`Max Pool Size\`, connection wait/timeout errors, concurrent request counts and thread stacks | The two TempCore instances may consume the connection budget even when MySQL is not at its own limit | Fix code so connections are returned promptly, choose sensible pool sizes and limit the number of simultaneous database operations. |
| **H3. Slow SQL queries or long transactions** | Slow-query log, lock waits, \`EXPLAIN\`, \`performance_schema\` | Slow or blocked queries hold connections for longer, even when request volume is modest | Improve queries and indexes, shorten transactions and remove unnecessary long-running locks. |
| **H4. Uncontrolled replay after the weekend** | Number of active agents, batch size, HTTP requests per second, events per request, retries and database writes | A sudden burst and synchronised retries can overwhelm the database | Make agents retry with increasing delays and random jitter; limit intake and worker concurrency on the server, with an appropriately durable queue buffering accepted batches. |
| **H5. Web, ingestion and AI share one process or resource pool** | Thread counts, connection use per web/ingestion/AI path, application/request logs | One overloaded function can make every product feature unavailable | Separate ingestion, web access and AI reporting into independently constrained processes or workloads, so one busy path cannot consume all database connections or threads. |

Collection requires the customer's approval and least-privilege access. Useful **read-only MySQL checks** include \`SHOW GLOBAL STATUS LIKE 'Threads_connected'\`, \`SHOW GLOBAL STATUS LIKE 'Max_used_connections'\`, \`SHOW VARIABLES LIKE 'max_connections'\` and \`SHOW FULL PROCESSLIST\`. Process lists, dumps and logs can themselves contain personal activity data or secrets: collect and share them under an approved security and audit procedure.

### What the incident team does on the customer's server

| Order | Who is involved | Action and evidence |
| --- | --- | --- |
| **1. Detect and classify** | Support/on-call .NET engineer and the customer administrator | Record when the problem began and whether ingestion, dashboard and reports are affected; open the incident ticket and communication channel. At S0 there may be no automatic alert, so the customer may be the first to report it. |
| **2. Preserve evidence** | Customer administrator authorises access; .NET and DevOps assist | **Before restarting:** collect thread stacks, connection statistics, slow SQL, transaction/lock state and available agent retry-buffer evidence. Choose a fix based on the findings, not another blind restart. **Do not paste personal data, URLs, window titles, passwords or API keys into Jira/chat.** |
| **3. Contain the failure** | Backend owner and customer's database administrator (**DBA**) | Where supported by the boxed product and approved by the customer, reduce ingestion concurrency, pause heavy AI jobs and bound retries/batch sizes. Never return a false success response for unsaved events. |
| **4. Restore the service** | Customer DBA/administrator and backend owner | Address blocking queries, transactions or connection pools where possible. A controlled restart is a **fallback for service restoration**, not proof that the underlying defect is fixed. Confirm MySQL and TempCore health afterwards. |
| **5. Reconcile and review** | Backend team, quality assurance (**QA**) and customer | Compare accepted and stored events using event/batch identifiers **if those identifiers exist**. Verify dashboard and AI recovery, produce an agreed root-cause analysis (**RCA**) and decide whether a compatible hotfix or safety guard is needed. |
| **6. Prevent a repeat in the hosted service** | Product owner, .NET and DevOps; must be checked before S3 | At **S2 staging**, test duplicate-safe event retries, queue operation and limits on MySQL concurrency. Simulate queue and database outages and exercise recovery. Name an incident owner, enable metrics/alerts and write a runbook. **Test failover and actual data-loss limits** rather than promising them on paper. |

### Step 2 — which tools capture evidence before a restart?

| What we inspect | Tool and purpose | Likely corrective action if confirmed |
| --- | --- | --- |
| Stuck threads and call stacks | **ProcDump** captures a Windows process dump; **dotnet-dump** may be available for a compatible .NET runtime | Locate the blocking code path, remove deadlocks or resource leaks. |
| CPU, RAM and thread pressure | **Windows Performance Monitor (PerfMon)** and **Process Explorer** show process resource usage and trends | Reduce uncontrolled concurrency and fix exhausted resources. |
| Connections and running SQL | **MySQL \`SHOW GLOBAL STATUS\` and \`SHOW FULL PROCESSLIST\`** show connection use and current work | Correct connection-pool handling or optimise slow queries. |
| Transactions and locks | **MySQL \`performance_schema\` and \`SHOW ENGINE INNODB STATUS\`** show waits, locks and transaction state | Keep transactions shorter and improve indexes or operation ordering. |
| Agent queue and retry behaviour | **Local desktop-agent log/buffer, if implemented**, shows backlog, retries and the last successful upload | Add bounded exponential backoff with jitter and verify batch durability. |

**Handle evidence carefully.** Dumps and process lists can expose SQL parameters, application secrets and personal activity data. Collect them only with the customer's approval, restrict access to the originals, and redact excerpts before sharing them in tickets or chat. Whether \`dotnet-dump\` and a durable agent buffer are actually available must be checked against the installed runtime and agent version.

### Step 6 — what does "preventing the hosted incident" mean in practice?

**S2** is the AWS staging/architecture-validation stage (months 3–4); **S3** is the limited hosted B2B production pilot (months 5–6). The following are **planned tests and deliverables, not completed work**.

| Measure | What we actually do | How we prove it works |
| --- | --- | --- |
| **Idempotency and durable acknowledgement (ACK)** | Return "accepted" only after a batch is durably stored in the queue. If an agent submits the same batch again, MySQL must not contain duplicate activity records. | Interrupt the connection after upload, retry using the same stable batch identifier, and reconcile acknowledged events with stored rows. [TC-002](../../specs/001-hosted-foundation/spec.md#tc-002), [TC-003](../../specs/001-hosted-foundation/spec.md#tc-003). |
| **Bounded consumers** | Set a maximum on active queue workers and database operations, with a connection budget per workload. | Generate a traffic burst and observe worker count, connections, waits and processing rate. More workers must not saturate MySQL uncontrollably. |
| **Database outage** | While MySQL is unavailable, the durable queue retains already accepted work **within its capacity and retention limits**. Consumers resume after recovery. | Make MySQL unavailable for **15–20 minutes**. Check queue depth, retries and absence of duplicate rows in the test. [TC-006](../../specs/001-hosted-foundation/spec.md#tc-006). |
| **Queue outage** | If the queue cannot confirm durable storage, the API **must not claim success**. The desktop agent needs a compatible retry contract. | Disable the queue and verify an error rather than a false 2xx acknowledgement. [TC-017](../../specs/001-hosted-foundation/spec.md#tc-017). |
| **Incident owner** | Name the person who receives the alert, coordinates diagnosis and brings in .NET, DevOps or the DBA as needed. | Run an incident drill and record who was paged, who made decisions and how long recovery took. |
| **Telemetry and alerting** | Monitor MySQL connections, slow SQL, API failures, queue depth and oldest-message age, plus consumer errors. | Trigger test thresholds and confirm that the alert reaches a real on-call engineer. [TC-012](../../specs/001-hosted-foundation/spec.md#tc-012). |
| **Runbook** | Write a usable incident procedure covering diagnosis, safe load reduction, recovery and data reconciliation. | Have an engineer perform the recovery exercise **using the runbook**, not ad-hoc RDP exploration. [TC-015](../../specs/001-hosted-foundation/spec.md#tc-015). |
| **Failover** | Check whether a standby database or redundant service instance can take over when the primary fails, and what users experience. | Simulate instance or availability-zone failure; measure interruption and validate data integrity. |
| **Recovery Point Objective (RPO)** | Agree how much *recent data* the business can afford to lose during a serious failure. An illustrative **15-minute RPO** is a data-loss window, **not repair time**. The repair-time objective is **Recovery Time Objective (RTO)**. | Restore MySQL from backup and logs. Measure actual data loss and time to recover. Also check work already deleted from the queue after SQL commit: restoring an old database copy **does not guarantee zero data loss**. [TC-013](../../specs/001-hosted-foundation/spec.md#tc-013). |

**The S2 exit evidence:** reproducible load results, restore and incident-drill reports with real measurements. Only then can the product owner decide whether to proceed with S3. If tests fail, **do not declare the pilot ready**.

Do **not** promise no data loss on an existing agent whose local buffer, stable identifiers and retry behaviour have not been verified. Do **not** kill MySQL sessions indiscriminately or raise \`max_connections\` without understanding memory use, SQL waits and the likely cause.

## 3. Immediate actions before any architectural refactor

1. **Assign an incident commander/owner.** Record affected features, timing and what is known about missing or stuck events. Freeze unrelated releases.
2. **Preserve evidence before another restart.** Capture thread and connection statistics, slow SQL, transaction state and agent retry-buffer evidence. Keep URLs, window titles, personal data and secrets out of shared logs.
3. **Reduce load carefully.** If the client supports it and the customer's administrator approves, lower sync concurrency, pause scheduled AI reports and spread retries using random jitter. Do not assume the desktop agent buffers events indefinitely.
4. **Investigate database pressure.** Check waits and long-running transactions; intervene selectively. A blanket restart or a larger connection limit may make things worse if the underlying queries still hold resources.
5. **Reconcile the result.** Where IDs are available, compare transmitted/accepted batches with stored MySQL records, confirm web/AI recovery and write an evidence-based postmortem.

## 4. Target architectural correction — hosted design, not today's boxed product

```mermaid
flowchart LR
  A["Desktop agents"] --> G["Ingestion: authentication, tenant, batch limits"]
  G -->|"ACK only after durable write"| Q[("Durable event queue")]
  Q --> C["Idempotent consumers with bounded concurrency"]
  C --> DB[("MySQL")]
  W["Web API / dashboard"] --> DB
  L["AI report jobs"] --> DB
  L --> EX["External LLM"]
  DB -.-> OBS["Metrics and alerts"]
  Q -.-> OBS
  G -.-> OBS
```

- **Delivery:** the API acknowledges a batch only after durable queue storage. A consumer acknowledges/deletes a queue message only after the MySQL transaction commits. A tenant/agent/event unique key and transactional writes make retries safe.
- **Workload isolation:** ingestion, web and AI jobs run as separate workloads with their own connection budgets, timeouts, concurrency caps and overload handling (**backpressure**).
- **Tenant fairness:** quotas and random retry jitter prevent one large customer from consuming everyone's capacity. The queue smooths bursts; it does **not** make MySQL throughput infinite.
- **Failure:** accepted events remain queued during a database outage subject to queue limits. If the queue itself cannot accept work, the API reports failure — not a misleading HTTP 202.
- **Disaster recovery (DR) caveat:** messages deleted after a successful SQL commit may be absent from an older restored database. A zero-loss claim during regional failure requires an independent event archive/replay mechanism or a different approved RPO.

### The MySQL connection budget

As a starting design bound:

\[
\sum (\text{workload instances} \times \text{maximum application pool size}) + \text{administrative reserve}
\leq \text{safe MySQL connection budget}
\]

This is an upper bound, **not** an assumption that all connections are permanently used. Measure CPU, input/output operations per second (**IOPS**), queries, transaction duration and waits, then allocate separate connection limits for web, ingestion consumers and AI. Raising \`max_connections\` alone does not fix bad queries or unbounded application work.

### Do not let Redis cause the next database outage

In either deployment option, Redis is a **read cache and short-lived rate-limit counter store**, not the durable event queue or the system of record. Redis failure or mass key eviction can drive a sudden wave of cache misses back to MySQL (a **cache stampede**).

Use capped database fallback, limited concurrent SQL requests, explicit key time-to-live (**TTL**) and versioning, and bounded timeouts. Monitor Redis cache misses alongside MySQL connection-pool waits to identify this failure mode before it becomes widespread HTTP 5xx.

## 5. Metrics, alerts and action

Apply the **four Golden Signals** — latency, traffic, errors and saturation — separately to ingestion, queue-to-SQL processing, web/Redis, AI reporting and network access.

Dashboards and alerts should include database connections and application pool waits; slow queries, long transactions and locks; ingestion requests per second (**RPS**), errors and p95 latency; queue depth and oldest-message age; dead-letter queue (**DLQ**) volume; backlog drain rate; worker restarts and retry storms.

Initial alarm thresholds are **proposals**, not agreed service-level agreements (**SLAs**). Tune them with a load test. Every critical alert must identify an accountable owner and link to a dashboard and runbook.

## 6. Required failure-injection tests

| Test ID | What we simulate | Acceptance condition |
| --- | --- | --- |
| **IR-01** | Weekend backlog and parallel agent synchronisation | Already accepted events are retained; when capacity runs out, the API fails explicitly. |
| **IR-02** | MySQL unavailable for 15–20 minutes | Durable acknowledgements continue while queue capacity remains; backlog is processed after the database recovers. |
| **IR-03** | Consumer fails after SQL commit but before queue acknowledgement | Redelivery does not create duplicate database records. |
| **IR-04** | Queue unavailable or full | No false successful 2xx responses; the client can safely retry if its contract allows it. |
| **IR-05** | Slow SQL and connection-pool saturation | An alert arrives before complete failure; the application degrades in a controlled way. |
| **IR-06** | Restore MySQL from backup / point-in-time recovery (**PITR**) | Measured **RTO** and **RPO**, including discrepancies involving messages already deleted from the queue. |
| **IR-07** | VM, availability-zone or Spot-worker failure | Losing compute does not lose messages already stored durably within the agreed failure model. |
| **IR-08** | Redis primary failover, cache flush and widespread misses | Database fallback is bounded, MySQL connections do not saturate again, and activity data survives. |
| **IR-09** | GitHub Actions deploys a new release with schema S+1 | Application versions N−1 and N remain compatible; code rollback works **without assuming a SQL schema downgrade**. |

**Evidence expected:** a fixed set of event and batch identifiers, known retry inputs, timestamped load graphs, an integrity comparison of final MySQL rows, queue-age graphs and a restore report. These tests are planned. **No PASS claim is made.**

## 6.1. Incident work by stage and deployment option

| Stage | What exists then | Incident-related work |
| --- | --- | --- |
| **S0 — weeks 1–2** | Historical customer-owned boxed installation; TempCompany has four internal test VMs, **no hosted production** | Agree on an RCA with the customer, collect any available SQL/.NET evidence, ship a compatible timeout/rate safety hotfix if justified, test independent backups on internal VMs and assign an incident owner. |
| **S1 — weeks 3–8** | Delivery, identity and design foundations; **no cloud application yet** | Reproducible Windows releases, secrets/privacy remediation, desktop diagnostic contract, database connection budgets and safe replay/timeout tests without assuming a cloud deployment. |
| **S2 — months 3–4** | **A1/B:** staging on OSS VMs. **A2:** AWS staging Single-AZ using SQS/Redis/RDS | Test bursts, database and queue outages, poison messages, Redis stampedes, idempotency, async tracing and agent backoff. **B must also prove a self-hosted OSS inference path.** |
| **S3 — months 5–6** | **A1:** self-operated OSS runtime with paid DBA/backup/edge support. **A2:** managed RDS/SQS/ElastiCache. **B:** self-operated OSS on VMs with own LLM inference | A2 tests across two availability zones; A1/B test independent VM fault domains. Prove alert-to-owner routing, actual RTO/RPO and a limited B2B pilot. |
| **S4–S5** | B2C beta cohorts and subsequent measurement-led expansion | Tenant fairness and quotas; treat 100,000 active users differently from 100,000 concurrent agents; test MySQL saturation, queue draining and AI cost/report for A1/A2 versus local inference compute time for B. |

**Do not mix the options:** RDS Multi-AZ, AWS alerts and SQS are specific to **A2 from S2/S3 onward**. **A1** operates OSS MySQL/RabbitMQ/Redis with paid operational support. **B** requires self-operated OSS services **and no managed platform or paid LLM API**. Selling OSS-related services, support or training may be revenue, but does not reduce the technical probability of a MySQL outage.

See the [deployment and business model comparison](13-paid-options-and-oss-economics.md).

## 7. Ownership and delivery order

- **.NET lead:** SQL, ORM/ADO.NET, API and agent contracts, idempotency and application fixes.
- **DevOps/platform:** Infrastructure as Code (**IaC**), queue/consumer limits, observability, deployments and runbooks.
- **Database owner:** indexes, migrations with the .NET lead, backup/restore and the connection budget.
- **Systems administrators:** VM hosts, network and support for the existing Windows installations.
- **On-call:** assign a real rota before the first hosted production pilot. One engineer cannot simply be declared responsible 24/7 without staffing and an escalation agreement.

**Now:** agree on a safe customer investigation/hotfix; on company-controlled environments, anonymise non-production data, rotate secrets, implement independent backup/restore, observability and incident diagnostics. **Next:** prove an ingestion split and automate delivery. **Before hosted launch:** execute IR-01 through IR-09 and approve the actual service-level objectives (**SLOs**), owners and pilot scope.

Related material: [architecture options](03-variants-selfhosted-hybrid.md) and [open questions](../QUESTIONS.md).

## 8. Historical root-cause analysis and hosted approval are different decisions

The original incident is over. Because the systems lacked centralised telemetry and the service was restarted, some historical evidence may be gone. At **S0**, record the observed outage and connection exhaustion from the exercise, the leading hypothesis (pool or server-side limit during a surge), alternatives, whatever evidence can still be obtained, and the confidence level. **Do not label the precise root cause as established.**

If the customer cannot provide evidence, record the limitation and the owner, but continue S1 work on TempCompany's own VMs. Do not relax P0 privacy, secret-handling or restoration safeguards just because the historical investigation is incomplete.

**Mandatory S2 → S3 acceptance oracle, [TC-036](../../specs/001-hosted-foundation/spec.md#tc-036):** generate a synthetic burst with known event/batch IDs and retries. Make MySQL unavailable for 15–20 minutes. Confirm that HTTP success occurs only after durable enqueue. After restoration, compare all acknowledged IDs with committed records, showing no missing or duplicate events **in this test**; measure backlog drain time against the agreed threshold; verify the alert reaches the nominated engineer and that they can follow the runbook. A full queue must produce an explicit failure, not a false ACK. Restoring an older MySQL state after queue-message deletion is a **separate RPO/replay test**.

We do **not** require proof of the historical root cause just to begin engineering work, but we **do** block hosted deployment when these reproducible safeguards fail. **Status: NOT RUN.**
