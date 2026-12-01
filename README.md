# TempCompany — System Design / DevOps: архитектура и годовой roadmap

**Тестовое задание Brokeree (вымышленный сценарий).** Архитектурное предложение, а не описание реально работающей инфраструктуры. Дата: **1 декабря 2026 г.**  
**Главный архитектурный документ:** [Полный System Design](docs/architecture/00-full-system-design.md). **Дизайн по стадиям:** [ARCH-STAGES S0–S5 — отдельные AWS/on-prem топологии, схемы, ограничения и gates](docs/architecture/11-stage-aware-architecture.md).  
**План реализации:** [Roadmap на 12 месяцев — стадии, зависимости, владельцы и gates](docs/roadmap/00-year-plan.md).  
**Приоритет на собеседовании (5–10 минут):** проблема → инцидент и безопасность → A/B → первые шаги → риски.

**Мои две сильные профессиональные стороны — Infrastructure as Code (IaC) и создание и практическое использование AI-инструментов.** IaC — это модульность, воспроизводимость инфраструктуры и автоматизация её жизненного цикла; AI-инструменты — разработка и применение средств, помогающих решать инженерные задачи.

## 1. Контекст и главное решение

Сегодня TempCore — один .NET Windows Service, который принимает события desktop-агентов, обслуживает веб-кабинет и генерирует AI-отчёты. MySQL на одной VM, ночной дамп на той же машине, релизы вручную по RDP, отсутствуют метрики и алерты. Клиентские дампы с чувствительной историей активности и ключи LLM/БД хранятся на Dev/QA/Demo небезопасно. Понедельничный всплеск уже вызвал исчерпание ресурсов подключений MySQL и общий отказ всех компонентов.

**Бизнес-задача:** за ~6 месяцев запустить первый hosted B2B, в течение года подготовить freemium B2C с целью ~100 000 активных пользователей. Бюджет на инфраструктуру — несколько тысяч долларов в месяц.

**Рекомендация:** выбрать для пилота **B — Hybrid AWS** (существующие Dev/QA на собственных VM, Staging и Production в отдельных AWS-аккаунтах). Предложить честную альтернативу **A — Self-hosted OSS** (все компоненты на VM и собственная ответственность за HA/queue/DB). Первым исправлять **инцидент, secrets, персональные данные, backup/restore и отсутствие диагностируемости**, не начинать с EKS/полного переписывания.

**Примечание к обозначениям:** здесь **A = Self-hosted OSS, B = Hybrid AWS** по просьбе кандидата. В исходном PDF работодателя **A = платные сервисы, B = OSS**; перед сдачей это необходимо вернуть к обозначениям задания.

## 2. Что в числах: Capacity / System Design

**Исходные данные задания:** пачка от агента раз в ~30 секунд, 1 млн событий/час в пике, цель 100 000 активных пользователей (не обязательно одновременно работающих). Этого недостаточно для выбора числа EC2 и RDS.

| Модель | Примерный поток |
| --- | ---: |
| 1 млн событий/ч как среднее за этот час | **277,8 событий/с**, но это НЕ HTTP RPS |
| Если пачка = 10 событий при 1 млн событий/ч | **27,8 HTTP batches/s** |
| 100 000 одновременно работающих агентов, пачка / 30 сек | **3 333 HTTP batches/s** |
| Те же 100k агентов, в каждой пачке 10 событий | **120 млн событий/ч**, а НЕ 1 млн |
| Синхронизация 20 000 агентов за 10 секунд | **2 000 batches/s** короткого burst |

**Вывод:** сначала измерить concurrent agents, p95 batch size, bytes/event, SQL writes/s, p95 latency и retention; потом выполнить load/chaos test. Нельзя утверждать, что два EC2 и RDS уже выдержат 100 000 пользователей. [Полная модель и проверка полноты System Design](docs/architecture/00-capacity-and-system-design-checklist.md).

## 3. Целевая логическая архитектура (только S3: B2B pilot, НЕ S0–S2)

**Диаграмма ниже — состояние после S2 acceptance, на стадии S3.** S0: 4 исходные VM без AWS, S1: AWS bootstrap без workload, S2: staging Single-AZ с Redis/Client VPN, S3: AWS Prod 2AZ, S4: B2C beta, S5: масштабирование только по замерам. [Отдельные схемы S0–S5](docs/architecture/11-stage-aware-architecture.md).

