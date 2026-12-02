# Two target architectures: Self-hosted OSS and Hybrid AWS

> **Key point first.** This document compares self-operated infrastructure and hybrid AWS. Both options must meet the same security and recovery requirements.
>
> **Language:** English · [Russian edition](../../../RU/docs/architecture/03-variants-selfhosted-hybrid.md) · [Abbreviations](../ABBREVIATIONS.md). Technical calculations and open questions below retain their original values.


> **Update after independent design reviews on 01.12.2026:** topology depends on stage. Source of truth about AWS/on-prem resources is [ARCH-STAGES](11-stage-aware-architecture.md). **S0** existing Windows VMs, **S1** IAM/GHA/landing zone without runtime, **S2** Staging (2 AZ network, app/RDS Single-AZ) with Entra SAML Client VPN directly into staging VPC and single-node Redis, **S3** Prod AWS 2AZ + RDS/Redis HA and limited B2B cohort, **S4–S5** B2C and measured scaling. **TGW/Network account/Site-to-Site are optional** if routing between several VPCs/office servers is not needed. Infrastructure controls are PLANNED, not VERIFIED.


**Status:** design for discussion. **Basis:** "Brokeree test.pdf" (fictional scenario). **Launch target:** hosted B2B pilot in ~6 months. **Related documents:** [DDD and DFD](02-ddd-and-dfd.md), [incident](01-incident-remediation.md), [AWS account topology](04-aws-accounts-and-terraform.md), [FinOps](../finops/2026-12-cost-model.md).

## 0. Principle, labels and constraints

**Original PDF:** **A = paid services**, **B = fully OSS**. There are now three technical implementations: **A1 = paid Self-hosted OSS runtime (buy SLA/backup/edge/LLM)**, **A2 = paid Hybrid AWS (RDS/SQS/ElastiCache/EC2/GHA)**, **B = strict OSS full self-operated**. No previous A/B inversions.

S0 — existing Windows VMs only; S1 — solution/contract choice and foundations; S2 — separate test environments; S3 — production pilot; S4–S5 — B2C according to actual load. Diagrams below describe **S3 target**, not an already deployed system. [Stage-by-stage map](11-stage-aware-architecture.md), [three models and commercial economics of B](13-paid-options-and-oss-economics.md).

**Shared logical pipeline:** HTTPS ingress → durable queue → bounded idempotent consumer → MySQL, Web/API+Redis and AI jobs separately. Today TempCore is one Windows Service, separating it requires .NET PoC.

## 1. Option B: fully Open Source, self-operated (S3 target)

### Logical deployment diagram

