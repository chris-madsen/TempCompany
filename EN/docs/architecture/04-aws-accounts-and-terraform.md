# AWS multi-account, networking/VPN, Terraform modules and Terragrunt

> **Key point first.** This plan describes AWS account boundaries, access, Terraform modules and Terragrunt. It is a proposed structure, not ready-to-run IaC code.
>
> **Language:** English · [Russian edition](../../../RU/docs/architecture/04-aws-accounts-and-terraform.md) · [Abbreviations](../ABBREVIATIONS.md). Technical calculations and open questions below retain their original values.


**Status:** infrastructure design. Does not create actual AWS resources. **Basis:** [hybrid architecture](03-variants-selfhosted-hybrid.md), [SDD](../../specs/001-hosted-foundation/spec.md). **Calculation region:** example EU Frankfurt (eu-central-1); residency requires agreement.

## 1. AWS Organizations — account lifecycle by stage

**Source of truth:** [ARCH-STAGES](11-stage-aware-architecture.md) describes the actual point at which each environment appears. The final multi-account topology **is not created in full at S1**. AWS accounts themselves have no subscription fee, but CloudTrail/Security/Config/VPN/TGW, logs and workloads are billed; seven empty accounts do not equal seven running environments.

| Account | S0 | S1 foundation | S2 staging | S3 pilot | S4/S5 B2C |
| --- | --- | --- | --- | --- | --- |
| Management/Billing/Organizations | No | **Create**, Identity Center, budget, SCP and MFA | Used without workload | Continues | Continues |
| Security/Audit | No | Minimum baseline/GuardDuty delegated admin per cost plan | Stage findings | Prod findings + owner | Strengthen compliance according to risk |
| Log Archive | No | Org CloudTrail management audit, S3 protected retention | Stage logs | Prod/audit lifecycle | Monitor volume/cost |
| Staging | No | **Create empty/bootstrapped** | **VPC + Client VPN (Entra SAML), EC2, RDS Single-AZ, SQS, Redis single-node** | Separate non-prod workload | Dev/QA/GHA continuous testing |
| Production | No | Optional **empty account** without resources | Not required/empty | **Create separate Prod VPC**: 2AZ EC2 ASG, RDS Multi-AZ, Redis HA, SQS, ALB/WAF | Grows only according to load |
| Network/VPN | No | **Not mandatory** | **Not mandatory** (Client VPN in staging account) | Not mandatory | Create only if multi-VPC/TGW transit actually needed |
| Tooling/Infrastructure | No | **Not mandatory** (GHA OIDC SaaS outside AWS) | Not mandatory | Not mandatory | If own runners/artifacts/central delivery needed |
| DR/Backup | No | Not mandatory | Backup PoC | Only if RPO/recovery demands | Per threat model and cost approval |

**Identity trust model:** AWS IAM Identity Center + Entra ID for human administration; GitHub Actions OIDC (temporary STS roles, separate environment policies) for cloud releases. **AWS Client VPN Entra SAML** separately for engineers and only to Staging subnet. These are three different authentication chains. Production administered via federation/SSM, **not through VPN**.

### S1 → S2 — AWS organizational baseline and staging, without TGW

```mermaid
flowchart TB
  DEV["On-prem Dev/QA + TeamCity"] --> GH["GitHub Actions OIDC release"]
  MG["Management/Billing account"] --> SEC["Security/Audit"]
  MG --> LOG["Log Archive"]
  MG --> ST["Staging account"]
  GH -->|"STS scoped staging role"| ST
  ENG["Engineer"] --> IDP["Entra SAML + MFA"]
  IDP -.->|"S2 only"| VPN["Staging account: AWS Client VPN"]
  VPN -.->|"direct target VPC subnets"| ST
  ST -.->|"audit logs"| LOG
```

**Not included in S1 baseline:** operational Client VPN, TGW/RAM, Site-to-Site VPN, public Prod ALB, RDS and Redis HA. Staging appears in parts only at **S2** after successful S1 gates.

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

