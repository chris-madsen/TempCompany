# AWS multi-account, сеть/VPN, Terraform modules и Terragrunt

> **Сначала о главном.** Этот план описывает границы AWS-аккаунтов, доступ, Terraform-модули и Terragrunt. Это проектируемая структура, не готовый работающий код IaC.
>
> **Язык:** русский · [English edition](../../../EN/docs/architecture/04-aws-accounts-and-terraform.md) · [Словарь сокращений](../ABBREVIATIONS.md). Технические расчёты и открытые вопросы ниже сохраняют исходные значения.


**Статус:** проект инфраструктуры. Не создаёт реальные AWS resources. **Основание:** [гибридная архитектура](03-variants-selfhosted-hybrid.md), [SDD](../../specs/001-hosted-foundation/spec.md). **Регион расчёта:** пример EU Frankfurt (eu-central-1); residency требуется согласовать.

## 1. AWS Organizations — account lifecycle по стадиям

**Source of truth:** [ARCH-STAGES](11-stage-aware-architecture.md) описывает реальный момент появления каждой среды. Конечная multi-account топология **не создаётся целиком на S1**. Аккаунты AWS сами по себе не имеют subscription fee, но CloudTrail/Security/Config/VPN/TGW, logs и workload billed; семь пустых аккаунтов не равны семи работающим средам.

| Аккаунт | S0 | S1 foundation | S2 staging | S3 pilot | S4/S5 B2C |
| --- | --- | --- | --- | --- | --- |
| Management/Billing/Organizations | Нет | **Создать**, Identity Center, бюджет, SCP и MFA | Используется без workload | Продолжается | Продолжается |
| Security/Audit | Нет | Минимальный baseline/GuardDuty delegated admin по cost plan | Stage findings | Prod findings + owner | Усилить compliance по риску |
| Log Archive | Нет | Org CloudTrail management audit, S3 protected retention | Stage logs | Prod/audit lifecycle | Объём/стоимость мониторить |
| Staging | Нет | **Создать пустой/bootstrapped** | **VPC + Client VPN (Entra SAML), EC2, RDS Single-AZ, SQS, Redis single-node** | Отдельный не-prod workload | Dev/QA/GHA continuous testing |
| Production | Нет | Опционально **пустой account** без ресурсов | Не обязателен/пустой | **Создать отдельный Prod VPC**: 2AZ EC2 ASG, RDS Multi-AZ, Redis HA, SQS, ALB/WAF | Растёт только по нагрузке |
| Network/VPN | Нет | **Не обязателен** | **Не обязателен** (Client VPN в staging account) | Не обязателен | Создать только если multi-VPC/TGW transit реально нужен |
| Tooling/Infrastructure | Нет | **Не обязателен** (GHA OIDC SaaS вне AWS) | Не обязателен | Не обязателен | Если нужны собственные runners/артефакты/central delivery |
| DR/Backup | Нет | Не обязателен | PoC резервирования | Только если RPO/recovery demands | По угрозной модели и cost approval |

**Identity trust model:** AWS IAM Identity Center + Entra ID для управления людьми; GitHub Actions OIDC (временные STS роли, отдельные environment policies) для облачных релизов. **AWS Client VPN Entra SAML** отдельно для инженеров и только до Staging subnet. Это три разные аутентификационные цепочки. Production администрируется через федерацию/SSM, **не через VPN**.

### S1 → S2 — AWS organizational baseline и staging, без TGW

```mermaid
flowchart TB
  DEV["On-prem Dev/QA + TeamCity"] --> GH["GitHub Actions OIDC release"]
  MG["Management/Billing account"] --> SEC["Security/Audit"]
  MG --> LOG["Log Archive"]
  MG --> ST["Staging account"]
  GH -->|"STS scoped staging role"| ST
  ENG["Инженер"] --> IDP["Entra SAML + MFA"]
  IDP -.->|"S2 only"| VPN["Staging account: AWS Client VPN"]
  VPN -.->|"direct target VPC subnets"| ST
  ST -.->|"audit logs"| LOG
```

