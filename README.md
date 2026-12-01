# TempCompany — System Design / DevOps Engineer

**Архитектурное решение для тестового задания Brokeree (учебный вымышленный сценарий).** Вымышленный сценарий из `Brokeree test.pdf` (4 страницы).  
**Дата:** 1 декабря 2026.  
**Выбранный фокус:** надёжный сбор событий, изоляция отказов, безопасная эксплуатация и воспроизводимые релизы.  
**Предпочтительный вариант:** A (managed) для запуска hosted B2B за 6 месяцев; B (OSS) как реалистичная, но более рискованная альтернатива.  
**Использование ИИ:** анализ, проверка допущений, структурирование решения. Архитектурные решения и инженерные компромиссы требуют обсуждения и проверки автором.

## 0. Business problem and priorities

TempCompany переходит от ~200 отдельных on-prem B2B-инсталляций (~8 000 пользователей) к централизованному hosted-продукту за **6 месяцев**, затем к B2C и **100 000 активных пользователей за год**. При этом компания никогда не эксплуатировала клиентский hosted-production. TempCore — один .NET Windows Service, обслуживающий ingestion, кабинет и AI-отчёты. База MySQL на единственной Windows-VM, бэкап на том же диске. Деплой — вручную по RDP. Наблюдаемости нет; инцидент с пулом подключений положил весь сервис.

**Решаем в первую очередь:** (P0) гарантированно принимаем и сохраняем события, (P0) устраняем общий blast radius, (P0) приводим данные и секреты в безопасное состояние, (P0) получаем автоматизированный деплой + диагностику + восстановление. Полноценная B2C-монетизация — отдельно после hosted B2B pilot.

## 1. Functional requirements

| ID | Приоритет | Требование |
|---|---|---|
| F1 | P0 | Агент отправляет batch событий; сервис аутентифицирует агента/tenant и принимает batch. |
| F2 | P0 | Система надёжно сохраняет подтверждённые batch, поддерживает повторную доставку без дублирования результатов. |
| F3 | P0 | Пользователь просматривает активность, категории и отчёты в веб-кабинете. |
| F4 | P0 | AI-отчёты генерируются асинхронно и не блокируют ingestion. |
| F5 | P0 | Каждый клиент изолирован: доступ к данным только своего tenant. |
| F6 | P0 | Релиз hosted-продукта автоматизирован, проверяем и откатываем. |
| F7 | P1 | Сохраняется отдельный жизненный цикл коробочного B2B-продукта. |
| F8 | P1 | B2C freemium: квоты и ограничения использования; реализацию биллинга выносим из scope этой работы. |

## 2. Non-functional requirements: проектные цели, не факты из задания

| Attribute | Предположение / критерий |
|---|---|
| Availability | 99,9% **для ingestion в рабочее время клиентов** как первоначальный SLO; конкретный бизнес-календарь надо определить. При ~176 рабочих часах/мес это около 10,6 мин допустимой недоступности. |
| Durability | Не подтверждать агенту приём до долговременного сохранения; подтверждённые события должны переживать временную недоступность БД. Нулевые потери при повреждении уже записанной БД или региональной катастрофе **не** гарантируются без дополнительного независимого журнала/архива. |
| Delivery semantics | At-least-once + идемпотентность, а не неосуществимое обещание exactly-once на всех границах. |
| Performance | Не блокировать приём событий генерацией AI-отчётов; измерять p95/p99 ingestion latency и возраст очереди. |
| Capacity | Работоспособность в будний пик и после накопления событий за выходные; проверять нагрузочным тестом. |
| Security/privacy | TLS, шифрование хранения, tenant isolation, ограничение прав, ротация секретов, отсутствие сырых клиентских дампов на Dev/QA. |
| Recoverability | Проверяемые PITR/backup/restore. Предварительная цель RPO для БД ≤15 минут, RTO крупной аварии ≤1 час; при обычном временном отказе БД новые acked события удерживаются в очереди до успешной обработки. При восстановлении БД из старого PITR могут потребоваться отдельный неизменяемый raw archive/replay и пересмотр RPO — очередь уже обработанных сообщений не защищает от такого сценария. |
| Operations | Метрики, логи, алерты, runbooks, назначенные владельцы, схема on-call. |
| Cost | Несколько тысяч USD/месяц; стоимость LLM API предположительно отдельно, иначе требуется пересмотр архитектуры и квот. |