**Security posture:** Prod/Staging network paths and IAM different; CloudTrail logs in separate account, GuardDuty delegated admin, scoped IAM and break-glass approved. **Do not connect Prod VPC to staging VPN through Transit Gateway by default**. Organizational Security Reference Architecture is guidance, but actual account count is determined by workload and blast radius.

### When is Network/TGW actually needed?

- **S2:** AWS Client VPN direct staging subnet association, IAM SAML provider in Staging account. Site-to-Site IPsec *not needed* if Dev/QA do not make private host-to-host connections to staging.
- **S3:** Prod has no routes from Client VPN/stage. Backend deploy GHA OIDC/SSM does not require VPN.
- **S4/S5:** only with 2+ private networks, hard requirement for on-prem routing or shared services business justification, allocate Network account, AWS Transit Gateway + RAM, optional Site-to-Site VPN. VPC peering is non-transitive; direct VGW Site-to-Site sufficient for one VPC. TGW attachment-hours/GB, Client VPN connection-hours/endpoint-hours priced separately.
- **Minimum rules:** SG/route/authorization controls, no public RDP, IAM permissions independent of network path, production DB/Redis deny to VPN clients, SAML metadata/certificate lifecycle, incident test on IdP/VPN outage.

[Separate VPN + Entra design](08-identity-and-vpn.md). [Stage-specific deployment diagrams](11-stage-aware-architecture.md). [AWS official Client VPN target networks](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/cvpn-working-target-associate.html).

## 2. Versioned Terraform modules

**Stage dependency:** S1 bootstrap/org+state+OIDC → S2 stage VPC/ClientVPN/Redis/SQS/RDS/EC2 → S3 Prod VPC/Redis HA/RDS MultiAZ/ASG → S4/S5 optimization. Example tree below shows **permitted modules**, not an instruction to deploy all at once. Redis included in both new environments S2+; TGW networking modules conditional.


Recommendation: **Terraform for resource modules, Terragrunt for environment composition**, do not copy VPC/RDS stacks between stage/prod. Unit of change is narrow root module and separate state. One giant Terraform state for entire AWS Organization is dangerous in blast radius.

```text
infra/
├── modules/
│   ├── aws/
│   │   ├── org-baseline/                 # SCP/guardrails (bootstrap separately)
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
│   ├── root.hcl                         # common provider/version/remote-state policies
│   ├── network/ # optional S4/S5 only
│   │   └── eu-central-1/{client-vpn-entra,tgw,optional-site-to-site}/terragrunt.hcl
│   ├── audit/
│   │   └── eu-central-1/{cloudtrail,logs}/terragrunt.hcl
│   ├── staging/
│   │   └── eu-central-1/{vpc,iam,alb,app,queue,redis,db,backup,monitoring}/terragrunt.hcl
│   └── production/
│       └── eu-central-1/{vpc,iam,alb,ingestion,web,workers,queue,redis,db,backup,monitoring}/terragrunt.hcl
└── bootstrap/
    ├── organizations-and-accounts/     # manual control before workload provision
    └── state-buckets-and-deploy-roles/ # separate bootstrap, no cyclic backend
```

**Note:** these are proposed module paths, not a claim that Terraform source code is implemented. GitHub currently publishes design only. Organizational-level Terraform modules require separate policy review.

### Module contracts

