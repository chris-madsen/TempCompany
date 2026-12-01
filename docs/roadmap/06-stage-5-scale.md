# Стадия 5 — Scale & Optimize (месяцы 10–12)

**Статус:** NOT STARTED · **Цель:** подготовить реальную производительность и экономику к бизнес-цели ~100 000 активных пользователей. [Годовой план](00-year-plan.md).

## Deliverables

- [ ] Растить production только по cohort-based rollout, failure-domain N-1 и measured ingress/consumer capacity, а не по календарю.
- [ ] Бенчмарки масштаба 100k registered/active с честным concurrency и batch distribution, вечерний LLM spike, SQL read/write QPS; документировать реальные RPS и прогноз хранения. [CAP-001](../architecture/00-capacity-and-system-design-checklist.md).
- [ ] Rightsizing ASG, Windows Worker→Linux .NET где PoC подтвердил совместимость; короткие lifecycle для verbose logs; S3 cold archive только по утверждённому retention.
- [ ] Spot только на прерываемых batch/AI jobs при idempotent retry и On-Demand minimum; Savings Plans после измерения устойчивого baseline.
- [ ] Cloudflare/WAF abuse telemetry, GuardDuty and Security Hub findings review, SAST/DAST/SCA continuity, quarterly backup restore and incident drills.
- [ ] Пересчитать реальный счет AWS включая RDS/IOPS, NAT/TGW, WAF/Cloudflare, security, log/archive, LLM и support hours; вести cost per accepted million events/per active tenant.
- [ ] Quarterly Well-Architected Tool review, обновление P0/HRI, roadmap Year 2 и explicit RPO/DR trade-off.

## Gate

**Владелец:** Product owner + Platform/FinOps + .NET lead + security/privacy + QA. **Успех:** документированный capacity envelope, SLO, cost и security gates для фактической нагрузки; цель 100k — **бизнес-гипотеза**, не обещание инженера. **Статус:** NOT RUN.
