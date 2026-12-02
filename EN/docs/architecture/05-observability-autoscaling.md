# OBS-001. Observability, SLO, alerts and autoscaling

> **The key point first.** Metrics must answer "which path failed" and "when to expand capacity". Queue growth does not always mean adding workers: MySQL may be the bottleneck.
>
> **Language:** English · [Russian edition](../../../RU/docs/architecture/05-observability-autoscaling.md) · [Acronyms](../ABBREVIATIONS.md). Technical calculations and open questions below retain their original values.

**Status:** design; numerical thresholds below are **initial hypotheses**, not SLA. **Context:** [capacity](00-capacity-and-system-design-checklist.md), [MySQL incident](01-incident-remediation.md), [AWS Hybrid](03-variants-selfhosted-hybrid.md), [SDD](../../specs/001-hosted-foundation/spec.md).

## 1. Two observability paths — product and infrastructure

**Product signals:** number of unique events, received and acknowledged batches, dedup/retry, tenant authorisation errors, report readiness and AI cost, queue drain time.  
**Infrastructure signals:** ALB/EC2/.NET, SQS/consumer, RDS/MySQL, NAT/Site-to-Site VPN, Client VPN Entra SAML, ElastiCache Redis, GitHub Actions OIDC, CloudTrail/GuardDuty, WAF/Cloudflare, expenditure.

**Principles:** RED for HTTP (Rate, Errors, Duration), USE for constrained resources (Utilization, Saturation, Errors), four Golden Signals (latency, traffic, errors, saturation). Separate SLI/SLO and planned technical metrics. Operations without verifying that **the alert reached the responsible person** are not complete.

## 1.1. Golden Signals — mandatory user-symptom map

