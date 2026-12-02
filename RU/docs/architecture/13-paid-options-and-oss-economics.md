# ARCH-OPTIONS-002 — A1/A2 платные сервисы, B полностью Open Source, монетизация

> **Сначала о главном.** Платный способ поставки и использование Open Source не противоречат друг другу. Здесь отдельно разобраны лицензии, владение эксплуатацией, расходы и варианты заработка.
>
> **Язык:** русский · [English edition](../../../EN/docs/architecture/13-paid-options-and-oss-economics.md) · [Словарь сокращений](../ABBREVIATIONS.md). Все исходные решения, расчёты и неутверждённые допущения ниже сохранены.


**Дата:** 2026-12-01 · **Статус:** предварительные архитектурные гипотезы для 45–90-минутного тестового, не внедрённый продукт. **Source of truth для нумерации — оригинальный PDF работодателя, стр. 3:** **A = платные сервисы** с допустимыми платными инструментами/managed-сервисами, **B = полностью OSS** на своих или арендованных VM без платных лицензий и потребляемых managed-сервисов. **Никакой прежней обратной A/B-нумерации не использовать.**

**Новое разбиение по запросу кандидата:**
- **A1 — Paid Self-hosted OSS:** исходный код платформенных компонентов преимущественно open source на собственных/арендованных VM, **разрешены платные услуги**, например контрактная поддержка 8×5/24×7, commercial DB expertise, off-site managed backup, коммерческая DDoS/edge защита, внешний LLM API, коммерческие инструменты. **Ядро runtime (MySQL/RabbitMQ/Redis) остаётся self-managed**. Отличие от B — покупаем внешний операционный ресурс/сервис и SLA; это не попытка объявить OSS software платным.
- **A2 — Paid Hybrid AWS:** Dev/QA остаются на существующих VM, S2 Staging и S3 Prod в разных AWS accounts, RDS MySQL Multi-AZ, SQS, ElastiCache Redis, Windows EC2 ASG, GitHub Actions OIDC, Entra ID Client VPN для stage при необходимости, CloudWatch/GuardDuty. Внешний LLM API с квотами. Managed-сервисы уменьшают нагрузку по DB/queue/cache operations, но не лечат качество TempCore.
- **B — 100% OSS platform/self-operated:** только OSS ПО и собственная эксплуатация на своих/арендованных **unmanaged IaaS VM**; **никаких платных лицензий, managed DB/queue/cache/CI, WAF SaaS и внешнего paid LLM API**. Платить за bare metal/VM/электричество и труд людей **допустимо** (в PDF «на своих/арендованных VM»), но это всё равно значимый TCO. Ещё не доказано, что нынешний TempCore Windows Service переносим на свободный Linux; полноценный B **BLOCKED** до PoC. Строгое «весь продукт OSS», если понимается также публикация кода TempCore, **требует бизнес-решения и законного правомочия на исходники**: PDF сам требует OSS для платформы и инструментов, но не говорит, что код TempCore сейчас открыт.

## 1. Матрица стоимости, рисков и границ

