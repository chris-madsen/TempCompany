# VPN and SSO: Entra ID, Client VPN and optional Site-to-Site by stage

> **The key point first.** Engineering access to staging through Client VPN and signing into AWS through IAM are different things. A tunnel between offices does not replace SAML user authentication either.
>
> **Language:** English · [Russian edition](../../../RU/docs/architecture/08-identity-and-vpn.md) · [Acronyms](../ABBREVIATIONS.md). All figures, hypotheses and constraints below retain their original status.

**Status:** design; no endpoint deployed. **Source of truth for introduction timing:** [ARCH-STAGES](11-stage-aware-architecture.md). All active TempCompany documents use **A1 = paid Self-hosted OSS, A2 = paid Hybrid AWS, B = strict OSS**, in accordance with the PDF. AWS Client VPN/Entra here applies **only to A2, starting at S2**. [AWS multi-account](04-aws-accounts-and-terraform.md).

## 1. Do not conflate three different access mechanisms

| Mechanism | What it authenticates | Stage | Location |
| --- | --- | --- | --- |
| **Microsoft Entra ID → AWS IAM Identity Center** | Human → AWS permission set/role, then managed SSM (no inbound RDP/SSH) | S1 design, S2 admin stage, S3 prod | Organisation identity plane, no VPN route to production |
| **AWS Client VPN + Entra ID SAML** | **Engineer** → private staging networking (authorisation rules + routes/SG) | **S2**, if direct private debugging is genuinely needed | **Staging AWS account**, endpoint associated with staging VPC subnet, IAM SAML provider in same account |
| **AWS Site-to-Site VPN (IPsec)** | **Office router** ↔ AWS network | Optional S2+, only if on-prem VMs need private stage access | Single staging VPC through **Virtual Private Gateway**, or Network account/TGW only if transit is justified |

**SAML does NOT authenticate Site-to-Site VPN**. IAM authorisation and availability of a VPN route are separate checks. AWS Client VPN is for engineers; endpoint/connection hours must be included in FinOps.

## 2. What appears at each stage

- **S0 (W1–2):** existing internal Windows VM access only; audit RDP, MFA, rotate credentials and narrow existing routes. No AWS VPN.
- **S1 (W3–8):** design Entra SSO and IAM Identity Center permissions, SCPs, negative IAM tests. **Do not include TGW or paid Client VPN in costs before the staging VPC exists**, or build office IPsec just for a diagram.
- **S2 (M3–4):** if direct engineering access is needed, Client VPN **in the staging account** directly to staging VPC, Entra SAML+MFA+group claims, routes/authorisation only to private stage resources; negative access test to production. If direct network access is unnecessary, prefer IAM/SSM and defer VPN.
- **S3 (M5–6):** Prod account/VPC with no Client VPN or site-to-site route; IAM Identity Center/SSM with audit and approvals. Client VPN remains staging-only.
- **S4–S5:** as private VPCs or office/cloud segments increase, **re-evaluate** a dedicated Network account, TGW/RAM and site-to-site IPsec. Conditional evolution with separate ADR, route map, threat model and pricing.

## 3. S2 access diagram (direct VPC, no TGW)

```mermaid
flowchart TB
  ENG["Engineer"] --> IDP["Microsoft Entra ID: SAML, MFA, Conditional Access"]
  IDP --> CVPN["AWS Client VPN - Staging account"]
  ENG --> CVPN
  subgraph ST["AWS Staging VPC only"]
    SUB["Target subnet association"]
    APP["Private Windows EC2 and test APIs"]
    DB["Staging RDS and Redis: only via approved SG"]
  end
  CVPN -->|"authorized route + SG"| SUB
  SUB --> APP
  APP --> DB
  OFFICE["Office VM/router"] -.->|"Optional later: Site-to-Site IPsec to VGW"| SUB
  ENG -->|"Separate federation"| IDC["IAM Identity Center"]
  IDC -->|"Scoped STS permission set / SSM approved"| PROD["Production AWS account - NO VPN route"]
```

The office link is **optional** and requires an actual VGW and routes; the diagram does not imply ready configuration. A real Client VPN endpoint needs target VPC subnet association and security group, Client VPN routes and authorisation rules, Entra group claims and SAML metadata/certificate rotation test. Do not route staging subnets to prod.

## 4. Implementation and checks

1. **S1:** document Entra Enterprise Application/SSO, IAM Identity Center permission sets, and repo-scoped GitHub Actions OIDC trust separately. IAM OIDC for CI and user Client VPN SAML are **not the same thing**.
2. **S2:** create SAML IAM provider in Staging, ACM server cert, Client VPN endpoint, target VPC subnets and security group; configure split tunnel/allowed CIDRs, group-based auth rules, connection logs, revocation and conditional access. For a single-VPC setup **do not create Transit Gateway**.
3. **S2:** negative-test prohibited Entra group, terminated/revoked session, direct prod RDS/Redis/SSM and lack of SG bypass. Test access from multiple networks and recovery during Entra failure.
4. **S3:** enable governance and separate prod IAM/SSM approvals, prohibit network link to prod. An admin with staging access must not automatically receive a prod role.
5. **S4–S5:** if a genuine multi-VPC hub-and-spoke appears, compare TGW+central Network account with targeted private link and direct VPN/VGW in a separate ADR; estimate attachment-hours, bytes and support cost. Verify HA of two office gateways for site-to-site IPsec separately.

**Test status:** NOT RUN (no real AWS workload).

## 5. Why direct VPC was chosen for staging

AWS supports Client VPN endpoints with target subnet association directly in a VPC; TGW is a different connection type for multi-VPC/hybrid scenarios and is **not required** here. AWS Site-to-Site VPN supports Virtual Private Gateway for one VPC. This preserves the possibility of a Network account later while removing unnecessary S1/S2 network costs.

**Official sources:** [AWS Client VPN target network associations](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/cvpn-working-target-associate.html), [Entra SAML SSO](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/federated-authentication.html), [Site-to-Site VPN/VGW](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html).

**CV experience:** multi-account AWS and federation with Microsoft Entra ID are confirmed by the CV. Specific user SAML Client VPN deployment must not be presented as confirmed solely by the CV.
