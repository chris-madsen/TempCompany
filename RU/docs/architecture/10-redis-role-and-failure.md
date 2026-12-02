# Redis в обоих вариантах: кэш, квоты и поведение при отказах

> **Сначала о главном.** Redis нужен для кэша и ограничений, но не как единственное хранилище подтверждённых событий. Важнее продумать, что произойдёт при падении кэша.
>
> **Язык:** русский · [English edition](../../../EN/docs/architecture/10-redis-role-and-failure.md) · [Словарь сокращений](../ABBREVIATIONS.md). Все цифры, гипотезы и ограничения ниже сохраняют исходный статус.


> **Обновление после независимых design reviews 01.12.2026:** топология зависит от стадии. Источник истины о наличии AWS/on-prem ресурсов — [ARCH-STAGES](11-stage-aware-architecture.md). **S0** исходные Windows VM, **S1** IAM/GHA/landing zone без runtime, **S2** Staging (2 AZ network, app/RDS Single-AZ) с Client VPN Entra SAML напрямую в staging VPC и Redis single-node, **S3** Prod AWS 2AZ + RDS/Redis HA и ограниченная B2B cohort, **S4–S5** B2C и измеряемое масштабирование. **TGW/Network account/Site-to-Site необязательны**, если нет маршрутизации между несколькими VPC/офисными серверами. Инфраструктурные controls пока PLANNED, не VERIFIED.


**Статус:** проект. Redis **отсутствует в фактическом S0**, в S1 только проектируется, впервые появляется в S2 staging; в S3 — HA production. Ни одно следующее состояние не считается уже развернутым. **Требование кандидата:** Redis — обязательный компонент обеих топологий. Redis **не является** источником истины для событий или заменой очереди/MySQL.

## Роль и корректность

1. **Tenant-scoped read cache:** горячие агрегаты дневной активности, категории, результаты разрешённых кратких отчётов. Ключи должны включать tenant и версию представления; TTL ограничен. Не включать PII, URL/названия окон в cache key.
2. **Краткоживущие rate-limit counters и квоты** по tenant/agent в дополнение к WAF/ingress; Redis не должен быть единственным security gate.
3. **Transient data для повторяемых вычислений**, если потеря допустима. **Нельзя использовать Redis-lock как единственный механизм exactly-once**, durable ingestion или подтверждение очереди. SQL idempotency обеспечивается транзакцией/unique constraint.

При cache miss запрос в MySQL выполняется с **ограничением concurrency**, чтобы массовый Redis failover не превратился во второй Monday-incident. Cache invalidation после SQL commit, TTL + versioned keys при expand/migrate/contract. Redis очищен → история не потеряна; UI временно деградирует управляемо.

## A1 и B — self-hosted Redis OSS (B — без платных managed services)

**Redis Open Source 8 под AGPLv3** (OSI-approved версия лицензии) на Linux; primary+replica в разных failure domains и минимум три независимых Sentinel monitors (при необходимости совместно с другими VM, без общего физического SPOF). TLS/ACL, ограничение памяти, eviction policy под cache, редкие диагностические логи без PII, проверка failover и потенциальных потерь кэш-записей. **Redis 7.4 под RSALv2/SSPLv1 нельзя автоматически назвать OSI OSS.** Юридическая проверка AGPL обязательна.

## A2 — платный Hybrid AWS

**Prod:** Amazon ElastiCache for Redis OSS, private subnets, минимум primary + replica в двух AZ, Multi-AZ automatic failover, TLS, encryption at rest, ACL/auth и security groups только для private app/worker. **Staging:** отдельный небольшой одноузловой managed Redis cache, с явным отсутствием HA. Размер/тип узлов проверить по p95 payload, memory utilization и hit rate; не считать, что 100k зарегистрированных пользователей требуют 100k connections.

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

## Ошибки, отказ и безопасность

- Failover/cache eviction не ведёт к потере уже подтверждённых событий.
- При отказе Redis Web API использует guarded DB fallback, conservative limits или отвечает 503 вместо беспредельного stampede на MySQL.
- При отсутствии Redis rate limit включается отдельный per-instance/WAF fail-safe; не допускается обход tenant authorization.
- Утечка кэша не должна раскрывать tenant данные: private network, key isolation, минимальные значения, TTL, encryption.
- Redis не является распределённым замком консистентности для order/commit; критические инварианты проверяет MySQL.

## Golden Signals Redis

| Сигнал | Метрики |
| --- | --- |
| Latency | p95 Redis GET/SET latency, DB fallback latency |
| Traffic | operations/sec, connections, cache hit/miss |
| Errors | timeout, connection errors, failover, denied ACL |
| Saturation | memory, eviction/s, CPU, bandwidth, replication lag |

**Тесты:** kill primary/failover, Redis empty/evictions, cache stampede и SQL connection guard, cross-tenant collision, повторный read после миграции схемы. **FinOps:** учитывать prod multi-AZ 2 nodes, staging node, data transfer, monitoring и возможный backup cache.

**Лицензия:** [Redis 8 и AGPLv3](https://redis.io/legal/licenses/). **Примечание:** managed Redis не удовлетворяет OSS-only варианту B.
