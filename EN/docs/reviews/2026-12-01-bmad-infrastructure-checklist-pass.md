# REVIEW-BMAD-2026-12-01 — Infrastructure & DevOps, independent 16-section checklist

> **Key point first.** An independent checklist revealed gaps that are easy to miss when focusing only on cloud components.
>
> **Language:** English · [Russian edition](../../../RU/docs/reviews/2026-12-01-bmad-infrastructure-checklist-pass.md) · [Abbreviations](../ABBREVIATIONS.md). Original conclusions and criteria remain unchanged.


> **HISTORICAL VERSION — the A/B labels in this file are obsolete.** Current labels according to the original PDF: **A = paid services (A1 Self-hosted OSS with paid support/backup/LLM, A2 Hybrid AWS)**; **B = strict OSS**, including self-hosted OSS LLM inference. For the current solution, use [ADR-0001](../adr/0001-managed-vs-oss.md), [ARCH-OPTIONS](../architecture/13-paid-options-and-oss-economics.md), [stage-aware design](../architecture/11-stage-aware-architecture.md). Original review conclusions are preserved as historical.

**Subject:** https://github.com/chris-madsen/TempCompany, baseline tree `bcce5832d9ca2c813aa3ef64124ee6df085ef082`. **Method:** separate pass using [BMAD Infrastructure & DevOps](https://github.com/matthew-on-git/bmad-module-infrastructure-devops), specifically `infrastructure-checklist.md` from `skills/bmad-agent-devops/references/data/` and workflow `review-infrastructure`. **Status:** adapted **non-interactive document-only checklist review**, not execution of the registered BMAD agent Alex or its formal collaborative workflow (user menus/approvals are mandatory there). The user previously requested proceeding without additional stops. IaC, networking, AWS and TempCore code are not deployed.

**The check is independent of the WA pass:** focus not only on cloud, but on alignment with the fictional assignment, network, rollout, responsibilities, licenses, design compatibility, documentation and actual number of operators.

## Check of all 16 BMAD sections

| No. | BMAD section | Document-only verdict | Defect / evidence |
| --- | --- | --- | --- |
| 1 | Security & Compliance | High | [SEC-001](../architecture/06-security-devsecops.md) describes future measures, but P0 secrets/PII are not yet remediated; legal/privacy gate needed |
| 2 | IaC | High | [AWS/IaC](../architecture/04-aws-accounts-and-terraform.md) — module layout only, no `.tf` or state isolation; roadmap promises working production at S1 |
| 3 | Resilience & Availability | High | [A/B](../architecture/03-variants-selfhosted-hybrid.md) promise 2 AZ/HA but N−1 capacity and blast radius of cache→DB dependency are undefined |
| 4 | Backup & DR | High | [IR-001](../architecture/01-incident-remediation.md) correctly requires restore, but no verified replay/PITR cross-check |
| 5 | Monitoring & Observability | High | [OBS-001](../architecture/05-observability-autoscaling.md) — proposed SLI/SLO/alerts; nighttime owner and delivery verification not approved |
| 6 | Performance & Optimization | High | [CAP-001](../architecture/00-capacity-and-system-design-checklist.md): documented baseline without actual p95 batch size; RDS/Redis/Windows sizing unjustified |
| 7 | Operations & Governance | High | [Roadmap](../roadmap/00-year-plan.md): 2 sysadmins, 10 .NET engineers and one DevOps candidate; self-hosted needs DB+RabbitMQ+Redis HA duty ownership |
| 8 | CI/CD & Deployment | Medium | [GitHub Actions](../architecture/09-github-actions-and-db-migrations.md): TeamCity on-prem/GHA cloud separated, but artifact supply chain, Windows rollout and DB contract need pre-prod proof |
| 9 | Networking & Connectivity | High | [VPN/SSO](../architecture/08-identity-and-vpn.md): Network account/TGW selected prematurely; Client VPN SAML to staging permits simpler target-network association |
| 10 | Compliance & Documentation | High | [PRD/roadmap](../roadmap/00-year-plan.md): many links, but internal A/B letters differ from original PDF; high interview risk; cost figures not tied to stages |
| 11 | BMAD Workflow Integration | N/A | A separate BMAD delivery lifecycle **is not established in TempCompany**; only PRD↔SDD alignment can be checked, without "failed" for the absence of a BMAD agent |
| 12 | Architecture Documentation Validation | High | [full system design](../architecture/00-full-system-design.md), [A/B](../architecture/03-variants-selfhosted-hybrid.md), roadmap: one future AWS graph shown in the context of the whole year, although Prod is absent in S0 |
| 13 | Container Platform | N/A | Pilot uses **Windows EC2 + ASG**; Kubernetes/EKS deliberately not selected; Kubernetes RBAC cannot be required |
| 14 | GitOps Workflows | N/A | CI/CD is GitHub Actions + AMI/SSM; ArgoCD/Flux intentionally absent |
| 15 | Service Mesh | N/A | No mesh or distributed microservices; mTLS/service-mesh policy not mandatory |
| 16 | Developer Experience Platform | Deferred | Self-service platform not a pilot goal; minimum pipeline, smoke tests, ephemeral CI in later phases |

