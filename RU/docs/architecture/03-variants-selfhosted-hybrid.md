# Две целевые архитектуры: Self-hosted OSS и Hybrid AWS

> **Сначала о главном.** Документ сравнивает самостоятельную эксплуатацию и гибридный AWS. Оба варианта должны выдержать те же требования безопасности и восстановления.
>
> **Язык:** русский · [English edition](../../../EN/docs/architecture/03-variants-selfhosted-hybrid.md) · [Словарь сокращений](../ABBREVIATIONS.md). Технические расчёты и открытые вопросы ниже сохраняют исходные значения.


> **Обновление после независимых design reviews 01.12.2026:** топология зависит от стадии. Источник истины о наличии AWS/on-prem ресурсов — [ARCH-STAGES](11-stage-aware-architecture.md). **S0** исходные Windows VM, **S1** IAM/GHA/landing zone без runtime, **S2** Staging (2 AZ network, app/RDS Single-AZ) с Client VPN Entra SAML напрямую в staging VPC и Redis single-node, **S3** Prod AWS 2AZ + RDS/Redis HA и ограниченная B2B cohort, **S4–S5** B2C и измеряемое масштабирование. **TGW/Network account/Site-to-Site необязательны**, если нет маршрутизации между несколькими VPC/офисными серверами. Инфраструктурные controls пока PLANNED, не VERIFIED.


**Статус:** проект на обсуждение. **Основание:** «Brokeree test.pdf» (вымышленный сценарий). **Ориентир запуска:** hosted B2B pilot за ~6 месяцев. **Связанные документы:** [DDD и DFD](02-ddd-and-dfd.md), [инцидент](01-incident-remediation.md), [AWS account topology](04-aws-accounts-and-terraform.md), [FinOps](../finops/2026-12-cost-model.md).

## 0. Принцип, маркировка и ограничения

**Оригинальное PDF:** **A = платные сервисы**, **B = полностью OSS**. Технические реализации теперь три: **A1 = paid Self-hosted OSS runtime (покупаем SLA/backup/edge/LLM)**, **A2 = paid Hybrid AWS (RDS/SQS/ElastiCache/EC2/GHA)**, **B = strict OSS full self-operated**. Никаких прежних инверсий A/B.

S0 — только имеющиеся Windows VM; S1 — выбор решения/контрактов и foundations; S2 — отдельные тестовые стенды; S3 — production pilot; S4–S5 — B2C по фактической нагрузке. Диаграммы ниже описывают **S3 target**, а не уже развёрнутую систему. [Пошаговая карта](11-stage-aware-architecture.md), [три модели и коммерческая экономика B](13-paid-options-and-oss-economics.md).

**Shared logical pipeline:** HTTPS ingress → durable queue → bounded idempotent consumer → MySQL, Web/API+Redis и AI jobs отдельно. Сегодня TempCore — один Windows Service, его разделение требует .NET PoC.

## 1. Вариант B: полностью Open Source, собственная эксплуатация (S3 target)

### Логическая deployment-схема

```mermaid
flowchart TB
  AG["Desktop-агенты / веб-пользователи"] --> FW["Firewall / WAF при наличии OSS решения"]
  subgraph OFFICE["On-prem / собственные или арендованные VM — Linux после PoC"]
    subgraph NONPROD["Непроизводственная зона"]
      DEV["VM Dev / QA / Demo\nСинтетические данные"]
      CI["Forgejo / Jenkins\nCI runners / registry"]
    end
    subgraph PROD["Production — отдельная сеть и отказные домены"]
      LB1["HAProxy A"] <--> LB2["HAProxy B"]
      ING1["Ingestion VM-1"] --- ING2["Ingestion VM-2"]
      RQ1[("RabbitMQ-1")] --- RQ2[("RabbitMQ-2")]
      RQ2 --- RQ3[("RabbitMQ-3")]
      DB1[("MySQL InnoDB Cluster-1")] --- DB2[("MySQL Cluster-2")]
      DB2 --- DB3[("MySQL Cluster-3")]
      WEB["Web/API VM-1/2"]
      REDISA[("Redis OSS 8 cache
primary + replica + Sentinel")]
      AI["AI workers + локальная OSS LLM модель/serving: Linux VM/systemd"]
      OBS["Prometheus/Grafana/Loki\nAlertmanager + runbooks"]
    end
    BK["Шифрованный backup в независимом здании/провайдере"]
  end
  FW --> LB1
  FW --> LB2
  LB1 --> ING1
  LB2 --> ING2
  ING1 --> RQ1
  ING2 --> RQ2
  RQ3 --> DB1
  DB1 --> WEB
  WEB --> REDISA
  REDISA -.->|"cache miss, bounded fallback"| DB1
  DB1 --> AI
  DB2 -.-> BK
  PROD -.-> OBS
  CI -.-> PROD
```