| Контур | A1: paid self-hosted OSS | A2: paid Hybrid AWS | B: strict OSS |
| --- | --- | --- | --- |
| Host/OS | Linux VM/self-managed; допускается платный SLA хостера и external support | Windows EC2 по необходимости, позже Linux после PoC | Linux на unmanaged VM; никакой Windows runtime license в целевой системе |
| Ingress | HAProxy + OSS WAF; опционально платная DDoS/edge поддержка | ALB + Cloudflare **или** AWS WAF, origin lock | HAProxy + OSS WAF (напр. Coraza/ModSecurity с проверкой поддержки), собственные TLS/rate limits |
| Очередь | RabbitMQ quorum + DLQ, за DB/queue ops платим контрактом | AWS SQS Standard + DLQ | RabbitMQ quorum, свои HA, backup/monitoring/recovery |
| MySQL | MySQL Community/Group Replication; paid DBA/on-call/offsite backup допустим | AWS RDS MySQL, Multi-AZ S3+ | MySQL Community, self-managed HA и offsite binlog/PITR |
| Redis | Redis OSS 8 AGPLv3, primary/replica/Sentinel; permitted paid support | ElastiCache for supported Redis OSS/Valkey engine, prod Multi-AZ | Redis OSS 8 **только выбранный AGPLv3 вариант**, self-hosted + Sentinel; security/license review |
| CI + IaC | GitHub Actions/TeamCity **разрешены**, Terraform/Terragrunt и коммерческие scanners/secret vaults разрешены | GitHub Actions OIDC; Terraform/Terragrunt; IAM/SSM | Self-hosted Forgejo/Jenkins/Woodpecker **по лицензии** + OpenTofu (MPL-2.0) + OSS Terragrunt/Ansible; **не требовать современный BUSL Terraform** |
| Monitoring | OTel/Prometheus/Grafana/Loki; платный SaaS on-call/observability по желанию | CloudWatch/OTel, GuardDuty/Security Hub + alerts | OTel/Prometheus/Grafana/Loki/Alertmanager, все self-operated |
| LLM | Существующий external LLM API, budget+privacy control | То же, cost/tenant и throttle | **Собственный inference** на OSS serving (vLLM/llama.cpp/иной по лицензии) + действительно OSS-compatible model; CPU/разрешённый GPU stack, capacity, качество и стоимость НЕ доказаны |
| VPN и identity | OSS WireGuard/Keycloak по необходимости **или** коммерческий identity/monitoring | Entra SAML Client VPN напрямую в Staging VPC с S2; prod через IAM/SSM | Self-managed WireGuard + OSS IdP, без внешнего Entra SaaS как mandatory target |
| Сильная сторона | Быстрее, чем B: оплачиваем поддержку, не строя managed cloud | Меньше инфраструктурных обязанностей и быстрее pilot | Нет платных лицензий и managed-provider lock-in; предсказуемые software freedoms |
| Слабое место | Всё ещё свой DBA/Rabbit/Redis HA; коммерческая поддержка ≠ автоматическая HA | Windows/RDS/Redis/WAF/LLM могут превысить бюджет; облачная зависимость | Очень высокая operational и AI/GPU нагрузка; Linux PoC, лицензии и 6-месячный pilot под вопросом |

**Важно:** выбор B запрещает *покупать managed инфраструктуру*, но **не запрещает TempCompany продавать поддержку и свои услуги клиентам**. Продажа собственного hosted сервиса на OSS software / unmanaged VM сама по себе не делает платформу зависимой от стороннего managed-сервиса; однако это надо отдельно оценивать с точки зрения лицензий и прав на продукт.

## 2. Стадии S0–S5 — все три альтернативы

**S0 (недели 1–2), общий исходный факт для всех:** 4 существующие Windows VM, MySQL, TeamCity→Jira→RDP, client dumps/секреты; **не** выдавать эти коммерческие компоненты за уже внедрённый вариант B. P0: утечки/backup/incident diagnosis; никакой AWS, SQS, Redis, AI-инференс кластер пока не существует.

