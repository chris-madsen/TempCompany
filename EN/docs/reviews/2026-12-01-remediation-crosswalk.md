# REVIEW-CROSSWALK — findings → architecture changes by stage

> **Key point first.** The table connects the identified findings to specific architectural changes and implementation stages.
>
> **Language:** English · [Russian edition](../../../RU/docs/reviews/2026-12-01-remediation-crosswalk.md) · [Abbreviations](../ABBREVIATIONS.md). Original conclusions and criteria remain unchanged.


> **HISTORICAL VERSION — the A/B labels in this file are obsolete.** Current labels according to the original PDF: **A = paid services (A1 Self-hosted OSS with paid support/backup/LLM, A2 Hybrid AWS)**; **B = strict OSS**, including self-hosted OSS LLM inference. For the current solution, use [ADR-0001](../adr/0001-managed-vs-oss.md), [ARCH-OPTIONS](../architecture/13-paid-options-and-oss-economics.md), [stage-aware design](../architecture/11-stage-aware-architecture.md). Original review conclusions are preserved as historical.

**Two independent design-only passes:** [AWS Well-Architected skill-guided](2026-12-01-aws-well-architected-design-pass.md), [BMAD 16-section checklist-guided](2026-12-01-bmad-infrastructure-checklist-pass.md). Date: 2026-12-01. Control version before review: tree b c c e 5 8 3 2 (exact baseline SHA recorded in both reports).

**Key qualification:** "DESIGN UPDATED" means the **documentation of the future solution** has been corrected. It does **not** mean deployment, WAFR compliance, tests, working SLO or resolution of a real incident. Acceptance criteria in [ARCH-STAGES](../architecture/11-stage-aware-architecture.md) remain unfulfilled until actual confirmation.

## Cross-check of AWS findings against changes

| Finding | Design status | What changed | Still to be confirmed |
| --- | --- | --- | --- |
| WA-01 Stage drift | **DESIGN UPDATED** | [ARCH-STAGES](../architecture/11-stage-aware-architecture.md), S0–S5 [roadmap](../roadmap/00-year-plan.md), [README](../../README.md) | Runtime inventory after each stage gate |
| WA-02 PII/secrets | **OPEN P0** | S0 transition prohibited without revoke/sanitization/backup; [S0 plan](../roadmap/01-stage-0-stabilize.md) | Actual secret rotation / data deletion / restore tests |
| WA-03 PITR vs SQS ACK | **DESIGN CLARIFIED** | [ARCH-STAGES §5](../architecture/11-stage-aware-architecture.md), [IR-001](../architecture/01-incident-remediation.md) | Explicit RPO contract + DR replay/proof in S2/S3 |
| WA-04 DB N−1/Redis | **GATED, UNVERIFIED** | S2/S3 N−1, connection budget and Redis failover gates | SQL perf, failover and cache stampede tests |
| WA-05 Capacity | **DESIGN CLARIFIED** | [Capacity model](../architecture/00-capacity-and-system-design-checklist.md) and B2C separate S4/S5 | Actual concurrent agents, batch p99, DB throughput |
| WA-06 Cost overrun | **MODEL CORRECTED, OPEN** | [FinOps §0 stage costs](../finops/2026-12-cost-model.md) without early TGW | AWS Calculator / WAF / GuardDuty / LLM cost approval |
| WA-07 Account proliferation | **DESIGN UPDATED** | [AWS accounts by stage](../architecture/04-aws-accounts-and-terraform.md) | Bootstrap Org/permissions evidence |
| WA-08 Overdesigned VPN/TGW | **DESIGN UPDATED** | [Entra + Client VPN direct staging](../architecture/08-identity-and-vpn.md); TGW deferred | Real SAML group routing and negative prod-route tests |
| WA-09 Cloudflare origin bypass | **GATED, UNVERIFIED** | S3 Edge E1/E2 choice gate; [SEC-001](../architecture/06-security-devsecops.md) | Origin deny bypass and false-positive tests |
| WA-10 Redis stampede | **GATED, UNVERIFIED** | Redis in stage S2 and HA prod S3; [Redis failure](../architecture/10-redis-role-and-failure.md) | Redis fail/DB cap drill |
| WA-11 GHA release | **DESIGN UPDATED** | [CI/GHA + SQL](../architecture/09-github-actions-and-db-migrations.md): S1 identity, S2 staged release, S3 prod approval | OIDC trust/migration rollback evidence |
| WA-12 Sustainability | **DEFERRED** | S4/S5 rightsizing only on metrics | Real EC2/DB/retention baselines |
| WA-13 Team capacity | **GATED, OPEN** | S0/S3 owner/on-call/no-go explicit | Real product operator and sign-off |

