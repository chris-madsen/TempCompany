# FinOps: A1 paid self-hosted, A2 paid Hybrid AWS and B strict OSS — stage-by-stage economics

> English working edition of [the Russian source](../../../RU/docs/finops/2026-12-cost-model.md). The pilot cost is a scenario model, not an AWS bill. Infrastructure, support, data and LLM costs are separate. Figures, uncertainty and decision gates are preserved; the Russian original remains the detailed reference.
>
> [English overview](../../README.md) · [Acronyms](../ABBREVIATIONS.md)

**Status:** preliminary estimate using illustrative rates, not a public AWS quote. **Region:** eu-central-1 (Frankfurt). **Scope:** initial hosted B2B pilot, not guaranteed capacity for 100,000 concurrent users. Validate region, instance classes, OS, I/O, transfer and logging using [AWS Pricing Calculator](https://calculator.aws/) or AWS Price List. Taxes/VAT, actual LLM consumption and staff labour are not included in the AWS subtotal.

## 0. Costs by deployment stage

A = paid services: A1 self-hosted OSS with paid support/backup/edge/LLM; A2 Hybrid AWS managed. B = strict OSS, no paid licences or managed services, including self-hosted inference. [Stage architecture (Russian source)](../../../RU/docs/architecture/11-stage-aware-architecture.md) is authoritative for stage composition.

| Stage | A2 AWS footprint | Illustrative monthly AWS cost | Exclusions / uncertainty |
| --- | --- | ---: | --- |
| S0 (W1–2) | Existing Windows VMs only | $0 new AWS compute | Existing VM, staff, off-host backups and security |
| S1 (W3–8) | Management/Security/Log Archive, empty staging, CI trust/state | Not estimated | CloudTrail/S3 events, Config, GuardDuty, scanning; no ALB/RDS/VPN/TGW |
| S2 (M3–4) | Windows EC2, Single-AZ RDS, single-node Redis, ALB/NAT, SQS/logs, optional Client VPN and shared security | $835.85 base / $1,044.81 with 25% contingency, including VPN | Actual rates, DAST/load bursts, storage/egress/security |
| S3 (M5–6) | S2 plus production 2-AZ Windows, RDS Multi-AZ, Redis HA, SQS/ALB; no optional TGW/site-to-site | $3,145.45 base / $3,931.81 with contingency | WAF, some security plans, LLM, EBS/snapshots and transfer |
| S4 (M7–9) | B2C cohorts, quotas and AI workloads | Not reliably estimated | DAU/concurrency, network, retention, payments and LLM |
| S5 (M10–12) | Measured scaling; cells/DR/TGW only if justified | Not reliably estimated | New capacity and cost model required |

Historical all-options S3: $3,278.85 − $133.40 optional TGW/site-to-site = $3,145.45; × 1.25 = $3,931.81. Staging Client VPN ($81) remains in this scenario. Do not invent further savings.

S2: EC2 $189.80 + RDS/storage $174.60 + ALB/NAT $72.05 + SQS/logs $40 + Redis $58.40 + VPN $81 + shared security/tooling $150 + miscellaneous $70 = $835.85. S1 baseline is not added again. Strict B's $2,840–12,060 range is S3 TCO before inference, not S0/S1 cost.

**Budget gate:** capacity measurement, WAF tariff, separate LLM forecast, AWS calculator workbook and product-owner approval before opening internet-facing production. Do not silently remove HA/security to meet a budget.

## 0.1. Compare the same S3 cohort

Use the same N active employees, concurrency/batch distribution, events/day, retention, R successful reports/month, quality, RPO/RTO, support hours and staging + production. N and R are unknown. Example only: N=100 and R=2,200 (one report per employee per working day, 22 days). Existing 200 boxed customers are not automatically the hosted cohort.

| Monthly cost | A2 | B |
| --- | --- | --- |
| Direct before AI | $3,145.45, incomplete staging + prod model | $1,040–3,060 ($840–2,160 VMs + $200–900 disks/traffic/offsite); verify staging/shared/CI coverage |
| Labour | H_A2 × common hourly rate c; unknown, not zero | 40–100 extra hours × $45–90 = $1,800–9,000; verify coverage, avoid double counting |
| AI | R × a × (t_in × p_in + t_out × p_out)/1,000,000 if rates per million tokens, plus transfer | R × a × machine-hours/report × hourly machine rate + idle provisioning/energy/storage if not included |
| Common legacy | C_legacy | C_legacy |
| Incomplete subtotal before AI and missing items | $3,145.45 + H_A2 × c | $2,840–12,060 + uncovered staging/shared |
| Comparable full TCO | Unknown | Unknown |

a = average attempts. Compare equal AI quality and deadlines. A1 needs actual paid support/backup/edge/LLM quotes minus only demonstrated substitution of internal hours; see §6.1.

At a hypothetical $4,000 cap, $3,931.81 leaves $68.19, or $54.55 additional base costs at the same contingency. Separate infrastructure cash from full TCO, labour and AI; include taxes and one-off migration separately. B has not demonstrated budget compliance either. Set cohort size and report quotas from measurements. Do not deduct speculative support revenue from pilot costs.

## 1. Inputs and assumptions

- Exercise: 200 on-prem customers, ~8,000 users, target 100,000 active users, 1 million events in a peak hour, batches every ~30 seconds, current MySQL ~300 GB, budget several thousand dollars/month.
- Illustrative only: 730 hours/month, 22 working days, 8 sending hours/day, 1 KiB/raw event, 400 GB hot pilot DB and 500 GB S3 archive. Retention is unknown.
- A2 pilot: 2 Windows ingress + 2 Windows web across 2 AZs, 2 Linux consumers, scheduled Spot AI workers, RDS Multi-AZ, ElastiCache Redis OSS primary/replica. Stage: 1 Windows EC2, Single-AZ RDS and separate single-node Redis. Optional stage VPN with Entra SAML; TGW/site-to-site only after cost/route review. Dev/QA stay on-prem; GitHub Actions OIDC deploys AWS.
- External LLM provisionally outside infrastructure-only cap; confirm the interpretation.

At 1 million events/hour for eight hours and 1 KiB/event: 8 million/day ≈ 7.6 GiB/day; 90 such working days ≈ 687 GiB raw, before indexes, replication and existing data. The 400 GB estimate can quickly fail. Measure payload, compression, hot queries, retention, S3 retrieval and GDPR/tenant deletion; archiving requires application read/replay capability.

## 2. Historical all-options A2 model (illustrative USD, 730 hours)

This is not the S3 default: it includes optional TGW/site-to-site.

| Item | Assumed calculation | USD/month |
| --- | --- | ---: |
| Prod Windows EC2 | 4 × 730 × $0.26 | 759.20 |
| Prod Linux consumers | 2 × 730 × $0.11 | 160.60 |
| Prod AI jobs (Spot) | 220 instance-hours × $0.045 | 9.90 |
| Prod RDS MySQL Multi-AZ compute | 730 × $0.80, whole HA deployment | 584.00 |
| Prod RDS storage + extra backup | 400 GB × $0.24 + 100 GB × $0.12 | 108.00 |
| S3 archive | 500 GB × $0.025; requests/replication excluded | 12.50 |
| Prod ALB + LCU | 730 × $0.03 + $45 | 66.90 |
| Prod SQS Standard + DLQ | 20m billable requests × $0.50/m | 10.00 |
| Prod NAT (2 AZ) + processed data | 2 × 730 × $0.055 + 300 GB × $0.055 | 96.80 |
| Prod internet egress | 300 GB × $0.095 | 28.50 |
| Prod CloudWatch metrics/logs/alarms | Allowance | 180.00 |
| Prod Secrets/KMS | Allowance | 45.00 |
| Prod Redis OSS/ElastiCache HA | 2 × 730 × $0.17 | 248.20 |
| Staging Windows EC2 | 730 × $0.26 | 189.80 |
| Staging RDS Single-AZ + storage | 730 × $0.22 + 100 GB × $0.14 | 174.60 |
| Staging ALB + NAT | $31.90 + $40.15 | 72.05 |
| Staging SQS + logs | Allowance | 40.00 |
| Staging Redis single-node | 730 × $0.08 | 58.40 |
| Optional TGW + site-to-site IPsec | 2 × 730 × $0.06 + 100 GB × $0.02 + 730 × $0.06 | 133.40 |
| Client VPN + Entra SAML | 1 × 730 × $0.10 + 160 × $0.05 | 81.00 |
| Tooling/security/log archive | Allowance | 150.00 |
| DNS/IPv4/state buckets/misc | Allowance | 70.00 |
| **Base** | Sum | **3,278.85** |
| Contingency | 25% | 819.71 |
| **Historical planning envelope** | Base + contingency | **4,098.56** |

Reconciliation: earlier $2,891.25 + prod Redis $248.20 + staging Redis $58.40 + VPN $81 = $3,278.85. SQS request volume cannot be inferred directly from events/hour; message batching, payload, retries, receive/delete and retention matter.

## 2.1. Missing items and B2C

Verify WAF subscription/Web ACL/rules/requests/logs; GuardDuty, Security Hub, Inspector, Config, CloudTrail and S3 data events; EBS/root volumes/snapshots, ALB/IPv4/VPC endpoints, KMS, NAT, TGW, LLM transfer, tracing/logging, actual LLM tokens and on-call labour. Some may overlap with allowances; avoid double counting. No linear cost per user extrapolation without concurrency, batch size, bytes/event, hot retention, reports/user and SQL profile. Stop ramp if forecast exceeds approved cap.

## 3. Scenarios

| Scenario (historical all-options basis) | Approx. USD/month |
| --- | ---: |
| Pilot base | 3,279 |
| With contingency | 4,099 |
| Stage on 10h × 22 days | 3,034 before contingency (~245 saved on EC2/RDS compute only; storage/NAT/ALB remain) |
| +4 Windows EC2, RDS $0.80→$1.40/h, +600 GB RDS, +1 TB egress, +$200 logs | 4,915 before contingency |

Not a stress test for 100k users. 100k simultaneous agents sending every 30s would imply ~3,333 HTTP requests/s, independent of events/request. Validate sizing.

## 4. Spot

Interruptible capacity is suitable only for retry-safe workloads with durable external state and correct interruption handling: queued AI jobs (checkpoint/idempotency and duplicate LLM spend control), supplementary consumers above a stable On-Demand minimum, and rebuildable CI/load-test workers. Not for stateful MySQL/RDS, RabbitMQ quorum, VPN/TGW, all ingress capacity or unproven Windows TempCore. The roughly two-minute interruption notice is not a reliability guarantee.

Example: 220 AI worker hours × $0.11 On-Demand = $24.20 vs × $0.045 Spot = $9.90; savings $14.30/month, not a blanket 90% promise. Prioritise DB/retention, Windows baseline, NAT, idle stage, logs and tokens. [Spot best practices](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-best-practices.html).

## 5. Optimisation order

1. Fix burst/DB contention, track latency, commits/s, connection use and cost per million events.
2. Hot/cold retention; keep aggregates in RDS and archive only with justified access/replay/deletion.
3. Prove Linux compatibility of .NET workers and reduce Windows footprint without requiring EKS.
4. Schedule idle stage resources without disrupting nightly tests; account for fixed resources and RDS stop limits.
5. S3 gateway endpoint; compare interface endpoints against NAT, monitor cross-AZ/TGW data.
6. Structured metrics, short verbose log retention and protected audit stream; no sensitive payload logging.
7. Savings Plans/RI only after stable On-Demand usage is measured; Spot for flexible extra capacity.
8. LLM quotas, token minimisation, permitted aggregate caching, separate forecast including retries.

## 6. B strict OSS VM TCO (before self-hosted inference)

| Item | Assumption | USD/month |
| --- | --- | ---: |
| 14–18 VMs | $60–120 per VM, unverified hoster rate | 840–2,160 |
| Offsite backups, disks, traffic | Planning range | 200–900 |
| Additional operations | 40–100h × $45–90 | 1,800–9,000 |
| **Incomplete TCO** | Sum | **2,840–12,060** |

Failure domains matter: 2 HAProxy, 2 ingress, 2 web, 3 RabbitMQ, 3 MySQL, Redis primary/replica + 3 independent Sentinel voters, monitoring/backup/CI. Co-location requires failure-domain and memory proof and may expand blast radius. Existing staff time has opportunity cost; do not double count salary and additional hours. Linux portability and licences of host/virtualisation must be verified.

## 6.1. A1 paid self-hosted OSS

VM/runtime + storage + offsite, contracted DBA/on-call (SLA or hourly retainer and incident charges), paid backup/edge/monitoring (data/request/retention and privacy), external LLM (tokens/retries/egress), and internal operations without double counting. **Total not estimated; real quotes required.** S0 legacy → S1 contracts/Linux PoC → S2 own staging → S3 own-VM HA and external SLA → S4/5 measured scale. External support is not proof of reliability or zero loss.

## 6.2. Strict B and revenue hypothesis

No paid external LLM, managed DB/queue/cache/CI or BUSL Terraform. Verify OSS serving stack, model weights, drivers/licensing and equal report quality/deadlines; CPU/GPU, idle capacity, energy and staff may dominate cost. $2,840–12,060 excludes inference.

| Stage | B cost drivers |
| --- | --- |
| S0 | Existing Windows legacy, not yet OSS target; remediation |
| S1 | Linux portability, licence audit, OpenTofu/CI, inference feasibility |
| S2 | Linux staging, DB/queue/cache, inference quality/load tests |
| S3 | HA VMs, 24×7 coverage, offsite backups, OSS inference pool |
| S4/S5 | Freemium, support, integrations, measured cost/report/tenant |

Support contracts 8×5/24×7, implementation, migration, training, reliability audits, integrations and B2C subscriptions can be revenue, not software licence fees. Illustration: 200 × 20% × $300 = $12,000/month **revenue, not profit**. Do not offset the pilot TCO. If external LLM remains, it is A1/A2, not B. Opening TempCore source requires separate product/legal approval.

## 7. FinOps cadence

Consolidated billing and allocation by account/environment/service/owner/tenant class (no PII). Daily anomaly and 50/80/100% budget/forecast alerts, separate LLM token cost per tenant/day. Weekly idle stage/log/NAT/SQS/DB checks and rightsizing. Monthly actual vs estimate, cost/million accepted events, cost/active tenant, backup/egress/LLM, with SLO check before savings. Before broad B2C, measure throughput/batching/retention/failure performance, API/LLM quotas and approve a new estimate.

## 8. Model history (1 December 2026)

Redis is additional cost unless hit ratio and reduced DB load justify it. No Spot for stateful Redis or sole ingress. Client VPN SAML does not remove endpoint and user-hour charges; more associations/transit may cost more. The historical all-options estimate exceeds $4,000 with contingency; default S3 is $3,931.81 before excluded costs. Neither demonstrates budget compliance.

## 9. Pricing sources

- [AWS Pricing Calculator](https://calculator.aws/)
- [EC2](https://aws.amazon.com/ec2/pricing/on-demand/) · [Spot](https://aws.amazon.com/ec2/spot/pricing/)
- [RDS MySQL](https://aws.amazon.com/rds/mysql/pricing/) · [Multi-AZ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_Concepts.MultiAZSingleStandby.html)
- [SQS](https://aws.amazon.com/sqs/pricing/) · [ALB](https://aws.amazon.com/elasticloadbalancing/pricing/) · [VPC/NAT](https://aws.amazon.com/vpc/pricing/) · [VPN](https://aws.amazon.com/vpn/pricing/)
- [Well-Architected cost optimisation](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html)

## 10. Client diagnostics and GenAI observability

Separate optional diagnostic data path not included in the previous pilot estimate. Stress example, not forecast: 100k concurrent desktop agents, diagnostics every 300s = ~333 requests/s or 9.6m in 8 hours; at 1 KiB ≈9.16 GiB/8h before HTTP/TLS/logs. Collector, ALB/WAF, traces, metrics and storage cost extra. S0 inventory, S1 schema/PoC, S2 measured staging cost, S3 low-volume sampling/allowlists/retention and per-tenant/day budget, S4/S5 cohort sampling, kill switch, cardinality and retention caps, cost per 1,000 agent-days. No 100% trace capture or separate heartbeat if sync suffices. The old $2,891/$3,614 figures do not include this pipeline.

**Conclusion:** A2 is the preliminary recommendation for a small operations team; $3.93k/month is an incomplete pilot scenario, not a price quote or capacity proof. OSS is not free to operate. See the [complete Russian cost model](../../../RU/docs/finops/2026-12-cost-model.md) for all detailed caveats.
