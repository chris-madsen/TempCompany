# REVIEW-CROSSWALK — замечания → архитектурные правки по стадиям

> **Сначала о главном.** Таблица связывает найденные замечания с конкретными архитектурными исправлениями и стадиями внедрения.
>
> **Язык:** русский · [English edition](../../../EN/docs/reviews/2026-12-01-remediation-crosswalk.md) · [Словарь сокращений](../ABBREVIATIONS.md). Исходные выводы и критерии оставлены без изменения.


> **ИСТОРИЧЕСКАЯ ВЕРСИЯ — маркировка A/B в этом файле устарела.** Актуально по исходному PDF: **A = платные сервисы (A1 Self-hosted OSS с paid support/backup/LLM, A2 Hybrid AWS)**; **B = strict OSS**, включая собственное OSS LLM inference. Для текущего решения использовать [ADR-0001](../adr/0001-managed-vs-oss.md), [ARCH-OPTIONS](../architecture/13-paid-options-and-oss-economics.md), [стадийный дизайн](../architecture/11-stage-aware-architecture.md). Исходные выводы ревью сохранены как исторические.

**Два независимых design-only прохода:** [AWS Well-Architected skill-guided](2026-12-01-aws-well-architected-design-pass.md), [BMAD 16-section checklist-guided](2026-12-01-bmad-infrastructure-checklist-pass.md). Дата: 2026-12-01. Контрольная версия до ревью: tree b c c e 5 8 3 2 (точный baseline SHA записан в обоих отчётах).

**Ключевая оговорка:** «DESIGN UPDATED» означает, что исправлена **документация будущего решения**. Это **не** означает deployment, WAFR compliance, тесты, работающий SLO или устранение реального инцидента. Критерии acceptance из [ARCH-STAGES](../architecture/11-stage-aware-architecture.md) остаются неисполненными до фактических подтверждений.

## Сверка замечаний AWS с исправлениями

| Finding | Design status | Что изменено | Осталось подтвердить |
| --- | --- | --- | --- |
| WA-01 Stage drift | **DESIGN UPDATED** | [ARCH-STAGES](../architecture/11-stage-aware-architecture.md), S0–S5 [roadmap](../roadmap/00-year-plan.md), [README](../../README.md) | Runtime inventory после каждого stage gate |
| WA-02 PII/secrets | **OPEN P0** | S0 запрет на переход без revoke/санитизации/backup; [S0 plan](../roadmap/01-stage-0-stabilize.md) | Реальные secret rotation / data deletion / restore tests |
| WA-03 PITR vs SQS ACK | **DESIGN CLARIFIED** | [ARCH-STAGES §5](../architecture/11-stage-aware-architecture.md), [IR-001](../architecture/01-incident-remediation.md) | Явный RPO contract + DR replay/proof в S2/S3 |
| WA-04 DB N−1/Redis | **GATED, UNVERIFIED** | S2/S3 N−1, connection budget и Redis failover gates | SQL perf, failover и cache stampede tests |
| WA-05 Capacity | **DESIGN CLARIFIED** | [Capacity model](../architecture/00-capacity-and-system-design-checklist.md) и B2C separate S4/S5 | Concurrent agents, batch p99, DB throughput реальные |
| WA-06 Cost overrun | **MODEL CORRECTED, OPEN** | [FinOps §0 stage costs](../finops/2026-12-cost-model.md) без раннего TGW | AWS Calculator / WAF / GuardDuty / LLM cost approval |
| WA-07 Account proliferation | **DESIGN UPDATED** | [AWS accounts by stage](../architecture/04-aws-accounts-and-terraform.md) | Bootstrap Org/permissions evidence |
| WA-08 Overdesigned VPN/TGW | **DESIGN UPDATED** | [Entra + Client VPN direct staging](../architecture/08-identity-and-vpn.md); TGW deferred | Real SAML group routing and negative prod-route tests |
| WA-09 Cloudflare origin bypass | **GATED, UNVERIFIED** | S3 Edge E1/E2 choice gate; [SEC-001](../architecture/06-security-devsecops.md) | Origin deny bypass and false-positive tests |
| WA-10 Redis stampede | **GATED, UNVERIFIED** | Redis in stage S2 and HA prod S3; [Redis failure](../architecture/10-redis-role-and-failure.md) | Redis fail/DB cap drill |
| WA-11 GHA release | **DESIGN UPDATED** | [CI/GHA + SQL](../architecture/09-github-actions-and-db-migrations.md): S1 identity, S2 staged release, S3 prod approval | OIDC trust/migration rollback evidence |
| WA-12 Sustainability | **DEFERRED** | S4/S5 rightsizing only on metrics | Real EC2/DB/retention baselines |
| WA-13 Team capacity | **GATED, OPEN** | S0/S3 owner/on-call/no-go explicit | Real product operator and sign-off |

