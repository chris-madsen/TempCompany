# Технический план SDD: hosted-фундамент TempCompany

**Статус:** проект дизайна, не утверждён. **Источники:** тестовое задание Brokeree (вымышленный сценарий), [PRD-01](../../docs/prd/01-hosted-b2b.md), [PRD-02](../../docs/prd/02-production-readiness.md). **Спецификация:** [TC-001—TC-017](spec.md). **Дата:** 2026-12-01.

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

**Проверка (TC-006, TC-012, TC-015, TC-017):** имитировать понедельничный всплеск и MySQL downtime на 15–20 минут. При доступной очереди подтверждённые пачки сохраняются; после восстановления нет дубликатов, backlog ограниченно рассасывается. При недоступной очереди — отказ без 2xx. При региональном DR эти тесты не доказывают zero-loss.

## 5. Два варианта развертывания

**Локальная маркировка:** A = полностью self-hosted OSS, B = гибридный AWS (предпочтительный). В исходном задании PDF метки противоположны; перед сдачей это нужно привести к буквам заказчика.

| Решение | A: Self-hosted OSS на своих/арендованных VM | B: Hybrid AWS (Dev/QA on-prem, Staging/Prod AWS) |
| --- | --- | --- |
| Исполнение TempCore | Linux VM/systemd **после** PoC Windows Service; иначе BLOCKED | Windows EC2 ASG 2 AZ как безопасный первый шаг |
| Входящий трафик | HAProxy + TLS, самостоятельное резервирование | ALB / WAF и private EC2 |
| Очередь | RabbitMQ quorum + DLQ | SQS Standard + DLQ, at-least-once |
| База | MySQL Community cluster/replication + binlogs/PITR | RDS MySQL Multi-AZ (standby не read replica) |
| Redis | **Redis OSS 8 AGPLv3**, primary/replica/Sentinel | **Amazon ElastiCache Redis OSS**, private Multi-AZ prod; staging single-node |
| Cloud CI/CD | Self-hosted OSS Forgejo/Jenkins + Ansible/Terraform | **GitHub Actions OIDC/STS + Environments**, immutable artifact → stage/prod via SSM/AMI |
| VPN для людей | OSS VPN/SSO при согласовании | **AWS Client VPN + Entra ID SAML** для staging; Site-to-Site IPsec только условно, не SAML |
| Миграции БД | N−1/N **Expand/Migrate/Switch/Contract**, contract отдельно | Те же N−1/N release gates GitHub Actions, binary rollback без SQL downgrade |
| Secrets | OpenBao/SOPS/ACL | Secrets Manager/IAM и scoped keys |
| Monitoring | Prometheus/Grafana/Loki/Alertmanager, **4 Golden Signals** | CloudWatch/OTel, **4 Golden Signals, SLO burn rates** |
| Responsibility | Команда владеет DB/queue/cache/backup/failover целиком | Managed DB/queue/cache снижает infra operations, код и корректность на команде |

**Рекомендация B:** за шесть месяцев и малой командой managed-сервисы могут снизить риск, но историческая AWS-смета c Redis+Client VPN+ненужными TGW/Site-to-Site оценивалась в $4,1 тыс./мес; новый staged вариант без TGW/Site-to-Site ≈$3,93 тыс./мес с 25% резервом **по условным ставкам**, до WAF/LLM. Если бюджет меньше — пересматриваем scope и расчёты; нельзя незаметно выключить HA/security. Вариант A возможен только после Linux compatibility PoC и доказательства OSS-лицензирования.

**Критический эффект Redis:** он повышает производительность чтения, но **не** durable queue, не основной storage и не гарантия идемпотентности; при miss storm fallback на MySQL ограничен.

**Официально:** SQS Standard at-least-once, MySQL Multi-AZ standby failover без read scaling, AWS Client VPN SAML поддерживается, Site-to-Site IPsec SAML не поддерживает. [Подробный Entra VPN](../../docs/architecture/08-identity-and-vpn.md), [архитектура по стадиям](../../docs/architecture/11-stage-aware-architecture.md), [CI и миграции](../../docs/architecture/09-github-actions-and-db-migrations.md), [Redis](../../docs/architecture/10-redis-role-and-failure.md), [Golden Signals](../../docs/architecture/05-observability-autoscaling.md).

## 6. Предварительная экономика и критерий выбора

Бюджет исходника — «несколько тысяч долларов в месяц», без точного числа. **Гипотеза ~$4 000/мес** используется только как внутренний ориентир для сравнения, а не оценка счета.

Для B (Hybrid AWS) отдельно оценить: Windows compute + лицензии в тарифе, ALB/WAF, RDS Multi-AZ + storage/PITR, SQS/DLQ, ElastiCache Redis OSS, Client VPN/Entra SAML (плюс необязательный Site-to-Site), сеть, observability, non-prod и резерв. Внешний LLM — отдельная статья **только по предлагаемому допущению**, подлежащему проверке.

Для A (Self-hosted OSS) отдельно оценить: VM под HAProxy, RabbitMQ quorum, Redis OSS HA, MySQL cluster, storage и внешние backups, telemetry, OSS CI/CD, сеть, патчи и инженерочасы/on-call. Стоимость человеческой эксплуатации и риск потери клиентов не равны нулю.

**Условие принятия архитектуры:** не выбирать размер VM и число нод по 100 000 users без load test; провести сравнение двух смет по одинаковой модели batch/RPS, retention, SLO и времени команды. Если B не укладывается в потолок — снизить заданные требования, размер pilot или пересмотреть A, не выдавая сверхбюджетное решение за реализуемое.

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
| Доступ и данные | TC-001, TC-004, TC-007, TC-014 | Multi-tenant API/security e2e; отсутствие утечки в non-prod |
| Приём / очередь / сбои | TC-002, TC-003, TC-006, TC-017 | Integration + повторные события + MySQL downtime |
| Web / AI | TC-004, TC-005 | Fault injection LLM; отделение latency |
| Pilot / совместимость | TC-008, TC-009 | Feature gate + on-prem regression |
| CI/CD и безопасность | TC-010, TC-011 | Deployment drill + drift/secret scan |
| Эксплуатация | TC-012, TC-013, TC-015, TC-016 | Alert routing, restore drill, incident drill, cost report |

**Решения архитектора по примеру предлагаются, но владелец не утвердил. Отсутствие approvals не считается PASS. Никакая инфраструктура не развёрнута.**


## Приложение — проект Client / GenAI Observability

В [OBS-CLIENT-001](../../docs/architecture/12-client-and-ai-observability.md) добавлены независимый поток клиентской технической диагностики (не business Activity Ledger), W3C/OTel tracing до SQS→SQL, серверные GenAI tokens/model/cost/errors и новые проверки TC-029—TC-032. На S0/S1 нет облачного endpoint; S2 synthetic Staging; S3 B2B pilot-only; S4 cohort evaluation; S5 sampling/cost scaling. **Fail-open diagnostics**, privacy redaction и отсутствие raw prompts в трейсах обязательны для согласования.