**Что не входит в baseline S1:** действующий Client VPN, TGW/RAM, Site-to-Site VPN, public Prod ALB, RDS и Redis HA. Staging по частям появляется только на **S2** после successful S1 gates.

### S3 — production isolation

```mermaid
flowchart LR
  USER["B2B agents / users"] --> E["Cloudflare WAF or AWS WAF"]
  E --> ALB["Prod account: ALB + 2 AZ"]
  ALB --> APP["Private Windows EC2 ASG"]
  APP --> SQS[("SQS + DLQ")]
  SQS --> CON["Bounded consumers"]
  CON --> RDS[("RDS MySQL Multi-AZ")]
  APP --> CACHE[("ElastiCache Redis OSS Multi-AZ")]
  CACHE -.->|"guarded fallback"| RDS
  GH["GitHub Actions"] -->|"OIDC assumeProdRole + approval"| APP
  IDM["Identity Center"] -->|"controlled SSM"| APP
  APP -.->|"audit"| LOG["Log Archive account"]
  VPN["Client VPN - Staging account"] --> ST["Staging VPC only"]
  ST -.->|"no route to Prod"| BLOCK["Network segregation / deny"]
```

**Security posture:** Prod/Staging network paths and IAM different; CloudTrail logs in separate account, GuardDuty delegated admin, scoped IAM and break-glass approved. **Не соединять Prod VPC с staging VPN через Transit Gateway по умолчанию**. Организационный Security Reference Architecture — ориентир, но фактическое количество аккаунтов определяется workload и blast radius.

### Когда всё-таки нужен Network/TGW?

- **S2:** AWS Client VPN direct staging subnet association, IAM SAML provider в Staging account. Site-to-Site IPsec *не нужен*, если Dev/QA не делают private host-to-host connections в staging.
- **S3:** Prod не имеет маршрутов из Client VPN/stage. Backend deploy GHA OIDC/SSM не требует VPN.
- **S4/S5:** только при 2+ приватных сетях, hard requirement on-prem routing или shared services бизнес-обосновании выделить Network account, AWS Transit Gateway + RAM, optional Site-to-Site VPN. VPC peering нетранзитивен; direct VGW Site-to-Site достаточен для одного VPC. Цена TGW attachment-hours/GB, Client VPN connection-hours/endpoint-hours учитывается отдельно.
- **Минимальные правила:** SG/route/authorization controls, no public RDP, IAM permissions independent of network path, production DB/Redis deny to VPN clients, SAML metadata/certificate lifecycle, incident test on IdP/VPN outage.

[Отдельный проект VPN + Entra](08-identity-and-vpn.md). [Stage-specific deployment diagrams](11-stage-aware-architecture.md). [AWS official Client VPN target networks](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/cvpn-working-target-associate.html).

## 2. Версионные Terraform modules

**Stage dependency:** S1 bootstrap/org+state+OIDC → S2 stage VPC/ClientVPN/Redis/SQS/RDS/EC2 → S3 Prod VPC/Redis HA/RDS MultiAZ/ASG → S4/S5 optimization. Пример дерева ниже — **допустимые модули**, не приказ разворачивать все сразу. Redis включён в обе новые среды S2+; сетевые модули TGW условны.


Рекомендация: **Terraform для ресурсных модулей, Terragrunt для состава окружений**, не копировать стеки VPC/RDS между stage/prod. Наша единица изменений — узкий root module и отдельный state. Один гигантский Terraform state для всей AWS Organization опасен по blast radius.

