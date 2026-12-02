# Технический план SDD: hosted-фундамент TempCompany

> **Сначала о главном.** Технический план объясняет, в каком порядке разрабатывать и проверять требования, как сохранять обратную совместимость и что блокирует релиз.
>
> **Язык:** русский · [English edition](../../../EN/specs/001-hosted-foundation/plan.md) · [Словарь сокращений](../../docs/ABBREVIATIONS.md). Смысл тестов и ограничения исходной версии не меняются.


**Статус:** проект дизайна, не утверждён. **Источники:** тестовое задание Brokeree (вымышленный сценарий), [PRD-01](../../docs/prd/01-hosted-b2b.md), [PRD-02](../../docs/prd/02-production-readiness.md). **Спецификация:** [TC-001—TC-032](spec.md). **Дата:** 2026-12-01.

## Развёрнутое проектирование

- [IR-001: инцидент и приёмочные fault-тесты](../../docs/architecture/01-incident-remediation.md)
- [DDD и DFD](../../docs/architecture/02-ddd-and-dfd.md)
- [Две схемы self-hosted OSS / Hybrid AWS](../../docs/architecture/03-variants-selfhosted-hybrid.md)
- [AWS Organization, VPN, Terraform/Terragrunt](../../docs/architecture/04-aws-accounts-and-terraform.md)
- [Модель стоимости, FinOps и Spot](../../docs/finops/2026-12-cost-model.md)

## 1. Цель и принцип проектирования

За ~6 месяцев подготовить первый hosted B2B-пилот при бюджете «несколько тысяч долларов/мес» и без реальной истории эксплуатационной готовности. Основной фокус: надёжное подтверждение событий, ограничение области отказа, контроль стоимости, безопасные данные, воспроизводимые обновления и проверяемое восстановление.

**Принцип:** не переписывать весь TempCore в микросервисы. Сначала подтвердить техническую возможность выделить приём и фоновую обработку в самостоятельные процессы с сохранением контракта клиентов. Без доработок .NET-кода балансировщик, резервная VM и очередь сами по себе не устраняют связность приёма, кабинета и LLM.

## 2. Что дано и чего не знаем

**Факты:** .NET TempCore как Windows Service; TeamCity + Jira; обновления вручную по RDP; MySQL 8.0 ~300 ГБ, единичная Windows VM, ночной дамп на той же машине; Dev/QA-копии чувствительных клиентских данных; секреты в открытом конфиге; отсутствие метрик и алертов; 2 команды по 5 разработчиков, 3 QA, PO и 2 sysadmins. Имеется инцидент при утренней синхронизации, завершившийся зависанием обоих экземпляров TempCore. Заявлены 1 млн событий/час в пике на горизонте 100 000 пользователей.

**Неизвестны:** фактическая доля одновременно активных агентов, p95 размера пачки, особенности клиентских повторов, SQL-профиль, retention, нормы защиты данных, ожидаемые сроки готовности AI-отчётов, Windows-only зависимости, график on-call, включённость LLM в бюджет. См. [QUESTIONS](../../docs/QUESTIONS.md).

## 3. Архитектурные границы и главные потоки

~~~mermaid
flowchart TD
  A["Desktop-агенты"] -->|HTTPS| LB["Балансировщик и точка входа"]
  U["Пользователь веб-кабинета"] -->|HTTPS| LB
  LB --> I["Приём событий: проверка tenant, размера и доступа"]
  LB --> W["Web API / TempCore: чтение и кабинет"]
  I -->|подтверждение после durable write| Q[("Долговременная очередь")]
  Q --> C["Идемпотентные обработчики с лимитом параллелизма"]
  C --> DB[("MySQL: события и агрегаты")]
  W --> DB
  DB --> AI["Фоновые AI-отчёты и квоты"]
  AI --> L["Внешний LLM API"]
  AI --> DB
  DB -.-> B[("Независимые бэкапы / журнал")]
  I -.-> O["Логи / метрики / алерты"]
  C -.-> O
  W -.-> O
  AI -.-> O
