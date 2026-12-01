# TempCompany — System Design / DevOps: архитектура и годовой roadmap

**Статус материалов:** это предварительные архитектурные мысли и исследование вариантов, а не утверждённые требования, запущенная инфраструктура или результаты нагрузочных испытаний. Детали намеренно сохранены для обсуждения на собеседовании; решения подтверждаются по стадиям и только после PoC/owner approval.


**Тестовое задание Brokeree (вымышленный сценарий).** Архитектурное предложение, а не описание реально работающей инфраструктуры. Дата: **1 декабря 2026 г.**  
**Главный архитектурный документ:** [Полный System Design](docs/architecture/00-full-system-design.md). **Дизайн по стадиям:** [ARCH-STAGES S0–S5 — отдельные AWS/on-prem топологии, схемы, ограничения и gates](docs/architecture/11-stage-aware-architecture.md).  
**План реализации:** [Roadmap на 12 месяцев — стадии, зависимости, владельцы и gates](docs/roadmap/00-year-plan.md).  
**Приоритет на собеседовании (5–10 минут):** проблема → инцидент и безопасность → A/B → первые шаги → риски.

**Мои две сильные профессиональные стороны — Infrastructure as Code (IaC) и создание и практическое использование AI-инструментов.** IaC — это модульность, воспроизводимость инфраструктуры и автоматизация её жизненного цикла; AI-инструменты — разработка и применение средств, помогающих решать инженерные задачи.

## 1. Контекст и главное решение

Сегодня TempCore — один .NET Windows Service, который принимает события desktop-агентов, обслуживает веб-кабинет и генерирует AI-отчёты. MySQL на одной VM, ночной дамп на той же машине, релизы вручную по RDP, отсутствуют метрики и алерты. Клиентские дампы с чувствительной историей активности и ключи LLM/БД хранятся на Dev/QA/Demo небезопасно. Понедельничный всплеск уже вызвал исчерпание ресурсов подключений MySQL и общий отказ всех компонентов.

**Бизнес-задача:** за ~6 месяцев запустить первый hosted B2B, в течение года подготовить freemium B2C с целью ~100 000 активных пользователей. Бюджет на инфраструктуру — несколько тысяч долларов в месяц.

**Рекомендация:** для первого ограниченного hosted B2B pilot выбрать **A2 — платный Hybrid AWS**, сохранив существующие Dev/QA VM. Рассмотреть **A1 — платные сервисы при Self-hosted OSS runtime** (контракт DBA/on-call/offsite backup, внешний LLM API). **B — полностью Open Source** на самостоятельно обслуживаемых Linux VM и с собственным OSS LLM inference: полноценная альтернатива, но с высоким риском сроков/эксплуатации. **Везде используем оригинальную маркировку PDF работодателя:** A = платные сервисы (A1/A2), B = OSS. Сначала — инцидент, secrets, PII, backup/restore и наблюдаемость, не Kubernetes и микросервисы ради архитектуры.

**Практика — IaC:** в резюме описаны повторно используемые AWS CDK компоненты для multi-account среды и сокращение развёртывания нового окружения **с недель до часов**. Поэтому выбираю воспроизводимый provisioning и CI/CD вместо ручных операций на VM; это опыт проектирования платформы, а не утверждение о развёрнутом TempCompany.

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

## 3. Целевая логическая архитектура A2 (S3 B2B pilot; НЕ S0–S2)

**Диаграмма ниже — платный A2 AWS после S2 acceptance, на стадии S3.** Для A1/B VM+RabbitMQ/MySQL/Redis диаграммы и OSS inference см. [ARCH-OPTIONS](docs/architecture/13-paid-options-and-oss-economics.md). S0: 4 исходные VM без AWS, S1: AWS bootstrap без workload, S2: staging Single-AZ с Redis/Client VPN, S3: AWS Prod 2AZ, S4: B2C beta, S5: масштабирование только по замерам. [Отдельные схемы S0–S5](docs/architecture/11-stage-aware-architecture.md).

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
  WEB --> CACHE[("ElastiCache Redis OSS\ncache + quotas")]
  CACHE -.->|"cache miss, bounded fallback"| DB
  DB --> AI["Async AI reports + token quotas"]
  AI --> LLM["External LLM API"]
  DC["On-prem Dev/QA"] --> VPN["S2: Staging account Client VPN + Entra SAML"]
  GH["GitHub Actions: OIDC / STS"] --> ST
  VPN -->|"VPC target subnet; no TGW by default"| ST["S2: Staging AWS account"]
  SEC["Security / Log Archive accounts"] -.-> ALB
  SEC -.-> DB
