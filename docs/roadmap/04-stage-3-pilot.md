# Стадия 3 — Hosted B2B Pilot (месяцы 5–6)

**Статус:** NOT STARTED · **Цель:** ограниченный клиентский hosted-production с понятным владельцем и проверяемым восстановлением. [Годовой план](00-year-plan.md).

## Deliverables

- [ ] Production AWS account: public ALB/WAF+TLS, EC2 Windows ASG минимум в двух AZ для stateless ingestion/web; private RDS MySQL Multi-AZ, SQS+DLQ, KMS/Secrets; Org CloudTrail/GuardDuty и строгий IAM. [AWS](../architecture/04-aws-accounts-and-terraform.md).
- [ ] Отдельный prod/app + production-стек с минимальными правами на DB, network boundaries, edge origin lock, per-tenant quotas, ограничение AI LLM payload/токенов.
- [ ] Release approval через GitHub Actions OIDC → staging → GitHub Environment production approval, immutable artifact, canary по нескольким B2B tenants, rollback кода, контроль совместимости schema и on-prem.
- [ ] On-call rota + владелец DB/инцидента + согласованные рабочие часы SLO; реальный алерт до человека, runbook, postmortem exercise.
- [ ] Backup/PITR drill, fault-injection MySQL 15–20 мин, прерывание compute, подтверждение event_id reconciliation, N-1 capacity. [IR-001](../architecture/01-incident-remediation.md).
- [ ] SAST/DAST/SCA/secret/IaC policy gate, GDPR/privacy review, AWS Well-Architected gap remediation и официальный WA Tool review при наличии workload. [WAFR](../architecture/07-aws-well-architected-review.md).
- [ ] Actual AWS Price Calculator + Cloudflare/WAF/GuardDuty/LLM budget, daily cost alerts, SLO dashboards, план расширения. [FinOps](../finops/2026-12-cost-model.md).

## Gate

**Владелец:** Product owner approves release; .NET/DevOps + privacy/security owner + QA submit evidence. **Успех:** отсутствуют неисправленные блокирующие P0 privacy/security/data-loss риски, подтверждены реальные RTO/RPO, пилот работает с включённым rollback/kill switch. **Нельзя:** мигрировать 200 компаний сразу или заявлять готовность B2C. **Статус:** NOT RUN.

**Pilot readiness дополнен:** Redis ElastiCache OSS primary/replica Multi-AZ в private subnets, AWS Client VPN SAML Entra staging-only, GitHub Actions cloud deploy и отдельный SQL CONTRACT gate, Golden Signals + SLO error budget, Redis-failover/DB stampede drill. FinOps-котировка должна учитывать Redis и Client VPN (≈$4 099/мес с резервом в иллюстративном расчёте; требуется approve).