```mermaid
flowchart TB
  AG["Desktop agents / web users"] --> FW["Firewall / WAF if OSS solution available"]
  subgraph OFFICE["On-prem / own or rented VMs — Linux after PoC"]
    subgraph NONPROD["Non-production zone"]
      DEV["VM Dev / QA / Demo\nSynthetic data"]
      CI["Forgejo / Jenkins\nCI runners / registry"]
    end
    subgraph PROD["Production — separate network and failure domains"]
      LB1["HAProxy A"] <--> LB2["HAProxy B"]
      ING1["Ingestion VM-1"] --- ING2["Ingestion VM-2"]
      RQ1[("RabbitMQ-1")] --- RQ2[("RabbitMQ-2")]
      RQ2 --- RQ3[("RabbitMQ-3")]
      DB1[("MySQL InnoDB Cluster-1")] --- DB2[("MySQL Cluster-2")]
      DB2 --- DB3[("MySQL Cluster-3")]
      WEB["Web/API VM-1/2"]
      REDISA[("Redis OSS 8 cache
primary + replica + Sentinel")]
      AI["AI workers + local OSS LLM model/serving: Linux VM/systemd"]
      OBS["Prometheus/Grafana/Loki\nAlertmanager + runbooks"]
    end
    BK["Encrypted backup in independent building/provider"]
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

**Important:** diagram lines are conceptual; RabbitMQ quorum and MySQL Group Replication use their own quorum protocols. One VM or one hoster cannot automatically be considered independent fault domains. Minimum HA implies different physical hosts, disks, network paths and verified virtual IP or DNS failover, otherwise HAProxy-2 guarantees nothing.

### Components and operational cost

| Function | OSS choice | Risk and responsibility |
| --- | --- | --- |
| OS and services | Linux + .NET systemd (after PoC), Docker where applicable | Windows-specific TempCore dependency may block option |
| External ingress | 2× HAProxy + firewall / rate limit | External HA for VIP/DNS required, not just two processes |
| Queue | 3× RabbitMQ quorum, DLQ/retries | Quorum/disks, operators must understand split-brain prevention |
| DB | MySQL Community InnoDB Cluster / Group Replication and MySQL Router | 3 data nodes and backup, failover configuration, data volume × replication |
| Redis | Redis Open Source 8 AGPLv3 + primary/replica/Sentinel | Cache/quotas, not source-of-truth or substitute for RabbitMQ/MySQL |
| Application availability | Web/ingest VMs in different failure domains | Deploy with health checks, capacity and rollback |
| CI/CD | Forgejo/Jenkins + Ansible + OpenTofu/Terragrunt | Maintenance of own CI runners/secrets and updates |
| Secrets | OpenBao (after HA assessment) or SOPS/age and limited service identities | Master keys must not be stored on same hosts |
| Monitoring | Prometheus/Grafana/Loki/Alertmanager | Logs contain sensitive fields: redaction/retention |
| Backup/PITR | MySQL binlogs + restic in separate failure domain, restore drill | No managed RTO guarantee; storage and recovery on company side |

**Do not hide cost:** a dozen or more VMs/equivalent fault domains, duplicated disks, copies of 300+ GB and complex recovery. This may be cheaper than AWS as a resource bill, but only if actual DBA/SRE/on-call hours are accounted for; team of two sysadmins does not yet know product operations.

### Environment topology

- Dev/QA/Demo: isolated segments and automated deployment; **do not** use original non-anonymized customer dumps.
- Staging: dedicated Linux VMs, similar production versions, but moderate capacity and anonymized data. DB/queue failure test mandatory.
- Production: separate VLANs/networks and independent VMs; access only via VPN/identity and audit, no routine RDP.
- Off-site backup: not on same VM, not on shared datastore and preferably not with one provider.

**B blocker:** Windows Service must pass Linux PoC. Strict B cannot retain external LLM API — needs self-hosted OSS inference, OSS model/driver license verification, OpenTofu instead of BUSL Terraform, own CI, VPN/IdP and security. Without these, B is not pilot-ready.

---

## 1.1. Option A1 — paid services with Self-hosted OSS runtime

This is **a separate paid alternative A**, not part of B. MySQL Community, RabbitMQ quorum, Redis OSS, HAProxy, applications remain on **own/rented VMs**, but TempCompany **buys** the operational services it needs: contracted DBA support, SRE on-call, secure external offsite backup, managed monitoring/DDoS/edge, external LLM API. This accelerates first pilot when contract and provider skills exist; **operational responsibility for MySQL/Rabbit/Redis and TempCore code remains with product**, does not disappear because of SLA.

**S0:** no new production, incident and security on original VMs. **S1:** Linux PoC, contracts/price+RTO/RPO agreements. **S2:** Linux VM staging with self-hosted OSS components and paid support in rehearsal. **S3:** OSS VM HA on independent hosts + actually on-call vendor; verify failover and restore. **S4–S5:** growth on own VMs and SLA/cost extension based on data.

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

**Cost:** VM/disks/traffic/electricity + DBA/SRE/backup/SLA contract + external LLM tokens + security; **no confirmed quote**. Differs from B not by drawing of software components, but paid operational dependencies and ability to retain external LLM API. [Full business model/FinOps](13-paid-options-and-oss-economics.md).

## 2. Option A2: paid Hybrid AWS managed services (S3 target) — on-prem Dev/QA, AWS Staging/Prod

### Why this separation

- **Dev / QA / Demo** already exist at company; automate and clean confidential dumps, do not move to AWS for fashion.
- **Staging AWS** — isolated account, similar platform with reduced resources for IAM, routing, deployment, SQS and RDS tests.
- **Production AWS** — another account, two AZs, no route from office VPN by default, separate budgets, IAM and data.
- **Staging Client VPN (S2)** — **AWS Client VPN with Microsoft Entra ID SAML for people** placed in Staging account with VPC target subnet association, **without TGW**. Site-to-Site IPsec and Network account/TGW only with real multi-VPC or office VM routing need, production IAM/SSM separate. See [detailed specification](08-identity-and-vpn.md).
- **GitHub Actions OIDC** without mandatory Tooling account; **Security/Log Archive** — separate roles, details in [04-aws-accounts-and-terraform](04-aws-accounts-and-terraform.md).

### AWS diagram — S3 pilot, staged accounts without mandatory TGW

This is **S3**, not S0/S1 state. Environment separation and exact evolution: [ARCH-STAGES](11-stage-aware-architecture.md).

```mermaid
flowchart LR
  USER["Agents / customers: Internet"] --> EDGE["Cloudflare WAF or AWS WAF"]
  EDGE --> ALB["Prod account: ALB TLS 2AZ"]
  subgraph PROD["Production AWS account / isolated VPC"]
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