```

**Границы ответственности:** DDD для Activity Collection, Activity Ledger, Tenant & Access, Insights, AI Reports; C4/DFD для потоков и trust boundaries. DDD **не** заменяет design сети/VPC. Важнее контракт обработки: HTTP success только после durable queue write, consumer ACK после SQL commit, повтор без дублей, separate pools для web/ingest/AI. Выделение процессов потребует работы .NET-команды — просто разместить имеющийся Windows Service в двух ASG недостаточно.

**Ссылки:** [DDD/C4/DFD](docs/architecture/02-ddd-and-dfd.md), [AWS Multi-Account и IaC](docs/architecture/04-aws-accounts-and-terraform.md), [Entra SAML Client VPN](docs/architecture/08-identity-and-vpn.md), [GitHub Actions + совместимые DB migrations](docs/architecture/09-github-actions-and-db-migrations.md), [Redis и отказоустойчивость cache](docs/architecture/10-redis-role-and-failure.md).

## 4. Два варианта задания: A платный (A1/A2) и B Open Source

**Это два режима финансирования/эксплуатации из PDF, но три технические реализации.**

| | **A1 — paid Self-hosted OSS** | **A2 — paid Hybrid AWS (выбор)** | **B — strict OSS** |
| --- | --- | --- | --- |
| Dev/QA и rollout | Собственные/арендованные VM, Linux PoC, внешний contract support | Dev/QA VM остаются, AWS Stage S2, Prod S3 | Свои/unmanaged Linux VM, OSS инструменты |
| DB / queue / Redis | MySQL Community + RabbitMQ quorum + Redis OSS, own HA **с платной DBA/on-call/backup поддержкой** | RDS MySQL Multi-AZ + SQS/DLQ + ElastiCache Redis Multi-AZ | MySQL Community + RabbitMQ quorum + Redis OSS 8 AGPLv3, всё self-operated |
| CI/CD и identity | Коммерческие или OSS tools, paid SLA/VPN допускается | GitHub Actions OIDC, AWS IAM/SSM, Entra Client VPN Stage-only | Forgejo/Jenkins + OpenTofu/Terragrunt, WireGuard/OSS IdP; **без SaaS CI** |
| AI | External paid LLM API | External paid LLM API | **Self-hosted OSS inference** и проверенная лицензия AI-модели; no external managed LLM |
| Мониторинг и защита | OSS telemetry + по выбору paid monitoring/WAF | CloudWatch, WAF/Cloudflare, GuardDuty/Security Hub | Prometheus/Grafana/Loki/OSS WAF, собственные SRE |
| Как платим | VM + external support/backup/edge/LLM + часы команды | AWS bill + LLM + support + WAF/security | VM/storage/bandwidth, инженеры/доступное CPU/GPU; **никаких paid licenses/managed services** |
| Главная слабость | Оплачиваемый SLA не решает ошибки TempCore и сложность Rabbit/MySQL HA | Бюджет, AWS зависимость, Windows/.NET refactor | Linux Windows Service PoC, лицензирование, self-host LLM GPU/cost/quality и ночной on-call |

**У B есть модель выручки, несмотря на OSS:** подписки на техническую поддержку/SLA, внедрение и миграция, обучение, интеграции, B2C freemium на собственных OSS-серверах. Эти услуги **продаём клиентам**, но не покупаем managed-базу/облачный LLM для B. До подтверждения лицензии TempCore нельзя обещать открытие кода продукта; open source platform и open source самого продукта — разные решения. [Подробная экономика, диаграммы и S0–S5 по каждому пути](docs/architecture/13-paid-options-and-oss-economics.md).

**Практика — эксплуатация:** из CV известно руководство IaC-группой пяти инженеров. Поэтому фиксирую ответственность .NET, платформы, sysadmins и release owner и не назначаю фиктивное круглосуточное дежурство одному DevOps.

## 4.1. Desktop Agent и GenAI Observability — по стадиям

**Не путать историю активности пользователя с технической телеметрией агента.** Клиентская диагностика: версия/ошибки/retries/локальный backlog/last sync; распределённые traces: client attempt → ingress → SQS → consumer → SQL; GenAI telemetry: server-side model, tokens, latency, failures, report costs. Raw URL/заголовки окон/полные LLM prompts в logs/traces запрещены по умолчанию.

**Нагрузка и порядок внедрения:** S0 — существующие on-prem логи; S1 — schema/privacy/PoC **без** новых AWS-сервисов; S2 — AWS Staging Diagnostics API + private OTel gateway на synthetic data; S3 — Prod B2B pilot *с минимальным sampling и fail-open diagnostics*; S4 — B2C cohort health/AI evaluations; S5 — cardinality, retention, cost budgets и 100k-client stress. **Отказ telemetry не должен блокировать приём событий.**

[Диаграммы, контракт, Security, FinOps и условия S0–S5](docs/architecture/12-client-and-ai-observability.md). В SDD новые [TC-029—TC-032](specs/001-hosted-foundation/spec.md) и задачи по стадиям.

## 5. Инцидент и новые эксплуатационные требования

**Не доказано**, закончились ли соединения на стороне MySQL или ADO.NET pool, были ли медленные SQL, транзакции, блокировки или retry storm. Поэтому увеличение max_connections — не самостоятельное исправление. До refactor снимаем baseline/stack traces/slow queries; после разделяем ingestion/web/AI и ограничиваем число consumers и DB connections, вводим очереди/backpressure и алерты. [Отдельный Incident IR-001 / runbook и fault-тесты](docs/architecture/01-incident-remediation.md).

**Golden Signals:** latency (ingestion p95/p99, queue age), traffic (RPS/events/s), errors (HTTP 5xx, DLQ/LLM), saturation (DB pool/CPU, Redis evictions, backlog). SLO и error-budget burn rates, а не только host CPU. [Матрица Golden Signals](docs/architecture/05-observability-autoscaling.md).

**Scalability:** ingress/web ASG — validated HTTP requests per target/batches per target; consumers — SQS backlog per worker **с ограничением DB**, AI — deadlines и квоты внешнего LLM, Spot только для прерываемых и повторяемых задач. [Observability, SLO, autoscaling](docs/architecture/05-observability-autoscaling.md).

**Security:** IAM Identity Center/MFA, SCP/CloudTrail org trail, GuardDuty/Security Hub, Secrets Manager, tenant isolation; Cloudflare WAF или AWS WAF + запрет прямого origin bypass; PR gates SAST/DAST/SCA/secret/IaC/SBOM и защищённые backup. [SEC-001](docs/architecture/06-security-devsecops.md).

**Well-Architected:** оценены все шесть pillars, но официальный AWS Tool и фактические runtime evidence **NOT RUN**. [WAFR gap review](docs/architecture/07-aws-well-architected-review.md).

## 6. Экономика по стадиям и первый доход B

| Стадия | A2 — Hybrid AWS (пример, НЕ ценовая котировка) | A1 — paid VM | B — OSS VM |
| --- | --- | --- | --- |
| S0 (W1–2) | $0 новых AWS compute, текущие VM | Общие P0 расходы на восстановление и безопасность | Текущие VM **ещё не OSS target** |
| S1 (W3–8) | AWS bootstrap/IAM/CloudTrail: **не оценено** | PoC Linux + paid SLA provider selection | OSS license, Linux PoC, CI и inference feasibility |
| S2 (M3–4) | ≈**$836/мес** staging с Client VPN (условно) | Linux VM staging+support, котировки нет | Linux VM staging+свой LLM PoC, котировки нет |
| S3 (M5–6) | ≈**$3 145/мес** база; ≈**$3 932/мес** с 25% резервом до ряда затрат | VM/backup + контракт DBA/SRE + external LLM | VM/backup/штат/дежурство + local LLM CPU/GPU; старый VM TCO неполный |
| S4–S5 (M7–12) | Beta→scale по реальной нагрузке и AI tokens | Support tiers + B2C по факту | OSS support revenue + внедрение + B2C freemium; реальные unit economics неизвестны |

**У A2 модельная смета неполная** (WAF, некоторые security charges, LLM, EBS и фактический egress); реальную цену надо считать в AWS Pricing Calculator и утверждать бюджет **до S3 pilot**. У A1/B коммерческих предложений нет, сравнивать «OSS бесплатно» с облачным счётом некорректно. Для B прежде всего доказать стоимость собственного LLM inference.

**Пример монетизации B (иллюстрация, НЕ прогноз):** если 40 из 200 клиентов приобретут поддержку за $300/мес, выручка $12 000/мес до 24×7 on-call, инженеров, AI inference и железа. Не смешивать выручку с прибылью. [Монетизация B и ограничения лицензий](docs/architecture/13-paid-options-and-oss-economics.md#4-монетизация-b-oss--бесплатно-для-клиентов), [FinOps модель](docs/finops/2026-12-cost-model.md).

**Практика — FinOps:** в CV описано сокращение расходов AWS в проектах до **40–50%**. Поэтому не покупаю capacity из формулы «100 000 пользователей»: сначала p95 batch size/concurrency, hot data retention, LLM cost/tenant, затем rightsizing и проверка SLO.

## 6.1. Независимые ревью и изменения архитектуры

Два прохода **по открытым процедурам** (не утверждение о запуске внешних агентов/официального AWS Tool): [AWS Well-Architected design-only findings](docs/reviews/2026-12-01-aws-well-architected-design-pass.md), [BMAD 16-section findings](docs/reviews/2026-12-01-bmad-infrastructure-checklist-pass.md). Основные исправления: не проектировать все AWS аккаунты/TGW в S1, напрямую Client VPN Entra→Staging VPC только в S2, Redis в обоих вариантах лишь после stage architecture PoC, стоимость **по стадиям**, 2 AZ/N−1 — только S3, B2C не включать в pilot sizing. [Подробная карта исправлений](docs/reviews/2026-12-01-remediation-crosswalk.md).

## 7. Roadmap — шесть стадий и смысл гейтов

| Время | Цель | Что будет показано |
| --- | --- | --- |
| **Недели 1–2** | Устранить P0 риски и объяснить MySQL incident | Rotation, privacy remediation, restore, baseline/load |
| **Недели 3–8** | Безопасная landing zone + автоматизированные релизы | IaC, AWS account isolation, CI scanning, алертинг |
| **Месяцы 3–4** | Разделить workloads, доказать staging | SQS/idempotency, DAST, origin bypass test, performance |
| **Месяцы 5–6** | Запуск ограниченного B2B pilot | Prod multi-AZ, on-call, DR drill, owner approval |
| **Месяцы 7–9** | B2C beta cohorts | Freemium/quotas, abuse, LLM costs, privacy |
| **Месяцы 10–12** | Контролируемый рост к цели 100k | Capacity/FinOps gates и периодический WA review |

**Годовой план с задачами и рисками:** [Roadmap](docs/roadmap/00-year-plan.md). **SDD:** [PRD по продукту](docs/prd/01-hosted-b2b.md), [PRD по эксплуатации](docs/prd/02-production-readiness.md), [спецификация TC-001—TC-028](specs/001-hosted-foundation/spec.md), [задачи](specs/001-hosted-foundation/tasks.md). Статус реализации **NOT STARTED**, все метрики SLO/стоимость до принятия владельцем и нагрузочного теста — **гипотезы**.

## 8. Самокритика и подтверждённый опыт

**Слабые места:** B strict OSS дополнительно требует Linux/.NET portability, OSS CI/IaC/WAF/IdP и собственный LLM inference; A1 платный DBA/SRE всё равно не убирает операционный риск; A2 cloud cost и API dependencies. TempCore нельзя выделить без изменения кода; исходный RPS неизвестен; SQS не гарантирует exactly-once; RDS Multi-AZ не лечит SQL saturation; при восстановлении старой DB копии может потребоваться независимый replay-журнал для zero-loss; архитектура 100k и LLM бюджет пока не доказаны.

**Три подтверждённые врезки из практики распределены выше по разделам IaC, операциям и FinOps.** **Мои наиболее сильные компетенции — Infrastructure as Code (IaC), а также создание и использование AI-инструментов.** В IaC мой основной опыт — проектирование воспроизводимой облачной инфраструктуры и её автоматизация с помощью AWS CDK, Terraform и сопутствующих инструментов. AI-инструменты я умею создавать и применять для решения инженерных задач. AWS-архитектура, CI/CD, Security и FinOps — смежные направления, в которых я применяю IaC. Microsoft Entra SSO и GitHub Actions подтверждены CV; внедрение обратно совместимых миграций и SAML VPN дополнительно уточнено кандидатом. Terraform и Ansible есть в опыте; Terragrunt здесь — обоснованное предложение, не выдуманный предыдущий production-опыт.

**Полная актуальная архитектура:** [основной System Design](docs/architecture/00-full-system-design.md). **Архив только для истории:** [первая редакция до структурирования](docs/archive/2026-12-01-full-design.md). **Проектные навыки:** [GrillMe / Grill With Docs](.agents/SKILLS-SOURCE.md).