| Module | Inputs | Outputs | What not to do inside |
| --- | --- | --- | --- |
| network-vpc | account/env CIDR, subnets, AZs, endpoint policy | VPC ID, subnet IDs, route table IDs | Do not create IAM admin and application |
| vpn-transit | site CIDR, customer gateway IP, attachment IDs | TGW ID, allowed route table IDs | Do not allow default route into Prod |
| client-vpn-entra-saml | SAML metadata, client CIDR, group IDs, TGW | VPN endpoint, auth rules | SAML only for user VPN, not IPsec |
| github-oidc-roles | GitHub repo, environment sub, audience, bounded actions | role ARNs | Prohibit broad trust policy for all repo/branches |
| redis-elasticache | subnet IDs, engine, replica count, auth/encryption, Multi-AZ, size | cache endpoints and SG | Redis does not store durable events |
| load-balancer | VPC/subnets, cert, listener policies, target groups | ALB ARN, target groups | Do not place EC2 in ALB module |
| windows-tempcore-asg | AMI/version, subnet IDs, SG, capacity, role, target group | ASG ID, deployment target | Do not write DB password into user data/state |
| queue-sqs | prefix/env, retention, DLQ/visibility, encryption | queue ARN/URL, DLQ ARN | Do not assume exactly-once |
| database-rds-mysql | subnet group, instance class, storage, backup, Multi-AZ | endpoint, security policy refs | Do not store admin passwords in state |
| monitoring | metrics/thresholds, destination, tag context | alarms, dashboard IDs | Do not write PII to logs |
| budget-tags | cost center, env, owner, threshold | budget refs | Do not combine permissions of different accounts |

## 3. Terragrunt: composition example

Minimal examples for **understanding**, do not run without actual account IDs, CIDR, KMS, state buckets, IAM and versions.

**Staging database stack** (schematic HCL):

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

**Production** inherits structure, but uses **its own** state, account, subnet IDs, IAM, secrets, RDS Multi-AZ and two AZs; changing prod variables must not change staging. Define precise and limited change scope for each root/module. Dependency chain: account/bootstrap → VPC/IAM → queue+DB+ALB → ASG/worker → alarms/backup → release.

**Remote state:** S3 bucket in corresponding target account, SSE/KMS, versioning, minimum IAM permissions and state locking (modern Terraform S3 backend supports native lock via **use_lockfile = true**). **Do not use one state** for different environments; where possible separate key for each stack. In bootstrap first create bucket/KMS/deploy roles, then move workload states to remote. Never store state containing secrets in Git.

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

For dynamic key in real root.hcl use Terragrunt path_relative_to_include() and account-aware bucket, not copy static example to 20 directories. Lockfile requires current Terraform/backend version and correct S3 permissions. See [HashiCorp S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3).

### Pipeline and change management

1. PR → format, terraform validate, tflint, security scan, policy check, plan for affected Terragrunt stacks.
2. .NET/DevOps review + security for network/IAM changes. Production apply only after explicit approval and in off-peak window.
3. **GitHub Actions** assume role via **GitHub OIDC + AWS STS** with narrow repo/environment trust; environment approval for prod. TeamCity remains only where needed for on-prem Dev/QA, but does not perform cloud deployment. [Pipeline and migrations](09-github-actions-and-db-migrations.md).
4. All SQL schema changes via **Expand → Migrate → Switch → Contract**, with N−1/N compatibility: GitHub Actions migration gates separate from binary rollout. Restrict PROD destroy; enforce unexpected replace check for RDS/S3/budget services, backup before destructive migrations.
5. Drift detection and audit, centralized log trail, cost tags: environment, service, owner, cost-center, data-class.
6. **Separate blast radius:** network owner has no automatic access to customer data, tooling role has no management admin, stage role does not change prod.

## 4. Specifics of fully self-hosted OSS

Same modules + Terragrunt principles, but Terraform providers for IaaS hoster/libvirt/VMware (depending on actual virtualization), network/firewall and VMs. Install on new VMs using **Ansible**: HAProxy, RabbitMQ quorum, MySQL Group Replication, Prometheus/Grafana/Loki and OpenBao/SOPS. Do not declare whole stack "OSS-only" until hypervisor licenses, Windows TempCore, CI/Jira and actual hosting checked. Terraform does not replace Ansible for guest OS configuration.

## 4.1. Terraform/Terragrunt additions for AWS Well-Architected