## 3. Questions and explicit assumptions

| Вопрос | Допущение | Что изменится при другом ответе |
|---|---|---|
| Все 100 000 пользователей активны одновременно? | Нет; concurrency неизвестна. | Иначе 3 333+ запросов/сек и иной класс ресурсов. |
| Сколько событий в batch и каков их размер? | Неизвестно; для грубой оценки 1 KiB/event. | Сильное влияние на сеть, очередь и storage. |
| Можно ли модифицировать TempCore? | Да, но с сохранением on-prem версии. | Если нельзя — гарантированная изоляция ingestion и AI без отдельного proxy/sidecar сложнее. |
| Нужен глобальный порядок событий? | Нет; в пределах агента восстанавливаем порядок по timestamp + sequence number. | Если строгий порядок обязателен, меняем queue partitions/FIFO. |
| Требуется мгновенная готовность отчёта? | Нет; вечерняя пакетная обработка допустима. | Иначе нужна другая latency/capacity модель для AI. |
| Какие ограничения по GDPR, residency, retention? | Хранение EU, минимизация полей, срок raw retention определяется продуктом и договорами. | Влияет на архитектуру хранения и стоимость. |
| Входит ли inference в ~$4k/мес? | Нет, отдельно и с лимитом токенов. | Если да, вводим квоты на отчёты и пересчитываем unit economics до запуска. |
| Можно ли запускать TempCore на Linux? | Неизвестно; A сохраняет Windows, B требует PoC. | Если Windows-only, B не удовлетворяет условию «без платных лицензий» без доработки кода. |

### Capacity: не путать events/s и HTTP RPS

- Дано: **1 000 000 events/hour peak** ⇒ примерно **278 events/s** в среднем *в течение этого часа*.
- Если все **100 000** агентов активны и делают запрос **раз в 30 сек**, получаем **3 333 requests/s**, независимо от размера batch.
- Если все 100 000 синхронизируются за 10 секунд, короткий burst может достичь **10 000 requests/s**.
- Эти цифры не обязательно противоречат друг другу: неизвестны concurrency, размер batch, частота пустых batch и профиль синхронизации.
- При *условном* пиковом потоке 8 часов/день: 8 млн events/day × 1 KiB ≈ **7,6 GiB сырых событий/день**; за 90 таких дней ≈ **687 GiB raw**, **без** индексов, реплик, backup, overhead. Поэтому retention, сжатие и разделение hot/cold data — ключевые параметры бюджета.

**Capacity gate перед B2C:** измерить реальную частоту активных агентов, payload p50/p95, burst RPS, время обработки, DB queries per event; выполнить нагрузочные тесты буднего старта и «после выходных», а также chaos/failover tests. Не утверждаем сейчас количество серверов «по числу пользователей».

## 4. System boundaries and logical architecture

**Контекст:** desktop agents передают события, web users читают агрегаты, внешний LLM provider создаёт summaries, TeamCity выпускает артефакты. На уровне логической архитектуры ingestion, query UI и AI jobs должны быть изолированы по отказам и нагрузке.

```mermaid
flowchart TD
  A[Desktop Agents] -->|HTTPS: authenticated batches| L[Load Balancer / WAF]
  U[Web Users] -->|HTTPS| L
  L --> I[Ingestion API - stateless]
  L --> W[Web API / TempCore - isolated workload]
  I -->|Durable accepted batch| Q[(Durable Queue)]
  Q --> E[Event Consumers - bounded DB concurrency]
  E --> D[(MySQL: tenants, recent events, aggregates)]
  W -->|Read path / per-tenant access| D
  D --> R[AI Report Workers / Scheduler]
  R -->|Bounded calls / quotas| X[External LLM API]
  R --> D
  D -.-> B[(Backups / encrypted raw archive subject to retention)]
  I -.-> O[Metrics, Logs, Traces, Alerts]
  E -.-> O
  W -.-> O
  R -.-> O
```

