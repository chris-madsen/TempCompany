# SEC-001. Security architecture, Cloudflare/WAF и DevSecOps

> **Сначала о главном.** Защита начинается с персональных данных и утёкших секретов. Далее идут права доступа, защита API, проверки кода, зависимостей и инфраструктуры.
>
> **Язык:** русский · [English edition](../../../EN/docs/architecture/06-security-devsecops.md) · [Словарь сокращений](../ABBREVIATIONS.md). Технические расчёты и открытые вопросы ниже сохраняют исходные значения.


**Статус:** проект, требующий решения о privacy/доступах и цены провайдера. **Источник угроз:** исходное тестовое задание Brokeree (необезличенные дампы активности и секреты в appsettings.json, впервые общий hosted). **Опора:** [AWS Security Reference Architecture](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/security-tooling.html), [OWASP DevSecOps](https://owasp.org/projects/devsecops-guideline), [DDD/DFD](02-ddd-and-dfd.md), [AWS account topology](04-aws-accounts-and-terraform.md).

## 1. P0: сначала закрыть существующую утечку

1. **Данные:** прекратить перенос реальных клиентских дампов на Demo/Dev/QA; согласовать удаление и анонимизацию, проверить бэкапы и сохранённые архивы. В тестах использовать синтетические данные или документированное доказуемое обезличивание, а не «имена заменили, URL оставили».
2. **Секреты:** отозвать/ротировать пароли MySQL и ключи LLM из незашифрованных appsettings.json, репозиториев и build artifacts. Сервисным процессам IAM instance role/SSM Parameter Store/Secrets Manager в hybrid; в self-hosted — OpenBao/SOPS и минимальные ACL; никаких долгоживущих секретов в git/CI logs.
3. **Доступ:** IAM Identity Center + MFA, no root daily use, **GitHub Actions OIDC** c environment-scoped STS role для AWS cloud CI, разделить prod/stage, break-glass с журналированием и временем действия; **Microsoft Entra ID SAML / AWS Client VPN** даёт индивидуальный доступ только к staging, **Site-to-Site IPsec НЕ использует SAML**; ни один VPN не является prod админским доступом.
4. **Персональные данные:** URL, заголовки окон, тайминги могут раскрывать здоровье/финансы/тайны; нужен data inventory, правовое основание/договор, retention/deletion, tenant export/delete и DPIA/DPA при необходимости. Ни GDPR-совместимость, ни права на передачу данных внешнему LLM из задания не следуют.

## 2. AWS accounts, guardrails и security detections

| Уровень | Контроли и политики | Gate проверки |
| --- | --- | --- |
| Organizations / SCP | Запрет выхода из approved regions (после исключений для глобальных сервисов), запрет отключения security baselines и audit, ограничение публичного S3, минимум разрешений IAM, чёткий break-glass | AWS Config / compliance check; negative IAM test |
| Production VPC / SG | Private EC2/RDS, RDS inbound только от app/worker SG, no public RDP/SSH, SSM Session Manager + access logs, endpoints where economical | Network reachability + IaC policy test |
| Data / KMS | TLS in transit, KMS/RDS encryption at rest, private S3 backup bucket с versioning/retention, deny insecure transport, key rotation policy | DB/S3 policy inspection; restore drill |
| Security Account | Delegated admin для GuardDuty, Security Hub CSPM, AWS Config aggregations, IAM Access Analyzer, Inspector при необходимости | Тестовый finding → centralized response route |
| Log Archive | Org-wide CloudTrail management events, audit trail in separate account, protected retention & log integrity, VPC/ALB/WAF logs согласно risk policy | Stop/disable audit attempts detected; integrity test |
| Host EC2 / Windows | OS patch baseline, SSM inventory and patching, hardened AMI (CIS-guided), endpoint protection/EDR выбор после теста, Restricted egress | Golden AMI scan; patch report |
| API / multi-tenancy | Server-derived tenant identity, RBAC/ABAC, idempotency, JWT/session validation, quotas per tenant, negative cross-tenant tests | E2E попытка доступа чужого tenant должна FAIL |
| Outbound LLM | Allowed egress list, redact/minimize payload, avoid prompts with raw full URL/window titles, quota budget, vendor privacy terms | Data-loss prevention/privacy integration tests |

**GuardDuty:** организация включает Foundational Threat Detection; добавить S3 Protection, Runtime Monitoring и Malware Protection после проверки поддерживаемости EC2 Windows, использования, политики и стоимости. GuardDuty анализирует угрозы в AWS, **не заменяет SAST/DAST, WAF и управление приложением**. Critical findings → triage/on-call через EventBridge; remediation только с явно ограниченными правами, без слепого удаления ресурсов. [AWS GuardDuty protection plans](https://docs.aws.amazon.com/guardduty/latest/ug/protection-plans-overview.html).

**Не заявлять «security baseline включён»:** это набор проектных требований, AWS-аккаунты ещё не созданы.

## 3. Edge: Cloudflare vs AWS WAF, без дырки в origin

**Принять явное решение для pilot, а не покупать все сервисы подряд.** Два допустимых контура:

| Вариант edge | Доставка | Основные ограничения |
| --- | --- | --- |
| **E1: Cloudflare (рекомендованный при наличии аккаунта/подписки) → ALB** | Cloudflare proxied DNS, TLS Full (strict), Managed WAF Rules + route-aware rate limits, DDoS, Cloudflare logs; ALB → private EC2 | Обязательно запретить прямой обход Cloudflare на ALB; verify source/proxy headers; тариф и правила API-rate limiting оценить отдельно |
| **E2: AWS native ALB + AWS WAF** | AWS WAF Web ACL на ALB, managed rules, rate-based rules, bot management по необходимости, Shield Standard | Меньше поставщиков, но нужен отдельный учёт WAF requests/rules; AWS WAF на ALB не заменяет app auth |

**Origin bypass:** при E1 реализовать сетевую политику, допускающую к ALB только актуальные Cloudflare egress IP ranges, и/или **Authenticated Origin Pulls/mTLS** с фактической проверкой у origin (для AWS ALB есть [официальный пример Cloudflare](https://developers.cloudflare.com/ssl/origin-configuration/authenticated-origin-pull/aws-alb-integration/)). Ограничение Security Group на Cloudflare IP должно поддерживаться при изменениях диапазонов; mTLS защищает дополнительно. Без этого злоумышленник может вызвать public ALB напрямую и обойти Cloudflare WAF. Только DNS proxy не закрывает origin.

**Real client IP и spoofing:** app доверяет CF-Connecting-IP/X-Forwarded-For только после проверки, что непосредственный прокси — Cloudflare; не использовать произвольный заголовок клиента для rate limits, логов или идентификации. Для WAF на ALB с прокси — точно указать forwarded-IP behavior, иначе rate limiting может ошибочно ограничивать IP Cloudflare. [AWS WAF forwarded IP guidance](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-forwarded-ip-address.html).

**Policy по маршрутам:**
- /api/ingest: не включать interactive CAPTCHA/challenge для desktop-агента; auth by token/device identity, body size limit, per-tenant API quotas, Cloudflare/WAF rate limit на abuse, при spike — 429 + Retry-After (если агент совместим);
- /login, /admin: строгий bot/rate protection, MFA, отдельная auth policy;
- /api/reports: rate/quota + контролируемый LLM budget;
- /health: ограниченный, без раскрытия системных подробностей;
- WAF false positives: stage replay, rule in monitor/log mode, rollback и owner.

**Важный FinOps trade-off:** E1 может обойтись дешевле/дороже E2 в зависимости от тарифа Cloudflare, количества requests и WAF features. В текущей табличной модели стоимости **Cloudflare/WAF ещё НЕ посчитаны**; запрет «автоматически считать сумму $3,6k полной ценой production». Политики edge становятся P0 до internet-facing B2B.

```mermaid
flowchart LR
  AG["Desktop agents / web"] --> EDGE["Cloudflare: managed WAF + rate limits\nили AWS WAF на ALB"]
  EDGE --> ALB["Public AWS ALB TLS\nпри Cloudflare — origin access restricted"]
  ALB --> ING["Private Ingestion / Web ASG"]
  ING --> Q["SQS durable"]
  Q --> DB[("RDS MySQL Multi-AZ")]
  AUD["CloudTrail / GuardDuty / Security Hub"] --> SOC["Security account: triage / alert"]
  ALB -.-> AUD
  ING -.-> AUD
```

## 4. DevSecOps — конкретный pipeline и критерии блокировки

| Этап | Контроль (примеры инструментов, выбор под лицензию) | Результат / решение |
| --- | --- | --- |
| Pull Request | Branch protection, CODEOWNERS, 2 reviewers для privileged IAM/production DB changes, secret scan (Gitleaks/TruffleHog) | Внедрённые секреты блокируют merge и требуют ротации |
| .NET source | **SAST**: CodeQL для C# / .NET analyzers / SonarQube Community (проверить фичи и лицензию) | Critical/High exploitable findings блокируют, исключения документируются и имеют срок |
| Dependencies | **SCA / Composition Analysis**: NuGet audit + OSV/Snyk/Dependabot по лицензии; CVE и transitive dependencies | Critical reachable CVEs блокируют; другие риски triage по SLA |
| Infra and IaC | terraform fmt/validate, tflint, Trivy config/Checkov, Terragrunt plan, OPA/Conftest policy | Запрет public DB, 0.0.0.0/0 RDP, S3 public, чрезмерный IAM, отключенный CloudTrail |
| Build & artifact | .NET unit/integration tests, reproducible artifact, CycloneDX SBOM, artifact signing/provenance, vulnerability scan Windows AMI | Immutable signed release; артефакт доступен stage и prod |
| QA / Staging | **DAST**: OWASP ZAP baseline/authenticated API scan в изолированном staging; API contract fuzz/negative tenant tests | High issues блокируют prod; безопасное сканирование и rate limits |
| Prod approval | Проверка реальных findings, review plan, signed version, change window, rollback, restore readiness | Manual approval от release owner + audit trail |
| Runtime | Cloudflare/AWS WAF + GuardDuty + Security Hub + CloudTrail + Windows patching + alerts | Risk-based response, не автозакрытие production |

**SAST ≠ DAST ≠ SCA:** анализ исходников, реальное тестирование работающего приложения и анализ зависимостей покрывают разные классы рисков. Composition analysis дополнить **SBOM** для транзитивных зависимостей и лицензий; secrets scan и IaC policy — отдельные проверки.

**Gate требует контроля ложных срабатываний:** risk acceptance подписывает определённый owner с сроком исключения; любой fail-open из-за недоступного security scanner должен быть явно обозначен, а не принят автоматически как success.

## 5. Конкретный threat model

| Угроза | Удар по бизнесу | Контроль и проверка |
| --- | --- | --- |
| Утечка данных из Dev/QA dumps | PII и конфиденциальная история сотрудника | Удаление, synthetic fixtures, scan backup; P0 |
| Подмена tenant/user ID | Утечка данных другой компании | Server derived tenant, RBAC/ABAC, negative cross-tenant e2e; P0 |
| Прямое обращение к ALB в обход Cloudflare | Обход WAF/rate limits | SG source restrictions + mTLS tested, origin bypass test; P0 |
| Повтор/poison batch, исчерпание очереди | Дубли/деградация всех клиентов | Idempotency, DLQ, quotas, load test; P0 |
| Компрометация GitHub Actions OIDC/IAM | Полный доступ к prod через CI | OIDC short-lived, narrow deploy role/trust (repo/environment), GitHub Environment approval, CloudTrail; P0 |
| Утечка LLM API key и данных активности | Деньги + персональные данные | Secrets Manager/OpenBao, outbound minimization, budgets; P0 |
| Backup/CloudTrail deletion | Потеря recovery и доказательств | Cross-account log/archive, IAM deny, retention & restore; P0 |
| DDoS и bot-driven auth attack | Недоступность и компрометация | WAF, rate limits, alert, measured false positives; P0 |

**Не включаем:** дорогостоящую SIEM/SOC платформу и Shield Advanced как обязательное условие пилота без угрозной модели и сметы. AWS Shield Standard существует автоматически у ряда AWS сервисов; выбор Cloudflare или AWS WAF должен быть осознанным. Платная 24×7 SOC модель — отдельная бизнес-потребность.

## 6. Roadmap security gates

- **Недели 1–2:** секреты и реальные dumps, access audit, защитные backup, owner.
- **М1–2:** Organizations/CloudTrail/GuardDuty baseline, IAM policies/SSO, PR checks SAST/SCA/secrets/IaC.
- **М3–4:** WAF/Cloudflare origin test, DAST staging, negative tenant API tests, runtime findings alert.
- **М5–6:** production hardening, incident tabletop, privacy review, canary pilot.
- **М7–12:** B2C abuse protection, API quotas, supply-chain provenance, quarterly risk review, stronger disaster recovery only при обоснованном RPO.

**Официальные источники:** [Cloudflare origin hardening](https://developers.cloudflare.com/fundamentals/security/protect-your-origin-server/), [Cloudflare WAF](https://developers.cloudflare.com/waf/), [AWS SRA](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/security-tooling.html), [OWASP DevSecOps](https://owasp.org/projects/devsecops-guideline).


### Дополнения к контролям — VPN, Redis, DB migrations

- **VPN:** Entra enterprise app + MFA/group claims → AWS Client VPN и только staging authorization rules; отдельное согласование IPsec между сетями. Негативные проверки prod CIDR и утечки маршрутов. [Спецификация](08-identity-and-vpn.md).
- **CI:** Cloud deploy только GitHub Actions OIDC с узкой STS доверительной политикой, environment approvals, SCA/SAST/secret/terraform checks; TeamCity не имеет production IAM роли. [Pipeline](09-github-actions-and-db-migrations.md).
- **Redis:** TLS/ACL, private subnets, tenant-scoped keys, TTL, cache-only, ограниченная fallback к БД, запрет PII в кэше. [Cache](10-redis-role-and-failure.md).
- **Миграции:** SQL N−1/N совместимость; автоматическое выполнение DROP/RENAME в одном релизе с кодом запрещено, contract в отдельном manual gate.


## 7. Клиентская telemetry: отдельная поверхность атаки и риск скрытого мониторинга

[OBS-CLIENT-001](12-client-and-ai-observability.md) вводит **предлагаемый** diagnostics contract, а не сбор дополнительных действий сотрудника.

- \`/api/diagnostics\` за существующим WAF/ALB с отдельными auth scopes и лимитами количества/размера; private Collector **не открыт** в интернет.
- Server-derived tenant, проверка версии schema и allowlist полей; запрет URL/окон, скриншотов, тела бизнес-событий, API tokens, raw LLM prompts/outputs, любых произвольных client log files.
- Client-supplied traceparent/tracestate/baggage — недоверенные; sanitize/drop, не использовать для аутентификации, не экспонировать чужие traces; authorization/access logs ограничены scope поддержки.
- Redaction и privacy/retention/deletion tests обязательны для каждого изменения schema; законность и уведомление пользователей согласует privacy owner. Агент является **time tracker**, его техлоги не должны создавать скрытый параллельный monitoring.
- На S0 не разворачиваем новых публичных сервисов; на S2 — только synthetic Staging, на S3 — pilot tenants; support-mode по явной политике, bounded ring buffer и автоматическое ограничение объёма.
- SAST/SCA для desktop agent instrumentation, DAST/fuzz staging diagnostic route, secret scan и negative tenant trace read; tests DO-01—DO-07.

**Gate:** collector failure не влияет на Activity Collection, raw PII не попадает в telemetry, нет direct-to-Collector ingress, и стоимость/поддержка утверждены отдельно.
