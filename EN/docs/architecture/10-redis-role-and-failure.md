# Redis in both options: cache, quotas and failure behaviour

> **The key point first.** Redis is used for caching and limits, not as the only store of acknowledged events. It is more important to plan what happens when the cache fails.
>
> **Language:** English · [Russian edition](../../../RU/docs/architecture/10-redis-role-and-failure.md) · [Acronyms](../ABBREVIATIONS.md). All figures, hypotheses and constraints retain their original status.

> **Update after independent design reviews on 01.12.2026:** topology depends on the stage. Source of truth for AWS/on-prem resources: [ARCH-STAGES](11-stage-aware-architecture.md). **S0** existing Windows VMs, **S1** IAM/GHA/landing zone without runtime, **S2** Staging (2 AZ network, app/RDS Single-AZ) with Entra SAML Client VPN directly into staging VPC and single-node Redis, **S3** Prod AWS 2AZ + RDS/Redis HA and limited B2B cohort, **S4–S5** B2C and measured scaling. **TGW/Network account/Site-to-Site are optional** if no routing between multiple VPCs/office servers is needed. Infrastructure controls are PLANNED, not VERIFIED.

**Status:** design. Redis **is absent from actual S0**, only designed in S1, first appears in S2 staging; S3 has HA production. No future state is treated as deployed. **Candidate requirement:** Redis is mandatory in both topologies. Redis **is not** the source of truth for events or a substitute for the queue/MySQL.

## Role and correctness

1. **Tenant-scoped read cache:** hot daily activity aggregates, categories, results of permitted short reports. Keys must include tenant and representation version; TTL is bounded. Do not include PII, URLs/window titles in cache keys.
2. **Short-lived rate-limit counters and quotas** per tenant/agent, supplementing WAF/ingress; Redis must not be the only security gate.
3. **Transient data for repeatable computations**, when loss is acceptable. **Never use Redis locks as the sole exactly-once mechanism**, for durable ingestion or queue acknowledgement. SQL idempotency is enforced through transaction/unique constraint.

On cache miss, queries to MySQL use **bounded concurrency** so a widespread Redis failover does not become a second Monday incident. Cache invalidation after SQL commit, TTL + versioned keys during expand/migrate/contract. Redis cleared → history is not lost; UI degrades temporarily in a controlled way.

## A1 and B — self-hosted Redis OSS (B without paid managed services)

**Redis Open Source 8 under AGPLv3** (OSI-approved licence) on Linux; primary+replica in different failure domains and at least three independent Sentinel monitors (co-located with other VMs if necessary, without shared physical SPOF). TLS/ACL, memory limit, cache eviction policy, sparse diagnostic logs without PII, test failover and potential cache-write losses. **Redis 7.4 under RSALv2/SSPLv1 cannot automatically be called OSI OSS.** AGPL legal review is mandatory.

## A2 — paid Hybrid AWS

**Prod:** Amazon ElastiCache for Redis OSS, private subnets, at least primary + replica across two AZs, Multi-AZ automatic failover, TLS, encryption at rest, ACL/auth and security groups only for private app/worker. **Staging:** separate small single-node managed Redis cache, explicitly without HA. Validate node size/type by p95 payload, memory utilisation and hit rate; do not assume 100k registered users imply 100k connections.

```mermaid
flowchart TD
  WEB["Web API / tenant-aware reads"] -->|"GET cached aggregate"| REDIS[("Redis cache + rate counters\nTTL, per-tenant keys")]
  WEB -->|"Miss/timeout: bounded fallback"| DB[("MySQL authoritative events and aggregates")]
  CON["Consumer"] -->|"SQL commit"| DB
  CON -.->|"Invalidate/version cached aggregate"| REDIS
  IN["Ingestion"] -->|"Optional rate-limit counter"| REDIS
  IN -->|"Durable accepted batch"| Q[("SQS A2 / RabbitMQ A1/B — not Redis")]
  Q --> CON
```

## Errors, failure and security

- Failover/cache eviction does not cause loss of acknowledged events.
- When Redis fails, Web API uses guarded DB fallback, conservative limits or returns 503 rather than an unbounded stampede to MySQL.
- If Redis is unavailable, rate limiting uses a separate per-instance/WAF fail-safe; no bypass of tenant authorisation.
- A cache breach must not expose tenant data: private network, key isolation, minimal values, TTL, encryption.
- Redis is not a distributed consistency lock for order/commit; critical invariants are verified by MySQL.

## Redis Golden Signals

| Signal | Metrics |
| --- | --- |
| Latency | p95 Redis GET/SET latency, DB fallback latency |
| Traffic | operations/sec, connections, cache hit/miss |
| Errors | timeout, connection errors, failover, denied ACL |
| Saturation | memory, eviction/s, CPU, bandwidth, replication lag |

**Tests:** kill primary/failover, Redis empty/evictions, cache stampede and SQL connection guard, cross-tenant collision, repeat read after schema migration. **FinOps:** include prod Multi-AZ 2 nodes, staging node, data transfer, monitoring and possible cache backup.

**Licence:** [Redis 8 and AGPLv3](https://redis.io/legal/licenses/). **Note:** managed Redis does not satisfy OSS-only option B.