**Важно:** линии схемы концептуальны; RabbitMQ quorum и MySQL Group Replication используют собственные кворумные протоколы. Нельзя считать, что одна VM или один хостер автоматически дают независимые fault domains. Минимальный HA подразумевает разные физические хосты, диски, сетевые пути и подтверждённый failover виртуального IP или DNS, иначе HAProxy-2 ничего не гарантирует.

### Компоненты и операционная цена

| Функция | OSS-выбор | Риск и ответственность |
| --- | --- | --- |
| ОС и сервисы | Linux + .NET systemd (после PoC), Docker при применимости | Windows-specific зависимость TempCore может заблокировать вариант |
| Внешний вход | 2× HAProxy + firewall / rate limit | Нужно внешнее HA для VIP/DNS, не только два процесса |
| Очередь | 3× RabbitMQ quorum, DLQ/retries | Кворум/диски, операторы должны понимать split-brain prevention |
| DB | MySQL Community InnoDB Cluster / Group Replication и MySQL Router | 3 data nodes и backup, настройки failover, объём данных × репликация |
| Redis | Redis Open Source 8 AGPLv3 + primary/replica/Sentinel | Cache/quotas, не source-of-truth и не замена RabbitMQ/MySQL |
| Доступность приложения | VM web/ingest в разных failure domains | Deploy с health checks, capacity и rollback |
| CI/CD | Forgejo/Jenkins + Ansible + OpenTofu/Terragrunt | Поддержка собственных CI runners/secrets и обновлений |
| Секреты | OpenBao (после оценки HA) либо SOPS/age и ограниченные service identities | Нельзя сохранять master keys на тех же host’ах |
| Мониторинг | Prometheus/Grafana/Loki/Alertmanager | Логи содержат чувствительные поля: redaction/retention |
| Backup/PITR | MySQL binlogs + restic в отдельном failure domain, restore drill | Нет управляемой гарантии RTO; хранение и recovery на стороне компании |

**Не скрывать цену:** десяток и более VM/эквивалентных fault domains, дублируемые диски, копии 300+ ГБ и сложное восстановление. Это может быть дешевле AWS как счёт за ресурсы, но только если учесть реальные часы DBA/SRE/on-call; команда из двух sysadmins пока продуктовую эксплуатацию не умеет.

### Топология окружений

- Dev/QA/Demo: изолированные сегменты и автоматизированный деплой; **нельзя** использовать исходные необезличенные дампы клиентов.
- Staging: выделенные Linux VM, аналогичные production версии, но умеренная мощность и обезличенные данные. Тест отказа БД/очереди обязателен.
- Production: отдельные VLAN/сети и независимые VM; доступ только через VPN/identity и audit, без повседневного RDP.
- Off-site backup: не на той же VM, не на общем datastore и по возможности не у одного провайдера.

**Блокер B:** Windows Service должен пройти Linux PoC. Строгий B не может оставлять сторонний LLM API — нужен self-hosted OSS inference, проверка OSS лицензий моделей/драйверов, OpenTofu вместо BUSL Terraform, собственная CI, VPN/IdP и security. Если этого нет, B не готов к pilot.

---

## 1.1. Вариант A1 — платные сервисы при Self-hosted OSS runtime

Это **отдельная платная альтернатива A**, а не часть B. MySQL Community, RabbitMQ quorum, Redis OSS, HAProxy, приложения остаются на **собственных/арендованных VM**, но TempCompany **покупает** нужную ей часть эксплуатационных сервисов: контрактную поддержку DBA, SRE on-call, безопасный внешний offsite-backup, управляемый мониторинг/DDoS/edge, внешний LLM API. Это ускоряет первый pilot при наличии договора и навыков поставщика; **операционная ответственность за MySQL/Rabbit/Redis и код TempCore остаётся у продукта**, а не исчезает из-за SLA.

**S0:** никакого нового production, инцидент и безопасность на исходных VM. **S1:** Linux PoC, contracts/price+RTO/RPO agreements. **S2:** Linux VM staging с self-hosted OSS компонентами и платной поддержкой на репетиции. **S3:** OSS VM HA на независимых hosts + реально дежурящий vendor; проверяем failover и restore. **S4–S5:** рост на собственных VM и продление SLA/cost по данным.

