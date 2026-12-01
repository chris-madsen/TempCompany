# AWS multi-account, сеть/VPN, Terraform modules и Terragrunt

**Статус:** проект инфраструктуры. Не создаёт реальные AWS resources. **Основание:** [гибридная архитектура](03-variants-selfhosted-hybrid.md), [SDD](../../specs/001-hosted-foundation/spec.md). **Регион расчёта:** пример EU Frankfurt (eu-central-1); residency требуется согласовать.

## 1. Предлагаемая AWS Organization

**Не путать отделение VPN с выделенным аккаунтом приложения:** аккаунт Network/VPN — владелец сетевого периметра; Prod и Stage — владельцы своих ресурсов и данных. Аккаунты AWS сами по себе не требуют отдельной подписки, но находящиеся внутри ресурсы, журналы и контроль безопасности оплачиваются.

| OU / аккаунт | Назначение | Почему отдельно |
| --- | --- | --- |
| Management / Billing | AWS Organizations, consolidated billing, SCP, IAM Identity Center; **без рабочих нагрузок** | Защищаем административный control plane |
| Security / Audit | Security Hub/GuardDuty (по бюджету), агрегаторы, доступ аудиторов | Security team может расследовать без prod-admin |
| Log Archive | Org-wide CloudTrail/Config и S3 audit logs с защитой удаления | Логи отделены от атакуемого workload |
| Network / VPN | **AWS Client VPN + Microsoft Entra ID SAML** для инженеров, TGW/RAM, при необходимости отдельный Site-to-Site IPsec для офисных VM | SAML авторизует людей, IPsec — сетевые устройства; только Staging CIDR |
| Tooling / Infrastructure | CI runners (при необходимости), артефакты, реестр IaC и bootstrap роли | Pipeline не живёт в prod, short-lived cross-account deployment |
| Staging | Своя VPC, EC2 TempCore, SQS, RDS Single-AZ, **ElastiCache Redis OSS single-node** | Сохраняет независимость от production |
| Production | Своя VPC, ALB, ASG ingestion/web, SQS, RDS Multi-AZ, **ElastiCache Redis OSS Multi-AZ**, backups и alarms | Основная изоляция клиентских данных и SLO |
| Sandbox (опционально) | Одноразовые лабораторные эксперименты с budget cap | Не давать инженерам админить prod ради PoC |
| DR/Backup account (в будущем) | Cross-account copies и ограничения удаления | При строгом RPO/RTO и защите от ransomware |

**Для пилота:** семь основных аккаунтов (management, security, log-archive, network, tooling, staging, production). Если overhead контроля слишком велик, функции security tooling можно уменьшить на первом этапе, но **не объединять Staging и Prod, Prod и Log Archive**. Root MFA, централизованный IdC, break-glass и организационные SCP — до первого клиента. Структура согласуется с AWS Security Reference Architecture: [dedicated accounts](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/dedicated-accounts.html).

### Диаграмма аккаунтов и доверия

```mermaid
flowchart TB
  MG["Management / Billing\nOrganizations, SCP, Identity Center"]
  subgraph SOU["Security OU"]
    SEC["Security / Audit account\nSecurity tooling & read-only findings"]
    LOG["Log Archive account\nCloudTrail, Config, immutable-ish S3 policy"]
  end
  subgraph IOU["Infrastructure OU"]
    N["Network / VPN account\nClient VPN Entra SAML, TGW, optional IPsec"]
    T["Tooling / Infra account\nCI orchestration / artifact and deploy roles"]
  end
  subgraph WOU["Workloads OU"]
    ST["Staging account\nVPC, EC2, RDS single-AZ, SQS, Redis"]
    PR["Production account\nVPC 2 AZ, ASG, RDS Multi-AZ, SQS, Redis"]
  end
  DC["On-prem Dev / QA / Demo\nTeamCity (local builds), network edge"]
  GH["GitHub Actions cloud CI/CD\nOIDC + Environments"]
  ENGINEER["Инженер"] -->|"Entra SAML + MFA"| N
  MG --> SOU
  MG --> IOU
  MG --> WOU
  DC <-->|"IPsec 2 tunnels"| N
  N -->|"TGW: only staging route table"| ST
  GH -->|"OIDC / STS, stage role"| ST
  GH -->|"OIDC / STS, prod role + approval"| PR
  T -->|"IaC trust role"| ST
  T -->|"AssumeRole, approval gate"| PR
  ST -.->|"Org-wide audit events"| LOG
  PR -.->|"Org-wide audit events"| LOG
  N -.->|"Audit"| LOG
  SEC -.->|"Findings / compliance"| PR
```

### VPN/Transit Gateway: важный маршрутный нюанс

**Точный вариант доступа:** инженер проходит SAML 2.0 через Microsoft Entra ID в AWS Client VPN (Endpoint и IAM SAML provider в Network account). Client VPN подключается к TGW и имеет authorization rules только для staging; production без маршрута. Отдельный Site-to-Site VPN нужен **только** для постоянной офисной межсетевой связи и использует IPsec PSK/сертификаты — **SAML к Site-to-Site не применим**. [Подробности](08-identity-and-vpn.md).

**Почему нельзя просто создать VPN account и сделать VPC peering:** VPC peering **нетранзитивен**. VPN → Network VPC → peering → Stage VPC не становится допустимым маршрутом автоматически. Поэтому используем AWS Client VPN ↔ TGW (при необходимости отдельно Site-to-Site IPsec ↔ TGW) и TGW VPC attachment в Staging через AWS RAM. В route tables/SG разрешены только известные офисные CIDR и staging-подсети. Трафик staging→prod через TGW **не включаем**; production не присоединяется к TGW по умолчанию.

- **Управление production:** federated Identity Center / IAM roles + SSM, с аудитом; без inbound RDP/SSH из VPN.
- **Тоннели VPN:** AWS предоставляет пару тоннелей для одного connection, но это не устраняет единичную точку отказа офисного устройства. Два физических edge — отдельное улучшение.
- **Секреты и клиентские данные:** не пересылаются из prod в on-prem Dev/QA. В staging используются fixtures или обезличенные данные.
- **Трафик из приватных AWS subnets:** через NAT для нужного доступа к внешнему LLM/API; для AWS service calls рассмотреть VPC endpoints. Конкретный баланс цены NAT/endpoint — в FinOps.
- **Угрозы:** скомпрометированный офисный VPN не должен автоматически получить reachability до Prod.

## 2. Версионные Terraform modules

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
│   ├── network/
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