# Stage 3 — Hosted B2B Pilot (months 5–6)

> **The key point first.** The first hosted B2B release is a small controlled pilot with on-call, verified recovery and a limited number of customers.
>
> **Language:** English · [Russian edition](../../../RU/docs/roadmap/04-stage-3-pilot.md) · [Acronyms](../ABBREVIATIONS.md). Test intent and original constraints are unchanged.

**Status:** NOT STARTED · **Goal:** limited customer hosted production with a clear owner and verifiable recovery. [Year plan](00-year-plan.md).

## Actual stage architecture

**Only for A2 does Hosted Production AWS first appear:** independent Prod account/VPC, two AZs for app and managed DB/Redis HA. Do not buy Network account/TGW if no multi-VPC transit is needed; engineers access Prod through IAM Identity Center/SSM, not office VPN. Diagram [ARCH-STAGES §5](../architecture/11-stage-aware-architecture.md). Pilot — **several B2B tenants**, not an architecture for 100k simultaneously active agents.

## A1 / A2 / B branches at this stage

**A1/A2/B path:** **A1** — self-managed OSS HA VMs on independent hosts, paid DBA/on-call/offsite backup/edge and external LLM API; **A2** — AWS Prod 2AZ described below with RDS/SQS/ElastiCache/GHA/GuardDuty and external LLM; **B** — same class of self-hosted OSS HA, **but without paid managed dependencies** and with **own OSS inference** (licensed GPU/CPU+model). **NO-GO for B** if Linux compatibility, 24×7 DBA/SRE, local LLM quality/cost and restore have not been verified. [Details](../architecture/13-paid-options-and-oss-economics.md).

## Deliverables

- [ ] **Only after S2 gate:** Production AWS account, ALB/WAF+TLS, Windows EC2 ASG in at least two AZs for stateless ingestion/web (after successful .NET PoC); private RDS MySQL Multi-AZ, Redis primary+replica Multi-AZ, SQS+DLQ, KMS/Secrets; CloudTrail/GuardDuty/IAM. [AWS](../architecture/04-aws-accounts-and-terraform.md).
- [ ] Separate prod/app + production stack with minimum DB permissions, network boundaries, edge origin lock, per-tenant quotas, AI LLM payload/token limits.
- [ ] Release approval through GitHub Actions OIDC → staging → GitHub Environment production approval, immutable artifact, canary across several B2B tenants, code rollback, schema and on-prem compatibility checks.
- [ ] On-call rota + DB/incident owner + agreed working-hour SLO; actual alert delivery to a person, runbook, postmortem exercise.
- [ ] Backup/PITR drill, MySQL fault injection 15–20 min, compute interruption, event_id reconciliation verification, N-1 capacity. [IR-001](../architecture/01-incident-remediation.md).
- [ ] SAST/DAST/SCA/secret/IaC policy gate, GDPR/privacy review, AWS Well-Architected gap remediation and official WA Tool review when workload exists. [WAFR](../architecture/07-aws-well-architected-review.md).
- [ ] Actual AWS Price Calculator + Cloudflare/WAF/GuardDuty/LLM budget, daily cost alerts, SLO dashboards, expansion plan. [FinOps](../finops/2026-12-cost-model.md).

## Client and GenAI observability — stage 04

**S3: production for B2B pilot tenants only.** Minimal technical diagnostics of sync failures, queue-age, last-successful-sync and versions; sampled client→server tracing, AI token/error/cost dashboards. Diagnostics API with schema allowlist, tenant auth, quotas; collector failure does not break durable ACK. Test on-call alert for widespread degradation and privacy/cost approval. **Gate:** [TC-029](../../specs/001-hosted-foundation/spec.md#tc-029)—032, synthetic evidence, controlled rollout; do not connect all boxed customers.

**Details and acceptance:** [OBS-CLIENT-001](../architecture/12-client-and-ai-observability.md). **Status:** NOT STARTED / NOT TESTED.

## Gate

**Owner:** Product owner approves release; .NET/DevOps + privacy/security owner + QA submit evidence. **Success:** no unresolved blocking P0 privacy/security/data-loss risks, actual RTO/RPO verified, pilot operates with rollback/kill switch enabled. **Do not:** migrate 200 companies at once or claim B2C readiness. **Status:** NOT RUN.

**Pilot readiness additions:** Redis ElastiCache OSS primary/replica Multi-AZ in private subnets, Entra SAML Client VPN resides **in staging account** and has no route to Prod, GitHub Actions cloud deploy and separate SQL CONTRACT gate, Golden Signals + SLO error budget, Redis-failover/DB stampede drill. Former illustrative $4,099/month model included **optional TGW/Site-to-Site** and did not fully include WAF/security/LLM; **new actual pricing and formal budget approval mandatory** before pilot.
