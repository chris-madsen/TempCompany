# Stage 1 — Foundation & Guardrails (weeks 3–8)

> **The key point first.** Establish basic access, automation, code checks and infrastructure management; production is not deployed yet.
>
> **Language:** English · [Russian edition](../../../RU/docs/roadmap/02-stage-1-foundation.md) · [Acronyms](../ABBREVIATIONS.md). Original conclusions and criteria are unchanged.

**Status:** NOT STARTED · **Goal:** reproducible environments and basic operations before migrating customer code. [Year plan](00-year-plan.md).

## Actual stage architecture

**For A2**, only the AWS organisational **control plane** and staging account bootstrap exist; no deployed Windows app, MySQL/SQS/Redis, VPN/TGW, ALB or prod. Diagram: [ARCH-STAGES §3](../architecture/11-stage-aware-architecture.md). No S2/S3 operational checks can be marked PASS in S1.

## A1 / A2 / B branches at this stage

**A1/A2/B path:** **A1** — Linux/.NET PoC, paid DBA/on-call/offsite backup contract, confirm cost/24×7; **A2** — AWS Organizations/identity/OIDC only, without app runtime; **B** — Linux PoC + OSS licence audit (CI/IdP/WAF, Redis 8 AGPLv3, modern BUSL Terraform → OpenTofu), evaluate self-hosted OSS LLM inference. External LLM APIs and paid SaaS CI are not permitted in B. [Comparison](../architecture/13-paid-options-and-oss-economics.md).

## Deliverables

- [ ] Transitional legacy gate common to A1/A2/B: developer starts Dev, QA selects and rolls back a QA build, Demo owner approves window. TeamCity deploys immutable artifact with environment configuration, smoke and rollback; Jira audit only. Test negative RBAC and measure lead time. [DELIVERY-LEGACY](../architecture/14-legacy-windows-delivery.md), [TC-035](../../specs/001-hosted-foundation/spec.md#tc-035).
- [ ] Compare [Self-hosted / Hybrid AWS](../architecture/03-variants-selfhosted-hybrid.md) on actual price and operations burden; choose primary implementation.
- [ ] **Minimal AWS landing zone without workload:** management/billing, Security, Log Archive, Staging account (empty/bootstrap network). Production account may be created by end of S1 without resources. SCP guardrails, Identity Center/MFA, org CloudTrail, GuardDuty baseline subject to cost estimate. Network/Tooling account not mandatory without separate business case.
- [ ] Terraform modules + Terragrunt live environments and backend locking by account, short-lived IAM deploy roles, branch protection, drift detection. [IaC](../architecture/04-aws-accounts-and-terraform.md).
- [ ] **Design but do not pay for VPN/TGW in S1:** Entra ID SAML+MFA for future AWS Client VPN in **Staging account / VPC association**; TGW and separate Site-to-Site IPsec only with demonstrated network requirement. Prod access via separate IAM Identity Center/SSM, no VPN route to Prod.
- [ ] GitHub Actions OIDC/STS + protected Environments **in staging** for CI/IaC identity and immutable release rehearsal; actual staging deploy — **S2** after creating stage EC2. Production deploy/approval/rollback — **S3**, when production exists. TeamCity on current VMs performs role-based self-service Dev/QA/Demo deploy/rollback (not just builds). N−1/N migration planning + negative tests.
- [ ] CI PR security gates: secret scanning, C#/.NET SAST, NuGet/transitive SCA, IaC policy, SBOM. [SEC-001](../architecture/06-security-devsecops.md).
- [ ] On current VMs, MySQL/.NET telemetry and alerting, tested pager; in AWS S1, CloudTrail/basic security monitoring. **SQS/ALB/Redis latency dashboards only in S2**, when services exist. [OBS-001](../architecture/05-observability-autoscaling.md).

## Client and GenAI observability — stage 02

**S1: schema and PoC, not AWS runtime.** Version diagnostic events, prohibit raw PII and prompts, agree consent/legal basis, retention, support access, bounded ring buffer, auth scope, sampling and cost limits. PoC tracing of client attempt (ActivitySource/Meter if .NET), safely suppress untrusted trace context. **Gate:** disabling diagnostics does not break Activity Tracking; no field leakage. **[TC-029](../../specs/001-hosted-foundation/spec.md#tc-029)/030/032.**

**Details and acceptance:** [OBS-CLIENT-001](../architecture/12-client-and-ai-observability.md). **Status:** NOT STARTED / NOT TESTED.

## Gate

**Owner:** DevOps/platform owner + .NET release owner + sysadmins; appoint security/privacy reviewer. **Success:** OIDC STS assume role in empty Staging account verified, Terraform state/CI policy and organisational audit work, local TeamCity allows QA to install and roll back a build without RDP/sysadmin; Dev and Demo have separate rights, smoke and audit. Lead time measured against 1–2 days. Planned prod VPN route absent. Actual **AWS** deployment and rollback — S2/S3. **Risk:** incomplete Security Hub/GuardDuty and governance cost. **Status:** NOT RUN.

**New acceptance gates:** Entra SAML/VPN design ready (actual SAML login test only after creating Client VPN in S2), OIDC deployment role repo/environment scope, SAST/IaC checks, initial Golden Signals on existing VMs. See [VPN](../architecture/08-identity-and-vpn.md), [GitHub Actions+SQL](../architecture/09-github-actions-and-db-migrations.md).
