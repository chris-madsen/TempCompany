# OBS-CLIENT-001 — Desktop-agent observability, distributed tracing and GenAI

> **Key point first.** Agent technical logs, business activity history and AI report traces are separate flows. Diagnostics must not become another employee surveillance system.
>
> **Language:** English · [Russian edition](../../../RU/docs/architecture/12-client-and-ai-observability.md) · [Abbreviations](../ABBREVIATIONS.md). All figures, hypotheses and limitations below retain their original status.


**Status:** design (DRAFT), not confirmation of implementation. **Business context source:** Brokeree assignment about time tracker, desktop agent, TempCore and evening AI reports. **Architecture extension, not original PDF fact:** client telemetry, its contract, API, sampling and quality evaluation below are proposed by us. **Date:** 2026-12-01.

**Navigation:** [ARCH-STAGES S0–S5](11-stage-aware-architecture.md) · [Server observability](05-observability-autoscaling.md) · [DDD/DFD](02-ddd-and-dfd.md) · [Security](06-security-devsecops.md) · [FinOps](../finops/2026-12-cost-model.md) · [Roadmap](../roadmap/00-year-plan.md).

## 1. Terminology: do not confuse three signals and business activity

| Flow | What it is | Who owns it | What not to do |
| --- | --- | --- | --- |
| **Activity data (business)** | Employee activity history: windows, URLs, times and processed events | Activity Collection / Ledger contexts | Do not send to diagnostic logs as traces |
| **Client diagnostics (technical)** | Version, startup, buffer, sync errors, API duration, update failures | Client platform / DevOps; product owner approves | Do not turn diagnostics channel into covert additional activity tracking |
| **Distributed tracing** | Batch send attempt path → ingress → queue → consumer → DB; retry correlation | Client .NET team + backend/platform | Do not create endless span for whole offline period; do not put PII in baggage |
| **GenAI / LLM observability** | Service report generation: model, duration, errors, tokens, cost, completeness | AI Reports + product/platform owner | Do not store raw prompts/outputs with user windows and URLs by default |

**Important:** the term *desktop agent* in original assignment means an activity collection program, **not an autonomous LLM agent with reasoning/tool calling**. AI reports run server-side. Separate instrumentation of AI tool calls on client is not designed without confirming there is local AI at all.

## 2. Client diagnostics contract: minimum necessary

**Permitted fields (allowlist, example, subject to privacy approval):** service.name, application and OS version (generalized), telemetry format version, install-scoped pseudonym (only if needed for support), environment, operation enum, outcome enum, duration_ms, retries, pending_batches_count, oldest_pending_age_sec, last_successful_sync_age_sec, error_code (controlled enum), trace_id/span_id within sampling. Any agent_id/tenant_id only in protected limited context, **not in metric labels**.

**Diagnostics fields prohibited by default:** URLs/domains of visited websites, window titles, keystrokes, screenshots, document names, full activity event payload, prompt/LLM response, user IP in user tags, email/logins, bearer tokens, connection strings, SQL, stack traces with user parameters. Exception/stack export after redaction and schema check; no arbitrary text file upload via diagnostics API.

**Events (versioned schema):** `agent.started`, `agent.stopped`, `agent.sync_attempted`, `agent.sync_failed`, `agent.queue_near_limit`, `agent.update_failed`, `agent.auth_denied`. High-frequency OK events are better aggregated in counters/histograms than stored as individual logs.

**Example safe record:**

```json
{
  "schema_version": 1,
  "service": "tempcompany-desktop-agent",
  "operation": "batch_upload",
  "outcome": "timeout",
  "error_code": "UPLOAD_TIMEOUT",
  "duration_ms": 5000,
  "retry_count": 3,
  "pending_batches": 42,
  "agent_version": "1.8.2"
}
```

This object is a **proposed format**. It must not enter MySQL business Activity Ledger and is not an actual log of existing TempCore.

### Client protection and cost constraints