**Ключевая оговорка:** исходный TempCore этого разделения не имеет. Нужна небольшая, но реальная доработка .NET: выделить ingest endpoint/adapter, отдельно запускать consumer и AI job, удалить общую точку блокирования всей системы. Не предлагается немедленная декомпозиция домена в десятки микросервисов.

### Write path (happy path)

1. Агент формирует `tenant_id`, `agent_id`, `batch_id`, `sequence`, набор событий; отправляет HTTPS batch. Учётные данные не позволяют подменять tenant.
2. Ingestion валидирует авторизацию, лимит размера, per-tenant rate limit и формат; ставит batch в durable queue. **Только после успешной записи** отвечает 202 Accepted.
3. Consumer получает batch at-least-once, проверяет дубли по уникальному `(tenant_id, agent_id, batch_id/event_id)` и записывает в MySQL в транзакции; удаляет из очереди только после успешного commit.
4. Если MySQL недоступен — повторная обработка с backoff, сообщения остаются в очереди; ядовитые сообщения идут в DLQ и становятся объектом алерта и ручного разбирательства. Не обещаем сохранность после истечения срока хранения очереди.
5. Если агент не получил ответ (timeout), он повторяет отправку с тем же `batch_id` и jitter; дубликат не создаёт вторую запись.

### Read path / AI path

- Web API проверяет tenant/user access и читает **отдельно** от ingest путь записи: краткие агрегаты из MySQL; тяжёлые отчёты — из подготовленных результатов.
- AI reports выполняются в очереди/воркере по расписанию с явными quota, max concurrency, timeout, retries и ограничением расхода токенов.
- Сырые данные рабочего поведения пользователей минимизируются перед отправкой внешнему LLM. Допускается отложенная готовность отчёта, но не потеря ingestion.

## 5. Incident review: Monday morning, MySQL connection pool exhaustion

### Что подтверждено сценарием

После выходных агенты крупного клиента одновременно выгрузили накопленные события. У MySQL исчерпался ресурс соединений; оба экземпляра TempCore зависли. Одновременно перестали работать **ingestion, web-кабинет и отчёты**. Диагностика по RDP заняла ~40 минут, метрик и централизованных логов не было; сервис перезапустили, причину установили примерно через неделю.

### Что **не** доказано, и это важно

Неизвестно, что именно было исчерпано: клиентский connection pool, общий лимит MySQL `max_connections` либо очередь ожидания соединения; не установлены значения pool size, длительности запросов, блокировки/долгие транзакции или возможные leaks. **Root cause** — не просто «пул маленький». Понедельничный burst — триггер; отсутствие backpressure и разделения нагрузок — системный недостаток.

### Вероятный failure chain

`weekend backlog → simultaneous burst → uncontrolled concurrent DB writes / slow queries → connection saturation → TempCore threads wait → all endpoints degrade → manual restart, poor visibility`.

### Prevent / Contain / Detect / Recover

| Layer | Меры | Проверка |
|---|---|---|
| Prevent | Очередь между приёмом и БД; ограничение числа consumer; лимиты batch, retries с exponential backoff+jitter; tenant fairness. | Burst-тест после выходных; контролируемое накопление очереди. |
| Contain | Независимые ingest, web и AI workloads; DB timeouts, circuit breaker, rate limiting; отдельные бюджеты соединений. | При остановленной MySQL сохраняется приём в durable queue, web возвращает управляемую деградацию. |
| Detect | `DB Threads_connected/max_connections`, активные/ожидающие соединения в .NET, slow query/lock time, pool acquire timeout, 5xx, ingest p95, queue age, DLQ count. | Алерт до исчерпания DB pool, dashboard и trace для конкретного batch. |
| Recover | Runbook: остановить/снизить consumer concurrency, сохранить ingestion, устранить блокировки/долгие запросы, проверить очередь, replay, postmortem. | Успешный controlled failure drill и восстановление без потери acked событий. |

**Чего не делаю:** просто увеличивать `max_connections` или размер pool. Это способно отсрочить проблему и повысить расход памяти БД. Сначала измеряем суммарный budget соединений: `Σ(max_pool_per_instance × instance_count)` + reserved connections, и ограничиваем параллелизм воркеров исходя из реальной мощности БД.

