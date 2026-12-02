# GitHub Actions for cloud and backward-compatible MySQL migrations

> **The key point first.** A release is safe not merely when code is deployed: old and new versions must survive the transitional MySQL schema and support application rollback.
>
> **Language:** English · [Russian edition](../../../RU/docs/architecture/09-github-actions-and-db-migrations.md) · [Acronyms](../ABBREVIATIONS.md). All figures, hypotheses and constraints below retain their original status.

> **Update after independent design reviews on 01.12.2026:** topology depends on the stage. Source of truth for AWS/on-prem resources is [ARCH-STAGES](11-stage-aware-architecture.md). **S0** existing Windows VMs, **S1** IAM/GHA/landing zone without runtime, **S2** Staging (2 AZ network, app/RDS Single-AZ) with Entra SAML Client VPN directly into staging VPC and single-node Redis, **S3** Prod AWS 2AZ + RDS/Redis HA and limited B2B cohort, **S4–S5** B2C and measured scaling. **TGW/Network account/Site-to-Site are optional** if no routing between multiple VPCs/office servers is needed. Infrastructure controls are PLANNED, not VERIFIED.

**Status:** design, CI/CD not deployed. **A2 = paid Hybrid AWS**, so GitHub Actions OIDC/STS is used only in A2 from S1 identity and S2 staging; in A1 CI may be commercial or OSS, while strict B requires self-hosted OSS CI/OpenTofu. Labels match original PDF. **On-prem Dev/QA:** in S1 existing TeamCity performs self-service Windows Dev/QA/Demo deploy/rollback, not just builds. [Roles, smoke, rollback and lead time](14-legacy-windows-delivery.md). **S1** GitHub Actions OIDC/IaC role bootstrap without stage app; **S2** actual cloud staging deploy+DB compatible migration tests; **S3** prod promotion same artifact with approval. OSS-only path uses OSS CI rather than mandatory GitHub Actions SaaS. **For AWS staging/prod — GitHub Actions**, TeamCity is no longer the cloud deployment orchestration layer.

## Pipeline and trust model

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

**CI authentication is not via VPN/SAML:** GitHub Actions obtains an **OIDC token** and STS AssumeRoleWithWebIdentity (temporary AWS credentials), with IAM trust restricted to particular repo, audience sts.amazonaws.com and GitHub environment subject. Separate deployment roles for staging/prod, minimal AWS permissions, CloudTrail. No permanent AWS API keys in GitHub secrets; untrusted PR does not get deploy role.

**Build:** immutable .NET artifact/AMI; matching digest in staging and prod. For Windows EC2 deploy via AWS SSM / CodeDeploy or controlled AMI/ASG rollout — GitHub-hosted runner does not need VPN access to private EC2. Terraform plan/apply and app deployment separated into workflows/roles. Production plan/apply and app release require approvals; new DB migrations have separate gates.

**Illustrative workflow example (NOT working production YAML):**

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

Placeholder SHA/ARN and lack of actual build/verification steps mean this is **an architecture fragment, not ready automation**.

## Backward-compatible database migrations: Expand → Migrate → Switch → Contract

**Mandatory N−1/N rule:** during rolling/blue-green release, previous and new TempCore versions must work correctly with the expanded schema. Code release can be rolled back **without schema rollback**. Boxed customers update rarely, so the old contract may need long-term preservation.

1. **EXPAND** (release 1): add nullable columns/new tables/indexes, preserve old columns and APIs. DROP/RENAME or immediate mandatory field that old code does not populate are prohibited. For MySQL DDL consider locks, online DDL constraints and binlogs.
2. **MIGRATE** (release 2): compatible dual-read/dual-write period where needed; **idempotent backfill** with checkpoint and bounded MySQL load. Version Redis cache keys; invalidate stale aggregates.
3. **SWITCH** (release 3): under feature flag switch read path to new format after reconciling control samples and tenant isolation; previous app version can still run against expanded schema.
4. **CONTRACT** (separate later release only): remove old fields/tables after verifying no old clients/consumers, passing migration compatibility matrix, backup restore and owner approval. Automatic destructive migration rollback **is not promised**.

### Example

Change activity_events.category_name to category_id. First add **nullable category_id**, preserving category_name. Then consumer temporarily writes both fields, backfill maps old rows to categories (idempotently). After comparing statistics, read switches to category_id with fallback. Only when version N−1 is no longer supported is category_name removed. Redis read cache uses versioned keys and TTL during transition.

## Testable release gates

- Matrix: old app + expanded schema; new app + expanded schema; rolling deployment old/new; rollback binary after SWITCH; on-prem client safety.
- MySQL migration latency, DDL locks, transaction count, replication lag and backfill impact on Golden Signals in staging with anonymised dataset close to production size.
- No destructive DDL in same rollout as code; separate manual CONTRACT gate. Stop release if necessary rather than force SQL rollback.
- GitHub Actions OIDC denied for unauthorised repo/branch/environment; approve prod requires reviewer, audit log, digest match and subsequent smoke test.
- Production does not depend on Entra Client VPN state or manual sysadmin actions via RDP.
- Actual migration/rollback contract recorded in PRD and SDD with .NET + DevOps owner and confirmed by tests, not document.

**From practice:** CV confirms migration of CI from CodeBuild/CodePipeline to **GitHub Actions**. Experience implementing backward-compatible DB migrations was separately confirmed by candidate in this conversation; do not present it as a particular CV line.

**Documentation:** [GitHub OIDC in AWS](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws).
