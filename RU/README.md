# TempCompany — ответ на тестовое задание Brokeree

> **Как читать документ.** Это ответ на тестовое задание: сначала проблема и инцидент, затем выбор между платными решениями A1/A2 и строгим открытым вариантом B, стоимость, первые шаги и границы доказательств.
>
> **Язык:** русский · [English edition](../EN/README.md) · [Расшифровка сокращений](docs/ABBREVIATIONS.md).
>
> Статусы, факты задания, гипотезы, расчёты и технические ограничения сохранены. Ссылки на проверяемые требования ведут к соответствующим пунктам спецификации.


**Предварительные архитектурные мысли, 1 декабря 2026 г.** Это проектное решение, не развёрнутая инфраструктура и не подтверждённые SLA. Основной ответ рассчитан на защиту за 5–10 минут. Подробные материалы сохранены для обсуждения: [разбор инцидента](docs/architecture/01-incident-remediation.md), [сопоставимая экономика](docs/finops/2026-12-cost-model.md), [полный System Design](docs/architecture/00-full-system-design.md), [архитектура S0–S5](docs/architecture/11-stage-aware-architecture.md), [годовой roadmap](docs/roadmap/00-year-plan.md).

## 1. Какую проблему решаем

Компания продаёт около 200 коробочных B2B-инсталляций (~8 000 пользователей), но впервые должна сама эксплуатировать hosted-продукт: ограниченный B2B pilot за ~6 месяцев, затем B2C/freemium и рост к 100 000 активных пользователей через год. Бюджет — несколько тысяч долларов в месяц.

Сегодня TempCore — .NET Windows Service, объединяющий ingestion, веб-кабинет и AI-отчёты. На собственных стендах компании — четыре Windows VM, MySQL, бэкап на исходной машине, чувствительные клиентские дампы и секреты, ручные Jira/RDP deployments с ожиданием 1–2 дня. Понедельничный инцидент произошёл **на сервере коробочного клиента**, а не в будущем hosted: ресурс соединений MySQL был исчерпан, три пользовательских пути отказали.

**Мой приоритет:** безопасность и восстановление данных → самостоятельная поставка на нынешние стенды → изоляция ingestion/web/AI → ограниченный hosted pilot. Предварительно выбираю **A2 (вариант A — платные managed-сервисы)**, чтобы небольшой команде не пришлось одновременно строить собственный HA MySQL, очередь и cache. Решение условно: нагрузка, восстановление, безопасность, стоимость и on-call должны быть доказаны.

## 2. Инцидент и целевой data path

Неизвестно, был ли исчерпан ADO.NET pool, серверный max_connections, либо причиной были slow SQL, долгие транзакции, блокировки или retry storm. С администратором клиента собираем доступные свидетельства; фиксируем симптомы, гипотезы и предел уверенности. Утраченные после перезапуска логи **не блокируют** работу на собственных VM.

```mermaid
flowchart LR
  AG["Desktop agents"] --> IN["HTTPS ingestion"]
  IN --> Q[("Durable queue")]
  Q --> C["Bounded idempotent consumers"]
  C --> DB[("MySQL")]
  Q -.->|"durable write confirmed"| IN
  IN -.->|"HTTP ACK"| AG
  U["Web users"] --> W["Web/API"]
  W --> DB
  W --> R[("Redis cache")]
  R -.->|"bounded miss"| DB
  W --> J["Async AI jobs"]
  J --> L["LLM"]
  J --> DB
```

**S3 logical design, не текущая инфраструктура.** HTTP success — только после durable enqueue; consumer удаляет сообщение после SQL commit. Уникальный tenant/agent/event ID защищает от повторной доставки; отдельные пулы, bounded consumers и backpressure не дают AI или всплеску исчерпать общий DB budget. Если MySQL недоступна, intake продолжает принимать события в пределах ёмкости очереди, иначе возвращает явный неуспех; web показывает контролируемую деградацию, AI jobs ожидают. Redis — cache, не источник истины. PITR на момент до удаления сообщения из очереди требует отдельно согласованного RPO/replay.

**Обязательный S2→S3 тест:** burst + 15–20 минут MySQL outage, сверка подтверждённых batch/event IDs с итоговыми строками, отсутствие пропусков/дублей в этом тесте, drain очереди до согласованного порога, alert назначенному дежурному. Без прохождения — NO-GO. [IR-001: диагностика, действия клиента, RCA, fault tests](docs/architecture/01-incident-remediation.md).

### Нагрузка: исходные данные не равны sizing

| Модель | Поток |
| --- | ---: |
| 1 млн событий за пиковый час | 277,8 событий/с в среднем за час |
| 10 событий в пачке | 27,8 HTTP batches/s |
| 100 000 одновременно работающих агентов, пачка / 30 сек | 3 333 batches/s |
| При 10 событиях в пачке в последнем сценарии | 120 млн событий/ч |