**Важно про гарантии:** отказ MySQL не должен обрушивать intake, если сама queue доступна. А когда очередь/сеть недоступны, ingestion **не** возвращает ложный 202; агент хранит batch локально и повторяет позже.

## 6. Two implementations for the same logical design

### Option A — paid managed services (recommended for the six-month launch)

| Need | Concrete implementation | Why pay for it |
|---|---|---|
| Application runtime | 2 Windows EC2 instances across 2 AZ for legacy TempCore; separated .NET ingestion/worker processes, ALB; scale only after load tests | No risky immediate Linux rewrite; multi-instance failure tolerance |
| Async buffer | Amazon SQS Standard + DLQ | Managed durability, elasticity, no RabbitMQ cluster to run; requires idempotency because of at-least-once delivery |
| Database | Amazon RDS MySQL Multi-AZ instance, private subnets, backup/PITR | Managed failover, backups, reduced DBA burden (but not automatic query tuning or schema fixes) |
| Secrets | Secrets Manager / IAM roles | No secrets in distributed `appsettings.json` or on test dumps |
| Observability | CloudWatch initially (metrics, logs, alarms), structured app logs and traces | Fast to implement, no self-hosted monitoring stack to maintain |
| Deploy | TeamCity → versioned artifact → automated deploy via SSM/CodeDeploy; blue/green or controlled rolling deployment, health probes and rollback | Stop RDP/manual configuration drift; preserve existing CI investment |
| Storage | MySQL for queryable recent data; policy-driven archival to S3 after software support exists | Control cost at B2C scale; do not assume storage tiering works without code changes |

**Illustrative budget envelope only, NOT quoted AWS prices:** with a target cap of ~$4,000/month, allocate *up to* $900 app Windows compute; $1,200 RDS HA; $300 DB storage/backup; $350 queue/edge/egress; $350 logging/alerts; $400 non-prod; $500 contingency = **$4,000**. This is a spending allocation to be validated with actual region, peak hours, DB storage/IOPS, bandwidth, retention, and Windows licensing in the AWS Pricing Calculator. LLM API cost excluded by assumption. If sizing breaches the cap, cut raw retention/storage first and reduce scope; do not quietly remove HA/security.

**Remaining risks:** refactoring effort, tenants crossing data boundaries, cloud lock-in, RDS MySQL query/connection issues, rising log/data/LLM expenses, queue retention expiry, single-region disaster recovery not covered by Multi-AZ.

### Option B — self-hosted, OSS-only, rented VMs (no managed services or paid licenses)

| Need | OSS implementation | Operational trade-off |
|---|---|---|
| Runtime | Linux + .NET systemd, after Linux compatibility PoC; 2+ isolated application VMs | Potential blocker: existing Windows Service may depend on Windows APIs or commercial licenses |
| Load balancing | HAProxy on redundant Linux VMs | HA VIP/failover depends on provider network; DNS-only failover adds outage duration |
| Buffer | RabbitMQ 3-node quorum queues + DLQ/retry policy, if properly configured across failure domains | Quorum, disk pressure, upgrades, partition recovery and monitoring are ours to run |
| Database | MySQL Community on dedicated Linux VMs; primary/replica + binlogs/PITR backups; controlled failover | Replication lag, split-brain prevention, recovery drills and tuning are ours |
| CI/CD | Jenkins + Forgejo/Gitea or other audited OSS Git tooling, Ansible, OpenTofu | Replace licensed CI/ticketing components if truly OSS-only; maintain own runners and secrets |
| Observability | Prometheus, Alertmanager, Grafana OSS, Loki | Storage/retention, upgrades and alerts all need owner and runbooks |
| Secrets | OpenBao (or encrypted/centrally managed configuration with strict access), no hardcoded appsettings secrets | Key/unseal/backups and access policies need safe operations |
| Backups | Encrypted off-host/other-failure-domain storage, automated snapshots/binlogs, scheduled restore tests | Backup infrastructure and regular restoration checks are internal responsibility |