| Стадия | A1: Self-hosted + платные услуги | A2: Hybrid AWS | B: strict OSS |
| --- | --- | --- | --- |
| **S1** W3–8 | Выделить границы Dev/QA, подготовить Linux PoC/Ansible/IaC; выбрать платный DBA/on-call/backup support, тестовый vendor contract/SLA | Minimal AWS Organizations, Security/Log Archive, OIDC, пустой Staging account; ни Prod, ни TGW обязательных | **Критический PoC** Linux/.NET + license inventory (TeamCity/Jira/Terraform/LLM/Redis/OS); план OSS Forgejo/OpenTofu/WireGuard, self-host inference feasibility |
| **S2** M3–4 | Staging на Linux VM: HAProxy, MySQL Community single-node, RabbitMQ single-node, Redis single-node; платные backup/monitoring/DB consultants, contract fault tests | AWS Staging: ALB/DB subnet group 2 AZ, один Windows EC2, SQS/RDS Single-AZ/Redis single-node; Client VPN Entra SAML stage-only при необходимости | Staging Linux OSS: HAProxy, RabbitMQ/MySQL/Redis single-node, OSS CI/OTel; **локальный OSS LLM** benchmark quality/latency/GB/token/cost и полная проверка лицензий |
| **S3** M5–6 | Ограниченный B2B pilot: 2+ app nodes, 3×RabbitMQ quorum, 3×MySQL/обоснованный HA, Redis HA/Sentinel, независимый backup; **контракт SLA/DBA** подтверждает инцидентное покрытие | Ограниченный B2B pilot: Prod account/2AZ EC2 ASG, RDS MySQL Multi-AZ, ElastiCache HA, SQS; on-call+WAF/cost approved | Такой же self-hosted OSS HA **без** paid managed providers; плюс self-hosted AI inference, OSS identity/CI/WAF. **NO-GO**, если нет HA/operator/AI+license proof |
| **S4** M7–9 | B2C beta cohorts, платная поддержка масштабируется с клиентами; quota/AI внешнего провайдера | B2C beta + tenant quotas, LLM unit economics, cloud scaling по metrics | B2C beta на OSS stack + собственное GPU/CPU inference; rate/quotas, support capacity, ограничения модели |
| **S5** M10–12 | Вертикальный/горизонтальный scale VM, отдельные tenant cells если доказаны, переоценка SLA-аутсорсинга | AWS ASG/RDS/cache scaling по нагрузке; cells/DR account только при необходимости | Ступенчатый self-managed scale SQL/queue/cache/LLM; TCO инженерочасов может превысить A1/A2 |

**Операционные границы** на каждой стадии: S0 — DevOps+backend+sysadmins расследуют; S1 — CI/identity; S2 — доказанная идемпотентность, нагрузочные тесты, Redis cache miss, LLM contract; S3 — on-call, backup restore, N−1/HA, security+price sign-off; S4–S5 — B2C реальные SLO/cost gates. Гарантия «100k users» отсутствует без реального concurrency/batch/prod benchmarking.

## 3. Диаграммы: что добавляется к общему ingestion backbone на S3

### A1: OSS runtime на VM, коммерческий support/backup/edge

```mermaid
flowchart LR
  AG["Agents / users"] --> EDGE["Paid edge service (optional) / OSS HAProxy"]
  EDGE --> APP["Linux VM pool: ingest/web"]
  APP --> Q[("RabbitMQ quorum")]
  Q --> WORK["Bounded consumers"]
  WORK --> DB[("MySQL Community HA")]
  APP --> CACHE[("Redis OSS HA")]
  CACHE -.-> DB
  DB --> AI["Async AI worker"]
  AI --> LLM["External paid LLM API"]
  SUPPORT["Paid DBA/on-call/backup provider"] -.-> DB
  SUPPORT -.-> Q
```

### A2: Managed AWS в отдельных accounts

```mermaid
flowchart LR
  AG["Agents / users"] --> EDGE["Cloudflare or AWS WAF"]
  EDGE --> ALB["Prod account: ALB"]
  ALB --> APP["Windows EC2 ASG: 2 AZ"]
  APP --> Q[("SQS + DLQ")]
  Q --> WORK["Idempotent consumers"]
  WORK --> DB[("RDS MySQL Multi-AZ")]
  APP --> CACHE[("ElastiCache HA")]
  CACHE -.-> DB
  DB --> AI["AI jobs"]
  AI --> LLM["External paid LLM API"]
  GHA["GitHub Actions OIDC"] --> APP
  ST["Staging account: VPC/RDS/Redis/Client VPN"] -.->|"no route to prod"| APP
```

### B: чистая OSS-инфраструктура + собственный LLM inference

```mermaid
flowchart LR
  AG["Agents / users"] --> HAP["OSS HAProxy + WAF"]
  HAP --> APP["Linux VM ingest/web"]
  APP --> Q[("RabbitMQ quorum")]
  Q --> WORK["Idempotent consumers"]
  WORK --> DB[("MySQL Community HA")]
  APP --> CACHE[("Redis OSS AGPLv3 HA")]
  CACHE -.-> DB
  DB --> AI["Self-hosted AI queue / worker"]
  AI --> INF["OSS model serving on VM/own GPU/CPU"]
  OPS["OSS CI, OpenTofu, Prometheus/Grafana"] -.-> APP
  OPS -.-> INF
```

