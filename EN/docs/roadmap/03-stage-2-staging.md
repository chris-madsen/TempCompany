# Stage 2 — Architecture & Staging (A1/A2/B) (months 3–4)

> **The key point first.** Staging tests new ingestion, storage, diagnostics and security paths with synthetic data before production.
>
> **Language:** English · [Russian edition](../../../RU/docs/roadmap/03-stage-2-staging.md) · [Acronyms](../ABBREVIATIONS.md). Test intent and original constraints are unchanged.

**Status:** NOT STARTED · **Goal:** prove architecture under load and failures before hosted launch. [Year plan](00-year-plan.md).

## Actual stage architecture

**The only AWS runtime is Staging**, for synthetic data and testing. Entra ID SAML / AWS Client VPN is located **directly in the Staging account** using VPC subnet association, **without mandatory TGW**. Site-to-Site IPsec is needed only for private on-prem VM routing and designed separately. Production VPC/RDS/ASG/SLA **do not exist yet**. [ARCH-STAGES §4](../architecture/11-stage-aware-architecture.md). For HA rehearsal use a separate temporary prod-like profile; do not present Single-AZ as HA.

## A1 / A2 / B branches at this stage

**A1/A2/B path:** **A1** — staging Linux VMs with OSS MySQL/RabbitMQ/Redis and paid-service backup/DBA/external LLM; **A2** — AWS staging described below (2 AZ network, app/RDS Single-AZ) with SQS/RDS/Redis and optional Entra Client VPN; **B** — staging OSS Linux VMs with RabbitMQ/MySQL/Redis, **OpenTofu/OSS CI/IdP**, and separate benchmark of **own OSS LLM model serving** for latency, quality, TCO and licence. No stage is declared production. [Matrix](../architecture/13-paid-options-and-oss-economics.md).

## Deliverables

- [ ] Separate ingestion from web/AI at process level with PoC and Windows desktop agent / on-prem TempCore compatibility test.
- [ ] **AWS staging: 2 AZ network, app/RDS Single-AZ (not HA):** ALB/private Windows EC2 ingestion/web PoC, durable SQS/DLQ, bounded consumers, RDS MySQL Single-AZ and Redis OSS single-node. Idempotency + server-validated tenant binding. [DFD](../architecture/02-ddd-and-dfd.md).
- [ ] Measure ack p50/p95/p99, attempts/duplicates, AWS network traffic, actual batch distribution, SQL inserts/locks/connection pool.
- [ ] Load: 1 million events/h, separate ~2,000/10,000 batches/s stress bursts, queue and consumer drain during DB down 15–20 min; N-1 test if applicable. [CAP-001](../architecture/00-capacity-and-system-design-checklist.md).
- [ ] Set ingress ASG scaling by RequestCountPerTarget/validated batches/s and consumers by backlog per worker, with DB connection limits, based on benchmark. [OBS-001](../architecture/05-observability-autoscaling.md).
- [ ] Test Cloudflare WAF **or** AWS WAF on ALB in staging, origin bypass/agent 429 without CAPTCHA; OWASP ZAP DAST in staging + negative tenant tests. [SEC-001](../architecture/06-security-devsecops.md).
- [ ] Verify encrypted backups/restore and C# security policies, CI evidence reports.

## Client and GenAI observability — stage 03

**S2: AWS staging only, synthetic data.** Behind the existing ALB, authenticated `/api/diagnostics` + private OTel collector (not public OTLP). Test client attempt→ingress→SQS→consumer→MySQL, retry/span link, invalid traceparent, flood, PII redaction, collector outage. GenAI server spans: model, latency, errors, tokens, cost without raw prompts. **Gate:** DO-01—DO-06, initial cost-per-agent estimate; do not promise staging HA. **[TC-029](../../specs/001-hosted-foundation/spec.md#tc-029)—032.**

**Details and acceptance:** [OBS-CLIENT-001](../architecture/12-client-and-ai-observability.md). **Status:** NOT STARTED / NOT TESTED.

## Gate

**Owner:** .NET lead/QA/DevOps. **Success:** ACK only after durability; no duplicates on retries; correct errors when queue unavailable; no loss of acknowledged events in agreed test; test runs on agreed AWS Staging, without substituting target platform. SQL + telemetry + alerts demonstrated. **If unsuccessful:** no prod. **Status:** NOT RUN.

**Added:** staging gets ElastiCache Redis OSS single-node cache/quotas (not source of truth), Redis cache loss/TTL tests, bounded MySQL fallback; GitHub Actions OIDC staging deployment, N−1/N backward compatibility DB migration matrix, Golden Signals charts for ingestion/web/queue/MySQL/Redis/AI. [Redis](../architecture/10-redis-role-and-failure.md), [CI and migrations](../architecture/09-github-actions-and-db-migrations.md).

**A2 topology gate:** ALB and private RDS subnet group cover two AZs; app EC2/RDS remain single-instance, Redis single-node. No second app/standby just for the diagram. Verify IaC subnet IDs/AZ. **[TC-036](../../specs/001-hosted-foundation/spec.md#tc-036), S2→S3:** reproducible burst + MySQL down 15–20 min, reconcile ACK IDs with MySQL after recovery, no duplicates in the test, drain to threshold and alert designated on-call; historical RCA uncertainty neither replaces nor blocks these checks. NOT RUN.
