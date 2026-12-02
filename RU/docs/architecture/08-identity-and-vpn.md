# VPN и SSO: Entra ID, Client VPN и опциональный Site-to-Site по стадиям

> **Сначала о главном.** Инженерный доступ к staging через Client VPN и вход в AWS по IAM — разные вещи. Туннель между офисами также не заменяет вход пользователя через SAML.
>
> **Язык:** русский · [English edition](../../../EN/docs/architecture/08-identity-and-vpn.md) · [Словарь сокращений](../ABBREVIATIONS.md). Все цифры, гипотезы и ограничения ниже сохраняют исходный статус.


**Статус:** проект, ни один endpoint не развёрнут. **Источник истины о моменте внедрения:** [ARCH-STAGES](11-stage-aware-architecture.md). Весь активный TempCompany использует маркировку **A1 = paid Self-hosted OSS, A2 = paid Hybrid AWS, B = strict OSS**, строго по PDF. AWS Client VPN/Entra здесь относится **только к A2, начиная с S2**. [AWS multi-account](04-aws-accounts-and-terraform.md).

## 1. Не смешивать три разных доступа

| Механизм | Что аутентифицирует | На какой стадии | Где находится |
| --- | --- | --- | --- |
| **Microsoft Entra ID → AWS IAM Identity Center** | Человек → AWS permission set/role, затем управляемый SSM (без inbound RDP/SSH) | S1 design, S2 admin stage, S3 prod | Организационный identity plane, в production нет VPN маршрута |
| **AWS Client VPN + Entra ID SAML** | **Инженер** → private staging networking (authorization rules + routes/SG) | **S2**, если direct private debugging действительно нужен | **Staging AWS account**, endpoint связан с subnet Staging VPC, IAM SAML provider в том же аккаунте |
| **AWS Site-to-Site VPN (IPsec)** | **Офисный маршрутизатор** ↔ AWS network | Необязателен S2+, только если on-prem VM нуждаются в приватном доступе к stage | К одной Staging VPC через **Virtual Private Gateway**, либо в Network account/TGW лишь при обоснованном транзите |

**SAML НЕ аутентифицирует Site-to-Site VPN**. IAM authorization и наличие маршрута через VPN — отдельные проверки. AWS Client VPN рассчитан на инженеров, его endpoint/connection hours нужно включать в FinOps.

## 2. Что появляется на какой стадии

- **S0 (W1–2):** только текущие внутренние доступы к Windows VM; провести аудит RDP, MFA, ротацию credential и сузить исходные маршруты. Нет AWS VPN.
- **S1 (W3–8):** спроектировать Entra SSO и IAM Identity Center permissions, SCP, negative IAM tests. **Не включать в счёт ни TGW, ни платный Client VPN, пока нет Staging VPC**, и не строить офисный IPsec ради схемы.
- **S2 (M3–4):** если нужен direct engineer access — Client VPN **в staging account** напрямую в Staging VPC, Entra SAML+MFA+group claims, маршруты/authorization только до частных stage ресурсов; проверить negative access test к production. Если нет необходимости в прямом сети — предпочесть IAM/SSM, VPN отложить.
- **S3 (M5–6):** Prod account/VPC без Client VPN и Site-to-Site маршрута; IAM Identity Center/SSM с audit и approvals. Client VPN оставлен только для staging.
- **S4–S5:** при росте количества приватных VPC или офисных/облачных сегментов **переоценить** выделенный Network account, TGW/RAM и Site-to-Site IPsec. Это условная эволюция с отдельным ADR, routes map, угрозной моделью и pricing.

## 3. Диаграмма доступа S2 (direct VPC, без TGW)

```mermaid
flowchart TB
  ENG["Инженер"] --> IDP["Microsoft Entra ID: SAML, MFA, Conditional Access"]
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

В схеме офисная линия **опциональна** и допустима только через реально созданный VGW и соответствующие маршруты — линия не означает готовую конфигурацию. Реальный Client VPN endpoint должен иметь целевую VPC subnet association и security group, Client VPN routes и authorization rules; Entra group claims и SAML metadata/certificate rotation test. Не маршрутизировать staging subnet к prod.

## 4. Реализация и проверки

1. **S1:** документировать Entra Enterprise Application/SSO, IAM Identity Center permission sets, repo-scoped GitHub Actions OIDC trust отдельно. IAM OIDC CI и SAML пользовательского Client VPN **не одно и то же**.
2. **S2:** создать SAML IAM provider в Staging, ACM server cert, Client VPN endpoint, target VPC subnets и security group; настроить split tunnel/allowed CIDRs, auth rules по группам, connection logs, revoke и conditional access. Для single-VPC setup **не создавать Transit Gateway**.
3. **S2:** negative-test запрещённую Entra группу, остановленную/отозванную сессию, direct prod RDS/Redis/SSM, отсутствие обхода SG. Проверить доступ с нескольких сетей и работоспособность recovery при сбое Entra.
4. **S3:** включить governance и отдельные approvals production IAM/SSM, запретить network link в prod. Admin с доступом к Staging не должен автоматически получить prod role.
5. **S4–S5:** если появится реальная multi-VPC hub-and-spoke, отдельным ADR сравнить TGW+central Network account с точечной private link и direct VPN/VGW; оценить attachment-hours, bytes и стоимость поддержки. Отдельно проверить HA двух office gateways при Site-to-Site IPsec.

**Статус проверок:** NOT RUN (нет реального AWS workload). 

## 5. Почему выбран direct VPC для staging

AWS поддерживает Client VPN endpoint с target subnet association непосредственно в VPC; TGW — другой тип подключения для multi-VPC/гибридных сценариев и здесь **не обязателен**. AWS Site-to-Site VPN поддерживает Virtual Private Gateway для одной VPC. Это сохраняет возможность Network account позднее, но снимает ненужные S1/S2 сетевые расходы.

**Официальные источники:** [AWS Client VPN target network associations](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/cvpn-working-target-associate.html), [Entra SAML SSO](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/federated-authentication.html), [Site-to-Site VPN/VGW](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html).

**Опыт из CV:** multi-account AWS и федерация с Microsoft Entra ID подтверждены CV. Конкретный пользовательский SAML Client VPN deployment не должен выдаваться за подтверждённый исключительно по CV.