```mermaid
flowchart LR
  AG["Desktop agents / web users"] --> E["Cloudflare WAF или AWS WAF"]
  E --> ALB["Prod account: ALB / TLS"]
  ALB --> ING["Ingestion EC2 ASG, private 2 AZ"]
  ING --> Q[("SQS Standard + DLQ")]
  Q --> WORK["Bounded idempotent consumers"]
  WORK --> DB[("RDS MySQL Multi-AZ")]
  ALB --> WEB["Web EC2 ASG"]
  WEB --> DB
  WEB --> CACHE[("ElastiCache Redis OSS\ncache + quotas")]
  CACHE -.->|"cache miss, bounded fallback"| DB
  DB --> AI["Async AI reports + token quotas"]
  AI --> LLM["External LLM API"]
  DC["On-prem Dev/QA"] --> VPN["S2: Staging account Client VPN + Entra SAML"]
  GH["GitHub Actions: OIDC / STS"] --> ST
  VPN -->|"VPC target subnet; no TGW by default"| ST["S2: Staging AWS account"]
  SEC["Security / Log Archive accounts"] -.-> ALB
  SEC -.-> DB
```

**Границы ответственности:** DDD для Activity Collection, Activity Ledger, Tenant & Access, Insights, AI Reports; C4/DFD для потоков и trust boundaries. DDD **не** заменяет design сети/VPC. Важнее контракт обработки: HTTP success только после durable queue write, consumer ACK после SQL commit, повтор без дублей, separate pools для web/ingest/AI. Выделение процессов потребует работы .NET-команды — просто разместить имеющийся Windows Service в двух ASG недостаточно.

**Ссылки:** [DDD/C4/DFD](docs/architecture/02-ddd-and-dfd.md), [AWS Multi-Account и IaC](docs/architecture/04-aws-accounts-and-terraform.md), [Entra SAML Client VPN](docs/architecture/08-identity-and-vpn.md), [GitHub Actions + совместимые DB migrations](docs/architecture/09-github-actions-and-db-migrations.md), [Redis и отказоустойчивость cache](docs/architecture/10-redis-role-and-failure.md).

## 4. Сравнение двух вариантов

| Критерий | A: Self-hosted OSS | B: Hybrid AWS (рекомендуемый для pilot) |
| --- | --- | --- |
| Dev/QA | Свои VM | Свои VM |
| Staging, Production | Свои VM/разные сегменты | AWS: разные accounts и VPC |
| База | Self-managed MySQL Cluster + restore | RDS MySQL Multi-AZ/PITR |
| Очередь | RabbitMQ quorum + DLQ | SQS Standard + DLQ |
| Redis | Redis OSS 8 AGPLv3, primary/replica + Sentinel | ElastiCache for Redis OSS, prod Multi-AZ / separate stage |
| VPN / SSO | Самостоятельный VPN/SSO с Entra при необходимости | AWS Client VPN + SAML Entra для людей; Site-to-Site IPsec опционально |
| Cloud CI/CD | OSS CI (Forgejo/Jenkins) | GitHub Actions OIDC + AWS IAM, Environments approvals |
| Миграции MySQL | Expand/Migrate/Switch/Contract с N−1/N | Те же совместимые миграции, отдельный DB gate |
| Наблюдаемость | Prometheus/Grafana/Loki/Alertmanager | CloudWatch + OTel/ALB/RDS/SQS |
| Главная цена выбора | DBA/HA, патчи, on-call, Linux .NET PoC | Windows/RDS/ALB/NAT/TGW, security/edge, vendor lock-in |
| Отказ | Сложный собственный failover | Managed availability, но кодовые/tenant/SQL failures остаются |

**Self-hosted OSS блокируется**, если конкретный Windows Service содержит непереносимые Windows-only зависимости: нельзя честно обещать Linux без PoC. В обоих вариантах нужна автоматизация деплоя, изоляция tenant и проверяемый recovery. [Диаграммы двух вариантов](docs/architecture/03-variants-selfhosted-hybrid.md).

## 4.1. Desktop Agent и GenAI Observability — по стадиям