**Граница B:** для «полностью OSS» требуется OSS не только у serving runtime, но и у **выбранных моделей/разрешённых весов, драйверов, infra code, plugins и политики их коммерческого использования**. Просто скачать «open weights» недостаточно. Публичный исходный код TempCore — отдельное бизнес-решение; сейчас в PDF это закрытый коробочный продукт.

## 4. Монетизация B: OSS ≠ бесплатно для клиентов

**Сценарий монетизации — предложение архитектора, а не факт о продажах TempCompany.** Компания уже продаёт коробочные B2B-инсталляции, но условия лицензирования не даны. Если под «полностью OSS» подразумевается OSS код платформы, а не открытие TempCore, такая монетизация возможна как подписка на услуги при сохранении лицензии основного продукта. Если **сам TempCore тоже open source**, понадобятся права на публикацию и выбранная OSS-лицензия (с учётом зависимостей/коммерческого использования).

| Модель дохода | Что получает клиент | Как тарифицировать | Риски и совместимость B |
| --- | --- | --- | --- |
| **Paid support subscriptions** (приоритет №1) | Обновления безопасности, LTS/патчи, приоритетный support, помощь с MySQL/Rabbit/Redis, дежурство 8×5/24×7 (только при реальном coverage) | Организация/год + SLA tier, например Community/free; Business 8×5; Critical custom | Продаём **время/гарантии**, а не OSS-лицензию; SLA не выдавать без команды |
| **Implementation & migration** | Установка в инфраструктуре клиента, миграция старой коробки на новую OSS-сборку, rollout без простоя, tenant segmentation | Разовый фиксированный проект или time & materials | В договоре границы ответственности и data processing |
| **Managed operation by TempCompany** | Клиент покупает эксплуатацию/self-hosted OSS-stack под managed SLA **у TempCompany** | Ежемесячная SaaS/service fee + usage / seats | Тем самым TempCompany **продаёт** управляемый сервис, но **не использует сторонние managed-сервисы**; обосновать, что PDF запрещает именно потребление managed инфраструктуры. Не считать модель B выполненной без этого уточнения |
| **B2C freemium / hosted on OSS** | Бесплатный базовый отчёт и платный AI-тариф по лимиту, команды, экспорт, история, отчёты | Paid per-seat/team tiers + fair-use AI quota | Дорогое собственное inference, модель токенов, риск freemium злоупотреблений |
| **Training / workshops / certification** | Обучение IT-администраторов клиента, DR-учения, аудит производительности | Оплата за сессию / пакет onboarding | Высокая доля человеческих часов, ограничения масштабирования |
| **Integrations / professional services** | Встраивание в AD/SSO, HRIS, BI, отраслевые доработки и data residency | Fixed-price integrations + maintenance | Не вводить проприетарный runtime как обязательную часть строгого B; выполняется OSS-инструментами |
| **Open-core/dual licensing** | Дополнительные закрытые модули/права на коммерческую лицензию | Подписка / enterprise license | **НЕ входит в строгий B с полностью OSS программными компонентами**. Это только альтернативная бизнес-стратегия, требует изменения условия B |

**Рекомендуемый стек доходов для начала:** платные support tiers B2B + одноразовый onboarding/migration, а B2C freemium только после реальных замеров себестоимости self-hosted AI. **Не обещать 24×7 всем за фиксированную низкую цену.**

### Пример, только для иллюстрации unit economics

Если из исходных **200 B2B клиентов** гипотетически **20%** купят support contract **$300/месяц**, выручка: 200 × 20% × $300 = **$12,000/мес**. Это **не прогноз продаж** и не прибыль. Из этого надо оплатить 1st/2nd line support, DBA/SRE, on-call, runtime hardware, offsite backups, AI inference и security. При 40 компаниях и одном 2-часовом обращении в месяц уже **80 engineer-hours**, без аварий и build maintenance.

