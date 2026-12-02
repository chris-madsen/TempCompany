# SDD: план проверяемых задач

> **Сначала о главном.** Список инженерных работ, привязанный к требованиям и стадиям. Незавершённые работы не считаются выполненными только потому, что описаны.
>
> **Язык:** русский · [English edition](../../../EN/specs/001-hosted-foundation/tasks.md) · [Словарь сокращений](../../docs/ABBREVIATIONS.md). Смысл тестов и ограничения исходной версии не меняются.


**Состояние:** планирование / NOT STARTED. **Источник:** [спецификация TC-001—TC-017](spec.md), [технический план](plan.md), два PRD. **Дата:** 2026-12-01.

Каждая задача предполагает отдельный инженерный результат, тест-оракул и доказательство. Отметка задачи как выполненной допускается **только** после демонстрации работающего решения и review. Задачи не дают разрешения внедрять инфраструктуру, менять production или считать предложенные владельцем допущения принятыми.

## Этап 0. Discovery и блокеры (недели 1–2)

- [ ] **T-00.1.** Проверить клиентский контракт агента: идентификатор пачки и события, retries, хранение при недоступности сервера, обратную совместимость. **[TC-001](spec.md#tc-001), [TC-002](spec.md#tc-002), [TC-003](spec.md#tc-003), [TC-009](spec.md#tc-009).** Доказательство: контракт, набор фиксированных клиентов и результаты тестов. **Блокер:** Q-02/Q-09.
- [ ] **T-00.2.** Снять baseline MySQL и .NET для понедельничного инцидента: active/idle/waiting connections, max_connections, ADO.NET pool wait, длительные транзакции, slow queries, retries, HTTP RPS. **[TC-006](spec.md#tc-006), [TC-012](spec.md#tc-012), [TC-015](spec.md#tc-015).** Доказательство: воспроизводимый сценарий и протокол до изменений.
- [ ] **T-00.3.** Проверить размер событий, размер batch p50/p95, concurrency, burst, профиль чтения и рост данных. **[TC-006](spec.md#tc-006), [TC-016](spec.md#tc-016), [TC-017](spec.md#tc-017).** Доказательство: input dataset, сценарии и результат load test. **Блокер:** Q-06/Q-08.
- [ ] **T-00.4.** Прототип выделения ingestion/AI из TempCore с сохранением контракта on-prem. **[TC-005](spec.md#tc-005), [TC-009](spec.md#tc-009).** Доказательство: работающий PoC или честный статус BLOCKED.
- [ ] **T-00.5.** Проверить Linux-совместимость TempCore и Windows-зависимости для A1/B self-hosted OSS. **[TC-009](spec.md#tc-009), [TC-010](spec.md#tc-010).** Доказательство: dependency audit/PoC. Пока не проверено — A1/B нельзя объявлять готовыми.

## Этап 1. Устранение существующих рисков (недели 1–2)

- [ ] **T-01.1.** Удалить необезличенные дампы клиентов из Dev/QA, заменить безопасными fixtures, определить допустимую процедуру обезличивания. **[TC-011](spec.md#tc-011), [TC-014](spec.md#tc-014).** Доказательство: scan/negative тест + журнал очистки.
- [ ] **T-01.2.** Провести ротацию паролей БД и LLM, убрать общие appsettings.json с секретами, разграничить доступы. **[TC-014](spec.md#tc-014).** Доказательство: permission tests и журнал ротации без секретов.
- [ ] **T-01.3.** Вывести резервные копии MySQL за пределы той же VM; восстановить копию в отдельном окружении и измерить RTO/RPO. **[TC-013](spec.md#tc-013).** Доказательство: restore drill, идентификатор backup и измерения.

## Этап 2. Управляемая поставка и эксплуатация (недели 3–8)

- [ ] **T-02.1.** Описать инфраструктуру и конфигурации как код, исключить ручные правки окружений. **[TC-011](spec.md#tc-011).** Доказательство: план изменений + drift check.
- [ ] **T-02.2.** Настроить **GitHub Actions** cloud deployment c OIDC/STS, GitHub Environments approval, immutable artifact, healthy rollout и rollback кода. TeamCity на legacy Windows Dev/QA/Demo выполняет self-service deploy/rollback по [TC-035](spec.md#tc-035); AWS pipeline только A2 S2/S3. Backward-compatible MySQL EXPAND/MIGRATE/SWITCH/CONTRACT с N−1/N и отдельным contract gate. **[TC-010](spec.md#tc-010).** Доказательство: репетиция развертывания и отката.
- [ ] **T-02.3.** Внедрить журналы, метрики, трассировки, DB saturation, queue backlog и метрики стоимости; настроить алерты. **[TC-012](spec.md#tc-012), [TC-016](spec.md#tc-016).** Доказательство: dashboard + synthetic alert.
- [ ] **T-02.4.** Утвердить границы ownership и выполнить incident drill (включая эскалацию ночью). **[TC-015](spec.md#tc-015).** Доказательство: учение с журналом времён и корректирующими действиями. **Блокер:** Q-12.

## Этап 3. Надёжный поток событий (месяцы 3–5)

- [ ] **T-03.1.** Реализовать ingestion с серверным tenant binding, лимитами и авторизацией. **[TC-001](spec.md#tc-001), [TC-007](spec.md#tc-007).** RED: чужой tenant и невалидные credentials должны быть отклонены; GREEN: авторизованная пачка проходит.
- [ ] **T-03.2.** Ввести надёжную очередь и контракт подтверждения после durable write. **[TC-002](spec.md#tc-002), [TC-006](spec.md#tc-006).** RED: отказ очереди не должен приводить к 2xx; GREEN: сообщение подтверждается только после сохранения.
- [ ] **T-03.3.** Реализовать ограниченные consumers, транзакционную запись и идемпотентность, DLQ и backpressure. **[TC-003](spec.md#tc-003), [TC-006](spec.md#tc-006), [TC-017](spec.md#tc-017).** RED: повтор создаёт дубли или неизвестно сообщение; GREEN: дублей нет и poison message изолирован.
- [ ] **T-03.4.** Отделить web и AI jobs от приёма; ввести quotas/retry/timeouts для LLM и безопасный read path. **[TC-004](spec.md#tc-004), [TC-005](spec.md#tc-005), [TC-007](spec.md#tc-007).** RED: LLM outage блокирует ingestion или чужой tenant читается; GREEN: изоляция доказана.
- [ ] **T-03.5.** Проверить коробочную совместимость обновлённого кода и постепенную поставку. **[TC-009](spec.md#tc-009).** Доказательство: набор regression/contract tests.

## Этап 4. Hosted pilot (месяцы 5–6)

- [ ] **T-04.1.** Создать gated onboarding только выбранных B2B tenants и управление остановкой расширения. **[TC-008](spec.md#tc-008).** Доказательство: allowlist/kill-switch e2e.
- [ ] **T-04.2.** Провести нагрузочный тест: 1 млн events/h, отдельные burst-профили и длительный backlog. **[TC-002](spec.md#tc-002), [TC-003](spec.md#tc-003), [TC-006](spec.md#tc-006), [TC-017](spec.md#tc-017).** Доказательство: сравнение множества подтверждённых событий и DB rows; графики queue age.
- [ ] **T-04.3.** Провести failover/restore, отключение LLM, переполнение очереди, тесты MySQL down 15–20 мин и эксплуатационный drill. **[TC-005](spec.md#tc-005), [TC-006](spec.md#tc-006), [TC-012](spec.md#tc-012), [TC-013](spec.md#tc-013), [TC-015](spec.md#tc-015), [TC-017](spec.md#tc-017).** Доказательство: протоколы с реальными измерениями, а не предполагаемые RTO/RPO.
- [ ] **T-04.4.** Составить фактическую смету A/B с инфраструктурой, резервом, LLM и человекочасами; получить решение владельца о запуске. **[TC-016](spec.md#tc-016).** Доказательство: cost worksheet и явное approval, если оно реально дано.

## Задачи по уточнениям — identity, CI, Redis, schema, Golden Signals

- [ ] **T-06.1.** S2: AWS Client VPN **в Staging account** + Microsoft Entra ID SAML, группы и MFA, target subnet association **без TGW**; negative prod reachability. Network account/TGW и Site-to-Site IPsec только если подтверждён private multi-VPC/office VM routing (S4/S5). **[TC-024](spec.md#tc-024)**. Доказательство: SSO events и deny/allow networking tests.
- [ ] **T-06.2.** Настроить AWS cloud CI/CD на GitHub Actions, GitHub Environments+reviewers, OIDC narrow trust, build once/promote digest, AWS SSM/AMI rollout. **[TC-010](spec.md#tc-010), [TC-025](spec.md#tc-025)**. Доказательство: STS deny/allow, smoke и кодовый rollback.
- [ ] **T-06.3.** Redis в обоих вариантах: A Redis OSS 8 primary/replica/Sentinel; B ElastiCache Redis OSS prod Multi-AZ + separate stage. Redis не source-of-truth. **[TC-026](spec.md#tc-026)**. Доказательство: failover, cache stampede и bounded MySQL fallback.
- [ ] **T-06.4.** Внедрить N−1/N compatible DB migrations: expand, dual-read/write & idempotent backfill, switch/feature flag, contract позже с approval; Redis key versioning. **[TC-027](spec.md#tc-027)**. Доказательство: 2×2 compatibility matrix, SQL lock/lag traces и rollback binary without schema rollback.
- [ ] **T-06.5.** Реализовать явные четыре Golden Signals по критическим пользовательским путям, SLI/SLO и burn-rate alerts, включить Redis и Client VPN. **[TC-028](spec.md#tc-028)**. Доказательство: воспроизведённые fault tests, dashboard, synthetic page delivery.
- [ ] **T-06.6.** Обновить FinOps с Redis и Client VPN, согласовать бюджет при условном превышении $4k/month. **[TC-016](spec.md#tc-016), [TC-023](spec.md#tc-023)**. Доказательство: AWS Pricing Calculator workbook и решение владельца.

## Порядок зависимостей

~~~mermaid
flowchart LR
  D["Discovery/PoC"] --> S["Безопасность и restore"]
  D --> C["CI/CD и наблюдаемость"]
  S --> I["Ingestion и очередь"]
  C --> I
  I --> P["Пилот и испытания"]
~~~

**Границы:** задачи нельзя считать выполненными по одному лишь Markdown. OpenSpec CLI, структурные validators, cloud execution и реальные тесты **не запускались**. Это проект задач для последующей реализации и проверки, а не подтверждение production readiness.


## Этап 5. Infra Security / Well-Architected и расширение (недели 3 — месяц 12)

- [ ] **T-05.1** Измерить batches/s, events/s, payload percentiles, concurrency и storage, проверить 1M/h и отдельные bursts, подготовить финансово ограниченный sizing. **[TC-018](spec.md#tc-018)**. Доказательство: воспроизводимый генератор, результаты и assumptions.
- [ ] **T-05.2** Запустить только после бенчмарка EC2 autoscaling на валидированной HTTP target метрике и consumers на SQS backlog per worker с защитой DB max_connections и N-1. **[TC-019](spec.md#tc-019)**. Доказательство: scale/load + saturation drills.
- [ ] **T-05.3** Выбрать Cloudflare WAF или AWS WAF, ограничить origin bypass, проверить no CAPTCHA для агента и отрицательные tenant access tests. **[TC-020](spec.md#tc-020)**. Доказательство: origin-bypass и false-positive/429 test.
- [ ] **T-05.4** Настроить блокирующие CI checks SAST, SCA, DAST staging, SBOM, secret scan и Terraform security policy, а также процесс исключений с expiry. **[TC-021](spec.md#tc-021)**. Доказательство: тестовые небезопасные изменения не проходят.
- [ ] **T-05.5** Настроить AWS Organizations log archive, Staging Client VPN VPC-only route (S2), GuardDuty/Security Hub findings, negative IAM/route tests. Network account/TGW — только после архитектурного обоснования. **[TC-022](spec.md#tc-022)**. Доказательство: CloudTrail receipt, access denied, finding event.
- [ ] **T-05.6** На gate B2B/B2C провести реальные Well-Architected review, FinOps forecast, SLO/DR evidence и formal owner approval. **[TC-023](spec.md#tc-023)**. Доказательство: подписанный gate report с лимитами и рисками.

**План по месяцам и owners:** [12-месячный roadmap](../../docs/roadmap/00-year-plan.md). Все задачи **NOT STARTED**, проверок **NOT RUN**.


## Этап 6. Клиентская и GenAI observability по стадиям (NOT STARTED)

- [ ] **T-06.1 / S0 (W1–2):** инвентаризировать действующие клиентские ошибки/буфер/последнюю синхронизацию, проверить локальный retry и диагностику без нового облачного pipeline. **[TC-029](spec.md#tc-029).** Evidence: synthetic offline/retry trace, журнал доступных полей, data classification.
- [ ] **T-06.2 / S1 (W3–8):** согласовать версионируемую schema diagnostics, PII allowlist, запрещённые payload, ограничения локального буфера и privacy/legal; PoC client \`ActivitySource\`/\`Meter\` или SDK в фактическом стеке. **[TC-029](spec.md#tc-029), [TC-030](spec.md#tc-030), [TC-032](spec.md#tc-032).** Evidence: privacy sign-off + redaction unit tests, fail-open diagnostics.
- [ ] **T-06.3 / S2 (M3–4):** внедрить \`/api/diagnostics\` за **имеющимся staging ALB**, auth/quotas/redaction, приватный Collector/backend, W3C context и SQS Span Links в синтетическом потоке; протестировать Collector outage и header tampering. **[TC-029](spec.md#tc-029), [TC-030](spec.md#tc-030), [TC-032](spec.md#tc-032).** Evidence: DO-01—DO-05.
- [ ] **T-06.4 / S2–S3 (M3–6):** server-side GenAI spans/metrics tokens, model, template version, error, latency, cost; запрет raw prompt/output. **[TC-031](spec.md#tc-031).** Evidence: fake-provider 429/5xx и отсутствие чувствительных полей.
- [ ] **T-06.5 / S3 (M5–6):** включить *минимальную* клиентскую диагностику только pilot tenants в Prod account, sampled traces и алерт о массовой деградации sync; не блокировать Activity Collection при отказе telemetry. **[TC-029](spec.md#tc-029), [TC-030](spec.md#tc-030), [TC-032](spec.md#tc-032).** Evidence: S3 controlled drill + bill estimate.
- [ ] **T-06.6 / S4 (M7–9):** beta cohort opt-in support mode при разрешённой политике, версия агента, синтетические AI evaluations и report-quality/cost dashboards. **[TC-031](spec.md#tc-031)/032.** Evidence: privacy and product review + cost per active cohort.
- [ ] **T-06.7 / S5 (M10–12):** sample budget, high-cardinality guards, краткая retention debug и нагрузочный тест worst-case 100k simultaneously online clients *как стресс*, считать \`requests/s\`, network/log costs. **[TC-032](spec.md#tc-032).** Evidence: DO-07, unit economics и approved caps.

**Дизайн и проверка:** [OBS-CLIENT-001](../../docs/architecture/12-client-and-ai-observability.md). В self-hosted OSS та же логика и тестовые gates, но backend телеметрии Prometheus/Grafana/Loki/Tempo без обязательного AWS. Статус всех задач **NOT STARTED / NOT TESTED**.


## Этап 7. A1/A2/B классификация, строгий OSS и монетизация (NOT STARTED)

- [ ] **T-07.1 / S0–S1:** PRD/ADR/README/диаграммы используют исходную маркировку **A paid** (A1 Self-hosted OSS с платным сопровождением, A2 Hybrid AWS) и **B strict OSS**; убедиться, что ни одна стадия не показывает runtime раньше S2/S3. **[TC-033](spec.md#tc-033)**. Evidence: static docs review/cross-links и owner sign-off.
- [ ] **T-07.2 / S1–S2:** PoC Linux TempCore, OSS license audit (OS/CI/OpenTofu/WAF/IdP/Redis/AI model) и self-hosted OSS inference benchmark на синтетических отчётах. В B нет paid managed components/external LLM. **[TC-034](spec.md#tc-034)**. Evidence: bill of materials, license matrix, quality/latency/CPU/GPU cost.
- [ ] **T-07.3 / S2–S3:** оценить A1 SLA контракт DBA/backup/edge/LLM, A2 AWS Pricing Calculator до запуска pilot, B self-operated HA+inference TCO; единый профиль нагрузки и DR. **[TC-033](spec.md#tc-033), [TC-034](spec.md#tc-034)**. Evidence: signed quotes and acceptance gates; без котировки не PASS.
- [ ] **T-07.4 / S3–S4:** обосновать OSS revenue support tiers (8×5/24×7), внедрение, миграцию, B2C freemium без нарушения лицензий, отделить projected revenue от cloud/VM costs. **[TC-034](spec.md#tc-034)**. Evidence: product owner-approved pricing and gross-margin sensitivity, zero invented sales.

**Основной дизайн:** [A1/A2/B и OSS-монетизация](../../docs/architecture/13-paid-options-and-oss-economics.md), [эволюция S0–S5](../../docs/architecture/11-stage-aware-architecture.md). Все задачи только PLAN, не runtime evidence.


## Дополнения по ревью — NOT STARTED

- [ ] **T-08.1 / S0–S1, [TC-035](spec.md#tc-035), [TC-010](spec.md#tc-010)/011:** baseline 1–2 дня, TeamCity immutable artifact, Dev/QA/Demo scoped RBAC, versioned deploy, smoke/audit/rollback; QA самостоятельно устанавливает и откатывает, измеряем lead time. [DELIVERY-LEGACY](../../docs/architecture/14-legacy-windows-delivery.md).
- [ ] **T-08.2 / S0, [TC-036](spec.md#tc-036):** RCA с симптомами, гипотезами, уровнем уверенности, доступными доказательствами и владельцем; missing historical logs не блокируют S1, privacy/secrets/restore gates обязательны.
- [ ] **T-08.3 / S2–S3, [TC-036](spec.md#tc-036):** burst + 15–20 min MySQL outage, ACK ID reconciliation, drain, alert и runbook. NO-GO S3 при провале; PITR/replay отдельный тест.
- [ ] **T-08.4 / S2 A2, [TC-022](spec.md#tc-022)/033:** проверить IaC topology — ALB и private DB subnet group в двух AZ, app/RDS single-instance, Redis single-node.
