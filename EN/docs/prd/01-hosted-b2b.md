# PRD-01. First TempCompany hosted B2B release

> **The key point first.** Product requirements for the first hosted B2B release: what users can access, which data is allowed, and which risks block launch.
>
> **Language:** English · [Russian edition](../../../RU/docs/prd/01-hosted-b2b.md) · [Acronyms](../ABBREVIATIONS.md). All original decisions, calculations and unapproved assumptions below are preserved.

**Status:** draft requirements, for approval. **Source:** fictional Brokeree test.pdf, pages 1–3. **Related specification:** [TC-001—TC-009](../../specs/001-hosted-foundation/spec.md). **Date:** 2026-12-01.

## 1. Problem and business goal

TempCompany sells about 200 boxed B2B installations (~8,000 users total) but does not operate a centralised customer service. It must open a hosted B2B offering in ~6 months, preserve existing boxed delivery and establish a foundation for B2C targeting ~100,000 active users within a year. Today ingestion, dashboard and reports depend on one TempCore and MySQL. The Monday spike demonstrated joint failure of all three functions at one customer.

**Desired outcome:** limited hosted B2B pilot with measurable ingestion availability, controlled operations and secure data. This is **not** a requirement to move all 200 current customers to cloud.

## 2. Participants and user value

| Participant | Need |
| --- | --- |
| Organisation administrator | Launch hosted without own infrastructure; control access to company data. |
| Employee with desktop agent | Reliably synchronise activity, including backlog from network failure. |
| Web dashboard user | View own data and completed AI reports without affecting other organisations. |
| Product owner | Start B2B sales without unacceptable expense and establish a path to B2C. |
| Operations engineer | Understand ingestion health and impact of load before total failure. |

## 3. First release scope

**P0:** Redis for tenant-scoped reads and short-lived quotas (not source of truth), safe SQL fallback, N−1/N compatible MySQL migrations. Batch ingestion, authentication and tenant identification, durable acknowledgement, safe retries, persistent buffering, event storage, web access, background report generation, tenant isolation and basic protection of sensitive data.

**P1:** compatibility with boxed delivery branch, controlled pilot expansion, preparation for B2C pricing and quotas without commercial billing implementation.

**Out of scope:** custom payment service, full monolith refactoring, replacing MySQL without measurement, own LLM model, mass migration of 200 installations.

## 4. User stories and criteria