**Diagram accuracy:** internet-facing ALB is in public subnets of two AZs, EC2/RDS/Redis in private subnets. Staging Client VPN targets Staging VPC **directly** (IAM SAML provider in same AWS account), Production receives no routes from it. **S1 has no app EC2/RDS and no paid Client VPN**. Network account/TGW and Site-to-Site IPsec are not included in baseline S3 by default. OIDC/STS cloud deploy does not require office VPN.

### AWS diagram — Production VPC by failure zones

```mermaid
flowchart TB
  CL["Internet: desktop agents / web users"] --> ALB["Application Load Balancer\npublic subnet AZ-a + AZ-b"]
  subgraph PVPC["Production VPC / account — EU"]
    subgraph AZ1["Availability Zone a"]
      A1["Private EC2 Ingest a\nWindows / On-Demand"]
      W1["Private EC2 Web a\nWindows / On-Demand"]
      D1[("RDS writer (Multi-AZ deployment)")]
      NA["NAT a (if needed)"]
    end
    subgraph AZ2["Availability Zone b"]
      A2["Private EC2 Ingest b\nWindows / On-Demand"]
      W2["Private EC2 Web b\nWindows / On-Demand"]
      D2[("RDS standby — NOT read replica")]
      NB["NAT b (if needed)"]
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

**About diagram:** ALB routes separate paths/domains to ingress and web target groups; if processes cannot be extracted from TempCore, **2 ASGs are not considered implemented**. Staging can start with one Windows instance and RDS Single-AZ for budget reasons, but must have separate HA-like fault tests in production-like test profile. Counting RDS Multi-AZ standby as productive read replica is an error.

### Where to place CI/CD

**For AWS Staging/Production use GitHub Actions**, GitHub Environments approvals, AWS OIDC/STS with separate limited stage/prod roles and one immutable artifact digest for all stages. Delivery to Windows EC2 through SSM/CodeDeploy/AMI rollout without RDP. TeamCity performs self-service deploy/rollback of existing Windows Dev/QA/Demo from S1 ([process](14-legacy-windows-delivery.md)), but is **not** cloud deployment orchestrator. Change DB via **Expand → Migrate → Switch → Contract**, with N−1/N compatibility: binary rollback without SQL downgrade. See [CI/CD and migrations](09-github-actions-and-db-migrations.md).

For initial Windows-compatible path: private Windows EC2, ASG, baked AMI and SSM Agent. .NET Worker under Linux/containers and Spot are separate improvement after OS compatibility PoC.

### DFD: trust boundary change in hybrid path

```mermaid
flowchart LR
  DEV["On-prem Dev/QA\nsynthetic data"] -->|"Optional Site-to-Site IPsec"| ST
  ENGINEER["Engineer"] -->|"Entra SAML → AWS Client VPN → Staging"| ST["AWS Staging\nsanitized fixtures"]
  CICD["GitHub Actions cloud release"] -->|"OIDC / short-lived STS + approval"| PROD["AWS Production\nseparate account"]
  EXT["Desktop agents via Internet"] -->|"TLS + tenant auth"| PROD
  PROD -->|"CloudTrail / security audit"| LOG["Log Archive account"]
  PROD -->|"Minimized data"| LLM["External LLM"]
  ST -.->|"Access to prod DB DENIED by policies"| PROD
  DEV -.->|"NO VPN route to prod"| PROD
