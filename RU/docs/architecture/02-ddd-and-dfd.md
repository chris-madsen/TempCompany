# Доменные границы (DDD), C4 и потоки данных (DFD)

> **Сначала о главном.** DDD помогает разделить ответственность за данные и бизнес-правила; DFD показывает, куда эти данные идут и где проходят границы доверия. Это разные инструменты.
>
> **Язык:** русский · [English edition](../../../EN/docs/architecture/02-ddd-and-dfd.md) · [Словарь сокращений](../ABBREVIATIONS.md). Технические расчёты и открытые вопросы ниже сохраняют исходные значения.


**Статус:** проект дизайна, не описание существующего кода. **Источник:** тестовое задание Brokeree, с. 1–3. **Смежные документы:** [IR-001](01-incident-remediation.md), [варианты размещения](03-variants-selfhosted-hybrid.md), [SDD](../../specs/001-hosted-foundation/spec.md).

## 1. Где помогает DDD и где он не нужен

**DDD применяем к границам домена и ответственности кода**: кто владеет событиями активности, политикой организации, категоризацией, AI-отчётами. DDD **не** объясняет сам по себе VPC, AWS-аккаунты или VPN. Для них используем C4 Deployment, AWS diagrams и DFD. На данном этапе — **логические bounded contexts внутри модульного монолита**, не обязательные отдельные микросервисы. Выделение процессов ingestion и workers требует изменений TempCore и отдельного PoC.

### Предлагаемые bounded contexts

| Контекст | Назначение | Владеет данными / правилом | Граница |
| --- | --- | --- | --- |
| **Tenant & Access** (generic) | Корпоративный tenant, членство, доступ к операциям | Связь пользователя/агента с tenant, роли | Tenant идентифицирует сервер по токену, не доверяем полю payload |
| **Activity Collection** (supporting) | Получение и подтверждение пачек | Контракт агента, валидация, idempotency key, факт приёма | Возвращает durable ACK, **не обещая** сформированный отчёт |
| **Activity Ledger** (supporting) | Ведение проверяемой истории активности | Сырые события, sequence/timestamp, дедупликация, retention | Принимает события асинхронно, владеет SQL записью |
| **Insights & Categorization** (core) | Бизнес-значимая категоризация и агрегаты | Категории, правила времени, агрегаты, версия классификации | Не владеет приёмом от агентов |
| **AI Reports** (core) | Сводка рабочего дня, детекция переработок | Запросы/состояние отчёта, шаблоны, квоты LLM | Зависит от внешнего LLM, но не блокирует ingestion |
| **Subscription & Quotas** (future / generic) | B2C freemium и лимиты | Политика использования, тарифные ограничения | Не реализуем полный биллинг в hosted B2B pilot |

**Ubiquitous language:** Tenant, Desktop Agent, Activity Event, Batch, Activity Report, Hosted Pilot. См. [словарь](../GLOSSARY.md). Названия контекстов — предложения; точных границ исходного кода TempCore мы не видели.

### Где проходят границы процессов

Рекомендовано три deployable workload после рефакторинга:
1. **Ingestion:** небольшой HTTP процесс без состояния, server-side tenant binding, лимиты, durable queue.
2. **Web / TempCore:** кабинет и API чтения, минимальные DB соединения; при недоступности БД честная ограниченная деградация.
3. **Consumers + AI workers:** асинхронная запись и отчёты, раздельные лимиты и health checks.

Это **технические deployment boundaries**, не обязательное отображение «1 bounded context = 1 микросервис». Можно сохранить общую библиотеку доменных моделей и независимо масштабировать процессы.

## 2. C4 Context — внешние участники

```mermaid
flowchart LR
  USER["Сотрудник / Пользователь"] --> DESK["Desktop-агент"]
  USER --> WEB["Веб-кабинет"]
  ADMIN["Администратор организации"] --> WEB
  DESK -->|HTTPS: события| SYS["Hosted TempCompany"]
  WEB -->|HTTPS: чтение| SYS
  SYS -->|Запрос суммаризации без лишних PII| LLM["Внешний LLM API"]
  OPS["DevOps / .NET / On-call"] -->|Диагностика, деплой, incident response| SYS
```

## 3. DFD Level 0 — данные и границы доверия

```mermaid
flowchart LR
  subgraph OUT["Внешний мир — недоверенная сеть"]
    A["E1: Desktop-агент"]
    U["E2: Пользователь веб-кабинета"]
    L["E3: Внешний LLM API"]
  end
  subgraph TRUST["Доверенная среда hosted — граница tenant + сервисных идентичностей"]
    P1["P1: Авторизация / приём"]
    Q[("D1: Durable queue")]
    P2["P2: Дедупликация / запись"]
    DB[("D2: MySQL активности / отчёты")]
    P3["P3: Web read API"]
    CACHE[("D4: Redis cache / short-lived quotas")]
    P4["P4: AI Report Job"]
    BK[("D3: Backup / archive")]
  end
  A -->|"T1: TLS; токен, batch, event IDs, окна/URL"| P1
  P1 -->|"T2: проверенный tenant + durable write"| Q
  Q -->|"T3: at-least-once"| P2
  P2 -->|"T4: SQL commit"| DB
  U -->|"T5: TLS + user session"| P3
  P3 -->|"Tenant-scoped read cache"| CACHE
  CACHE -.->|"cache miss/timeout → bounded DB fallback"| DB
  P3 -->|"Авторитетные tenant-scoped чтения"| DB
  DB -->|"T6: разрешённые минимизированные данные"| P4
  P4 -->|"T7: внешний API, privacy boundary"| L
  L -->|"T8: текст отчёта"| P4
  P4 --> DB
  DB -.->|"Шифрование / retention"| BK
```