```mermaid
flowchart LR
  AG["Agents / users"] --> HA["OSS HAProxy / optional paid edge"]
  HA --> APP["Linux VM ingest/web"]
  APP --> Q[("RabbitMQ quorum + DLQ")]
  Q --> CON["Bounded consumers"]
  CON --> DB[("MySQL Community HA")]
  APP --> REDIS[("Redis OSS HA")]
  REDIS -.-> DB
  DB --> AI["Async AI worker"]
  AI --> LLM["External paid LLM API"]
  SUPPORT["Paid DBA/on-call/offsite backup SLA"] -.-> DB
  SUPPORT -.-> Q
```

**Цена:** VM/диски/трафик/электричество + договор с DBA/SRE/backup/SLA + внешние LLM tokens + security; **нет подтверждённой котировки**. От B отличается не рисунком software components, а платными операционными зависимостями и возможностью сохранить внешний LLM API. [Полная бизнес-модель/FinOps](13-paid-options-and-oss-economics.md).

## 2. Вариант A2: платные managed-сервисы Hybrid AWS (S3 target) — on-prem Dev/QA, AWS Staging/Prod

### Почему такое разделение

- **Dev / QA / Demo** уже есть у компании; их автоматизируем и очищаем от конфиденциальных дампов, не переносим ради моды в AWS.
- **Staging AWS** — изолированный аккаунт, аналогичная платформа с уменьшенными ресурсами для теста IAM, маршрутизации, deployment, SQS и RDS.
- **Production AWS** — другой аккаунт, две AZ, отсутствие маршрута из офисной VPN по умолчанию, отдельные бюджеты, IAM и данные.
- **Staging Client VPN (S2)** — **AWS Client VPN с Microsoft Entra ID SAML для людей** размещён в Staging account с VPC target subnet association, **без TGW**. Site-to-Site IPsec и Network account/TGW только при реальной multi-VPC или office VM routing необходимости, production IAM/SSM отдельно. См. [подробную спецификацию](08-identity-and-vpn.md).
- **GitHub Actions OIDC** без обязательного Tooling account; **Security/Log Archive** — отдельные роли, подробности в [04-aws-accounts-and-terraform](04-aws-accounts-and-terraform.md).

### AWS diagram — S3 pilot, staged accounts без обязательного TGW

Это **S3**, не состояние S0/S1. Разделение сред и их точная эволюция: [ARCH-STAGES](11-stage-aware-architecture.md).

```mermaid
flowchart LR
  USER["Агенты / клиенты: Internet"] --> EDGE["Cloudflare WAF или AWS WAF"]
  EDGE --> ALB["Prod account: ALB TLS 2AZ"]
  subgraph PROD["Production AWS account / изолированная VPC"]
    ALB --> ING["Windows EC2 Ingestion ASG"]
    ALB --> WEB["Windows EC2 Web ASG"]
    ING --> SQ[("SQS Standard + DLQ")]
    SQ --> CON["Bounded idempotent consumers"]
    CON --> DB[("RDS MySQL Multi-AZ")]
    WEB --> CACHE[("ElastiCache Redis OSS Multi-AZ")]
    CACHE -.->|"bounded miss"| DB
    WEB --> DB
    AI["AI jobs"] --> LLM["External LLM API"]
    AI --> DB
  end
  subgraph ST["Staging AWS account / S2+"]
    CVPN["Client VPN Entra SAML"]
    STVPC["Staging VPC: EC2/SQS/RDS SingleAZ/Redis single node"]
    CVPN -->|"direct VPC target subnets"| STVPC
  end
  GH["GitHub Actions OIDC STS"] -->|"stage role"| STVPC
  GH -->|"prod role + approval"| ALB
  LOG["Security/Log Archive accounts"] -.-> PROD
  DEV["On-prem Dev/QA + TeamCity"] -.->|"fixtures / Git source"| GH
```

**Точность схемы:** internet-facing ALB находится в public subnets двух AZ, EC2/RDS/Redis — в private subnets. Staging Client VPN нацелен **непосредственно** на Staging VPC (IAM SAML provider в том же AWS-аккаунте), Production не получает от него маршрутов. **В S1 нет app EC2/RDS и не оплачивается Client VPN**. Network account/TGW и Site-to-Site IPsec не входят в базовый S3 по умолчанию. OIDC/STS cloud deploy не требует офисной VPN.

### AWS diagram — Production VPC по зонам отказа

