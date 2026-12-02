# OBS-CLIENT-001 — Observability desktop-агента, distributed tracing и GenAI

> **Сначала о главном.** Технические логи агента, бизнес-история активности и трассы AI-отчётов — разные потоки. Диагностика не должна превращаться в ещё одну систему наблюдения за сотрудниками.
>
> **Язык:** русский · [English edition](../../../EN/docs/architecture/12-client-and-ai-observability.md) · [Словарь сокращений](../ABBREVIATIONS.md). Все цифры, гипотезы и ограничения ниже сохраняют исходный статус.


**Статус:** проект (DRAFT), не подтверждение реализации. **Источник бизнес-контекста:** тестовое задание Brokeree о time tracker, desktop-агенте, TempCore и вечерних AI-отчётах. **Расширение архитектуры, а не факт исходного PDF:** клиентская telemetry, её контракт, API, sampling и quality evaluation ниже предложены нами. **Дата:** 2026-12-01.

**Навигация:** [ARCH-STAGES S0–S5](11-stage-aware-architecture.md) · [Observability сервера](05-observability-autoscaling.md) · [DDD/DFD](02-ddd-and-dfd.md) · [Security](06-security-devsecops.md) · [FinOps](../finops/2026-12-cost-model.md) · [Roadmap](../roadmap/00-year-plan.md).

## 1. Термины: нельзя смешивать три сигнала и бизнес-активность

| Поток | Что это | Кому принадлежит | Не следует делать |
| --- | --- | --- | --- |
| **Activity data (бизнес)** | История активности сотрудника: окна, URL, времена и обработанные события | Контексты Activity Collection / Ledger | Не отправлять в диагностические логи как трассы |
| **Client diagnostics (техническое)** | Версия, запуск, буфер, ошибки синхронизации, длительность API, сбои обновления | Клиентская платформа / DevOps; продуктовый владелец утверждает | Не превращать диагностический канал в скрытый дополнительный activity tracking |
| **Distributed tracing** | Путь попытки отправки batch → ingress → queue → consumer → DB; связь с retry | Клиентская .NET-команда + backend/platform | Не создавать бесконечный span на весь офлайн-период; не помещать PII в baggage |
| **GenAI / LLM observability** | Сервисная генерация отчётов: модель, длительность, ошибки, токены, стоимость, завершённость | AI Reports + product/platform owner | Не сохранять raw prompts/outputs с пользовательскими окнами и URL по умолчанию |

**Важно:** название *desktop agent* в исходном задании означает программу сбора активности, **не автономного LLM-агента с reasoning/tool calling**. AI-отчёты выполняются на стороне сервера. Отдельная инструментализация AI tool calls на клиенте не проектируется без подтверждения, что там вообще есть локальный AI.

## 2. Контракт клиентской диагностики: минимально необходимое

**Допустимые поля (allowlist, пример, подлежат privacy approval):** service.name, версия приложения и ОС (обобщённая), версия формата телеметрии, install-scoped псевдоним (только если нужен для поддержки), environment, operation enum, outcome enum, duration_ms, retries, pending_batches_count, oldest_pending_age_sec, last_successful_sync_age_sec, error_code (контролируемый enum), trace_id/span_id в рамках sampling. Любой agent_id/tenant_id — только в защищённом ограниченном контексте, **не в metric labels**.

**Запрещённые по умолчанию поля диагностики:** URL/домены посещённых сайтов, заголовки окон, нажатия клавиш, скриншоты, имена документов, полный payload событий активности, prompt/LLM response, IP пользователя в пользовательских тегах, email/логины, bearer tokens, connection strings, SQL, stack traces с пользовательскими параметрами. Экспорт исключения/stack выполняется после redaction и проверки схемы; никакой произвольной загрузки текстового файла через diagnostics API.