**Не путать историю активности пользователя с технической телеметрией агента.** Клиентская диагностика: версия/ошибки/retries/локальный backlog/last sync; распределённые traces: client attempt → ingress → SQS → consumer → SQL; GenAI telemetry: server-side model, tokens, latency, failures, report costs. Raw URL/заголовки окон/полные LLM prompts в logs/traces запрещены по умолчанию.

**Нагрузка и порядок внедрения:** S0 — существующие on-prem логи; S1 — schema/privacy/PoC **без** новых AWS-сервисов; S2 — AWS Staging Diagnostics API + private OTel gateway на synthetic data; S3 — Prod B2B pilot *с минимальным sampling и fail-open diagnostics*; S4 — B2C cohort health/AI evaluations; S5 — cardinality, retention, cost budgets и 100k-client stress. **Отказ telemetry не должен блокировать приём событий.**

[Диаграммы, контракт, Security, FinOps и условия S0–S5](docs/architecture/12-client-and-ai-observability.md). В SDD новые [TC-029—TC-032](specs/001-hosted-foundation/spec.md) и задачи по стадиям.

## 5. Инцидент и новые эксплуатационные требования

**Не доказано**, закончились ли соединения на стороне MySQL или ADO.NET pool, были ли медленные SQL, транзакции, блокировки или retry storm. Поэтому увеличение max_connections — не самостоятельное исправление. До refactor снимаем baseline/stack traces/slow queries; после разделяем ingestion/web/AI и ограничиваем число consumers и DB connections, вводим очереди/backpressure и алерты. [Отдельный Incident IR-001 / runbook и fault-тесты](docs/architecture/01-incident-remediation.md).

**Golden Signals:** latency (ingestion p95/p99, queue age), traffic (RPS/events/s), errors (HTTP 5xx, DLQ/LLM), saturation (DB pool/CPU, Redis evictions, backlog). SLO и error-budget burn rates, а не только host CPU. [Матрица Golden Signals](docs/architecture/05-observability-autoscaling.md).

**Scalability:** ingress/web ASG — validated HTTP requests per target/batches per target; consumers — SQS backlog per worker **с ограничением DB**, AI — deadlines и квоты внешнего LLM, Spot только для прерываемых и повторяемых задач. [Observability, SLO, autoscaling](docs/architecture/05-observability-autoscaling.md).

**Security:** IAM Identity Center/MFA, SCP/CloudTrail org trail, GuardDuty/Security Hub, Secrets Manager, tenant isolation; Cloudflare WAF или AWS WAF + запрет прямого origin bypass; PR gates SAST/DAST/SCA/secret/IaC/SBOM и защищённые backup. [SEC-001](docs/architecture/06-security-devsecops.md).

**Well-Architected:** оценены все шесть pillars, но официальный AWS Tool и фактические runtime evidence **NOT RUN**. [WAFR gap review](docs/architecture/07-aws-well-architected-review.md).

## 6. Стоимость по стадиям (иллюстративно, не AWS Quote)

| Стадия | Вариант B: Hybrid AWS | Модель расходов |
| --- | --- | ---: |
| S0 (W1–2) | Только существующие on-prem VM, AWS workloads нет | **$0 новых AWS compute**; работа/backup отдельно |
| S1 (W3–8) | AWS Organizations + security/log bootstrap, без EC2/RDS/Client VPN | **Не оценено:** CloudTrail/Config/GuardDuty usage |
| S2 (M3–4) | Staging Single-AZ с Redis и Client VPN напрямую в staging VPC | **≈$835.85/мес** без резерва (условная модель) |
| S3 (M5–6) | Stage + Prod 2AZ HA, **без необязательных TGW/Site-to-Site** | **≈$3 145.45/мес**, или **$3 931.81** с резервом 25% |
| S4/S5 (M7–12) | B2C beta → measured scale | **Не оценено** без DAU/concurrency, bytes/event и LLM tokens |

**Историческая модель $4 099** включала дополнительные TGW/Site-to-Site, удалённые из default S3. При условных новых расходах WAF/security +$500/мес S3 с резервом будет **≈$4 557/мес**, без LLM. Поэтому ни один из этих ориентиров не является подтверждением бюджета. Нужен региональный AWS Pricing Calculator и выбор Cloudflare или AWS WAF до S3 gate. [Полная FinOps модель](docs/finops/2026-12-cost-model.md).