100k active ≠ 100k concurrent. Измеряем batch size/payload, burst повторов, SQL writes/s, retention, backlog age, p95/p99 и реальную скорость drain. Число EC2/VM и размер MySQL выбираем по результатам. [Capacity model](docs/architecture/00-capacity-and-system-design-checklist.md).

## 3. Два варианта задания A/B

| Критерий | A — платные сервисы (A2 Hybrid AWS, рекомендация) | B — полностью OSS на собственных/арендованных unmanaged VM |
| --- | --- | --- |
| Размещение | Dev/QA остаются on-prem; S2 Staging и S3 Prod в разных AWS accounts | Linux/.NET после PoC; независимые staging/prod VM |
| Данные и очередь | RDS MySQL Multi-AZ, SQS/DLQ, ElastiCache Redis HA на S3 | MySQL Community HA, RabbitMQ quorum/DLQ, Redis OSS HA; собственные failover/backup |
| CI/IaC | GitHub Actions OIDC, Terraform/Terragrunt, SSM; Entra Client VPN только для staging при необходимости | OSS CI, OpenTofu/Terragrunt, собственные OSS IdP/VPN |
| Security/observability | ALB/WAF (AWS или Cloudflare), IAM/SCP, CloudTrail/GuardDuty, CloudWatch/OTel | OSS HAProxy/WAF, Prometheus/Grafana/Loki/OTel; свои патчи и дежурство |
| AI | Внешний LLM API с квотами и privacy review | Собственный OSS inference, проверенная лицензия модели/стека, качество и стоимость |
| Основной риск | AWS bill, vendor dependencies и необходимость изменить TempCore | Linux/OSS/AI PoC, сложность HA и отсутствие подтверждённой 24×7 экспертизы |

**A1 — запасной платный путь внутри A:** OSS runtime на своих VM (MySQL/RabbitMQ/Redis) с оплачиваемым DBA/on-call/backup/edge/LLM. Если требуется контроль собственных серверов, сравнить котировки; это не strict B. [Все три реализации, схемы, лицензии и монетизация B](docs/architecture/13-paid-options-and-oss-economics.md).

### Экономика одного S3 pilot, USD/мес

Сравниваем одинаковые staging+prod, пилотную когорту, нагрузку, retention, RPO/RTO, часы поддержки и R отчётов одинакового требуемого качества.

| Статья | A2 | B |
| --- | --- | --- |
| Прямые расходы до AI | $3 145,45, staging+prod; WAF/часть security/EBS/transfer и support не полностью учтены | $1 040–3 060, VM + диски/traffic/offsite; проверить покрытие staging/shared |
| Труд | H_A2 часов × ставка c: app/SQL/релизы/DR/on-call; неизвестно, **не ноль** | 40–100 ч × $45–90 = $1 800–9 000; проверить покрытие staging/дежурств |
| AI | R × попытки × input/output tokens × тариф | Те же R × попытки × машинные часы × ставка машины + idle/энергия/хранение |
| Неполный subtotal до AI | $3 145,45 + H_A2 × c | $2 840–12 060 + непокрытые staging/shared |
| Полный сравнимый TCO | Не определён | Не определён |

**A2 с резервом 25% — $3 931,81; при условном потолке $4 000 остаётся $68,19** до неучтённых расходов. Это сигнал ограничить когорту и число отчётов, проверить реальный AWS Pricing Calculator и договоры, а не объявлять бюджет выполненным. Общие legacy расходы и разовые миграции учитывать одинаково, cash budget и TCO не смешивать. Для A1 нужны отдельные котировки; для B — стоимость собственного inference. Выручка поддержки B не уменьшает расчётную себестоимость пилота. [FinOps: единая модель, формулы, все стадии и B support revenue](docs/finops/2026-12-cost-model.md).

## 4. Первые три шага и дальнейший год

| Шаг / стадия | Реальный результат |
| --- | --- |
| 1 — S0, недели 1–2 | Ротация ключей, безопасные fixtures вместо дампов, независимый backup + restore, базовые метрики. Зафиксировать исторический RCA с неопределённостью, начать TeamCity PoC и измерить deployment lead time. Нет AWS workload. |
| 2 — S1, недели 3–8 | **QA самостоятельно устанавливает и откатывает сборку** на QA без ожидания RDP; Dev запускает Dev, Demo owner утверждает окно. Immutable artifact, конфигурация среды, smoke, scoped RBAC, audit. Измерить lead time против 1–2 дней. Для A2 — AWS foundation/OIDC без app runtime; для A1/B — Linux PoC, B OSS license/AI feasibility. |
| 3 — S2/S3, месяцы 3–6 | S2 — staging и fault/security/load tests; A2 ALB и DB subnet group в двух AZ, но один app EC2, RDS Single-AZ, Redis single-node. A1/B — VM staging. S3 — HA только выбранного варианта, B2B limited cohort после signed cost/DR/security/on-call gates. |
| S4/S5, месяцы 7–12 | B2C beta cohorts, freemium/tenant quotas и AI economics; scaling по фактической нагрузке. Cells, TGW, multi-region — только по доказанной необходимости. |

