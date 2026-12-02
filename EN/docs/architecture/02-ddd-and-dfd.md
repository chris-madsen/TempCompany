# Domain boundaries (DDD), C4 and data flows (DFD)

> **The key point first.** DDD helps separate responsibility for data and business rules; DFD shows where data flows and where trust boundaries are crossed. They are different tools.
>
> **Language:** English · [Russian edition](../../../RU/docs/architecture/02-ddd-and-dfd.md) · [Acronyms](../ABBREVIATIONS.md). Technical calculations and open questions below retain their original values.

**Status:** proposed design, not description of existing code. **Source:** Brokeree exercise, pp. 1–3. **Related documents:** [IR-001](01-incident-remediation.md), [hosting options](03-variants-selfhosted-hybrid.md), [SDD](../../specs/001-hosted-foundation/spec.md).

## 1. Where DDD helps and where it is unnecessary

**Apply DDD to domain boundaries and code responsibilities**: who owns activity events, organisation policy, categorisation and AI reports. DDD does **not** by itself explain VPCs, AWS accounts or VPN. Use C4 Deployment, AWS diagrams and DFD for those. At this stage — **logical bounded contexts within a modular monolith**, not necessarily separate microservices. Extracting ingestion and worker processes requires changes to TempCore and a separate PoC.

### Proposed bounded contexts

| Context | Purpose | Owns data / rule | Boundary |
| --- | --- | --- | --- |
| **Tenant & Access** (generic) | Corporate tenant, membership, operation access | User/agent relationship to tenant, roles | Server identifies tenant from token; do not trust payload field |
| **Activity Collection** (supporting) | Receipt and acknowledgement of batches | Agent contract, validation, idempotency key, acceptance fact | Returns durable ACK **without promising** a generated report |
| **Activity Ledger** (supporting) | Maintain verifiable activity history | Raw events, sequence/timestamp, deduplication, retention | Receives events asynchronously, owns SQL writes |
| **Insights & Categorization** (core) | Business-relevant categorisation and aggregates | Categories, time rules, aggregates, classification version | Does not own receipt from agents |
| **AI Reports** (core) | Workday summary, overtime detection | Report requests/state, templates, LLM quotas | Depends on external LLM but does not block ingestion |
| **Subscription & Quotas** (future / generic) | B2C freemium and limits | Usage policy, plan limits | Do not implement full billing in hosted B2B pilot |

**Ubiquitous language:** Tenant, Desktop Agent, Activity Event, Batch, Activity Report, Hosted Pilot. See [glossary](../GLOSSARY.md). Context names are proposals; we have not seen exact boundaries of original TempCore code.

### Where process boundaries lie

Three deployable workloads are recommended after refactoring:
1. **Ingestion:** small stateless HTTP process, server-side tenant binding, limits, durable queue.
2. **Web / TempCore:** dashboard and read API, minimal DB connections; honest limited degradation if DB is unavailable.
3. **Consumers + AI workers:** asynchronous writes and reports, separate limits and health checks.

These are **technical deployment boundaries**, not mandatory mapping of "1 bounded context = 1 microservice". Shared domain-model library can be retained while independently scaling processes.

## 2. C4 Context — external participants

```mermaid
flowchart LR
  USER["Employee / User"] --> DESK["Desktop agent"]
  USER --> WEB["Web dashboard"]
  ADMIN["Organisation administrator"] --> WEB
  DESK -->|HTTPS: events| SYS["Hosted TempCompany"]
  WEB -->|HTTPS: reads| SYS
  SYS -->|Summarisation request without unnecessary PII| LLM["External LLM API"]
  OPS["DevOps / .NET / On-call"] -->|Diagnostics, deployment, incident response| SYS
```

## 3. DFD Level 0 — data and trust boundaries

```mermaid
flowchart LR
  subgraph OUT["External world — untrusted network"]
    A["E1: Desktop agent"]
    U["E2: Web dashboard user"]
    L["E3: External LLM API"]
  end
  subgraph TRUST["Trusted hosted environment — tenant and service identity boundary"]
    P1["P1: Authorisation / ingestion"]
    Q[("D1: Durable queue")]
    P2["P2: Deduplication / write"]
    DB[("D2: MySQL activity / reports")]
    P3["P3: Web read API"]
    CACHE[("D4: Redis cache / short-lived quotas")]
    P4["P4: AI Report Job"]
    BK[("D3: Backup / archive")]
  end
  A -->|"T1: TLS; token, batch, event IDs, windows/URLs"| P1
  P1 -->|"T2: verified tenant + durable write"| Q
  Q -->|"T3: at-least-once"| P2
  P2 -->|"T4: SQL commit"| DB
  U -->|"T5: TLS + user session"| P3
  P3 -->|"Tenant-scoped read cache"| CACHE
  CACHE -.->|"cache miss/timeout → bounded DB fallback"| DB
  P3 -->|"Authoritative tenant-scoped reads"| DB
  DB -->|"T6: permitted minimised data"| P4
  P4 -->|"T7: external API, privacy boundary"| L
  L -->|"T8: report text"| P4
  P4 --> DB
  DB -.->|"Encryption / retention"| BK
```