**Economic distinction:** cheaper VM and zero licence spend do **not** make this equivalent to A. The company pays with engineering time, operational uncertainty and a larger on-call burden. Two sysadmins currently own machines but not product delivery; they cannot magically become MySQL/RabbitMQ/platform experts. If Linux PoC fails or independent failure domains are unavailable at the hoster, B is **not launch-ready** under the stated constraints. I would not choose B as default for a six-month launch with this team.

## 7. Ownership, access rights and on-call — not a hiring plan

| Area | Responsible | Authority / escalation |
|---|---|---|
| Product code / tenant isolation / idempotency | .NET product team (named backend tech lead) | Owns business logic, batch contract and application migrations |
| Platform, IaC, deploy, observability, SLO/runbooks | DevOps / platform owner | Defines pipeline, production access, alerting, capacity and standards |
| MySQL schema/query and data correctness | Backend tech lead | Designs schema/migrations/slow-query fixes; changes reviewed together with platform owner |
| DB availability/backups/restore | Platform owner A; sysadmins + platform owner B | Operational owner runs backups, restore drills, replication/failover; documented RTO/RPO |
| Host OS/VM/network (especially B) | Two sysadmins | Host patching, storage and network; not sole owners of product incidents |
| Deploy authorization | PR reviewed by code owner; QA acceptance; automated pipeline executes; release owner approves production | No routine RDP for deploy; privileged break-glass access logged and time-limited |
| Business priorities and LLM quota | Product owner | Accepts trade-offs among uptime, report latency and unit economics |
| Alert / incident | Rotating product service on-call as primary for application; platform owner as secondary for queue/DB/cloud; sysadmins for host failures | Nighttime page only for P0/P1 (data-loss risk, queue saturation/expiry, security and severe outage). Noncritical AI reports next business shift. Needs agreed rotation/coverage; no single person 24/7. |

**Deployment rule:** non-peak rollout with backward-compatible DB migrations (expand/contract), canary/rolling health check, automated rollback for application code. DB rollback is not assumed to be safe after destructive migrations; use controlled reversible steps and backup tests. Dev/QA use synthetic or anonymized data; different secrets and access from production.

## 8. First three migration moves

1. **Weeks 1–2: stop the immediate bleeding.** Rotate exposed DB/LLM secrets, remove unmasked customer dumps from Dev/QA, move backups off the same VM and **test restoration**. Add structured logs + DB/pool metrics + dashboards, reproduce the Monday failure, capture baseline and limit worst-case DB concurrency. Write the incident runbook and escalation owner.
2. **Weeks 3–8: make releases and runtime reproducible.** Infra as Code + isolated environments + automated TeamCity deployment and rollback. Remove routine RDP. Establish readiness/liveness and controlled DB migration; route metrics/alerts; run basic load tests and game days. Begin PoC for thin ingestion adapter and separate processing roles.
3. **Months 3–6: hosted B2B pilot, then scale gate.** Ingestion → durable queue → bounded idempotent consumers; isolate web/API and report workers, deploy across failure domains; run canary with a small number of tenants. Prove load/burst, tenant isolation, data retention, queue failover, backup restore, on-call. Only after passing acceptance criteria, gradually add hosted customers and plan 100k B2C growth.

**Do not migrate all 200 B2B customers at once.** Their existing installations keep running; changes must retain compatibility. Perform all production switches outside client peak hours unless they have been tested as zero-downtime.

## 9. Acceptance tests / release gates

- 1h sustained 1m events/h plus modeled Monday bursts: no lost acked events, p95 intake within agreed threshold; queue age drains back below target in a documented time; подтверждённые события не теряются в выбранном тесте временного отказа БД.
- Kill a consumer, reboot an app VM, interrupt DB for 15–20 min: ingestion continues while queue retains capacity; after restore, replay completes and duplicates are not persisted.
- Inject poison batch: retries limited, DLQ alarm fires, valid tenants are not blocked.
- Test two tenants with overlapping IDs and hostile access patterns: no cross-tenant read/write; no production credentials/client dumps on nonprod.
- Restore database to isolated environment from backup plus binlogs/PITR within agreed RTO/RPO; demonstrate dashboard, alert route and runbook to the responding engineer.
- Deployment rehearsal: tagged build, one-click/reproducible deployment, zero/short planned outage, rollback of code, and separate controlled DB migration.

