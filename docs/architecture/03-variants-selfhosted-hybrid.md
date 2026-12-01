# Две целевые архитектуры: Self-hosted OSS и Hybrid AWS

> **Обновление после независимых design reviews 01.12.2026:** топология зависит от стадии. Источник истины о наличии AWS/on-prem ресурсов — [ARCH-STAGES](11-stage-aware-architecture.md). **S0** исходные Windows VM, **S1** IAM/GHA/landing zone без runtime, **S2** single-AZ Staging с Client VPN Entra SAML напрямую в staging VPC и Redis single-node, **S3** Prod AWS 2AZ + RDS/Redis HA и ограниченная B2B cohort, **S4–S5** B2C и измеряемое масштабирование. **TGW/Network account/Site-to-Site необязательны**, если нет маршрутизации между несколькими VPC/офисными серверами. Инфраструктурные controls пока PLANNED, не VERIFIED.


**Статус:** проект на обсуждение. **Основание:** «Brokeree test.pdf» (вымышленный сценарий). **Ориентир запуска:** hosted B2B pilot за ~6 месяцев. **Связанные документы:** [DDD и DFD](02-ddd-and-dfd.md), [инцидент](01-incident-remediation.md), [AWS account topology](04-aws-accounts-and-terraform.md), [FinOps](../finops/2026-12-cost-model.md).

## 0. Принцип и ограничения

**Вариант A — Self-hosted OSS**: полностью open-source на собственных/арендованных VM. **Вариант B — Hybrid AWS**: Dev/QA остаются on-prem, staging/prod в отдельных AWS accounts с managed services. **Примечание:** в оригинальном PDF работодателя буквы обратные: A=платные сервисы, B=OSS; здесь A/B переставлены по просьбе кандидата, при сдаче следует вернуть оригинальную маркировку.

Оба варианта имеют одну логическую модель: HTTPS ingress → durable queue → bounded idempotent consumers → MySQL, отдельно Web/API и AI job. Эти процессы не возникают автоматически: сейчас TempCore — один Windows Service. Нужен **.NET PoC выделения**. До PoC это целевое состояние, не работающее описание текущей системы.

## 1. Вариант A: полностью self-hosted OSS (описание S3 target, НЕ S0–S2)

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
      AI["AI workers: Linux VM / systemd"]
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
| CI/CD | Forgejo/Jenkins + Ansible + Terraform/Terragrunt | Поддержка собственных CI runners/secrets и обновлений |
| Секреты | OpenBao (после оценки HA) либо SOPS/age и ограниченные service identities | Нельзя сохранять master keys на тех же host’ах |
| Мониторинг | Prometheus/Grafana/Loki/Alertmanager | Логи содержат чувствительные поля: redaction/retention |
| Backup/PITR | MySQL binlogs + restic в отдельном failure domain, restore drill | Нет управляемой гарантии RTO; хранение и recovery на стороне компании |

**Не скрывать цену:** десяток и более VM/эквивалентных fault domains, дублируемые диски, копии 300+ ГБ и сложное восстановление. Это может быть дешевле AWS как счёт за ресурсы, но только если учесть реальные часы DBA/SRE/on-call; команда из двух sysadmins пока продуктовую эксплуатацию не умеет.

### Топология окружений

- Dev/QA/Demo: изолированные сегменты и автоматизированный деплой; **нельзя** использовать исходные необезличенные дампы клиентов.
- Staging: выделенные Linux VM, аналогичные production версии, но умеренная мощность и обезличенные данные. Тест отказа БД/очереди обязателен.
- Production: отдельные VLAN/сети и независимые VM; доступ только через VPN/identity и audit, без повседневного RDP.
- Off-site backup: не на той же VM, не на общем datastore и по возможности не у одного провайдера.

**Блокер OSS-only:** если Windows Service не переносится без дорогостоящего рефакторинга, строгое «без платных лицензий» условие не выполняется; архитектуру нельзя выдавать за готовую.

---

## 2. Вариант B: Hybrid AWS (описание S3 target, НЕ S0–S2) — on-prem Dev/QA, AWS Staging/Prod

