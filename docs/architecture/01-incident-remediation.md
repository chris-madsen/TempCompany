# Incident IR-001 — отказ TempCore и MySQL после синхронизации

**Статус:** проект расследования и runbook. **Источник:** вымышленное задание Brokeree, с. 2. **Приоритет:** P0 до запуска hosted. **Связанные требования:** TC-002, TC-003, TC-006, TC-012, TC-013, TC-015, TC-017. **Дата:** 2026-12-01.

## 1. Факты из задания

У крупного коробочного клиента в понедельник агенты одновременно отправили накопленные за выходные события. По описанию «у MySQL закончился пул соединений». **Оба экземпляра TempCore** перестали отвечать: недоступны приём событий, веб-кабинет и AI-отчёты. Инженер расследовал через RDP примерно **40 минут**, затем сервис перезапустили; объяснение причины нашли примерно через неделю. На стенде нет централизованных логов, метрик и алертов.

### Где произошла авария и кому принадлежат серверы

**По оригинальному PDF:** инцидент был **на сервере одного крупного коробочного B2B-клиента**, а не на VM-DEMO/TEST/DB TempCompany. Инженер TempCompany подключился **по RDP на чужой сервер**, исследовал 40 минут, затем сервис перезапустили; причина стала известна примерно через неделю (сама причина **в задании не приведена**). Нельзя без подтверждения приписывать продакшен-клиенту именно shared VM-DB с 300 ГБ, mysqldump на том же диске и отсутствие резервной реплики — это описание **внутреннего demo/test стенда TempCompany**.

**Последствие:** TempCompany не имеет автоматически полномочий менять конфиг SQL, остановить агентов или собрать processlist на клиентской инсталляции. Первое действие — связаться с администратором клиента, получить согласованное окно диагностики/права, **сохранить материалы до restart** и при необходимости предоставить совместимое коробочное обновление через обычный квартальный канал или согласованный внеплановый hotfix. Существующие клиенты продолжат работать независимо от новой облачной системы; hosted в будущем создаёт **общий blast radius**, поэтому upstream-проверки обязательны до S3.

**Корневая причина НЕ ДОКАЗАНА:** неизвестно, был ли исчерпан лимит MySQL max_connections или ADO.NET connection pool в приложении, были ли медленные запросы, долгие транзакции, блокировки, утечка соединений, thread-pool starvation или retry storm.

## 2. Диагностическое дерево

| Возможная причина | Собрать доказательства | Почему важно |
| --- | --- | --- |
| H1: сервер MySQL достиг лимита соединений | Threads_connected, Max_used_connections, max_connections, ошибки Too many connections, processlist | Проверяем ресурсное насыщение сервера |
| H2: исчерпан клиентский пул .NET | connection strings, Max Pool Size, pool wait/timeout, число параллельных операций и thread stacks | Две реплики TempCore могут исчерпать общий DB-бюджет |
| H3: медленные SQL/долгие транзакции | slow query log, lock wait, EXPLAIN, performance_schema | Пул не освобождается, даже если новых запросов немного |
| H4: неограниченный replay после выходных | активные агенты, batch size, RPS, число событий/запрос, retries, DB writes | Всплеск и синхронные повторы перегружают БД |
| H5: общий процесс/пул обслуживает всё | число потоков, подключения web/ingestion/AI, логи запросов | Объясняет единый blast radius |

Сбор диагностики выполняется только с разрешения владельца стенда и без копирования личных данных из событий. Полезные **read-only** SQL-проверки: SHOW GLOBAL STATUS LIKE 'Threads_connected'; SHOW GLOBAL STATUS LIKE 'Max_used_connections'; SHOW VARIABLES LIKE 'max_connections'; SHOW FULL PROCESSLIST. Для продакшена использовать минимальные права и одобренную политику аудит-логов.

### Оперативный порядок на коробочном сервере клиента

| Очерёдность | Команда/право | Операция и проверка |
| --- | --- | --- |
| **1. Detect & classify** | Поддержка/дежурный .NET + клиентский администратор | Зафиксировать время и масштаб (приём событий, кабинет, отчёты); ticket, общий канал. Для S0 отсутствие алертов — известная проблема, поэтому фактическое обнаружение может прийти от клиента |
| **2. Preserve evidence** | Администратор клиента разрешает доступ; .NET+DevOps помогают | Connection errors, app/thread dumps, MySQL status/processlist, slow log, client retry buffer; **не скопировать PII, URL/окна или ключи в Jira/чат** |
| **3. Contain** | Backend owner + клиентский DBA | При поддержке клиентом уменьшить ingest parallelism, отключить тяжёлые AI jobs, ограничить retries/size batch, не возвращать ложное 2xx |
| **4. Restore** | Клиентский DBA/администратор и backend owner | Исправить блокирующие SQL/транзакции/пулы; restart **контролируемый fallback**, не способ устранения root cause; доказать health DB и TempCore |
| **5. Reconcile & postmortem** | Backend/QA + клиент | Проверить повторную доставку/потери по event/batch IDs **если такие ID существуют**, восстановление web/AI, согласованный RCA; выпустить hotfix или safety guards |
| **6. Hosted prevention** | Product/.NET/DevOps до S3 | S2 tests idempotent ACK, bounded consumers, queue outage/DB outage; incident owner, telemetry, runbook, failover и RPO доказаны |