## 10. Practical experience (CV-grounded examples)

> **IaC / provisioning.** In a previous project I built a modular multi-account AWS platform with reusable AWS CDK components. Creating new environments went from weeks to hours. That is why I prioritize repeatable infrastructure and pipelines over manual changes on production machines.

> **FinOps.** I have reduced AWS infrastructure costs by up to 40% in one role and 50% in another. In this case I would avoid buying capacity based on the 100k user number alone: first measure batch sizes, active concurrency and retention, then choose the smallest topology that meets the SLO.

> **Cross-team delivery.** I coordinated a five-engineer IaC task force. My approach here is to assign clear ownership across .NET, platform and sysadmins instead of making DevOps the only person who can deploy or investigate a failure.

**Strongest area:** AWS infrastructure architecture, IaC and cost-aware platform automation. I would seek explicit support from .NET team owners for product-level refactoring and from security/privacy stakeholders for retention and data-minimization policy.

## 11. Deliberately out of scope (and why)

- No wholesale microservices rewrite, Kubernetes migration or event-sourcing platform: no evidence that these are needed for the hosted B2B pilot, and they jeopardize six-month delivery.
- No premature MySQL sharding / replacement: first establish access patterns, backlog and storage growth, index/query tuning and retention.
- No custom LLM hosting: external API already exists; first add token quotas, batching, caching where semantically safe and cost visibility.
- No full B2C payments/marketing/subscriptions architecture: a separate product stream after reliable hosted ingestion.
- No claims of zero downtime or zero data loss under *all* regional disasters without a budgeted cross-region DR plan.

## 12. Recommendation and interview walkthrough

**Choose A for first hosted release.** It buys time and operational safety while the .NET teams repair the real architectural coupling. The most important changes are not ALB/RDS themselves: it is **durable acknowledgement, bounded asynchronous ingestion, an independent web/read path, observable failure modes, controlled deploy and clear ownership**. B can work if the team proves Linux compatibility and demonstrates operating competence for MySQL/RabbitMQ/monitoring, but is a larger risk in this context.

**5–10 minute presentation:**

1. Problem and goal (1 min): from single-customer on-prem to company-wide production; the Monday incident becomes everyone’s outage.
2. Assumptions/load (1 min): 278 events/s is not 278 RPS; validate batching, concurrency, storage and peaks.
3. Architecture/incident (3 min): separate intake from DB, queue, idempotent bounded consumers, separate AI jobs and web traffic, metrics/alerts/rollback.
4. A vs B (2 min): managed buys reduced operations; OSS consumes team capacity; Windows compatibility is a constraint.
5. Migration and honesty (1–2 min): immediate security/backup/metrics, then CI/CD, then canary pilot. Name out-of-scope issues and risks openly.

**Prepared answers if assumptions change:**

- **If budget includes LLM:** quotas and cheaper reports become P0; freemium product economics constrain architecture before B2C launch.
- **If all 100k synchronize concurrently:** stress envelope changes to ~3333 RPS baseline (possibly ~10k burst), and capacity has to be empirically proven; queuing is still useful but does not make ingestion ingress infinite.
- **If TempCore cannot be changed:** do not promise full blast-radius isolation. Pilot requires extracting a compatible ingestion adapter or accepting explicit reduced-SLO risk until code changes ship.
- **If zero event loss includes regional outage:** Multi-AZ alone is insufficient; discuss multi-region buffering/client-local offline queue, much higher price and recovery complexity.

---

**Technology checks** (outside fictional source):

- Amazon SQS Standard: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues.html — at-least-once, duplicates, best-effort order.
- Amazon RDS MySQL Multi-AZ: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html — managed standby/failover, not application-level consistency.
- AWS Systems Manager Run Command: https://docs.aws.amazon.com/systems-manager/latest/userguide/run-command.html — remote Windows automation alternative to RDP.
- Microsoft .NET Worker Services: https://learn.microsoft.com/en-us/dotnet/core/extensions/workers — runtime choices require testing application-specific dependencies.