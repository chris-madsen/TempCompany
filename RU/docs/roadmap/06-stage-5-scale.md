# Стадия 5 — Scale & Optimize (месяцы 10–12)

> **Сначала о главном.** Рост к 100 000 активным пользователям — бизнес-цель, а не техническая гарантия. Масштабируем только по замерам.
>
> **Язык:** русский · [English edition](../../../EN/docs/roadmap/06-stage-5-scale.md) · [Словарь сокращений](../ABBREVIATIONS.md). Смысл тестов и ограничения исходной версии не меняются.


**Статус:** NOT STARTED · **Цель:** подготовить реальную производительность и экономику к бизнес-цели ~100 000 активных пользователей. [Годовой план](00-year-plan.md).

## Реальная архитектура стадии

S5 — **capacity-driven branch**, а не автоматическое включение десятков EC2: после измерения активной concurrent аудитории масштабируем S3/S4 app, MySQL и Redis. Если один SQL/tenant failure domain становится проблемой, отдельный ADR решает, нужно ли делить на tenant cells с раздельными DB/очередями. Network/TGW/Tooling/DR аккаунты — только после обоснования и cost approval. [ARCH-STAGES §6](../architecture/11-stage-aware-architecture.md).

## Развилки A1 / A2 / B на этой стадии

**Путь A1/A2/B:** **A1** scale VM + контрактной DBA/on-call поддержки, **A2** scale AWS EC2/RDS/SQS/ElastiCache по реальной нагрузке и цене, **B** scale собственных OSS DB/queue/cache **и локального AI inference** с OpenTofu/OSS CI. Cell/sharding/DR только после измеренного bottleneck и отдельного ADR. Валовая выручка поддержки B сравнивается с реальным TCO (VM+staff+CPU/GPU), а не с $0. [Матрица](../architecture/13-paid-options-and-oss-economics.md).

## Deliverables

- [ ] Растить production только по cohort-based rollout, failure-domain N-1 и measured ingress/consumer capacity, а не по календарю.
- [ ] Бенчмарки масштаба 100k registered/active с честным concurrency и batch distribution, вечерний LLM spike, SQL read/write QPS; документировать реальные RPS и прогноз хранения. [CAP-001](../architecture/00-capacity-and-system-design-checklist.md).
- [ ] Rightsizing ASG, Windows Worker→Linux .NET где PoC подтвердил совместимость; короткие lifecycle для verbose logs; S3 cold archive только по утверждённому retention.
- [ ] Spot только на прерываемых batch/AI jobs при idempotent retry и On-Demand minimum; Savings Plans после измерения устойчивого baseline.
- [ ] Cloudflare/WAF abuse telemetry, GuardDuty and Security Hub findings review, SAST/DAST/SCA continuity, quarterly backup restore and incident drills.
- [ ] Пересчитать реальный счет AWS включая RDS/IOPS, NAT/TGW, WAF/Cloudflare, security, log/archive, LLM и support hours; вести cost per accepted million events/per active tenant.
- [ ] Quarterly Well-Architected Tool review, обновление P0/HRI, roadmap Year 2 и explicit RPO/DR trade-off.

## Клиентская и GenAI observability — стадия 06

**S5: измеряемая масштабируемость.** Проверить extreme case 100k simultaneously online agents × 1 diagnostic request/5 min ≈333 requests/s и 9,6 млн/8 часов (отдельный поток, а не прогноз). Dynamic sampling, cardinality guards, retention, trace storage and `cost per 1k agent-days`; защитить от false collection PII. **Gate:** DO-07/[TC-032](../../specs/001-hosted-foundation/spec.md#tc-032) с бюджетом и security approval; telemetry не вызывает масштабирование бизнес-consumers. 

**Детали и acceptance:** [OBS-CLIENT-001](../architecture/12-client-and-ai-observability.md). **Статус:** NOT STARTED / NOT TESTED.

## Gate

**Владелец:** Product owner + Platform/FinOps + .NET lead + security/privacy + QA. **Успех:** документированный capacity envelope, SLO, cost и security gates для фактической нагрузки; цель 100k — **бизнес-гипотеза**, не обещание инженера. **Статус:** NOT RUN.
