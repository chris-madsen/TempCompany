# CAP-001. Load calculation, capacity planning and System Design completeness checklist

> **How to read this document.** The calculation shows why one million events per hour cannot be equated to one million HTTP requests. Server sizes must be selected only after measuring batches, concurrent load and MySQL performance.
>
> **Language:** English · [Russian edition](../../../RU/docs/architecture/00-capacity-and-system-design-checklist.md) · [Acronyms](../ABBREVIATIONS.md).
>
> Statuses, exercise facts, hypotheses, calculations and technical constraints are preserved. Links to testable requirements point to the corresponding specification sections.

**Status:** design model, NOT measurement. **Source of facts:** Brokeree test.pdf, pages 1–3. **Date:** 2026-12-01. **Main conclusion:** former estimate of 278 events/s is only an average for the stated peak hour; HTTP request count, peak concurrency, processing time, storage and required instances cannot be derived from the exercise.

## 1. Inputs and glossary of quantities

| Parameter | Source | Value / status |
| --- | --- | --- |
| Current customers | Exercise | 200 B2B installations, ~8,000 users total, currently decentralised |
| Year target | Exercise | ~100,000 active B2C/hosted users (not identical to concurrent agents) |
| Sending interval | Exercise | Approximately every 30s **during working hours** |
| Event flow | Exercise | Around 1,000,000 **events** per peak hour |
| Database size | Exercise | ~300 GB in current demo/test MySQL, not future hosted-prod volume |
| Concurrent agents | Not given | Measure |
| Events per batch, bytes per event, compression ratio | Not given | Measure |
| Latency / p95, read QPS, AI share and LLM concurrency | Not given | Measure |
| Retention, privacy, RPO/RTO, LLM rate limits | Not given | Owner decision; do not invent defaults |

**Formulas:**
- HTTP batches/s = N_active_agents / T_batch_seconds, **if all N actually send every batch**;
- Events/s = batches/s × E_events_per_batch;
- Events/hour = 3,600 × events/s;
- Given events/hour and batch size: batches/s = events/hour / (3,600 × events_per_batch);
- Illustrative inbound payload bytes/s = events/s × mean bytes/event (without HTTP/TLS overhead);
- Required consumers ≈ ceil(throughput_batches/s / measured sustainable_batches_per_consumer/s / target_utilization), after calculating DB ceiling;
- Queue drain time ≈ backlog_messages / (total_processing_rate_messages/s − incoming_rate_messages/s), if denominator positive; otherwise **queue grows**.

## 2. Main ambiguity and scenario table

The exercise simultaneously states **1 million events/h**, **100,000 active users** and **every 30s**. This is possible only if a small fraction of agents send nonempty batches or customers have varying intervals/load. Formulas under continuous activity:

| Scenario | Concurrent active agents | Average batch | HTTP batches/s | Events/hour |
| --- | ---: | ---: | ---: | ---: |
| Match 1 million/h, 1 event/batch | ~8,333 | 1 | ~277.8 | ~1,000,000 |
| Match 1 million/h, 10 events/batch | ~833 | 10 | ~27.8 | ~1,000,000 |
| Match 1 million/h, 50 events/batch | ~167 | 50 | ~5.6 | ~1,000,000 |
| 100,000 continuously active agents, 1 event/batch | 100,000 | 1 | ~3,333 | **12 million events/h** |
| 100,000 continuously active agents, 10 events/batch | 100,000 | 10 | ~3,333 | **120 million events/h** |

In the "100k concurrent" scenario we cannot automatically continue assuming 1 million events/h. Instead, **for 1 million/h, average fraction of concurrently sending agents × events/batch ≈ 0.08333**. For example, a 10-event batch implies ~0.83% continuously sending agents, if the others send nothing during that hour. This is NOT an estimate of actual user behaviour: it is an identified ambiguity.

### Burst after the weekend

| Burst | Calculation | Hypothesis only |
| --- | --- | --- |
| 20% of 100,000 agents send in one tenth of a second? | Unrealistic extreme — do not assume without a requirement | Requires tracing client behaviour |
| 20,000 agents send within 10 seconds | ~2,000 batches/s; at 10 events/batch ~20,000 events/s | Separate chaos/load test, NOT production size |
| 100,000 agents send within 10 seconds | ~10,000 batches/s, event size unknown | Upper stress scenario, do not pay for permanent capacity without SLA |

**Burst protection:** client jitter/backoff, payload/batch limits, quota per tenant, HTTP backpressure and durable SQS; ASG does not scale instantly, so short bursts require initial spare ingress capacity, admission control and a queue.

## 3. Network, DB and storage models

**Example (not a fact):** 1 KiB raw payload per event × 1 million events/h = 0.954 GiB/h ≈ 0.271 MiB/s on average; 8 hours at this load ≈ 7.63 GiB/day; 22 working days ≈ 167.85 GiB/month; 90 working days ≈ 686.65 GiB of **raw** payload. Excludes TLS, HTTP headers, JSON overhead, indexes, WAL/binlog, aggregates, backup, replication, deduplication and retention. Formulas hold only if "1 KiB" actually means 1,024 bytes of serialised data.

**Do not confuse 300 GB of current DB with new production baseline capacity:** it may contain demo/test customer dumps with an unrepresentative distribution.

