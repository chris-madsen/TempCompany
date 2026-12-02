# ARCH-STAGES — архитектура по стадиям S0–S5

> **Сначала о главном.** Это опорная карта по стадиям. В S0 AWS ещё нет, в S1 создаётся основа, в S2 тестируем staging, в S3 — небольшой production-пилот, а S4–S5 зависят от измерений.
>
> **Язык:** русский · [English edition](../../../EN/docs/architecture/11-stage-aware-architecture.md) · [Словарь сокращений](../ABBREVIATIONS.md). Все цифры, гипотезы и ограничения ниже сохраняют исходный статус.


**Статус:** проект, ни один AWS-ресурс не развёрнут. **Дата:** 2026-12-01. **Основания:** [AWS design review](../reviews/2026-12-01-aws-well-architected-design-pass.md), [BMAD 16-section review](../reviews/2026-12-01-bmad-infrastructure-checklist-pass.md), [roadmap](../roadmap/00-year-plan.md). **Правило:** не переносить целевое состояние S5 в S0–S2. Каждый stage имеет отдельный runtime footprint, аккаунты, данные, gates, риски и стоимость.

## 0. Названия архитектур — единая маркировка PDF

| Режим задания | Реализации | Ограничения |
| --- | --- | --- |
| **A — платные сервисы разрешены** | **A1: Self-hosted OSS runtime + paid support/backup/edge/LLM**, **A2: Hybrid AWS managed** | Можно покупать managed components, платную поддержку и лицензии. Бюджет несколько тысяч $/мес, выбор обосновать |
| **B — полностью Open Source** | **B: Self-operated OSS на собственных/unmanaged VM**, включая OSS CI/IaC/WAF/IdP и **собственное LLM inference** | Нет платных лицензий и потребляемых managed-сервисов; аренда IaaS/труд инженеров разрешены, но TCO нужен |

Буквы **теперь совпадают с PDF**, никаких «внутренних B=OSS/A2=Hybrid». **A1/A2 — две технические реализации одного платного варианта A**, B — альтернативный режим. Дополнительная операционная монетизация продукта B (support/внедрение/обучение/B2C) — отдельная бизнес-модель, не способ сделать платные сервисы частью B. [Полное сравнение и экономика B](13-paid-options-and-oss-economics.md).

**Неизменные общие исходные условия S0:** 4 VM Windows, MySQL, TeamCity+Jira+RDP. В A2 с S1/S2 — GitHub Actions OIDC, Entra ID SAML Client VPN для инженеров staging, Redis с S2. В A1/B — Linux+OSS components с S2 только после PoC; **B не может включать external managed LLM, платный CI, современный BUSL Terraform, Windows runtime** без нарушения режима. **B требует OpenTofu** и самостоятельного OSS inference (или отдельного согласованного исключения, после которого нельзя называться strict B).

## 1. Stage inventory: что действительно появляется и когда

| Stage | Время | On-prem / код | AWS accounts | Runtime / изменения |
| --- | --- | --- | --- | --- |
| **S0: As-Is + Stabilize** | W1–2 | Исходные DEMO/DEV/QA Windows VM и DB MySQL VM; TeamCity/Jira. Клиентские коробки на своих серверах | **Нет AWS workload** | Секреты, privacy, off-host backup/restore, диагностика .NET/MySQL |
| **S1: Foundation** | W3–8 | TeamCity выполняет self-service deploy/rollback Dev/QA/Demo on-prem по ролям. .NET PoC contract+Linux compatibility | Management/Organizations, Log Archive, Security и Staging account **без обязательного app runtime** | GitHub Actions OIDC roles для Staging, Terraform/Terragrunt state/guardrails. **Нет TGW, prod ASG/RDS** |
| **S2: AWS Staging (A2 paid Hybrid)** | M3–4 | Dev/QA on-prem, синтетические данные | Staging VPC + Security/Logs, **prod пустой или не создан** | Windows EC2 app/ingest PoC, SQS+DLQ, RDS Single-AZ, **single-node Redis**, ALB, CloudWatch/OTel, **Client VPN Entra SAML напрямую в staging VPC**, GHA OIDC |
| **S3: Hosted B2B pilot** | M5–6 | Dev/QA и коробочные клиенты продолжают работать, без массовой миграции | Production **отдельный account/VPC**, Security/Logs central. **Network account только если реально нужен транзит** | 2 AZ: ALB/WAF, Windows ASG ingress+web после PoC, SQS/DLQ, consumers с DB cap, **RDS MySQL Multi-AZ**, **Redis primary+replica Multi-AZ**, backups/PITR, SSM; IAM Identity Center; GitHub Actions prod approval. **Нет VPN-маршрута к prod** |
| **S4: B2C beta** | M7–9 | Legacy QA/Dev сохранены | Те же stage/prod accounts; новые аккаунты **не обязательны** | S3 infra + B2C auth/tenancy, freemium quota, fair-use/abuse limits, отдельная AI jobs queue при необходимости, cost metering per user/tenant; когорты по capacity |
| **S5: Controlled scale** | M10–12 | On-prem сокращать только при ROI | Опциональные Network/Tooling/DR accounts **по необходимости** | По замерам расширить/разнести ASG/RDS/Redis; если нужно — изолированные tenant cells и отдельные DB/queue failure domains, Linux Worker/Spot после PoC |