- **Fail-open for business function:** if diagnostics API/Collector unavailable, collection and transmission of **business events** continue; diagnostic export must not delay primary ingestion ACK.
- Separate **bounded** local diagnostics ring-buffer: byte limit, max age, error priority over ordinary events; overflow drops diagnostics, not activity history. Limit values determined by PoC.
- Technical heartbeat/health information should preferably **piggyback** on existing sync; separate heartbeat requests only if product proves benefit (otherwise detection of silent agents insufficient).
- Limit frequency, volume and retries: exponential backoff+jitter, max bytes/session/day; safe sampling configuration via signed config.
- No **automatic transmission of entire client log**. For investigation, strictly time-limited support mode permitted with documented consent/authorization policy, minimization and access logging.
- HTTPS/TLS, authentication **via existing agent credentials with separate diagnostic scope**, server-derived tenant, schema validation, rate/size limits, WAF rules separate from user interface. Never trust client-provided tenant_id.
- Trace ID from untrusted client is not proof of authorization. Server validates `traceparent` format and may start new server trace, linking it with permitted client context via **Span Link**; `tracestate` and `baggage` with unpredictable user data dropped.
- Privacy owner approves lawful basis, user notification, support access, retention and deletion for telemetry considering product monitors employees.

## 3. Target DFD: two independent inbound streams + GenAI backend

```mermaid
flowchart LR
  subgraph ENDPOINT["Employee device — untrusted environment"]
    AG["Desktop Agent"]
    BUF[("Bounded local diagnostics buffer")]
    AG --> BUF
  end
  subgraph ENTRY["Public edge; route-level auth / limits"]
    API["Business Ingestion API"]
    DG["Diagnostic API: schemas, auth, quotas, redaction"]
  end
  AG -->|"Business batches per agent contract"| API
  BUF -->|"Small aggregates and selected errors; TLS"| DG
  API --> Q[("Durable business queue")]
  Q --> CON["Business consumers"]
  CON --> DB[("MySQL — activity ledger")]
  DG --> COL["Internal OTel Collector/Gateway"]
  API -.-> COL
  CON -.-> COL
  AI["AI Report Worker"] -->|"Access only per policy"| LLM["External LLM API"]
  DB --> AI
  AI -.-> COL
  COL --> OBS[("Metrics / Logs / Traces")]
  OBS --> OPS["SLO dashboards / on-call / FinOps"]
```

**Trust boundary:** internal OTel Collector **not directly exposed to internet**. For internet client — separate authenticated, limited gateway/API; inside AWS — Collector with private network/IAM/SG and downstream telemetry. Supported A2 paid Hybrid AWS stack: .NET OTel SDK + private Collector → CloudWatch/permitted trace backend, ingestion via protected HTTP API. In Self-hosted A: private Collector → Prometheus/Grafana/Loki/Tempo (or OSS equivalent). **No new service appears automatically at S0.**

### Correlation through queue

```mermaid
sequenceDiagram
  participant A as Desktop agent
  participant I as Ingestion API
  participant Q as SQS business queue
  participant C as Consumer
  participant M as MySQL
  A->>I: Upload batch with stable batch_id and optional traceparent
  I->>I: Authenticate tenant and validate trace context
  I->>Q: Send durable batch with server trace context
  Q-->>I: Durable ACK
  I-->>A: Accepted
  Q->>C: Deliver batch
  C->>C: Start processing span with message context or span link
  C->>M: Idempotent SQL write
  M-->>C: Commit
  C-->>Q: Delete message
  Note over A,C: Retry uses same batch_id but a new attempt span
```

**Trace propagation:** W3C `traceparent` for HTTP; OpenTelemetry messaging context/Span Links for asynchronous queue. **Do not hold one span for hours/days offline.** Stable `batch_id` and protected server search provide correlation between attempts and final result, while sampled traces are diagnostic tools, not delivery source of truth. Support for specific exporter/propagator must be verified in PoC.

## 4. GenAI observability: server reports, NOT client reasoning

**Minimum set:** report_job_id (internal, not metric label), prompt_template_version, provider/model, request outcome, latency p50/p95/p99, provider 429/5xx/timeouts, retries, input/output token counts, provider quota, cost per report/tenant aggregate, readiness by deadline and share of canceled/duplicate reports. For cost allocation use controlled accounting system, not a label for each individual.

