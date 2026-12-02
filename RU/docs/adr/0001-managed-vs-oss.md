# ADR-0001. Два режима задания: A платные сервисы (A1 Self-hosted, A2 Hybrid AWS) и B строгий OSS

> **Как читать документ.** Это запись архитектурного решения: A1 и A2 относятся к платному варианту A, B означает строгое применение открытых компонентов без платных управляемых сервисов.
>
> **Язык:** русский · [English edition](../../../EN/docs/adr/0001-managed-vs-oss.md) · [Расшифровка сокращений](../ABBREVIATIONS.md).
>
> Статусы, факты задания, гипотезы, расчёты и технические ограничения сохранены. Ссылки на проверяемые требования ведут к соответствующим пунктам спецификации.


**Статус:** PROPOSED — требуется выбор product owner, реальный бюджет и PoC. **Дата:** 2026-12-01. **Исходный PDF, страница 3:** A = платные облачные managed-сервисы и инструменты допустимы; B = никаких платных лицензий/managed-сервисов, только OSS на собственных/арендованных VM. Бюджет несколько тысяч $/мес, шестимесячный hosted B2B и B2C к году.

## Контекст

TempCore — Windows Service со слитыми ingest/web/AI, неизвестным контрактом повторных событий, общим MySQL и ручными деплоями. Для B2B первый pilot особенно важны исправление клиентского MySQL инцидента, secrets/PII, backup/restore, отдельная очередь событий, CI и реальные runbooks. Прежняя обратная нумерация A=OSS/B=AWS **отменена** во всех активных архитектурных документах.

## Решение: три реализации в рамках двух вариантов PDF

| Режим | Реализация | Что оплачивается | Остаточный риск |
| --- | --- | --- | --- |
| **A1 — Paid Self-hosted OSS** | ОС Linux+OSS MySQL/RabbitMQ/Redis/HAProxy на **собственных VM**, внешние профессиональные службы | VM + contracted DBA/on-call/offsite backup/edge/monitoring (что выбрано) + внешний LLM API | HA и качество кода остаются у нас, контрактный SLA ≠ фактический recovery |
| **A2 — Paid Hybrid AWS** (**рекомендация** для первого пилота) | Dev/QA на старых VM, Staging AWS S2, Prod AWS S3 в отдельном account, RDS MultiAZ/SQS/ElastiCache/EC2/GHA OIDC | Managed RDS/Redis/queue, cloud ops, WAF/security/LLM API, support | SQL saturation и PII/tenant leakage не решаются одной AWS инфраструктурой; реальная сумма неизвестна |
| **B — 100% OSS platform** | Linux на unmanaged own/rented VM, RabbitMQ/MySQL/Redis OSS, OpenTofu/OSS CI/IdP/WAF, **собственное LLM inference на OSS model/runtime** | VM, storage, трафик, сотрудники, независимые резервные копии; **не платные лицензии или сторонние managed сервисы** | Linux/.NET portability, OSS model/hardware licensing, GPU/TCO, отсутствие on-call/DBA экспертизы |

**Рекомендация A2** только после S0 P0 security/backup/MySQL evidence, S1 minimal foundation, S2 staging load/idempotency/recovery tests и **подтверждённой сметы**, затем S3 limited B2B production. Если A2 не проходит бюджет, сравнить A1 contract-supported VM, а B — только после полного Linux/OSS/AI inference PoC; не выдавать strict B за бесплатный и готовый.

## Почему A1 ≠ B, хотя оба могут использовать один OSS runtime

A1 **покупает** часть сервисного и операционного слоя (DBA/backup/edge/LLM), а B обязуется **самостоятельно** предоставлять каждый сервис на OSS и не зависеть от платных managed компонентов. A1 может продолжить использовать текущий внешний LLM API; B **нет** — self-hosted OSS модель и inference обязательны, если понимать «полностью Open Source» буквально. Для AI-модели нужны не просто открытые веса, а проверка выбранной лицензии. Для B Terraform (новые BUSL версии), TeamCity/Jira, GitHub Actions SaaS и Windows runtime не являются допустимыми **обязательными** target-зависимостями. Исходные VM в S0 не становятся OSS от переименования; B начинает миграцию.

**Модель монетизации B (бизнес, не инфраструктурная закупка):** оплачиваемая поддержка/SLA, миграция и внедрение, интеграции, обучение, hosted freemium на собственных OSS-серверах. Продаём услуги, **не покупаем** managed runtime. Если под B понимается также публикация кода TempCore, правообладатель должен разрешить OSS-лицензию; в оригинальном PDF это не дано. [Модели доходов и ограничения](../architecture/13-paid-options-and-oss-economics.md).

## Что будет реализовано на каждой стадии

- **S0 (W1–2):** только существующие четыре VM, диагностика клиентской аварии через согласование с клиентом, секреты, клиентские дампы, off-host backup/restore.
- **S1 (W3–8):** A2 minimal AWS foundation/OIDC без app runtime; A1 платный support/VM Linux PoC; B лицензии Linux/CI/OpenTofu/AI feasibility.
- **S2 (M3–4):** A2 AWS staging: ALB/DB subnet group в двух AZ, app/RDS Single-AZ и Redis single-node, SQS; A1 и B — staging OSS на VM (B также свой LLM inference, A1 external LLM).
- **S3 (M5–6):** A2 AWS 2AZ hosted pilot; A1 собственные VM HA + paid SLA; B собственные OSS VM HA + self-hosted LLM. Только подтверждённая выбранная архитектура проходит gate.
- **S4–S5:** B2C beta cohorts и рост строго по measured concurrency, capacity и cost; cells/DR по отдельному ADR, не по календарю.

## Условия принятия

1. Без реального backup/restore, очистки клиентских данных на non-prod, ротации secrets и проверенных на S2 сценариев burst/DB outage, ACK reconciliation, drain и alert нельзя переходить к hosted запуску. Отсутствие исторических RCA-материалов не блокирует S1.
2. Без TempCore .NET PoC и доказательства idempotency/backpressure/DB connection budget нельзя обещать независимый ingest.
3. Для A2 нужен **новый AWS Pricing Calculator**, включая WAF/Cloudflare, Redis, LLM, security, Client VPN (если нужен) и support, поскольку иллюстративный S3 уже ≈$3.93k с резервом ДО части затрат.
4. Для A1 нужны договор/цена DBA/on-call/offsite backup и независимые VM failure domains.
5. Для B нужен подтверждённый лицензиями **полный OSS target**, self-hosted AI model inference, безопасная эксплуатация и TCO без скрытых paid tools.

**Детали:** [Сравнение и монетизация](../architecture/13-paid-options-and-oss-economics.md), [архитектура по стадиям](../architecture/11-stage-aware-architecture.md), [Incident IR-001](../architecture/01-incident-remediation.md), [FinOps](../finops/2026-12-cost-model.md), [SDD](../../specs/001-hosted-foundation/spec.md).