На существующих VM TeamCity строит один версионированный артефакт, deploy runner выполняет утверждённые действия только для целевой среды, Jira записывает результат, не требует ручного исполнителя. При ошибке smoke — возврат предыдущего совместимого бинарника и конфигурации; SQL downgrade не автоматизируется, миграции Expand/Migrate/Switch/Contract с N−1/N. Demo/критичные релизы вне пика/презентаций; коробочные клиенты продолжают работать, не мигрируем все 200 сразу.

[Windows self-service delivery](docs/architecture/14-legacy-windows-delivery.md) · [Стадийная архитектура](docs/architecture/11-stage-aware-architecture.md) · [Roadmap](docs/roadmap/00-year-plan.md).

## 5. Кто действует и кто отвечает

| Действие | Ответственный |
| --- | --- |
| Dev / QA / Demo | Разработчик / QA / Demo owner инициируют только свой стенд; TeamCity исполняет и протоколирует |
| Hosted Prod | QA и code owner проверяют, release owner утверждает, автоматизированный pipeline исполняет |
| SQL-схема, запросы, корректность данных | Backend lead / .NET-команда во всех вариантах |
| MySQL restore и failover | A2: platform owner инициирует restore с backend lead и проверяет результат; AWS обслуживает managed-инфраструктуру. A1/B: назначенный MySQL engineer также переключает узлы и обслуживает репликацию; A1 может привлечь подрядчика по SLA. Backend lead сверяет данные |
| Ночной критический alert | Назначенный product/platform on-call по runbook; sysadmins отвечают за host/network. DBA и backend lead — эскалация по типу сбоя. Без реально обеспеченного покрытия не обещать SLA |

Golden Signals: latency p95/p99, traffic, errors, saturation; SQS backlog per worker и age (A2) с DB connection cap; для B аналогичные RabbitMQ метрики. Alert при угрозе данных, безопасности или критической недоступности; AI deadline — отдельный SLO. Клиентская техническая диагностика и GenAI traces отделены от activity data, без raw URL/window titles/prompt; отказ telemetry не блокирует ingestion. [Observability](docs/architecture/05-observability-autoscaling.md) · [Client/GenAI](docs/architecture/12-client-and-ai-observability.md) · [DevSecOps](docs/architecture/06-security-devsecops.md).

## 6. Личный опыт, осознанные ограничения и защита

**IaC — главная сильная сторона:** создавал multi-account AWS через повторно используемые AWS CDK компоненты, сокращая развёртывание окружений **с недель до часов**. Поэтому здесь предлагаю воспроизводимый provisioning и self-service delivery. Также создаю и применяю AI-инструменты для инженерных задач.

**FinOps:** в проектах сокращал AWS-расходы до 40–50%. Здесь применяю принцип измерения workload перед sizing; конкретный механизм прошлой экономии без подтверждения не приписываю себе. Координировал IaC-группу из пяти инженеров; не выдаю численность команды за измеренный эффект. Terraform/Ansible есть в опыте, Terragrunt — предлагаемое решение.

**Не делаем сейчас:** EKS/микросервисы ради архитектуры, шардирование MySQL и multi-region DR без доказанной необходимости. Собственный LLM hosting отложен для A1/A2, но обязателен для strict B. Самые хрупкие места — разделение TempCore, SQL capacity, PITR/replay, качество/cost AI и реально обеспеченное дежурство. B может зарабатывать на поддержке/внедрении/обучении и freemium; это отдельная [бизнес-гипотеза](docs/architecture/13-paid-options-and-oss-economics.md), не источник подтверждённого финансирования пилота.

| Время защиты | Содержание |
| --- | --- |
| 0:00–1:00 | Ответственность за hosted и клиентский инцидент |
| 1:00–2:30 | Схема пачки, durable ACK, отказ БД, capacity |
| 2:30–4:00 | A/B, A1 как запасной путь, одинаковая экономика и выбор A2 |
| 4:00–6:00 | Три шага: безопасность/restore, self-service Windows, ограниченный pilot |
| 6:00–7:00 | IaC-история, осознанный отказ, остаточный риск |

**Метод и статус:** ИИ применялся для анализа, вопросов и технического редактирования. Документация — предварительные мысли; нагрузочные/DR/security/CI тесты, AWS Pricing Calculator и официальный Well-Architected Tool **не запускались**. [SDD TC-001—TC-036](specs/001-hosted-foundation/spec.md) · [Задачи](specs/001-hosted-foundation/tasks.md) · [PRD](docs/prd/02-production-readiness.md). Фактическое время подготовки не установлено по репозиторию: кандидат указывает реальное время перед отправкой, не выдумывая соблюдение 45–90 минут.
