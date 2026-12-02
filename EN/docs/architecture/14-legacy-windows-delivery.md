# DELIVERY-LEGACY — self-service deployment on existing Windows VMs (S0–S1)

> **The key point first.** Before building the cloud platform, improve delivery to existing Windows machines: enable self-service deployment to Dev, QA and Demo without constant manual RDP.
>
> **Language:** English · [Russian edition](../../../RU/docs/architecture/14-legacy-windows-delivery.md) · [Acronyms](../ABBREVIATIONS.md). All original decisions, calculations and unapproved assumptions below are preserved.

**Status:** design, NOT IMPLEMENTED / NOT TESTED. Does not require AWS. Addresses the initial 1–2 day wait between build readiness and an available environment. TeamCity already builds the product; Jira remains a change record, not a queue of manual RDP operations.

## Permissions and boundaries

| Environment | Initiator | Approver / executor |
| --- | --- | --- |
| Dev | Developer selects a version or starts a build | Automated TeamCity deployment to Dev only |
| QA | QA selects a successfully built immutable artifact | QA independently starts install/rollback; TeamCity executes |
| Demo | Designated Demo owner | Approves version and a window without presentations; TeamCity executes |
| Hosted Prod (S3) | Release owner after QA/security gate | Separate pipeline and approval; non-prod roles have no access |

On the existing Windows VMs use versioned PowerShell/Ansible over WinRM HTTPS or a restricted local deployment runner after an availability PoC; do not grant the initiator interactive RDP or local administrator privileges. Separate service identity per environment, ACLs for specific services/paths, protected secret storage, auditing, no arbitrary scripts or selection of another environment's host. For shared VMs or MySQL, first inventory service names, ports, schema/config paths and limit blast radius. A shared VM does not imply environment independence.

## Process

1. TeamCity builds and tests a TempCore version once, retains an immutable artifact, checksum, build ID and commit. QA/Demo selection does not trigger a rebuild.
2. The user selects only an authorised environment and successful version. Jira automatically receives the build/deploy link; no manual sysadmin execution is required.
3. The pipeline locks concurrent deployments to the same target; checks free disk space, permissions, environment configuration and schema compatibility. Secrets come from a protected environment store, not the artifact. Dev/QA/Demo use safe fixtures.
4. In the approved window stop only the intended Windows Service, place the new version in a versioned directory, switch service path/config, start it, check service health, API smoke and access to its own schema. Do not promise zero downtime on a single VM; Demo only outside presentations, shared DB migration separately approved.
5. If smoke fails, stop rollout, restore the previous binary artifact and compatible configuration, restart and repeat health checks. Do not automatically reverse a destructive SQL migration: Expand/Migrate/Switch/Contract and separate CONTRACT gate. If rollback fails, alert platform owner/backend lead, preserve audit evidence and use break-glass.
6. Record actor, environment, artifact digest, start/end time, outcome and rollback. The user receives the result without waiting for someone with RDP.

```mermaid
flowchart LR
  G["Commit"] --> CI["TeamCity build + tests"]
  CI --> A["Versioned artifact + digest"]
  D["Developer"] --> DEV["Dev deploy"]
  Q["QA engineer"] --> QA["QA install / rollback"]
  M["Demo owner"] --> DEMO["Demo approved deployment"]
  A --> DEV
  A --> QA
  A --> DEMO
  DEV --> H["Health / smoke / audit"]
  QA --> H
  DEMO --> H
  H -->|"failure"| R["Previous compatible artifact + config"]
  H --> J["Jira deployment record"]
```

## S0/S1 gates

- S0: inventory Windows Services, existing TeamCity, configurations/schemas and baseline time from artifact readiness to available environment (1–2 days in PDF; measure exact baseline). Start Dev PoC after addressing immediate risks.
- S1: QA **independently** installs and rolls back one verified build without sysadmin involvement; Dev and Demo roles pass positive/negative authorisation tests; Demo owner approves the window. Verify checksum, smoke, startup failure and rollback, secret/config isolation. Measure lead time using the same definition and publish before/after; target ≤30 minutes for an ordinary release is a hypothesis, not an SLA.
- S1 common gate for A1/A2/B as transitional legacy scope. In strict B the OSS target after S2 requires replacing TeamCity/Jira with OSS CI/issue tracking; existing legacy is not declared OSS. A2: separate AWS OIDC foundation in S1, AWS staging deployment only in S2, prod in S3.

**Related:** [IR-001](01-incident-remediation.md), [DB migrations](09-github-actions-and-db-migrations.md), [roadmap S1](../roadmap/02-stage-1-foundation.md), [TC-010/011 and TC-035](../../specs/001-hosted-foundation/spec.md).
