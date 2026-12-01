# TempCompany — System Design / DevOps: архитектура и годовой roadmap

**Тестовое задание Brokeree (вымышленный сценарий).** Архитектурное предложение, а не описание реально работающей инфраструктуры. Дата: **1 декабря 2026 г.**  
**Главный документ:** [Roadmap на 12 месяцев — стадии, зависимости, владельцы и gates](docs/roadmap/00-year-plan.md).  
**Приоритет на собеседовании (5–10 минут):** проблема → инцидент и безопасность → A/B → первые шаги → риски.

## 1. Контекст и главное решение

Сегодня TempCore — один .NET Windows Service, который принимает события desktop-агентов, обслуживает веб-кабинет и генерирует AI-отчёты. MySQL на одной VM, ночной дамп на той же машине, релизы вручную по RDP, отсутствуют метрики и алерты. Клиентские дампы с чувствительной историей активности и ключи LLM/БД хранятся на Dev/QA/Demo небезопасно. Понедельничный всплеск уже вызвал исчерпание ресурсов подключений MySQL и общий отказ всех компонентов.

**Бизнес-задача:** за ~6 месяцев запустить первый hosted B2B, в течение года подготовить freemium B2C с целью ~100 000 активных пользователей. Бюджет на инфраструктуру — несколько тысяч долларов в месяц.

**Рекомендация:** выбрать для пилота **A — Hybrid AWS** (существующие Dev/QA на собственных VM, Staging и Production в отдельных AWS-аккаунтах). Предложить честную альтернативу **B — Self-hosted OSS** (все компоненты на VM и собственная ответственность за HA/queue/DB). Первым исправлять **инцидент, secrets, персональные данные, backup/restore и отсутствие диагностируемости**, не начинать с EKS/полного переписывания.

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

## 3. Целевая логическая архитектура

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
  DB --> AI["Async AI reports + token quotas"]
  AI --> LLM["External LLM API"]
  DC["On-prem Dev/QA/TeamCity"] --> VPN["Network account: VPN / TGW"]
  VPN -->|"Stage only"| ST["Staging AWS account"]
  SEC["Security / Log Archive accounts"] -.-> ALB
  SEC -.-> DB
