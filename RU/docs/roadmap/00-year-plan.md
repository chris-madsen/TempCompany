# TempCompany — годовой roadmap инфраструктуры (12 месяцев)

> **Сначала о главном.** План разбит на стадии S0–S5 с критериями допуска. Следующий этап не начинается только потому, что пришла нужная дата.
>
> **Язык:** русский · [English edition](../../../EN/docs/roadmap/00-year-plan.md) · [Словарь сокращений](../ABBREVIATIONS.md). Исходные выводы и критерии оставлены без изменения.


**Дата планирования:** 2026-12-01. **Статус:** проект для защиты тестового; не согласованный и не начатый план реализации. **Источник:** «Brokeree test.pdf» (вымышленный сценарий). **Бизнес-рубежи из задания:** hosted B2B примерно через 6 месяцев; B2C/freemium и целевые ~100 000 активных пользователей на горизонте года. **Выбранный фокус:** P0 безопасность → устранение инцидента → воспроизводимая инфраструктура и мониторинг → pilot → B2C после измерений.

> **Каноническая архитектура:** [Полный System Design — требования, потоки данных, два варианта, миграция и критерии приёмки](../architecture/00-full-system-design.md). Этот roadmap описывает последовательность исполнения, а не заменяет архитектуру.

> **Главный принцип приоритизации:** реализация 12-месячного roadmap НЕ должна подменять ответ на короткое тестовое (45–90 мин). Для интервью читать [короткий README](../../README.md), [инцидент](../architecture/01-incident-remediation.md), [схемы A/B](../architecture/03-variants-selfhosted-hybrid.md) и первые три этапа. Остальное — расширение, а не обязательный объём задания.

## Архитектурный baseline и выбор A1/A2/B по исходному PDF

**Первыми читать:** [ARCH-OPTIONS-002: A1 paid self-hosted OSS, A2 paid Hybrid AWS, B strict OSS и монетизация B](../architecture/13-paid-options-and-oss-economics.md), [ARCH-STAGES](../architecture/11-stage-aware-architecture.md), [схемы и развёрнутый System Design](../architecture/00-full-system-design.md). [AWS design review](../reviews/2026-12-01-aws-well-architected-design-pass.md) и [BMAD checklist](../reviews/2026-12-01-bmad-infrastructure-checklist-pass.md) — исторические проверки предыдущей классификации, актуальные A1/A2/B отражены здесь.

**Режимы PDF:** **A — платные сервисы**, реализации **A1** собственные OSS runtime VM с paid DBA/backup/edge/LLM, **A2** Hybrid AWS managed; **B — 100% OSS** без платных лицензий/managed-сервисов на unmanaged VM, включая **собственное AI inference**. Никакой обратной нумерации. **A2 остаётся предварительным фаворитом**, A1 — платная self-hosted альтернатива, B — полностью OSS до доказательства совместимости Linux, OSS CI/IaC, модели AI и on-call.

**Принципы стадийности:** S0=исходные 4 VM/клиентский инцидент и безопасность; S1=A2 AWS baseline без workload, A1/B Linux+licenses/support PoC; S2=A2 AWS Staging (2 AZ network, app/RDS Single-AZ) с Redis/SQS/RDS, A1/B VM staging; S3=A2 Prod AWS 2AZ B2B limited pilot, A1 paid-service VM HA pilot, B self-operated OSS VM HA+local LLM; S4 B2C beta, S5 measured scaling. **Нельзя считать client-owned incident эксплуатационной аварией AWS**. TGW/Network account/Site-to-Site необязательны; Cloud Client VPN Entra SAML — только A2 Stage.

**FinOps:** S3 A2 условно ≈$3,932/мес с резервом 25% **до части WAF/security/LLM**, A1 VM TCO **плюс** внешний DBA/edge/LLM по котировке, B VM TCO **плюс** свой AI inference/24×7 по замерам. B может зарабатывать на поддержке/внедрении/обучении и B2C freemium; это выручка от услуг, а не бесплатная эксплуатация.

## 1. Карта стадий

