# ARCH-OPTIONS-002 — A1/A2 paid services, B fully Open Source, monetisation

> **The key point first.** Paid delivery and use of Open Source are not mutually exclusive. This document separately addresses licences, ownership of operations, costs and revenue options.
>
> **Language:** English · [Russian edition](../../../RU/docs/architecture/13-paid-options-and-oss-economics.md) · [Acronyms](../ABBREVIATIONS.md). All original decisions, calculations and unapproved assumptions below are preserved.

**Date:** 2026-12-01 · **Status:** preliminary architecture hypotheses for a 45–90-minute exercise, not an implemented product. **Source of truth for numbering — original employer PDF, p. 3:** **A = paid services** with paid tools/managed services permitted, **B = fully OSS** on own or rented VMs without paid licences and consumed managed services. **Do not use the former reversed A/B numbering.**

**New breakdown requested by candidate:**
- **A1 — Paid Self-hosted OSS:** platform component source code primarily open source on own/rented VMs; **paid services permitted**, e.g. contracted 8×5/24×7 support, commercial DB expertise, off-site managed backup, commercial DDoS/edge protection, external LLM API, commercial tools. **Core runtime (MySQL/RabbitMQ/Redis) remains self-managed**. Difference from B: buy external operations resources/services and SLA, not an attempt to declare OSS software paid.
- **A2 — Paid Hybrid AWS:** Dev/QA stay on existing VMs, S2 Staging and S3 Prod in separate AWS accounts, RDS MySQL Multi-AZ, SQS, ElastiCache Redis, Windows EC2 ASG, GitHub Actions OIDC, Entra ID Client VPN for stage as needed, CloudWatch/GuardDuty. External LLM API with quotas. Managed services reduce DB/queue/cache operations burden but do not fix TempCore quality.
- **B — 100% OSS platform/self-operated:** only OSS software and own operations on own/rented **unmanaged IaaS VMs**; **no paid licences, managed DB/queue/cache/CI, WAF SaaS or external paid LLM API**. Paying for bare metal/VMs/electricity and labour **is permitted** (PDF "own/rented VMs"), but still significant TCO. Portability of current TempCore Windows Service to free Linux is unproven; full B is **BLOCKED** pending PoC. Strictly "entire product OSS", if it also means publishing TempCore code, **requires a business decision and legal rights to the source**: PDF itself requires OSS for platform and tools, but does not state that TempCore code is currently open.

## 1. Cost, risk and boundary matrix

| Area | A1: paid self-hosted OSS | A2: paid Hybrid AWS | B: strict OSS |
| --- | --- | --- | --- |
| Host/OS | Linux VM/self-managed; paid hoster SLA and external support permitted | Windows EC2 as needed, later Linux after PoC | Linux on unmanaged VM; no Windows runtime licence in target |
| Ingress | HAProxy + OSS WAF; optional paid DDoS/edge support | ALB + Cloudflare **or** AWS WAF, origin lock | HAProxy + OSS WAF (e.g. Coraza/ModSecurity after support check), own TLS/rate limits |
| Queue | RabbitMQ quorum + DLQ, pay for DB/queue ops by contract | AWS SQS Standard + DLQ | RabbitMQ quorum, own HA, backup/monitoring/recovery |
| MySQL | MySQL Community/Group Replication; paid DBA/on-call/offsite backup permitted | AWS RDS MySQL, Multi-AZ S3+ | MySQL Community, self-managed HA and offsite binlog/PITR |
| Redis | Redis OSS 8 AGPLv3, primary/replica/Sentinel; permitted paid support | ElastiCache for supported Redis OSS/Valkey engine, prod Multi-AZ | Redis OSS 8 **selected AGPLv3 option only**, self-hosted + Sentinel; security/licence review |
| CI + IaC | GitHub Actions/TeamCity **permitted**, Terraform/Terragrunt and commercial scanners/secret vaults permitted | GitHub Actions OIDC; Terraform/Terragrunt; IAM/SSM | Self-hosted Forgejo/Jenkins/Woodpecker **subject to licence** + OpenTofu (MPL-2.0) + OSS Terragrunt/Ansible; **do not require modern BUSL Terraform** |
| Monitoring | OTel/Prometheus/Grafana/Loki; optional paid SaaS on-call/observability | CloudWatch/OTel, GuardDuty/Security Hub + alerts | OTel/Prometheus/Grafana/Loki/Alertmanager, all self-operated |
| LLM | Existing external LLM API, budget+privacy control | Same, cost/tenant and throttle | **Own inference** on OSS serving (vLLM/llama.cpp/other subject to licence) + genuinely OSS-compatible model; CPU/permitted GPU stack, capacity, quality and cost NOT proven |
| VPN and identity | OSS WireGuard/Keycloak as needed **or** commercial identity/monitoring | Entra SAML Client VPN directly to Staging VPC from S2; prod via IAM/SSM | Self-managed WireGuard + OSS IdP, no mandatory external Entra SaaS |
| Strength | Faster than B: buy support without building managed cloud | Fewer infrastructure responsibilities and faster pilot | No paid licences and managed-provider lock-in; predictable software freedoms |
| Weak point | Still own DBA/Rabbit/Redis HA; commercial support ≠ automatic HA | Windows/RDS/Redis/WAF/LLM may exceed budget; cloud dependency | Very high operations and AI/GPU burden; Linux PoC, licences and six-month pilot in doubt |