**Нельзя обещать «обойтись без потерь» на старом агенте**, не проверив его буфер/идентификаторы. **Не следует ни массово KILL SQL sessions, ни повышать max_connections**, не проверив RAM/SQL/wait причины.

## 3. Что сделать немедленно, до изменения архитектуры

1. **Назначить incident commander/owner**, зафиксировать затронутые функции, начало аварии, долю потерянных и зависших событий. Заморозить посторонние релизы.
2. **Сохранить доказательства до restart:** thread dumps/stack traces, connection statistics, long-running queries, состояние БД и результаты проверки локального буфера агентов; не утекать URL/заголовками окон и секретами в логах.
3. **Снизить нагрузку осторожно:** при наличии механизмов клиента ограничить параллелизм синхронизации, остановить плановые AI jobs, разнести повторные запросы jitter. Нельзя считать, что агенты способны хранить события бесконечно — проверить контракт.
4. **Диагностировать ресурс БД:** искать lock waits и долгие транзакции, затем точечно восстанавливать; массовый restart или увеличение max_connections без оценки памяти может усугубить проблему.
5. **Проверить целостность после восстановления:** сравнить доставленные/подтверждённые batch/event IDs и записи MySQL, проверить отчёты, сделать postmortem с timeline, причинами и предотвращением.

## 4. Целевое исправление (архитектурный уровень)

```mermaid
flowchart LR
  A["Агенты"] --> G["Ingress: auth, tenant, batch limits"]
  G -->|"ACK после durable write"| Q[("Durable queue / журнал")]
  Q --> C["Идемпотентные consumers, bounded concurrency"]
  C --> DB[("MySQL")]
  W["Web API / кабинет"] --> DB
  L["AI jobs"] --> DB
  L --> EX["LLM"]
  DB -.-> OBS["Метрики и алерты"]
  Q -.-> OBS
  G -.-> OBS
```

- **Delivery:** только после durable write в очередь API подтверждает пачку; consumer подтверждает сообщение после SQL commit. Повтор безопасен за счёт ключа (tenant, agent, event) + уникального ограничения и транзакционной записи.
- **Isolation:** ingestion, web и AI выполняются в отдельных процессах с отдельным бюджетом DB connections, тайм-аутами, ограничением concurrency и backpressure.
- **Fairness:** tenant quotas и jitter защищают от «одного огромного клиента». Очередь сглаживает burst, но **не** повышает бесконечно throughput MySQL.
- **Failure:** при недоступности MySQL очередь накапливает сообщения в рамках retention/capacity; при недоступности самой очереди API возвращает неуспех, а не ложный HTTP 202.
- **DR caveat:** удалённые из очереди после SQL commit события могут быть потеряны при восстановлении БД из старой копии. Для zero-loss при региональной аварии понадобится независимый архив с replay либо другой контракт RPO.

### Connection budget

Приближённый лимит: **Σ(число инстансов workload × верхняя граница connection pool) + административный резерв ≤ безопасный лимит MySQL**. Не считать, что все соединения постоянно заняты; измерить реальную пропускную способность CPU/IOPS/транзакций и установить отдельные пулы для web, AI и consumers. Простое повышение max_connections не является исправлением причины.

### Redis не должен породить новый инцидент

В обоих вариантах Redis — кэш чтения и краткоживущие rate-limit counters, а не queue/источник истины. При потере Redis или eviction storm нагрузка на MySQL может внезапно возрасти (**cache stampede**). Поэтому guarded DB fallback, ограничение конкурентных SQL-запросов, TTL/key versioning и bounded timeouts обязательны. Алерт по Redis miss rate вместе с DB pool waits обнаруживает такой путь отказа раньше 5xx.

## 5. Метрики и автоматические реакции

**Golden Signals** (Latency, Traffic, Errors, Saturation) должны быть разложены на ingestion, queue→SQL, web+Redis, AI и сетевой доступ. Предлагаются dashboard и алерты по DB connections/pool waits, long transactions/locks, ingestion RPS/error rate и p95 latency, queue depth/oldest age, DLQ, backlog drain rate, worker restarts, retry storms. Начальные пороги по проценту пула — **гипотезы**, а не SLA; их подтвердить нагрузочным тестом. Каждый критический алерт содержит owner, dashboard и runbook.

