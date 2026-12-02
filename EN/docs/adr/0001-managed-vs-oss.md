# ADR-0001. Two exercise options: A paid services (A1 Self-hosted, A2 Hybrid AWS) and B strict OSS

> **How to read this document.** This is an architecture decision record: A1 and A2 belong to paid option A; B means strictly open components without paid managed services.
>
> **Language:** English · [Russian edition](../../../RU/docs/adr/0001-managed-vs-oss.md) · [Acronyms](../ABBREVIATIONS.md).
>
> Statuses, exercise facts, hypotheses, calculations and technical constraints are preserved. Links to testable requirements point to the corresponding specification sections.

**Status:** PROPOSED — requires product-owner decision, actual budget and PoC. **Date:** 2026-12-01. **Original PDF, page 3:** A = paid cloud managed services and tools allowed; B = no paid licences/managed services, only OSS on own/rented VMs. Budget several thousand dollars/month, hosted B2B in six months and B2C within a year.

## Context

TempCore is a Windows Service combining ingest/web/AI, with unknown retry contract, shared MySQL and manual deployments. For the first B2B pilot, remediation of the customer MySQL incident, secrets/PII, backup/restore, separate event queue, CI and actual runbooks are particularly important. The former reversed numbering A=OSS/B=AWS **is superseded** in all active architecture documents.

## Decision: three implementations within the two PDF options

| Mode | Implementation | What is paid for | Residual risk |
| --- | --- | --- | --- |
| **A1 — Paid Self-hosted OSS** | Linux OS + OSS MySQL/RabbitMQ/Redis/HAProxy on **own VMs**, external professional services | VMs + contracted DBA/on-call/offsite backup/edge/monitoring (as selected) + external LLM API | HA and code quality remain ours; contracted SLA ≠ actual recovery |
| **A2 — Paid Hybrid AWS** (**recommended** for first pilot) | Dev/QA on legacy VMs, AWS Staging S2, AWS Prod S3 in separate account, RDS Multi-AZ/SQS/ElastiCache/EC2/GHA OIDC | Managed RDS/Redis/queue, cloud ops, WAF/security/LLM API, support | SQL saturation and PII/tenant leakage are not solved by AWS infrastructure alone; actual total unknown |
| **B — 100% OSS platform** | Linux on unmanaged own/rented VMs, RabbitMQ/MySQL/Redis OSS, OpenTofu/OSS CI/IdP/WAF, **own LLM inference with OSS model/runtime** | VMs, storage, traffic, staff, independent backups; **not paid licences or third-party managed services** | Linux/.NET portability, OSS model/hardware licensing, GPU/TCO, lack of on-call/DBA expertise |

**Recommend A2** only after S0 P0 security/backup/MySQL evidence, S1 minimal foundation, S2 staging load/idempotency/recovery tests and **confirmed estimate**, then S3 limited B2B production. If A2 fails budget, compare A1 contract-supported VMs, and B only after full Linux/OSS/AI inference PoC; do not present strict B as free and ready.

## Why A1 ≠ B even if both use the same OSS runtime

A1 **buys** part of the service and operations layer (DBA/backup/edge/LLM), while B commits to **providing each service itself** using OSS without paid managed dependencies. A1 can continue using the existing external LLM API; B **cannot** — self-hosted OSS model and inference are mandatory under a literal reading of "fully open source". AI models need more than open weights; validate the selected licence. For B, Terraform (new BUSL versions), TeamCity/Jira, GitHub Actions SaaS and Windows runtime are not permissible **mandatory** target dependencies. S0 legacy VMs do not become OSS by renaming; B begins migration.

**B revenue model (business, not infrastructure procurement):** paid support/SLA, migration and implementation, integrations, training, hosted freemium on own OSS servers. Sell services, **do not buy** managed runtime. If B also implies publishing TempCore source, the rights holder must authorise an OSS licence; the original PDF does not specify this. [Revenue models and constraints](../architecture/13-paid-options-and-oss-economics.md).

## What will be implemented at each stage

- **S0 (W1–2):** existing four VMs only, customer incident diagnosis in coordination with customer, secrets, customer dumps, off-host backup/restore.
- **S1 (W3–8):** A2 minimal AWS foundation/OIDC without app runtime; A1 paid support/VM Linux PoC; B Linux/CI/OpenTofu licences and AI feasibility.
- **S2 (M3–4):** A2 AWS staging: ALB/DB subnet group in two AZs, app/RDS Single-AZ and Redis single-node, SQS; A1 and B OSS staging on VMs (B also own LLM inference, A1 external LLM).
- **S3 (M5–6):** A2 AWS 2AZ hosted pilot; A1 own HA VMs + paid SLA; B own OSS HA VMs + self-hosted LLM. Only the verified selected architecture passes the gate.
- **S4–S5:** B2C beta cohorts and growth strictly by measured concurrency, capacity and cost; cells/DR via separate ADR, not by calendar.

## Acceptance conditions

1. No hosted launch without actual backup/restore, cleaning customer data on non-prod, secrets rotation and S2-tested burst/DB outage, ACK reconciliation, drain and alert scenarios. Missing historical RCA material does not block S1.
2. No promise of independent ingest without TempCore .NET PoC and proof of idempotency/backpressure/DB connection budget.
3. A2 requires a **new AWS Pricing Calculator** estimate including WAF/Cloudflare, Redis, LLM, security, Client VPN (if needed) and support, because illustrative S3 is already ≈$3.93k with contingency BEFORE some costs.
4. A1 requires contract/price for DBA/on-call/offsite backup and independent VM failure domains.
5. B requires licence-verified **complete OSS target**, self-hosted AI model inference, safe operations and TCO without hidden paid tools.

**Details:** [Comparison and revenue](../architecture/13-paid-options-and-oss-economics.md), [stage architecture](../architecture/11-stage-aware-architecture.md), [Incident IR-001](../architecture/01-incident-remediation.md), [FinOps](../finops/2026-12-cost-model.md), [SDD](../../specs/001-hosted-foundation/spec.md).
