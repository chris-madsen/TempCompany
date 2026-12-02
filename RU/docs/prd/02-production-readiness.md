# PRD-02. Эксплуатационная готовность, поставка и восстановление

> **Сначала о главном.** Операционная готовность — это не только зелёный статус серверов: нужны воспроизводимые релизы, восстановление данных, защитные проверки и реальные ответственные.
>
> **Язык:** русский · [English edition](../../../EN/docs/prd/02-production-readiness.md) · [Словарь сокращений](../ABBREVIATIONS.md). Все исходные решения, расчёты и неутверждённые допущения ниже сохранены.


**Статус:** проект требований. **Источник:** вымышленное задание «Brokeree test.pdf», страницы 1–4. **Критерии:** [TC-010—TC-017](../../specs/001-hosted-foundation/spec.md). **Дата:** 2026-12-01.

## 1. Проблема

Сегодня TeamCity создаёт артефакт, Jira фиксирует номер сборки, а системный администратор вручную выполняет обновление через RDP. Из-за очереди тикетов стенды расходятся по конфигурации. MySQL имеет единственную VM и локальный ночной mysqldump; наблюдаемость сведена к Event Viewer. На тестовых стендах обнаружены копии клиентских дампов и открытые пароли/ключи в appsettings.json.

Для обслуживания клиентского hosted-production такая модель неприемлема: при инциденте никто не видит симптомы заранее, а критичные действия зависят от конкретного человека.

## 2. Цель и граница

**Цель:** сделать поставку и эксплуатацию безопасными, воспроизводимыми и проверяемыми до первого hosted-пилота. Не предлагать вымышленный план расширения штата: задача требует определить **кто владеет компонентом, кто может менять его и кто реагирует на алерт** в существующей команде.

В область входят контроль доступа, доставка версий, устранение конфигурационного дрейфа, наблюдаемость, on-call, безопасные копии данных, резервное копирование и восстановление; управление стоимостью и проверка качества. 

## 3. Роли и права

| Область | Владелец | Кто и что может сделать |
| --- | --- | --- |
| Исходный код и контракты TempCore | Руководитель .NET-разработки и продуктовые команды | Merge только через review и CI; разработчики отвечают за корректность обработки и миграций данных. |
| Инфраструктура и CI/CD | DevOps / platform owner | Изменение инфраструктуры через IaC + review, релизы через pipeline; без постоянного ручного RDP. |
| MySQL: схема и запросы | Backend lead вместе с platform owner | Схема меняется через согласованный migration pipeline; production DB-права ограничены. |
| MySQL: availability, backups, restore | Platform owner; в варианте A (Self-hosted OSS) совместно с sysadmins | Контроль резервных копий, тесты восстановления, runbook, эскалация. |
| ОС, VM, сеть | Два системных администратора | Патчи, хостовые и сетевые инциденты; не единственные владельцы приложения. |
| Production release | Release owner по утверждённому календарю | Одобряет запуск; pipeline выполняет, журналирует и даёт отменить/остановить выпуск. |
| AI-отчёты и бюджет LLM | Product owner вместе с командой | Утверждают ограничения по квотам, latency и стоимости. |
| Алерты и on-call | Дежурный продуктовой команды; platform owner — инфраструктура | Ночной вызов только для согласованных критических симптомов; остальные — в рабочие часы. |

Конкретные люди, график дежурств и полномочия release owner пока **не назначены**.

## 4. Требования, истории и приёмка