Unit economics:
- \`Gross margin = contracted revenue − attributable compute/storage/egress − support/on-call labor − AI inference cost\`.
- \`Cost per active tenant = all B operational monthly costs / truly active tenants\`.
- \`SLA tier price floor >= expected support workload + on-call reserve + infrastructure usage + failure risk margin\` (в терминах локальной выбранной валюты и политики договора).
- \`AI cost/user = reports/user × avg CPU/GPU sec/report × machine cost/sec + power+storage + retries\`.

**Осторожность:** полностью OSS не гарантирует юридическую возможность переименовать и продавать чужие проекты под своим брендом; нужны trademark и OSS license compliance. Бесплатные Community builds и платные support tiers не должны обманывать пользователей: исходный код лицензированного OSS сохраняет права лицензиатов.

## 5. TCO A1 / A2 / B (числа пока только сценарные)

| Вариант | Основные ежемесячные статьи | Статус чисел |
| --- | --- | --- |
| **A1** | VM+storage+offsite backups, paid external on-call/DBA, коммерческий WAF/monitoring, external LLM, security | Нет котировки хостера/провайдера; использовать сценарий OSS VM TCO как **базу и прибавить контрактные сервисы**, не double count оплаченные часы |
| **A2** | AWS EC2 Windows+RDS+SQS+ElastiCache+ALB/WAF+CloudWatch/GuardDuty+VPN (если требуется)+LLM | Имеется иллюстративная S3 смета ≈$3,932/мес с резервом **до** полного WAF/security/LLM; требуется AWS Calculator |
| **B** | OSS VM/storage/network, self-managed offsite backups, OSS CI/security/observability, 24×7 duty/DBA/AI inference CPU/GPU | Старый диапазон OSS VM TCO **$2,840–12,060/мес не включает self-hosted AI inference** и нельзя считать подтверждённым budget fit |

## 6. No-go решения и приоритеты

- **S0/S1:** B **BLOCKED**, пока TempCore Windows Service не прошёл Linux/.NET PoC, весь CI/security/IaC stack не прошёл OSS licensing audit, нет self-hosted inference. Никакого обещания «OSS только подменили AWS».
- **S2:** три профиля stage (A1/B в VM, A2 AWS) сравнивать при одинаковом batch/RPS/retention. Проверить idempotent ACK, SQL saturation, Redis fail и AI report latency/accuracy.
- **S3:** пилот имеет право на запуск **лишь у реально выбранного и проверенного варианта**. A1 платный support contract не подменяет DR и HA; A2 managed services не лечат DB connection storms; B нужен staffed on-call и самообслуживаемая AI inference.
- **S4/S5:** монетизация/масштаб: B2C freemium, support и paid integrations только после unit-economics и проверки tenant/PII/OSS trademarks; отдельно показать ценность OSS покупателю — прозрачность, переносимость и обслуживание.

## 7. Проверка источников и лицензий

- [OpenTofu](https://opentofu.org/faq/) — OSS альтернатива современному source-available Terraform, [Terragrunt](https://github.com/gruntwork-io/terragrunt/blob/main/LICENSE.txt) — MIT.
- [Redis 8 licensing](https://redis.io/legal/licenses/) — **AGPLv3 один из доступных вариантов Redis 8**, не считать все source-available лицензии OSS.
- [vLLM](https://github.com/vllm-project/vllm/blob/main/LICENSE), [Ollama](https://github.com/ollama/ollama/blob/main/LICENSE) — примеры OSS inference runtime, но **лицензия модели и аппаратно-программный стек проверяются отдельно**.
- [OSI Open Source AI Definition](https://opensource.org/ai/open-source-ai-definition) — веса, доступные для скачивания, не обязательно делают AI-модель open source.
- [AWS Pricing Calculator](https://aws.amazon.com/aws-cost-management/aws-pricing-calculator/) — базовый A2 бюджет подтвердить по региону, лицензиям, EC2/Redis, LLM отдельно.

**Документы исполнения:** [Stage architecture](11-stage-aware-architecture.md), [Full system design](00-full-system-design.md), [Incident IR-001](01-incident-remediation.md), [FinOps](../finops/2026-12-cost-model.md), [Roadmap](../roadmap/00-year-plan.md).