**Разница принципиальна:** S0/S1 — без hosted runtime; S2 — **неотказоустойчивый staging**, S3 — HA для ограниченного B2B pilot, S4/S5 — продуктовые и технические требования B2C.

## 2. S0 — фактическое состояние, без вымышленного облака

```mermaid
flowchart LR
  TC["TeamCity build"] --> J["Jira ticket: номер сборки"]
  J --> OPS["Сисадмин: ручной RDP deploy"]
  OPS --> D["VM-DEMO Windows: 2 TempCore"]
  OPS --> V["VM-TEST Dev Windows"]
  OPS --> Q["VM-TEST QA Windows"]
  D --> DB[("VM-DB Windows: MySQL 8 ~300 GB; backup same disk")]
  V --> DB
  Q --> DB
  B2B["200 коробочных B2B клиентов: собственные серверы"]
```

В S0 **нет** SQS, Redis, AWS, autoscaling, 2 AZ. Исправляем безопасность, резервное копирование, диагностику и процедуру restore **без смены протокола агентов**.

## 3. S1 — foundation без преждевременного production

```mermaid
flowchart LR
  DEV["On-prem 4 VM + TeamCity/Jira"] --> GIT["GitHub Actions: IaC CI / OIDC staging"]
  subgraph ACC["AWS Organizations - bootstrap, minimal"]
    MG["Management/billing + Identity Center"]
    SEC["Security baseline"]
    LOG["Log Archive - org CloudTrail"]
    ST["Staging account - bootstrap only"]
  end
  GIT -->|"OIDC + scoped STS"| ST
  ST -.-> LOG
  MG --> SEC
  MG --> LOG
```

**Не строим:** Transit Gateway, Site-to-Site VPN, public prod ALB/RDS или Redis HA заранее. На S1 нужны IAM/SCP, CloudTrail, договорённости по Terraform modules и smoke тест identity. Нет dedicated tooling account, пока GitHub Actions с OIDC выполняет нужный CI/CD.

## 4. S2 — staging только для тестов

```mermaid
flowchart LR
  QA["Dev/QA engineers"] --> IDP["Entra ID SAML MFA"]
  IDP --> CVPN["Client VPN - Staging account: VPC association"]
  CVPN --> APP["Private Windows EC2 staging"]
  GHA["GitHub Actions OIDC → stage role"] --> APP
  TEST["Synthetic agents"] --> ALB["Staging ALB: 2 AZ subnets + WAF test rules"]
  ALB --> ING["Ingestion prototype"]
  ING --> QUEUE[("SQS Standard + DLQ")]
  QUEUE --> CON["Bounded consumer: idempotent SQL"]
  CON --> DB[("RDS MySQL Single-AZ; DB subnet group 2 AZ")]
  WEB["Web/API prototype"] --> REDIS[("Single-node Redis OSS")]
  WEB --> DB
  REDIS -.->|"guarded fallback"| DB
```

