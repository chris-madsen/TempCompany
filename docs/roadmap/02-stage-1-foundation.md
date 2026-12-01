# Стадия 1 — Foundation & Guardrails (недели 3–8)

**Статус:** NOT STARTED · **Цель:** воспроизводимые среды и базовая эксплуатация до миграции клиентского кода. [Годовой план](00-year-plan.md).

## Deliverables

- [ ] Сравнить два варианта [Self-hosted / Hybrid AWS](../architecture/03-variants-selfhosted-hybrid.md) по фактической цене и операционной нагрузке; выбрать основную реализацию.
- [ ] AWS landing zone: management/billing, security, log-archive, network VPN, tooling, staging, production; guardrails SCP, Identity Center/MFA, org CloudTrail, GuardDuty/Security Hub baseline.
- [ ] Terraform modules + Terragrunt live environments и backend locking по аккаунтам, IAM short-lived deploy roles, branch protection, drift detection. [IaC](../architecture/04-aws-accounts-and-terraform.md).
- [ ] Site-to-Site VPN/TGW только до staging, тест отсутствия маршрута on-prem→production, prod access через IAM/SSM.
- [ ] TeamCity immutable build, registry/release metadata, stage deployment без RDP, smoke/health/rollback, DB migration stop gate.
- [ ] CI PR security gates: secret scanning, SAST C#/.NET, SCA NuGet/transitive, IaC policy, SBOM. [SEC-001](../architecture/06-security-devsecops.md).
- [ ] Dashboards per workload: ingress RPS, DB/pool, SQS/queue placeholder, logs, alerts; synthetic test доставки pager. [OBS-001](../architecture/05-observability-autoscaling.md).

## Gate

**Владелец:** DevOps/platform owner + .NET release owner + sysadmins, security/privacy reviewer назначается. **Успех:** deployment в staging повторяем, rollback code работает, security baseline активен и аудит доступен из отдельного аккаунта, production недоступен через VPN. **Риск:** неполный Security Hub/GuardDuty и стоимость governance. **Статус:** NOT RUN.
