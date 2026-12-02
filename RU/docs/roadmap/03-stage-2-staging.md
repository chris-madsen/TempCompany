# Стадия 2 — Architecture & Staging (A1/A2/B) (месяцы 3–4)

> **Сначала о главном.** Тестовая среда нужна для проверки новых контуров приёма, хранения, диагностики и безопасности на синтетических данных до production.
>
> **Язык:** русский · [English edition](../../../EN/docs/roadmap/03-stage-2-staging.md) · [Словарь сокращений](../ABBREVIATIONS.md). Смысл тестов и ограничения исходной версии не меняются.


**Статус:** NOT STARTED · **Цель:** доказать архитектуру на нагрузке и отказах до запуска hosted. [Годовой план](00-year-plan.md).

## Реальная архитектура стадии

**Единственный runtime AWS пока — Staging**, для синтетических данных и тестов. Entra ID SAML / AWS Client VPN размещается **непосредственно в аккаунте Staging** через VPC subnet association, **без обязательного TGW**. Site-to-Site IPsec нужен лишь для private on-prem VM routing и проектируется отдельно. Production VPC/RDS/ASG/SLA **ещё нет**. [ARCH-STAGES §4](../architecture/11-stage-aware-architecture.md). Для HA-репетиции создавать отдельный temporary prod-like профайл, не выдавать Single-AZ за HA.

## Развилки A1 / A2 / B на этой стадии

**Путь A1/A2/B:** **A1** — staging Linux VM с OSS MySQL/RabbitMQ/Redis и paid-service backup/DBA/внешним LLM; **A2** — описанный ниже AWS Staging (2 AZ network, app/RDS Single-AZ) с SQS/RDS/Redis и опциональным Client VPN Entra; **B** — staging OSS Linux VM с RabbitMQ/MySQL/Redis, **OpenTofu/OSS CI/IdP**, и отдельный benchmark **собственного OSS LLM model serving** по latency, quality, TCO и лицензии. Ни один stage не объявляется продакшеном. [Матрица](../architecture/13-paid-options-and-oss-economics.md).

## Deliverables

- [ ] Отделить приём от web/AI на уровне процесса с PoC и тестом совместимости Windows desktop agent / on-prem TempCore.
- [ ] **Staging AWS: 2 AZ network, app/RDS Single-AZ (не HA):** ALB/private Windows EC2 ingestion/web PoC, durable SQS/DLQ, bounded consumers, RDS MySQL Single-AZ и Redis OSS single-node. Idempotency + server-validated tenant binding. [DFD](../architecture/02-ddd-and-dfd.md).
- [ ] Измерить ack p50/p95/p99, attempts/duplicates, AWS network traffic, actual batch distribution, SQL inserts/locks/connection pool.
- [ ] Load: 1 млн events/h, отдельные bursts ~2 000/10 000 batches/s как стресс-профили, очередь и consumer drain при DB down 15–20 мин; N-1 test если применимо. [CAP-001](../architecture/00-capacity-and-system-design-checklist.md).
- [ ] По бенчмарку задать ingress ASG scaling по RequestCountPerTarget/validated batches/s и consumers по backlog per worker, с DB connection limits. [OBS-001](../architecture/05-observability-autoscaling.md).
- [ ] Испытать Cloudflare WAF **или** AWS WAF на ALB в staging, test origin bypass/agent 429 без CAPTCHA; DAST OWASP ZAP в staging + negative tenant tests. [SEC-001](../architecture/06-security-devsecops.md).
- [ ] Проверить encrypted backups/restore и C# security policies, отчёты CI evidence.

## Клиентская и GenAI observability — стадия 03

**S2: только AWS Staging с synthetic data.** За действующим ALB — authenticated `/api/diagnostics` + private OTel collector (не public OTLP). Проверить client attempt→ingress→SQS→consumer→MySQL, retry/span link, invalid traceparent, flood, PII redaction, collector outage. GenAI server spans: model, latency, errors, tokens, cost без raw prompts. **Gate:** DO-01—DO-06, первичная cost-per-agent оценка; не обещать staging HA. **[TC-029](../../specs/001-hosted-foundation/spec.md#tc-029)—032.**

**Детали и acceptance:** [OBS-CLIENT-001](../architecture/12-client-and-ai-observability.md). **Статус:** NOT STARTED / NOT TESTED.

## Gate

**Владелец:** .NET lead/QA/DevOps. **Успех:** ACK only after durability; отсутствие дублей при повторах; корректные ошибки при недоступности очереди; не теряются подтверждённые события в оговорённом тесте; тест выполняется на согласованном AWS Staging, без замены целевой платформы. Показаны SQL + telemetry + алерты. **Если не выполняется:** no prod. **Статус:** NOT RUN.


**Дополнено:** staging получает ElastiCache Redis OSS single-node cache/quotas (не источник истины), тесты Redis cache loss/TTL, bounded MySQL fallback; GitHub Actions OIDC staging deployment, N−1/N backward compatibility DB migration matrix, графики Golden Signals ingestion/web/queue/MySQL/Redis/AI. [Redis](../architecture/10-redis-role-and-failure.md), [CI и миграции](../architecture/09-github-actions-and-db-migrations.md).


**Topology gate A2:** ALB и private RDS subnet group покрывают две AZ; app EC2/RDS остаются single-instance, Redis single-node. Нет второго app/standby ради схемы. Проверить IaC subnet IDs/AZ. **[TC-036](../../specs/001-hosted-foundation/spec.md#tc-036), S2→S3:** воспроизводимый burst + MySQL down 15–20 мин, сверка ACK IDs с MySQL после восстановления, отсутствие дублей в тесте, drain до порога и alert назначенному дежурному; историческая RCA неопределённость не заменяет и не блокирует эти проверки. NOT RUN.