**OpenTelemetry GenAI:** use supported semantic conventions version (attributes such as `gen_ai.request.model`, `gen_ai.usage.input_tokens` and `gen_ai.usage.output_tokens`) and version monitoring schema; do not record body/input/output/prompts by default. Product team defines meaning of models and report quality, **not** "low latency" metric.

**Quality / evaluation roadmap:** after B2B pilot approve evaluation set of **synthetic and permitted anonymized** scenarios, measure suitability and correctness of summarization without storing actual prompts/responses. PII redaction and legal permission before any external LLM requests.

**Failure & budget:** bounded retries, account/tenant token budgets, preventing double payment on re-execution is a separate design decision requiring proof. No AI retry should impede user event ingestion.

## 5. Stage-aware architecture S0–S5

### S0 — weeks 1–2: existing on-prem Windows VMs only

**No AWS, Collector gateway or new public endpoints.** Inventory available Windows Event Logs / ILogger/TempCore logs, local agent queue, last successful sync, versions and timeout handling. Verify which errors already visible and **do not start collecting additional user data**. Establish minimum test counters and reproducible offline → retry scenario in isolated environment.

**Gate:** diagnose client-side causes of missing events and know which fields are prohibited. MySQL investigation under previous IR-001 is not blocked by additional telemetry project.

### S1 — weeks 3–8: contract and instrumentation without production telemetry pipeline

Agree events, schema version, auth scope, PII allowlist, retention, support mode, client SDK PoC (`ILogger`, `Meter`, `ActivitySource` in .NET if agent is .NET; otherwise native library for client stack), sampling/bytes budget. Choose vendor-neutral OTel API and sink for future staging. Define `traceparent`/message attributes and endpoint version.

**No separate AWS telemetry VPC or new expensive S1 services.** Gate: serialization/PII/leak unit tests and proof that disabled/broken diagnostics do not affect Activity Tracking.

### S2 — months 3–4: AWS Staging, synthetic data

In **existing Staging account**, introduce `/api/diagnostics` behind its ALB and route-level auth, server-side schema/redaction/quotas, internal bounded Collector/Gateway in private network or managed backend appropriate to selected stack. Instrument ingress → SQS → consumer → RDS and AI worker. Test W3C context/Span Links, replay, invalid traceparent, flood, trace cardinality, Collector outage, WAF without agent CAPTCHA.

**Gate:** span correlation demonstrated on at least one synthetic batch, logs contain no URLs/windows/LLM content, business data continues arriving when collector stopped; telemetry cost per active agent estimated.

### S3 — months 5–6: limited hosted B2B Pilot

Add diagnostics API and private pipeline in **Prod account** only after S2 acceptance, with minimal sampling and whitelist, per-tenant quotas, rate-limit; 2-AZ application must withstand telemetry failure **without ingestion failure**. Mandatory in production: server-side flow tracing, last-successful-sync / retry / pending buffer rollups, structured errors, AI latency/error/token/cost and alerts on mass sync cessation. Full client log export disabled.

**Gate:** pilot on-call receives verified signal of desktop synchronization degradation, can locate synthetic batch from client attempt to DB commit, PII redaction + privacy approval + telemetry costs verified. This is **pilot** functionality, not whole population of 200 boxed customers.

### S4 — months 7–9: B2C beta cohorts

Enable cohort-limited client monitoring, version/update monitoring and opt-in support diagnostics features (if lawful basis/policy permits). AI evaluation on synthetic datasets, quality/drift, model and cost per cohort, separate error budgets for client sync and server processing. Check false "silent agents" alerts during vacation/laptop shutdown.

**Gate:** telemetry cost per active agent controlled, does not create additional hidden tracking, does not worsen battery/network/latency or increase business event queue.

### S5 — months 10–12: measured scalability toward 100k active

Dynamically managed sampling, high-cardinality limits, short debug retention, selective diagnostics of problematic versions without mass surveillance, health cohorts, baseline per release and rare authorized support-mode investigation. In AWS/Hyb B/OSS A scaling telemetry ingestion is determined by **separately measured load**; hot storage and trace retention must not linearly explode bill.

**Gate:** 100k-active envelope recalculated with diagnostics RPS/GB, trial load, privacy deletion, auditable support access and cost alerts. Cannot declare "supports 100k" based on forecast alone.

### Alternatives A1 paid Self-hosted OSS and B strict OSS