| Стадия | Время | Цель и главный результат | Gate / что открывает следующую стадию |
| --- | --- | --- | --- |
| **0. Stabilize & Discover** | Недели 1–2 | Секреты/дампы, backup+restore, расследование MySQL, проверка агента/TempCore, baseline нагрузки | P0 privacy/secrets/restore закрыты; RCA с гипотезами и уверенностью; утраченные логи не блокируют S1 |
| **1. Foundation & Guardrails** | Недели 3–8 | IaC, AWS Organizations multi-account, networking/VPN, CI/CD, SAST/SCA, базовые SLO/alarms | QA сам устанавливает и откатывает на текущем QA; Dev/Demo RBAC, lead time; для A2 CloudTrail/IAM/OIDC foundation |
| **2. Architecture & Staging** | Месяцы 3–4 | Staging: A2 AWS (2 AZ network, app/RDS Single-AZ), A1/B VM; ingestion→durable queue→consumer, DB, web/AI, load/chaos, DAST, edge | Совместимость агента, tenant isolation, нагрузка, burst/DB outage, ACK reconciliation, drain и alert проверены в стенде |
| **3. Hosted B2B Pilot** | Месяцы 5–6 | Production выбранного варианта: A2 AWS 2 AZ / A1/B VM HA, canary нескольких B2B, DR/backup/FinOps/on-call и security review | Owner принимает risk register/SLO и письменно разрешает расширение |
| **4. B2C Beta** | Месяцы 7–9 | Freemium eligibility/quotas, небольшие когорты, anti-abuse, AI unit economics, права на данные | SLO, security и cost per tenant подтверждены данными реальных когорт |
| **5. Scale & Optimize** | Месяцы 10–12 | Контролируемый рост к **цели** ~100k активных пользователей, load-driven scale, retention/FinOps/DR | Рост не выше проверенной мощности; бюджет согласован под новую нагрузку |

**Нет автоматического перехода по календарю:** если stage gate провален, ограничиваем rollout, фиксируем blocker и исправляем. Открытый security/data-loss риск не снимается потому, что подошёл дедлайн.

## 2. Зависимости и границы

```mermaid
flowchart LR
  P0["0: Stabilize<br/>privacy, incident, baseline"] --> P1["1: Foundation<br/>accounts, IaC, CI/security"]
  P1 --> P2["2: Staging<br/>split TempCore, scale tests"]
  P2 --> P3["3: Hosted B2B pilot<br/>prod, canary, DR"]
  P3 --> P4["4: B2C beta<br/>quotas, abuse, LLM costs"]
  P4 --> P5["5: Scale toward 100k<br/>measured load + cost"]
  P2 -.->|"если PoC разделения TempCore провален"| BL["BLOCKED: нельзя обещать независимый ingestion"]
  P3 -.->|"если privacy, SLO или DR gate не пройден"| ST["STOP rollout"]
```

### Главные архитектурные артефакты и где они используются

| Документ / capability | Стадии | Что даёт |
| --- | --- | --- |
| [CAP-001: расчёт нагрузки и System Design checklist](../architecture/00-capacity-and-system-design-checklist.md) | 0, 2, 4, 5 | Нагрузка, storage, worst-case, sizing guardrails |
| [IR-001: MySQL incident](../architecture/01-incident-remediation.md) | 0, 2, 3 | Fault tree, RCA, runbook, chaos acceptance |
| [DDD/C4/DFD](../architecture/02-ddd-and-dfd.md) | 0, 2 | Данные, boundaries, privacy и ownership |
| [A/B: Self-hosted и Hybrid AWS](../architecture/03-variants-selfhosted-hybrid.md) | 0, 1, 2 | Выбор с деньгами/операционной нагрузкой |
| [AWS accounts/IaC](../architecture/04-aws-accounts-and-terraform.md) | 1, 2, 3 | Network/VPN, prod/stage separation, Terraform/Terragrunt |
| [SAML + Entra VPN](../architecture/08-identity-and-vpn.md) | 1 | AWS Client VPN user SAML vs IPsec Site-to-Site |
| [GitHub Actions и SQL](../architecture/09-github-actions-and-db-migrations.md) | 1–3 | AWS cloud release OIDC и N−1/N schema migrations |
| [Redis](../architecture/10-redis-role-and-failure.md) | 2–5 | Redis OSS / ElastiCache, cache TTL/failover и SQL fallback |
| [OBS-001: метрики и autoscaling](../architecture/05-observability-autoscaling.md) | 1–5 | SLI/SLO, scale by workload, DB guardrail |
| [SEC-001: Security/DevSecOps](../architecture/06-security-devsecops.md) | 0–5 | Cloudflare/WAF, GuardDuty, SAST/DAST/SCA |
| [WAFR-001: Well-Architected review](../architecture/07-aws-well-architected-review.md) | 1, 3, 5 | Шесть pillars, risk register, evidence |
| [FinOps модель](../finops/2026-12-cost-model.md) | 1–5 | Pilot estimate vs B2C forecast, Spot, cost optimization |
| [PRD-01/02](../prd/01-hosted-b2b.md) · [SDD spec](../../specs/001-hosted-foundation/spec.md) | 0–3 | Приёмочные сценарии |
| [SDD tasks](../../specs/001-hosted-foundation/tasks.md) | 0–3 | Зависимые инженерные задачи (не реализованы) |
| [Questions/Assumptions](../QUESTIONS.md) | 0–5 | Не утверждённые решения, открытые риски |