**Mandatory Terraform module boundaries:**
- edge-waf-or-cloudflare: select one primary edge, ingress/web/admin route rules, origin access restriction, WAF logs and testable rollback;
- org-guardrails: SCP, IAM Identity Center permission sets/role bindings, CloudTrail organization trail, GuardDuty delegated admin + Security Hub baseline, Config/Inspector as budget permits;
- telemetry-scale: CloudWatch metrics/dashboards/alarms, SNS/EventBridge to on-call, ingest/web ASG policy by workload, consumer ASG policy by backlog/worker **with DB limiter**;
- incident-automation: runbook references, alarm drill, safe SSM access, backup/PITR drill evidence;
- finops: budgets/anomaly detection, environment cost allocation tags, edge/security line items, max ASG capacity constraints.

**Do not execute preview-plan at will:** production infrastructure changes only through explicit approvals and policy-as-code; Security/Network modules — separate roles and state. Cloudflare Terraform provider (if selected) must use limited API token from secret store, not store token in Terraform state/CI logs. AWS-native WAF also has its own Web ACL/requests/rules cost; select route according to [SEC-001](06-security-devsecops.md).

**Scaling and Quotas:** for EC2 Auto Scaling declare min=2 (two AZs) and max after capacity/budget calculation. Scale userspace by RPS/target, consumers by SQS backlog per worker and RDS connections guardrail. Account for Windows EC2 boot/warmup, ALB/SQS/EC2 limits, RDS DB max_connections; metrics and thresholds — [OBS-001](05-observability-autoscaling.md).

**Operational verification:** IaC plan lint/security, temporary STS roles, separate continuous audit logs. This design uses **Windows EC2 in AWS**; administrator rights do not follow from VPN access. Creation of these modules is still **NOT IMPLEMENTED**.

## 5. Practice I rely on (from CV)

**My strongest area of expertise is IaC (Infrastructure as Code).** It is through IaC that I build architectural solutions: modular components, controlled changes, infrastructure standardization and repeatable environment creation. Confirmed experience — AWS CDK (Node.js), Terraform/Terraform CDK and leadership of IaC task force; Terragrunt selected in this project as proposed tool, without claiming prior production experience.


**Microsoft Entra SSO and GitHub Actions experience is confirmed by CV.** SAML for VPN experience separately stated by candidate; backward-compatible DB migrations also confirmed by candidate. Detailed CI/CD choice — GitHub Actions in AWS (OIDC/STS), not TeamCity.

**IaC experience confirmed:** I designed a multi-account AWS platform on reusable **AWS CDK (Node.js)** components with Microsoft Entra ID SSO federation and TeamCity; coordinated an IaC group of five engineers, reducing environment creation time from weeks to hours. In other projects I used **Terraform, Terraform CDK, Ansible, Helm, GitLab CI/Jenkins** and reduced AWS infrastructure costs by up to **40–50%**.

**Honesty boundary:** Terragrunt is not listed in CV as a production tool I already used. Choosing **Terraform + Terragrunt here is an architectural proposal**, not an invented achievement; it requires technical PoC and module testing. Do not confuse CDK experience with claim "I operated Terragrunt at an employer".

**Recommended official sources:** [AWS multi-account](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/dedicated-accounts.html), [AWS Control Tower](https://docs.aws.amazon.com/controltower/latest/userguide/what-shared.html), [Terraform S3 state](https://developer.hashicorp.com/terraform/language/backend/s3), [Terragrunt documentation](https://terragrunt.gruntwork.io/docs/).

**Detailed specifications:** [VPN SAML / Microsoft Entra ID](08-identity-and-vpn.md), [GitHub Actions and compatible MySQL migrations](09-github-actions-and-db-migrations.md), [Redis OSS/ElastiCache](10-redis-role-and-failure.md).

## S2: AWS Staging network boundaries

In standard Frankfurt region ALB requires at least two subnets in different AZs (each /27 or larger, minimum 8 free IPs); private RDS DB subnet group also spans two AZs. At S2 **one** app EC2 and **one** RDS MySQL Single-AZ, Redis single-node, no standby. In Terraform vpc/alb/db modules verify distinct AZ IDs and subnet groups; cost of second app/DB instance is not added solely for network topology. [ALB subnets](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html#subnets-load-balancer), [RDS subnet groups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html).
