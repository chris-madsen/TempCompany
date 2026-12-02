# REVIEW-BMAD-2026-12-01 — Infrastructure & DevOps, независимый 16-раздельный checklist

> **Сначала о главном.** Независимый список проверок выявил пробелы, которые легко пропустить, если смотреть только на облачные компоненты.
>
> **Язык:** русский · [English edition](../../../EN/docs/reviews/2026-12-01-bmad-infrastructure-checklist-pass.md) · [Словарь сокращений](../ABBREVIATIONS.md). Исходные выводы и критерии оставлены без изменения.


> **ИСТОРИЧЕСКАЯ ВЕРСИЯ — маркировка A/B в этом файле устарела.** Актуально по исходному PDF: **A = платные сервисы (A1 Self-hosted OSS с paid support/backup/LLM, A2 Hybrid AWS)**; **B = strict OSS**, включая собственное OSS LLM inference. Для текущего решения использовать [ADR-0001](../adr/0001-managed-vs-oss.md), [ARCH-OPTIONS](../architecture/13-paid-options-and-oss-economics.md), [стадийный дизайн](../architecture/11-stage-aware-architecture.md). Исходные выводы ревью сохранены как исторические.

**Объект:** https://github.com/chris-madsen/TempCompany, baseline tree \`bcce5832d9ca2c813aa3ef64124ee6df085ef082\`. **Метод:** отдельный проход по [BMAD Infrastructure & DevOps](https://github.com/matthew-on-git/bmad-module-infrastructure-devops), конкретно \`infrastructure-checklist.md\` из \`skills/bmad-agent-devops/references/data/\` и workflow \`review-infrastructure\`. **Статус:** адаптированный **неинтерактивный document-only checklist review**, не запуск зарегистрированного BMAD agent Alex и не его формальный collaborative workflow (там обязательны user menus/approvals). Пользователь ранее потребовал действовать без дополнительных остановок. IaC, сеть, AWS и код TempCore не развёрнуты.

**Проверка независима от прохода WA:** фокус не только на облаке, но на соответствии вымышленному заданию, сети, rollout, ответственности, лицензиях, проектной совместимости, документации и реальном количестве операторов.

## Контроль всех 16 разделов BMAD

