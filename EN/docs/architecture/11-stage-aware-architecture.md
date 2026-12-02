# ARCH-STAGES — architecture by stage S0–S5

> **The key point first.** This is the reference stage map. S0 has no AWS yet, S1 establishes the foundation, S2 tests staging, S3 is a small production pilot, and S4–S5 depend on measurements.
>
> **Language:** English · [Russian edition](../../../RU/docs/architecture/11-stage-aware-architecture.md) · [Acronyms](../ABBREVIATIONS.md). All figures, hypotheses and constraints below retain their original status.

**Status:** design, no AWS resource deployed. **Date:** 2026-12-01. **Basis:** [AWS design review](../reviews/2026-12-01-aws-well-architected-design-pass.md), [BMAD 16-section review](../reviews/2026-12-01-bmad-infrastructure-checklist-pass.md), [roadmap](../roadmap/00-year-plan.md). **Rule:** do not project S5 target state into S0–S2. Each stage has its own runtime footprint, accounts, data, gates, risks and cost.

## 0. Architecture names — common PDF terminology

| Exercise mode | Implementations | Constraints |
| --- | --- | --- |
| **A — paid services permitted** | **A1: Self-hosted OSS runtime + paid support/backup/edge/LLM**, **A2: Hybrid AWS managed** | May buy managed components, paid support and licences. Budget several thousand dollars/month, justify choice |
| **B — fully Open Source** | **B: Self-operated OSS on own/unmanaged VMs**, including OSS CI/IaC/WAF/IdP and **own LLM inference** | No paid licences or consumed managed services; IaaS rental/engineering labour allowed, but TCO required |

Letters **now match PDF**, no "internal B=OSS/A2=Hybrid". **A1/A2 are two technical implementations of one paid option A**, B is alternative mode. Additional operational monetisation of product B (support/implementation/training/B2C) is a separate business model, not a way to include paid services in B. [Full comparison and B economics](13-paid-options-and-oss-economics.md).

**Unchanged common S0 conditions:** 4 Windows VMs, MySQL, TeamCity+Jira+RDP. In A2 from S1/S2 — GitHub Actions OIDC, Entra ID SAML Client VPN for staging engineers, Redis from S2. In A1/B — Linux+OSS components from S2 only after PoC; **B cannot include external managed LLM, paid CI, modern BUSL Terraform, Windows runtime** without violating mode. **B requires OpenTofu** and self-operated OSS inference (or separate approved exception, after which it cannot be called strict B).

## 1. Stage inventory: what actually appears and when

| Stage | Time | On-prem / code | AWS accounts | Runtime / changes |
| --- | --- | --- | --- | --- |
| **S0: As-Is + Stabilize** | W1–2 | Existing DEMO/DEV/QA Windows VMs and DB MySQL VM; TeamCity/Jira. Boxed customers on own servers | **No AWS workload** | Secrets, privacy, off-host backup/restore, .NET/MySQL diagnostics |
| **S1: Foundation** | W3–8 | TeamCity performs role-based self-service Dev/QA/Demo deploy/rollback on-prem. .NET PoC contract+Linux compatibility | Management/Organizations, Log Archive, Security and Staging account **without mandatory app runtime** | GitHub Actions OIDC roles for Staging, Terraform/Terragrunt state/guardrails. **No TGW, prod ASG/RDS** |
| **S2: AWS Staging (A2 paid Hybrid)** | M3–4 | Dev/QA on-prem, synthetic data | Staging VPC + Security/Logs, **prod empty or not created** | Windows EC2 app/ingest PoC, SQS+DLQ, RDS Single-AZ, **single-node Redis**, ALB, CloudWatch/OTel, **Entra SAML Client VPN directly to staging VPC**, GHA OIDC |
| **S3: Hosted B2B pilot** | M5–6 | Dev/QA and boxed customers continue operating, no mass migration | Production **separate account/VPC**, central Security/Logs. **Network account only if transit genuinely needed** | 2 AZ: ALB/WAF, Windows ASG ingress+web after PoC, SQS/DLQ, consumers with DB cap, **RDS MySQL Multi-AZ**, **Redis primary+replica Multi-AZ**, backups/PITR, SSM; IAM Identity Center; GitHub Actions prod approval. **No VPN route to prod** |
| **S4: B2C beta** | M7–9 | Legacy QA/Dev retained | Same stage/prod accounts; new accounts **not mandatory** | S3 infra + B2C auth/tenancy, freemium quota, fair-use/abuse limits, separate AI jobs queue if needed, cost metering per user/tenant; cohorts by capacity |
| **S5: Controlled scale** | M10–12 | Reduce on-prem only if ROI | Optional Network/Tooling/DR accounts **as needed** | Expand/separate ASG/RDS/Redis from measurements; if needed, isolated tenant cells and separate DB/queue failure domains, Linux Worker/Spot after PoC |