```text
infra/
├── modules/
│   ├── aws/
│   │   ├── org-baseline/                 # SCP/guardrails (bootstrap отдельно)
│   │   ├── audit-logging/               # org trail, KMS/S3 policy
│   │   ├── identity-roles/              # deploy / read-only / break-glass
│   │   ├── network-vpc/                 # subnet, route tables, VPC endpoints
│   │   ├── vpn-transit/                 # TGW, IPsec (optional), RAM attachments
│   │   ├── client-vpn-entra-saml/       # AWS Client VPN, IAM SAML provider, group routes
│   │   ├── github-oidc-roles/          # repo/environment-scoped IAM trust roles
│   │   ├── load-balancer/              # ALB, listeners, target groups
│   │   ├── windows-tempcore-asg/        # launch template, AMI, ASG, SSM
│   │   ├── worker-asg/                  # bounded SQS consumers, interruption handlers
│   │   ├── queue-sqs/                   # standard queue, DLQ, alarms, SSE
│   │   ├── redis-elasticache/           # Redis OSS replication group; Multi-AZ prod
│   │   ├── database-rds-mysql/          # DB subnet group, backups, Multi-AZ
│   │   ├── backup-archive/             # PITR/S3 lifecycle & access
│   │   ├── monitoring/                 # CloudWatch alarms, dashboard
│   │   └── budget-tags/                # cost allocations / budgets
│   └── selfhost/
│       ├── network-firewall/
│       ├── linux-vm/
│       ├── rabbitmq-quorum/
│       ├── mysql-innodb-cluster/
│       ├── redis-oss-sentinel/
│       └── observability/
├── live/
│   ├── root.hcl                         # общие provider/version/remote-state policies
│   ├── network/ # optional S4/S5 only
│   │   └── eu-central-1/{client-vpn-entra,tgw,optional-site-to-site}/terragrunt.hcl
│   ├── audit/
│   │   └── eu-central-1/{cloudtrail,logs}/terragrunt.hcl
│   ├── staging/
│   │   └── eu-central-1/{vpc,iam,alb,app,queue,redis,db,backup,monitoring}/terragrunt.hcl
│   └── production/
│       └── eu-central-1/{vpc,iam,alb,ingestion,web,workers,queue,redis,db,backup,monitoring}/terragrunt.hcl
└── bootstrap/
    ├── organizations-and-accounts/     # ручной контроль до workload provision
    └── state-buckets-and-deploy-roles/ # отдельный bootstrap, без циклического backend
```

**Примечание:** это планируемые пути модулей, а не утверждение, что исходный код Terraform уже реализован. В GitHub сейчас публикуется именно дизайн. Terraform modules на организационном уровне требуют отдельного review политик.

### Контракты модулей

| Module | Inputs | Outputs | Не делать внутри |
| --- | --- | --- | --- |
| network-vpc | account/env CIDR, subnets, AZs, endpoint policy | VPC ID, subnet IDs, route table IDs | Не создавать IAM админа и приложение |
| vpn-transit | site CIDR, customer gateway IP, attachment IDs | TGW ID, allowed route table IDs | Не разрешать default route в Prod |
| client-vpn-entra-saml | SAML metadata, client CIDR, group IDs, TGW | VPN endpoint, auth rules | SAML только для user VPN, не IPsec |
| github-oidc-roles | GitHub repo, environment sub, audience, bounded actions | role ARNs | Запрет широкой trust policy на все repo/branches |
| redis-elasticache | subnet IDs, engine, replica count, auth/encryption, Multi-AZ, size | cache endpoints and SG | Redis не хранит durable events |
| load-balancer | VPC/subnets, cert, listener policies, target groups | ALB ARN, target groups | Не размещать EC2 в ALB module |
| windows-tempcore-asg | AMI/version, subnet IDs, SG, capacity, role, target group | ASG ID, deployment target | Не записывать пароль БД в user data/state |
| queue-sqs | prefix/env, retention, DLQ/visibility, encryption | queue ARN/URL, DLQ ARN | Не предполагать exactly-once |
| database-rds-mysql | subnet group, instance class, storage, backup, Multi-AZ | endpoint, security policy refs | Не хранить админские пароли в state |
| monitoring | metrics/thresholds, destination, tag context | alarms, dashboard IDs | Не записывать PII в логи |
| budget-tags | cost center, env, owner, threshold | budget refs | Не объединять права разных account |

## 3. Terragrunt: пример composition

Минимальные примеры для **понимания**, не запускать без реальных account IDs, CIDR, KMS, state buckets, IAM и versions.

**Staging database stack** (схематический HCL):