**Important:** B prohibits *buying managed infrastructure*, but **does not prohibit TempCompany from selling support and own services to customers**. Selling own hosted service on OSS software/unmanaged VMs does not itself make the platform dependent on third-party managed service; however, separately evaluate licensing and product rights.

## 2. Stages S0–S5 — all three alternatives

**S0 (weeks 1–2), common starting fact:** 4 existing Windows VMs, MySQL, TeamCity→Jira→RDP, client dumps/secrets; **do not** present these commercial components as implemented B. P0: leaks/backup/incident diagnosis; no AWS, SQS, Redis or AI inference cluster exists yet.

| Stage | A1: Self-hosted + paid services | A2: Hybrid AWS | B: strict OSS |
| --- | --- | --- | --- |
| **S1** W3–8 | Define Dev/QA boundaries, prepare Linux PoC/Ansible/IaC; select paid DBA/on-call/backup support, trial vendor contract/SLA | Minimal AWS Organizations, Security/Log Archive, OIDC, empty Staging account; neither Prod nor TGW mandatory | **Critical PoC** Linux/.NET + licence inventory (TeamCity/Jira/Terraform/LLM/Redis/OS); plan OSS Forgejo/OpenTofu/WireGuard, self-host inference feasibility |
| **S2** M3–4 | Staging on Linux VMs: HAProxy, MySQL Community single-node, RabbitMQ single-node, Redis single-node; paid backup/monitoring/DB consultants, contract fault tests | AWS Staging: ALB/DB subnet group 2 AZs, one Windows EC2, SQS/RDS Single-AZ/Redis single-node; stage-only Entra SAML Client VPN as needed | Staging Linux OSS: HAProxy, RabbitMQ/MySQL/Redis single-node, OSS CI/OTel; **local OSS LLM** benchmark quality/latency/GB/token/cost and full licence verification |
| **S3** M5–6 | Limited B2B pilot: 2+ app nodes, 3×RabbitMQ quorum, 3×MySQL/justified HA, Redis HA/Sentinel, independent backup; **SLA/DBA contract** confirms incident coverage | Limited B2B pilot: Prod account/2AZ EC2 ASG, RDS MySQL Multi-AZ, ElastiCache HA, SQS; on-call+WAF/cost approved | Same self-hosted OSS HA **without** paid managed providers; plus self-hosted AI inference, OSS identity/CI/WAF. **NO-GO** without HA/operator/AI+licence proof |
| **S4** M7–9 | B2C beta cohorts, paid support scales with customers; external provider quota/AI | B2C beta + tenant quotas, LLM unit economics, cloud scaling by metrics | B2C beta on OSS stack + own GPU/CPU inference; rate/quotas, support capacity, model limits |
| **S5** M10–12 | Vertical/horizontal VM scaling, separate tenant cells if justified, reassess outsourced SLA | AWS ASG/RDS/cache scaling by load; cells/DR account only as needed | Incremental self-managed SQL/queue/cache/LLM scaling; engineer-hour TCO may exceed A1/A2 |

**Operational boundaries** at each stage: S0 — DevOps+backend+sysadmins investigate; S1 — CI/identity; S2 — proven idempotency, load tests, Redis cache miss, LLM contract; S3 — on-call, backup restore, N−1/HA, security+price sign-off; S4–S5 — real B2C SLO/cost gates. No "100k users" guarantee without actual concurrency/batch/prod benchmarking.

## 3. Diagrams: what is added to the common ingestion backbone in S3

### A1: OSS runtime on VMs, commercial support/backup/edge

