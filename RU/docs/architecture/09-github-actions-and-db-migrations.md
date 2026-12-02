# GitHub Actions для облака и обратно совместимые миграции MySQL

> **Сначала о главном.** Релиз безопасен не только тогда, когда код развернулся: новая и старая версии должны пережить переходную схему MySQL и уметь откатить приложение.
>
> **Язык:** русский · [English edition](../../../EN/docs/architecture/09-github-actions-and-db-migrations.md) · [Словарь сокращений](../ABBREVIATIONS.md). Все цифры, гипотезы и ограничения ниже сохраняют исходный статус.


> **Обновление после независимых design reviews 01.12.2026:** топология зависит от стадии. Источник истины о наличии AWS/on-prem ресурсов — [ARCH-STAGES](11-stage-aware-architecture.md). **S0** исходные Windows VM, **S1** IAM/GHA/landing zone без runtime, **S2** Staging (2 AZ network, app/RDS Single-AZ) с Client VPN Entra SAML напрямую в staging VPC и Redis single-node, **S3** Prod AWS 2AZ + RDS/Redis HA и ограниченная B2B cohort, **S4–S5** B2C и измеряемое масштабирование. **TGW/Network account/Site-to-Site необязательны**, если нет маршрутизации между несколькими VPC/офисными серверами. Инфраструктурные controls пока PLANNED, не VERIFIED.


**Статус:** проект, CI/CD не развернут. **A2 = paid Hybrid AWS**, поэтому GitHub Actions OIDC/STS используется только в A2 со стадии S1 identity и S2 staging; в A1 CI может быть коммерческим или OSS, а B strict OSS требует self-hosted OSS CI/OpenTofu. Обозначения соответствуют исходному PDF. **Dev/QA on-prem:** существующий TeamCity в S1 выполняет self-service deploy/rollback Windows Dev/QA/Demo, не только сборки. [Роли, smoke, rollback и lead time](14-legacy-windows-delivery.md). **S1** GitHub Actions OIDC/IaC role bootstrap без stage app; **S2** реальные cloud staging deploy+DB compatible migration tests; **S3** prod promotion same artifact with approval. В OSS-only пути — OSS CI вместо обязательной зависимости от GitHub Actions SaaS. **Для staging/prod AWS — GitHub Actions**, TeamCity больше не orchestration layer облачного деплоя.

## Pipeline и trust model

```mermaid
flowchart LR
  PR["Pull Request"] --> CI["GitHub Actions CI\n.NET tests, SAST/SCA, secrets, IaC checks"]
  CI --> A["Immutable versioned artifact\nhash + SBOM + signature"]
  A --> ST["GitHub Actions deploy Staging\nOIDC → AWS staging role"]
  ST --> TEST["Smoke + contract + migration + load gates"]
  TEST --> APPROVE["GitHub Environment: production\nrequired reviewers"]
  APPROVE --> PROD["Promote SAME artifact digest\nOIDC → AWS production role"]
  PROD --> HEALTH["Canary/rolling, SLO health gate"]
  HEALTH --> BACK["Rollback application\nSchema remains backward compatible"]
```

**Аутентификация CI не через VPN/SAML:** GitHub Actions получает **OIDC token** и STS AssumeRoleWithWebIdentity (временные AWS credentials), с IAM trust, ограниченным конкретным repo, audience sts.amazonaws.com и GitHub environment subject. Разные deployment roles для staging/prod, минимальные AWS permissions, CloudTrail. Никаких постоянных AWS API keys в GitHub secrets; untrusted PR не получает deploy role.

**Сборка:** immutable .NET artifact/AMI; совпадающий digest в staging и prod. Для Windows EC2 размещение через AWS SSM / CodeDeploy или controlled AMI/ASG rollout — GitHub-hosted runner не обязан иметь VPN-доступ к private EC2. Terraform plan/apply и application deploy разделены на workflows/роли. Production plan/apply и application release требуют approvals; новые миграции DB проходят отдельные gates.

**Условный пример workflow (НЕ рабочий production YAML):**