| ID | Story | Verifiable outcome |
| --- | --- | --- |
| [TC-001](../../specs/001-hosted-foundation/spec.md#tc-001) | As a desktop agent, I want to send a batch so that activity is accepted by cloud service. | Invalid identity/access rejected; authorised batch passes validation and tenant authorisation. |
| [TC-002](../../specs/001-hosted-foundation/spec.md#tc-002) | As an agent, I want acknowledgement only after persistence so I can retry correctly. | No successful response before durable persistence; on queue failure client receives failure, not false success. |
| [TC-003](../../specs/001-hosted-foundation/spec.md#tc-003) | As a user, I want to retry delivery after network loss without duplicates. | Retrying same batch/event does not add duplicate DB records. |
| [TC-004](../../specs/001-hosted-foundation/spec.md#tc-004) | As a user, I want my history and reports. | Viewing own data works; access to other tenants denied. |
| [TC-005](../../specs/001-hosted-foundation/spec.md#tc-005) | As a user, I want an evening AI report to analyse my day. | Background work does not block HTTP ingestion; LLM errors do not bring down dashboard. |
| [TC-006](../../specs/001-hosted-foundation/spec.md#tc-006) | As an operator, I want to survive short MySQL failure without losing accepted messages. | Messages accumulate in a resource-bounded queue and are processed after DB recovery. |
| [TC-007](../../specs/001-hosted-foundation/spec.md#tc-007) | As an organisation administrator, I want data isolation so employees of another company cannot see it. | Tenant check on reads, writes and background processing. |
| [TC-008](../../specs/001-hosted-foundation/spec.md#tc-008) | As product owner, I want a small pilot to verify readiness before mass launch. | Explicit entry/exit control and ability to stop expansion. |
| [TC-009](../../specs/001-hosted-foundation/spec.md#tc-009) | As owner of boxed product, I want not to break existing delivery. | Agreed contract and on-prem release compatibility scenarios verified. |

Detailed Given/When/Then scenarios: [SDD specification](../../specs/001-hosted-foundation/spec.md).

## 5. Non-functional constraints and unknowns

**Original exercise facts:** batches approximately every 30 seconds in working hours; estimate 1 million events/hour at peak for 100,000 users; six-month launch; infrastructure and tools budget several thousand dollars/month; customer activity data (windows, URLs, timings).

**Proposed, not accepted targets:** 99.9% ingestion availability during agreed working hours; RTO ≤1h; DB RPO ≤15 min. No promise of zero loss during regional disaster. Ingestion acknowledged after durable persistence; if persistence impossible return error and agent must retry (current agent behaviour unknown and requires verification).

**Critical questions:** actual concurrent RPS and batch size; acceptable delay before events appear in dashboard; retention; sensitive data types; local agent buffer persistence guarantees; ability to modify TempCore and clients; whether LLM calls count towards budget. See [question register](../QUESTIONS.md).

## 6. Outcome metrics

- Proportion of successfully and honestly acknowledged batches, retry delivery percentage, duplicate fraction in final DB.
- p95/p99 acknowledgement latency (threshold defined by tests).
- Oldest queue message age, DLQ message share, backlog processing rate.
- Number of incidents with complete ingestion failure, cost per tenant and per thousand events.
- Separate SLA for ingestion, history reads and AI report readiness.

## 7. Release conditions and evidence boundaries

Pilot begins after demonstrating tests [TC-001](../../specs/001-hosted-foundation/spec.md#tc-001)—[TC-009](../../specs/001-hosted-foundation/spec.md#tc-009), recovery after MySQL failure and tenant isolation. "Test passed" means **actual execution record with data, date and environment**; current documentation is not evidence of completion. Load checks include 1 million events/hour and separate short burst; RPS derived from actual batch/concurrency, not events per hour.

**Owner decision:** NOT RECEIVED. Proposed values must be approved before implementation.

**Clarified operational dependencies:** GitHub Actions + OIDC for cloud CI/CD, Microsoft Entra ID SAML for AWS Client VPN (engineering access only in staging; Site-to-Site IPsec does not use SAML), Redis OSS/ElastiCache. Verifiable observability model using four Golden Signals and error-budget gates. Detailed technical solutions: [VPN](../architecture/08-identity-and-vpn.md), [CI/CD and SQL](../architecture/09-github-actions-and-db-migrations.md), [Redis](../architecture/10-redis-role-and-failure.md), [Golden Signals](../architecture/05-observability-autoscaling.md).

## 8. Desktop agent diagnostics as auxiliary functionality (proposal)

**Not a fact of the original exercise:** product team must separately approve minimal agent diagnostics contract. It helps distinguish "agent sent nothing" from "ingestion did not accept" and "consumer did not write", but **does not** expand monitoring of user behaviour. For S3 B2B pilot, technical sync errors, local queue age, version and last successful send time suffice; raw URLs/windows/screenshots in telemetry prohibited by default. Activity Tracking continues working when diagnostic path fails.

**Related acceptance:** [TC-029, TC-030, TC-032](../../specs/001-hosted-foundation/spec.md). **Design:** [client observability and S0–S5 stages](../architecture/12-client-and-ai-observability.md). **Owner/privacy decision:** NOT RECEIVED.

## 9. Commercial options and B2B/B2C sequence (architecture proposal)

**Original PDF:** A = paid managed services and tools allowed; B = fully OSS without paid licences/managed components, all on own/rented VMs. [A1/A2/B comparison](../architecture/13-paid-options-and-oss-economics.md): **A1** self-hosted OSS runtime + paid DBA/on-call/offsite backup/edge and external LLM, **A2** Hybrid AWS managed and external LLM, **B** self-operated OSS VM and **own OSS LLM inference**. No previous A=OSS/B=AWS reversals.

**S0** still existing customer incident and 4 internal VMs; **S1** PoC/CI/identity; **S2** alternative staging; **S3** small hosted B2B pilot of selected option; **S4/S5** freemium B2C only with approval and measured capacity.

**B monetisation is a hypothesis, not a customer requirement:** support tiers, migration/setup, training/integrations, paid B2C plan and self-operated hosted services. Customer support payments do not permit consumption of third-party managed DB/LLM in strict B. If OSS implies publishing TempCore, rights-holder agreement and selected OSS licence are needed. [Acceptance TC-033/034](../../specs/001-hosted-foundation/spec.md). Sales volume and prices are unconfirmed.