## 3. Стадии: результат, владельцы, решения

### 0 — Stabilize & Discover (первые две недели)

**Задачи:** ротировать пароли/LLM ключи; удалить реальные клиентские дампы из Dev/QA; вынести backup c DB VM и выполнить restore; снять .NET pool/MySQL telemetry; зафиксировать симптом, гипотезы и предел уверенности исторической RCA; воспроизвести burst/DB outage на S2. Проверить агентский retry/события batch и Linux compatibility. **Выход:** записанные симптомы, конкурирующие гипотезы, уровень уверенности (утраченные логи не блокируют S1), baseline bytes/batch/RPS/SQL, staging fixtures, независимые backup. **Владельцы:** .NET lead + DevOps owner + sysadmins, QA проверяет.

**Stop conditions:** не доказан safe backup; реальные sensitive dumps продолжают распространяться; нет владельца инцидента.

### 1 — Foundation & Guardrails (недели 3–8)

**Задачи:** выбрать режим A (A1 paid self-hosted OSS или A2 paid Hybrid AWS) либо B (строго OSS) и предварительный cost envelope; AWS Organizations minimal baseline (Management, Security, Log Archive, пустой Staging), IAM Identity Center/MFA, SCP/CloudTrail/GuardDuty по стоимости, Terraform/Terragrunt state и policy. GitHub Actions OIDC roles для будущего staging, PR security checks и мониторинг текущих VM. **Код в AWS пока не развёрнут**: Client VPN Entra SAML и полноценный stage release только S2; Prod ASG/RDS и prod environment approval только S3; TGW/Network/Tooling accounts опциональны при позднейшей необходимости.

**Выход:** staging account/bootstrap и IAM/OIDC доступны, организационный audit проверен; нет облачного приложения/Prod runtime. На S1 QA самостоятельно устанавливает и откатывает сборку TeamCity на текущем Windows QA, Dev/Demo имеют отдельные права, smoke и аудит; измерен lead time против 1–2 дней. Испытания cloud deployment/rollback — S2. [Legacy delivery](../architecture/14-legacy-windows-delivery.md). **Владельцы:** platform owner, security reviewer, release owner, sysadmins. **Gate:** устранены P0 IAM/secrets/network findings.

### 2 — Architecture & Staging (месяцы 3–4)

**Задачи:** PoC разделения TempCore, ingress→durable SQS→bounded idempotent consumer→MySQL; **Redis read-cache/tenant quotas**, протестировать его failover/SQL fallback; фоновый AI workload; SLO и autoscaling по batches/s и backlog/worker; Cross-tenant negative tests; WAF/Cloudflare origin lock; ZAP DAST в staging. Run capacity baseline 1M events/hour + burst 2k/10k requests/s в отдельном stress-test, DB outage 15–20 мин, DLQ/replay.