### Почему такое разделение

- **Dev / QA / Demo** уже есть у компании; их автоматизируем и очищаем от конфиденциальных дампов, не переносим ради моды в AWS.
- **Staging AWS** — изолированный аккаунт, аналогичная платформа с уменьшенными ресурсами для теста IAM, маршрутизации, deployment, SQS и RDS.
- **Production AWS** — другой аккаунт, две AZ, отсутствие маршрута из офисной VPN по умолчанию, отдельные бюджеты, IAM и данные.
- **Network/VPN AWS** — **AWS Client VPN с Microsoft Entra ID SAML для людей**; Site-to-Site IPsec только если нужен постоянный VM-to-VM link; маршруты через TGW **только в staging**, production IAM/SSM отдельно. См. [подробную спецификацию](08-identity-and-vpn.md).
- **Tooling** и **Security/Log Archive** — отдельные роли, подробности в [04-aws-accounts-and-terraform](04-aws-accounts-and-terraform.md).

### AWS diagram — общий multi-account deployment

```mermaid
flowchart LR
  USER["Агенты / клиенты\nИнтернет"] --> DNS["DNS / TLS"]
  subgraph DC["Собственная инфраструктура компании"]
    DEV["Dev VM / QA VM / Demo VM\nСинтетические данные"]
    CI["TeamCity: только on-prem Dev/QA"]
    EDGE["Корпоративный маршрутизатор"]
  end
  subgraph AWS["AWS Organizations — EU region, пример eu-central-1"]
    subgraph NET["Network / VPN account"]
      VPN["AWS Client VPN\nEntra ID SAML SSO"]
      SITEVPN["Site-to-Site IPsec\nтолько при необходимости"]
      TGW["Transit Gateway"]
      VPN --> TGW
      SITEVPN -.-> TGW
    end
    subgraph ST["Staging account — отдельная VPC"]
      STVPC["Private EC2 TempCore / app"]
      STQ[("SQS + DLQ")]
      STDB[("RDS MySQL Single-AZ\nНе для отказоустойчивости!")]
      STR[("ElastiCache Redis OSS\nStage single node")]
      STVPC --> STQ --> STDB
      STVPC --> STR
    end
    subgraph PR["Production account — своя VPC / 2 AZ"]
      ALB["Internet-facing ALB + TLS"]
      ASGI["Windows EC2 Ingest ASG\n2 AZ, On-Demand"]
      ASGW["Windows EC2 Web ASG\n2 AZ, On-Demand"]
      Q[("SQS Standard + DLQ\nSSE")]
      CON["Idempotent consumers\nOn-Demand baseline"]
      RDS[("RDS MySQL Multi-AZ")]
      CACHE[("ElastiCache Redis OSS\nprimary + replica 2 AZ")]
      AI["AI workers\nspot-capable only if retry-safe"]
      BK["S3 archive + Backup/PITR"]
      OBS["CloudWatch / alarms"]
      ALB --> ASGI --> Q --> CON --> RDS
      ALB --> ASGW --> RDS
      ASGW --> CACHE
      CACHE -.->|"miss / guarded DB fallback"| RDS
      AI --> RDS
      AI --> LLM["External LLM API"]
      RDS -.-> BK
      ASGI -.-> OBS
      CON -.-> OBS
    end
    subgraph SEC["Security / Log Archive accounts"]
      LOG["CloudTrail org trail\nS3 audit + security monitoring"]
    end
    subgraph TOOLS["Tooling account"]
      IAC["Terraform / Terragrunt state & pipeline roles"]
    end
  end
  ENGINEER["Инженер"] -->|"SAML Entra + MFA"| VPN
  EDGE -.->|"Опционально IPsec PSK, только staging CIDR"| SITEVPN
  TGW -->|"RAM attachment, staging routes only"| STVPC
  GH["GitHub Actions OIDC / STS"] -->|"Deploy roles + environment approval"| IAC
  IAC -->|"STS assume role"| ST
  IAC -->|"STS assume role + approval"| PR
  DNS --> ALB
  PR -.-> LOG
  ST -.-> LOG
  NET -.-> LOG
```