```mermaid
flowchart LR
  AG["Agents / users"] --> EDGE["Paid edge service (optional) / OSS HAProxy"]
  EDGE --> APP["Linux VM pool: ingest/web"]
  APP --> Q[("RabbitMQ quorum")]
  Q --> WORK["Bounded consumers"]
  WORK --> DB[("MySQL Community HA")]
  APP --> CACHE[("Redis OSS HA")]
  CACHE -.-> DB
  DB --> AI["Async AI worker"]
  AI --> LLM["External paid LLM API"]
  SUPPORT["Paid DBA/on-call/backup provider"] -.-> DB
  SUPPORT -.-> Q
```

### A2: Managed AWS in separate accounts

```mermaid
flowchart LR
  AG["Agents / users"] --> EDGE["Cloudflare or AWS WAF"]
  EDGE --> ALB["Prod account: ALB"]
  ALB --> APP["Windows EC2 ASG: 2 AZ"]
  APP --> Q[("SQS + DLQ")]
  Q --> WORK["Idempotent consumers"]
  WORK --> DB[("RDS MySQL Multi-AZ")]
  APP --> CACHE[("ElastiCache HA")]
  CACHE -.-> DB
  DB --> AI["AI jobs"]
  AI --> LLM["External paid LLM API"]
  GHA["GitHub Actions OIDC"] --> APP
  ST["Staging account: VPC/RDS/Redis/Client VPN"] -.->|"no route to prod"| APP
```

### B: pure OSS infrastructure + own LLM inference

```mermaid
flowchart LR
  AG["Agents / users"] --> HAP["OSS HAProxy + WAF"]
  HAP --> APP["Linux VM ingest/web"]
  APP --> Q[("RabbitMQ quorum")]
  Q --> WORK["Idempotent consumers"]
  WORK --> DB[("MySQL Community HA")]
  APP --> CACHE[("Redis OSS AGPLv3 HA")]
  CACHE -.-> DB
  DB --> AI["Self-hosted AI queue / worker"]
  AI --> INF["OSS model serving on VM/own GPU/CPU"]
  OPS["OSS CI, OpenTofu, Prometheus/Grafana"] -.-> APP
  OPS -.-> INF
```

**B boundary:** "fully OSS" requires OSS not only in serving runtime but also **selected models/permitted weights, drivers, infra code, plugins and commercial-use policy**. Simply downloading "open weights" is insufficient. Public TempCore source code is a separate business decision; currently PDF describes a closed boxed product.

## 4. B monetisation: OSS ≠ free for customers

**Monetisation scenario is an architect proposal, not a fact about TempCompany sales.** Company already sells boxed B2B installations, but licensing terms are not given. If "fully OSS" means platform code, not opening TempCore, such monetisation is possible as service subscription while retaining the main product licence. If **TempCore itself is open source**, publishing rights and selected OSS licence are required (considering dependencies/commercial use).