## Сверка BMAD findings

| Finding | Design status | Исправление |
| --- | --- | --- |
| BM-01 Phase drift | **DESIGN UPDATED** | [ARCH-STAGES](../architecture/11-stage-aware-architecture.md): S0 as-is, S1 bootstrap, S2 single-AZ stage, S3 2AZ pilot, S4 beta, S5 measured expansion |
| BM-02 A/B naming | **DESIGN CLARIFIED** | Таблица internal A=OSS/B=Hybrid vs оригинальный PDF A=managed/B=OSS в [ARCH-STAGES §0](../architecture/11-stage-aware-architecture.md) и [README](../../README.md) |
| BM-03 Windows .NET portability | **GATED, OPEN** | S0/S1 PoC; отдельно blocking condition OSS-only |
| BM-04 TeamCity/GitHub Actions | **DESIGN UPDATED** | TeamCity on-prem; S1 GHA OIDC bootstrap; S2 stage release; S3 prod release |
| BM-05 Client VPN architecture | **DESIGN UPDATED** | S2 Client VPN in Staging VPC, site-to-site optional, IAM SSO separate |
| BM-06 Mandatory Redis | **DESIGN UPDATED** | Не в S0/S1; S2 single-node; S3 HA; не durable event log |
| BM-07 Expand/Contract | **GATED, OPEN** | S2 N−1/N and schema forward-compatibility, S3 separate CONTRACT approval |
| BM-08 OSS ops overload | **DESIGN CLARIFIED** | [OSS stages §7](../architecture/11-stage-aware-architecture.md), S3 no-go without independent fault domains and 24×7 ownership |
| BM-09 Pilot vs B2C | **DESIGN UPDATED** | S3 small B2B tenant cohort; S4 B2C beta; S5 only measured 100k active load |
| BM-10 Stage FinOps | **MODEL CORRECTED, OPEN** | [FinOps §0](../finops/2026-12-cost-model.md) S0=0 new AWS compute, S1=not estimated, S2≈$836, S3≈$3,145 base/$3,932 with reserve, B2C unknown |

## Важные итоговые ограничения

- **Нельзя утверждать, что дизайн прошёл формальную AWS WAFR**: AWS Well-Architected Tool, live BP inventory, AWS resource probes не выполнялись.
- **Нельзя утверждать, что «Alex из BMAD выполнил review»**: интерактивный BMAD workflow требует пользователя на каждом шаге; применён его публичный 16-раздельный checklist. Запуск двух внешних подагентов не заявляется.
- Два review **нашли частично совпадающие проблемы независимо на уровне методик**, но выводы сделаны одним ассистентом, не независимыми физическими командами.
- Продуктовый release и RPO / RTO требуют **внешнего owner approval**, которого нет.
- **S0 existing VM и S3 AWS prod** имеют совершенно разные восстановление/охват; отсутствие runtime в S1 — **плановое состояние**, а не «провал развертывания».

## Приоритет выполнения

**S0:** privacy/secret/backup/MySQL evidence. **S1:** IAM/GHA/Terraform baseline. **S2:** PoC/RDS/SQS/Redis/Client VPN, load/chaos, DAST. **S3:** развернуть HA prod только при price+security+owner approval. **S4:** B2C identity/cost quotas. **S5:** scaling/cells/DR только по реальным измерениям.

**Главные документы после исправления:** [Stage architecture](../architecture/11-stage-aware-architecture.md), [Year roadmap](../roadmap/00-year-plan.md), [FinOps](../finops/2026-12-cost-model.md).