Client VPN **в Staging account + VPC subnet association, без TGW**. Для одного VPC это проще; Entra SAML IdP для Client VPN находится в соответствующем AWS account. Site-to-Site VPN нужен только если **внутренние VM** должны маршрутизироваться в staging; тогда сравнить direct VGW на VPC с будущим TGW. VPN failure **не должен прерывать внешний ingestion**. **S2: сеть в двух обычных AZ Frankfurt:** ALB использует две подсети (разные AZ, /27 или крупнее и минимум 8 свободных IP в каждой); private DB subnet group — две AZ. App EC2 и RDS instance остаются в одной AZ, Redis single-node; вторая AZ не означает второй сервер или standby. [AWS ALB](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html#subnets-load-balancer), [RDS VPC](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html). Stage не доказывает HA: для S3 отдельно временно прогнать HA-like failure tests.

## 5. S3 — pilot production после gate S2

```mermaid
flowchart TB
  AG["Ограниченная B2B cohort + агенты"] --> EDGE["Cloudflare WAF или AWS WAF: choice gate"]
  EDGE --> ALB["Internet ALB 2 AZ: origin locked if Cloudflare"]
  subgraph PROD["AWS Production account / isolated VPC"]
    subgraph A["AZ-a private subnets"]
      I1["Ingress Windows EC2 a"]
      W1["Web Windows EC2 a"]
      D1[("RDS writer")]
      R1[("Redis primary")]
    end
    subgraph B["AZ-b private subnets"]
      I2["Ingress Windows EC2 b"]
      W2["Web Windows EC2 b"]
      D2[("RDS standby")]
      R2[("Redis replica")]
    end
    SQ[("Regional SQS + DLQ")]
    C["Idempotent consumer ASG: bounded DB connections"]
    AI["AI jobs: LLM quota"]
    BK[("Managed backups/PITR")]
  end
  ALB --> I1
  ALB --> I2
  ALB --> W1
  ALB --> W2
  I1 --> SQ
  I2 --> SQ
  SQ --> C
  C --> D1
  W1 --> R1
  W2 --> R1
  W1 --> D1
  W2 --> D1
  D1 <-.-> D2
  R1 <-.-> R2
  D1 -.-> BK
  AI --> D1
  AI --> LLM["External LLM API — minimized data"]
  OPS["Engineer Entra → IAM Identity Center"] -->|"scoped role + SSM approval,\nNO VPN to prod"| I1
```

**Обработка:** SQS Standard может дублировать/переупорядочивать; consumer ACK/delete **после** SQL commit, уникальность по tenant+agent+event и controlled retry. При MySQL PITR в момент раньше удалённого из SQS сообщения часть ранее подтверждённых событий может исчезнуть: выбрать продуктовый RPO или независимый журнал с replay. **Нельзя обещать zero loss без такого доказательства.**

**Эксплуатация:** ALB/ingestion SLO от durable queue ACK; Web read и AI deadline отдельно; Redis failover с bounded SQL fallback; DB connection budget и нагрузочные N−1 tests. Prod не подключен к офисному VPN: управление IAM Identity Center/SSM/GHA OIDC с audit/approval.

**Предел pilot:** два AZ — минимальная топология, **не доказанная capacity для 100k**. Тип EC2/Redis/RDS определяется SQL/agent benchmarking S2.

## 6. S4–S5: эволюция B2C, опциональные cells

```mermaid
flowchart LR
  BETA["B2C beta cohorts"] --> EDGE["WAF / quotas / per-user auth"]
  EDGE --> API["Shared ingress (S4): scaled by measured RPS"]
  API --> SQ[("SQS intake")]
  SQ --> DB[("RDS/Redis current topology")]
  API --> READ["Tenant-scoped web + AI reports"]
  READ --> AIQ[("Optional durable AI jobs queue")]
  AIQ --> LLM["LLM provider; token budgets"]
  DB -.->|"S5 only if data shows need"| CELLS["Cells: bounded tenants, independent queues/DB"]
```

- **S4:** B2C identity/quotas/cost model, cohort-based rollout, deletion/export; **reuse S3 prod** with verified isolation. **Не** делать K8s, multi-region, extra network accounts автоматически.
- **S5:** если одно SQL/queue failure domain недостаточно после tuning/quotas, переход к cells/tenant sharding **только через отдельный ADR**, migration tests и расчёт восстановления. Это возможность, **не** обязательство на M12.
- **Network/Tooling/DR accounts:** вводить при multi-VPC connections, dedicated runners или recovery requirements; не потому, что они красиво выглядят в конечной схеме.

## 7. A1 платный Self-hosted OSS и B строго Open Source — различия по стадиям

**S0** у обоих — существующие Windows VM с инцидентом и незакрытыми P0, **это не целевое OSS runtime**. Внешний оператор на S0 не освобождает TempCompany от исправления secrets и data dumps. Подробные диаграммы S3 обоих режимов: [ARCH-OPTIONS-002](13-paid-options-and-oss-economics.md#3-диаграммы-что-добавляется-к-общему-ingestion-backbone-на-s3).

| Stage | **A1: Paid Self-hosted OSS** | **B: Strict OSS** |
| --- | --- | --- |
| **S0 (W1–2)** | Ротация секретов, off-host backup, диагностика MySQL/ADO.NET, без новых платных managed компонентов до согласования | Те же существующие VM как transitional legacy, не выдавать Windows/TeamCity/Jira за OSS-target |
| **S1 (W3–8)** | Linux PoC, договориться с paid DBA/backup/on-call provider и реальным SLA/ответственностью; инфраструктурный Terraform+Terragrunt допускается | Linux PoC; **license audit Windows/TeamCity/Jira/Terraform/Redis/LLM/drivers**; проект Forgejo+OpenTofu+Terragrunt, WireGuard/OSS IdP; испытать возможность OSS local inference |
| **S2 (M3–4)** | Staging Linux на своих VM: HAProxy/MySQL/RabbitMQ/Redis single-node; платный консультант может сопровождать тест восстановления, внешний LLM API доступен | Staging Linux VM с теми же OSS-сервисами, OSS CI/IaC, **локальный OSS LLM** proof quality/latency/compute; никакой managed LLM |
| **S3 (M5–6)** | Собственная prod VM HA: 2+ app nodes, 3×RabbitMQ quorum, 3×MySQL Group Replication или выбранная topology, Redis HA + 3 Sentinel voters, 2×HAProxy, offsite PITR, **оплачиваемый DBA/on-call/backup/edge SLA** | Такая же self-hosted OSS HA; **весь** stack/CI/alerts/LLM inference self-operated без платных лицензий и потребляемых managed-сервисов. **NO-GO** без персонала/HA/AI PoC |
| **S4 (M7–9)** | B2C beta quotas, оплаченные external LLM reports, SLA support, cost per tenant | B2C beta freemium, OSS-hosted inference + fair-use tokens, платные contracts support/внедрения как доход (НЕ ПО managed dependency) |
| **S5 (M10–12)** | Rightsize self-managed VMs, договоры поддержки по росту инцидентов, cells только по метрикам | Self-operated scale MySQL/queue/Redis/local inference, OSS support revenue vs реальные SRE+GPU расходы |

**Критический эффект модели AI:** в B исходный внешний LLM API из PDF является нарушением ограничения "без managed-сервисов"; для строгого B требуется перевести **инференс на собственные VM** с OSS serving и допустимой по лицензии моделью. Стоимость и качество до PoC неизвестны и могут сделать срок или бюджет нерентабельными. **Если компания не открывает сам TempCore**, но использует OSS инфраструктуру, это соответствует инфраструктурному прочтению задания; требование *полностью открытого кода самого продукта* требует отдельного решения правообладателя и изменения коммерческой модели.

**Дешёвая VM ≠ дешёвая ответственность.** A1 платит подрядчику за контур операции, но не удаляет MySQL/RabbitMQ/Redis ownership; B должен обеспечить те же SLO/DR/патчи/распределение дежурств самостоятельно. Оба варианта требуют Open Source license compliance, включая Redis 8 AGPLv3; в B OpenTofu предпочтителен вместо BUSL Terraform.

## 8. Stage gates и доказательства

| Gate | Измеримые доказательства | Подписывает |
| --- | --- | --- |
| S0→S1 | Секреты ротированы, дампы устранены, backup восстановлен, симптом и гипотезы RCA с уровнем уверенности записаны; при утраченных логах продолжить S1; baseline измерен или назначен владелец измерения | Product/data owner + .NET + sysadmins |
| S1→S2 | Общее: QA self-service install/rollback и lead time против 1–2 дней, RBAC Dev/QA/Demo. A2: AWS account audit, IAM/OIDC, state, no prod route; A1/B: Linux/CI PoC и соответствующие gates | DevOps + IT/Security + .NET lead |
| S2→S3 | ACK + SQL idempotency, SQS outage behavior, MySQL down 20min, Redis fail/DB stampede, staging DAST/tenant isolation, Windows boot + N−1 in HA-like env, **re-priced S3** | QA + .NET + DevOps + product/data owner |
| S3→S4 | Signed pilot release, small B2B cohort incident SLO + restore drill, CloudTrail/GuardDuty, WAF origin bypass, full forecast incl Redis/VPN/WAF/LLM, operational ownership | Product + release owner + Security |
| S4→S5 | Successful B2C cohort, model DAU vs active concurrency, p95/p99, cost per report/tenant, no privacy breaches; S5 scaling ADR approved only as needed | Product + DevOps + QA |

**Invariant:** S0/S1 never claim SQS/Redis/ALB/cloud deployed. S2 never claims Multi-AZ RDS for stage. S3 never claims verified 100k capacity. Only report **NOT RUN / PLANNED / VERIFIED WITH EVIDENCE** per resource.

## 9. Зависимые документы

[README](../../README.md) · [A/B дизайн](03-variants-selfhosted-hybrid.md) · [VPN](08-identity-and-vpn.md) · [GHA/OIDC/SQL migrations](09-github-actions-and-db-migrations.md) · [Redis](10-redis-role-and-failure.md) · [Observability](05-observability-autoscaling.md) · [FinOps](../finops/2026-12-cost-model.md) · [Roadmap](../roadmap/00-year-plan.md).


## 10. Независимый контур Client & GenAI observability — строго S0→S5

[OBS-CLIENT-001](12-client-and-ai-observability.md) является source of truth для нового подконтура. Его **не следует рисовать как развёрнутую инфраструктуру в S0/S1**: существующий Time Tracker desktop agent собирает активность, но не доказано, что он уже использует OTel.

| Stage | Где реально работает диагностика | Инфраструктурные изменения | Gate |
| --- | --- | --- | --- |
| **S0** | Существующие on-prem VM / клиентские Event Logs | **Никакого AWS/Collector**, inventory ошибок/локальных retries | Диагностика offline на synthetic data, классификация PII |
| **S1** | Локальный PoC/CI | Версионируем diagnostics schema, SDK contract, bounded buffer, privacy allowlist; **нет AWS runtime** | Offline fail-open, redaction unit tests |
| **S2** | **Staging AWS account** | Route \`/api/diagnostics\` за **имеющимся ALB** + private Collector/backend; OTel traces ingress→SQS→DB, GenAI token/cost | DO-01—DO-06, нет прямого public OTLP, stage-only data |
| **S3** | **Production AWS account**, только B2B pilot tenants | Отдельный prod diagnostics endpoint, ограниченная telemetry и sampled traces, on-call sync health, AI latency/tokens/cost | Privacy owner + cost approval, fail-open при остановке Collector |
| **S4** | Те же prod сервисы, ограниченные B2C когорты | Более точные health/version counters, policy-controlled support diagnostics, synthetic quality evals | Не нарушены privacy и себестоимость tenant |
| **S5** | Существующий prod контур, size по реальным cohort metrics | Cardinality limits, sampling, retention, capacity по telemetry RPS/GB, **без обязательного нового AWS аккаунта** | 100k stress telemetry cost, privacy deletion, SLO tests |

**Self-hosted A:** такие же требования и стадии, но private OSS Collector → Prometheus/Grafana/Loki/Tempo на собственных VM; никаких управляемых AWS-сервисов в строгом OSS варианте.

**Trace context не равно аутентификации.** HTTP \`traceparent\` только после validation; SQS связать через server-owned context/Span Links и stable batch_id. Не отправлять в диагностику raw URL/окна/LLM prompts. Ошибка diagnostics **не блокирует** бизнес ingest.


**S1 переходная поставка всех вариантов:** [TeamCity self-service на Windows VM](14-legacy-windows-delivery.md). S3 gate не зависит от получения исчезнувших исторических логов, но требует воспроизводимый burst/DB outage, сверку ACK IDs, drain и alert ([TC-036](../../specs/001-hosted-foundation/spec.md#tc-036)).