| Revenue model | What customer gets | Pricing method | Risks and B compatibility |
| --- | --- | --- | --- |
| **Paid support subscriptions** (priority #1) | Security updates, LTS/patches, priority support, MySQL/Rabbit/Redis assistance, 8×5/24×7 on-call (only with actual coverage) | Organisation/year + SLA tier, e.g. Community/free; Business 8×5; Critical custom | Sell **time/guarantees**, not OSS licence; no SLA without team |
| **Implementation & migration** | Install in customer's infrastructure, migrate old boxed product to new OSS build, zero-downtime rollout, tenant segmentation | One-off fixed project or time & materials | Contract defines responsibility boundaries and data processing |
| **Managed operation by TempCompany** | Customer buys operation of self-hosted OSS stack under managed SLA **from TempCompany** | Monthly SaaS/service fee + usage/seats | TempCompany **sells** managed service but **does not consume third-party managed services**; justify PDF prohibits consuming managed infrastructure. Do not treat B as satisfied without clarification |
| **B2C freemium / hosted on OSS** | Free basic report and paid quota-based AI plan, teams, export, history, reports | Paid per-seat/team tiers + fair-use AI quota | Expensive own inference, token model, freemium abuse risk |
| **Training / workshops / certification** | Training customer IT administrators, DR drills, performance audits | Per session / onboarding package | High proportion of labour hours, scaling limitations |
| **Integrations / professional services** | AD/SSO, HRIS, BI integrations, industry-specific customisations and data residency | Fixed-price integrations + maintenance | Do not introduce proprietary runtime as mandatory part of strict B; use OSS tools |
| **Open-core/dual licensing** | Additional closed modules/commercial licence rights | Subscription / enterprise licence | **NOT included in strict B with fully OSS software components**. Alternative business strategy only, requires changed B constraint |

**Recommended initial revenue stack:** paid B2B support tiers + one-off onboarding/migration, and B2C freemium only after actual self-hosted AI unit cost measurements. **Do not promise 24×7 to everyone at a low fixed price.**

### Example, for unit economics illustration only

If hypothetically **20%** of existing **200 B2B customers** buy a **$300/month** support contract, revenue: 200 × 20% × $300 = **$12,000/month**. This is **not a sales forecast** or profit. Pay 1st/2nd line support, DBA/SRE, on-call, runtime hardware, offsite backups, AI inference and security from this. With 40 companies and one two-hour support request/month, already **80 engineer-hours**, excluding incidents and build maintenance.

Unit economics:
- `Gross margin = contracted revenue − attributable compute/storage/egress − support/on-call labor − AI inference cost`.
- `Cost per active tenant = all B operational monthly costs / truly active tenants`.
- `SLA tier price floor >= expected support workload + on-call reserve + infrastructure usage + failure risk margin` (in local selected currency and contract policy).
- `AI cost/user = reports/user × avg CPU/GPU sec/report × machine cost/sec + power+storage + retries`.

**Caution:** fully OSS does not guarantee legal ability to rename and sell third-party projects under own brand; trademark and OSS licence compliance required. Free Community builds and paid support tiers must not mislead users: licensed OSS source code retains licensee rights.

## 5. TCO A1 / A2 / B (figures are scenario-only)

| Option | Main monthly items | Figure status |
| --- | --- | --- |
| **A1** | VM+storage+offsite backups, paid external on-call/DBA, commercial WAF/monitoring, external LLM, security | No hoster/provider quote; use OSS VM TCO scenario as **baseline and add contracted services**, no double counting paid hours |
| **A2** | AWS EC2 Windows+RDS+SQS+ElastiCache+ALB/WAF+CloudWatch/GuardDuty+VPN (if required)+LLM | Illustrative S3 estimate ≈$3,932/month with contingency **before** full WAF/security/LLM; AWS Calculator required |
| **B** | OSS VM/storage/network, self-managed offsite backups, OSS CI/security/observability, 24×7 duty/DBA/AI inference CPU/GPU | Old OSS VM TCO range **$2,840–12,060/month excludes self-hosted AI inference** and cannot be considered confirmed budget fit |

## 6. No-go decisions and priorities

- **S0/S1:** B **BLOCKED** until TempCore Windows Service passes Linux/.NET PoC, entire CI/security/IaC stack passes OSS licensing audit and self-hosted inference is available. No promise that OSS is simply a replacement for AWS.
- **S2:** compare three stage profiles (A1/B on VMs, A2 AWS) with same batch/RPS/retention. Verify idempotent ACK, SQL saturation, Redis fail and AI report latency/accuracy.
- **S3:** pilot may launch **only with the actually selected and verified option**. A1 paid support contract does not replace DR and HA; A2 managed services do not fix DB connection storms; B needs staffed on-call and self-operated AI inference.
- **S4/S5:** monetisation/scale: B2C freemium, support and paid integrations only after unit economics and tenant/PII/OSS trademark review; separately show OSS value to customer — transparency, portability and support.

## 7. Source and licence verification

- [OpenTofu](https://opentofu.org/faq/) — OSS alternative to modern source-available Terraform, [Terragrunt](https://github.com/gruntwork-io/terragrunt/blob/main/LICENSE.txt) — MIT.
- [Redis 8 licensing](https://redis.io/legal/licenses/) — **AGPLv3 is one available Redis 8 option**, do not classify all source-available licences as OSS.
- [vLLM](https://github.com/vllm-project/vllm/blob/main/LICENSE), [Ollama](https://github.com/ollama/ollama/blob/main/LICENSE) — examples of OSS inference runtime, but **model licence and hardware/software stack verified separately**.
- [OSI Open Source AI Definition](https://opensource.org/ai/open-source-ai-definition) — downloadable weights do not necessarily make an AI model open source.
- [AWS Pricing Calculator](https://aws.amazon.com/aws-cost-management/aws-pricing-calculator/) — confirm A2 baseline budget by region, licences, EC2/Redis, LLM separately.

**Implementation documents:** [Stage architecture](11-stage-aware-architecture.md), [Full system design](00-full-system-design.md), [Incident IR-001](01-incident-remediation.md), [FinOps](../finops/2026-12-cost-model.md), [Roadmap](../roadmap/00-year-plan.md).