**The difference is fundamental:** S0/S1 — no hosted runtime; S2 — **non-HA staging**, S3 — HA for limited B2B pilot, S4/S5 — product and technical B2C requirements.

## 2. S0 — actual state, no fictional cloud

```mermaid
flowchart LR
  TC["TeamCity build"] --> J["Jira ticket: build number"]
  J --> OPS["Sysadmin: manual RDP deploy"]
  OPS --> D["VM-DEMO Windows: 2 TempCore"]
  OPS --> V["VM-TEST Dev Windows"]
  OPS --> Q["VM-TEST QA Windows"]
  D --> DB[("VM-DB Windows: MySQL 8 ~300 GB; backup same disk")]
  V --> DB
  Q --> DB
  B2B["200 boxed B2B customers: own servers"]
```

S0 has **no** SQS, Redis, AWS, autoscaling or 2 AZ. Fix security, backups, diagnostics and restore procedure **without changing agent protocol**.

## 3. S1 — foundation without premature production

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

**Do not build:** Transit Gateway, Site-to-Site VPN, public prod ALB/RDS or Redis HA ahead of time. S1 needs IAM/SCP, CloudTrail, agreements on Terraform modules and identity smoke test. No dedicated tooling account while GitHub Actions with OIDC meets CI/CD needs.

## 4. S2 — staging for tests only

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