```hcl
include "root" {
  path = find_in_parent_folders("root.hcl")
}

terraform {
  source = "../../../../modules/aws/database-rds-mysql"
}

dependency "vpc" {
  config_path = "../vpc"
}

inputs = {
  environment       = "staging"
  vpc_id            = dependency.vpc.outputs.vpc_id
  private_subnet_ids = dependency.vpc.outputs.private_subnet_ids
  engine            = "mysql"
  multi_az          = false  # stage cost optimization, not production
  backup_days       = 7
}
```

**Production** наследует структуру, но использует **свой** state, аккаунт, subnet IDs, IAM, secrets, RDS Multi-AZ и две AZ; смена prod переменных не должна менять staging. Для каждой root/module определить точную и ограниченную область изменений. Dependency chain: account/bootstrap → VPC/IAM → queue+DB+ALB → ASG/worker → alarms/backup → release.

**Remote state:** S3 bucket в соответствующем целевом account, SSE/KMS, versioning, минимальные IAM permissions и state locking (современный Terraform S3 backend поддерживает native lock через **use_lockfile = true**). **Не использовать один state** для разных environments; по возможности отдельный key на каждый stack. В bootstrap сначала создаём bucket/KMS/deploy roles, затем переводим workload states на remote. Никогда не хранить state с секретами в Git.

