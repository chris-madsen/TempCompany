# REVIEW-WA-2026-12-01 — AWS Well-Architected: независимый design-only проход

> **Сначала о главном.** Архитектурный ревью не означает, что инфраструктура уже проверена в AWS. Здесь сохранены найденные риски и границы доказательства.
>
> **Язык:** русский · [English edition](../../../EN/docs/reviews/2026-12-01-aws-well-architected-design-pass.md) · [Словарь сокращений](../ABBREVIATIONS.md). Исходные выводы и критерии оставлены без изменения.


> **ИСТОРИЧЕСКАЯ ВЕРСИЯ — маркировка A/B в этом файле устарела.** Актуально по исходному PDF: **A = платные сервисы (A1 Self-hosted OSS с paid support/backup/LLM, A2 Hybrid AWS)**; **B = strict OSS**, включая собственное OSS LLM inference. Для текущего решения использовать [ADR-0001](../adr/0001-managed-vs-oss.md), [ARCH-OPTIONS](../architecture/13-paid-options-and-oss-economics.md), [стадийный дизайн](../architecture/11-stage-aware-architecture.md). Исходные выводы ревью сохранены как исторические.

**Объект:** https://github.com/chris-madsen/TempCompany, baseline tree \`bcce5832d9ca2c813aa3ef64124ee6df085ef082\` до правок. **Метод:** применён порядок discovery, evidence и проверки рисков из [AWS Agent Toolkit / aws-well-architected-review](https://github.com/aws/agent-toolkit-for-aws/tree/main/skills/core-skills/aws-well-architected-review). **Честное ограничение:** это самостоятельное review *по процедурам скилла*, **не запуск внешнего AWS-агента**, не полная формальная WAFR (нет чтения всех BP, inventory/ledger и AWS workload). Официальный AWS Well-Architected Tool **не запускался**, AWS/IaC код и live measurements отсутствуют. Все оценки относятся к **проекту**, а не к реально включённым AWS-сервисам.

**Scope:** Hybrid AWS, пересечения с Self-hosted, все 6 pillars + foundation, B2B M5–6 и B2C M7–12, предыдущие стадии как состояния миграции. Содержание исходного тестового PDF — источник фактов, будущие сервисы в Markdown — гипотезы. **Никаких PASS для deployed controls.**

## Вывод

Архитектурный принцип ingest → durable queue → bounded idempotent consumer → RDS обоснован, но решение пока не готово к утверждению: **расчётная нагрузка неоднозначна**, общая смета превышает ожидаемый верхний бюджет и не включает все компоненты, а проект в ранней стадии показывает сеть/сервисы, которые ещё не могут существовать. **Critical:** небезопасные dumps и secrets в исходной системе; **High:** заявленный B2B pilot без проверенного SQL/queue recovery и реальной цены владения.

## Findings (доказательство = документ, не runtime)

