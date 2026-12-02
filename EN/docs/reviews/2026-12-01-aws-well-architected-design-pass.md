# REVIEW-WA-2026-12-01 — AWS Well-Architected: independent design-only pass

> **Key point first.** An architectural review does not mean the infrastructure has already been validated in AWS. The identified risks and limits of evidence are preserved here.
>
> **Language:** English · [Russian edition](../../../RU/docs/reviews/2026-12-01-aws-well-architected-design-pass.md) · [Abbreviations](../ABBREVIATIONS.md). Original conclusions and criteria remain unchanged.


> **HISTORICAL VERSION — the A/B labels in this file are obsolete.** Current labels according to the original PDF: **A = paid services (A1 Self-hosted OSS with paid support/backup/LLM, A2 Hybrid AWS)**; **B = strict OSS**, including self-hosted OSS LLM inference. For the current solution, use [ADR-0001](../adr/0001-managed-vs-oss.md), [ARCH-OPTIONS](../architecture/13-paid-options-and-oss-economics.md), [stage-aware design](../architecture/11-stage-aware-architecture.md). Original review conclusions are preserved as historical.

**Subject:** https://github.com/chris-madsen/TempCompany, baseline tree `bcce5832d9ca2c813aa3ef64124ee6df085ef082` before changes. **Method:** the discovery, evidence and risk-checking process from [AWS Agent Toolkit / aws-well-architected-review](https://github.com/aws/agent-toolkit-for-aws/tree/main/skills/core-skills/aws-well-architected-review) was applied. **Honest limitation:** this is an independent review *following the skill's procedures*, **not execution of an external AWS agent**, nor a full formal WAFR (not all BPs have been read; no inventory/ledger or AWS workload). The official AWS Well-Architected Tool **was not run**; AWS/IaC code and live measurements are absent. All assessments concern the **design**, not actually enabled AWS services.

**Scope:** Hybrid AWS, overlaps with Self-hosted, all 6 pillars + foundation, B2B M5–6 and B2C M7–12, earlier stages as migration states. The original assignment PDF is the source of facts; future services in Markdown are hypotheses. **No PASS for deployed controls.**

## Conclusion

The architectural principle ingest → durable queue → bounded idempotent consumer → RDS is justified, but the solution is not yet ready for approval: **the estimated load is ambiguous**, the overall estimate exceeds the expected upper budget and omits some components, and early-stage design shows networking/services that cannot yet exist. **Critical:** unsafe dumps and secrets in the existing system; **High:** proposed B2B pilot without verified SQL/queue recovery and actual cost of ownership.

## Findings (evidence = document, not runtime)

