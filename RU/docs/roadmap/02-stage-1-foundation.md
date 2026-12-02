# Стадия 1 — Foundation & Guardrails (недели 3–8)

> **Сначала о главном.** Здесь создаём базовые средства доступа, автоматизации, проверки кода и управления инфраструктурой; production ещё не разворачиваем.
>
> **Язык:** русский · [English edition](../../../EN/docs/roadmap/02-stage-1-foundation.md) · [Словарь сокращений](../ABBREVIATIONS.md). Исходные выводы и критерии оставлены без изменения.


**Статус:** NOT STARTED · **Цель:** воспроизводимые среды и базовая эксплуатация до миграции клиентского кода. [Годовой план](00-year-plan.md).

## Реальная архитектура стадии

**Для A2** есть только AWS organizational **control plane** и Staging account bootstrap; нет deployed Windows app, MySQL/SQS/Redis, VPN/TGW, ALB и prod. Схема: [ARCH-STAGES §3](../architecture/11-stage-aware-architecture.md). Никаких S2/S3 эксплуатационных проверок нельзя помечать PASS в S1.

## Развилки A1 / A2 / B на этой стадии

**Путь A1/A2/B:** **A1** — Linux/.NET PoC, договор paid DBA/on-call/offsite backup, подтверждение цены/24×7; **A2** — только AWS Organizations/identity/OIDC без app runtime; **B** — Linux PoC + OSS license audit (CI/IdP/WAF, Redis 8 AGPLv3, современный BUSL Terraform → OpenTofu), оценка самостоятельного OSS LLM inference. В B внешние LLM API и платный SaaS CI недопустимы. [Сравнение](../architecture/13-paid-options-and-oss-economics.md).

## Deliverables

- [ ] Общий для A1/A2/B переходный legacy gate: разработчик запускает Dev, QA выбирает и откатывает сборку QA, владелец Demo согласует окно. TeamCity разворачивает immutable artifact с конфигурацией стенда, smoke и rollback; Jira только аудит. Проверить negative RBAC и измерить lead time. [DELIVERY-LEGACY](../architecture/14-legacy-windows-delivery.md), [TC-035](../../specs/001-hosted-foundation/spec.md#tc-035).

- [ ] Сравнить два варианта [Self-hosted / Hybrid AWS](../architecture/03-variants-selfhosted-hybrid.md) по фактической цене и операционной нагрузке; выбрать основную реализацию.
- [ ] **Минимальная AWS landing zone без запуска workload:** management/billing, Security, Log Archive, Staging account (пустой/с bootstrap network). Production account можно создать к концу S1 без ресурсов. Guardrails SCP, Identity Center/MFA, org CloudTrail, GuardDuty baseline по оценке стоимости. Network/Tooling account не обязательны до появления отдельного business case.
- [ ] Terraform modules + Terragrunt live environments и backend locking по аккаунтам, IAM short-lived deploy roles, branch protection, drift detection. [IaC](../architecture/04-aws-accounts-and-terraform.md).
- [ ] **На S1 проектируем, но не оплачиваем VPN/TGW:** Entra ID SAML+MFA для будущего AWS Client VPN в **Staging account / VPC association**; TGW и отдельный Site-to-Site IPsec только при доказанной network requirement. Prod access через отдельный IAM Identity Center/SSM, VPN-маршрут в Prod отсутствует.
- [ ] GitHub Actions OIDC/STS + protected Environments **в staging** для CI/IaC identity и репетиции immutable release; actual staging deploy — **S2** после создания stage EC2. Production deploy/approval/rollback — **S3**, когда production существует. TeamCity на текущих VM выполняет self-service deploy/rollback Dev/QA/Demo по ролям (не только сборки). N−1/N migration planning + negative tests.
- [ ] CI PR security gates: secret scanning, SAST C#/.NET, SCA NuGet/transitive, IaC policy, SBOM. [SEC-001](../architecture/06-security-devsecops.md).
- [ ] На текущих VM — MySQL/.NET telemetry и алертинг, проверенный pager; в AWS S1 — CloudTrail/базовый security monitoring. **SQS/ALB/Redis latency dashboards только в S2**, когда появятся сервисы. [OBS-001](../architecture/05-observability-autoscaling.md).

## Клиентская и GenAI observability — стадия 02

**S1: схема и PoC, не runtime в AWS.** Версионировать диагностические события, запретить raw PII и prompts, согласовать consent/legal basis, retention, support access, bounded ring buffer, auth scope, sampling и cost limits. PoC tracing клиентской попытки (ActivitySource/Meter если .NET), безопасное подавление недоверенного trace context. **Gate:** отключение diagnostics не ломает Activity Tracking; нет утечек полей. **[TC-029](../../specs/001-hosted-foundation/spec.md#tc-029)/030/032.**

**Детали и acceptance:** [OBS-CLIENT-001](../architecture/12-client-and-ai-observability.md). **Статус:** NOT STARTED / NOT TESTED.

## Gate

**Владелец:** DevOps/platform owner + .NET release owner + sysadmins, security/privacy reviewer назначается. **Успех:** OIDC STS assume role в пустом Staging account проверен, Terraform state/CI policy и организационный аудит работают, локальный TeamCity позволяет QA самостоятельно установить и откатить сборку без RDP/сисадмина; Dev и Demo имеют отдельные права, smoke и аудит. Измерен lead time против 1–2 дней. Planned prod VPN-route отсутствует. Реальный **AWS** deployment и rollback — S2/S3. **Риск:** неполный Security Hub/GuardDuty и стоимость governance. **Статус:** NOT RUN.

**Новые acceptance gates:** дизайн Entra SAML/VPN подготовлен (реальный SAML login тест только после создания Client VPN в S2), OIDC deployment role repo/environment scope, SAST/IaC checks, начальный Golden Signals по существующим VM. См. [VPN](../architecture/08-identity-and-vpn.md), [GitHub Actions+SQL](../architecture/09-github-actions-and-db-migrations.md).