## 6. Проверка исправления: обязательные fault tests

| ID | Проверка | Приёмочный критерий |
| --- | --- | --- |
| IR-01 | Backlog выходных + параллельная синхронизация | Принятые события сохраняются, а при исчерпании ресурсов система отказывает честно |
| IR-02 | MySQL недоступна 15–20 минут | Пока очередь доступна и в пределах capacity, durable ACK продолжает работать; затем backlog обрабатывается |
| IR-03 | Consumer падает после SQL commit до queue ack | Повтор не создаёт дубликатов данных |
| IR-04 | Очередь недоступна/переполнена | Не возникает ложных 2xx, клиент способен безопасно повторить |
| IR-05 | Медленные SQL и saturation соединений | Алерт приходит раньше полного отказа; app показывает управляемую деградацию |
| IR-06 | Восстановление MySQL из backup/PITR | Зафиксированы фактические RTO/RPO и возможные расхождения с удалёнными из очереди сообщениями |
| IR-07 | Потеря VM/AZ или прерывание Spot-воркера | Потеря compute не приводит к потере уже долговременно сохранённых сообщений |
| IR-08 | Redis primary failover / кэш очищен и массовый cache miss | SQL fallback ограничен, нет повторного насыщения MySQL; данные событий не потеряны |
| IR-09 | GitHub Actions deploy новой версии со схемой S+1 | Старая и новая версии N−1/N продолжают работать, откат кода без SQL downgrade |

**Доказательство:** фиксированный набор event IDs и повторных запросов, отчёт с нагрузкой и временем, digest результата в БД, графики очереди/латентности, протокол восстановления. Пока это только **план тестов**, никаких PASS не заявлено.

## 6.1. Стадии устранения и три варианта целевого hosted

| Stage | Что реально существует | Действия по инциденту |
| --- | --- | --- |
| **S0 (W1–2)** | Коробочный инцидент у клиента; у TempCompany только 4 собственные тестовые VM, нет hosted | Совместный RCA с клиентом, SQL/.NET telemetry и timeout/rate safety hotfix при совместимости, независимые backups на собственном стенде, incident owner |
| **S1 (W3–8)** | CI/identity и планы, облачного приложения ещё нет | Воспроизводимые Windows release, privacy+secret remediation, client diagnostic contract, DB pool budgets, safe replay/timeout tests без новых облачных предположений |
| **S2 (M3–4)** | A1/B — OSS VM staging; A2 — AWS Staging Single-AZ с SQS/Redis/RDS | Test burst, DB outage, poison message, Redis stampede, idempotency, async tracing, agent backoff; **самостоятельный inference test только для B** |
| **S3 (M5–6)** | A1 — prod OSS runtime с paid DBA/backup/edge SLA; A2 — managed RDS/SQS/ElastiCache; B — все OSS на VM и собственный LLM inference | 2 AZ/n fault-domain tests для A2, независимые VM tests для A1/B, signed alert→owner, проверенный RTO/RPO и ограниченный B2B pilot |
| **S4–S5** | B2C beta и дальнейший measured scale | Tenant fairness, quota, 100k active ≠ 100k concurrent, DB saturation/queue drain, cost per report в A1/A2 и compute time для собственного inference B |

**Не смешивать:** RDS Multi-AZ, AWS alerts и SQS — **только A2, S2/S3+**; A1 использует OSS MySQL/Rabbit/Redis и оплачиваемую поддержку; B те же классы собственных OSS сервисов **без** managed platform и paid LLM API. Монетизация B (support/внедрение/обучение/B2C) — источник дохода, не автоматическое средство снижения риска MySQL. [Архитектура и бизнес-модель](13-paid-options-and-oss-economics.md).

## 7. Владение и последовательность

- **.NET lead:** SQL, ORM/ADO.NET, корректность контрактов и idempotency, code fixes.
- **DevOps/platform:** IaC, queue/concurrency лимиты в инфраструктуре, telemetry, release/runbooks.
- **DB owner:** индексы/миграции вместе с .NET lead, backup/restore, connection budgeting.
- **Sysadmins:** host/network/VM и сопровождение существующего Windows-стенда.
- **On-call:** назначить до первого hosted-пилота; не объявлять одного человека дежурным 24×7 без графика.

**Сразу:** согласовать с администратором клиента безопасный RCA/hotfix; на собственных стендах обезличить non-prod, ротация секретов, независимый backup/restore, наблюдаемость, диагностика инцидента. **Далее:** PoC split ingestion, CI/CD, лимиты. **Перед запуском:** IR-01—IR-09, согласованные SLO и owner, pilot.

Подробнее: [архитектурные варианты](03-variants-selfhosted-hybrid.md) и [реестр вопросов](../QUESTIONS.md).