| ID | Pillar | Sev | Evidence / defect | Remediation and stage |
| --- | --- | --- | --- | --- |
| WA-01 | Operational Excellence | High | [roadmap/02-stage-1-foundation](../roadmap/02-stage-1-foundation.md): S1 declares production/staging/account topology and all-complete alarms without a running workload | Separate bootstrap, stage and prod gates. Stage1 only landing-zone/CI/diagnostics; S2 stage, S3 prod |
| WA-02 | Security | Critical | [original test PDF](../archive/2026-12-01-full-design.md), [IR-001](../architecture/01-incident-remediation.md): real dumps in non-prod and keys in appsettings; design controls do not equal remediation | S0 rotate/revoke, sanitization, restore evidence; release blocker |
| WA-03 | Reliability | High | [incident](../architecture/01-incident-remediation.md): SQS delete after SQL commit; restoring MySQL from outdated PITR may violate acknowledged delivery | Explicit RPO contract and independent replay log or acknowledged data-loss allowance; S2 tests → S3 gate |
| WA-04 | Reliability | High | [A/B](../architecture/03-variants-selfhosted-hybrid.md): two AZs / RDS Multi-AZ described, but no verified N-1 capacity/SQL connection ceiling | Gate S2/3: loss-of-AZ, SQL saturation, consumer cap and bounded Redis fallback |
| WA-05 | Performance Efficiency | High | [capacity](../architecture/00-capacity-and-system-design-checklist.md): 1M events/hour vs 100k agents every 30 seconds; honest EC2/RDS sizing impossible | Separate concurrent agents / batches/s / events/s / payload & p99, DB throughput; measure S0, load test S2, new profiles S4–5 |
| WA-06 | Cost Optimization | High | [FinOps](../finops/2026-12-cost-model.md): already $4,098.56/month with Redis and Client VPN, **without** confirmed WAF/GuardDuty, LLM, actual disk/traffic/prices | Cost-by-stage rather than a single price; remove unnecessary early TGW and optional Site-to-Site, select edge, recalculate before S3 |
| WA-07 | Cloud Foundations / Security | Medium | [accounts/IaC](../architecture/04-aws-accounts-and-terraform.md): 7 accounts at once even without production; stage-specific baseline/permissions undefined | Create OU/security baseline as needed, isolate Prod until pilot; reserve network account, TGW only with proven multi-VPC transit |
| WA-08 | Security/Network | High | [VPN/SSO](../architecture/08-identity-and-vpn.md): complex Client VPN→TGW transition with separate IAM SAML provider; need for TGW unproven | S2: Client VPN with Entra SAML **directly in staging account/VPC**; do not connect production; Network/TGW later and after costing |
| WA-09 | Security | High | [security](../architecture/06-security-devsecops.md): Edge E1/E2 not selected; direct Cloudflare origin bypass possible | Before public S3 ALB choose Cloudflare+verified origin mTLS/source restrict **or** AWS WAF; bypass negative test |
| WA-10 | Reliability | Medium | [Redis](../architecture/10-redis-role-and-failure.md): Redis is mandatory cache in A and B, but cache miss fallback can simultaneously hit MySQL | S2 cache-fail test and circuit/bulkhead; S3 HA Redis, exclude Redis from critical durability path |
| WA-11 | Security | Medium | [CI/GHA](../architecture/09-github-actions-and-db-migrations.md): correct OIDC/expand-contract is still a plan, not a tested change | S1 OIDC trust plans, S2 migration matrix N-1/N, S3 prod approval, no credentials in state |
| WA-12 | Sustainability | Medium | [FinOps](../finops/2026-12-cost-model.md): fixed NAT/TGW, always-on staging, storage and inefficient Windows baseline | Stage stop schedule, lifecycle, no idle TGW, PoC Linux workers; do not optimize before measurement |
| WA-13 | Operations/Cost | High | [roadmap](../roadmap/00-year-plan.md): 2 sysadmins for the company, no product on-call, but complex network/clusters scheduled by month | Reduce S1 scope, owner/RACI/runbooks, small pilot cohort, stop-the-line gates |

## Missing evidence must not be interpreted as "not implemented in the cloud"

No working AWS credentials, Config/GuardDuty findings, CloudTrail trails, actual SAST/DAST/SCA/SBOM, Terraform state/plan, CloudWatch dashboards, SQS metrics, AWS Pricing Calculator estimate or load-test results are available. Organizational best practices without management account evidence are **Cannot Determine**, not Failed. The repository contains architectural documents, **not a running AWS workload**.

## Priorities

**Now/S0:** WA-02, genuine MySQL diagnostics, backup restore, Agent protocol.  
**S1:** WA-01, WA-07, WA-11 (minimum baseline without unnecessary networking).  
**S2:** WA-03/04/05/08/10 (proof of data and performance).  
**S3:** WA-06/09/13 (priced and secure pilot).  
**S4–5:** WA-12 (capacity-driven optimization and sustainability).

**Framework source:** [AWS Reliability REL06](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel06.html), [REL10](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel10.html), [Cost COST07](https://docs.aws.amazon.com/wellarchitected/latest/framework/cost07.html). **This is an expert design pass, not certification.**
