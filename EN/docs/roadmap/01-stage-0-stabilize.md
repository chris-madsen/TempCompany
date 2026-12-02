# Stage 0 — Stabilize & Discover (weeks 1–2)

> **The key point first.** The first two weeks focus on the actual MySQL failure, protection of customer data and backup recovery, not new infrastructure.
>
> **Language:** English · [Russian edition](../../../RU/docs/roadmap/01-stage-0-stabilize.md) · [Acronyms](../ABBREVIATIONS.md). Original conclusions and criteria are unchanged.

**Status:** NOT STARTED · **Goal:** stop the immediate risk of data leakage/loss and establish the actual mechanism of the MySQL incident. [Year plan](00-year-plan.md).

## Actual architecture at this stage

Only the **existing** four VMs are operating: DEMO/DEV/QA Windows + VM-DB MySQL, TeamCity→Jira→RDP. AWS, SQS, Redis, autoscaling and cloud budgets **do not exist** at this stage. Improvements are introduced carefully in the current boxed/demo environment. Diagram: [ARCH-STAGES §2](../architecture/11-stage-aware-architecture.md). This is an **incident in the fictional exercise**, not a confirmed real leak in the current project.

## A1 / A2 / B branches at this stage

**A1/A2/B path:** no new A1 paid support, A2 AWS or B "ready-made OSS" at S0. Only the original Windows VMs, TeamCity/Jira and incident **on a boxed customer's server**. Request log/SQL access and an approved window from the customer's administrator, verify actual buffer/ACK/retry; do not invent the cause. All three paths equally require PII/secrets/backup remediation on internal environments. [Incident analysis](../architecture/01-incident-remediation.md).

## Deliverables

- [ ] Inventory TeamCity/Windows Service and Dev/QA/Demo roles; measure lead time from artifact readiness to available environment (initially 1–2 days); start a safe Dev PoC. [DELIVERY-LEGACY](../architecture/14-legacy-windows-delivery.md).
- [ ] P0 security: inventory activity/URL/window dumps in Dev/QA/Demo, securely delete/anonymise, rotate DB+LLM keys, establish a new secure secret-delivery channel.
- [ ] MySQL backup independent of DB VM and **actual** restore into an isolated environment, with actual RTO/RPO recorded.
- [ ] Collect thread/connection pool, SQL slow query, lock wait and server max_connections; reproduce burst, identify leading hypothesis. [IR-001](../architecture/01-incident-remediation.md).
- [ ] Verify agent retry/buffer/batch+event identifiers and feasibility of extracting .NET ingestion. Identify Windows-only dependencies.
- [ ] Measure concurrent agents, p50/p95 batch size, bytes/event, peak events/s vs HTTP RPS. [CAP-001](../architecture/00-capacity-and-system-design-checklist.md).
- [ ] Record product-owner decisions: retention, acceptable loss/delay, LLM residency/consent, whether LLM is included in budget.

## Client and GenAI observability — stage 01

**S0: existing VMs only, no cloud.** Inventory existing Windows/desktop-agent logs, error codes, last-successful-sync, local backlog and retry. Reproduce offline→sync with synthetic data and verify no URLs/windows/tokens in logs. Do not deploy a new Collector/endpoint. **Gate:** sync failure diagnosis available, allowed-data register agreed. **[TC-029](../../specs/001-hosted-foundation/spec.md#tc-029)/032, DO-01/03.**

**Details and acceptance:** [OBS-CLIENT-001](../architecture/12-client-and-ai-observability.md). **Status:** NOT STARTED / NOT TESTED.

## Owners and gates

**Owner:** .NET lead + platform owner, sysadmins and QA; privacy owner must be appointed. **Gate:** no non-anonymised dumps in non-prod, old keys revoked, restore completed, established symptom, available evidence, leading hypotheses, confidence and RCA gaps recorded, baseline measured or scheduled with owner. Missing historical customer logs **do not block S1**. PII/secrets/restore remain mandatory P0 gates. Hosted S3 is blocked until ACK ID reconciliation, queue recovery after DB outage and alert delivery to on-call are proven in S2.

**Evidence:** risk log; secret rotation evidence (no published keys); restore report; anonymised benchmark; incident timeline. **Current status:** NOT RUN.