Client VPN **in Staging account + VPC subnet association, no TGW**. Simpler for one VPC; Entra SAML IdP for Client VPN is in the corresponding AWS account. Site-to-Site VPN only if **internal VMs** must route to staging; compare direct VPC VGW with future TGW. VPN failure **must not interrupt external ingestion**. **S2: network in two ordinary Frankfurt AZs:** ALB uses two subnets (different AZs, /27 or larger and minimum 8 free IPs each); private DB subnet group — two AZs. App EC2 and RDS instance remain in one AZ, Redis single-node; second AZ does not mean second server or standby. [AWS ALB](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html#subnets-load-balancer), [RDS VPC](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html). Stage does not prove HA: run separate temporary HA-like failure tests for S3.

## 5. S3 — pilot production after S2 gate

```mermaid
flowchart TB
  AG["Limited B2B cohort + agents"] --> EDGE["Cloudflare WAF or AWS WAF: choice gate"]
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

**Processing:** SQS Standard may duplicate/reorder; consumer ACK/delete **after** SQL commit, uniqueness by tenant+agent+event and controlled retry. With MySQL PITR to a point before a message deleted from SQS, some previously acknowledged events may disappear: choose product RPO or independent journal with replay. **Do not promise zero loss without that evidence.**

**Operations:** ALB/ingestion SLO from durable queue ACK; Web read and AI deadline separately; Redis failover with bounded SQL fallback; DB connection budget and N−1 load tests. Prod not connected to office VPN: management via IAM Identity Center/SSM/GHA OIDC with audit/approval.

**Pilot limit:** two AZs are minimum topology, **not proven capacity for 100k**. EC2/Redis/RDS type determined by S2 SQL/agent benchmarking.

## 6. S4–S5: B2C evolution, optional cells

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

- **S4:** B2C identity/quotas/cost model, cohort-based rollout, deletion/export; **reuse S3 prod** with verified isolation. **Do not** automatically build K8s, multi-region or extra network accounts.
- **S5:** if one SQL/queue failure domain is insufficient after tuning/quotas, move to cells/tenant sharding **only through separate ADR**, migration tests and recovery calculation. This is an option, **not** an M12 commitment.
- **Network/Tooling/DR accounts:** introduce for multi-VPC connections, dedicated runners or recovery requirements; not because they look attractive in the final diagram.

## 7. A1 paid Self-hosted OSS and B strictly Open Source — differences by stage

**S0** for both is existing Windows VMs with incident and unresolved P0, **not target OSS runtime**. External operator in S0 does not relieve TempCompany of secrets and data dump remediation. Detailed S3 diagrams of both modes: [ARCH-OPTIONS-002](13-paid-options-and-oss-economics.md#3-diagrams-what-is-added-to-the-common-ingestion-backbone-in-s3).

| Stage | **A1: Paid Self-hosted OSS** | **B: Strict OSS** |
| --- | --- | --- |
| **S0 (W1–2)** | Rotate secrets, off-host backup, MySQL/ADO.NET diagnostics, no new paid managed components before approval | Same existing VMs as transitional legacy, do not call Windows/TeamCity/Jira OSS target |
| **S1 (W3–8)** | Linux PoC, agree paid DBA/backup/on-call provider and actual SLA/responsibility; infrastructure Terraform+Terragrunt permitted | Linux PoC; **licence audit Windows/TeamCity/Jira/Terraform/Redis/LLM/drivers**; design Forgejo+OpenTofu+Terragrunt, WireGuard/OSS IdP; test feasibility of OSS local inference |
| **S2 (M3–4)** | Staging Linux on own VMs: HAProxy/MySQL/RabbitMQ/Redis single-node; paid consultant may support recovery test, external LLM API available | Staging Linux VMs with same OSS services, OSS CI/IaC, **local OSS LLM** proof quality/latency/compute; no managed LLM |
| **S3 (M5–6)** | Own prod VM HA: 2+ app nodes, 3×RabbitMQ quorum, 3×MySQL Group Replication or chosen topology, Redis HA + 3 Sentinel voters, 2×HAProxy, offsite PITR, **paid DBA/on-call/backup/edge SLA** | Same self-hosted OSS HA; **entire** stack/CI/alerts/LLM inference self-operated without paid licences and consumed managed services. **NO-GO** without staff/HA/AI PoC |
| **S4 (M7–9)** | B2C beta quotas, paid external LLM reports, SLA support, cost per tenant | B2C beta freemium, OSS-hosted inference + fair-use tokens, paid support/implementation contracts as revenue (NOT paid managed dependency) |
| **S5 (M10–12)** | Rightsize self-managed VMs, support contracts according to incident growth, cells only by metrics | Self-operated scale MySQL/queue/Redis/local inference, OSS support revenue vs actual SRE+GPU costs |

**Critical AI model effect:** in B, original external LLM API from PDF violates "no managed services" constraint; strict B requires moving **inference to own VMs** with OSS serving and licence-permitted model. Cost and quality unknown before PoC and may make timeline or budget infeasible. **If company does not open TempCore itself** but uses OSS infrastructure, this fits infrastructure reading of exercise; requirement of *fully open product source code* needs separate rights-holder decision and commercial model change.

**Cheap VM ≠ cheap responsibility.** A1 pays contractor for operations scope but does not remove MySQL/RabbitMQ/Redis ownership; B must independently deliver same SLO/DR/patching/on-call distribution. Both options require Open Source licence compliance, including Redis 8 AGPLv3; in B OpenTofu preferred over BUSL Terraform.

## 8. Stage gates and evidence

| Gate | Measurable evidence | Sign-off |
| --- | --- | --- |
| S0→S1 | Secrets rotated, dumps removed, backup restored, RCA symptom and hypotheses with confidence recorded; continue S1 if logs lost; baseline measured or measurement owner assigned | Product/data owner + .NET + sysadmins |
| S1→S2 | Common: QA self-service install/rollback and lead time vs 1–2 days, RBAC Dev/QA/Demo. A2: AWS account audit, IAM/OIDC, state, no prod route; A1/B: Linux/CI PoC and corresponding gates | DevOps + IT/Security + .NET lead |
| S2→S3 | ACK + SQL idempotency, SQS outage behaviour, MySQL down 20min, Redis fail/DB stampede, staging DAST/tenant isolation, Windows boot + N−1 in HA-like env, **re-priced S3** | QA + .NET + DevOps + product/data owner |
| S3→S4 | Signed pilot release, small B2B cohort incident SLO + restore drill, CloudTrail/GuardDuty, WAF origin bypass, full forecast incl Redis/VPN/WAF/LLM, operational ownership | Product + release owner + Security |
| S4→S5 | Successful B2C cohort, model DAU vs active concurrency, p95/p99, cost per report/tenant, no privacy breaches; S5 scaling ADR approved only as needed | Product + DevOps + QA |

**Invariant:** S0/S1 never claim SQS/Redis/ALB/cloud deployed. S2 never claims Multi-AZ RDS for stage. S3 never claims verified 100k capacity. Only report **NOT RUN / PLANNED / VERIFIED WITH EVIDENCE** per resource.

## 9. Dependent documents

[README](../../README.md) · [A/B design](03-variants-selfhosted-hybrid.md) · [VPN](08-identity-and-vpn.md) · [GHA/OIDC/SQL migrations](09-github-actions-and-db-migrations.md) · [Redis](10-redis-role-and-failure.md) · [Observability](05-observability-autoscaling.md) · [FinOps](../finops/2026-12-cost-model.md) · [Roadmap](../roadmap/00-year-plan.md).

## 10. Independent Client & GenAI observability path — strictly S0→S5

[OBS-CLIENT-001](12-client-and-ai-observability.md) is source of truth for new sub-path. **Do not depict it as deployed infrastructure in S0/S1**: existing Time Tracker desktop agent collects activity, but there is no evidence it already uses OTel.

| Stage | Where diagnostics actually run | Infrastructure changes | Gate |
| --- | --- | --- | --- |
| **S0** | Existing on-prem VMs / customer Event Logs | **No AWS/Collector**, inventory errors/local retries | Offline diagnosis with synthetic data, PII classification |
| **S1** | Local PoC/CI | Version diagnostics schema, SDK contract, bounded buffer, privacy allowlist; **no AWS runtime** | Offline fail-open, redaction unit tests |
| **S2** | **Staging AWS account** | Route `/api/diagnostics` behind **existing ALB** + private Collector/backend; OTel traces ingress→SQS→DB, GenAI token/cost | DO-01—DO-06, no direct public OTLP, stage-only data |
| **S3** | **Production AWS account**, B2B pilot tenants only | Separate prod diagnostics endpoint, bounded telemetry and sampled traces, on-call sync health, AI latency/tokens/cost | Privacy owner + cost approval, fail-open if Collector stops |
| **S4** | Same prod services, limited B2C cohorts | More accurate health/version counters, policy-controlled support diagnostics, synthetic quality evals | Privacy and tenant unit cost not violated |
| **S5** | Existing prod path, size by actual cohort metrics | Cardinality limits, sampling, retention, capacity by telemetry RPS/GB, **no mandatory new AWS account** | 100k stress telemetry cost, privacy deletion, SLO tests |

**Self-hosted A:** same requirements and stages, but private OSS Collector → Prometheus/Grafana/Loki/Tempo on own VMs; no managed AWS services in strict OSS option.

**Trace context is not authentication.** HTTP `traceparent` only after validation; link SQS via server-owned context/Span Links and stable batch_id. Do not send raw URL/windows/LLM prompts to diagnostics. Diagnostics failure **does not block** business ingestion.

**S1 transitional delivery for all options:** [TeamCity self-service on Windows VMs](14-legacy-windows-delivery.md). S3 gate does not depend on obtaining lost historical logs, but requires reproducible burst/DB outage, ACK ID reconciliation, drain and alert ([TC-036](../../specs/001-hosted-foundation/spec.md#tc-036)).