**События (schema versioned):** \`agent.started\`, \`agent.stopped\`, \`agent.sync_attempted\`, \`agent.sync_failed\`, \`agent.queue_near_limit\`, \`agent.update_failed\`, \`agent.auth_denied\`. Высокочастотные OK события лучше агрегировать в counters/histograms, а не хранить как поштучные логи.

**Пример безопасной записи:**

```json
{
  "schema_version": 1,
  "service": "tempcompany-desktop-agent",
  "operation": "batch_upload",
  "outcome": "timeout",
  "error_code": "UPLOAD_TIMEOUT",
  "duration_ms": 5000,
  "retry_count": 3,
  "pending_batches": 42,
  "agent_version": "1.8.2"
}
```

Этот объект — **предлагаемый формат**. Он не должен попадать в MySQL business Activity Ledger и не является реальным логом существующего TempCore.

### Защита клиента и ограничения затрат

- **Fail-open для бизнес-функции:** если diagnostics API/Collector недоступен, сбор и отправка **бизнес-событий** продолжаются; диагностический экспорт не должен задерживать основной ingestion ACK.
- Отдельный **ограниченный** локальный ring-buffer diagnostics: byte limit, max age, приоритет ошибок над обычными событиями; переполнение отбрасывает диагностику, а не историю активности. Значения лимитов определяются PoC.
- Техническая heartbeat/health информация по возможности **piggyback** в уже существующей синхронизации; отдельные heartbeat-запросы — только если продукт доказал пользу (детектирования молчащих агентов иначе недостаточно).
- Ограничить частоту, объём и ретраи: exponential backoff+jitter, max bytes/session/day; безопасная настройка sampling подписанной конфигурацией.
- Никакой **автоматической передачи полного клиентского лога**. Для расследования допускается строго ограниченный по времени support-mode с документированной политикой согласия/авторизации, минимизацией и журналированием доступа.
- HTTPS/TLS, аутентификация **по действующим credentials агента с отдельным diagnostic scope**, server-derived tenant, schema validation, rate/size limits, WAF правила отдельно от пользовательского интерфейса. Никогда не доверять предоставленному клиентом tenant_id.
- Trace ID, приходящий с недоверенного клиента, не служит доказательством авторизации. Сервер валидирует формат \`traceparent\` и может начать новый серверный trace, связав его с допустимым клиентским контекстом через **Span Link**; \`tracestate\` и \`baggage\` с непредсказуемыми пользовательскими данными отбрасываются.
- Privacy owner утверждает lawful basis, уведомление пользователя, доступ support, retention и deletion для данных телеметрии с учётом того, что продукт мониторит сотрудников.

## 3. Целевой DFD: два независимых входных потока + backend GenAI

```mermaid
flowchart LR
  subgraph ENDPOINT["Устройство сотрудника — недоверенная среда"]
    AG["Desktop Agent"]
    BUF[("Ограниченный локальный буфер диагностики")]
    AG --> BUF
  end
  subgraph ENTRY["Публичный edge; route-level auth / limits"]
    API["Business Ingestion API"]
    DG["Diagnostic API: схемы, auth, quotas, redaction"]
  end
  AG -->|"Бизнес-пачки по контракту агента"| API
  BUF -->|"Малые агрегаты и отобранные ошибки; TLS"| DG
  API --> Q[("Durable business queue")]
  Q --> CON["Business consumers"]
  CON --> DB[("MySQL — activity ledger")]
  DG --> COL["Внутренний OTel Collector/Gateway"]
  API -.-> COL
  CON -.-> COL
  AI["AI Report Worker"] -->|"Доступ только по политике"| LLM["External LLM API"]
  DB --> AI
  AI -.-> COL
  COL --> OBS[("Metrics / Logs / Traces")]
  OBS --> OPS["SLO dashboards / on-call / FinOps"]
