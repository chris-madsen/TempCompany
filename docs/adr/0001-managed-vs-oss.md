# ADR-0001. Два варианта размещения — self-hosted OSS и гибридный AWS

**Статус:** proposed, не утверждено. **Внутренняя маркировка:** **A = полностью self-hosted OSS**, **B = Hybrid AWS** (рекомендуемый для первого hosted B2B pilot). **ВАЖНО:** в оригинальном задании Brokeree буквенные обозначения противоположны: A — платные сервисы, B — OSS. По просьбе кандидата здесь A/B переставлены; при окончательной сдаче работодателю следует сохранить исходные обозначения или явно оговорить переименование.

## Решение

**Вариант A — Self-hosted OSS:** Linux после PoC переносимости Windows TempCore, HAProxy, RabbitMQ quorum, MySQL Community, **Redis OSS 8 под AGPLv3**, Prometheus/Grafana/Loki, резервные VM и собственные backups. Платим инженерными часами, сложным failover, on-call и риском Linux-несовместимости.

**Вариант B — гибридный AWS:** Dev/QA/Demo остаются на существующих VM, staging и production в отдельных AWS-аккаунтах, платные managed RDS MySQL Multi-AZ, SQS, **ElastiCache Redis OSS**, Windows EC2 ASG, **Client VPN Entra SAML в Staging account напрямую к Staging VPC (S2)**; Network/TGW и Site-to-Site только при появлении реальной необходимости, централизованные Security/Log Archive. **Cloud staging/prod CI/CD выполняет GitHub Actions с OIDC/STS**, а не TeamCity; локальный TeamCity не является облачным деплой-оркестратором. **Человеческий Client VPN** использует SAML 2.0 через Microsoft Entra ID; необязательный **Site-to-Site VPN** использует IPsec PSK/сертификаты, не SAML. VPN-доступ только до staging, к production — отдельные IAM/SSM роли.

## Почему рекомендуется B

Около шести месяцев на hosted B2B pilot, исходно два sysadmin без эксплуатации клиентского продукта; managed DB/queue/cache сокращают платформенный операционный риск. Но цена AWS, нагрузка Windows, SAML Client VPN, Redis, LLM и логи требуют проверки по реальному sizing, а не только красивой схеме.

## Обязательные эксплуатационные решения

- Миграции БД по **Expand → Migrate → Switch → Contract**, с совместимостью N−1/N: старое приложение продолжает работать на новой расширенной схеме, rollback бинаря не требует rollback SQL.
- Redis — **только ускоряющий слой**, не источник истины или дедупликации; его отказ не должен вызывать DB connection storm.
- Observability — четыре **Golden Signals: Latency, Traffic, Errors, Saturation**, SLO/error-budget alerts и обязательные компоненты Redis/MySQL/queue/Client VPN.
- **RTO/RPO, retention, стоимость AWS и совместимость Windows → Linux остаются гипотезами** до проверки.

**Стадийность:** [ARCH-STAGES](../architecture/11-stage-aware-architecture.md): S0 исходные VM без AWS, S1 baseline без runtime, S2 staging Single-AZ, S3 Prod 2AZ и ограниченный B2B pilot, S4–S5 B2C по реальной нагрузке. Не развертывать все аккаунты и HA в S1.

**Подробности:** [два варианта](../architecture/03-variants-selfhosted-hybrid.md), [VPN](../architecture/08-identity-and-vpn.md), [GitHub Actions и миграции](../architecture/09-github-actions-and-db-migrations.md), [Redis](../architecture/10-redis-role-and-failure.md), [Golden Signals](../architecture/05-observability-autoscaling.md), [FinOps](../finops/2026-12-cost-model.md), [решения GrillMe](../QUESTIONS.md).
