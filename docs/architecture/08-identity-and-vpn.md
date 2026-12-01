# VPN и SSO: Microsoft Entra ID, SAML 2.0, AWS Client VPN

**Статус:** проект, фактического развертывания нет. **Внутренние варианты TempCompany:** A = Self-hosted OSS, B = Hybrid AWS. **Важно:** в исходном тестовом PDF буквы A/B противоположны; при сдаче следует вернуть их исходную маркировку. [AWS multi-account](04-aws-accounts-and-terraform.md).

## Два разных типа VPN

- **AWS Client VPN** — индивидуальный доступ инженеров. Поддерживает **SAML 2.0 federation с Microsoft Entra ID** и групповые claims для authorization rules. IAM SAML identity provider находится **в том же AWS-аккаунте**, что и Client VPN endpoint. В Entra включаем назначение групп, MFA и Conditional Access; доступ только к утверждённым staging CIDR. Успешный VPN-login **не** означает право AWS IAM или доступ к БД.
- **AWS Site-to-Site VPN** — сетевой туннель между офисным маршрутизатором и AWS, аутентифицируется **IKE/IPsec PSK или сертификатами, НЕ SAML**. Оставить условно, если серверам Dev/QA требуется постоянно обращаться к приватным сервисам staging. Можно начать вообще без Site-to-Site и использовать GitHub Actions + AWS API.
- **Production:** без VPN-маршрута к production. Люди входят через Entra federation → IAM Identity Center / IAM roles и управляют AWS через SSM. Нет inbound RDP/SSH.

## Диаграмма доступа

```mermaid
flowchart TB
  ENG["Инженер"] -->|"SAML 2.0 SSO"| IDP["Microsoft Entra ID\nMFA, Conditional Access, Group Claims"]
  ENG -->|"VPN client"| CVPN["Network account\nAWS Client VPN endpoint"]
  IDP -->|"SAML assertion"| CVPN
  CVPN -->|"TGW attachment + authorization"| TGW["Transit Gateway\nТолько staging routes"]
  TGW --> ST["Staging VPC / private subnets"]
  OFFICE["Офисный маршрутизатор"] -.->|"Опционально: IPsec PSK/сертификат, НЕ SAML"| S2S["Site-to-Site VPN"]
  S2S -.-> TGW
  ENG -->|"Отдельный Entra login"| IDENTITY["IAM Identity Center"]
  IDENTITY --> SSM["IAM role + SSM: контролируемый prod access"]
  ST -.->|"Маршрута к prod нет"| DENY["Production VPC"]
```

## План конфигурации

1. Entra Enterprise Application для AWS Client VPN: SAML NameID, групповые атрибуты, сертификат подписи, membership группы инженеров, MFA/Conditional Access. Отдельная процедура обновления SAML metadata и сертификата.
2. Network account: IAM SAML identity provider (по метаданным Entra) и Client VPN endpoint, сертификат сервера в ACM, non-overlapping client CIDR, connection logging. Проверить self-service SAML provider, если нужен портал.
3. Подключить Client VPN к Transit Gateway (доступность и требования региона подтвердить) либо к Network VPC с управляемой маршрутизацией через TGW. Client VPN authorization rules + TGW route table + SG/NACL должны разрешать **только** staging ресурсы и определённые группы.
4. Production не подключать к разрешённым Client VPN routes; сделать negative tests доступности prod RDS/Redis/SSM из Client VPN и офисного Site-to-Site.
5. Мониторить connection events, SAML auth failures, изменение группы, revoke users и отказ внешнего IdP. Недоступность Entra не должна ломать работу публичного ingestion — пострадает только новая инженерная аутентификация.

## Проверки приёмки

- Инженер с разрешённой Entra группой и MFA получает доступ к частным ресурсам staging.
- Инженер вне группы или с заблокированной учётной записью получает отказ.
- Из обоих VPN нет маршрута к production DB/Redis/private networks.
- SAML-вход в Client VPN не даёт AWS IAM permissions; production access требует отдельного SSM/IAM approval.
- FinOps учитывает **Client VPN endpoint/association hours + client connection hours**, помимо Site-to-Site/TGW.

## Подтверждённая практика

CV подтверждает проектирование multi-account AWS-платформы с federated **Microsoft Entra ID SSO**, AWS CDK и GitHub/TeamCity. Кандидат отдельно указал в этом разговоре, что применял **SAML–Entra ID для VPN**. Это следует изложить как практический опыт, не приписывая CV неизвестные детали конкретного VPN deployment.

**Официальные источники:** [SAML для Client VPN](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/federated-authentication.html), [Client VPN ↔ TGW](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/cvpn-tgw.html), [Site-to-Site IPsec authentication](https://docs.aws.amazon.com/vpn/latest/s2svpn/vpn-tunnel-authentication-options.html).