~~~

### Путь записи

1. Сервер по подтверждённой идентичности агента определяет tenant и проверяет payload/limits; не доверяет tenant_id из тела.
2. Успешный ответ клиенту отправляется **после** durable write в очередь (а не после выполнения всех SQL writes). На стороне клиента должен быть проверен контракт retry и локальной буферизации.
3. Consumer транзакционно сохраняет события в MySQL с уникальными ключами tenant/agent/event, после commit подтверждает обработку сообщения очереди. Повторная доставка безопасна.
4. При отказе MySQL сообщения остаются в очереди; consumers замедляются. При исчерпании возможностей очереди приём отвечает ошибкой, оператору приходит алерт.

### Путь чтения

Web API проверяет tenant + доступ пользователя; получает агрегаты отдельно от тяжёлой записи сырых событий, если это нужно по результатам измерений. Нельзя обещать, что web всегда доступен при падении MySQL: без read replica/кеша он может перейти в ограниченный режим. **Изоляция workloads** сокращает blast radius, но не делает БД несущественной.

### Путь AI

AI jobs формируют отчёты вне критического пути приёма, применяют ограничение параллелизма, budgets, таймауты и ретраи с backoff. В LLM передаются только данные, разрешённые privacy-политикой; временная недоступность провайдера не блокирует ingestion.

## 4. Разбор инцидента и корректирующие действия

**Наблюдения:** всплеск синхронизации после выходных; исчерпание подключений; зависание двух TempCore; отказ приёма, кабинета и AI; 40 минут расследования по RDP; позднее установление причины.

**Не доказано:** был исчерпан MySQL max_connections или .NET client pool; возможны длинные транзакции, lock contention, медленные запросы, утечки соединений или неконтролируемые retries. Поэтому «поднять max_connections» — не доказанное исправление.

**Рабочая гипотеза:** входящая нагрузка непосредственно конкурирует за SQL connections с web и jobs, а отсутствие backpressure позволяет перегрузке одного пути занять ресурсы всего процесса.

**До изменений:** снять baseline active/idle/waiting connections, .NET thread pool и latency, slow queries, lock waits, SQL transactions, частоту retry и burst. Воспроизвести на обезличенных тестовых данных.

**Устранение:** bounded consumers, соединения с timeout, tenant fairness, circuit breaker/limits, независимые процессы ingestion/web/AI, мониторинг насыщения и runbook. Бесконечные retries запрещены; poison message идёт в DLQ для разбора. Любая политика повторов обязана учитывать сохранность подтверждённых событий.