**Выход:** тестовый протокол ACK reconciliation, SQL throughput, N-1 capacity, масштабирование + DB connection guardrails, privacy proof. **Gate:** воспроизводимый burst/DB outage, сверка ACK batch IDs с MySQL, отсутствие дублей в тесте, drain и alert дежурному доказаны; если нет — нет запуска hosted. Историческая точная RCA не обязательна.

### 3 — Hosted B2B Pilot (месяцы 5–6)

**Задачи:** production private EC2 Windows 2 AZ + ALB/edge + SQS/RDS Multi-AZ + ElastiCache Redis OSS Multi-AZ; **GitHub Actions release approvals и N−1/N backwards-compatible SQL migrations**, rollout canary по нескольким организациям; DR restore/PITR, alert-to-on-call, cost anomalies, AWS Well-Architected review и риски с owner; договориться о часах поддержки, retention, privacy/LLM DPA.

**Выход:** ограниченный B2B pilot, weekly SLO reports, budget dashboard; готовность остановить rollout. **Gate:** разрешение владельца на расширение, подтверждённые RTO/RPO и работающие security controls. **Не мигрировать 200 компаний разом**.

### 4 — B2C Beta (месяцы 7–9)

**Задачи:** freemium quota/authorization, изоляция индивидуальных пользователей/команд, tenancy и биллинг **через проверенный провайдер** (не собственная платёжная система); WAF anti-abuse, bot, 429-safe agent behavior; LLM token/cost budgeting и отчетность per cohort. Расширять нагрузку по ступеням при соблюдении p95 ack/queue age. **Выход:** работающая beta с измеренной экономикой и оценкой retention. **Gate:** negative security tests и фактические расходы на активного пользователя не нарушают approved budget.

### 5 — Scale & Optimize (месяцы 10–12)

**Задачи:** наращивать пользователей только с canary + performance/cost gates; нагрузочные профили до цели 100k active (не тождественно concurrent); rightsizing, оптимизация Windows→Linux там, где proven compatible, Hot/Cold retention, Spot на retry-safe jobs, при необходимости HA/DR улучшения. Quarterly Well-Architected + chaos + cross-account audit. **Выход:** capacity + unit-economics envelope с доказательствами, roadmap следующего года.

**Важно:** цель 100 000 — цель бизнеса, не обещание инженера. Если cost forecast вышел из «нескольких тысяч», нужно изменить продуктовые квоты/сроки хранения/план роста или получить отдельный бюджет.

## 4. Кто владеет решением и кто имеет право действовать

| Контур | Ответственный | Change authority |
| --- | --- | --- |
| Продукт/приоритеты, pricing, data retention | Product owner | Принимает B2B/B2C scope, quotas, risk/budget |
| TempCore/.NET/API/данные | Backend tech lead | Принимает изменения контрактов и DB schema, review |
| Инфраструктура/сеть/IaC/SLO | DevOps/platform owner | Terraform plan/review, наблюдаемость, SSM и alarms |
| Хосты/non-prod и on-prem VPN | Sysadmins | Сетевые доступы, ОС, backups совместно с platform owner |
| Качество/нагрузка/DAST | QA + .NET + DevOps | Evidence test execution, negative tenant tests |
| Security/Privacy | Назначенный security/data owner (пока UNKNOWN) | Approves threat/privacy decisions, exceptions |
| Релиз/дежурство | Назначенные release owner, on-call rota (пока UNKNOWN) | Продуктовый release и incident escalation |

Никакого фиктивного «24×7 DevOps» без назначения ротации; ночные инциденты и правила реагирования должны соответствовать реальному штату.

## 5. KPI, gate и честная фиксация неопределённости

**Основные KPI:** Golden Signals (Latency/Traffic/Errors/Saturation) по ingestion/web+Redis/queue/AI, SLO burn rates, valid durable ACK success %, p95 ack latency, SQS oldest age / drain time, incidents MTTR, DB connection waits, lost-or-duplicated acknowledged events in drills, cost per million accepted events, AI cost per generated report, lead time to deploy, change failure rate, restored RTO/RPO.

**Еженедельно:** SLO и cost review + risk register. **Ежемесячно:** gate checklist, security scanner exceptions, forecast. **Ежеквартально:** Well-Architected, backup restore, chaos exercise.

