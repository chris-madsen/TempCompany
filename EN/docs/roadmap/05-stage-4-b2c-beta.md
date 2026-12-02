# Stage 4 — B2C Beta (months 7–9)

> **The key point first.** Expand B2C in small user groups, checking quotas, AI cost and actual client behaviour.
>
> **Language:** English · [Russian edition](../../../RU/docs/roadmap/05-stage-4-b2c-beta.md) · [Acronyms](../ABBREVIATIONS.md). Test intent and original constraints are unchanged.

**Status:** NOT STARTED · **Goal:** limited validation of freemium and unit economics after B2B success. [Year plan](00-year-plan.md).

## Actual stage architecture

Extend **already operating S3 Prod infrastructure**, not automatically create new AWS accounts, TGW, Kubernetes or second region: freemium identities, per-user/per-tenant quotas, rate/fairness, AI cost isolation. Separate retry-safe AI jobs queue may be needed. New geography/architecture cell **only with a specific demonstrated bottleneck**. [ARCH-STAGES §6](../architecture/11-stage-aware-architecture.md).

## A1 / A2 / B branches at this stage

**A1/A2/B path:** all use B2C beta cohorts/tenant quotas/consent and actual cost per active user/report. **A1/A2** keep external LLM API with token budgets; **B** uses self-hosted OSS model serving and bounded CPU/GPU inference. **B monetisation:** separately measure paid support, migration/integrations and freemium without violating OSS licences; this is service revenue, not a way to serve users for free. [Model](../architecture/13-paid-options-and-oss-economics.md).

## Deliverables

- [ ] Approve product plans/quotas, access and individual user/team model, data deletion/export rights and retention.
- [ ] Do not build custom billing unnecessarily: assess third-party PCI-compliant provider and legal/privacy process.
- [ ] Onboard small cohorts with rollout gates and LLM token/request limits per tenant; AI cost reports.
- [ ] WAF/Cloudflare rate limits with agent-compatible API behaviour, abuse protection, bot/fraud patterns, verified origin lock.
- [ ] Re-measure RPS/events/s for actual concurrent user fraction, p95 batch size and bytes/event; repeat SQL/queue stress, raise ASG only according to capacity and SLO. [CAP-001](../architecture/00-capacity-and-system-design-checklist.md).
- [ ] Verify privacy breach drills, B2C cross-tenant authorisation tests, LLM dependency and retry costs.

## Client and GenAI observability — stage 05

**S4: expansion by beta cohorts, not mass rollout.** Version/update diagnostics and occasional authorised support mode under privacy policy; detection of silent agents must not confuse a switched-off laptop with an outage. AI evaluations on synthetic/authorised data, cost per report/cohort, quotas, sampling. **Gate:** privacy and unit economics proven, primary client workload does not degrade. **[TC-031](../../specs/001-hosted-foundation/spec.md#tc-031)/032.**

**Details and acceptance:** [OBS-CLIENT-001](../architecture/12-client-and-ai-observability.md). **Status:** NOT STARTED / NOT TESTED.

## Gate

**Owner:** Product owner + .NET lead + DevOps + QA + privacy/security owner. **Success:** several cohorts consistently meet SLO, no data leakage, tenant and LLM unit costs fit agreed product budget. **If cost > budget:** limit plan/quotas/growth rather than ignore the bill. **Status:** NOT RUN.