| № | Секция BMAD | Document-only verdict | Дефект / evidence |
| --- | --- | --- | --- |
| 1 | Security & Compliance | High | [SEC-001](../architecture/06-security-devsecops.md) описывает будущие меры, но P0 secrets/PII ещё не устранены; нужна legal/privacy gate |
| 2 | IaC | High | [AWS/IaC](../architecture/04-aws-accounts-and-terraform.md) — только layout модулей, отсутствует \`.tf\` и state isolation; в roadmap обещан работающий production на S1 |
| 3 | Resilience & Availability | High | [A/B](../architecture/03-variants-selfhosted-hybrid.md) обещают 2 AZ/HA но не определена ёмкость N−1 и blast radius зависимости cache→DB |
| 4 | Backup & DR | High | [IR-001](../architecture/01-incident-remediation.md) корректно требует restore, но нет проверенного replay/PITR cross-check |
| 5 | Monitoring & Observability | High | [OBS-001](../architecture/05-observability-autoscaling.md) — proposed SLI/SLO/alerts; кто отвечает ночью и как проверять delivery, не утверждено |
| 6 | Performance & Optimization | High | [CAP-001](../architecture/00-capacity-and-system-design-checklist.md): baseline в документации без реального p95 размера пачек; RDS/Redis/Windows sizing не обоснованы |
| 7 | Operations & Governance | High | [Roadmap](../roadmap/00-year-plan.md): 2 sysadmin, 10 .NET engineers и один DevOps candidate; для self-hosted нужен DB+RabbitMQ+Redis HA duty ownership |
| 8 | CI/CD & Deployment | Medium | [GitHub Actions](../architecture/09-github-actions-and-db-migrations.md): TeamCity on-prem/GHA cloud разделены, но artifact supply chain, Windows rollout и DB contract need pre-prod proof |
| 9 | Networking & Connectivity | High | [VPN/SSO](../architecture/08-identity-and-vpn.md): Network account/TGW выбран до основания; Client VPN SAML к staging допускает simpler target-network association |
| 10 | Compliance & Documentation | High | [PRD/roadmap](../roadmap/00-year-plan.md): много ссылок, но внутренние A/B буквы расходятся с оригинальным PDF; high risk на интервью; cost numbers не привязаны к стадиям |
| 11 | BMAD Workflow Integration | N/A | Отдельный BMAD delivery lifecycle **не установлен в TempCompany**; допустимо проверять лишь PRD↔SDD alignment, без «failed» за отсутствие BMAD агента |
| 12 | Architecture Documentation Validation | High | [full system design](../architecture/00-full-system-design.md), [A/B](../architecture/03-variants-selfhosted-hybrid.md), roadmap: единый будущий AWS graph размещён в контексте всего года, хотя в S0 Prod отсутствует |
| 13 | Container Platform | N/A | В пилоте **Windows EC2 + ASG**, Kubernetes/EKS сознательно не выбран; нельзя требовать RBAC Kubernetes |
| 14 | GitOps Workflows | N/A | CI/CD — GitHub Actions + AMI/SSM; ArgoCD/Flux отсутствуют осознанно |
| 15 | Service Mesh | N/A | Нет mesh и распределённых микросервисов; mTLS/service-mesh policy не обязательна |
| 16 | Developer Experience Platform | Deferred | Self-service platform не цель пилота; минимальный pipeline, smoke tests, ephemeral CI in later phases |

## Найденные несоответствия: независимые от AWS WA

| ID | Приоритет | Связь со стадией | Проблема и рекомендуемое решение |
| --- | --- | --- | --- |
| BM-01 | P0 | Все стадии | **Source-of-truth архитектуры:** вместо одного «будущего» рисунка показать состояния \`S0 as-is\`, \`S1 foundation\`, \`S2 stage AWS\`, \`S3 hosted pilot\`, \`S4 beta\`, \`S5 scale\` и изменяющийся data path |
| BM-02 | P0 | Интервью/документация | **Перевернуты буквы:** оригинальный PDF A=managed/paid, B=OSS; внутренний проект сейчас A=OSS, B=Hybrid **по явно сделанному выбору**. Не менять внутренние обозначения без запроса; показать таблицу соответствия и использовать PDF буквы в интервью |
| BM-03 | P0 | S0/S1 | Нет приёмочной проверки навыков и зависимости .NET Windows Service — выделение ingest/consumer и Linux workers возможно только после PoC; нельзя автоматически включить ASG split без кода |
| BM-04 | P0 | S1/S2 | Раздельно ownership CI: TeamCity для текущих on-prem сборок и GHA OIDC для AWS. Release promotion одного digest в stage→prod только когда окружения реально созданы |
| BM-05 | P1 | S1/S2 | Client VPN + Entra ID SAML архитектурно допустим, но отделить **индивидуальный SSO VPN** от Site-to-Site IPsec и от IAM federation; необходимость TGW для одной stage VPC не доказана |
| BM-06 | P1 | S2/S3 | Redis обязателен по дополнительному проектному требованию, но **не** в durable event path; обязательные tests failover/stampede; OSS лицензия/v8 и Windows/Linux compatibility отдельный gate |
| BM-07 | P1 | S2/S3 | MySQL rollback несовместимых схем опасен; Expand→Migrate→Switch→Contract с временным сосуществованием N−1/N до удаления колонок, плюс migration rehearsal |
| BM-08 | P1 | S3 | Собственная 3×RabbitMQ + 3×MySQL + 3×Redis monitoring и 2×HAProxy для OSS-варианта слишком тяжела для команды без DB expertise; показать **stage-specific operations cost** и hard stop, если on-call/DR owner не назначен |
| BM-09 | P1 | S3/S4 | Критерии приёмки B2B и B2C различаются: S3 пилот на небольшой группе tenants, S4 freemium + B2C data isolation/quotas, S5 ступенчатый рост до 100k active, не «production для 100k» в S3 |
| BM-10 | P1 | S1–S5 | FinOps нужен **по стадиям**, включая небольшую стоимость foundation, stage non-prod, baseline prod и B2C edge/LLM/storage. Суммы одного пилотного сценария не переносить на все месяцы |

## Cross-check с исходным заданием

Сохраняются обязательные выходы: два варианта с trade-offs, первые 2–3 шага миграции, решение инцидента, зоны ответственности и эксплуатация, где хрупко/что не делаем, диаграммы и реальные примеры из CV. **45–90 минут** оригинального тестового означает, что годовые приложения — справочный материал, а не тело пяти–десятиминутной защиты.

## Решения для корректировки

1. Составить **единый snapshot S0→S5** с ресурсами в каждой стадии, gate, ownership, change events. Для OSS альтернативы показать отдельную эволюцию; не рисовать Cloud production в S0.
2. Убрать ранний TGW и необязательный Site-to-Site из обязательной S1, оставить возможность централизованной сети в S4/5 после business case; Entra Client VPN подключать непосредственно к staging VPC и закрыть prod routes.
3. Redis проектировать на S2 stage, S3 prod, включить в смету только соответствующих стадий.
4. Ограничить счёт и scope S3 по measured B2B cohort, а B2C price model запускать после фактических метрик и выбора tenant/freemium политики.
5. Переписать roadmap gates под реальную последовательность: S0 security/restore→S1 IdP/CI/identity→S2 stage PoC load→S3 prod pilot→S4 beta→S5 scale.
6. Разделить observed/existing vs planned vs tested; не маркировать никакие cloud controls PASS.

**BMAD checklist источник:** [репозиторий](https://github.com/matthew-on-git/bmad-module-infrastructure-devops/blob/main/skills/bmad-agent-devops/references/data/infrastructure-checklist.md). Ни один внешний BMAD subprocess не был запущен; вывод — проверка по опубликованному чек-листу.