| ID | История | Внешний результат |
| --- | --- | --- |
| [TC-010](../../specs/001-hosted-foundation/spec.md#tc-010) | Как разработчик, хочу безопасно разворачивать версию без ручного RDP. | Воспроизводимый релиз из зафиксированного артефакта, проверка здоровья, откат кода. |
| [TC-011](../../specs/001-hosted-foundation/spec.md#tc-011) | Как QA, хочу одинаковые окружения и конфигурации. | Drift выявляется автоматически; чувствительных production-данных и секретов в Dev/QA нет. |
| [TC-012](../../specs/001-hosted-foundation/spec.md#tc-012) | Как оператор, хочу заранее видеть насыщение БД и задержку очереди. | Метрики, логи и алерты доставляются назначенному владельцу с runbook. |
| [TC-013](../../specs/001-hosted-foundation/spec.md#tc-013) | Как владелец БД, хочу восстанавливать её после потери VM. | Восстановление из независимого backup в отдельном окружении измеряет RTO/RPO. |
| [TC-014](../../specs/001-hosted-foundation/spec.md#tc-014) | Как инженер безопасности, хочу минимальные права и защиту ключей. | Ротация секретов; отсутствие открытых паролей в файлах и логах; аудит доступа. |
| [TC-015](../../specs/001-hosted-foundation/spec.md#tc-015) | Как on-call инженер, хочу понятную процедуру инцидента. | В репетиции инцидента инженер находит симптомы без догадок и эскалирует по карте владельцев. |
| [TC-016](../../specs/001-hosted-foundation/spec.md#tc-016) | Как product owner, хочу прозрачную стоимость. | Отдельно видны затраты инфраструктуры, хранения, наблюдаемости, LLM и нагрузка на команду. |
| [TC-017](../../specs/001-hosted-foundation/spec.md#tc-017) | Как команда, хочу понимать ошибки в архитектуре. | Инцидентный тест проверяет, что отказ БД не отключает приём до исчерпания очереди; превышение её лимита ведёт к честному отказу. |

## 4.1. Дополнения к критериям приёмки по запросу 01.12.2026

**Новые требования предложены, не согласованы:**

| ID | Проверяемая потребность | Документ-основание |
| --- | --- | --- |
| [TC-018](../../specs/001-hosted-foundation/spec.md#tc-018) | Capacity на реальной batch/RPS/concurrency модели, а не только на events/hour | [CAP-001](../architecture/00-capacity-and-system-design-checklist.md) |
| [TC-019](../../specs/001-hosted-foundation/spec.md#tc-019) | Autoscaling HTTP/consumers по сигналам нагрузки с защитным DB connection budget | [OBS-001](../architecture/05-observability-autoscaling.md) |
| [TC-020](../../specs/001-hosted-foundation/spec.md#tc-020) | Cloudflare или AWS WAF с исключением обхода origin и проверенным desktop-agent API | [SEC-001](../architecture/06-security-devsecops.md) |
| [TC-021](../../specs/001-hosted-foundation/spec.md#tc-021) | SAST/DAST/SCA/secret/IaC/SBOM и блокирующие CI gates | [SEC-001](../architecture/06-security-devsecops.md) |
| [TC-022](../../specs/001-hosted-foundation/spec.md#tc-022) | AWS account guardrails, VPN only staging, CloudTrail/GuardDuty aggregation | [AWS IaC](../architecture/04-aws-accounts-and-terraform.md) |
| [TC-023](../../specs/001-hosted-foundation/spec.md#tc-023) | Well-Architected, backup/SLO evidence и FinOps/LLM budget before B2C expansion | [Well-Architected](../architecture/07-aws-well-architected-review.md), [Roadmap](../roadmap/00-year-plan.md) |

Тестовые сценарии и негативные проверки: [SDD spec](../../specs/001-hosted-foundation/spec.md). Годовые стадии не изменяют первоначальный срок ~6 месяцев для B2B: новые функции B2C и масштабирование к 100k ставятся после пилота и только при подтверждённых нагрузочных тестах.

### Дополнительные критерии: авторизация, деплой, Redis, совместимость и Golden Signals

| ID | Проверяемая потребность | Источник |
| --- | --- | --- |
| [TC-024](../../specs/001-hosted-foundation/spec.md#tc-024) | Entra ID SAML / AWS Client VPN для инженерного staging, отдельный Site-to-Site IPsec и отсутствие prod route | [VPN/SSO](../architecture/08-identity-and-vpn.md) |
| [TC-025](../../specs/001-hosted-foundation/spec.md#tc-025) | Staging/prod AWS релизы только GitHub Actions OIDC, GitHub Environment approvals, same artifact digest | [CI/CD](../architecture/09-github-actions-and-db-migrations.md) |
| [TC-026](../../specs/001-hosted-foundation/spec.md#tc-026) | Redis OSS/ElastiCache обязателен, отказ не вызывает stampede в MySQL или потерю durable events | [Redis](../architecture/10-redis-role-and-failure.md) |
| [TC-027](../../specs/001-hosted-foundation/spec.md#tc-027) | DB schema совместима с N−1/N: EXPAND/MIGRATE/SWITCH/CONTRACT и отдельные destructive-gates | [Migrations](../architecture/09-github-actions-and-db-migrations.md) |
| [TC-028](../../specs/001-hosted-foundation/spec.md#tc-028) | Полная матрица Golden Signals по ingestion/web/queue/Redis/AI/VPN плюс SLO burn alerts | [Observability](../architecture/05-observability-autoscaling.md) |

**Маркировка PDF (единая для активных документов):** A = paid services, включая **A1 paid Self-hosted OSS** и **A2 paid Hybrid AWS**; B = strict OSS без платных лицензий/managed-сервисов и с собственным OSS inference. [ARCH-OPTIONS](../architecture/13-paid-options-and-oss-economics.md).

## 5. Порядок устранения рисков

1. **Немедленно:** прекратить использование необезличенных клиентских дампов в Dev/QA, ротировать секреты, создать независимые бэкапы и проверить restore; поставить базовые метрики БД/.NET; зафиксировать симптом, гипотезы исчерпания соединений и предел уверенности; утраченные исторические доказательства не блокируют S1.
2. **Затем:** описать окружения как код, в S1 внедрить TeamCity self-service deployment/rollback Dev/QA/Demo с отдельными правами, smoke и аудитом вместо ручной Jira/RDP очереди, настроить alert routing и runbooks.
3. **Перед пилотом:** испытать сбой БД/воркера, переполнение очереди, повторную доставку, tenant isolation, rollback приложения и восстановление данных. Миграции БД проектировать как expand/contract; rollback приложения не равен rollback схемы.

Никаких критичных деплоев в рабочие пиковые часы, пока не доказана безопасная безостановочная поставка.

## 6. Целевые метрики (подлежат утверждению)

- SLO ingestion — предложено 99,9% в определённые рабочие часы; не распространять автоматически на AI-отчёты.
- Показатели: DB connection wait / saturation, очередь и возраст сообщений, ошибки обработки, время восстановления и стоимость.
- Гипотезы RTO ≤1 ч и RPO ≤15 мин требуют повторяемой проверки. При потере данных после удаления сообщений из очереди эти цифры не означают «ни одно подтверждённое событие не исчезнет».
- Ночные страницы — только при риске потери данных, безопасности или критической недоступности; предупреждения и замедленные отчёты могут ждать, если согласовано.

## 7. Риски и исключения

Бюджет «несколько тысяч долларов» ещё не подтверждён сметой. Вариант B (strict OSS) не содержит платных лицензий или managed-сервисов, но несёт значительную внутреннюю стоимость сопровождения. Linux-совместимость TempCore не доказана. Полноценная disaster-recovery архитектура регионами и отдельный штат DBA/on-call исключены из первого этапа, если бизнес не изменит требования.

**Решение владельца:** НЕ ПОЛУЧЕНО. До утверждения это набор предлагаемых требований, а не SLA клиента.


## 8. Расширение требований к client telemetry и GenAI (не согласовано)

| ID | Наблюдаемое поведение / требование | Приёмка |
| --- | --- | --- |
| **[TC-029](../../specs/001-hosted-foundation/spec.md#tc-029)** | Ограниченный буфер и безопасные диагностические события desktop-агента, не блокирующие основной сбор активности | Offline/collector-down fail-open, redaction и контролируемый объём |
| **[TC-030](../../specs/001-hosted-foundation/spec.md#tc-030)** | Client HTTP attempt → Ingestion → SQS → Consumer → SQL с безопасными trace contexts и retries | Synthetic batch trace; negative tests на forged \`traceparent\` / baggage |
| **[TC-031](../../specs/001-hosted-foundation/spec.md#tc-031)** | Серверные AI/LLM метрики model, tokens, latency, errors, retries, cost и completion deadlines | Fake LLM throttling; отсутствие raw prompts/outputs |
| **[TC-032](../../specs/001-hosted-foundation/spec.md#tc-032)** | Защищённый Diagnostics API, приватный Collector и cost/privacy budgets на S2+, без новой AWS нагрузки в S0 | Flood, PII leak, collector outage, cost-per-agent stress |

**Приоритет:** S0 изучаем существующий клиент, S1 согласуем schema и privacy, S2 демонстрируем end-to-end на synthetic staging, S3 пилотируем малый scope, S4/S5 постепенно расширяем при подтверждённой стоимости. **Источники:** [OBS-CLIENT-001](../architecture/12-client-and-ai-observability.md), [SDD spec](../../specs/001-hosted-foundation/spec.md). Правовое основание обработки технических логов пользователя не считается автоматически полученным.


## 9. Вариант A и B: контроль границ и выручки (предложение)

**[TC-033](../../specs/001-hosted-foundation/spec.md#tc-033) и [TC-034](../../specs/001-hosted-foundation/spec.md#tc-034):** проверить режимы PDF, A1 paid self-hosted (платные DBA/support/backup/edge), A2 paid Hybrid AWS (RDS/SQS/ElastiCache/GHA) и B strict OSS (Linux/CI/OpenTofu/MySQL/Rabbit/Redis/AI inference self-hosted). Для A1/A2 external LLM допустим по privacy/стоимости, для B **запрещён сторонний managed LLM API**, пока бизнес не согласует исключение и не перестанет называть решение strict B.

**Проверки:** S1 license/Windows Linux PoC + contract scope; S2 fault/load/self-LLM quality; S3 on-call/DR/SLA/cost gate, S4/S5 staged beta. Для B paid support/внедрение/обучение — **монетизация самой TempCompany**, не платная лицензия; не смешивать gross revenue и операционные расходы. [ARCH-OPTIONS](../architecture/13-paid-options-and-oss-economics.md), [TC-033, TC-034](../../specs/001-hosted-foundation/spec.md). Всё DRAFT, NOT IMPLEMENTED.


## 10. Уточнения после ревью

**[TC-035](../../specs/001-hosted-foundation/spec.md#tc-035):** S1 QA самостоятельно устанавливает и откатывает неизменяемую сборку на QA; Dev/Demo имеют собственных инициаторов и роли; проверяем smoke, RBAC и lead time против 1–2 дней. [Процесс](../architecture/14-legacy-windows-delivery.md).

**[TC-036](../../specs/001-hosted-foundation/spec.md#tc-036):** S0 RCA фиксирует симптом, гипотезы и неопределённость; отсутствие исторических материалов не блокирует S1. S3 pilot допускается только после S2 burst/DB outage, сверки принятых batch IDs с MySQL, drain и доставки alert дежурному. [IR-001](../architecture/01-incident-remediation.md).

**DB ownership:** backend lead владеет SQL во всех вариантах; A2 platform owner + backend lead восстанавливают и сверяют данные; A1/B назначенный MySQL engineer отвечает за failover/репликацию, A1 допускает contracted support. Ночные алерты направляются назначенному дежурному, не абстрактной команде.