Same **S0→S5 gates and contract**, but in own network: stage/production diagnostic ingress via OSS reverse proxy, internal OTel Collector / Prometheus/Grafana/Loki/Tempo, independent retention/backup/HA policies, measured host resources. Do not promise zero-cost: storage, CPU, on-call and security expenses remain. Migrating Windows client to Linux for observability **not required**, migrating server TempCore is separate PoC.

## 6. Load and FinOps of new client telemetry

**Important:** 100k active users ≠ 100k simultaneously online clients. Following is **stress model**, not expected production traffic. If **100,000 concurrently running** agents send **additional** 1 KiB diagnostic aggregate every **5 minutes** for **8 hours**:

- requests/sec: `100000 / 300 ≈ 333.3`;
- total additional requests in 8 hours: `100000 × (8×60/5) = 9,600,000`;
- payload: `9,600,000 KiB ≈ 9.16 GiB/day`, **excluding** TLS, HTTP/JSON overhead and logging, if such separate endpoint is needed.

This is **not free**: add ALB requests/LCU, logs ingestion, network, Collector EC2/CloudWatch metrics/traces, retention, possible telemetry provider tariff surcharge. Sending separate log for every event instead of aggregate increases costs by orders of magnitude. **Optimization:** piggyback health on existing business sync, aggregation, sampling, quotas, dynamic diagnostics enablement, no high-cardinality metrics.

**Control metrics:** diagnostics_requests/s and payload bytes/s; diagnostics_drop_count; export_errors; active agent versions (aggregates only); sync failures/s; last-successful-sync lag by cohort; collector memory/CPU/queue; **cost per 1k agent-days**, **trace storage GiB/day**, percentage log lines rejected for PII. Diagnostics system does *not* auto-scale production business consumers.

## 7. Tests, security and owners

| ID | Check | Gate |
| --- | --- | --- |
| DO-01 | Client offline, diagnostics disabled or diagnostics ring buffer full | Business buffer/transmission continue working, diagnostic data dropped safely |
| DO-02 | Tenant spoofing, flood, invalid traceparent, foreign support scope | 401/403/429; no cross-tenant raw diagnostics; collector not exposed to internet |
| DO-03 | Redaction on malicious payload with URL/window title/token/stack trace | Sensitive fields do not enter logs, spans, attributes or export |
| DO-04 | Synthetic batch, SQS retry and consumer SQL commit | Client attempt + server trace/span link + batch_id correlation possible without PII |
| DO-05 | Collector/backend shutdown while ingestion live | No ACK blocking, no business queue expansion due to diagnostics |
| DO-06 | LLM 429/5xx, retries and partial response | Latency/error/token/cost metrics and report readiness statuses, no raw prompts |
| DO-07 | Mass beta cohort and 100k concurrency stress | Costs and cardinality remain within approved envelope, no unexpected tracking |

**Owners:** desktop client team — local errors, fallback and contract; .NET backend — trace propagation, tenant auth and GenAI spans; platform owner — gateway/collector/backend/alarms/FinOps; privacy/security owner — data taxonomy, access, retention, support mode; QA — synthetic privacy/failure tests; product owner — metrics and report quality approval.

**All test statuses:** NOT RUN. **No privacy/production approval received.**

## 8. Standards references (external extension, not PDF facts)

- [OpenTelemetry .NET](https://opentelemetry.io/docs/languages/dotnet/) — metrics, logs, traces.
- [W3C Trace Context](https://www.w3.org/TR/trace-context/) — `traceparent` and `tracestate` format.
- [OpenTelemetry messaging spans](https://opentelemetry.io/docs/specs/semconv/messaging/messaging-spans/) — asynchronous context and Span Links.
- [OpenTelemetry Collector gateway pattern](https://opentelemetry.io/docs/collector/deploy/gateway/) — private collector.
- [OpenTelemetry GenAI conventions](https://opentelemetry.io/docs/specs/semconv/registry/attributes/gen-ai/) — model/tokens; version and specification location change, select pinned version at implementation.

**Main principle:** diagnose user failure along entire data path **without building a second employee monitoring system**. Client telemetry is optional for primary function; server must ensure security and business-flow continuity.
