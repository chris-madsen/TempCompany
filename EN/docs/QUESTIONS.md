# Register of questions and recommended decisions — GrillMe adaptation

> **How to read this document.** Questions to the interviewer are separated from the architect's preliminary answers. Assumptions are not presented as customer decisions.
>
> **Language:** English · [Russian edition](../../RU/docs/QUESTIONS.md) · [Acronyms](ABBREVIATIONS.md).
>
> Statuses, exercise facts, hypotheses, calculations and technical constraints are preserved. Links to testable requirements point to the corresponding specification sections.

**Status of this entire document:** answers are recommended by the architect but **not confirmed by the owner**. **Source:** the fictional Brokeree exercise; there will be no further answers from TempCompany. Based on the "decision tree → question frontier" technique from [grilling](https://github.com/chris-madsen/Hybrid-RAG/blob/main/.agents/skills/grilling/SKILL.md) and glossary/ADR rules from [domain-modeling](https://github.com/chris-madsen/Hybrid-RAG/blob/main/.agents/skills/domain-modeling/SKILL.md).

> In original GrillMe, the user answers the next round and the tree then expands. Here the customer is fictional, so **we do not present recommended answers as actual agreement**. This is documentation of a preparatory session, not a completed interactive session or approval gate.

## Round 1 — decisions without preliminary dependencies

| ID | Question | Recommended answer ("yes" confirms) | If no |
| --- | --- | --- | --- |
| Q-01 | Start with limited hosted B2B, not mass B2C? | **Yes:** pilot in ~6 months, B2C is the next scaling stage. | Full B2C immediately increases risk and requires billing, support and other non-functional requirements. |
| Q-02 | Is it permissible to gradually modify TempCore source? | **Yes:** first separate ingestion and background jobs, preserve delivery compatibility. | Failure isolation may be unattainable; reconsider availability targets. |
| Q-03 | Must the system not acknowledge events before durable write? | **Yes:** successful response only after durable persistence. | Need a contract for acceptable event loss and agent responsibilities. |
| Q-04 | Treat direct LLM cost as outside infrastructure limit? | **Yes, provisionally:** ~$4k/month budget used as infrastructure envelope; account for LLM separately. | Hard AI limits and revised freemium economics needed before service selection. |
| Q-05 | May the pilot use managed cloud services? | **Yes — option A2 (Hybrid AWS):** prioritise lower operating burden; GH Actions/OIDC, Client VPN Entra SAML, ElastiCache Redis. | A1 (paid Self-hosted OSS) can buy DBA/backup/edge/LLM support; B (strict OSS) operates DB/RabbitMQ/Redis and OSS AI inference itself; both require Linux PoC. |

## Round 2 — questions after adopting the basic model

| ID | Depends on | Question | Recommendation / risk |
| --- | --- | --- | --- |
| Q-06 | Q-01, Q-03 | Fraction of concurrent agents, p95 batch size and burst RPS? | **Unknown**. Measure; 1 million events/h is not 278 HTTP RPS. |
| Q-07 | Q-03 | Is strict global ordering required? | Assume ordering only within one agent by sequence/timestamp; if global ordering required, change queue and processors. |
| Q-08 | Q-01, Q-04 | Where may customer data be stored, for how many months, and which categories must be minimised? | **Unknown**. Do not substitute a specific period for GDPR; EU is only a provisional hypothesis. |
| Q-09 | Q-01, Q-02 | How separate are web, ingestion and AI in code and client contracts? | **Unknown**. Need PoC; do not promise separation through VM configuration alone. |
| Q-10 | Q-01, Q-03 | Target SLO, RTO, RPO and customer working hours? | Propose ingestion SLO 99.9%, RTO ≤1h, DB RPO ≤15 min, but **UNKNOWN** until consequences and budget verified. |
| Q-11 | Q-05, Q-02 | Does .NET Windows Service work on Linux? | **Unknown**. Dependency audit/PoC before promising OSS-only Linux. |
| Q-12 | Q-01 | Who authorises release, owns DB schema and receives night alert? | Responsibility map proposed; particular people and rotations **UNKNOWN**. |
| Q-13 | Q-03, Q-10 | Is backup/PITR sufficient if queue deletes processed events? | **Not for strict zero-loss**. If zero-loss after DR is required, add independent journal/archive or renegotiate guarantee. |
| Q-14 | Q-02, Q-05 | Minimum team readiness for CI/CD, migrations and on-call? | **Unknown**. Run restore/deploy/incident exercise; formal hiring plan not proposed. |

## Decision tree and status

~~~text
PILOT B2B (Q-01) [PROPOSED]
├── TempCore modifiability (Q-02) [NOT CONFIRMED]
│   ├── Ingestion / AI jobs contract (Q-09) [UNKNOWN]
│   └── Linux compatibility (Q-11) [UNKNOWN]
├── Acknowledgement semantics (Q-03) [PROPOSED]
│   ├── Load and batch sizes (Q-06) [UNKNOWN]
│   ├── Event ordering (Q-07) [PROPOSED]
│   └── DR after queue deletion (Q-13) [DECISION NOT MADE]
├── LLM and hosted budget (Q-04) [PROPOSED]
│   └── Residency, retention, privacy (Q-08) [UNKNOWN]
└── Platform A/B (Q-05) [OPTION B RECOMMENDED]
    ├── RTO/RPO/SLO (Q-10) [NOT CONFIRMED]
    ├── Owner and on-call (Q-12) [NOT APPOINTED]
    └── Operational readiness (Q-14) [NOT VERIFIED]
~~~

## Additional decisions at the candidate's request

- **Q-15 — Client VPN:** use AWS Client VPN with Microsoft Entra ID SAML for people; Site-to-Site IPsec does not support SAML and remains optional.
- **Q-16 — CI/CD:** GitHub Actions + GitHub Environments + OIDC for staging/prod AWS, local TeamCity may remain for Dev/QA.
- **Q-17 — Redis:** mandatory in both options, as cache/quotas, not source of truth.
- **Q-18 — MySQL migrations:** mandatory N−1/N compatibility, expand/migrate/switch/contract, separate contract gate.
- **Q-19 — Golden Signals:** measure all four with SLO and burn-rate alerts, plus cache/queue/DB-specific metrics.

**Terminology:** A = paid services (**A1 Self-hosted OSS with paid support/backup/LLM, A2 Hybrid AWS**), B = strict OSS on unmanaged VMs, including OSS CI/OpenTofu and local LLM inference. This matches the PDF; B support/migration/training business model is a hypothesis. [Comparison](architecture/13-paid-options-and-oss-economics.md).

## Approach within the exercise

Instead of requesting answers from the fictional interviewer, identify **what is assumed for the demonstration architecture** and what is **UNKNOWN** and should be part of actual discovery/PoC. In any case the current documents are modelling outputs, not approval issued by the owner.

**Critical blockers for a real project:** Q-02, Q-06, Q-08, Q-09, Q-10, Q-11, Q-12, Q-13. Their absence does not prevent defending an educational design, but prohibits claiming production readiness.
