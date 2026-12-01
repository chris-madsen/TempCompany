# Стадия 1 — Foundation & Guardrails (недели 3–8)

**Статус:** NOT STARTED · **Цель:** воспроизводимые среды и базовая эксплуатация до миграции клиентского кода. [Годовой план](00-year-plan.md).

## Deliverables

- [ ] Сравнить два варианта [Self-hosted / Hybrid AWS](../architecture/03-variants-selfhosted-hybrid.md) по фактической цене и операционной нагрузке; выбрать основную реализацию.
- [ ] AWS landing zone: management/billing, security, log-archive, network VPN, tooling, staging, production; guardrails SCP, Identity Center/MFA, org CloudTrail, GuardDuty/Security Hub baseline.
- [ ] Terraform modules + Terragrunt live environments и backend locking по аккаунтам, IAM short-lived deploy roles, branch protection, drift detection. [IaC](../architecture/04-aws-accounts-and-terraform.md).
- [ ] AWS Client VPN + Microsoft Entra ID SAML + MFA/группы до staging, TGW, отдельный опциональный Site-to-Site IPsec, тест отсутствия маршрута on-prem→production, prod access через IAM/SSM.
- [ ] GitHub Actions с AWS OIDC/STS + GitHub Environments для облачного релиза immutable build, deployment без RDP, smoke/health/rollback; MySQL expand/migrate/switch/contract с N−1/N compatibility. TeamCity остаётся только локально для Dev/QA.
- [ ] CI PR security gates: secret scanning, SAST C#/.NET, SCA NuGet/transitive, IaC policy, SBOM. [SEC-001](../architecture/06-security-devsecops.md).
- [ ] Dashboards per workload: ingress RPS, DB/pool, SQS/queue placeholder, logs, alerts; synthetic test доставки pager. [OBS-001](../architecture/05-observability-autoscaling.md).

## Gate

**Владелец:** DevOps/platform owner + .NET release owner + sysadmins, security/privacy reviewer назначается. **Успех:** deployment в staging повторяем, rollback code работает, security baseline активен и аудит доступен из отдельного аккаунта, production недоступен через VPN. **Риск:** неполный Security Hub/GuardDuty и стоимость governance. **Статус:** NOT RUN.

**Новые acceptance gates:** Entra SAML login и отрицательный prod route, OIDC deployment role repo/environment scope, SAST/IaC checks, начальный Golden Signals dashboard. См. [VPN](../architecture/08-identity-and-vpn.md), [GitHub Actions+SQL](../architecture/09-github-actions-and-db-migrations.md).