```

**Граница доверия:** внутренний OTel Collector **не открыт напрямую в интернет**. Для интернет-клиента — отдельный аутентифицированный, ограниченный gateway/API; внутри AWS — Collector с private network/IAM/SG и downstream telemetry. Поддерживаемый stack A2 paid Hybrid AWS: .NET OTel SDK + private Collector → CloudWatch/допустимое trace backend, приём через защищённый HTTP API. В Self-hosted A: private Collector → Prometheus/Grafana/Loki/Tempo (или эквивалент OSS). **Никакой новый сервис не появляется на S0 автоматически.**

### Корреляция через очередь

```mermaid
sequenceDiagram
  participant A as Desktop agent
  participant I as Ingestion API
  participant Q as SQS business queue
  participant C as Consumer
  participant M as MySQL
  A->>I: Upload batch with stable batch_id and optional traceparent
  I->>I: Authenticate tenant and validate trace context
  I->>Q: Send durable batch with server trace context
  Q-->>I: Durable ACK
  I-->>A: Accepted
  Q->>C: Deliver batch
  C->>C: Start processing span with message context or span link
  C->>M: Idempotent SQL write
  M-->>C: Commit
  C-->>Q: Delete message
  Note over A,C: Retry uses same batch_id but a new attempt span
```

**Trace propagation:** W3C \`traceparent\` для HTTP; OpenTelemetry messaging context/Span Links при asynchronous queue. **Не удерживать один span часами/днями офлайна.** Корреляцию между попытками и конечным результатом обеспечивают stable \`batch_id\` и серверный защищённый поиск, а sampled traces — инструмент диагностики, не источник истины о доставке. Поддержку конкретного exporter/propagator надо проверить в PoC.

## 4. GenAI observability: серверные отчёты, НЕ клиентское reasoning

**Минимальный набор:** report_job_id (внутренний, не metric label), prompt_template_version, provider/model, request outcome, latency p50/p95/p99, provider 429/5xx/timeouts, retries, input/output token counts, provider quota, cost per report/tenant aggregate, готовность к deadline и доля отменённых/дублированных отчётов. Для cost allocation использовать контролируемую систему учёта, а не label для каждой личности.

**OpenTelemetry GenAI:** использовать поддерживаемую версию semantic conventions (атрибуты вроде \`gen_ai.request.model\`, \`gen_ai.usage.input_tokens\` и \`gen_ai.usage.output_tokens\`) и версионировать схему мониторинга; не записывать body/input/output/prompts по умолчанию. Смысл моделей и качество отчётов определяет продуктовая команда, **не** показатель «низкая latency».

**Quality / evaluation roadmap:** после B2B-пилота согласовать оценочный набор **синтетических и разрешённых обезличенных** сценариев, измерять пригодность и корректность суммаризации без хранения реальных промптов/ответов. PII redaction и правовое разрешение до любых запросов к внешнему LLM.

**Failure & budget:** retries ограничены, account/tenant token budgets, исключение двойной оплаты при повторном выполнении — отдельное проектное решение, которое нужно доказать. Никакой AI retry не должен препятствовать пользовательскому событийному ingestion.

## 5. Stage-aware архитектура S0–S5

### S0 — недели 1–2: только существующие on-prem Windows VM

**Нет AWS, Collector gateway и новых публичных endpoints.** Инвентаризировать доступные Windows Event Logs / ILogger/TempCore logs, локальную очередь агента, последнюю успешную синхронизацию, версии и обработку тайм-аутов. Проверить, какие ошибки уже видны, и **не начать собирать дополнительные пользовательские данные**. Установить минимальные тестовые счётчики и воспроизводимый сценарий offline → retry на изолированном стенде.

**Gate:** диагностируем клиентские причины пропуска событий и знаем, какие поля считаются запрещёнными. Расследование MySQL по прежнему IR-001 не заблокировано дополнительным telemetry проектом.

### S1 — недели 3–8: контракт и инструментация без production телеметрического pipeline

Согласовать события, schema version, auth scope, PII allowlist, retention, support-mode, client SDK PoC (\`ILogger\`, \`Meter\`, \`ActivitySource\` в .NET если агент на .NET; иначе нативная библиотека по стеку клиента), sampling/bytes budget. Выбрать vendor-neutral OTel API и sink для будущего staging. Определить \`traceparent\`/message attributes и endpoint версии.

**Нет отдельной AWS telemetry VPC или новых дорогостоящих сервисов S1.** Gate: unit tests на сериализацию/PII/leak и proof, что диагностика выключена/сломана без влияния на Activity Tracking.

### S2 — месяцы 3–4: AWS Staging, синтетические данные

В **существующем Staging account** появляется \`/api/diagnostics\` за его ALB и route-level auth, server-side schema/redaction/quotas, внутренний ограниченный Collector/Gateway в частной сети или соответствующий выбранному стеку managed backend. Инструментировать ingress → SQS → consumer → RDS и AI worker. Протестировать W3C context/Span Links, replay, invalid traceparent, flood, trace cardinality, Collector outage, WAF без CAPTCHA для агента.

**Gate:** span correlation продемонстрирована хотя бы на одном synthetic batch, логи не содержат URL/окон/содержимого LLM, при остановленном collector бизнес-данные продолжают поступать; оценена стоимость одного активного агента по телеметрии.

### S3 — месяцы 5–6: ограниченный hosted B2B Pilot

Добавить diagnostics API и приватный pipeline в **Prod account** только после S2 acceptance, с минимальным sampling и whitelist, per-tenant quotas, rate-limit; 2-AZ приложение должно выдерживать отказ телеметрии **без отказа ingestion**. В production обязательны server-side flow tracing, last-successful-sync / retry / pending buffer rollups, структурированные ошибки, AI latency/error/token/cost и алерты на массовое прекращение синхронизации. Полная выгрузка клиентских логов выключена.

**Gate:** pilot on-call получает проверенный сигнал о деградации desktop synchronization, умеет найти synthetic batch от client attempt до DB commit, проверен PII redaction + privacy approval + telemetry costs. Это функциональность **пилота**, а не всей популяции 200 коробочных клиентов.

### S4 — месяцы 7–9: B2C beta cohorts

Включить ограниченное по когортам клиентское наблюдение, мониторинг версий/обновлений и фичи opt-in support diagnostics (если правовое основание/политика это допускает). AI evaluation на синтетических datasets, quality/drift, модель и стоимость per cohort, отдельные error budgets клиентской синхронизации и серверной обработки. Проверить ложные алерты «молчащие агенты» при отпуске/выключенном ноутбуке.

**Gate:** telemetry cost per active agent контролируется, не создаёт лишний hidden tracking, не ухудшает battery/network/latency и не увеличивает очередь бизнес-событий.

### S5 — месяцы 10–12: измеряемая масштабируемость к 100k active

Динамически управляемый sampling, ограничение high-cardinality, короткая retention для debug, выборочная диагностика проблемных версий без массовой слежки, health cohorts, baseline per release и редкое уполномоченное support-mode расследование. В AWS/Hyb B/OSS A scaling telemetry ingestion определяется **отдельной измеренной загрузкой**; hot storage и trace retention не должны линейно взорвать счёт.

**Gate:** 100k-active envelope пересчитан с diagnostics RPS/GB, пробной нагрузкой, privacy deletion, аудируемым support access и cost alerts. Нельзя объявить «выдерживает 100k» только по прогнозу.

### Альтернативы A1 paid Self-hosted OSS и B strict OSS

Те же **S0→S5 gates и контракт**, но в собственной сети: stage/production diagnostic ingress через OSS reverse proxy, внутренняя OTel Collector / Prometheus/Grafana/Loki/Tempo, независимая retention/backup/HA политики, измеренные host resources. Не обещать zero-cost: расходы на storage, CPU, дежурства и security остаются. Перенос Windows клиента на Linux для observability **не требуется**, перенос серверного TempCore — отдельный PoC.

## 6. Нагрузка и FinOps новой клиентской телеметрии

**Важно:** 100k active users ≠ 100k simultaneously online clients. Нижеследующее — **стресс-модель**, не ожидаемый production трафик. Если **100 000 одновременно работающих** агентов отправляют **дополнительный** 1 KiB diagnostic aggregate каждые **5 минут** в течение **8 часов**:

- запросов/сек: \`100000 / 300 ≈ 333,3\`;
- всего дополнительных запросов за 8 часов: \`100000 × (8×60/5) = 9 600 000\`;
- payload: \`9 600 000 KiB ≈ 9,16 GiB/день\`, **без** TLS, HTTP/JSON overhead и логирования, если такой отдельный endpoint всё же нужен.

Это **не бесплатно**: добавить ALB requests/LCU, logs ingestion, network, Collector EC2/CloudWatch metrics/traces, retention, потенциальную тарифную надбавку поставщика telemetry. И если вместо aggregate отправлять отдельный лог каждого события, расходы возрастают на порядки. **Оптимизация:** piggyback health в существующий business sync, агрегация, sampling, quotas, динамическое включение диагностики, без high-cardinality metrics.

**Контрольные метрики:** diagnostics_requests/s и payload bytes/s; diagnostics_drop_count; export_errors; active agent versions (только агрегаты); sync failures/s; last-successful-sync lag по когорте; collector memory/CPU/queue; **cost per 1k agent-days**, **trace storage GiB/day**, percentage log lines rejected for PII. Диагностическая система *не* auto-scale production business consumers.

## 7. Тесты, безопасность и владельцы

| ID | Проверка | Gate |
| --- | --- | --- |
| DO-01 | Клиент без сети, диагностика отключена или заполнен diagnostics ring buffer | Бизнес-буфер/отправка продолжают работать, диагностические данные сбрасываются безопасно |
| DO-02 | Подмена tenant, flood, invalid traceparent, чужой support scope | 401/403/429; нет cross-tenant raw diagnostics; collector не открыт в интернет |
| DO-03 | Redaction на вредоносном payload с URL/заголовком окна/token/stack trace | Чувствительные поля не попадают в logs, spans, attributes или экспорт |
| DO-04 | Синтетическая пачка, SQS retry и consumer SQL commit | Корреляция client attempt + server trace/span link + batch_id возможна без PII |
| DO-05 | Отключение collector/backend при живом ingestion | Нет блокирования ACK, нет расширения бизнес-очереди из-за диагностики |
| DO-06 | LLM 429/5xx, retries и частичный ответ | Метрики latency/error/token/cost и статусы report readiness, без raw prompts |
| DO-07 | Массовая beta когорта и 100k concurrency стресс | Траты и cardinality удерживаются в утверждённом envelope, no unexpected tracking |

**Владельцы:** desktop client team — локальные ошибки, fallback и контракт; .NET backend — trace propagation, tenant auth и GenAI spans; platform owner — gateway/collector/backend/alarms/FinOps; privacy/security owner — data taxonomy, access, retention, support mode; QA — synthetic privacy/failure tests; product owner — approval метрик и качества отчётов.

**Статус всех тестов:** NOT RUN. **Никакой privacy/production approval не получен.**

## 8. Ссылки на стандарты (внешнее расширение, не факты PDF)

- [OpenTelemetry .NET](https://opentelemetry.io/docs/languages/dotnet/) — metrics, logs, traces.
- [W3C Trace Context](https://www.w3.org/TR/trace-context/) — формат \`traceparent\` и \`tracestate\`.
- [OpenTelemetry messaging spans](https://opentelemetry.io/docs/specs/semconv/messaging/messaging-spans/) — асинхронный контекст и Span Links.
- [OpenTelemetry Collector gateway pattern](https://opentelemetry.io/docs/collector/deploy/gateway/) — приватный сборщик.
- [OpenTelemetry GenAI conventions](https://opentelemetry.io/docs/specs/semconv/registry/attributes/gen-ai/) — модель/токены; версия и местонахождение спецификаций меняются, выбрать pinned version при реализации.

**Главный принцип:** диагностировать отказ пользователя по всему пути данных, **не строя вторую систему наблюдения за сотрудниками**. Клиентская telemetry необязательна для основной функции; сервер обязан обеспечивать безопасность и непрерывность бизнес-потока.
