# SDD specification: hosted B2B foundation

> **Key point first.** These are verifiable requirements [TC-001](spec.md#tc-001)—[TC-036](spec.md#tc-036). Each is linked to an observable outcome, negative scenario and verification method.
>
> **Language:** English · [Russian edition](../../../RU/specs/001-hosted-foundation/spec.md) · [Abbreviations](../../docs/ABBREVIATIONS.md). Test meaning and original limitations remain unchanged.


**Status:** DRAFT / under review. **Source:** fictional TempCompany assignment. **Version:** 2026-12-01. **Scope:** hosted pilot and operational readiness, not full B2C.  
**Basis:** [PRD-01](../../docs/prd/01-hosted-b2b.md), [PRD-02](../../docs/prd/02-production-readiness.md). **Design:** [plan.md](plan.md). **Tasks:** [tasks.md](tasks.md).

> "MUST" below means **proposed implementation criteria after approval**, not already approved TempCompany obligations. Open decisions are in [QUESTIONS.md](../../docs/QUESTIONS.md). Technical implementation and tests have not been performed.

## General conventions

**Participants:** desktop agent, ingestion API, event consumer, web client, background AI jobs, operator.  
**Tenant:** derived from server-verified identity, not from an untrusted user parameter.  
**Semantics:** at-least-once delivery, idempotent DB outcome. Successful HTTP response after durable write; specific response contract/status is defined by developers together with client applications.  
**Failure conditions:** when queue is unavailable/full, API refuses without promising persistence; agent must support safe retries (verification required).  
**Non-mandatory implementations:** choice of AWS/RabbitMQ, API format and table names are not behavioral requirements.

## Pilot functionality

<a id="tc-001"></a>
### TC-001 — Authentication and batch ingestion

System MUST verify agent permissions and tenant membership before accepting an event.

- **Given:** valid identity of an agent from organization A and a valid batch.
- **When:** agent sends batch.
- **Then:** system authorizes request on behalf of organization A and accepts batch for durable persistence.
- **Negative scenario:** identity is forged, revoked or belongs to B while attempting to write for A.
- **Then:** request is rejected without writing into A data; rejection event is safely logged.
- **Verification oracle:** API contract/integration test + isolation check against actual test DB.

<a id="tc-002"></a>
### TC-002 — Honest acknowledgement

System MUST respond with success only after durable persistence of batch.

- **Given:** queue available; network/service working.
- **When:** API sends valid batch to queue and receives durable acknowledgement.
- **Then:** only afterward does agent receive acknowledgement of acceptance.
- **Negative scenario:** queue unavailable, full or write unacknowledged.
- **Then:** API returns failure, not 2xx; no false delivery promise.
- **Oracle:** integration test simulating queue failure and verifying records.

<a id="tc-003"></a>
### TC-003 — Idempotent redelivery

System MUST prevent duplicate final events on redelivery.

- **Given:** batch with repeatable identifiers (tenant, agent, event/batch id) has already been processed.
- **When:** agent resends batch after lost response or queue redelivery.
- **Then:** no new duplicate events are created; previously unaccepted unique events can be written.
- **Oracle:** unique DB row/aggregate count does not increase from equivalent retry; transactional test.

<a id="tc-004"></a>
### TC-004 — Reading history and reports

System MUST display only data accessible to current user in their tenant.

- **Given:** user A and data of users A and B.
- **When:** user A requests history and reports.
- **Then:** only authorized A records within user permissions are available.
- **Negative scenario:** request for foreign tenant/id or overlapping external identifiers.
- **Then:** B data is not disclosed, including via indexes/cache/background APIs.
- **Oracle:** negative access test and checks of all read endpoints.

<a id="tc-005"></a>
### TC-005 — AI report independence

System MUST execute AI reports outside critical path of synchronous ingestion.

- **Given:** external LLM API is delayed, fails or has exhausted quota.
- **When:** new agent batches arrive and web dashboard is opened.
- **Then:** ingestion is not blocked by LLM; report status and errors are tracked separately.
- **Oracle:** LLM fault injection (timeout/429/5xx), ingestion and dashboard check.

<a id="tc-006"></a>
### TC-006 — Processing during MySQL unavailability

System MUST temporarily buffer acknowledged batches while durable queue and its capacity are available.

- **Given:** MySQL unavailable for 15–20 minutes; queue and API available.
- **When:** agents continue sending batches within agreed load.
- **Then:** acknowledged messages remain in queue; after recovery consumers drain backlog without creating duplicates.
- **If:** queue reaches persistence limit.
- **Then:** system stops acknowledging new batches and notifies operator.
- **Oracle:** failure test + compare set of acknowledged identifiers with final DB.

<a id="tc-007"></a>
### TC-007 — Organization isolation

Every read, write and background processing operation MUST apply tenant-scoped authorization and keys.

- **Given:** at least two organizations with overlapping external agent/event identifiers.
- **When:** ingestion, retries, report and search are performed.
- **Then:** records and reports do not overlap between tenants.
- **Oracle:** integration multi-tenant test suite + manual verification of agreed access set.

<a id="tc-008"></a>
### TC-008 — Limited launch

Team MUST be able to enable hosted pilot for agreed list of organizations, stop expansion and observe progress.

- **Given:** pilot state and observability ready.
- **When:** permitted organization connects.
- **Then:** its activity is processed; unauthorized organization is not connected without explicit decision.
- **Oracle:** e2e check of allowlist/feature gate and stop-expansion action.

<a id="tc-009"></a>
### TC-009 — Boxed delivery

Agreed on-prem release contracts MUST remain functional while hosted path is developed.

- **Given:** baseline desktop agent and boxed TempCore versions.
- **When:** hosted version is released and regression suite checked.
- **Then:** recorded boxed installation operations do not break; breaking changes require separate decision.
- **Oracle:** compatible contract test. Supported version set is still **UNKNOWN**.

## Operations, security and recovery

<a id="tc-010"></a>
### TC-010 — Reproducible release

- **Given:** approved immutable build and verified infrastructure configuration.
- **When:** release owner authorizes production deployment.
- **Then:** pipeline deploys without manual RDP, records version, performs health checks and permits code rollback.
- **Negative scenario:** faulty/incompatible DB migration.
- **Then:** pipeline stops; automatic schema rollback is not promised.
- **Oracle:** full deployment/rollback rehearsal.

<a id="tc-011"></a>
### TC-011 — Environment consistency and test-data protection

- **Given:** Dev, QA and Demo environments.
- **When:** configurations and data are compared.
- **Then:** deviations are identified; real non-anonymized customer dumps and production secrets are absent from non-prod.
- **Oracle:** drift/security scan with remediation report and control sample.

<a id="tc-012"></a>
### TC-012 — Observability and alerts

- **Given:** load approaches DB connection saturation or queue age grows.
- **When:** approved metric threshold is exceeded.
- **Then:** on-call receives signal with dashboard, runbook and component identifier.
- **Oracle:** synthetic trigger + proof of delivery; thresholds still **UNKNOWN**.

<a id="tc-013"></a>
### TC-013 — MySQL recovery

- **Given:** loss of primary instance/VM.
- **When:** operator restores from independent copy and change log.
- **Then:** actual RTO, RPO and discrepancies with queue are documented; recovery is not performed only "according to instructions on paper".
- **Oracle:** drill in isolated environment; working targets RTO ≤1h, RPO ≤15 min not yet approved.

<a id="tc-014"></a>
### TC-014 — Secrets and least privilege

- **Given:** application, pipeline and engineer.
- **When:** they request DB/LLM/API access.
- **Then:** permissions granted according to purpose; keys are not copied in shared configs or logs; old secrets rotated.
- **Oracle:** negative permission test, scanning and rotation log.

<a id="tc-015"></a>
### TC-015 — Incident procedure

- **Given:** incident drill "Monday sync + DB saturation".
- **When:** SLA threshold crossed.
- **Then:** assigned on-call sees metrics, diagnoses source, escalates according to owner map and executes runbook without guesswork via RDP.
- **Oracle:** drill report, detection and recovery time.

<a id="tc-016"></a>
### TC-016 — Cost reporting

- **Given:** running pilot workloads.
- **When:** product owner analyzes costs.
- **Then:** infrastructure, storage/backups, network, monitoring, LLM and support labor are shown separately.
- **Oracle:** monthly report tied to load and tenant; budget threshold subject to approval.

<a id="tc-017"></a>
### TC-017 — Honest degradation on overflow

- **Given:** consumers stopped, backlog reaches operational limit.
- **When:** queue can no longer durably accept events.
- **Then:** ingestion rejects new requests instead of false success; agents retry according to agreed contract; alert reaches owner.
- **Oracle:** fault-injection test until queue saturation and recording of retry requests.

## Additional infrastructure requirements for stages 1–5

**Status:** proposed in System Design extension dated 01.12.2026; require owner approval. Old [TC-001](spec.md#tc-001)—[TC-017](spec.md#tc-017) remain unchanged.

<a id="tc-018"></a>
### TC-018 — Capacity planning on actual load model

- **Given:** 1 million events/h as initial estimate and no batch/concurrency measurements.
- **When:** architect selects ingress, DB, queue sizes and limits.
- **Then:** calculation separately shows events/s, batches/s, event size, p95 batch, concurrent agents, burst and storage/retention; result verified by load test with reproducible data.
- **Negative scenario:** 278 events/s interpreted as 278 HTTP RPS without confirming batch size. **Then:** capacity review is rejected.

<a id="tc-019"></a>
### TC-019 — Workload-aware autoscaling without DB overload

- **Given:** API traffic or event queue increases.
- **When:** autoscaling triggers.
- **Then:** ingress/web scale-out based on measured RequestCountPerTarget/batches per target, consumers on backlog per worker and MySQL limits; deployment preserves N-1 capacity and max budget cap.
- **Negative scenario:** MySQL connections saturated. **Then:** consumers do not scale uncontrollably, backpressure applied, alert arrives.

<a id="tc-020"></a>
### TC-020 — Protection of public API and origin against bypass

- **Given:** public entry point via Cloudflare or AWS WAF and ALB.
- **When:** attacker calls origin directly or forges forwarded-IP/tenant.
- **Then:** for Cloudflare path origin restricted by verified Cloudflare identity/allowlist; API verifies tenant; WAF rate rules do not require interactive CAPTCHA from desktop agent; false blocking tested.
- **Oracle:** origin bypass, bad-token and rate abuse e2e; selected platform must be explicitly specified.

<a id="tc-021"></a>
### TC-021 — Verifiable DevSecOps gates

- **Given:** pull request with leaked secret, critical dependency vulnerability, exposed DB or dangerous IAM.
- **When:** pipeline performs secret scan, SAST C#/.NET, SCA NuGet/transitive, IaC policy, SBOM, DAST staging before prod.
- **Then:** release blocked until remediation or documented risk acceptance with expiry; check cannot count as successful when scanner unavailable.
- **Oracle:** set of deliberately unsafe PR/test fixtures and blocking evidence.

<a id="tc-022"></a>
### TC-022 — Multi-account governance and incident evidence

- **Given:** AWS Management/Security/LogArchive, separate Staging account at S1/S2, separate Production account from S3; **Network/VPN account optional**, Client VPN SAML Entra in staging when needed.
- **When:** engineer from staging or via office VPN attempts production DB/SSM access, or deletes org audit.
- **Then:** access blocked by corresponding IAM/SCP/routes; CloudTrail management audit and GuardDuty findings reach security account with assigned owner.
- **Oracle:** negative IAM/network tests and synthetic security finding; cloud services not yet launched.

<a id="tc-023"></a>
### TC-023 — Well-Architected, FinOps and controlled B2C ramp

- **Given:** staged B2B pilot moves to B2C cohorts.
- **When:** team authorizes next rollout.
- **Then:** 6 Well-Architected pillars checked (gap log, owner, evidence), latest capacity report, SLO/error budget, backup/DR, edge/security gates and actual cost forecast including Cloudflare/WAF, GuardDuty, RDS, LLM and support; exceeding approved cap blocks expansion.
- **Oracle:** monthly gate-check, cost report and recorded owner decision; documentation without tests is not PASS.

**Related detailed material:** [Capacity](../../docs/architecture/00-capacity-and-system-design-checklist.md), [Observability](../../docs/architecture/05-observability-autoscaling.md), [Security](../../docs/architecture/06-security-devsecops.md), [Well-Architected](../../docs/architecture/07-aws-well-architected-review.md), [12-month Roadmap](../../docs/roadmap/00-year-plan.md).

## Additional Identity, Redis, CI/CD and Observability requirements

**Status:** proposed by candidate while clarifying solution. Not confirmed by fictional customer. Labels strictly per PDF: A=paid (A1 Self-hosted OSS with paid support, A2 Hybrid AWS), B=strict OSS with own inference, no external managed LLM.

<a id="tc-024"></a>
### TC-024 — Microsoft Entra ID SAML for engineering Client VPN

- **Given:** S2 Staging account with AWS Client VPN and IAM SAML provider **in same account**; Entra ID with MFA/Conditional Access, stage engineers group, VPC target subnet association without mandatory TGW.
- **When:** employee from allowed group signs in and attempts staging connection.
- **Then:** SAML federation permits access to staging private CIDR via Client VPN authorization rules, target network association, routes and SG; **TGW not needed for one staging VPC**. Production CIDR not routed, SAML login does not grant AWS IAM permissions.
- **Negative scenario:** revoked identity, foreign group or direct request to prod DB/Redis. **Then:** auth/route deny, event audited.
- **Oracle:** positive/negative SSO+network tests; Site-to-Site IPsec uses PSK/certificates, NOT SAML.

<a id="tc-025"></a>
### TC-025 — Cloud CI/CD via GitHub Actions OIDC

- **Given:** approved immutable artifact/digest and GitHub Environments staging/production.
- **When:** CI runs staging and then approved production rollout.
- **Then:** GitHub Actions assumes AWS role via OIDC/STS only in required account, stores no static AWS keys, verifies smoke, compatibility and SLO; prod receives same digest; binary rollback is safe.
- **Negative scenario:** untrusted repo/environment, invalid IAM trust, failed migration. **Then:** prod deploy blocked.
- **Oracle:** OIDC deny/allow test, artifact digest equality, deployment+rollback drill, CloudTrail evidence.

<a id="tc-026"></a>
### TC-026 — Redis in A1/A2/B without loss of integrity

- **Given:** Redis cache/quotas (Self-host Redis OSS 8 AGPLv3; Hybrid AWS ElastiCache Redis OSS).
- **When:** web reads tenant-scoped aggregate, and Redis primary is lost/cache cleared.
- **Then:** TTL/versioned cache keys/tenant-scoped access, failover or guarded MySQL fallback; acknowledged events not lost, SQL does not receive connection storm.
- **Negative scenario:** attempt to use Redis as only durable queue/idempotency store. **Then:** architectural gate FAIL.
- **Oracle:** Redis failover, cache stampede/load, cross-tenant collision and DB connection-budget tests.

<a id="tc-027"></a>
### TC-027 — Backward-compatible MySQL migrations

- **Given:** application version N−1 and N, expanded schema S+1.
- **When:** EXPAND → MIGRATE → SWITCH and separate late CONTRACT executed.
- **Then:** both versions compatible with S+1 in rollout window, backfill idempotent, code N can roll back without SQL downgrade; Redis cache invalidation/version bump coordinated.
- **Negative scenario:** DROP/RENAME in same release as new code, long locks at business peak. **Then:** migration gate blocks prod.
- **Oracle:** compatibility matrix old/new app × schema, rollback drill, backfill restart, migration lock/lag telemetry.

<a id="tc-028"></a>
### TC-028 — Golden Signals and user SLOs

- **Given:** ingestion, queue→DB, web+Redis, AI, Client VPN and GitHub Actions deployment.
- **When:** latency, errors, traffic burst and saturation artificially introduced.
- **Then:** four Golden Signals (Latency, Traffic, Errors, Saturation) measured for every critical path, alerts based on SLO/error-budget burn with agreed window and delivered to assigned owners.
- **Negative scenario:** Redis miss storm overloads DB while HTTP targets healthy. **Then:** DB saturation/circuit breaker triggers, user degradation visible in SLO.
- **Oracle:** synthetic alert routing, load/fault injection, dashboard screenshots, post-incident measurements.

**Detailed specifications:** [VPN SAML](../../docs/architecture/08-identity-and-vpn.md), [GitHub Actions and migrations](../../docs/architecture/09-github-actions-and-db-migrations.md), [Redis](../../docs/architecture/10-redis-role-and-failure.md), [Golden Signals](../../docs/architecture/05-observability-autoscaling.md).

## Client diagnostics, distributed tracing and GenAI

**Status:** design extension, not original PDF facts. **Architecture and stages:** [OBS-CLIENT-001](../../docs/architecture/12-client-and-ai-observability.md). Only S2 — AWS Staging; S3 — first limited production pilot. [TC-029](spec.md#tc-029)—[TC-032](spec.md#tc-032) do not mean S0 already has new telemetry backend.

<a id="tc-029"></a>
### TC-029 — Safe desktop-agent diagnostics

- **Given:** agent offline, hung or full local diagnostics ring-buffer; client sends business events through existing agent buffer.
- **When:** diagnostics export fails or diagnostics buffer exceeds specified limit.
- **Then:** primary activity-tracking function and retries not blocked; low-priority diagnostics data is lost in bounded fashion, while business events preserved according to separate product contract. Logs contain technical error codes, durations, queue depths, versions, but **not** URLs/window titles/tokens.
- **Negative scenario:** client tries to send arbitrary file/stack trace with sensitive data. **Then:** diagnostics API refuses/redacts and does not record raw payload.
- **Oracle:** DO-01/DO-03; CPU, memory, network/battery measurement; unit tests with offline and redaction.

<a id="tc-030"></a>
### TC-030 — Correlating client request with end-to-end server trace

- **Given:** synthetic batch, retry attempt and server Ingestion, SQS, Consumer and MySQL.
- **When:** client passes valid `traceparent` or server creates own safe root trace.
- **Then:** verifiable correlation of client attempt, batch_id, ingress, queue, consumer and SQL commit; SQS uses supported trace context/Span Link, retries create new spans but retain stable batch_id.
- **Negative scenario:** client passes foreign/invalid `traceparent`, `tracestate`, baggage or tries to obtain other tenant diagnostics through them. **Then:** context sanitized/dropped, access determined by server authentication, traces contain no personal data.
- **Oracle:** DO-02/DO-04, integration + adversarial header tests in S2.

<a id="tc-031"></a>
### TC-031 — Observability of server-side AI report generation

- **Given:** AI worker runs report via external LLM, throttling, timeout and retry possible.
- **When:** report completes successfully, misses deadline or LLM returns error.
- **Then:** prompt template version, provider/model, latency, request outcome, input/output token usage, costs, retry count and readiness visible. LLM failures do not impede business event ingestion.
- **Negative scenario:** standard instrumentation tries to record full prompt/response, raw URLs/windows or other personal data. **Then:** telemetry redaction/filter blocks content, except separately approved safe synthetic evaluation.
- **Oracle:** DO-06, fake LLM provider 429/5xx, metrics and payload privacy check.

<a id="tc-032"></a>
### TC-032 — Privacy, resilience and cost of diagnostics path

- **Given:** separate `/api/diagnostics` behind existing edge/ALB at S2/S3, internal Collector and bounded telemetry backend; 100k agents only hypothetical S5 stress profile.
- **When:** diagnostics gateway unavailable, tenant forged or client exceeds quota, and during mass agent cohort.
- **Then:** Collector not directly accessible from internet; telemetry rate/size/retention quotas and server-derived tenant enforced; all data passes allowlist/redaction; business ACK independent of Collector. Report shows diagnostics requests, payload bytes, trace storage and cost per 1k agent-days.
- **Negative scenario:** telemetry increases high-cardinality metrics, creates second activity history or forces business-consumer scaling. **Then:** security/cost gate FAIL.
- **Oracle:** DO-01/DO-02/DO-03/DO-05/DO-07; stage-aware security, failure and load tests.

**Owners:** client team, .NET backend, DevOps/platform, privacy/security reviewer and product owner. **Implementation status:** NOT IMPLEMENTED / NOT TESTED. Open retention, lawful basis, SDK and telemetry platform decisions require approval.

## Additional A1 / A2 / B selection criteria, licenses and OSS revenue model

**Source:** employer PDF specifies **two modes** A (paid services) and B (fully OSS); A1/A2 and B monetization are **architecture proposal**, not customer-provided requirement. No criterion is fulfilled in runtime.

<a id="tc-033"></a>
### TC-033 — Correct A1, A2, B classification and S0–S5 transitions

- **Given:** original 4 VMs and three design implementations A1/A2/B.
- **When:** architect approves design/release/stage gate.
- **Then:** A1 uses OSS runtime on own VMs and paid DBA/backup/on-call/edge/external LLM; A2 uses AWS managed RDS/SQS/ElastiCache/EC2/GHA and external LLM; B uses strictly self-managed OSS VMs and OSS CI/OpenTofu/WAF/IdP/Redis and **local OSS LLM**. S0 no hosted, S1 no production runtime, S2 staging, S3 small B2B pilot, S4/S5 B2C by capacity gates.
- **Negative test:** document or plan labels A=OSS, B=AWS, puts managed LLM or GitHub Actions SaaS in strict B, shows production at S1 or considers external paid SLA part of B. **Then:** design review FAIL until agreement.
- **Evidence:** stage architecture matrix, license inventory, ADR, engineering PoC and approval.

<a id="tc-034"></a>
### TC-034 — Full-OSS feasibility and separation of OSS monetization from TCO

- **Given:** "fully Open Source" claim and freemium/support business goal.
- **When:** B pilot or B2C model accepted.
- **Then:** Linux/.NET portability, each mandatory runtime/CI/IaC/VPN/WAF/Redis license and usage legitimacy verified, and for AI — OSS model serving + license of **model itself**/driver/runtime and measured GPU/CPU cost+quality. If TempCore must become Open Source, written rights-holder decision and publication strategy exist. Until then B marked BLOCKED.
- **Then:** separately show *paid services sold to customer* (8×5/24×7 support, implementation, migration, training, freemium) and *B costs* (VM, people/on-call, DB/queue/cache and local inference), estimated gross margin. Revenue scenarios marked hypotheses, not proof of payback.
- **Negative test:** source-available license/open-weights-only model accepted as OSS, external LLM API or managed DB remains in B, support revenue deducted from operating expenses without actual sales. **Then:** criterion not met.
- **Evidence:** OSI-compatible license inventory, model serving PoC, workload benchmarks, unit-economics sheet, product owner approval.

**Architecture reference:** [ARCH-OPTIONS-002](../../docs/architecture/13-paid-options-and-oss-economics.md), [ARCH-STAGES](../../docs/architecture/11-stage-aware-architecture.md), [FinOps](../../docs/finops/2026-12-cost-model.md), [stage plan](../../docs/roadmap/00-year-plan.md).

## Review clarifications: existing delivery and objective hosted gate

<a id="tc-035"></a>
### TC-035 — Self-service Windows Dev/QA/Demo before AWS

- **Given:** original Windows VMs, TeamCity artifact, Jira/RDP wait 1–2 days.
- **When:** Dev initiates own deploy, QA selects tested build, Demo owner approves window.
- **Then:** TeamCity deploys immutable artifact with environment configuration, verifies smoke, audits and rolls back to previous compatible version; QA role cannot change Dev/Demo/Prod. Jira does not require manual RDP executor.
- **S1 oracle:** QA independently installs and rolls back one build; negative RBAC, failure/smoke tests; lead time from artifact ready to healthy environment compared with 1–2 day baseline. NOT RUN. [Process](../../docs/architecture/14-legacy-windows-delivery.md).

<a id="tc-036"></a>
### TC-036 — Historical RCA and reproducible fault gate

- **Given:** customer incident already ended; some evidence may be lost.
- **Then S0:** symptom, hypotheses, evidence/confidence and unknowns recorded, P0 privacy/rotation/restore closed; absence of old logs does not block S1.
- **When S2:** synthetic burst with known IDs and retries, MySQL down 15–20 min.
- **Then:** ACK only after durable enqueue; after recovery reconcile ACK IDs with MySQL, no gaps/duplicates in this test, backlog drains to agreed threshold, alert reaches assigned on-call. Overflow — explicit failure, PITR/replay separate. NO-GO S3 on failure. NOT RUN.

## Test profile and limitations

- **Baseline test:** 1 million events in one hour in chosen batch/concurrency model; also separate burst test, not substituting HTTP RPS for events/s.
- **Mandatory failures:** MySQL down 15–20 min, LLM 429/timeout, consumer/API restart, poison message/DLQ, secret unavailable, backup/restore.
- **Undefined:** p95/p99 latency, acceptable backlog age, RTO/RPO/SLO as commercial obligations, data residency/retention, exact agent contract and TempCore Linux compatibility. They are listed in question register and not considered approved.
- **No scenario has been executed yet:** implementation status — **NOT IMPLEMENTED / NOT TESTED**.