**Точность схемы:** internet-facing ALB не находится в private subnet; он расположен в public subnets двух AZ. EC2 и RDS в private subnets. Staging VPC подключена к TGW через attachment и разрешённые маршруты. VPN не получает доступ к production автоматически. IAM/SSM-путь управления production не требует сетевого peering c офисом. Межаккаунтный доступ развёртывания — STS assume role, не постоянные AWS access keys.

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

**Для AWS Staging/Production используем GitHub Actions**, GitHub Environments approvals, AWS OIDC/STS c отдельными ограниченными ролями stage/prod и один immutable artifact digest на все стадии. Доставка на Windows EC2 через SSM/CodeDeploy/AMI rollout без RDP. TeamCity можно временно оставить только для on-prem Dev/QA, но **не** в качестве cloud deployment orchestrator. БД меняем по **Expand → Migrate → Switch → Contract**, с совместимостью N−1/N: binary rollback без SQL downgrade. См. [CI/CD и миграции](09-github-actions-and-db-migrations.md).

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

| Критерий | A — Self-hosted OSS | B — Hybrid AWS |
| --- | --- | --- |
| Первый выход за 6 мес | Рискован из-за Linux PoC + HA MySQL/Rabbit | Реалистичнее при условии доработки TempCore |
| RPO/RTO | Требует собственной архитектуры и учений | RDS Multi-AZ/PITR снижает нагрузку, но **не** гарантирует zero-loss |
| Стоимость ресурсов | VM/диски/трафик; оценка отдельно | AWS счет за compute, RDS, NAT, TGW, VPN, логи |
| Операционная нагрузка | Выше: DBA, quorum, failover, CI/monitoring | Ниже инфраструктурная, остаётся кодовая и incident response |
| 100 000 пользователей | Только после нагрузки/масштабирования | Только после нагрузки/масштабирования; 2 EC2 не гарантируют 3 333 RPS |
| Изоляция Dev/Stage/Prod | Свои сегменты, VM и права | Разные AWS accounts и IAM, отдельная network policy |
| Зависимость от провайдера | Хостер, оборудование, OSS версии | AWS сервисы, биллинг и регион |
| Redis | Redis OSS 8 AGPLv3 с Sentinel | ElastiCache Redis OSS Multi-AZ prod, Stage single-node |
| Auth для VPN | OSS удалённый доступ (при SAML IdP только с отдельной проверкой) | AWS Client VPN + Entra ID SAML, отдельный IAM для prod |
| Cloud CI/CD | Forgejo/Jenkins | GitHub Actions OIDC и GitHub Environments |
| Совместимые DB migrations | N−1/N expand/contract | N−1/N expand/contract + cloud release gates |
| Основной риск | Одно подразделение обслуживает все слои | Сеть/VPN и стоимость; Tenant isolation всё равно в коде |

## 4. Рекомендация

Для первого hosted B2B выбрать **B — Hybrid AWS**: есть понятная дорога от известных Windows VM к GitHub Actions, ElastiCache, AWS RDS/SQS/ASG при ограниченной эксплуатационной команде. Но **развёртывание без исправления инцидента и проверки privacy запрещено**. Self-hosted сохранить как документированную альтернативу и резерв при несовместимых ограничениях стоимости, суверенности данных или поставщика.

**Вне таймбокса:** Kubernetes/EKS, service mesh, собственный LLM hosting, межрегиональный active-active, полный B2C billing и автоматическая массовая миграция 200 клиентов.

**Источник для multi-account:** [AWS Security Reference Architecture](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/dedicated-accounts.html); для DB [RDS Multi-AZ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_Concepts.MultiAZSingleStandby.html).

**Подробные решения:** [SAML/Entra Client VPN](08-identity-and-vpn.md), [GitHub Actions и совместимые DB migrations](09-github-actions-and-db-migrations.md), [Redis OSS/ElastiCache](10-redis-role-and-failure.md), [Golden Signals](05-observability-autoscaling.md).
