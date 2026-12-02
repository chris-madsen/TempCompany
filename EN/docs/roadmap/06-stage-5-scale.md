# Stage 5 — Scale & Optimize (months 10–12)

> **The key point first.** Growth to 100,000 active users is a business target, not a technical guarantee. Scale only from measurements.
>
> **Language:** English · [Russian edition](../../../RU/docs/roadmap/06-stage-5-scale.md) · [Acronyms](../ABBREVIATIONS.md). Test intent and original constraints are unchanged.

**Status:** NOT STARTED · **Goal:** prepare actual performance and economics for the business target of ~100,000 active users. [Year plan](00-year-plan.md).

## Actual stage architecture

S5 is a **capacity-driven branch**, not automatic activation of dozens of EC2 instances: after measuring active concurrent users, scale S3/S4 app, MySQL and Redis. If one SQL/tenant failure domain becomes a problem, a separate ADR decides whether to split into tenant cells with separate DBs/queues. Network/TGW/Tooling/DR accounts only after justification and cost approval. [ARCH-STAGES §6](../architecture/11-stage-aware-architecture.md).

## A1 / A2 / B branches at this stage

**A1/A2/B path:** **A1** scales VMs + contracted DBA/on-call support; **A2** scales AWS EC2/RDS/SQS/ElastiCache by actual load and price; **B** scales own OSS DB/queue/cache **and local AI inference** with OpenTofu/OSS CI. Cell/sharding/DR only after measured bottleneck and separate ADR. Compare gross B support revenue with actual TCO (VM+staff+CPU/GPU), not $0. [Matrix](../architecture/13-paid-options-and-oss-economics.md).

## Deliverables

- [ ] Grow production only through cohort-based rollout, failure-domain N-1 and measured ingress/consumer capacity, not by calendar.
- [ ] Benchmarks at 100k registered/active scale with honest concurrency and batch distribution, evening LLM spike, SQL read/write QPS; document actual RPS and storage forecast. [CAP-001](../architecture/00-capacity-and-system-design-checklist.md).
- [ ] Rightsize ASG, Windows Worker→Linux .NET where PoC confirms compatibility; short lifecycle for verbose logs; S3 cold archive only under approved retention.
- [ ] Spot only for interruptible batch/AI jobs with idempotent retry and On-Demand minimum; Savings Plans after measuring stable baseline.
- [ ] Cloudflare/WAF abuse telemetry, GuardDuty and Security Hub findings review, SAST/DAST/SCA continuity, quarterly backup restore and incident drills.
- [ ] Recalculate actual AWS bill including RDS/IOPS, NAT/TGW, WAF/Cloudflare, security, log/archive, LLM and support hours; track cost per accepted million events/per active tenant.
- [ ] Quarterly Well-Architected Tool review, updated P0/HRI, Year 2 roadmap and explicit RPO/DR trade-off.

## Client and GenAI observability — stage 06

**S5: measured scalability.** Test extreme case 100k simultaneously online agents × 1 diagnostic request/5 min ≈333 requests/s and 9.6 million/8 hours (separate stream, not forecast). Dynamic sampling, cardinality guards, retention, trace storage and `cost per 1k agent-days`; guard against unintended PII collection. **Gate:** DO-07/[TC-032](../../specs/001-hosted-foundation/spec.md#tc-032) with budget and security approval; telemetry does not trigger business-consumer scaling.

**Details and acceptance:** [OBS-CLIENT-001](../architecture/12-client-and-ai-observability.md). **Status:** NOT STARTED / NOT TESTED.

## Gate

**Owner:** Product owner + Platform/FinOps + .NET lead + security/privacy + QA. **Success:** documented capacity envelope, SLO, cost and security gates for actual load; 100k target is a **business hypothesis**, not an engineering promise. **Status:** NOT RUN.
