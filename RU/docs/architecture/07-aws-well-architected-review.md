# WAFR-001. Gap-review по AWS Well-Architected — 6 pillars

> **Сначала о главном.** Шесть направлений AWS Well-Architected помогают проверить полноту проекта, но документ не является подтверждением реальной облачной эксплуатации или официальной проверки.
>
> **Язык:** русский · [English edition](../../../EN/docs/architecture/07-aws-well-architected-review.md) · [Словарь сокращений](../ABBREVIATIONS.md). Все цифры, гипотезы и ограничения ниже сохраняют исходный статус.


> **Обновление после независимых design reviews 01.12.2026:** топология зависит от стадии. Источник истины о наличии AWS/on-prem ресурсов — [stage architecture](11-stage-aware-architecture.md). **S0** исходные Windows VM, **S1** IAM/GHA/landing zone без runtime, **S2** Staging (2 AZ network, app/RDS Single-AZ) с Client VPN Entra SAML напрямую в staging VPC и Redis single-node, **S3** Prod AWS 2AZ + RDS/Redis HA и ограниченная B2B cohort, **S4–S5** B2C и измеряемое масштабирование. **TGW/Network account/Site-to-Site необязательны**, если нет маршрутизации между несколькими VPC/офисными серверами. Инфраструктурные controls пока PLANNED, не VERIFIED.


**Дата:** 2026-12-01. **Статус:** **DESIGN REVIEW / НЕ ПРОЙДЕНА формальная AWS Well-Architected Review**. Отдельный свежий AWS skill-based проход: [finding log](../reviews/2026-12-01-aws-well-architected-design-pass.md), BMAD — [findings](../reviews/2026-12-01-bmad-infrastructure-checklist-pass.md). Здесь выполнен экспертный gap-анализ архитектурного предложения на основании [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/userguide/waf.html), а не проверка реально запущенного AWS workload. Примеры account topology и controls — [AWS Multi-Account](04-aws-accounts-and-terraform.md).

**Шкала:** HRI (High Risk Issue) / MRI (Medium Risk Issue) — предварительная классификация по характеру риска, не официальная метка AWS WA Tool. Для официального review нужно создать workload в AWS Well-Architected Tool, пройти вопросы, сохранить milestone и план улучшений.

## 1. Матрица шести pillars

| Pillar | Что требуется именно TempCompany | Решение и артефакт | Текущие пробелы |
| --- | --- | --- | --- |
| **Operational Excellence** | Кто деплоит, кто получает alert ночью, как действовать при MySQL saturation | [Runbook](01-incident-remediation.md), [Observability](05-observability-autoscaling.md), CI/CD + Terragrunt | **HRI:** сейчас нет on-call, автоматического деплоя, централизованных метрик/логов, rehearsal |
| **Security** | Данные о действиях сотрудников и ключ LLM, tenant isolation, trusted origin и IAM | [Security/Cloudflare/DevSecOps](06-security-devsecops.md), multi-account, SSO/SCP/GuardDuty, WAF | **HRI:** клиентские dumps в Dev/QA, секреты в appsettings, privacy/tenant model не проверены |
| **Reliability** | Сбой одного TempCore/MySQL не выключает всех tenants; проверяемые restore/DR | Ingest→queue→consumers, RDS Multi-AZ, 2 AZ app, SQS DLQ, [incident](01-incident-remediation.md) | **HRI:** текущая single-VM DB и бэкап на ней, нет tests, zero-loss после DB restore не гарантирован |
| **Performance Efficiency** | Нагрузка при 100k активных users, batch burst, RPS vs events/s, LLM concurrency | [Capacity model](00-capacity-and-system-design-checklist.md), [Scaling](05-observability-autoscaling.md) | **HRI/MRI:** не измерены concurrency, batch size, SQL throughput, Windows warmup |
| **Cost Optimization** | Несколько тысяч $/мес при росте объёма данных и вечернем LLM | [FinOps модель](../finops/2026-12-cost-model.md), budgets/tags, idle staging, retention, rightsizing | **MRI/HRI при launch:** модель условная, не включает Cloudflare/WAF/часть security и реальную LLM, 100k не оценены |
| **Sustainability** | Не держать 24×7 ненужную мощность, не переносить избыточные данные без нужды | Выключение staging по расписанию, правильный sizing, data retention, autoscaling, Spot для retry-safe tasks | **MRI:** нет измерений EC2 utilization, data growth и устаревших архивов |

**Вывод:** текущая архитектура пока **не соответствует критериям «проверена»** ни одного pillar, потому что нет развернутого workload и протоколов испытаний. Выбранные решения могут снижать риски после реализации.

## 2. Скоуп и архитектура, оцениваемая как workload