**Нельзя объявлять gate пройденным** только потому, что документация есть. Все стадии здесь **NOT STARTED**, PoC и тесты **NOT RUN**, owner approval **NOT RECEIVED**. Числа (например, SLO 99,9%, RTT p95 <500 мс, RTO/RPO) — гипотезы до измерений.

## 6. Что сознательно не делаем до Pilot

EKS/Kubernetes на всех workload ради самого Kubernetes, полный rewrite TempCore, Kafka, глобальное event sourcing, собственный LLM hosting, межрегиональный active-active, полный B2C billing и миграция всех клиентов. Эти решения добавляют стоимость и риски без доказательств, что они нужны к месяцу 6.

**Документирование стадий:** [Стадия 0](01-stage-0-stabilize.md) → [Стадия 1](02-stage-1-foundation.md) → [Стадия 2](03-stage-2-staging.md) → [Стадия 3](04-stage-3-pilot.md) → [Стадия 4](05-stage-4-b2c-beta.md) → [Стадия 5](06-stage-5-scale.md).


**Финальная маркировка по PDF:** A = платные сервисы (**A1 self-hosted OSS с оплачиваемым support/backup/edge/LLM**, **A2 Hybrid AWS managed**), B = strict OSS на self-operated VM с собственным OSS inference. Исторический A2 сценарий с TGW/Site-to-Site: ≈$4 099 с резервом; default A2 S3 без необязательного TGW/Site-to-Site: ≈$3 932 с резервом 25% **до** WAF/LLM/новых security расходов. S2 ≈$836 условно, S4/S5 не оценены; нужен AWS Pricing Calculator и утверждение бюджетного лимита. GitHub Actions OIDC — **только A2 cloud**; в B строго OSS CI/OpenTofu. [Полная таблица](../architecture/13-paid-options-and-oss-economics.md).

## 7. Поперечный roadmap: техническая диагностика клиента и наблюдаемость AI

**Дизайн:** [OBS-CLIENT-001](../architecture/12-client-and-ai-observability.md). Это новое предлагаемое требование, а не утверждение, что исходный desktop-агент является автономным LLM-агентом. Серверный LLM работает в контексте AI Reports.

| Когда | Обязательный результат | Что откладываем |
| --- | --- | --- |
| S0 (W1–2) | Inventory существующих agent logs, last sync, retries, privacy fields; без новых сервисов | Cloud diagnostics gateway |
| S1 (W3–8) | Версионируемая diagnostics schema, ограниченный локальный buffer, privacy review, client→server tracing PoC | Production exporters |
| S2 (M3–4) | Staging \`/api/diagnostics\` + private OTel gateway, synthetic trace через SQS, GenAI metrics; PII/failure tests | Mass rollout на клиентов |
| S3 (M5–6) | Минимальная prod диагностика **только** B2B pilot tenants, sampled traces, AI token/cost/errors и on-call | Полные prompts/outputs и debug uploads |
| S4 (M7–9) | B2C cohort health, controlled support mode, synthetic AI report evaluations, unit economics | Постоянный 100% trace capture |
| S5 (M10–12) | Real-world telemetry capacity, cardinality/sampling/retention budgets; worst-case 100k online stress | Скрытый дополнительный activity tracking |

**Stage gate:** при отказе telemetry не отказывать в durable ACK бизнес-событий; нельзя собирать raw URL/window titles, токены, полный prompt/output в metrics/logs/traces. Для реализации требуется approval владельца privacy, стоимость telemetry и действительный тест. **SDD:** [TC-029—TC-032](../../specs/001-hosted-foundation/spec.md), [задачи](../../specs/001-hosted-foundation/tasks.md). Статус **NOT STARTED**.


**Общие уточнения gates:** S0 — исторический RCA с неопределённостью, P0 security/restore обязательны; S1 — self-service Dev/QA/Demo ([TC-035](../../specs/001-hosted-foundation/spec.md#tc-035)); S2→S3 — проверяемый fault scenario ([TC-036](../../specs/001-hosted-foundation/spec.md#tc-036)). A2 сеть S2 в двух AZ, но app/RDS single-instance. [Стадийная архитектура](../architecture/11-stage-aware-architecture.md).