**Граница T7 наиболее опасна для privacy:** URL и заголовки окон могут содержать персональные, коммерческие и конфиденциальные данные. Отправка полных необезличенных событий во внешний LLM **не разрешается автоматически**. Нужны правовое основание, минимизация payload, условия DPA/retention, регион провайдера, одобрение владельца; иначе AI-job должен не запускаться либо использовать безопасную агрегацию.

## 4. DFD Level 1 — два важных сценария отказа

```mermaid
sequenceDiagram
    participant A as Desktop Agent
    participant I as Ingestion
    participant Q as Durable Queue
    participant C as Consumer
    participant M as MySQL
    A->>I: Batch(idempotency key)
    I->>I: Auth, tenant binding, size/quota
    I->>Q: Save(batch)
    alt Durable save confirmed
      Q-->>I: ACK
      I-->>A: 202 Accepted (ingested, not processed)
      Q->>C: Deliver(batch)
      C->>M: Atomic insert/upsert
      alt SQL commit succeeded
        M-->>C: Commit
        C-->>Q: Delete/ACK message
      else DB unavailable
        M--xC: Timeout / error
        C->>C: Backoff and retain message
        Q->>C: Retry later
      end
    else Queue refused or unreachable
      Q--xI: Failure
      I-->>A: Non-2xx, Retry-After (if possible)
    end
```

**Контракт ACK нельзя считать существующим:** агент и TempCore сегодня единый коробочный продукт; нужно проверить, умеет ли агент повторять с тем же ID, не разрушая ordering и local persistence.

## 5. Информационные активы и зоны риска

| Актив / переход | Риск | Контроль |
| --- | --- | --- |
| Desktop-агент → ingress | Подмена tenant, flood, replay | mTLS/токен (выбрать по реальному агенту), server tenant binding, rate/batch limits, idempotency |
| Queue → SQL | Дубли, неверный порядок, poison message | Uniqueness constraint, bounded consumers, DLQ, контроль lag |
| DB → web | Пересечение организаций | Tenant-scoped queries и negative integration tests |
| DB → LLM | Утечка PII/коммерческой тайны | Минимизация, разрешения, контроль поставщика и логирования |
| DB → backup/архив | Долгоживущие конфиденциальные данные | Шифрование, ключи, separate failure domain, retention/deletion policy |
| Production → Dev/QA | Утечка через настоящие дампы | Только синтетика или проверенное обезличивание; никаких копий ключей |
| Cloud ↔ офис по VPN | Латеральное перемещение и обход изоляции | Сегментация routes, firewall, короткоживущие identity, запрет prod route по умолчанию |

### Redis как инфраструктурный read model, не bounded context

Redis не образует самостоятельный доменный контекст. Сервис Insights/Activity Ledger остаётся владельцем истины в MySQL, а Redis содержит tenant-scoped короткоживущие агрегаты с TTL, versioned keys и invalidation после SQL commit. При ошибке Redis доступ к SQL ограничен по concurrency и circuit breaker, иначе cache stampede воспроизведёт понедельничное истощение соединений. Ни ACK, ни idempotency, ни durable DLQ не зависят от Redis.

**Cloud CI/CD:** GitHub Actions OIDC в AWS, on-prem TeamCity для self-service deploy/rollback существующих Dev/QA/Demo с S1. **DB контракты:** Expand/Migrate/Switch/Contract с N−1/N совместимостью — это отдельный инфраструктурный/данный acceptance gate. [Документ реализации](09-github-actions-and-db-migrations.md).

## 6. Что сознательно не проектируем

Нет оснований внедрять Service Mesh, Kafka, Event Sourcing, отдельную команду платформенных микросервисов или распределённый GraphQL. Пока нет фактического SQL-профиля и RPS, расширение количества компонентов увеличивает область эксплуатационного риска. DDD помогает назвать ownership и контракт, но **не является целью само по себе**.

**Открытые вопросы:** точный контракт .NET TempCore и агента, версии клиента, GDPR/retention, allowed LLM payload, реальный tenant isolation model. Предложенные контексты имеют статус DRAFT.


## 7. Граница DDD для технической диагностики (не новый бизнес-контекст)

**Desktop diagnostics и GenAI telemetry — cross-cutting infrastructure concern**, а не ещё один доменный журнал Activity Ledger. Их нельзя использовать для восстановления пользовательской истории активности, оплачиваемой бизнес-логики или контроля поведения сотрудников.

**Два DFD-потока:** бизнес-данные Desktop Agent → Ingestion → Queue → MySQL; отдельно ограниченные технические ошибки и агрегаты Desktop Agent → Diagnostics API → private Collector → Metrics/Logs/Traces. В AI Reports на сервере instrument provider/model/tokens/cost; raw prompts/outputs запрещены по умолчанию. Корреляция проходит по stable batch_id и безопасному trace context, но не даёт прав доступа.

**Реальные диаграммы, S0–S5 и acceptance:** [OBS-CLIENT-001](12-client-and-ai-observability.md), [SDD TC-029—032](../../specs/001-hosted-foundation/spec.md). **Никаких client AI reasoning/tool traces:** локальная LLM в исходном задании не заявлена.