## Discrepancies found: independent of AWS WA

| ID | Priority | Stage relationship | Problem and recommended solution |
| --- | --- | --- | --- |
| BM-01 | P0 | All stages | **Architecture source of truth:** instead of one "future" diagram show `S0 as-is`, `S1 foundation`, `S2 stage AWS`, `S3 hosted pilot`, `S4 beta`, `S5 scale` states and changing data path |
| BM-02 | P0 | Interview/documentation | **Reversed letters:** original PDF A=managed/paid, B=OSS; internal project currently A=OSS, B=Hybrid **by explicit choice**. Do not change internal labels without request; show mapping table and use PDF letters in interview |
| BM-03 | P0 | S0/S1 | No acceptance check of skills and .NET Windows Service dependency — separating ingest/consumer and Linux workers possible only after PoC; ASG split cannot be automatically enabled without code |
| BM-04 | P0 | S1/S2 | Separate CI ownership: TeamCity for current on-prem builds and GHA OIDC for AWS. Release promotion of one digest stage→prod only when environments actually exist |
| BM-05 | P1 | S1/S2 | Client VPN + Entra ID SAML architecturally valid, but separate **individual SSO VPN** from Site-to-Site IPsec and IAM federation; need for TGW for one stage VPC unproven |
| BM-06 | P1 | S2/S3 | Redis mandatory under additional design requirement, but **not** in durable event path; mandatory failover/stampede tests; OSS license/v8 and Windows/Linux compatibility separate gate |
| BM-07 | P1 | S2/S3 | MySQL rollback of incompatible schemas dangerous; Expand→Migrate→Switch→Contract with temporary coexistence of N−1/N until columns are removed, plus migration rehearsal |
| BM-08 | P1 | S3 | Own 3×RabbitMQ + 3×MySQL + 3×Redis monitoring and 2×HAProxy for OSS option too heavy for team without DB expertise; show **stage-specific operations cost** and hard stop if on-call/DR owner not assigned |
| BM-09 | P1 | S3/S4 | B2B and B2C acceptance criteria differ: S3 pilot on small tenant group, S4 freemium + B2C data isolation/quotas, S5 stepwise growth to 100k active, not "production for 100k" in S3 |
| BM-10 | P1 | S1–S5 | FinOps needed **by stage**, including low foundation cost, stage non-prod, baseline prod and B2C edge/LLM/storage. Do not extrapolate one pilot scenario to all months |

## Cross-check with the original assignment

Mandatory outputs remain: two options with trade-offs, first 2–3 migration steps, incident resolution, areas of responsibility and operations, fragility/what is not done, diagrams and real CV examples. **45–90 minutes** in the original assignment means yearly appendices are reference material, not the body of a five-to-ten-minute defense.

## Remediation decisions

1. Create a **single S0→S5 snapshot** with resources in each stage, gate, ownership and change events. Show separate evolution for OSS alternative; do not draw Cloud production in S0.
2. Remove early TGW and optional Site-to-Site from mandatory S1, retain the possibility of centralized networking at S4/5 after a business case; associate Entra Client VPN directly with staging VPC and close prod routes.
3. Design Redis at S2 stage, S3 prod; include in estimates only for corresponding stages.
4. Limit S3 bill and scope based on measured B2B cohort, and start B2C price model after actual metrics and selection of tenant/freemium policy.
5. Rewrite roadmap gates according to actual sequence: S0 security/restore→S1 IdP/CI/identity→S2 stage PoC load→S3 prod pilot→S4 beta→S5 scale.
6. Separate observed/existing vs planned vs tested; do not mark any cloud controls PASS.

**BMAD checklist source:** [repository](https://github.com/matthew-on-git/bmad-module-infrastructure-devops/blob/main/skills/bmad-agent-devops/references/data/infrastructure-checklist.md). No external BMAD subprocess was executed; the result is a check against the published checklist.