```hcl
remote_state {
  backend = "s3"
  config = {
    bucket       = "tc-production-tfstate-example"
    key          = "eu-central-1/production/database/terraform.tfstate"
    region       = "eu-central-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

Для динамического ключа в настоящем root.hcl использовать Terragrunt path_relative_to_include() и account-aware bucket, а не копировать статический пример по 20 каталогам. Lockfile требует актуальной версии Terraform/backend и корректных S3 прав. См. [HashiCorp S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3).

### Pipeline и управление изменениями

1. PR → format, terraform validate, tflint, security scan, policy check, plan по затронутым Terragrunt stacks.
2. Review .NET/DevOps + security для сетевых/IAM изменений. В production apply только после явного approval и в непиковое окно.
3. **GitHub Actions** assume role через **GitHub OIDC + AWS STS** с narrow repo/environment trust; environment approval для prod. TeamCity остаётся только при необходимости для on-prem Dev/QA, но не делает облачный deployment. [Pipeline и миграции](09-github-actions-and-db-migrations.md).
4. Все SQL schema changes по **Expand → Migrate → Switch → Contract**, с совместимостью N−1/N: GitHub Actions migration gates отдельно от binary rollout. Ограничить PROD destroy; принудительно проверять unexpected replace для RDS/S3/бюджетных сервисов, backup до destructive migrations.
5. Drift detection и audit, централизованный журнальный след, cost tags: environment, service, owner, cost-center, data-class.
6. **Раздельные blast radius:** network owner не имеет автоматического доступа к клиентским данным, tooling роль не имеет admin в management, stage role не меняет prod.

## 4. Специфика для полностью self-hosted OSS

Те же принципы modules + Terragrunt, но Terraform providers IaaS хостера/libvirt/VMware (в зависимости от фактической виртуализации), сеть/файрвол и VM. На новых VM устанавливать **Ansible**: HAProxy, RabbitMQ quorum, MySQL Group Replication, Prometheus/Grafana/Loki и OpenBao/SOPS. Не объявлять весь стек «OSS-only», пока не проверены лицензии гипервизора, Windows TempCore, CI/Jira и реального хостинга. Terraform не заменяет Ansible для настройки гостевых ОС.

## 4.1. Дополнения к Terraform/Terragrunt для AWS Well-Architected

**Обязательные Terraform module boundaries:**
- edge-waf-or-cloudflare: выбор одного primary edge, правила маршрутов ingress/web/admin, origin access restriction, WAF logs и testable rollback;
- org-guardrails: SCP, IAM Identity Center permission sets/role bindings, CloudTrail organization trail, GuardDuty delegated admin + Security Hub baseline, Config/Inspector по бюджету;
- telemetry-scale: CloudWatch metrics/dashboards/alarms, SNS/EventBridge to on-call, ingest/web ASG policy по workload, consumer ASG policy по backlog/worker **с DB limiter**;
- incident-automation: runbook references, alarm drill, безопасный SSM access, backup/PITR drill evidence;
- finops: budgets/anomaly detection, environment cost allocation tags, edge/security line items, max ASG capacity constraints.

**Не выполнять по желанию preview-plan:** инфраструктурные изменения в prod только через явные approvals и policy-as-code; Security/Network modules — отдельные роли и state. Cloudflare Terraform provider (если выбран) должен использовать ограниченный API token из хранилища секретов, не хранить токен в Terraform state/CI logs. AWS-native WAF тоже имеет собственную стоимость Web ACL/requests/rules; выбрать маршрут по [SEC-001](06-security-devsecops.md).

**Скалирование и Quotas:** для EC2 Auto Scaling заявить min=2 (две AZ) и max после расчёта capacity/budget. Масштабировать userspace по RPS/target, consumers по SQS backlog per worker и guardrail RDS connections. Учитывать boot/warmup Windows EC2, лимиты ALB/SQS/EC2, RDS DB max_connections; метрики и пороги — [OBS-001](05-observability-autoscaling.md).

**Операционная проверка:** IaC plan lint/security, временные STS роли, отдельные непрерывные журналы аудита, Этот дизайн использует **Windows EC2 в AWS**; право администратора не вытекает из доступа к VPN. Создание этих модулей пока **NOT IMPLEMENTED**.

## 5. Практика, на которую опираюсь (из CV)

**Наиболее сильное направление моей экспертизы — IaC (Infrastructure as Code).** Именно через IaC я строю архитектурные решения: модульные компоненты, контролируемые изменения, стандартизацию инфраструктуры и повторяемое создание окружений. Подтверждённый опыт — AWS CDK (Node.js), Terraform/Terraform CDK и руководство IaC task force; Terragrunt в этом проекте выбран как предлагаемый инструмент, без утверждения о прежнем production-опыте.


**Опыт Microsoft Entra SSO и GitHub Actions подтверждён CV.** Опыт SAML для VPN отдельно заявлен кандидатом; обратно совместимые DB migrations также подтверждены кандидатом. Подробный CI/CD-выбор — GitHub Actions в AWS (OIDC/STS), не TeamCity.

**Опыт IaC подтверждён:** я проектировал multi-account AWS-платформу на повторно используемых **AWS CDK (Node.js)** компонентах с федерацией Microsoft Entra ID SSO и TeamCity; координировал IaC-группу из пяти инженеров, сокращал время создания сред с недель до часов. В других проектах использовал **Terraform, Terraform CDK, Ansible, Helm, GitLab CI/Jenkins** и снижал AWS-инфраструктурные расходы до **40–50%**.

**Граница честности:** Terragrunt не указан в CV как уже использовавшийся мной production-инструмент. Выбор **Terraform + Terragrunt здесь — архитектурное предложение**, а не выдуманное достижение; для него нужен технический PoC и тестирование модуля. Не смешивать факт опыта CDK с утверждением «я эксплуатировал Terragrunt у работодателя».

**Рекомендуемые официальные источники:** [AWS multi-account](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/dedicated-accounts.html), [AWS Control Tower](https://docs.aws.amazon.com/controltower/latest/userguide/what-shared.html), [Terraform S3 state](https://developer.hashicorp.com/terraform/language/backend/s3), [Terragrunt documentation](https://terragrunt.gruntwork.io/docs/).

**Подробные спецификации:** [VPN SAML / Microsoft Entra ID](08-identity-and-vpn.md), [GitHub Actions и совместимые миграции MySQL](09-github-actions-and-db-migrations.md), [Redis OSS/ElastiCache](10-redis-role-and-failure.md).

## S2: границы AWS Staging network

В обычном регионе Frankfurt ALB требует минимум две подсети в разных AZ (каждая /27 или крупнее, минимум 8 свободных IP); private RDS DB subnet group также покрывает две AZ. На S2 **один** app EC2 и **один** RDS MySQL Single-AZ, Redis single-node, без standby. В Terraform vpc/alb/db modules проверять distinct AZ IDs и subnet groups; стоимость второго app/DB instance не добавляется только ради сетевой топологии. [ALB subnets](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html#subnets-load-balancer), [RDS subnet groups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html).
