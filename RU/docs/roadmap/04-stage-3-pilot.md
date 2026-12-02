# Стадия 3 — Hosted B2B Pilot (месяцы 5–6)

> **Сначала о главном.** Первый hosted B2B — небольшой контролируемый пилот с дежурством, проверкой восстановления и ограниченным числом клиентов.
>
> **Язык:** русский · [English edition](../../../EN/docs/roadmap/04-stage-3-pilot.md) · [Словарь сокращений](../ABBREVIATIONS.md). Смысл тестов и ограничения исходной версии не меняются.


**Статус:** NOT STARTED · **Цель:** ограниченный клиентский hosted-production с понятным владельцем и проверяемым восстановлением. [Годовой план](00-year-plan.md).

## Реальная архитектура стадии

**Только для A2 впервые появляется Hosted Production AWS:** независимый Prod account/VPC, две AZ для app и управляемой DB/Redis HA. Network account/TGW не покупаем, если нет нужды в multi-VPC transit; инженеры в Prod через IAM Identity Center/SSM, а не офисный VPN. Схема [ARCH-STAGES §5](../architecture/11-stage-aware-architecture.md). Pilot — **несколько B2B tenants**, не архитектура на 100k одновременно активных агентов.

## Развилки A1 / A2 / B на этой стадии

**Путь A1/A2/B:** **A1** — self-managed OSS VM HA на независимых hosts, paid DBA/on-call/offsite backup/edge и внешний LLM API; **A2** — описанный ниже AWS Prod 2AZ с RDS/SQS/ElastiCache/GHA/GuardDuty и внешним LLM; **B** — тот же класс self-hosted OSS HA, **но без paid managed dependencies** и с **собственным OSS inference** (GPU/CPU+модель по лицензии). **NO-GO для B**, если Linux compatibility, 24×7 DBA/SRE, local LLM quality/cost и restore не проверены. [Подробности](../architecture/13-paid-options-and-oss-economics.md).

## Deliverables

- [ ] **Только после S2 gate:** Production AWS account, ALB/WAF+TLS, Windows EC2 ASG минимум в двух AZ для stateless ingestion/web (после успешного .NET PoC); private RDS MySQL Multi-AZ, Redis primary+replica Multi-AZ, SQS+DLQ, KMS/Secrets; CloudTrail/GuardDuty/IAM. [AWS](../architecture/04-aws-accounts-and-terraform.md).
- [ ] Отдельный prod/app + production-стек с минимальными правами на DB, network boundaries, edge origin lock, per-tenant quotas, ограничение AI LLM payload/токенов.
- [ ] Release approval через GitHub Actions OIDC → staging → GitHub Environment production approval, immutable artifact, canary по нескольким B2B tenants, rollback кода, контроль совместимости schema и on-prem.
- [ ] On-call rota + владелец DB/инцидента + согласованные рабочие часы SLO; реальный алерт до человека, runbook, postmortem exercise.
- [ ] Backup/PITR drill, fault-injection MySQL 15–20 мин, прерывание compute, подтверждение event_id reconciliation, N-1 capacity. [IR-001](../architecture/01-incident-remediation.md).
- [ ] SAST/DAST/SCA/secret/IaC policy gate, GDPR/privacy review, AWS Well-Architected gap remediation и официальный WA Tool review при наличии workload. [WAFR](../architecture/07-aws-well-architected-review.md).
- [ ] Actual AWS Price Calculator + Cloudflare/WAF/GuardDuty/LLM budget, daily cost alerts, SLO dashboards, план расширения. [FinOps](../finops/2026-12-cost-model.md).

## Клиентская и GenAI observability — стадия 04

**S3: Production только для B2B pilot tenants.** Минимальная техническая диагностика sync failures, queue-age, last-successful-sync, версий; sampled client→server tracing, AI token/error/cost dashboards. Diagnostics API с schema allowlist, tenant auth, quotas; collector отказ не нарушает durable ACK. Проверить on-call alert на массовую деградацию и privacy/cost approval. **Gate:** [TC-029](../../specs/001-hosted-foundation/spec.md#tc-029)—032, synthetic evidence, controlled rollout; не подключать все коробочные клиенты. 

**Детали и acceptance:** [OBS-CLIENT-001](../architecture/12-client-and-ai-observability.md). **Статус:** NOT STARTED / NOT TESTED.

## Gate

**Владелец:** Product owner approves release; .NET/DevOps + privacy/security owner + QA submit evidence. **Успех:** отсутствуют неисправленные блокирующие P0 privacy/security/data-loss риски, подтверждены реальные RTO/RPO, пилот работает с включённым rollback/kill switch. **Нельзя:** мигрировать 200 компаний сразу или заявлять готовность B2C. **Статус:** NOT RUN.

**Pilot readiness дополнен:** Redis ElastiCache OSS primary/replica Multi-AZ в private subnets, Client VPN SAML Entra живёт **в staging account** и не маршрутизируется в Prod, GitHub Actions cloud deploy и отдельный SQL CONTRACT gate, Golden Signals + SLO error budget, Redis-failover/DB stampede drill. Прежняя условная модель $4 099/мес включала **опциональные TGW/Site-to-Site**, не полностью учитывала WAF/security/LLM; перед pilot **обязателен новый реальный pricing и formal budget approval**.