```mermaid
flowchart LR
  AG["Desktop agents / users"] --> E["Edge: Cloudflare WAF или AWS WAF"]
  E --> ALB["Prod account: ALB / TLS"]
  ALB --> ING["Private Ingestion Windows EC2 ASG, 2 AZ"]
  ING --> Q[("SQS + DLQ")]
  Q --> C["Idempotent consumers"]
  C --> DB[("RDS MySQL Multi-AZ")]
  ALB --> WEB["Private Web EC2 ASG, 2 AZ"]
  WEB --> DB
  C --> AI["Async AI job queue / workers"]
  AI --> LLM["External LLM API"]
  DC["On-prem Dev/QA/Test"] -->|"VPN → Stage ONLY"| ST["Staging AWS account"]
  SEC["Security / Log Archive accounts"] -.-> ING
  SEC -.-> DB
```

**Границы риска:** Cloudflare — отдельная внешняя зависимость; Internet-facing ALB origin должен быть закрыт от bypass. VPN/off-prem test не должен давать доступ к prod. Приложение нельзя считать отказоустойчивым только за счёт RDS HA, если SQL и .NET остаются взаимно блокирующими.

## 3. Operational Excellence

**Краткосрочно P0:** GitHub Actions immutable artifact + OIDC IAM roles, Entra SAML Client VPN только до staging, IaC pull-request review, staging acceptance, rollback code, DB migrations Expand/Migrate/Switch/Contract с N−1/N совместимостью и отдельным contract approval, incident owner, on-call rota, metric-based alerts, postmortem и runbooks. **Обязательно:** алерт реально доходит до назначенного человека и проверен в учении. Для продакшена — non-peak release window и canary/rolling без активного RDP.

**Review evidence:** dashboard по ingestion/DB, запись deploy с commit/artifact SHA, incident drill с timeline, назначенные владельцы, выполнение rollback. **Недопустимый статус:** «настроили CloudWatch» без рабочего оповещения.

## 4. Security

**P0:** убрать дампы и секреты, IAM Identity Center/MFA, запрет prod direct RDP/SSH, SCP guardrails, CloudTrail org trail в Log Archive, GuardDuty delegated admin и Security Hub findings; AWS Config/Access Analyzer по бюджету. Проверить TLS, Data Protection, tenant auth, outbound LLM redaction/privacy, SAST/DAST/SCA/IaC policy gates.

**WAF choice:** либо Cloudflare proxied DNS/Managed Rules + origin lock down, либо AWS WAF Web ACL на ALB; оба допускают defense-in-depth, но **не** считать двойную покупку обязательной. Выбранный вариант проходит origin-bypass и false-positive testing, включая API desktop agents. См. [security](06-security-devsecops.md).

**Review evidence:** IAM policy tests, actual CloudTrail delivery, synthetic GuardDuty finding, CF origin bypass denied, negative cross-tenant API tests, SBOM, ZAP staging report и отсутствие реальных dumps/ключей.

## 5. Reliability

**P0:** API 202 только после durability, idempotency, SQS backlog, DLQ и poison messages, максимальные consumer connection budgets, RDS Multi-AZ + PITR, S3/backup independence, AZ separation и capacity N-1 в рабочие часы. **P1:** автоматическое recovery, более строгий RPO при соответствующем бизнес-требовании.

**Тонкость:** RDS Multi-AZ standby не read-replica. Failover не означает отсутствие latency spikes и не решает «MySQL connections exhausted». Потеря БД, восстановление из старого PITR и уже удалённые из SQS сообщения нарушают обещание zero-loss — при нулевом RPO нужен отдельный durable event archive/replay.

**Review evidence:** выключение MySQL 15–20 мин, AZ outage simulation, полная эвакуация workers, duplicate replay, restore в другом окружении с реальными RTO/RPO и проверкой данных.

## 6. Performance Efficiency

**P0:** отдельно events/s, RPS, batch/event, активные агенты, payload size, SQL throughput и p95 ack latency. Под 1 млн events/h невозможно честно выбрать EC2/RDS без нужных данных.

**Scale:** ingestion/web по RequestCountPerTarget/измеренной batches/s per target при guardrails CPU/memory, consumers по SQS backlog per worker и DB headroom; LLM по provider quota, очереди и deadline; DatabaseConnections/SQL locks — алерт/ограничение consumers, а не повод бесконечно добавлять EC2.

**Review evidence:** 1 млн events/hour baseline, burst до 2k/10k batches/s *как стресс*, N-1 capacity test, ASG boot/warmup, SQL index profiling, проверенный max concurrency.

## 7. Cost Optimization