```

**Границы ответственности:** DDD для Activity Collection, Activity Ledger, Tenant & Access, Insights, AI Reports; C4/DFD для потоков и trust boundaries. DDD **не** заменяет design сети/VPC. Важнее контракт обработки: HTTP success только после durable queue write, consumer ACK после SQL commit, повтор без дублей, separate pools для web/ingest/AI. Выделение процессов потребует работы .NET-команды — просто разместить имеющийся Windows Service в двух ASG недостаточно.

**Ссылки:** [DDD/C4/DFD](docs/architecture/02-ddd-and-dfd.md), [AWS Multi-Account, VPN и Terraform/Terragrunt](docs/architecture/04-aws-accounts-and-terraform.md).

## 4. Сравнение двух вариантов

| Критерий | B: Self-hosted OSS | A: Hybrid AWS (рекомендуемый для pilot) |
| --- | --- | --- |
| Dev/QA | Свои VM | Свои VM |
| Staging, Production | Свои VM/разные сегменты | AWS: разные accounts и VPC |
| База | Self-managed MySQL Cluster + restore | RDS MySQL Multi-AZ/PITR |
| Очередь | RabbitMQ quorum + DLQ | SQS Standard + DLQ |
| Наблюдаемость | Prometheus/Grafana/Loki/Alertmanager | CloudWatch + OTel/ALB/RDS/SQS |
| Главная цена выбора | DBA/HA, патчи, on-call, Linux .NET PoC | Windows/RDS/ALB/NAT/TGW, security/edge, vendor lock-in |
| Отказ | Сложный собственный failover | Managed availability, но кодовые/tenant/SQL failures остаются |

**Self-hosted OSS блокируется**, если конкретный Windows Service содержит непереносимые Windows-only зависимости: нельзя честно обещать Linux без PoC. В обоих вариантах нужна автоматизация деплоя, изоляция tenant и проверяемый recovery. [Диаграммы двух вариантов](docs/architecture/03-variants-selfhosted-hybrid.md).

## 5. Инцидент и новые эксплуатационные требования

**Не доказано**, закончились ли соединения на стороне MySQL или ADO.NET pool, были ли медленные SQL, транзакции, блокировки или retry storm. Поэтому увеличение max_connections — не самостоятельное исправление. До refactor снимаем baseline/stack traces/slow queries; после разделяем ingestion/web/AI и ограничиваем число consumers и DB connections, вводим очереди/backpressure и алерты. [Отдельный Incident IR-001 / runbook и fault-тесты](docs/architecture/01-incident-remediation.md).

**Scalability:** ingress/web ASG — validated HTTP requests per target/batches per target; consumers — SQS backlog per worker **с ограничением DB**, AI — deadlines и квоты внешнего LLM, Spot только для прерываемых и повторяемых задач. [Observability, SLO, autoscaling](docs/architecture/05-observability-autoscaling.md).

**Security:** IAM Identity Center/MFA, SCP/CloudTrail org trail, GuardDuty/Security Hub, Secrets Manager, tenant isolation; Cloudflare WAF или AWS WAF + запрет прямого origin bypass; PR gates SAST/DAST/SCA/secret/IaC/SBOM и защищённые backup. [SEC-001](docs/architecture/06-security-devsecops.md).

**Well-Architected:** оценены все шесть pillars, но официальный AWS Tool и фактические runtime evidence **NOT RUN**. [WAFR gap review](docs/architecture/07-aws-well-architected-review.md).

## 6. Стоимость и ограничения

| Тип | Иллюстративная оценка |
| --- | ---: |
| Hybrid AWS pilot (не подтверждённая котировка) | **$2 891/мес** без резерва |
| Тот же pilot с 25% резервом | **$3 614/мес** |
| Дополнительный security/edge сценарий +$500/мес и 25% резерва | **≈$4 239/мес**, выше ориентировочного лимита |

Это **не AWS Pricing Calculator**; Cloudflare/WAF, GuardDuty, реальная LLM-инференция, лицензии и другие статьи требуют подтверждения. B2C 100k не оценён по реальному RPS. Экономия от Spot на редких AI jobs может быть меньше, чем стоимость правильного sizing RDS и Windows. [FinOps модель, тарифные пропуски и оптимизация](docs/finops/2026-12-cost-model.md).

## 7. Roadmap — шесть стадий и смысл гейтов

| Время | Цель | Что будет показано |
| --- | --- | --- |
| **Недели 1–2** | Устранить P0 риски и объяснить MySQL incident | Rotation, privacy remediation, restore, baseline/load |
| **Недели 3–8** | Безопасная landing zone + автоматизированные релизы | IaC, AWS account isolation, CI scanning, алертинг |
| **Месяцы 3–4** | Разделить workloads, доказать staging | SQS/idempotency, DAST, origin bypass test, performance |
| **Месяцы 5–6** | Запуск ограниченного B2B pilot | Prod multi-AZ, on-call, DR drill, owner approval |
| **Месяцы 7–9** | B2C beta cohorts | Freemium/quotas, abuse, LLM costs, privacy |
| **Месяцы 10–12** | Контролируемый рост к цели 100k | Capacity/FinOps gates и периодический WA review |

**Годовой план с задачами и рисками:** [Roadmap](docs/roadmap/00-year-plan.md). **SDD:** [PRD по продукту](docs/prd/01-hosted-b2b.md), [PRD по эксплуатации](docs/prd/02-production-readiness.md), [спецификация TC-001—TC-023](specs/001-hosted-foundation/spec.md), [задачи](specs/001-hosted-foundation/tasks.md). Статус реализации **NOT STARTED**, все метрики SLO/стоимость до принятия владельцем и нагрузочного теста — **гипотезы**.

## 8. Самокритика и подтверждённый опыт

**Слабые места:** TempCore нельзя выделить без изменения кода; исходный RPS неизвестен; SQS не гарантирует exactly-once; RDS Multi-AZ не лечит SQL saturation; при восстановлении старой DB копии может потребоваться независимый replay-журнал для zero-loss; архитектура 100k и LLM бюджет пока не доказаны.

**Врезки из CV:** (1) Multi-account AWS на повторно используемых AWS CDK компонентах — развёртывание сред сокращено с недель до часов. (2) В проектах снижал AWS расходы до 40–50%, поэтому бюджет нужно проверять по workload, а не по числу users. (3) Координировал IaC-группу из пяти инженеров, поэтому разграничиваю ответственность .NET, DevOps и sysadmins. **Самая сильная зона:** AWS-архитектура, IaC, автоматизация и FinOps. Terraform и Ansible есть в опыте; Terragrunt здесь — обоснованное предложение, не выдуманный предыдущий production-опыт.

**Историческая подробная редакция:** [архив полного System Design](docs/archive/2026-12-01-full-design.md). **Проектные навыки:** [GrillMe / Grill With Docs](.agents/SKILLS-SOURCE.md).