```yaml
name: example-cloud-release-not-active
on:
  workflow_dispatch:
permissions:
  contents: read
  id-token: write
jobs:
  staging:
    environment: staging
    runs-on: ubuntu-latest
    steps:
      - name: Acquire AWS staging credentials via OIDC
        uses: aws-actions/configure-aws-credentials@PINNED_COMMIT_SHA
        with:
          role-to-assume: arn:aws:iam::STAGING_ACCOUNT_ID:role/github-staging-deployer
          aws-region: eu-central-1
      # verify artifact digest; deploy via SSM; integration tests
  production:
    needs: staging
    environment: production
    runs-on: ubuntu-latest
    steps:
      - name: Acquire AWS prod credentials via OIDC
        uses: aws-actions/configure-aws-credentials@PINNED_COMMIT_SHA
        with:
          role-to-assume: arn:aws:iam::PROD_ACCOUNT_ID:role/github-production-deployer
          aws-region: eu-central-1
      # Requires environment approval; deploy same digest and health check
```

Placeholder SHA/ARN и отсутствие реальных build/verification steps означают, что это **архитектурный фрагмент, не готовая автоматизация**.

## Backward-compatible database migrations: Expand → Migrate → Switch → Contract

**Обязательное правило N−1/N:** в течение rolling/blue-green релиза прежний и новый версии TempCore должны корректно работать с новой расширенной схемой. Релиз кода можно откатить **без отката схемы**. Коробочные клиенты обновляются редко, поэтому срок сохранения старого контракта может быть длительным.

1. **EXPAND** (релиз 1): добавляем nullable колонки/новые таблицы/индексы, сохраняем старые колонки и API. Запрещены DROP/RENAME или немедленное введение обязательного поля, которое старый код не заполняет. Для MySQL DDL учитываем locks, online DDL ограничения и binlogs.
2. **MIGRATE** (релиз 2): период совместимого dual-read/dual-write при необходимости; **идемпотентный backfill** с checkpoint и ограничением нагрузки на MySQL. Версионируем cache keys Redis; инвалидируем устаревшие агрегаты.
3. **SWITCH** (релиз 3): под feature flag переводим read path на новый формат после сверки контрольных выборок и tenant isolation; предыдущая версия приложения всё ещё может запускаться на расширенной схеме.
4. **CONTRACT** (только отдельный последующий релиз): удаляем старые поля/таблицы после проверки отсутствия старых клиентов/консьюмеров, прохождения миграционного compatibility matrix, восстановления из бэкапа и согласования владельца. Автоматический rollback destructive migration **не обещается**.

### Пример

Меняем activity_events.category_name на category_id. Сначала добавляем **nullable category_id**, сохраняя category_name. Затем consumer временно пишет оба поля, backfill привязывает старые строки к категориям (идемпотентно). После сравнения статистики чтение меняется на category_id с fallback. Только когда версия N−1 больше не поддерживается, удаляется category_name. Redis read cache использует versioned keys и TTL во время перехода.

## Проверяемые release gates

- Matrix: old app + expanded schema; new app + expanded schema; rolling deployment old/new; rollback binary after SWITCH; безопасность on-prem клиента.
- MySQL migration latency, DDL locks, число транзакций, replication lag и влияние backfill на Golden Signals в staging с обезличенным набором, близким по размеру к production.
- Нет destructive DDL в одном rollout с кодом; отдельный manual gate на CONTRACT. При необходимости остановка релиза, а не насильственный откат SQL.
- GitHub Actions OIDC denied для unauthorized repo/branch/environment; approve prod требует reviewer, log audit, digest match и последующее smoke test.
- Production не зависит от состояния Entra Client VPN и от ручных действий sysadmin через RDP.
- Настоящий контракт миграций/rollback фиксируется в PRD и SDD с owner .NET + DevOps и подтверждается тестами, не документом.

**Из практики:** CV подтверждает миграцию CI с CodeBuild/CodePipeline на **GitHub Actions**. Опыт внедрения обратно совместимых миграций БД отдельно подтверждён кандидатом в данном разговоре; не выдавать его за конкретную строку CV.

**Документация:** [GitHub OIDC в AWS](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws).