```

Technically arrows with prohibition are **policy and target rule** (IAM, routes, security groups, SCP), not merely a promise in diagram.

## 2.1. Well-Architected reinforcement of hybrid option

**Ingestion at public boundary:**
1. **Cloudflare proxy + WAF (if adopted as edge provider)** → ALB with restricted origin access: Cloudflare IP allowlist/verified Authenticated Origin Pulls; TLS Full (strict) separately. Alternative — **AWS WAF Web ACL on ALB** and AWS-native edge. Two WAFs simultaneously not mandatory: threat model and cost first.
2. **Eliminate direct-to-ALB bypass**, and do not enable interactive CAPTCHA/challenge for desktop agents: API tokens, tenant quotas, rate limits and 429-safe retry.
3. **Security / Logging:** SCP/IAM Identity Center, org CloudTrail, GuardDuty delegated admin and Security Hub CSPM, Windows AMI inspection and encrypted backups. Security logs in separate Log Archive account with verified deletion protection.
4. **Observability + scaling:** ingress/web ASG — ALB RequestCountPerTarget/measured batches/s per target; consumers ASG — SQS backlog per worker + queue age; DB connection saturation/slow queries — **guardrail**, not trigger for endless scale-out.
5. **Reliability:** distribution across two AZs and N-1 capacity test; RDS Multi-AZ standby not read replica; zero-loss after restore of old DB backup not promised without separate replay log.
6. **FinOps:** control AWS account cost center, edge/security line, NAT/TGW, Windows and RDS; Spot only for checkpointable, idempotent jobs, not sole production ingest.

Full specifications: [capacity](00-capacity-and-system-design-checklist.md), [observability](05-observability-autoscaling.md), [security](06-security-devsecops.md), [Well-Architected gap review](07-aws-well-architected-review.md), [annual roadmap](../roadmap/00-year-plan.md).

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

## 3. Comparison against assignment criteria

| Criterion | A1: paid Self-hosted OSS | A2: paid Hybrid AWS | B: strict OSS |
| --- | --- | --- | --- |
| First 6 months | Realistic only with confirmed DBA/backup/on-call contract and .NET PoC | **Preferred** managed DB/queue/cache, but TempCore refactor and cost gate required | Linux/OSS stack + own LLM inference: highest schedule risk |
| HA and DR | Self-managed MySQL/RabbitMQ/Redis with external paid expertise | RDS Multi-AZ/SQS/ElastiCache + own DB/AI tests | Self-managed HA, on-call and recovery without managed service |
| LLM | External paid API | External paid API | Self-hosted OSS serving+model, cost/quality in PoC |
| Cost control | VM + SLA/backup/LLM + team hours | AWS bill + WAF/security/LLM; provisional $3.93k S3 with reserve BEFORE some costs | VM+staff+CPU/GPU, no managed/license fees; TCO not necessarily lower |
| Security/observability | OSS stack with commercial additional services | IAM/CloudWatch/GuardDuty, WAF/Cloudflare | OSS WAF/IdP/CI/monitoring and full self-operation |
| Weaknesses | Support contract does not replace architecture and own responsibility | AWS dependency and cost | Expertise, Windows PoC, OSS LLM/driver licenses, nighttime on-call |

**Customer requests two A/B modes, not just two diagrams:** two paid implementations A1/A2 shown separately; B fully OSS with own customer services. [Full matrix](13-paid-options-and-oss-economics.md).

## 4. Recommendation

For first hosted B2B choose **A2 — Hybrid AWS**: clear path from known Windows VMs to GitHub Actions, ElastiCache, AWS RDS/SQS/ASG with limited operations team. But **deployment without incident remediation and privacy verification is prohibited**. Retain A1 paid Self-hosted as paid alternative, and B strict OSS as documented alternative mode and fallback under incompatible cost, data sovereignty or vendor restrictions.

**Outside timebox:** Kubernetes/EKS, service mesh, own LLM hosting, cross-region active-active, full B2C billing and automatic mass migration of 200 customers.

**Source for multi-account:** [AWS Security Reference Architecture](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/dedicated-accounts.html); for DB [RDS Multi-AZ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_Concepts.MultiAZSingleStandby.html).

**Detailed solutions:** [SAML/Entra Client VPN](08-identity-and-vpn.md), [GitHub Actions and compatible DB migrations](09-github-actions-and-db-migrations.md), [Redis OSS/ElastiCache](10-redis-role-and-failure.md), [Golden Signals](05-observability-autoscaling.md).