**Проверка ([TC-006](spec.md#tc-006), [TC-012](spec.md#tc-012), [TC-015](spec.md#tc-015), [TC-017](spec.md#tc-017)):** имитировать понедельничный всплеск и MySQL downtime на 15–20 минут. При доступной очереди подтверждённые пачки сохраняются; после восстановления нет дубликатов, backlog ограниченно рассасывается. При недоступной очереди — отказ без 2xx. При региональном DR эти тесты не доказывают zero-loss.

## 5. Два варианта исходного задания: A платные (A1/A2), B полный OSS

**Каноническая маркировка PDF работодателя:** **A — платные сервисы разрешены** (две реализации: **A1** OSS runtime на self-hosted VM **с платной внешней поддержкой/backup/edge/LLM**, **A2** Hybrid AWS managed). **B — только Open Source** на unmanaged own/rented VM без платных лицензий и потребляемых managed-сервисов; для B требуется **свой OSS LLM inference вместо внешнего LLM API**, OpenTofu/OSS CI/IdP/WAF. При ином толковании «весь продукт OSS» нужно отдельно согласовать исходники и лицензию TempCore с владельцем. **Никакой инверсии букв.**

| Решение | A1: paid Self-hosted OSS | A2: paid Hybrid AWS (выбор) | B: strict OSS |
| --- | --- | --- | --- |
| Исполнение | Linux VM/systemd после .NET PoC, договор paid DBA/on-call/backup | Windows EC2 ASG 2 AZ как первый допустимый шаг, только с S3 | Linux VM/systemd после PoC; **no paid OS/runtime** |
| Входящий трафик | HAProxy OSS + по выбору paid WAF/edge | ALB / WAF и private EC2 | HAProxy + OSS WAF/firewall, self-operated |
| Очередь | RabbitMQ quorum + DLQ, внешняя экспертная поддержка | SQS Standard + DLQ, at-least-once | RabbitMQ quorum + DLQ своими силами |
| База | MySQL Community + binlogs/PITR, платный DBA/SRE договор | RDS MySQL Multi-AZ (standby не read replica) | MySQL Community + binlogs/PITR, self-managed HA |
| Redis | Redis OSS 8 AGPLv3, primary/replica/Sentinel | ElastiCache Redis OSS с Multi-AZ Prod, Staging single-node | Redis OSS 8 под AGPLv3, self-managed Sentinel |
| CI/CD | Terraform/Terragrunt или OSS tooling; коммерческие CI допускаются | GitHub Actions OIDC/STS + Environments, immutable artifact→stage/prod через SSM/AMI | **OpenTofu + OSS Terragrunt/Ansible, Forgejo/Jenkins**, не hosted CI/BUSL Terraform |
| Identity/VPN | OSS или платная managed identity/monitoring (если выбран) | Entra ID SAML AWS Client VPN для инженеров staging; Site-to-Site опционально | OSS IdP/WireGuard и собственные права |
| AI отчёты | External paid LLM API, quotas и privacy review | External paid LLM API, quotas, Spot после retry PoC | **Self-hosted OSS LLM serving**, модель/драйвер лицензии и inference cost отдельно проверить |
| Deploy/schema | Expand/Migrate/Switch/Contract, N−1/N backwards compatibility | То же, согласование Prod GHA OIDC | То же через OSS CI, ручные break-glass процедуры |
| Observability | OTel/Prometheus/Grafana + возможен paid SaaS/on-call | CloudWatch/OTel/GuardDuty, Golden Signals/SLO | OTel/Prometheus/Grafana/Loki+Alertmanager, всё на своих VM |
| Risk | Paid SLA не устраняет кодовые сбои/HA | Managed сервисы не исправляют SQL overload или PII | Большая self-managed нагрузка, Linux/AI/gpu P0 |

**Стадийность:** **S0** исходные Windows VM у TempCompany, коробочный инцидент был **на сервере клиента**, **S1** A1 contract+PoC / A2 AWS bootstrap+OIDC / B лицензии+Linux+LLM PoC, **S2** A1/B VM staging и A2 AWS staging, **S3** выбранный production HA pilot, **S4–S5** B2C beta/нагрузочный рост по gates. Для B целевое состояние не может содержать сторонний managed LLM, SaaS CI, Windows и BUSL Terraform. Redis в A1/A2/B — cache/quotas, не durable event log.

**Рекомендация A2**: для первого hosted B2B S3 управляемые RDS/SQS/ElastiCache снижают infrastructure operations при малой команде, но иллюстративная S3 смета ≈$3.93k с резервом 25% **до WAF/security/LLM**, поэтому выбор требует реального budget approval. A1 — альтернативный платный путь по договору с поддержкой, B — честная OSS-альтернатива при доказанном OSS AI inference, staff and licenses.

**Модель монетизации B (бизнес-гипотеза, не факт PDF):** оплачиваемые контракты поддержки 8×5/24×7, внедрение/миграция, обучение, интеграции, B2C freemium **на собственных OSS серверах**; выручка не равна прибыли и не превращает платный managed runtime в допустимый компонент B. Детальная экономика в [ARCH-OPTIONS](../../docs/architecture/13-paid-options-and-oss-economics.md).

**Подробные технические документы:** [A1/A2/B и revenue](../../docs/architecture/13-paid-options-and-oss-economics.md), [стадийная архитектура](../../docs/architecture/11-stage-aware-architecture.md), [CI/DB migrations](../../docs/architecture/09-github-actions-and-db-migrations.md), [Redis/cache failure](../../docs/architecture/10-redis-role-and-failure.md), [Client/GenAI observability](../../docs/architecture/12-client-and-ai-observability.md).

## 6. Предварительная экономика и критерий выбора

Бюджет исходника — «несколько тысяч долларов в месяц», без точного числа. **Гипотеза ~$4 000/мес** используется только как ориентир, не разрешение на расходы.

- **A1:** настоящие предложения VM/offsite backup + paid support SLA/DBA + edge/monitoring + внешний LLM, за вычетом double counting labor с учётом 8×5/24×7.
- **A2:** AWS EC2 Windows, RDS Multi-AZ, SQS/DLQ, ElastiCache, ALB/WAF, Security/Log Archive, optional Client VPN и external LLM. Иллюстративная S3 сумма ~$3,145/мес без резерва, ~$3,932 с резервом — **не подтверждённая цена**.
- **B:** те же классы собственных VM/дисков/трафика/HA плюс собственные DBA/SRE/on-call, OSS CI/OpenTofu/WAF/IdP и **CPU/GPU стоимость локального AI inference**; прежняя OSS VM TCO **$2,840–12,060/мес не включает inference**. Без бенчмарка B не считать дешёвым.
- **Монетизация B:** отдельно support revenue/мес, one-off implementation fees, B2C subscriptions и расходы поддержки, OSS obligations; **не вычитать прогнозную выручку из стоимости инфраструктуры до подтверждённых продаж**.

**Условие принятия:** размеры VM/RDS/DB connections/Redis и AI worker quota выбираются по измеренным batches/s, events/s, concurrency, LLM costs, hot retention, реальному RPO/RTO, а не по «100k users». Если бюджеты не сходятся, уменьшать scope pilot или согласовать новую экономику, не тайно отключать HA/security.

## 7. Права, эксплуатация и безопасные релизы

- **Code owner .NET:** бизнес-корректность, авторизация, idempotency, SQL/контракты, code review.
- **DevOps/platform owner:** CI/CD, IaC, среды, alerting, доступ, аварийная документация, infrastructure incidents.
- **Sysadmins:** VM, патчи, host network, резервирование инфраструктуры; продуктовые инциденты не сваливаются на двух администраторов.
- **QA:** сценарии нагрузки, восстановления, совместимости и изоляции.
- **Release owner (назначить):** разрешение выката в оговорённое непиковое окно; pipeline исполняет и протоколирует.
- **On-call (назначить):** продуктовая команда отвечает за приложение, platform owner — queue/DB/cloud, sysadmins — хосты. Нельзя обещать 24×7 без графика и компенсации.
- **DB schema:** backend lead + platform owner, обязательная backward compatibility N−1/N по EXPAND/MIGRATE/SWITCH/CONTRACT, destructive contract отдельно; rollback кода без downgrade SQL.

Нечувствительные test fixtures вместо необезличенных дампов; секреты через контролируемое хранилище; токены и пароли не должны появляться в логах/артефактах CI. Любые прямые production access через break-glass — по аудируемой процедуре.

## 8. Миграция без остановки бизнеса

1. **Недели 1–2: остановить развитие риска.** Убрать реальные необезличенные дампы с Dev/QA, ротировать ключи, сделать независимые backup/restore test, подключить DB/.NET baseline и воспроизвести saturation. Назначить incident owner.
2. **Недели 3–8: управляемость релиза.** IaC, единые окружения, автоматизированный rollout GitHub Actions OIDC для AWS staging/prod, N−1/N schema migrations, health probes/rollback, мониторинг и доступы; начать совместимый PoC выделения ingestion без отказа от коробочного продукта.
3. **Месяцы 3–6: ограниченный hosted pilot.** Запустить отдельный ingress/queue/consumers, ограниченный доступ tenants, fault injection, нагрузочный и recovery test, проверку LLM budget, постепенное подключение клиентов. Запускать переключения вне критичных рабочих часов; не мигрировать 200 компаний разом.

## 9. Уязвимости и приостановки

- **Q-02/Q-09:** TempCore может оказаться трудноразделимым; схема — концептуальная, а не «достаточно развернуть контейнер».
- **Q-06:** 1 млн событий/час ≈278 events/s в среднем за час, но HTTP RPS определяется числом активных агентов и размером batch; 100 000/30 ≈3 333 RPS при полной одновременной активности. Burst может быть выше.
- **Q-07/Q-08:** global ordering, retention, residency, privacy не утверждены.
- **Q-10/Q-13:** RTO/RPO и отсутствие потерь подтверждённых событий при DR не равнозначны. Сообщения, удалённые из очереди после SQL commit, не восстановятся из устаревшей копии БД без отдельного архива.
- **Q-11:** A Linux migration зависит от PoC.
- **Q-12:** невозможно объявить on-call ответственным без назначения реальных владельцев.

## 10. Связь со спецификацией и реализацией

| Контур | Acceptance IDs | Планируемая проверка |
| --- | --- | --- |
| Доступ и данные | [TC-001](spec.md#tc-001), [TC-004](spec.md#tc-004), [TC-007](spec.md#tc-007), [TC-014](spec.md#tc-014) | Multi-tenant API/security e2e; отсутствие утечки в non-prod |
| Приём / очередь / сбои | [TC-002](spec.md#tc-002), [TC-003](spec.md#tc-003), [TC-006](spec.md#tc-006), [TC-017](spec.md#tc-017) | Integration + повторные события + MySQL downtime |
| Web / AI | [TC-004](spec.md#tc-004), [TC-005](spec.md#tc-005) | Fault injection LLM; отделение latency |
| Pilot / совместимость | [TC-008](spec.md#tc-008), [TC-009](spec.md#tc-009) | Feature gate + on-prem regression |
| CI/CD и безопасность | [TC-010](spec.md#tc-010), [TC-011](spec.md#tc-011) | Deployment drill + drift/secret scan |
| Эксплуатация | [TC-012](spec.md#tc-012), [TC-013](spec.md#tc-013), [TC-015](spec.md#tc-015), [TC-016](spec.md#tc-016) | Alert routing, restore drill, incident drill, cost report |

**Решения архитектора по примеру предлагаются, но владелец не утвердил. Отсутствие approvals не считается PASS. Никакая инфраструктура не развёрнута.**


## Приложение — проект Client / GenAI Observability

В [OBS-CLIENT-001](../../docs/architecture/12-client-and-ai-observability.md) добавлены независимый поток клиентской технической диагностики (не business Activity Ledger), W3C/OTel tracing до SQS→SQL, серверные GenAI tokens/model/cost/errors и новые проверки [TC-029](spec.md#tc-029)—[TC-032](spec.md#tc-032). На S0/S1 нет облачного endpoint; S2 synthetic Staging; S3 B2B pilot-only; S4 cohort evaluation; S5 sampling/cost scaling. **Fail-open diagnostics**, privacy redaction и отсутствие raw prompts в трейсах обязательны для согласования.


**Уточнение ревью [TC-035](spec.md#tc-035)/036:** S0 RCA с неопределённостью, не блокировать S1 из-за утраченных клиентских логов; обязательный S1 self-service TeamCity Dev/QA/Demo deploy и rollback на текущих Windows VM, scoped RBAC, smoke, lead time. S2 fault gate — ACK IDs, drain, alert, затем S3. A2 Staging ALB и DB subnet group в двух AZ, app/RDS single-instance. [Legacy pipeline](../../docs/architecture/14-legacy-windows-delivery.md).