## 6.1. Независимые ревью и изменения архитектуры

Два прохода **по открытым процедурам** (не утверждение о запуске внешних агентов/официального AWS Tool): [AWS Well-Architected design-only findings](docs/reviews/2026-12-01-aws-well-architected-design-pass.md), [BMAD 16-section findings](docs/reviews/2026-12-01-bmad-infrastructure-checklist-pass.md). Основные исправления: не проектировать все AWS аккаунты/TGW в S1, напрямую Client VPN Entra→Staging VPC только в S2, Redis в обоих вариантах лишь после stage architecture PoC, стоимость **по стадиям**, 2 AZ/N−1 — только S3, B2C не включать в pilot sizing. [Подробная карта исправлений](docs/reviews/2026-12-01-remediation-crosswalk.md).

## 7. Roadmap — шесть стадий и смысл гейтов

| Время | Цель | Что будет показано |
| --- | --- | --- |
| **Недели 1–2** | Устранить P0 риски и объяснить MySQL incident | Rotation, privacy remediation, restore, baseline/load |
| **Недели 3–8** | Безопасная landing zone + автоматизированные релизы | IaC, AWS account isolation, CI scanning, алертинг |
| **Месяцы 3–4** | Разделить workloads, доказать staging | SQS/idempotency, DAST, origin bypass test, performance |
| **Месяцы 5–6** | Запуск ограниченного B2B pilot | Prod multi-AZ, on-call, DR drill, owner approval |
| **Месяцы 7–9** | B2C beta cohorts | Freemium/quotas, abuse, LLM costs, privacy |
| **Месяцы 10–12** | Контролируемый рост к цели 100k | Capacity/FinOps gates и периодический WA review |

**Годовой план с задачами и рисками:** [Roadmap](docs/roadmap/00-year-plan.md). **SDD:** [PRD по продукту](docs/prd/01-hosted-b2b.md), [PRD по эксплуатации](docs/prd/02-production-readiness.md), [спецификация TC-001—TC-028](specs/001-hosted-foundation/spec.md), [задачи](specs/001-hosted-foundation/tasks.md). Статус реализации **NOT STARTED**, все метрики SLO/стоимость до принятия владельцем и нагрузочного теста — **гипотезы**.

## 8. Самокритика и подтверждённый опыт

**Слабые места:** TempCore нельзя выделить без изменения кода; исходный RPS неизвестен; SQS не гарантирует exactly-once; RDS Multi-AZ не лечит SQL saturation; при восстановлении старой DB копии может потребоваться независимый replay-журнал для zero-loss; архитектура 100k и LLM бюджет пока не доказаны.

**Врезки из CV:** (1) Multi-account AWS на повторно используемых AWS CDK компонентах — развёртывание сред сокращено с недель до часов. (2) В проектах снижал AWS расходы до 40–50%, поэтому бюджет нужно проверять по workload, а не по числу users. (3) Координировал IaC-группу из пяти инженеров, поэтому разграничиваю ответственность .NET, DevOps и sysadmins. **Мои наиболее сильные компетенции — Infrastructure as Code (IaC), а также создание и использование AI-инструментов.** В IaC мой основной опыт — проектирование воспроизводимой облачной инфраструктуры и её автоматизация с помощью AWS CDK, Terraform и сопутствующих инструментов. AI-инструменты я умею создавать и применять для решения инженерных задач. AWS-архитектура, CI/CD, Security и FinOps — смежные направления, в которых я применяю IaC. Microsoft Entra SSO и GitHub Actions подтверждены CV; внедрение обратно совместимых миграций и SAML VPN дополнительно уточнено кандидатом. Terraform и Ansible есть в опыте; Terragrunt здесь — обоснованное предложение, не выдуманный предыдущий production-опыт.

**Полная актуальная архитектура:** [основной System Design](docs/architecture/00-full-system-design.md). **Архив только для истории:** [первая редакция до структурирования](docs/archive/2026-12-01-full-design.md). **Проектные навыки:** [GrillMe / Grill With Docs](.agents/SKILLS-SOURCE.md).
