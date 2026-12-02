# FinOps: A1 paid self-hosted, A2 paid Hybrid AWS and B strict OSS — stage-by-stage economics

> **The key point first.** The pilot cost is a scenario model, not an AWS bill. This document separates infrastructure costs, support, data and LLM API costs.
>
> **Language:** English · [Russian edition](../../../RU/docs/finops/2026-12-cost-model.md) · [Acronyms](../ABBREVIATIONS.md). All original decisions, calculations and unapproved assumptions below are preserved.

**Status:** preliminary engineering estimate using **illustrative rates**, not a public AWS quote. **Model region:** eu-central-1 (Frankfurt). **Scope:** initial hosted B2B pilot; NOT guaranteed capacity for 100,000 concurrent users. **Related architecture:** [self-hosted and hybrid](../architecture/03-variants-selfhosted-hybrid.md), [AWS accounts/IaC](../architecture/04-aws-accounts-and-terraform.md).

> **Key principle of transparency:** the prices below are **not verified AWS rate-card prices for specific instance types in the selected region**, but illustrative rates for order-of-magnitude modelling. Replace them with a quote from [AWS Pricing Calculator](https://calculator.aws/) / AWS Price List (region, classes, OS, I/O, data transfer, logging) before deciding. Taxes/VAT, actual LLM cost and employee compensation are not included in the AWS total.

## 0. Stage FinOps — the cost of **different** S0–S5 architectures

**Original PDF terminology:** **A** = paid services (**A1 self-hosted OSS runtime with paid support/backup/edge/LLM**, **A2 Hybrid AWS managed**), **B** = fully OSS without paid licences/managed services (own LLM inference). The historical AWS tables below refer to **A2**. [Comparison, diagrams and support revenue for B](../architecture/13-paid-options-and-oss-economics.md).

**After the architecture review:** [ARCH-STAGES](../architecture/11-stage-aware-architecture.md) is the single source of truth for stage composition. **Do not present the full pilot bill as S0/S1/S2 expenses**, and do not assume the entire S3 footprint must run from week one. All amounts below are **illustrative model assumptions**, not AWS Price List/Calculator quotes; Windows licences, NAT, WAF, LLM and security may materially change the estimate.

| Months / stage | Actual AWS footprint | Illustrative AWS cost per month | Exclusions |
| --- | --- | ---: | --- |
| **S0 (W1–2)** | **No AWS workload**, only existing on-prem Windows VMs | **$0 new AWS compute** | Existing VMs, DBA/DevOps hours, off-host backups, security |
| **S1 (W3–8)** | Management/Security/LogArchive + empty Staging, CI trust / state | **Not estimated:** CloudTrail/S3 events/Config/GuardDuty usage; no ALB/RDS/VPN/TGW | Bill depends on enabled security plans, CI scanning and event count |
| **S2 (M3–4)** | Staging Windows EC2 + RDS Single-AZ + single-node Redis + ALB/NAT + SQS/logs + optional Client VPN; core security/shared | **≈$835.85** base or **≈$1,044.81** with 25% contingency, including Client VPN | Actual AWS prices, stage DAST/load bursts, storage/egress, additional security charges |
| **S3 (M5–6)** | Everything in S2 + Prod 2AZ Windows/RDS Multi-AZ/Redis HA/SQS/ALB, shared security/logging; **without optional TGW/Site-to-Site** | **≈$3,145.45** base or **≈$3,931.81** with 25% contingency | Actual Cloudflare/AWS WAF rates, new GuardDuty/Security Hub features, LLM, EBS/snapshot and uncertain transfer |
| **S4 (M7–9)** | S3 + B2C cohorts/quotas/AI workload | **NO reliable amount**, calculate separately using actual DAU/concurrency/report tokens | B2C network/DB/retention, payment provider, LLM API |
| **S5 (M10–12)** | S4 + measured scale-out, cells/DR/TGW only if justified | **NO reliable amount**, requires new capacity and finance model | Any sharding / cross-region / new accounts/operators |

**Historical S3 all-options arithmetic:** the **$3,278.85** base included $133.40 TGW+Site-to-Site network and $81 Client VPN. If the **optional** TGW+Site-to-Site line is removed, the model becomes $3,278.85 − $133.40 = **$3,145.45**, or **$3,931.81** with 25% contingency. This is not a new quote, but a *what-if* at the same assumed rates. If Client VPN is not needed at all, subtract only its actually confirmed cost; **do not** invent savings.

**Illustrative S2 total:** stage EC2 $189.80 + RDS/storage $174.60 + ALB/NAT $72.05 + SQS/logs $40 + Redis $58.40 + Client VPN $81 + shared security/tooling $150 + misc $70 = **$835.85**. The S1 baseline is not added to S2 again: these are monthly costs for the respective stage. If Client VPN is unnecessary before S3, the model is cheaper, but access/permissions need reconsideration.

**Operations cost:** the strict OSS-only alternative S0–S5 separately pays for VMs, offsite backups and operation of RabbitMQ/MySQL/Redis/HAProxy. The current **$2,840–12,060/month** range applies to *S3 self-hosted production TCO*, not S0/S1. S0 is already-paid legacy maintenance plus urgent remediation work.

**Budget gate:** the previously quoted $4,099/month is the **historical all-options pilot**, not the mandatory S3 footprint. The new calculation without TGW (~$3,932 with contingency) **still excludes WAF/security/LLM** and may substantially exceed the several-thousand-dollar budget. Before opening internet-facing production, require (1) stage capacity measurements, (2) selected Cloudflare or AWS WAF tariff, (3) separate LLM token cost forecast, (4) AWS Pricing Calculator workbook, (5) product-owner decision on budget/scope. Do not silently remove HA/security if the budget limit is exceeded.

## 0.1. Comparable S3 economics — one pilot cohort

Compare **the same** B2B pilot scope: N active employees, identical concurrency/batch distribution, events/day, retention, R successfully generated reports/month, the same minimum AI quality criteria, RPO/RTO, support hours and two environments (staging + production). N and R are not specified; the 200 boxed customers are not automatically the hosted cohort. N=100, R=2,200 (one report per employee × 22 working days) is permissible to demonstrate the formula, not a forecast. Show common legacy Dev/QA/Demo costs as an identical separate line in all variants; do not exclude them on one side. Show taxes, one-off migrations and infrastructure contingency separately.

| Cost, USD/month | A2 — AWS managed | B — OSS self-operated |
| --- | --- | --- |
| Direct bill for resources, storage, traffic and contractors before AI | 3,145.45 — staging+prod, incomplete model; plus undercounted WAF/security/EBS/transfer and paid support if chosen | 1,040–3,060 — 840–2,160 VMs + 200–900 disks/traffic/offsite; previous VM estimate **does not demonstrate staging coverage**: add stage/shared/OSS CI if uncovered |
| Team hours / labour | H_A2 hours × common rate c: app SRE, SQL, releases, DR, security and on-call; **unmeasured, not zero** | 40–100 additional hours × $45–90/h = 1,800–9,000; verify actual coverage and staging, do not double count staff hours |
| AI for the same R reports | R × a × (t_in × p_in + t_out × p_out)/1,000,000 if rates per million tokens; a = average number of attempts; plus transfer | R × a × h machine hours per report × p_machine/hour + idle provisioning/energy/storage if not included; measure equal quality and deadline, do not count only active seconds on a dedicated server |
| Common legacy baseline | C_legacy (identical) | C_legacy (identical) |
| Incomplete subtotal before AI/unaccounted items | 3,145.45 + H_A2 × c | 2,840–12,060 (direct + labour); plus uncovered staging/shared |
| Full comparable TCO | Undetermined | Undetermined |

**A1 — fallback paid path:** same scope and VM baseline, plus actual paid DBA/backup/edge/LLM quote, minus only demonstrated substitution of internal hours; do not use B TCO as A1's price. Details §6.1.

**Budget sensitivity:** 3,145.45 × 1.25 = 3,931.81; a hypothetical 4,000 cap leaves **68.19 USD** even before undercounted items. At the same 25% contingency, only $54.55 of new base expenditure is available. If the cap includes labour and AI, include them in the same calculation; if it is infrastructure cash only, show a separate full TCO and separate limits, do not mix them. B has not demonstrated budget compliance before AI either. Before S3 choose N/R and quotas using measurements, obtain quotes and approval. Do not promise unit cost or silently cut security/HA. B revenue from the [separate business model](../architecture/13-paid-options-and-oss-economics.md) **is not deducted** from pilot costs.

## 1. Figures from the customer and our assumptions

- **From the exercise:** 200 on-prem customers / ~8,000 users, target hosted/B2C growth to 100,000 users, 1 million events/hour at peak, batch approximately every 30 seconds, current MySQL ~300 GB, budget several thousand dollars/month.
- **Illustrative assumptions only:** 730 hours/month, 22 working days, 8 hours of active sending; 1 KiB/raw event; ~400 GB hot pilot DB and 500 GB S3 archive. These figures are **not approved**, and retention policy is unknown.
- **A2 pilot architecture:** Prod 2 Windows ingress + 2 Windows web in 2 AZs, 2 Linux consumers, scheduled Spot AI workers, RDS Multi-AZ and **ElastiCache Redis OSS primary+replica**; Staging 1 Windows EC2 + RDS Single-AZ + **separate single-node Redis**; Staging account gets **Client VPN with Microsoft Entra SAML directly in stage VPC**, TGW/Site-to-Site and separate Network account only after cost/route review, Tooling/Security/LogArchive; Dev/QA stay on-prem. AWS cloud deployment uses **GitHub Actions OIDC**, not TeamCity.
- **External LLM** provisionally outside infrastructure limit; if interpreted differently, AI quotas/economics are needed before choosing architecture.

### Why storage volume is critical

At **1 million events/h for 8 hours**, **1 KiB/event**:

- 8 million events/day ≈ **7.6 GiB/day** without indexes and replication;
- 90 such working days ≈ **687 GiB raw events**, excluding existing 300 GB and indexes;
- more than 14 days of MySQL retention can quickly invalidate the assumed "400 GB prod RDS".

**Financial consequence:** measure p95 payload, compression, hot-data queries, retention and S3 retrieval costs. Archiving cannot be achieved solely through an S3 lifecycle policy without an application capable of reading the archive and performing GDPR/tenant deletion.

## 2. Historical A2 model — Hybrid AWS *with all network options* (illustrative USD, 730 hours)

**Do not use as S3 default:** includes TGW + Site-to-Site, which the new staged architecture does not require. Recalculated example without these options in **§0**; S0/S1/S2 have separate limits.

| Item | Formula / model rate | USD/month |
| --- | --- | ---: |
| Prod Windows EC2 (4 instances) | 4 × 730h × **$0.26/h** | **759.20** |
| Prod Linux consumers (On-Demand baseline) | 2 × 730 × **$0.11/h** | 160.60 |
| Prod AI jobs (Spot, 2 workers × 5h × 22 days) | 220 instance-hours × **$0.045/h** | 9.90 |
| Prod RDS MySQL Multi-AZ compute | 730 × **$0.80/h** (whole HA deployment rate) | **584.00** |
| Prod RDS storage + extra backup | 400 GB × $0.24 + 100 GB × $0.12 | 108.00 |
| S3 archive | 500 GB × $0.025 (without requests/replication) | 12.50 |
| Prod ALB + LCU | 730 × $0.03 + model LCU $45 | 66.90 |
| Prod SQS Standard + DLQ | 20 million billable requests × $0.50/million | 10.00 |
| Prod NAT (2 AZ) + processed GB | 2 × 730 × $0.055 + 300 GB × $0.055 | 96.80 |
| Prod internet egress | 300 GB × $0.095 | 28.50 |
| Prod CloudWatch metrics / logs / alarms | Planning allowance, highly dependent on logs | 180.00 |
| Prod Secrets / KMS | Planning allowance | 45.00 |
| Prod Redis OSS / ElastiCache 2 nodes, Multi-AZ | **2 × 730h × $0.17/h** (illustration) | **248.20** |
| Staging Windows EC2 | 1 × 730 × $0.26 | 189.80 |
| Staging RDS Single-AZ + storage | 730 × $0.22 + 100 GB × $0.14 | 174.60 |
| Staging ALB + NAT | $31.90 + $40.15 | 72.05 |
| Staging SQS + logs | Planning allowance | 40.00 |
| Staging ElastiCache Redis OSS single-node | **730h × $0.08/h** (illustration) | **58.40** |
| Network TGW + Site-to-Site IPsec (optional) | 2 attachments × 730 × $0.06 + 100 GB × $0.02 + 730 × $0.06 | 133.40 |
| AWS Client VPN + Entra SAML | 1 association × 730h × **$0.10/h** + 160 client-connection-hours × **$0.05/h** (illustration) | **81.00** |
| Tooling, Security, Log Archive | Assumed shared budget | 150.00 |
| DNS / IPv4 / state buckets / miscellaneous | Assumed allowance for listed smaller services | 70.00 |
| **Base forecast** | Sum of all items | **3,278.85** |
| **Risk contingency 25%** | $3,278.85 × 25% | **819.71** |
| **Pilot planning ceiling** | Base + contingency | **≈4,099 USD/month** |

**Recalculation check:** original model $2,891.25 + $248.20 (prod Redis) + $58.40 (stage Redis) + $81.00 (Client VPN + connection-hours) = **$3,278.85**. 25% contingency = $819.7125, total **$4,098.5625 ≈ $4,099**. All unit rates are illustrative, not AWS Pricing Calculator.

**Do not treat as confirmed AWS prices:** verify Windows EC2 price for chosen instance family/region; RDS Single-AZ/Multi-AZ class, disk size, gp3/IOPS and PITR; real NAT/TGW fee and data transfer. Separately clarify ALB LCU, private IPv4, EC2 EBS, SSL/WAF, AWS Backup, data processing and additional security finding fees. If a component is not yet included, it may consume the contingency.

**SQS request volume** does not follow from events/hour: if the agent sends 100 events in a batch, there may be one message per batch; if each event is a separate message, request volume is orders of magnitude higher, plus retention and payload constraints. The 20 million figure is only illustrative.

## 2.1. Audit of missing items: security, edge and B2C

**Arithmetic recalculation:** three items (prod Redis, staging Redis, Client VPN) were added to the previous 19. Base **3,278.85 USD**, 25% contingency **819.71 USD**, total **4,098.56 USD**. This is arithmetically correct. But a correct sum ≠ confirmed AWS cost.

**Not explicitly included or insufficiently specified:** Cloudflare subscription / AWS WAF Web ACL, managed rules/rate requests and WAF logging; GuardDuty per-account usage and protection plans, Security Hub CSPM/Inspector/Config rules; centralised CloudTrail/S3 data events; Windows EC2 EBS root volumes and snapshots; ALB/IPv4 usage, VPC endpoints, KMS/API requests; NAT/TGW load during synchronisation, LLM egress and traffic ingress/egress; additional tracing/metrics logging, subscriptions/security subscriptions; LLM token cost and on-call pay. Some items may partly fall under contingency/shared security line, but **coverage is unproven** — allocate them to specific items without double counting.

**Sensitivity scenario, NOT a Cloudflare/AWS tariff:**

| Unconfirmed addition to $3,278.85 base | Without contingency | With 25% contingency |
| --- | ---: | ---: |
| 0 (after Redis + Client VPN) | $3,278.85 | $4,098.56 |
| +$200/month (assumed security+edge) | $3,478.85 | **$4,348.56** |
| +$500/month (assumed security+edge) | $3,778.85 | **$4,723.56** |

These amounts are **not market prices** for these services. Additional costs alone may push the project beyond the psychological ceiling of several thousand dollars/month. Before the first public endpoint, make a pricing decision: Cloudflare WAF **or** AWS WAF, chosen tier/rules; enabled GuardDuty plans, logging, egress, Windows EBS and one actual AWS Pricing Calculator workbook. See [SEC-001](../architecture/06-security-devsecops.md).

**Scaling to 100,000 active users:** no linear $/user formula without concurrent ratio, batch size, bytes/event, hot retention, LLM reports/user and SQL profile. Separately estimate B2C cost per active user and 100k registered vs concurrent; see [CAP-001](../architecture/00-capacity-and-system-design-checklist.md).

**FinOps gate:** recalculate the table after each architecture and WAF/GuardDuty profile change. Production ramp is prohibited if forecast exceeds approved cap without changed business requirements/budget.

## 3. Scenarios: savings and budget-overrun risk

| Scenario | Approx. USD/month | What changes |
| --- | ---: | --- |
| Pilot base | 3,279 | Table figures, before contingency |
| Pilot with 25% risk contingency | 4,099 | Initial planning envelope |
| Staging on for 10h × 22 days (instead of 730h) | ≈3,034 before contingency | **~245** savings on Windows EC2 + RDS compute only if QA allows; fixed storage/NAT/ALB remain |
| Growth: +4 Windows EC2, RDS increase from $0.80→$1.40/h, +600 GB RDS, +1 TB egress and +$200 logs | ≈4,915 before contingency | B2C scaling can easily exceed the several-thousand-dollar budget |

**Interpretation:** not a stress test for 100,000 users. 4 Windows instances and 400GB RDS are not supported by load tests; if all 100,000 agents synchronise, **100,000 / 30 ≈ 3,333 HTTP RPS**, independent of event count. Capacity planning, SQL, retention and quotas will be required.

## 4. Spot — where justified and where not

AWS Spot provides interruptible capacity (approximately **2 minutes** of warning; interruptions possible). It suits **only retry-safe, stateless/interruptible workloads** with external durable state and retry guarantees. [AWS Spot best practices](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-best-practices.html).

**Yes:**
- evening AI report generation if job is queued, checkpoint/idempotency protected, LLM expenses not duplicated on retry;
- supplementary consumers above a minimum during peak hours, with stable On-Demand baseline and interruption handling;
- temporary CI runners/load-test VMs only if the result can be rebuilt.

**No:**
- MySQL/RDS, RabbitMQ quorum, Site-to-Site VPN/TGW;
- **all** ingress capacity; mandatory web/ingestion minimum must work even when Spot is unavailable;
- Windows TempCore until graceful shutdown, state-free processing and correct restart are proven.

**Percentage fact:** Spot discount "up to 90%" is AWS's upper bound, not a promise of 90% savings. In this pilot AI jobs use 220 instance-hours: at assumed On-Demand $0.11/h, **$24.20**; at assumed Spot $0.045/h, **$9.90**, savings only **$14.30/month**. Therefore the FinOps priority is **not Spot for its own sake**, but RDS sizing, retention, Windows baseline, NAT, idle staging, logging and LLM token cost.

## 5. Practical optimisations in order of value

1. **Fix burst/DB contention:** cheaper than constantly buying a larger SQL instance; queue does not replace SQL optimisation. Target: p95 latency, commits/s, DB connections and cost per million events.
2. **Hot/cold retention:** determine history access and personal-data deletion policy; aggregates stay in RDS, archive only with justified need and read/replay code. Verify restore costs.
3. **Reduce Windows footprint:** PoC Linux compatibility of .NET Worker. If portable, Linux EC2/containers may be cheaper than Windows, without requiring EKS.
4. **Stage schedules:** switch off only resources genuinely unnecessary overnight, without breaking nightly integration tests; remember maximum RDS stop limits and persistent resource costs.
5. **NAT / VPC endpoints:** add S3 gateway endpoint (no hourly charge), compare interface endpoints with NAT when AWS API traffic is sufficient. Monitor cross-AZ traffic and TGW costs.
6. **Logs:** store structured metrics rather than full event payloads; short retention for verbose logs, separate protected audit stream. Do not save at the expense of investigation or security obligations.
7. **EC2 commitments:** Savings Plans/RI for genuinely stable On-Demand baseline only after weeks of measurement; Spot for flexible supplementary capacity.
8. **LLM FinOps:** cost = reports × average input/output tokens × model rates + retries. Cache permitted aggregates, reduce prompt/data, limit calls per tenant, budget separately and compare plan economics.

## 6. B — Strict OSS VM: estimated TCO excluding own LLM (not an AWS bill)

| Item | Assumption | USD/month |
| --- | --- | ---: |
| 14–18 VMs / separate failure domains | $60–120 per VM/month (not confirmed by hoster); including Redis OSS HA primary/replica/Sentinel | **840–2,160** |
| External backups, disks, traffic, offsite | Planning range | **200–900** |
| Additional operations | 40–100 engineer-hours × $45–90/h | **1,800–9,000** |
| **Very rough TCO** | Sum of ranges | **2,840–12,060** |

VM count depends on physical isolation: 2×HAProxy, 2×ingest, 2×web, 3×RabbitMQ, 3×MySQL, Redis OSS HA (primary/replica + 3 Sentinel voters on independent nodes), monitoring/backup/CI. If some Sentinel and observability components share existing VMs, prove failure-domain and RAM budget; co-location can increase blast radius. Most expensive hidden component: MySQL/RabbitMQ failover support, security, on-call and restore tests. Existing employee time also has opportunity cost; additional hours and existing salary must not be double counted.

**B constraint (Strict OSS):** to satisfy the exercise's no-paid-licences requirement, confirm hosting/virtualisation licensing and port Windows Service to Linux or acknowledge the option is infeasible.

## 6.1. A1: paid self-hosted OSS — additional commercial operations

**A1** uses a VM+MySQL+RabbitMQ+Redis+HAProxy set similar to B but **buys** paid support/managed offsite backup, external LLM API and, if needed, commercial edge/security service. **Do not** compare it using the old OSS VM estimate without adding these costs.

| A1 item | Calculation method | Verify before S3 |
| --- | --- | --- |
| VM/runtime + offsite backups | Baseline from illustrative VM model §6 (no labour double counting) | Actual price and independent failure domain |
| Contracted DBA/on-call | SLA fee or hourly retainer + incident charges | Who responds at night, restore/failover, penalties and exclusions |
| Paid backup/edge/monitoring | Tariff + data + requests + retention | PII/DPA, SLO, access to logs and restore cost |
| External LLM | input/output tokens × reports + retries + data egress | Tenant quotas, provider rate limits, privacy |
| **A1 total** | VM+storage+external SLAs+LLM+operations hours, **no double counting** | **Not estimated:** need quotes, do not invent prices |

**Stage A1:** S0 baseline legacy VM/P0 → S1 contracts/Linux PoC → S2 own staging → S3 own-VM HA+external SLA → S4/5 B2C based on actual requests. Compare contracted SLA scope with own engineer-hours and verify zero-loss/DR, not treat external support as reliability guarantee.

## 6.2. B: honest cost of strict OSS + monetisation model

**B does not use** paid external LLM API, commercial managed DB/queue/cache/CI or BUSL Terraform. It needs **own OSS serving and a permissible OSS AI model** — CPU/GPU servers/drivers/electricity/report quotas may become the **largest cost component**. Therefore §6's **$2,840–$12,060/month range excludes self-hosted inference**, and "B fits several thousand" cannot be claimed without PoC.

| B stage | TCO components | Monetary estimate |
| --- | --- | --- |
| S0 (W1–2) | Existing Windows VMs; **not OSS stack yet**. Temporary migration/security | Depends on current hoster and team |
| S1 (W3–8) | Linux/.NET portability, OSS licence audit, OpenTofu/CI, self-hosted LLM feasibility | Additional engineering hours, not estimated |
| S2 (M3–4) | Stage Linux VMs, MySQL/Rabbit/Redis, local OSS inference quality/load tests | VM+CPU/GPU+staff, not estimated |
| S3 (M5–6) | Own HA VM infrastructure, 24×7 coverage and independent backups, OSS LLM pool | §6 VM TCO + **own AI compute and staffing beyond old model**, quote required |
| S4/S5 | Freemium/support/integrations and compute growth | Cost per report/tenant, no linear assumptions |

**B monetisation is neither prohibited nor a profit guarantee:** paid support contracts 8×5 / 24×7, implementation and migration, training, reliability audits, integrations, B2C freemium subscription on own OSS servers. This is **TempCompany service revenue**, not a paid software licence. Illustrative scenario from architecture: **200×20%×$300 = $12,000/month revenue**, **not profit**; deduct staff/LLM/VM/insurance risks. [Revenue models and unit economics table](../architecture/13-paid-options-and-oss-economics.md#4-b-monetisation-oss--free-for-customers).

**Verify B before pilot:** ensure *all consumed* components are OSS, Windows service is portable, LLM drivers and weights properly licensed and report quality acceptable. If external LLM remains, **this is A1 or A2, not strict B**. If company also intends to open TempCore source, separate legal/product strategy is needed.

## 7. Financial operations (FinOps cadence)

- **Account organisation:** consolidated billing in management account, separate allocation for network / security / tooling / staging / prod, mandatory tags environment, service, owner, tenant-class (no personal data).
- **Daily:** AWS Cost Anomaly Detection + budget alerts at 50/80/100% and forecast; LLM cost per tenant/day separately, alert on unusual token volume.
- **Weekly:** adjust idle staging, log volume, NAT GB, SQS requests, RDS storage growth, rightsizing by CloudWatch metrics.
- **Monthly:** actual vs estimate, p95 load, cost per million accepted events, cost per active tenant, backup bill, egress and LLM. Check SLO/error budget **before** optimising.
- **Before mass B2C:** measured RPS/events/s/batch, storage lifecycle, performance under failure, API and LLM quotas, new estimate and separate expansion approval.

**Critical principle:** do not call infrastructure cheaper because LLM API, production on-call, backups or information security have been excluded.

## 8. Model changes of 1 December 2026

Adding Redis does not guarantee lower MySQL cost: if hit ratio is low, Redis cost is pure overhead. Do not use Spot for stateful Redis or sole ingestion source. AWS Client VPN SAML authorisation through Microsoft Entra ID does not remove hourly endpoint and connected-user charges; some topologies have more target associations and higher TGW charges than the illustrative one association and 160 user-hours. Verify cost and security before budget approval. **The new pilot estimate with contingency exceeds $4,000/month** — an honest budget warning, not a reason to silently remove Multi-AZ.

## 9. Primary pricing sources for regional re-verification

- [AWS Pricing Calculator](https://calculator.aws/) — mandatory new estimate with instance classes.
- [EC2 pricing](https://aws.amazon.com/ec2/pricing/on-demand/) and [Spot](https://aws.amazon.com/ec2/spot/pricing/).
- [RDS for MySQL](https://aws.amazon.com/rds/mysql/pricing/), [RDS Multi-AZ concepts](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_Concepts.MultiAZSingleStandby.html).
- [SQS](https://aws.amazon.com/sqs/pricing/), [ALB](https://aws.amazon.com/elasticloadbalancing/pricing/), [VPC/NAT](https://aws.amazon.com/vpc/pricing/), [VPN](https://aws.amazon.com/vpn/pricing/).
- [Well-Architected cost optimization](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html).

**Conclusion for the interview:** Hybrid AWS is a more reasonable starting point with limited operations capacity, but **≈$3.93k/month with contingency in the illustrative model without TGW/Site-to-Site (instead of historical $4.1k)** is only an assumed pilot example; full B2C cost requires actual load tests and Pricing Calculator. Self-hosted OSS does not become free because there are no licence fees.

**Technical details:** [Redis](../architecture/10-redis-role-and-failure.md), [Client VPN with Entra](../architecture/08-identity-and-vpn.md), [GitHub Actions OIDC](../architecture/09-github-actions-and-db-migrations.md).

## 10. Separate cost of Client Diagnostics and GenAI Observability

[OBS-CLIENT-001](../architecture/12-client-and-ai-observability.md) adds a new optional **for the business data path**, but useful diagnostic stream, not previously included in the pilot estimate as a separate load source.

**Stress example (NOT forecast):** 100,000 simultaneously online desktop agents × separate diagnostics every 300 seconds → **≈333 req/s**; in 8 hours **9,600,000 diagnostic requests**. At additional **1 KiB** payload, **≈9.16 GiB/8h without TLS/HTTP/logs**. Costs may be higher due to log storage, metrics, traces, CloudWatch/Collector and WAF/ALB charges. 100k active ≠ 100k concurrent.

**Financial strategy by stage:**
- S0: inventory existing logs **without new AWS line item**; S1: PoC/schema without prod runtime.
- S2: staging synthetic cost measurement — diagnostics API/Collector, trace volume, log ingestion separately.
- S3: B2B pilot — low-volume sampling/allowlist/retention, separate per-tenant/day budget; a new potential item **outside previous baseline estimate**.
- S4/S5: cohort sampling, dynamic disable and log-retention caps, cost per 1k agent-days, block overloaded or high-cardinality metrics.

**Do not naively enable 100% client traces**, otherwise operating expenses may exceed diagnostic benefit. No separate heartbeat if sync already provides the necessary health signal. **Do not claim that the previous $2,891 / $3,614 pilot estimates include the new client telemetry pipeline.** Calculate with Pricing Calculator and actual samples, without inventing a price per span.