```mermaid
flowchart TB
  CL["Интернет: desktop agents / web users"] --> ALB["Application Load Balancer\npublic subnet AZ-a + AZ-b"]
  subgraph PVPC["Production VPC / account — EU"]
    subgraph AZ1["Availability Zone a"]
      A1["Private EC2 Ingest a\nWindows / On-Demand"]
      W1["Private EC2 Web a\nWindows / On-Demand"]
      D1[("RDS writer (Multi-AZ deployment)")]
      NA["NAT a (если нужен)"]
    end
    subgraph AZ2["Availability Zone b"]
      A2["Private EC2 Ingest b\nWindows / On-Demand"]
      W2["Private EC2 Web b\nWindows / On-Demand"]
      D2[("RDS standby — НЕ read replica")]
      NB["NAT b (если нужен)"]
    end
    Q[("Regional SQS + DLQ")]
    C["Consumers: bounded, idempotent"]
    S["S3 backup/archive"]
    A1 --> Q
    A2 --> Q
    Q --> C
    C --> D1
    W1 --> D1
    W2 --> D1
    D1 <-.->|"Synchronous replication / managed failover"| D2
    D1 -.-> S
  end
  ALB --> A1
  ALB --> A2
  ALB --> W1
  ALB --> W2
```

**Про схему:** ALB направляет отдельные пути/домены на ingress и web target groups; если нельзя выделить процессы из TempCore, **2 ASG не считаются реализованными**. Staging может начать с одного экземпляра Windows и RDS Single-AZ ради бюджета, но должен иметь отдельные HA-like fault tests в production-like тестовом профиле. Учет RDS Multi-AZ standby как производительной read replica — ошибка.

### Где разместить CI/CD

**Для AWS Staging/Production используем GitHub Actions**, GitHub Environments approvals, AWS OIDC/STS c отдельными ограниченными ролями stage/prod и один immutable artifact digest на все стадии. Доставка на Windows EC2 через SSM/CodeDeploy/AMI rollout без RDP. TeamCity выполняет self-service deploy/rollback существующих Windows Dev/QA/Demo с S1 ([процесс](14-legacy-windows-delivery.md)), но **не** является cloud deployment orchestrator. БД меняем по **Expand → Migrate → Switch → Contract**, с совместимостью N−1/N: binary rollback без SQL downgrade. См. [CI/CD и миграции](09-github-actions-and-db-migrations.md).

Для начального Windows-compatible пути: приватные Windows EC2, ASG, baked AMI и SSM Agent. .NET Worker под Linux/containers и Spot — отдельное улучшение после OS compatibility PoC.

### DFD: изменение границы доверия при гибридном пути

```mermaid
flowchart LR
  DEV["On-prem Dev/QA\nсинтетика"] -->|"Опциональный Site-to-Site IPsec"| ST
  ENGINEER["Инженер"] -->|"Entra SAML → AWS Client VPN → Staging"| ST["AWS Staging\nsanitized fixtures"]
  CICD["GitHub Actions cloud release"] -->|"OIDC / short-lived STS + approval"| PROD["AWS Production\nдругой account"]
  EXT["Desktop agents через Internet"] -->|"TLS + tenant auth"| PROD
  PROD -->|"CloudTrail / security audit"| LOG["Log Archive account"]
  PROD -->|"Минимизированные данные"| LLM["Внешний LLM"]
  ST -.->|"Доступ к prod DB ЗАПРЕЩЁН политиками"| PROD
  DEV -.->|"VPN-маршрута в prod НЕТ"| PROD
```

Технически стрелки с запретом — **политика и целевое правило** (IAM, маршруты, security groups, SCP), не просто обещание на рисунке.

## 2.1. Well-Architected усиление гибридного варианта

**Приём на публичной границе:**
1. **Cloudflare proxy + WAF (если принято как edge-провайдер)** → ALB с ограниченным origin access: Cloudflare IP allowlist/подтверждённый Authenticated Origin Pulls; отдельно TLS Full (strict). Альтернатива — **AWS WAF Web ACL на ALB** и AWS-native edge. Два WAF одновременно не обязательны: сначала модель угроз и стоимость.
2. **Исключить direct-to-ALB bypass**, а для desktop agents не включать интерактивный CAPTCHA/challenge: API токены, tenant quotas, rate limits и 429-safe retry.
3. **Security / Logging:** SCP/IAM Identity Center, org CloudTrail, GuardDuty delegated admin и Security Hub CSPM, инспекция Windows AMI и шифрованные backups. Логи безопасности в отдельном Log Archive account с проверенной защитой от удаления.
4. **Observability + scaling:** ingress/web ASG — ALB RequestCountPerTarget/измеренная batches/s per target; consumers ASG — SQS backlog per worker + queue age; DB connection saturation/slow queries — **охранный ограничитель**, а не триггер бесконечного scale-out.
5. **Reliability:** разнесение по двум AZ и N-1 capacity test; RDS Multi-AZ standby не read replica; после восстановления старого DB backup zero-loss не обещан без отдельного replay-журнала.
6. **FinOps:** контролировать AWS account cost center, edge/security line, NAT/TGW, Windows и RDS; Spot только на checkpointable, idempotent jobs, не в единственном production ingest.

