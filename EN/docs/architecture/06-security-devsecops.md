# SEC-001. Security architecture, Cloudflare/WAF and DevSecOps

> **The key point first.** Protection begins with personal data and exposed secrets. Next come access rights, API protection, and checks of code, dependencies and infrastructure.
>
> **Language:** English · [Russian edition](../../../RU/docs/architecture/06-security-devsecops.md) · [Acronyms](../ABBREVIATIONS.md). Technical calculations and open questions below retain their original values.

**Status:** design, requiring privacy/access decisions and provider pricing. **Threat source:** original Brokeree exercise (non-anonymised activity dumps and secrets in appsettings.json, first shared hosted environment). **Basis:** [AWS Security Reference Architecture](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/security-tooling.html), [OWASP DevSecOps](https://owasp.org/projects/devsecops-guideline), [DDD/DFD](02-ddd-and-dfd.md), [AWS account topology](04-aws-accounts-and-terraform.md).

## 1. P0: first address the existing exposure

1. **Data:** stop transferring real customer dumps to Demo/Dev/QA; agree deletion and anonymisation, check backups and retained archives. Use synthetic data or documented, demonstrable anonymisation in tests, not "names replaced, URLs retained".
2. **Secrets:** revoke/rotate MySQL passwords and LLM keys from unencrypted appsettings.json, repositories and build artifacts. For service processes use IAM instance role/SSM Parameter Store/Secrets Manager in hybrid; OpenBao/SOPS and minimal ACLs in self-hosted; no long-lived secrets in git/CI logs.
3. **Access:** IAM Identity Center + MFA, no root daily use, **GitHub Actions OIDC** with environment-scoped STS role for AWS cloud CI, separate prod/stage, time-limited audited break-glass; **Microsoft Entra ID SAML / AWS Client VPN** gives individual access to staging only, **Site-to-Site IPsec does NOT use SAML**; neither VPN is prod administrative access.
4. **Personal data:** URLs, window titles and timings can reveal health/finances/secrets; need data inventory, legal basis/contract, retention/deletion, tenant export/delete and DPIA/DPA where required. Neither GDPR compliance nor permission to send data to external LLM follows from the exercise.

## 2. AWS accounts, guardrails and security detections

| Layer | Controls and policies | Verification gate |
| --- | --- | --- |
| Organizations / SCP | Restrict to approved regions (after exceptions for global services), prohibit disabling security baselines and audit, restrict public S3, minimum IAM permissions, clear break-glass | AWS Config / compliance check; negative IAM test |
| Production VPC / SG | Private EC2/RDS, RDS inbound only from app/worker SG, no public RDP/SSH, SSM Session Manager + access logs, endpoints where economical | Network reachability + IaC policy test |
| Data / KMS | TLS in transit, KMS/RDS encryption at rest, private S3 backup bucket with versioning/retention, deny insecure transport, key rotation policy | DB/S3 policy inspection; restore drill |
| Security Account | Delegated admin for GuardDuty, Security Hub CSPM, AWS Config aggregations, IAM Access Analyzer, Inspector as needed | Test finding → centralised response route |
| Log Archive | Org-wide CloudTrail management events, audit trail in separate account, protected retention & log integrity, VPC/ALB/WAF logs according to risk policy | Stop/disable audit attempts detected; integrity test |
| Host EC2 / Windows | OS patch baseline, SSM inventory and patching, hardened AMI (CIS-guided), endpoint protection/EDR selection after test, Restricted egress | Golden AMI scan; patch report |
| API / multi-tenancy | Server-derived tenant identity, RBAC/ABAC, idempotency, JWT/session validation, quotas per tenant, negative cross-tenant tests | E2E attempt to access another tenant must FAIL |
| Outbound LLM | Allowed egress list, redact/minimise payload, avoid prompts with raw full URL/window titles, quota budget, vendor privacy terms | Data-loss prevention/privacy integration tests |

**GuardDuty:** organisation enables Foundational Threat Detection; add S3 Protection, Runtime Monitoring and Malware Protection after checking EC2 Windows support, usage, policy and cost. GuardDuty analyses AWS threats; **it does not replace SAST/DAST, WAF or application management**. Critical findings → triage/on-call via EventBridge; remediation only with explicitly limited rights, no blind resource deletion. [AWS GuardDuty protection plans](https://docs.aws.amazon.com/guardduty/latest/ug/protection-plans-overview.html).

**Do not claim "security baseline enabled":** these are design requirements; AWS accounts have not yet been created.

## 3. Edge: Cloudflare vs AWS WAF, without an origin gap

**Make an explicit pilot decision instead of buying every service.** Two permissible paths:

| Edge option | Delivery | Main constraints |
| --- | --- | --- |
| **E1: Cloudflare (recommended if account/subscription available) → ALB** | Cloudflare proxied DNS, TLS Full (strict), Managed WAF Rules + route-aware rate limits, DDoS, Cloudflare logs; ALB → private EC2 | Must prevent direct Cloudflare bypass at ALB; verify source/proxy headers; estimate API-rate limiting tariff and rules separately |
| **E2: AWS native ALB + AWS WAF** | AWS WAF Web ACL on ALB, managed rules, rate-based rules, bot management as needed, Shield Standard | Fewer providers, but account for WAF requests/rules separately; AWS WAF on ALB does not replace app auth |

**Origin bypass:** with E1 implement network policy allowing only current Cloudflare egress IP ranges to reach ALB, and/or **Authenticated Origin Pulls/mTLS** with actual origin verification (AWS ALB has an [official Cloudflare example](https://developers.cloudflare.com/ssl/origin-configuration/authenticated-origin-pull/aws-alb-integration/)). Security Group restriction to Cloudflare IPs must be maintained as ranges change; mTLS provides additional protection. Without this, an attacker can call public ALB directly and bypass Cloudflare WAF. DNS proxy alone does not close origin.

**Real client IP and spoofing:** app trusts CF-Connecting-IP/X-Forwarded-For only after verifying that immediate proxy is Cloudflare; do not use arbitrary client header for rate limits, logs or identification. For WAF on ALB with proxy, specify forwarded-IP behaviour exactly, otherwise rate limiting may mistakenly limit Cloudflare IPs. [AWS WAF forwarded IP guidance](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-forwarded-ip-address.html).

**Route policies:**
- /api/ingest: no interactive CAPTCHA/challenge for desktop agent; auth by token/device identity, body size limit, per-tenant API quotas, Cloudflare/WAF rate limit for abuse, during spike — 429 + Retry-After (if agent compatible);
- /login, /admin: strict bot/rate protection, MFA, separate auth policy;
- /api/reports: rate/quota + controlled LLM budget;
- /health: restricted, no system detail disclosure;
- WAF false positives: stage replay, rule in monitor/log mode, rollback and owner.

**Important FinOps trade-off:** E1 may be cheaper or more expensive than E2 depending on Cloudflare tariff, requests and WAF features. Current tabular cost model **does NOT yet calculate Cloudflare/WAF**; do not automatically treat $3.6k as full production price. Edge policies become P0 before internet-facing B2B.

```mermaid
flowchart LR
  AG["Desktop agents / web"] --> EDGE["Cloudflare: managed WAF + rate limits\nor AWS WAF on ALB"]
  EDGE --> ALB["Public AWS ALB TLS\nwith Cloudflare — origin access restricted"]
  ALB --> ING["Private Ingestion / Web ASG"]
  ING --> Q["SQS durable"]
  Q --> DB[("RDS MySQL Multi-AZ")]
  AUD["CloudTrail / GuardDuty / Security Hub"] --> SOC["Security account: triage / alert"]
  ALB -.-> AUD
  ING -.-> AUD
```

## 4. DevSecOps — specific pipeline and blocking criteria

| Stage | Control (tool examples, select by licence) | Outcome / decision |
| --- | --- | --- |
| Pull Request | Branch protection, CODEOWNERS, 2 reviewers for privileged IAM/production DB changes, secret scan (Gitleaks/TruffleHog) | Embedded secrets block merge and require rotation |
| .NET source | **SAST**: CodeQL for C# / .NET analyzers / SonarQube Community (verify features and licence) | Critical/High exploitable findings block; exceptions documented and time-limited |
| Dependencies | **SCA / Composition Analysis**: NuGet audit + OSV/Snyk/Dependabot depending on licence; CVE and transitive dependencies | Critical reachable CVEs block; other risks triaged according to SLA |
| Infra and IaC | terraform fmt/validate, tflint, Trivy config/Checkov, Terragrunt plan, OPA/Conftest policy | Prohibit public DB, 0.0.0.0/0 RDP, public S3, excessive IAM, disabled CloudTrail |
| Build & artifact | .NET unit/integration tests, reproducible artifact, CycloneDX SBOM, artifact signing/provenance, Windows AMI vulnerability scan | Immutable signed release; artifact available to stage and prod |
| QA / Staging | **DAST**: OWASP ZAP baseline/authenticated API scan in isolated staging; API contract fuzz/negative tenant tests | High issues block prod; safe scanning and rate limits |
| Prod approval | Review actual findings, review plan, signed version, change window, rollback, restore readiness | Manual approval from release owner + audit trail |
| Runtime | Cloudflare/AWS WAF + GuardDuty + Security Hub + CloudTrail + Windows patching + alerts | Risk-based response, not automatic production shutdown |

**SAST ≠ DAST ≠ SCA:** source analysis, actual testing of running app and dependency analysis cover different risk classes. Supplement composition analysis with **SBOM** for transitive dependencies and licences; secret scan and IaC policy are separate checks.

**Gate requires false-positive control:** risk acceptance signed by designated owner with exception expiry; any fail-open due to unavailable security scanner must be explicitly identified, not automatically accepted as success.

## 5. Specific threat model

| Threat | Business impact | Control and verification |
| --- | --- | --- |
| Data leakage from Dev/QA dumps | PII and confidential employee history | Deletion, synthetic fixtures, scan backup; P0 |
| Tenant/user ID spoofing | Other company's data leak | Server-derived tenant, RBAC/ABAC, negative cross-tenant e2e; P0 |
| Direct ALB call bypassing Cloudflare | WAF/rate limits bypass | SG source restrictions + tested mTLS, origin bypass test; P0 |
| Retry/poison batch, queue exhaustion | Duplicates/degradation for all customers | Idempotency, DLQ, quotas, load test; P0 |
| GitHub Actions OIDC/IAM compromise | Full prod access via CI | OIDC short-lived, narrow deploy role/trust (repo/environment), GitHub Environment approval, CloudTrail; P0 |
| LLM API key and activity data leak | Money + personal data | Secrets Manager/OpenBao, outbound minimisation, budgets; P0 |
| Backup/CloudTrail deletion | Recovery and evidence loss | Cross-account log/archive, IAM deny, retention & restore; P0 |
| DDoS and bot-driven auth attack | Unavailability and compromise | WAF, rate limits, alert, measured false positives; P0 |

**Not included:** expensive SIEM/SOC platform and Shield Advanced as mandatory pilot conditions without threat model and estimate. AWS Shield Standard exists automatically for certain AWS services; Cloudflare vs AWS WAF must be a conscious choice. Paid 24×7 SOC is separate business need.

## 6. Roadmap security gates

- **Weeks 1–2:** secrets and real dumps, access audit, protected backups, owner.
- **M1–2:** Organizations/CloudTrail/GuardDuty baseline, IAM policies/SSO, PR checks SAST/SCA/secrets/IaC.
- **M3–4:** WAF/Cloudflare origin test, DAST staging, negative tenant API tests, runtime findings alert.
- **M5–6:** production hardening, incident tabletop, privacy review, canary pilot.
- **M7–12:** B2C abuse protection, API quotas, supply-chain provenance, quarterly risk review, stronger disaster recovery only with justified RPO.

**Official sources:** [Cloudflare origin hardening](https://developers.cloudflare.com/fundamentals/security/protect-your-origin-server/), [Cloudflare WAF](https://developers.cloudflare.com/waf/), [AWS SRA](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/security-tooling.html), [OWASP DevSecOps](https://owasp.org/projects/devsecops-guideline).

### Additional controls — VPN, Redis, DB migrations

- **VPN:** Entra enterprise app + MFA/group claims → AWS Client VPN and staging-only authorisation rules; separate approval of IPsec between networks. Negative tests for prod CIDR and route leakage. [Specification](08-identity-and-vpn.md).
- **CI:** cloud deploy only GitHub Actions OIDC with narrow STS trust policy, environment approvals, SCA/SAST/secret/terraform checks; TeamCity has no production IAM role. [Pipeline](09-github-actions-and-db-migrations.md).
- **Redis:** TLS/ACL, private subnets, tenant-scoped keys, TTL, cache-only, bounded DB fallback, no PII in cache. [Cache](10-redis-role-and-failure.md).
- **Migrations:** SQL N−1/N compatibility; automatic DROP/RENAME in same release as code prohibited, contract in separate manual gate.

## 7. Client telemetry: separate attack surface and covert monitoring risk

[OBS-CLIENT-001](12-client-and-ai-observability.md) introduces a **proposed** diagnostics contract, not collection of additional employee activities.

- `/api/diagnostics` behind existing WAF/ALB with separate auth scopes and count/size limits; private Collector **not exposed** to internet.
- Server-derived tenant, schema version validation and field allowlist; prohibit URLs/windows, screenshots, business event bodies, API tokens, raw LLM prompts/outputs, arbitrary client log files.
- Client-supplied traceparent/tracestate/baggage are untrusted; sanitise/drop, do not use for authentication, do not expose other tenants' traces; authorisation/access logs limited to support scope.
- Redaction and privacy/retention/deletion tests mandatory for every schema change; legality and user notification approved by privacy owner. Agent is a **time tracker**; its technical logs must not create covert parallel monitoring.
- S0 no new public services; S2 synthetic Staging only, S3 pilot tenants; support mode under explicit policy, bounded ring buffer and automatic volume limit.
- SAST/SCA for desktop agent instrumentation, DAST/fuzz staging diagnostic route, secret scan and negative tenant trace read; tests DO-01—DO-07.

**Gate:** collector failure does not affect Activity Collection, raw PII does not enter telemetry, no direct-to-Collector ingress, and cost/support approved separately.