| ID | Pillar | Sev | Доказательство / дефект | Исправление и стадия |
| --- | --- | --- | --- | --- |
| WA-01 | Operational Excellence | High | [roadmap/02-stage-1-foundation](../roadmap/02-stage-1-foundation.md): S1 объявляет production/staging/account topology и all-complete alarms при отсутствии работающего workload | Разделить bootstrap, stage и prod gates. Stage1 только landing-zone/CI/diagnostics; S2 stage, S3 prod |
| WA-02 | Security | Critical | [original test PDF](../archive/2026-12-01-full-design.md), [IR-001](../architecture/01-incident-remediation.md): реальные dumps на non-prod и ключи в appsettings; проектные меры не равно исправление | S0 rotate/revoke, sanitization, restore evidence; release blocker |
| WA-03 | Reliability | High | [incident](../architecture/01-incident-remediation.md): SQS delete после SQL commit; восстановление MySQL из устаревшего PITR может нарушить подтверждённую доставку | Явный контракт RPO и независимый replay log или acknowledged data-loss allowance; S2 tests → S3 gate |
| WA-04 | Reliability | High | [A/B](../architecture/03-variants-selfhosted-hybrid.md): две AZ / RDS Multi-AZ описаны, но нет проверенного N-1 capacity/SQL connection ceiling | Gate S2/3: loss-of-AZ, SQL saturation, consumer cap и bounded fallback Redis |
| WA-05 | Performance Efficiency | High | [capacity](../architecture/00-capacity-and-system-design-checklist.md): 1M events/hour vs 100k agents каждые 30сек; невозможен честный EC2/RDS sizing | Отдельный concurrent agents / batches/s / events/s / payload & p99, DB throughput; S0 измерить, S2 нагрузочный тест, S4–5 новые профили |
| WA-06 | Cost Optimization | High | [FinOps](../finops/2026-12-cost-model.md): уже $4,098.56/мес с Redis и Client VPN, **без** подтверждённых WAF/GuardDuty, LLM, реальных диск/трафик/цены | Cost-by-stage вместо единой цены; удалить ненужный ранний TGW и необязательный Site-to-Site, выбрать edge, пересчитать калькулятор перед S3 |
| WA-07 | Cloud Foundations / Security | Medium | [accounts/IaC](../architecture/04-aws-accounts-and-terraform.md): 7 аккаунтов сразу даже без production; stage-specific baseline/права не определены | Создавать OU/security baseline по мере необходимости, Prod isolated до pilot; network account резервируется, TGW только при доказанном multi-VPC transit |
| WA-08 | Security/Network | High | [VPN/SSO](../architecture/08-identity-and-vpn.md): сложный переход Client VPN→TGW с отдельным IAM SAML provider; необходимость TGW не подтверждена | S2: Client VPN с Entra SAML **прямо в staging account/VPC**; production не подключать; Network/TGW позднее и после расчёта |
| WA-09 | Security | High | [security](../architecture/06-security-devsecops.md): Edge E1/E2 ещё не выбран; возможен прямой обход Cloudflare origin | До публичного S3 ALB выбран Cloudflare+verified origin mTLS/source restrict **или** AWS WAF; bypass negative test |
| WA-10 | Reliability | Medium | [Redis](../architecture/10-redis-role-and-failure.md): Redis — обязательный cache в A и B, но cache miss fallback может одновременно ударить по MySQL | S2 cache-fail test и circuit/bulkhead; S3 HA Redis, исключить Redis из critical durability path |
| WA-11 | Security | Medium | [CI/GHA](../architecture/09-github-actions-and-db-migrations.md): правильный OIDC/expand-contract пока только план, не тестируемое изменение | S1 OIDC trust plans, S2 migration matrix N-1/N, S3 prod approval, no credentials in state |
| WA-12 | Sustainability | Medium | [FinOps](../finops/2026-12-cost-model.md): fixed NAT/TGW, always-on staging, storage и неэффективный Windows baseline | Stage stop schedule, lifecycle, no idle TGW, PoC Linux workers; не оптимизировать до измерения |
| WA-13 | Operations/Cost | High | [roadmap](../roadmap/00-year-plan.md): 2 sysadmins на компанию, отсутствует on-call product, но сложная сеть/кластеры по месяцам | Снизить S1 scope, owner/RACI/runbooks, pilot small cohort, stop-the-line gates |

## Доказательства отсутствуют и не должны считаться «не реализовано в облаке»

Отсутствуют действующие AWS credentials, Config/GuardDuty findings, CloudTrail trails, реальные SAST/DAST/SCA/SBOM, Terraform state/plan, CloudWatch dashboards, SQS metrics, расчёт AWS Pricing Calculator и результаты нагрузочных испытаний. Организационные best practices без management account evidence — **Cannot Determine**, а не Failed. В репозитории есть архитектурные документы, **нет работающего AWS workload**.

## Приоритеты

**Сейчас/S0:** WA-02, истинная диагностика MySQL, backup restore, Agent protocol.  
**S1:** WA-01, WA-07, WA-11 (минимальный baseline без лишней сети).  
**S2:** WA-03/04/05/08/10 (proof of data and performance).  
**S3:** WA-06/09/13 (priced and secure pilot).  
**S4–5:** WA-12 (capacity-driven optimization и sustainability).

**Источник рамки:** [AWS Reliability REL06](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel06.html), [REL10](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel10.html), [Cost COST07](https://docs.aws.amazon.com/wellarchitected/latest/framework/cost07.html). **Это экспертный проектный проход, не сертификация.**