Полные спецификации: [capacity](00-capacity-and-system-design-checklist.md), [observability](05-observability-autoscaling.md), [security](06-security-devsecops.md), [Well-Architected gap-review](07-aws-well-architected-review.md), [годовой roadmap](../roadmap/00-year-plan.md).

```mermaid
flowchart LR
  AG["Agents / users"] --> EDGE["Cloudflare WAF / AWS WAF edge"]
  EDGE --> ALB["ALB: public 2 AZ, origin restricted"]
  ALB --> ING["Ingestion EC2 ASG, private 2 AZ"]
  ALB --> WEB["Web EC2 ASG, private 2 AZ"]
  ING --> Q[("SQS + DLQ")]
  Q --> WORK["Consumer ASG, backlog/worker + DB cap"]
  WORK --> DB[("RDS MySQL Multi-AZ")]
  WEB --> DB
  WEB --> REDIS[("ElastiCache Redis OSS\nread cache + quotas")]
  REDIS -.-> DB
  DB -.-> OBS["CloudWatch metrics + logs / on-call"]
  EDGE -.-> SEC["GuardDuty + CloudTrail + Security Hub"]
  ING -.-> OBS
  WORK -.-> OBS
```

## 3. Сравнение по критериям тестового

| Критерий | A1: paid Self-hosted OSS | A2: paid Hybrid AWS | B: strict OSS |
| --- | --- | --- | --- |
| Первые 6 месяцев | Реалистично лишь при подтверждённом контракте DBA/backup/on-call и .NET PoC | **Предпочтительно** managed DB/queue/cache, но нужен refactor TempCore и cost gate | Linux/OSS stack + собственное LLM inference: самое рискованное по срокам |
| HA и DR | Self-managed MySQL/RabbitMQ/Redis с внешней paid expertise | RDS Multi-AZ/SQS/ElastiCache + собственные DB/AI tests | Self-managed HA, дежурство и восстановление без managed сервиса |
| LLM | External paid API | External paid API | Self-hosted OSS serving+модель, стоимость/качество в PoC |
| Контроль затрат | VM + SLA/backup/LLM + часы команды | AWS bill + WAF/security/LLM; provisional $3.93k S3 с резервом ДО части затрат | VM+staff+CPU/GPU, нет managed/license fees; TCO не обязательно ниже |
| Security/observability | OSS stack с коммерческими доп. сервисами | IAM/CloudWatch/GuardDuty, WAF/Cloudflare | OSS WAF/IdP/CI/monitoring и полная self-operation |
| Где слабее | Контракт support не заменяет архитектуру и самостоятельную ответственность | Зависимость от AWS и стоимость | Экспертиза, Windows PoC, OSS LLM/драйвер лицензии, ночное дежурство |

**Заказчик просит два режима A/B, а не только две схемы:** две платные реализации A1/A2 приведены отдельно; B полностью OSS со своими услугами клиентам. [Полная матрица](13-paid-options-and-oss-economics.md).

## 4. Рекомендация

Для первого hosted B2B выбрать **A2 — Hybrid AWS**: есть понятная дорога от известных Windows VM к GitHub Actions, ElastiCache, AWS RDS/SQS/ASG при ограниченной эксплуатационной команде. Но **развёртывание без исправления инцидента и проверки privacy запрещено**. A1 paid Self-hosted сохранить как платную альтернативу, а B strict OSS — как документированный альтернативный режим и резерв при несовместимых ограничениях стоимости, суверенности данных или поставщика.

**Вне таймбокса:** Kubernetes/EKS, service mesh, собственный LLM hosting, межрегиональный active-active, полный B2C billing и автоматическая массовая миграция 200 клиентов.

**Источник для multi-account:** [AWS Security Reference Architecture](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/dedicated-accounts.html); для DB [RDS Multi-AZ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_Concepts.MultiAZSingleStandby.html).

**Подробные решения:** [SAML/Entra Client VPN](08-identity-and-vpn.md), [GitHub Actions и совместимые DB migrations](09-github-actions-and-db-migrations.md), [Redis OSS/ElastiCache](10-redis-role-and-failure.md), [Golden Signals](05-observability-autoscaling.md).
