# SDD-спецификация: фундамент hosted B2B

> **Сначала о главном.** Это проверяемые требования [TC-001](spec.md#tc-001)—[TC-036](spec.md#tc-036). Каждое связано с наблюдаемым результатом, негативным сценарием и способом проверки.
>
> **Язык:** русский · [English edition](../../../EN/specs/001-hosted-foundation/spec.md) · [Словарь сокращений](../../docs/ABBREVIATIONS.md). Смысл тестов и ограничения исходной версии не меняются.


**Состояние:** DRAFT / на рассмотрении. **Источник:** вымышленное задание TempCompany. **Версия:** 2026-12-01. **Область:** hosted-пилот и эксплуатационная готовность, не полноценный B2C.  
**Основание:** [PRD-01](../../docs/prd/01-hosted-b2b.md), [PRD-02](../../docs/prd/02-production-readiness.md). **Дизайн:** [plan.md](plan.md). **Задачи:** [tasks.md](tasks.md).

> Формулировки «ДОЛЖНА» ниже означают **предлагаемые критерии реализации после согласования**, а не уже одобренные обязательства TempCompany. Открытые решения — в [QUESTIONS.md](../../docs/QUESTIONS.md). Техническое выполнение и тесты не проводились.

## Общие соглашения

**Участники:** desktop-агент, API приёма, обработчик событий, веб-клиент, фоновые AI-задания, оператор.  
**Tenant:** из серверно проверенной идентичности, не из недоверенного параметра пользователя.  
**Семантика:** at-least-once для доставки, идемпотентность результата в БД. Успешный HTTP-ответ после durable write; конкретный контракт/статус ответа определяет разработка совместно с клиентскими приложениями.  
**Условия отказа:** когда очередь недоступна/заполнена, API отказывает, не обещая сохранения; агент должен поддерживать безопасные повторные попытки (требуется проверка).  
**Необязательные реализации:** выбор AWS/RabbitMQ, формат API и имена таблиц не являются требованиями к поведению.

## Пилотная функциональность

<a id="tc-001"></a>
### TC-001 — Аутентификация и приём пачки событий

Система ДОЛЖНА проверять полномочия агента и принадлежность tenant до приёма события.

- **Дано:** действующая идентичность агента организации A и корректная пачка.
- **Когда:** агент отправляет пачку.
- **Тогда:** система авторизует запрос от лица организации A и принимает пачку к долговременному сохранению.
- **Негативный сценарий:** идентичность поддельная, отозвана или принадлежит B при попытке записи для A.
- **Тогда:** запрос отклоняется без записи в данные A; событие отказа безопасно журналируется.
- **Оракул проверки:** API contract/integration test + проверка изоляции на реальной тестовой БД.

<a id="tc-002"></a>
### TC-002 — Честное подтверждение

Система ДОЛЖНА отвечать успехом только после долговременного сохранения пачки.

- **Дано:** очередь доступна; сеть/сервис работает.
- **Когда:** API отправляет корректную пачку в очередь и получает durable acknowledgement.
- **Тогда:** только после этого агент получает подтверждение принятия.
- **Негативный сценарий:** очередь недоступна, переполнена или запись не подтверждена.
- **Тогда:** API возвращает неуспех, а не 2xx; без ложного обещания доставки.
- **Оракул:** интеграционный тест с имитацией отказа очереди и проверкой записей.

<a id="tc-003"></a>
### TC-003 — Идемпотентная повторная доставка

Система ДОЛЖНА исключать дубли итоговых событий при повторной доставке.

- **Дано:** пачка с повторяемыми идентификаторами (tenant, agent, event/batch id) уже была обработана.
- **Когда:** агент повторно присылает пачку после потерянного ответа или queue redelivery.
- **Тогда:** новые дубли событий не создаются; ранее не принятые уникальные события могут быть дозаписаны.
- **Оракул:** число уникальных строк/агрегатов в БД не увеличивается от равнозначного повтора; транзакционный тест.

<a id="tc-004"></a>
### TC-004 — Чтение истории и отчётов

Система ДОЛЖНА показывать только данные, доступные текущему пользователю в его tenant.

- **Дано:** пользователь A и данные пользователей A и B.
- **Когда:** пользователь A просит историю и отчёты.
- **Тогда:** доступны лишь авторизованные записи A в пределах прав пользователя.
- **Негативный сценарий:** запрос чужого tenant/id или пересекающиеся внешние идентификаторы.
- **Тогда:** данные B не раскрываются, включая через индексы/кэш/фоновые API.
- **Оракул:** отрицательный тест доступов и проверки всех read endpoints.

<a id="tc-005"></a>
### TC-005 — Независимость AI-отчётов

Система ДОЛЖНА выполнять AI-отчёты вне критического пути синхронного приёма.

- **Дано:** внешний LLM API задерживается, ошибается или исчерпал квоту.
- **Когда:** поступают новые агентские пачки и открывается веб-кабинет.
- **Тогда:** ingestion не блокируется из-за LLM; статус отчёта и ошибки отслеживаются отдельно.
- **Оракул:** fault injection LLM (timeout/429/5xx), проверка ingestion и dashboard.

<a id="tc-006"></a>
### TC-006 — Обработка при недоступности MySQL

Система ДОЛЖНА временно буферизовать подтверждённые пачки, пока доступна долговременная очередь и её вместимость.

- **Дано:** MySQL недоступна 15–20 минут; очередь и API доступны.
- **Когда:** агенты продолжают отправлять пачки в пределах согласованной нагрузки.
- **Тогда:** подтверждённые сообщения остаются в очереди; после восстановления обработчики очищают backlog, не создавая дублей.
- **Если:** очередь достигает лимита сохранения.
- **Тогда:** система прекращает подтверждать новые пачки и уведомляет оператора.
- **Оракул:** тест отказа + сравнение множества подтверждённых идентификаторов с итоговой БД.

<a id="tc-007"></a>
### TC-007 — Изоляция организаций

Каждая операция чтения, записи и фоновой обработки ДОЛЖНА применить tenant-scoped авторизацию и ключи.

- **Дано:** минимум две организации с повторяющимися внешними идентификаторами агентов/событий.
- **Когда:** выполняются ingestion, retries, отчёт и поиск.
- **Тогда:** записи и отчёты не пересекаются между tenants.
- **Оракул:** интеграционный multi-tenant набор тестов + ручная проверка договорённого набора доступов.

<a id="tc-008"></a>
### TC-008 — Ограниченный запуск

Команда ДОЛЖНА иметь возможность включить hosted-пилот для согласованного списка организаций, остановить расширение и наблюдать прогресс.

- **Дано:** состояние pilot и наблюдаемость готовы.
- **Когда:** разрешённая организация подключается.
- **Тогда:** её активность обрабатывается; неразрешённая организация не подключается без явного решения.
- **Оракул:** e2e проверка allowlist/feature gate и действия остановки расширения.

<a id="tc-009"></a>
### TC-009 — Коробочная поставка

Договорённые контракты on-prem выпуска ДОЛЖНЫ оставаться работоспособными при доработке hosted-пути.

- **Дано:** базовые версии desktop-агента и коробочного TempCore.
- **Когда:** выпускается hosted-версия и проверяется регрессионный набор.
- **Тогда:** зафиксированные операции коробочной установки не ломаются; breaking changes требуют отдельного решения.
- **Оракул:** совместимый contract test. Набор поддерживаемых версий пока **UNKNOWN**.

## Эксплуатация, безопасность и восстановление

<a id="tc-010"></a>
### TC-010 — Воспроизводимый релиз

- **Дано:** утверждённый immutable build и проверенная инфраструктурная конфигурация.
- **Когда:** release owner разрешает production deployment.
- **Тогда:** pipeline выполняет развёртывание без ручного RDP, фиксирует версию, делает health checks и допускает rollback кода.
- **Негативный сценарий:** ошибочная/несовместимая миграция БД.
- **Тогда:** pipeline останавливается; автоматический rollback схемы не обещается.
- **Оракул:** полная репетиция deployment/rollback.

<a id="tc-011"></a>
### TC-011 — Согласованность окружений и защита тестовых данных

- **Дано:** Dev, QA и Demo окружения.
- **Когда:** сравниваются конфигурации и данные.
- **Тогда:** отклонения выявляются; реальные необезличенные дампы клиентов и production secrets не присутствуют на non-prod.
- **Оракул:** drift/security scan с протоколом исправлений и контрольной выборкой.

<a id="tc-012"></a>
### TC-012 — Наблюдаемость и алерты

- **Дано:** нагрузка приближается к DB connection saturation или возраст очереди растёт.
- **Когда:** превышен утверждённый порог метрики.
- **Тогда:** на дежурного приходит сигнал с dashboard, runbook и идентификатором компонента.
- **Оракул:** синтетическое срабатывание + доказательство доставки; пороги ещё **UNKNOWN**.

<a id="tc-013"></a>
### TC-013 — Восстановление MySQL

- **Дано:** потеря основного экземпляра/VM.
- **Когда:** оператор выполняет restore из независимой копии и журнала изменений.
- **Тогда:** документируются реальные RTO, RPO и наличие расхождений с очередью; восстановление не выполняется только «по инструкции на бумаге».
- **Оракул:** drill на изолированной среде; рабочие цели RTO ≤1 ч, RPO ≤15 мин ещё не утверждены.

<a id="tc-014"></a>
### TC-014 — Секреты и минимальные полномочия

- **Дано:** приложение, pipeline и инженер.
- **Когда:** они запрашивают доступ к БД/LLM/API.
- **Тогда:** права выдаются по назначению; ключи не копируются в общих конфигурациях или логах; проводится ротация старых секретов.
- **Оракул:** отрицательный permission test, сканирование и журнал ротации.

<a id="tc-015"></a>
### TC-015 — Инцидентный порядок

- **Дано:** incident drill «понедельничная синхронизация + DB saturation».
- **Когда:** SLA-порог пересечён.
- **Тогда:** назначенный on-call видит метрики, диагностирует источник, эскалирует по карте владельцев и выполняет runbook без догадок через RDP.
- **Оракул:** протокол учения, время обнаружения и восстановления.

<a id="tc-016"></a>
### TC-016 — Отчётность о стоимости

- **Дано:** запущенные pilot workloads.
- **Когда:** product owner анализирует расходы.
- **Тогда:** отдельно показаны инфраструктура, хранение/бэкапы, сеть, мониторинг, LLM и трудозатраты поддержки.
- **Оракул:** ежемесячный отчёт с привязкой к нагрузке и tenant; порог бюджета на утверждение.

<a id="tc-017"></a>
### TC-017 — Честная деградация при переполнении

- **Дано:** consumers остановлены, backlog достигает операционного предела.
- **Когда:** очередь больше не может долговременно принимать события.
- **Тогда:** ingestion отклоняет новые запросы вместо ложного успеха; агенты повторяют отправку по согласованному контракту; алерт поступает владельцу.
- **Оракул:** fault-injection тест до насыщения очереди и фиксация повторных запросов.

## Дополнительные инфраструктурные требования для стадий 1–5

**Статус:** предложены в расширении System Design от 01.12.2026; требуют согласования владельца. Старые [TC-001](spec.md#tc-001)—[TC-017](spec.md#tc-017) не изменяются.

<a id="tc-018"></a>
### TC-018 — Capacity planning на реальной модели нагрузки

- **Дано:** 1 млн событий/ч как исходная оценка и отсутствие измерений batch/concurrency.
- **Когда:** архитектор выбирает размеры ingress, DB, очереди и лимиты.
- **Тогда:** расчёт отдельно показывает events/s, batches/s, размер события, p95 batch, concurrent agents, burst и storage/retention; результат подтверждён нагрузочным тестом с воспроизводимыми данными.
- **Негативный сценарий:** 278 events/s трактуются как 278 HTTP RPS без подтверждения размера batch. **Тогда:** capacity review не принимается.

<a id="tc-019"></a>
### TC-019 — Workload-aware autoscaling без перегрузки DB

- **Дано:** повышается трафик API или очередь событий.
- **Когда:** срабатывает autoscaling.
- **Тогда:** ingress/web scale-out основан на измеренном RequestCountPerTarget/batches per target, consumers — на backlog per worker и лимитах MySQL; deployment сохраняет N-1 capacity и max budget cap.
- **Негативный сценарий:** MySQL connections насыщены. **Тогда:** consumers не масштабируются бесконтрольно, применяется backpressure, приходит alert.

<a id="tc-020"></a>
### TC-020 — Защита внешнего API и origin от обхода

- **Дано:** публичная точка входа через Cloudflare или AWS WAF и ALB.
- **Когда:** злоумышленник вызывает origin напрямую либо подделывает forwarded-IP/tenant.
- **Тогда:** при Cloudflare-пути origin ограничен подтверждённой Cloudflare identity/allowlist; API проверяет tenant; WAF rate rules не требуют интерактивного CAPTCHA от desktop-агента; ложная блокировка проверяется.
- **Оракул:** origin bypass, bad-token и rate abuse e2e; выбранная платформа должна быть явно указана.

<a id="tc-021"></a>
### TC-021 — Проверяемые DevSecOps gates

- **Дано:** pull request с утекшим секретом, критичной уязвимостью зависимости, открытой DB или опасным IAM.
- **Когда:** pipeline выполняет secret scan, SAST C#/.NET, SCA NuGet/transitive, IaC policy, SBOM, DAST staging перед prod.
- **Тогда:** релиз блокируется до устранения или документированного risk acceptance с expiry; проверка не может считаться успешной при недоступности сканера.
- **Оракул:** набор преднамеренно небезопасных PR/test fixtures и доказательство блокировки.

<a id="tc-022"></a>
### TC-022 — Multi-account governance и incident evidence

- **Дано:** AWS Management/Security/LogArchive, отдельный Staging account на S1/S2, отдельный Production account с S3; **Network/VPN account необязателен**, Client VPN SAML Entra в staging, когда он нужен.
- **Когда:** инженер из staging или через офисную VPN пытается получить production DB/SSM доступ, либо удаляет org audit.
- **Тогда:** доступ заблокирован соответствующими IAM/SCP/routes; CloudTrail management audit и GuardDuty findings поступают в security account с назначенным owner.
- **Оракул:** negative IAM/network tests и synthetic security finding; cloud services ещё не запущены.

<a id="tc-023"></a>
### TC-023 — Well-Architected, FinOps и controlled B2C ramp

- **Дано:** staged B2B pilot переходит к B2C cohorts.
- **Когда:** команда разрешает следующий rollout.
- **Тогда:** проверены 6 pillars Well-Architected (gap log, owner, evidence), latest capacity report, SLO/error budget, backup/DR, edge/security gates и actual cost forecast включая Cloudflare/WAF, GuardDuty, RDS, LLM и поддержку; превышение approved cap блокирует расширение.
- **Оракул:** ежемесячный gate-check, cost report и зафиксированное решение владельца; документация без испытаний не считается PASS.

**Связанные детальные материалы:** [Capacity](../../docs/architecture/00-capacity-and-system-design-checklist.md), [Observability](../../docs/architecture/05-observability-autoscaling.md), [Security](../../docs/architecture/06-security-devsecops.md), [Well-Architected](../../docs/architecture/07-aws-well-architected-review.md), [12-месячный Roadmap](../../docs/roadmap/00-year-plan.md).

## Дополнительные требования к Identity, Redis, CI/CD и Observability

**Статус:** предложены кандидатом в ходе уточнения решения. Не подтверждены вымышленным заказчиком. Маркировка строго по PDF: A=paid (A1 Self-hosted OSS с платной поддержкой, A2 Hybrid AWS), B=strict OSS со своим inference, без внешнего managed LLM.

<a id="tc-024"></a>
### TC-024 — Microsoft Entra ID SAML для инженерного Client VPN

- **Дано:** S2 Staging account с AWS Client VPN и IAM SAML provider **в этом же аккаунте**; Entra ID с MFA/Conditional Access, группа stage engineers, VPC target subnet association без обязательного TGW.
- **Когда:** сотрудник из разрешённой группы входит и пытается подключиться к staging.
- **Тогда:** SAML federation разрешает доступ к staging private CIDR через Client VPN authorization rules, target network association, routes и SG; **TGW не требуется для одной staging VPC**. Production CIDR не маршрутизируется, SAML-вход не даёт AWS IAM прав.
- **Негативный сценарий:** revoked identity, чужая группа или прямой запрос к prod DB/Redis. **Тогда:** auth/route отказывают, событие аудируется.
- **Оракул:** positive/negative SSO+network tests; Site-to-Site IPsec использует PSK/сертификаты, НЕ SAML.

<a id="tc-025"></a>
### TC-025 — Cloud CI/CD через GitHub Actions OIDC

- **Дано:** одобренный immutable artifact/digest и GitHub Environments staging/production.
- **Когда:** CI запускает staging и затем approved production rollout.
- **Тогда:** GitHub Actions assume роль AWS через OIDC/STS только в нужном аккаунте, не хранит static AWS keys, проверяет smoke, compatibility и SLO; prod получает тот же digest; rollback бинаря безопасен.
- **Негативный сценарий:** untrusted repo/environment, нарушенная IAM trust, неуспешная миграция. **Тогда:** prod deploy блокируется.
- **Оракул:** тест OIDC deny/allow, artifact digest equality, deployment+rollback drill, CloudTrail evidence.

<a id="tc-026"></a>
### TC-026 — Redis в A1/A2/B без потери целостности

- **Дано:** Redis cache/quotas (Self-host Redis OSS 8 AGPLv3; Hybrid AWS ElastiCache Redis OSS).
- **Когда:** web читает tenant-scoped агрегат, и Redis primary теряется/кэш очищается.
- **Тогда:** TTL/versioned cache keys/tenant-scoped доступ, failover или guarded MySQL fallback; подтверждённые события не теряются, SQL не получает connection storm.
- **Негативный сценарий:** попытка использовать Redis как единственный durable queue/idempotency store. **Тогда:** архитектурный gate FAIL.
- **Оракул:** Redis failover, cache stampede/load, cross-tenant collision и DB connection-budget tests.

<a id="tc-027"></a>
### TC-027 — Backward-compatible MySQL migrations

- **Дано:** версия приложения N−1 и N, расширенная схема S+1.
- **Когда:** выполняются EXPAND → MIGRATE → SWITCH и отдельный поздний CONTRACT.
- **Тогда:** обе версии совместимы со схемой S+1 в окне rollout, backfill идемпотентен, код N можно откатить без SQL downgrade; Redis cache invalidation/version bump согласованы.
- **Негативный сценарий:** DROP/RENAME в одном релизе с новым кодом, долгие locks в бизнес-пик. **Тогда:** migration gate блокирует prod.
- **Оракул:** compatibility matrix old/new app × schema, rollback drill, backfill restart, migration lock/lag telemetry.

<a id="tc-028"></a>
### TC-028 — Golden Signals и пользовательские SLO

- **Дано:** ingestion, queue→DB, web+Redis, AI, Client VPN и GitHub Actions deployment.
- **Когда:** искусственно внесены latency, errors, traffic burst и saturation.
- **Тогда:** четыре Golden Signals (Latency, Traffic, Errors, Saturation) измерены для каждого критического пути, алерты основаны на SLO/error-budget burn с согласованным окном и доставлены назначенным владельцам.
- **Негативный сценарий:** Redis miss storm перегружает DB при живых HTTP targets. **Тогда:** DB saturation/circuit breaker срабатывает, пользовательское ухудшение отображается в SLO.
- **Оракул:** synthetic alert routing, load/fault injection, dashboard screenshots, post-incident measurements.

**Подробные спецификации:** [VPN SAML](../../docs/architecture/08-identity-and-vpn.md), [GitHub Actions и миграции](../../docs/architecture/09-github-actions-and-db-migrations.md), [Redis](../../docs/architecture/10-redis-role-and-failure.md), [Golden Signals](../../docs/architecture/05-observability-autoscaling.md).

## Клиентская диагностика, distributed tracing и GenAI

**Статус:** проектное расширение, не факты исходного PDF. **Архитектура и стадии:** [OBS-CLIENT-001](../../docs/architecture/12-client-and-ai-observability.md). Только S2 — AWS Staging; S3 — первый ограниченный production pilot. [TC-029](spec.md#tc-029)—[TC-032](spec.md#tc-032) не означают, что в S0 уже есть новый telemetry backend.

<a id="tc-029"></a>
### TC-029 — Безопасная диагностика desktop-агента

- **Дано:** агент без сети, зависший или заполненный локальный diagnostics ring-buffer; клиент отправляет бизнес-события через существующий агентский буфер.
- **Когда:** diagnostics export не работает или буфер диагностики превышает заданный лимит.
- **Тогда:** основная activity-tracking функция и retries не блокируются; low-priority диагностические данные ограниченно теряются, а бизнес-события сохраняются согласно отдельному продуктовому контракту. Логи содержат технические error codes, durations, queue depths, версии, но **не** URL/заголовки окон/токены.
- **Негативный сценарий:** клиент пытается передать произвольный файл/stack trace с чувствительными данными. **Тогда:** diagnostics API отказывает/redacts и не записывает raw payload.
- **Оракул:** DO-01/DO-03; измерение CPU, памяти, сети/батареи; unit tests с offline и redaction.

<a id="tc-030"></a>
### TC-030 — Корреляция клиентского запроса со сквозной серверной трассой

- **Дано:** синтетическая пачка, повторная попытка отправки и серверные Ingestion, SQS, Consumer и MySQL.
- **Когда:** клиент передаёт валидный \`traceparent\` или сервер создаёт собственный безопасный корневой trace.
- **Тогда:** существует проверяемая корреляция client attempt, batch_id, ingress, queue, consumer и SQL commit; SQS использует поддерживаемый trace context/Span Link, retries создают новые spans, но сохраняют stable batch_id.
- **Негативный сценарий:** клиент передаёт чужие/некорректные \`traceparent\`, \`tracestate\`, baggage или пытается через них получить чужую диагностику. **Тогда:** контекст sanitizes/drops, доступ определяется серверной аутентификацией, трассы не содержат персональных данных.
- **Оракул:** DO-02/DO-04, integration + adversarial header tests в S2.

<a id="tc-031"></a>
### TC-031 — Наблюдаемость серверной генерации AI-отчётов

- **Дано:** AI worker выполняет отчёт через внешнюю LLM, возможны throttling, timeout и retry.
- **Когда:** отчёт успешно завершён, не успел к deadline или LLM вернула ошибку.
- **Тогда:** видны версия prompt template, provider/model, latency, request outcome, input/output token usage, затраты, retry count и readiness. Ошибки LLM не препятствуют приёму бизнес-событий.
- **Негативный сценарий:** стандартная instrumentation пытается записать полный prompt/response, raw URL/окна или другие личные данные. **Тогда:** telemetry redaction/filter блокирует содержание, кроме отдельно утверждённого безопасного synthetic evaluation.
- **Оракул:** DO-06, fake LLM provider 429/5xx, проверка метрик и payload privacy.

<a id="tc-032"></a>
### TC-032 — Privacy, отказоустойчивость и стоимость диагностического контура

- **Дано:** отдельный \`/api/diagnostics\` за существующим edge/ALB в S2/S3, внутренний Collector и ограниченная telemetry backend; 100k агенты — лишь гипотетический стресс-профиль S5.
- **Когда:** diagnostics gateway недоступен, подделан tenant или клиент превышает квоту, а также при массовой когорте агентов.
- **Тогда:** Collector не доступен из интернета напрямую; telemetry rate/size/retention quotas и server-derived tenant enforced; все данные проходят allowlist/redaction; бизнес ACK не зависит от Collector. Отчёт показывает diagnostics requests, payload bytes, trace storage и стоимость per 1k agent-days.
- **Негативный сценарий:** telemetry увеличивает high-cardinality метрики, создаёт вторую историю активности или заставляет масштабировать бизнес-consumers. **Тогда:** security/cost gate FAIL.
- **Оракул:** DO-01/DO-02/DO-03/DO-05/DO-07; stage-aware security, failure and load tests.

**Владельцы:** клиентская команда, .NET backend, DevOps/platform, privacy/security reviewer и product owner. **Статус реализации:** NOT IMPLEMENTED / NOT TESTED. Открытые решения retention, lawful basis, SDK и telemetry platform требуют approval.

## Дополнительные критерии выбора A1 / A2 / B, лицензий и модели OSS-доходов

**Источник:** PDF работодателя задаёт **два режима** A (платные сервисы) и B (полностью OSS); A1/A2 и монетизация B — **архитектурное предложение**, не выданное заказчиком требование. Ни один критерий не выполнен в runtime.

<a id="tc-033"></a>
### TC-033 — Правильная классификация A1, A2, B и переходов S0–S5

- **Дано:** исходные 4 VM и три проектных реализации A1/A2/B.
- **Когда:** архитектор утверждает design/release/stage gate.
- **Тогда:** A1 использует OSS runtime на своих VM и оплачиваемые DBA/backup/on-call/edge/внешний LLM; A2 использует AWS managed RDS/SQS/ElastiCache/EC2/GHA и внешний LLM; B использует строго self-managed OSS VM и OSS CI/OpenTofu/WAF/IdP/Redis и **локальный OSS LLM**. На S0 нет hosted, S1 нет production runtime, S2 staging, S3 small B2B pilot, S4/S5 B2C по capacity gates.
- **Негативный тест:** документ или план называет A=OSS, B=AWS, размещает managed LLM или GitHub Actions SaaS в strict B, показывает production на S1 либо считает external paid SLA частью B. **Тогда:** design review FAIL до согласования.
- **Доказательство:** stage architecture matrix, license inventory, ADR, инженерный PoC и approval.

<a id="tc-034"></a>
### TC-034 — Full-OSS feasibility и разделение OSS-монетизации от TCO

- **Дано:** претензия «полностью Open Source» и бизнес-задача freemium/поддержки.
- **Когда:** принимается B pilot или B2C-модель.
- **Тогда:** проверены Linux/.NET portability, каждый обязательный runtime/CI/IaC/VPN/WAF/Redis лицензия и правомерность использования, а для AI — OSS model serving + лицензия **самой модели**/driver/runtime и measured GPU/CPU cost+quality. Если TempCore должен стать Open Source, есть письменное решение правообладателя и стратегия публикации. До этого B помечен BLOCKED.
- **Тогда:** отдельно показаны *платные услуги, продаваемые клиенту* (support 8×5/24×7, внедрение, миграция, обучение, freemium) и *издержки B* (VM, люди/on-call, DB/queue/cache и local inference), расчётная gross margin. Revenue scenarios отмечены гипотезами, они не доказательство окупаемости.
- **Негативный тест:** лицензия source-available/модель только open-weights принимается за OSS, внешний LLM API или managed DB остаётся в B, revenue поддержки вычитается из эксплуатационных расходов без фактических продаж. **Тогда:** критерий не пройден.
- **Доказательство:** OSI-compatible license inventory, model serving PoC, workload benchmarks, unit-economics sheet, product owner approval.

**Архитектурный reference:** [ARCH-OPTIONS-002](../../docs/architecture/13-paid-options-and-oss-economics.md), [ARCH-STAGES](../../docs/architecture/11-stage-aware-architecture.md), [FinOps](../../docs/finops/2026-12-cost-model.md), [план по стадиям](../../docs/roadmap/00-year-plan.md).

## Уточнения ревью: текущая поставка и объективный gate hosted

<a id="tc-035"></a>
### TC-035 — Self-service Windows Dev/QA/Demo до AWS

- **Дано:** исходные Windows VM, TeamCity artifact, Jira/RDP ожидание 1–2 дня.
- **Когда:** Dev инициирует свой deploy, QA выбирает проверенную сборку, Demo owner утверждает окно.
- **Тогда:** TeamCity разворачивает immutable artifact с конфигурацией стенда, проверяет smoke, ведёт audit и откатывает к предыдущей совместимой версии; роль QA не может менять Dev/Demo/Prod. Jira не требует ручного RDP исполнителя.
- **Оракул S1:** QA самостоятельно install и rollback одной сборки; negative RBAC, failure/smoke tests; lead time от artifact ready до healthy environment сравнивается с baseline 1–2 дня. NOT RUN. [Процесс](../../docs/architecture/14-legacy-windows-delivery.md).

<a id="tc-036"></a>
### TC-036 — Исторический RCA и воспроизводимый fault gate

- **Дано:** клиентский инцидент уже завершён; часть доказательств может быть утрачена.
- **Тогда S0:** симптом, гипотезы, evidence/confidence и неизвестное записаны, P0 privacy/rotation/restore закрыты; отсутствие старых логов не блокирует S1.
- **Когда S2:** synthetic burst с известными IDs и повторами, MySQL down 15–20 мин.
- **Тогда:** ACK только после durable enqueue; после восстановления сверяем ACK IDs с MySQL, нет пропусков/дублей в этом тесте, backlog drain до согласованного порога, alert назначенному дежурному. Переполнение — явный неуспех, PITR/replay отдельно. NO-GO S3 при провале. NOT RUN.

## Тестовый профиль и ограничения

- **Базовый тест:** 1 млн событий за час в выбранной модели batch/concurrency; также отдельный тест бурстов, а не подмена events/s числом HTTP RPS.
- **Обязательные сбои:** MySQL 15–20 мин down, LLM 429/timeout, перезапуск consumer/API, poison message/DLQ, секрет недоступен, backup/restore.
- **Не определены:** p95/p99 latency, допустимый возраст backlog, RTO/RPO/SLO как коммерческие обязательства, data residency/retention, точный контракт агента и Linux-совместимость TempCore. Они перечислены в реестре вопросов и не считаются утверждёнными.
- **Ни один сценарий ещё не исполнен:** статус реализации — **NOT IMPLEMENTED / NOT TESTED**.