**T7 is the most dangerous privacy boundary:** URLs and window titles may contain personal, commercial and confidential data. Sending full non-anonymised events to external LLM **is not automatically permitted**. Require legal basis, payload minimisation, DPA/retention terms, provider region, owner approval; otherwise AI job must not run or must use safe aggregation.

## 4. DFD Level 1 — two important failure scenarios

```mermaid
sequenceDiagram
    participant A as Desktop Agent
    participant I as Ingestion
    participant Q as Durable Queue
    participant C as Consumer
    participant M as MySQL
    A->>I: Batch(idempotency key)
    I->>I: Auth, tenant binding, size/quota
    I->>Q: Save(batch)
    alt Durable save confirmed
      Q-->>I: ACK
      I-->>A: 202 Accepted (ingested, not processed)
      Q->>C: Deliver(batch)
      C->>M: Atomic insert/upsert
      alt SQL commit succeeded
        M-->>C: Commit
        C-->>Q: Delete/ACK message
      else DB unavailable
        M--xC: Timeout / error
        C->>C: Backoff and retain message
        Q->>C: Retry later
      end
    else Queue refused or unreachable
      Q--xI: Failure
      I-->>A: Non-2xx, Retry-After (if possible)
    end
```

**ACK contract cannot be assumed to exist:** today the agent and TempCore are one boxed product; verify agent retries with same ID without breaking ordering and local persistence.

## 5. Information assets and risk zones

| Asset / transition | Risk | Control |
| --- | --- | --- |
| Desktop agent → ingress | Tenant spoofing, flood, replay | mTLS/token (choose based on actual agent), server tenant binding, rate/batch limits, idempotency |
| Queue → SQL | Duplicates, wrong order, poison message | Uniqueness constraint, bounded consumers, DLQ, lag monitoring |
| DB → web | Cross-organisation exposure | Tenant-scoped queries and negative integration tests |
| DB → LLM | PII/trade-secret leak | Minimisation, permissions, provider and logging controls |
| DB → backup/archive | Long-lived confidential data | Encryption, keys, separate failure domain, retention/deletion policy |
| Production → Dev/QA | Leakage through real dumps | Synthetic or verified anonymisation only; no key copies |
| Cloud ↔ office via VPN | Lateral movement and isolation bypass | Route segmentation, firewall, short-lived identity, deny prod route by default |

### Redis as infrastructure read model, not bounded context

Redis is not an independent domain context. Insights/Activity Ledger remains owner of truth in MySQL, while Redis stores tenant-scoped short-lived aggregates with TTL, versioned keys and invalidation after SQL commit. On Redis failure SQL access is bounded by concurrency and circuit breaker, otherwise cache stampede reproduces Monday connection exhaustion. Neither ACK, idempotency nor durable DLQ depends on Redis.

**Cloud CI/CD:** GitHub Actions OIDC in AWS, on-prem TeamCity for self-service deployment/rollback of existing Dev/QA/Demo from S1. **DB contracts:** Expand/Migrate/Switch/Contract with N−1/N compatibility is a separate infrastructure/data acceptance gate. [Implementation document](09-github-actions-and-db-migrations.md).

## 6. What we deliberately do not design

No justification for Service Mesh, Kafka, Event Sourcing, separate platform microservices team or distributed GraphQL. Without actual SQL profile and RPS, increasing components increases operations risk. DDD helps name ownership and contract, but **is not a goal in itself**.

**Open questions:** exact .NET TempCore and agent contract, client versions, GDPR/retention, allowed LLM payload, actual tenant isolation model. Proposed contexts are DRAFT.

## 7. DDD boundary for technical diagnostics (not a new business context)

**Desktop diagnostics and GenAI telemetry are a cross-cutting infrastructure concern**, not another Activity Ledger domain log. They must not be used to reconstruct user activity history, billable business logic or employee behaviour monitoring.

**Two DFD streams:** business data Desktop Agent → Ingestion → Queue → MySQL; separately bounded technical errors and aggregates Desktop Agent → Diagnostics API → private Collector → Metrics/Logs/Traces. In server AI Reports instrument provider/model/tokens/cost; raw prompts/outputs prohibited by default. Correlation via stable batch_id and safe trace context does not grant access rights.

**Actual diagrams, S0–S5 and acceptance:** [OBS-CLIENT-001](12-client-and-ai-observability.md), [SDD TC-029—032](../../specs/001-hosted-foundation/spec.md). **No client AI reasoning/tool traces:** local LLM is not specified in the original exercise.