## Cross-check of BMAD findings

| Finding | Design status | Remediation |
| --- | --- | --- |
| BM-01 Phase drift | **DESIGN UPDATED** | [ARCH-STAGES](../architecture/11-stage-aware-architecture.md): S0 as-is, S1 bootstrap, S2 single-AZ stage, S3 2AZ pilot, S4 beta, S5 measured expansion |
| BM-02 A/B naming | **DESIGN CLARIFIED** | Mapping table internal A=OSS/B=Hybrid vs original PDF A=managed/B=OSS in [ARCH-STAGES §0](../architecture/11-stage-aware-architecture.md) and [README](../../README.md) |
| BM-03 Windows .NET portability | **GATED, OPEN** | S0/S1 PoC; separate blocking condition OSS-only |
| BM-04 TeamCity/GitHub Actions | **DESIGN UPDATED** | TeamCity on-prem; S1 GHA OIDC bootstrap; S2 stage release; S3 prod release |
| BM-05 Client VPN architecture | **DESIGN UPDATED** | S2 Client VPN in Staging VPC, site-to-site optional, IAM SSO separate |
| BM-06 Mandatory Redis | **DESIGN UPDATED** | Not in S0/S1; S2 single-node; S3 HA; not durable event log |
| BM-07 Expand/Contract | **GATED, OPEN** | S2 N−1/N and schema forward-compatibility, S3 separate CONTRACT approval |
| BM-08 OSS ops overload | **DESIGN CLARIFIED** | [OSS stages §7](../architecture/11-stage-aware-architecture.md), S3 no-go without independent fault domains and 24×7 ownership |
| BM-09 Pilot vs B2C | **DESIGN UPDATED** | S3 small B2B tenant cohort; S4 B2C beta; S5 only measured 100k active load |
| BM-10 Stage FinOps | **MODEL CORRECTED, OPEN** | [FinOps §0](../finops/2026-12-cost-model.md) S0=0 new AWS compute, S1=not estimated, S2≈$836, S3≈$3,145 base/$3,932 with reserve, B2C unknown |

## Important final limitations

- **Do not claim the design passed a formal AWS WAFR**: AWS Well-Architected Tool, live BP inventory and AWS resource probes were not run.
- **Do not claim that "Alex from BMAD performed the review"**: the interactive BMAD workflow requires a user at every step; its public 16-section checklist was applied. No execution of two external subagents is claimed.
- The two reviews **found partially overlapping problems independently at the methodology level**, but conclusions were drawn by one assistant, not independent physical teams.
- Product release and RPO / RTO require **external owner approval**, which is absent.
- **S0 existing VM and S3 AWS prod** have entirely different recovery/scope; absence of runtime in S1 is **a planned state**, not a "deployment failure".

## Execution priorities

**S0:** privacy/secret/backup/MySQL evidence. **S1:** IAM/GHA/Terraform baseline. **S2:** PoC/RDS/SQS/Redis/Client VPN, load/chaos, DAST. **S3:** deploy HA prod only with price+security+owner approval. **S4:** B2C identity/cost quotas. **S5:** scaling/cells/DR only based on actual measurements.

**Main documents after remediation:** [Stage architecture](../architecture/11-stage-aware-architecture.md), [Year roadmap](../roadmap/00-year-plan.md), [FinOps](../finops/2026-12-cost-model.md).