**Example model:** storage_hot ≈ retained_events × indexed_bytes/event × replication/copies factor + aggregates + metadata. **Do not multiply RDS Multi-AZ standby storage a second time on top of quoted price** if published rate already includes both nodes. Hot data horizon is determined by privacy policy and actual queries; S3 archive requires separate export/deletion/replay logic.

**DB capacity:** connection count ≠ useful throughput. Benchmark transactions/s, rows/s, p95 SQL query, CPU, locks, buffer pool hit, IO latency/IOPS, read/write QPS, batch commit size and connection pool waits. Scale up RDS only after indexes/queries/retention and consumer limits.

## 4. AI / Web / B2C — separate from ingestion

- **Reads:** DAU × dashboard openings/session × requests/API-call; these parameters are missing, so web RPS is not estimated. First measure p95/p99 GET/POST separately.
- **Evening reports:** reports/day × LLM requests/report × input/output tokens × tariff and retry multiplier; do not add to events/s. External LLM limits, cost/tenant, caching and time-zone distribution.
- **Revenue/freemium:** conversion, retention, SLA, maximum free-user requests — product-owner decision. Without this, 100,000 users do not guarantee profitability.
- **B2C launch:** recalculate load/storage/availability in months 7–12; FinOps "~$4.1k/month" is **pilot only**, not proven B2C cost.

## 5. Selecting instance sizes and counts

Benchmark in staging/isolated load-test environment on actual workload types (without personal data):
1. Determine **actual batch distribution p50/p95/p99**, payload size, N concurrent, mean/peak/99p RPS, events/s, writes/reads, LLM.
2. On one EC2 instance determine sustainable batches/s and p95 ack latency **at 50–70% CPU and sufficient memory/thread headroom**. Experimental starting range, not universal norm.
3. Measure throughput of **one consumer** (messages/s) and MySQL commit ceiling; set max workers no higher than DB connection/IOPS limits.
4. Production ingress/web size: at least **2 instances in 2 AZs** for AZ-loss scenario; test N-1 capacity. If one of two cannot support agreed load, increase number/type.
5. Scale by workload metrics and lag, not CPU alone. Account for EC2/Windows boot cold start and pre-warm capacity before morning peak; no Spot as sole ingestion.
6. Load test: 1 million events/hour, bursts 2k/10k batches/s **as separate stress profiles**, 15–20 min MySQL loss, multi-user tenant flood, lag and drain. Peak 10k/s is NOT an SLA promise without dedicated budget and test results.
7. Confirm configuration cost in AWS Pricing Calculator and update FinOps.

### Physical limits (collect before claiming "supports 100k")

ALB targets/LCU, EC2 network bandwidth and warmup, SQS message size and throughput, SQS retention and DLQ, RDS max_connections/IOPS/free space, LLM quotas, NAT/TGW and Internet egress; .NET GC, thread pool, connection pool, background job queue. Verify AWS quotas and regional values in actual account.

## 6. System Design matrix: what exists and what does not

| Dimension | Documentation status | Evidence |
| --- | --- | --- |
| Problem / goals / scope | [PRD-01](../prd/01-hosted-b2b.md) | Exercise facts |
| User journeys / functional scenarios | [SDD specification](../../specs/001-hosted-foundation/spec.md) | Proposed acceptance |
| NFR / SLO / SLA / RTO / RPO | [PRD-02](../prd/02-production-readiness.md) | Values not approved |
| Capacity and back-of-envelope | **This document** | Calculations and scenarios; sizing NOT confirmed |
| API / idempotency / consistency | [DDD/DFD](02-ddd-and-dfd.md), SDD | Agent/TempCore contract unknown |
| Data model / tenant isolation | DDD/DFD, [Security](06-security-devsecops.md) | Requires code and negative tests |
| Availability / failure domains / DR | [A/B](03-variants-selfhosted-hybrid.md), [Incident](01-incident-remediation.md) | Drills/failover not run |
| Security / privacy / threat model | [Security](06-security-devsecops.md) | Real dumps risk is P0 |
| Observability / autoscaling | [Observability](05-observability-autoscaling.md) | Threshold hypotheses, need load tests |
| Network / IAM / AWS accounts | [AWS/IaC](04-aws-accounts-and-terraform.md) | Concept, not deployed |
| Reliability / managed vs self-hosted | [A/B](03-variants-selfhosted-hybrid.md) | Choice with trade-offs |
| FinOps / operating economics | [FinOps](../finops/2026-12-cost-model.md) | Arithmetic, **not rate-card** |
| Operations / release / ownership | [PRD-02](../prd/02-production-readiness.md) | Requires appointing people |
| Year roadmap / risk gates | [12-month roadmap](../roadmap/00-year-plan.md) | Plan, not approved deadlines |
| Hidden risks / out of scope | README, ADR, QUESTIONS | Identified, not resolved |

## 7. What counts as evidence

No claims of "supports", "complies with WA", "meets SLA" before **load tests, incident drills, cost verification, privacy audit, security gates and owner approval**. Mark all proposed thresholds as assumptions.

**Sources:** [AWS EC2 Auto Scaling with custom metrics](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-target-tracking.html), [AWS SQS backlog per instance](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-using-sqs-queue.html).

**Additional capacity estimate:** Redis read hit/miss and fallback SQL request amplification, p95 Redis latency, consumer/backlog; Client VPN user connections, GitHub Actions deploy capacity, migration SQL locks. Data does not allow choosing Redis/EC2 type without load test.