The previous edition merely mentioned the four signals. Now record Latency, Traffic, Errors, Saturation for **every critical user path**, as in [Google SRE](https://sre.google/sre-book/monitoring-distributed-systems/). HTTP RED and host/DB USE are implementation methods, not replacements for user SLIs.

| Path | Latency | Traffic | Errors | Saturation |
| --- | --- | --- | --- | --- |
| Agent → durable ACK | p50/p95/p99 API ACK latency (durable queue only) | valid batches/s, events/s, batch size p95, morning burst | 5xx, refused queue writes, acknowledgement without durable storage = P0 | EC2 .NET thread pool / queue, CPU, ALB healthy targets, SQS API throttling |
| Queue → SQL | end-to-end event freshness (queue age → DB commit), consumer p95 | batches/s, events/s, DLQ inflow, backlog drain rate | retries, poison messages, SQL commits failed, duplicate row violations | oldest queue age, in-flight, DB connections/locks/IOPS, consumer concurrency budget |
| Web / Activity history | p95/p99 page/API response incl. Redis fallback | validated user requests/s, cache requests/hit/miss | 5xx, unexpected 429, cross-tenant read (P0) | Redis memory/evictions/CPU, DB pool waiting, cache stampede |
| AI report jobs | time-to-ready p95, provider p95 | jobs per tenant/day, tokens/sec, report requests | provider 429/5xx, quota exceeded, missed deadline | available workers, provider token budgets, queue lag, cost ceiling |
| Client VPN / admin | login duration / time to authorised staging access | connection hours, user sessions | Entra SAML login failures, group authorisation failures, unexpected prod reachability (P0) | Client VPN session quotas, available endpoint associations, TGW route/packet drops |
| Cloud deployments | staging→prod lead time, rollback time | releases/week, deployments/day | OIDC trust failures, unsuccessful migration, health gate failed | GitHub Actions runner capacity, approval queue, migration locks / SQL IO |

**Redis is not just a checkbox:** monitor p95 GET/SET latency, throughput, errors/timeouts, memory/evictions/hit ratio, replication lag and DB pool fallback. Cache miss fraction during failure may sharply increase MySQL load; this is a cross-cutting saturation alert.

**SLO / error budget:** availability SLI for valid authorised requests and latency SLI during **customer working hours**, separate targets for Web, ingestion and AI. For 99.9%, illustrative allowed error budget = 0.1% of valid attempts per window, not percentage of all HTTP including abuse. Critical alerts **on accelerated error-budget burn across short and long windows** (e.g. 5 min/1 hour and 1 hour/6 hours), without arbitrarily promising burn multiplier; agree thresholds and test against historical data. p95/p99 latency is diagnostic; for strict latency SLO also count proportion of requests faster than threshold. Night page only for actually affected SLO, risk of losing acknowledged events or security.

**Service ownership:** product team owns ingestion/web/AI SLIs, platform owner owns DB/queue/cache/network + alert routing; separate incident charts and failure analysis (before and after deployment) linked from GitHub Actions release.

## 2. Proposed SLI / SLO

| Service | SLI (denominator and scope) | Proposed SLO (NOT approved) | Why separate |
| --- | --- | --- | --- |
| Ingestion availability | Successful durable ACK / all **valid, authorised** attempts, excluding correctly rejected abuse | 99.9% **during agreed working hours** | Ingestion more important than report delay |
| Ingestion acknowledgement latency | p95 from HTTP arrival to durable queue ack | E.g. < 500 ms as **hypothesis only** | Excludes SQL processing |
| Event freshness | Age of oldest acknowledged event not yet reflected in DB | E.g. < 5 min in normal operation | May temporarily be violated during MySQL outage |
| Web availability | Successful user requests / valid requests, separate read-only degraded mode | 99.9% hypothesis | DB outage may affect reading |
| AI report readiness | % reports created by user/organisation deadline | Product owner to define, currently UNKNOWN | LLM budget/limit and evening batch |
| Recovery | Actual RTO and RPO from restore/drill | Working hypothesis RTO ≤1h, RPO ≤15 min | Not zero-loss |
| Privacy/security | Critical leaks/unauthorised tenant reads | 0 in tests and prod | Not replaced by availability SLO |

**Nuance:** some HTTP 429 due to fair quota/abuse are expected protection; account for separately or protective function is wrongly counted as outage. 429 to legitimate users at peak is actual degradation.

## 3. Metrics and corresponding actions

| Component | Signals | Scale / alert / response |
| --- | --- | --- |
| Cloudflare / WAF | Allowed vs blocked, managed challenges, 429/403 by route, 5xx to origin, DDoS patterns | WAF rate rules + investigate false positives; **WAF block is not signal to add EC2** |
| ALB | RequestCountPerTarget, TargetResponseTime p95/p99, HTTPCode_ELB_5XX, Target_5XX, HealthyHostCount, ActiveConnectionCount | Scale web/ingest ASG by requests/target or validated concurrency; CPU/memory guardrail, p95/5xx alarms |
| Ingestion / .NET | accepted_batches/s, events/s, payload_p95, ack_latency, unauthorized, rejected_quota, failed_queue_write, retry, thread pool queue length, GC pause, memory, CPU | ASG tracking on validated custom metric batches/s per healthy instance or RequestCountPerTarget; **not CPU alone** |
| SQS | ApproximateNumberOfMessagesVisible, NotVisible, ApproximateAgeOfOldestMessage, Sent/Deleted, DLQ count | **Consumers ASG** scales by backlog per worker and processing duration; oldest age is alert/business SLI |
| Consumers | processed_events/s, batches/s, processing_duration, retries, DLQ, poison messages, worker CPU/memory, per-tenant fairness, current DB connections | Scale workers only while DB not saturated; cap max workers / DB connection budget, suspend scale-out during DB saturation |
| MySQL / RDS | CPU, FreeableMemory, DatabaseConnections, Read/WriteIOPS, Read/WriteLatency, FreeStorageSpace, locks/transactions, slow queries, connection pool wait, failover | First SQL/indexes/producer throttling/consumer caps; **do not automatically scale DB simply by CPU** |
| AI / LLM | jobs queued, completions on-time, p95 inference, provider 429/5xx, retries, tokens/request, cost/tenant, quota usage | Temporary idempotent Spot workers, concurrency limit within external LLM quota; batch shift by timezone |
| Staging Client VPN / optional Site-to-Site / optional TGW / NAT | **From S2** Client VPN active connections, Entra SAML auth failures/group denials; **only if enabled** — Site-to-Site TunnelState and TGW attachment bytes; NAT drops in corresponding VPCs | Notify stage IT owner of VPN auth anomalies; production must not depend on VPN; TGW is not S0/S1 metric |
| Redis OSS / ElastiCache | GET/SET p95, cache hit/miss, Redis timeouts, memory, evictions, replication lag, failover | Alert on failover/cache stampede, bounded MySQL fallback; do not page by hit ratio alone |
| GitHub Actions / migrations | release lead time, OIDC assume role failures, deployment success, migration lock/lag, health gate | failed staging/prod deployment → block prod; rollback binary without DB downgrade |
| Security | GuardDuty findings, unauthorized IAM changes, Config noncompliance, CloudTrail delivery gaps, secret exposures | Page incident owner by severity; prohibit dangerous prod auto-remediation without approval |
| FinOps | day/month cost by env, spend forecast, anomaly, NAT GB, log ingestion, cost per million accepted events | budget 50/80/100%, spike investigation, scale-in permissions based on SLO |

### Do not confuse alerts with autoscaling

**Scale ingress/web:** target tracking by ALB requests/target (after benchmark) + instance CPU ~60–70% as secondary signal; p95 latency and errors are alarms/guardrails. Min 2 instances in two AZs; verify N-1; cap max by budget and DB. Min/max and cooldown based on EC2/Windows warmup, usually substantial; **do not copy example without tests**.

**Scale consumers:** AWS recommends backlog per instance rather than raw SQS depth. Example: if proven worker sustains **20 batches/s** and desired queue waiting time = **60s**, theoretical backlog target ≈ **1,200 batches per worker**. Illustration only; consider DB IOPS, differing batch sizes, oldest message age, deduplication and headroom. Formula: target_backlog_per_worker = measured_messages_per_second_per_worker × acceptable_queue_wait_seconds. SQS queue age itself **is not** message count.

**Scale AI:** by expected AI job duration and available LLM quota, not CPU. Spot may supplement capacity; job persistence and duplicate-safe side effects mandatory.

**Do not scale:** RDS automatically by queue / DatabaseConnections without risk assessment; do not spend money on 100 EC2 when DB capacity is 1,000 writes/s.

## 4. Specific preliminary alarm candidates (require calibration)

| Signal | Warning (hypothesis) | Critical (hypothesis) | On-call action |
| --- | --- | --- | --- |
| Ingestion valid request 5xx | >1% for 5 min | >5% for 5 min | Check ALB, SQS, ASG; do not disable ingress without approval |
| Ack p95 | >500 ms for 5 min | >2s for 5 min | Check queue write latency, thread pool and batch size |
| Oldest SQS message age | >2 min for 10 min | >10 min for 5 min during working hours | Bounded worker scale with DB headroom; investigate consumer |
| RDS DB connections utilization | >70% of safe connection budget | >85% + timeout/connection waits | Reduce consumer concurrency, check SQL locks |
| RDS FreeStorageSpace | growth/consumption rate predicts <7 days | <48h until full | Storage retention/scale and backup plan; do not delete customer data arbitrarily |
| LLM provider failure | >5% errors for 15 min | Reports miss agreed deadline | Backoff, circuit breaker, check quotas; do not block ingress |
| GuardDuty high severity / tenant leakage | — | Any confirmed critical finding | Incident response + preserve evidence |

**Do not page for every warning at night:** warning → ticket/working hours; critical data loss, breach, ingestion outage → pager. Identify actual owners and escalation before launch.

## 5. End-to-end observability architecture

```mermaid
flowchart LR
  CF["Cloudflare: edge WAF, HTTP"] --> ALB["ALB: request metrics/access logs"]
  ALB --> APP["Windows .NET services; OTel SDK + CloudWatch Agent"]
  APP --> SQS[("SQS metrics / DLQ")]
  SQS --> CON["Consumers / AI jobs; OTel + logs"]
  CON --> RDS[("RDS enhanced metrics / slow queries")]
  APP --> CW["CloudWatch Logs / metrics / traces"]
  CON --> CW
  RDS --> CW
  APP --> REDIS[("ElastiCache Redis OSS\ncache hits/misses, evictions")]
  REDIS --> CW
  VPN["Entra SAML → AWS Client VPN"] --> CW
  GH["GitHub Actions OIDC deploy"] --> CW
  CF --> SIEM["Security account: audit/alerts"]
  CW --> DASH["Dashboards: ingestion, DB, latency, SLO, AI cost"]
  CW --> EV["EventBridge + SNS / on-call vendor TBD"]
  EV --> RUN["Runbooks + incident owner"]
  CW -.-> LOG[("Log Archive: durable security retention")]
```

**End-to-end trace:** propagate trace context in asynchronous SQS message attributes/headers, but not PII. Telemetry systems must limit cardinality: tenant/user/event IDs not metric labels, only authorised structured logs with deletion policy. Never log URLs/window titles, event bodies, tokens or passwords.

**For self-hosted:** same SLIs and application metrics, OpenTelemetry exporters → Prometheus/Grafana/Loki/Tempo; RabbitMQ Prometheus metrics, MySQL exporter, host metrics. Do not lower requirements due to hosting choice.

## 6. Release and operational evidence

- Before deployment: dashboards for **four Golden Signals** of each user path live; ingest→queue→consumer→DB trace correlation works; Redis failover does not overload DB; critical SLO/error-budget alerts tested synthetically, runbook available to on-call.
- Before B2B pilot: 1 million events/h load, recovery from MySQL down, queue growth and drain, verified ack→row reconciliation, tenant isolation.
- Before B2C expansion: p95/p99 latency and SLO per cohort under load from 8k to 100k users, test actual Windows ASG warmup, DB saturation guardrails, cost per million events.
- Quarterly: SLO/Error budget retrospective, disaster recovery exercise and Well-Architected review.

**Official sources:** [AWS backlog per EC2 instance](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-using-sqs-queue.html); [AWS Target Tracking](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-target-tracking.html); [AWS Performance pillar autoscaling](https://docs.aws.amazon.com/wellarchitected/latest/framework/perf02-bp04.html). **Threshold figures are illustrative hypotheses, not official AWS recommendations for TempCompany.**

## 7. Addition: desktop agent and GenAI — separate observable flows

**Source of truth:** [OBS-CLIENT-001 — stage-aware architecture](12-client-and-ai-observability.md). Current CloudWatch/OTel diagram describes **server-side** path. No client diagnostics endpoint/Collector in S0/S1; S2 is test, S3 pilot cohorts only.

| Subsystem | Minimum metrics | Logs and traces | Scale rule |
| --- | --- | --- | --- |
| Desktop agent sync | sync_failed / attempt, last_successful_sync_age, pending_batch_count/oldest_age, duration_p95, update failures | Redacted error code, version, sampled batch HTTP attempt span | **Do not scale business DB**; widespread degradation investigate agent version/API/queue |
| Diagnostics API | accepted/rejected per scope, bytes/s, 401/403/429, invalid schema, redaction rejects, export failures | Trace ingest only with sanitized client context, no raw activity payload | Rate/bytes caps, independent sizing by **diagnostics RPS** |
| OTel Collector + backend | queue/memory, dropped telemetry, export errors, trace GB/day, cost/agent-days | Private network, sampling, strict retention and redaction | Sampling/downsampling before expensive scale-out |
| GenAI report worker | model/template version, provider latency, errors 429/5xx, retries, input/output tokens, estimated cost/report, deadline | Safe spans, no raw prompts/outputs, version pinned semantic conventions | Scale worker only within external LLM quota and cost cap |

**Security:** untrusted `traceparent` is not identity; SQS context links spans, not authentication. 100k simultaneously online clients with diagnostics every 5 min mean +333 req/s — **separate capacity model**, not server business RPS. All thresholds are examples and require benchmark.