**P0:** Cost Allocation Tags, budget + forecast/anomalies, ограничение max-ASG, LLM cost/tenant, payload/retention, стабильное baseline On-Demand; Spot только на доп. idempotent jobs. До запуска уточнить AWS quote для Windows EC2, RDS, EBS, NAT, TGW, WAF/Cloudflare, security detections, LLM и backoffice.

**Pilot estimate:** предыдущие $2 891/$3 614 не включали Redis и Client VPN; новая S3 модель ≈$3 145/мес и ≈$3 932 с резервом 25% **без необязательных TGW/Site-to-Site**, до WAF/GuardDuty/LLM и quote. **Не полная цена B2C**. Security, WAF и LLM требуют добавочного сценария в FinOps. Если больше бюджета, менять scope/retention/scale, не незаметно снижать требования security.

## 8. Sustainability

- Правильно настраивать горизонтальное масштабирование, а не держать 100% возможной нагрузки постоянно.
- Использовать scheduled off для non-prod при отсутствии ночных тестов и учитывать RDS/ALB/NAT fixed fees.
- Определить data lifecycle и удалить ненужные персональные данные; уменьшить объём логов и AI input tokens без потери расследуемости.
- Исключить неиспользуемые EC2/EBS/snapshots и повторный overprovision.
- Измерять: utilization, payload/tenant, storage/GiB per 1 млн events, compute-hour per 1 млн events.

## 9. Условия review по стадиям

| Когда | Что проверить | Exit gate |
| --- | --- | --- |
| W0–2 | Incident/security high risks и assumptions | Есть владельцы, безопасные тестовые данные, диагностика |
| Month 1–2 | Landing zone + IAM/SCP/CloudTrail + deploy + observability baseline | Ограничены сетевые доступы, логирование, CI gates |
| Month 3–4 | Staging load/chaos, DAST, RDS backup/restore, SLO math | Устранены подтверждённые P0 gaps |
| Month 5–6 | Pilot readiness, cost and incident drills, Well-Architected Tool review | **Нет необъяснённых P0/HRI**, owner согласовал remaining risks |
| Month 7–9 | B2C beta cohorts и quarterly architecture review | SLO и unit economics подтверждены измерениями |
| Month 10–12 | B2C ramp и sustainability/cost re-review | Scale only by observed demand, new cost envelope approved |

**Нельзя выдавать текстовый gap-review за официальную проверку AWS Well-Architected.** Статусы review tool milestones: **NOT RUN**; security scanners, Terraform и cloud performance tests: **NOT RUN**.

**Официальные источники:** [шесть pillars](https://docs.aws.amazon.com/wellarchitected/latest/userguide/waf.html); [AWS Well-Architected Tool](https://docs.aws.amazon.com/wellarchitected/latest/userguide/tool.html); [AWS Security Reference Architecture](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/security-tooling.html).


**Дополненная оценка Well-Architected (2026-12-01):** Redis ElastiCache OSS в production должен иметь Multi-AZ failover, staging может быть Single-AZ с согласованным риском; при отказе кэша bounded MySQL fallback предотвращает повторный connection saturation. Golden Signals по клиентским путям + error budget burn alerts обязательны. Site-to-Site IPsec и Client VPN SAML Entra — разные механизмы. Бюджет пилота пересчитан в [FinOps](../finops/2026-12-cost-model.md), исторический all-options прогноз ≈$4 099/мес; новый staged default S3 ≈$3 932/мес с 25% резервом до WAF/LLM/security и без необязательных TGW/Site-to-Site. Бюджет **НЕ утверждён**.


## 10. Поперечный риск: клиентская observability и GenAI

[OBS-CLIENT-001](12-client-and-ai-observability.md) относится к нескольким pillars:

- **Operational Excellence:** sync health на клиенте → безопасная корреляция request/queue/DB, measurable SLO, support diagnostics.
- **Security:** privacy allowlist/retention, отсутствие raw URL/окон, prompt content, tenant auth, недоверенный traceparent, Collector не доступен из интернета напрямую.
- **Reliability:** diagnostics failure не блокирует основную activity ingestion, локальный buffer diagnostics ограничен и уступает бизнес-очереди.
- **Performance:** нагрузка диагностического потока считается отдельно от events/hour (100k online × 1/300 сек ≈333 доп. RPS, если выбран отдельный heartbeat).
- **Cost Optimization:** sampling, cardinality и retention, расходы CloudWatch/Collector/Storage и AI report cost/tenant.
- **Sustainability:** не экспортировать миллионы однотипных успешных logs и 100% traces.

**Stage evidence:** S0 только local inventory; S1 schema/PoC; S2 synthetic Staging; S3 pilot-only Prod; S4 beta cohorts; S5 measured capacity/FinOps. **Реальные Well-Architected Tool review и испытания пока не выполнены.**
