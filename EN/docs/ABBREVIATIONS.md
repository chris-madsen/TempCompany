# Glossary of acronyms and technical terms

This glossary applies equally to the [English documentation](../README.md) and the [Russian edition](../../RU/docs/ABBREVIATIONS.md). It explains terms in plain language without changing the obligations in the requirements. **All targets and thresholds here are examples unless explicitly stated to be approved.**

## Reliability and operations

| Term | Full name | What it means in TempCompany |
| --- | --- | --- |
| **RTO** | **Recovery Time Objective** — target recovery time | The maximum time that may elapse from an outage until the agreed service is restored. For example, RTO ≤1 hour is a target limit, not a promise that the service already recovers within an hour. |
| **RPO** | **Recovery Point Objective** — target recovery point | How much recent change the business is willing to lose, measured in time. RPO 15 minutes means up to 15 minutes of data may be lost during recovery, if agreed. This is **not the repair time**. |
| **SLA** | **Service Level Agreement** | A contractual obligation to the customer, including responsibilities and exceptions. |
| **SLO** | **Service Level Objective** | A measurable internal objective, such as the proportion of successfully accepted requests during agreed working hours. It is not necessarily an SLA yet. |
| **SLI** | **Service Level Indicator** | What we measure for an SLO: percentage of successful durable ACKs, p95 latency, data age, etc. |
| **RCA** | **Root Cause Analysis** | Investigation of incident causes with facts, hypotheses and levels of confidence. |
| **MTTR** | **Mean Time to Restore/Recover** | An observed metric across incidents; not the same as the target RTO. |
| **HA** | **High Availability** | An architecture that survives the failure of an individual node or zone without prolonged loss of service. |
| **DR** | **Disaster Recovery** | A plan and tests for recovering data and services, not merely having a database copy. |
| **PITR** | **Point-in-Time Recovery** | Returning the database to a selected point in time using backups and logs. Reconciliation against already processed queue messages is required. |
| **N−1** | Operation after losing one component | If one server/zone is unavailable, remaining resources must suffice for the agreed load. |
| **Backpressure** | Controlled restriction of incoming load | If the system cannot keep up, it slows or rejects new requests with an honest response instead of reporting success while losing data. |
| **Idempotency** | Idempotent processing | Receiving the same batch again does not create duplicate business events. |
| **Durable ACK** | Acknowledgement after durable write | HTTP success is permissible only after confirmed storage in a durable queue; it does not mean data has already reached MySQL. |
| **DLQ** | **Dead-Letter Queue** — queue for problematic messages | Separates messages that could not be processed normally after permitted attempts. |

## Architecture, development and testing

| Term | Full name | Practical meaning |
| --- | --- | --- |
| **IaC** | **Infrastructure as Code** | Creating and changing networks, roles and services through reviewable Terraform/OpenTofu/CDK and versioned changes. |
| **ADR** | **Architecture Decision Record** | Records context, alternatives, the selected trade-off and consequences. |
| **DDD** | **Domain-Driven Design** | Helps separate business responsibilities and context boundaries. Does not replace VPC design. |
| **DFD** | **Data Flow Diagram** | Shows which data moves between processes, stores and trust boundaries. |
| **C4** | **Context, Containers, Components, Code** | Four levels of visual description of software architecture. |
| **PRD** | **Product Requirements Document** | Explains for whom, why and with what expected outcome a feature is created. |
| **SDD** | **Specification-Driven Development** | Implementation based on previously recorded, verifiable requirements TC-001…TC-036. |
| **TC** | **Test Case / acceptance requirement** | The identifier of a specific check. All links lead to the [specification](../specs/001-hosted-foundation/spec.md). |
| **PoC** | **Proof of Concept** | A limited experiment that confirms or disproves a technical hypothesis. |
| **CI/CD** | **Continuous Integration / Continuous Delivery (or Deployment)** | Automated build, checks and controlled delivery of an immutable artifact. |
| **SAST** | **Static Application Security Testing** | Finding security issues in source code without running the application. |
| **DAST** | **Dynamic Application Security Testing** | Testing a running application for actual network/HTTP vulnerabilities. |
| **SCA** | **Software Composition Analysis** | Checking dependencies, transitive libraries, known vulnerabilities and licences. |
| **SBOM** | **Software Bill of Materials** | Inventory of libraries and components of a particular build. |
| **B2B / B2C** | **Business-to-Business / Business-to-Consumer** | Sales to organisations / individual users. |
| **OSS** | **Open Source Software** | Does not itself imply zero cost for VMs, maintenance, on-call coverage or AI inference. |
| **TCO** | **Total Cost of Ownership** | Infrastructure bill + labour + support + redundancy + other actual costs. |
| **FinOps** | **Financial Operations** — cloud financial management | Measuring costs per service, workload and user; joint decisions by engineers and the product owner. |

## AWS, networking, access and security

| Term | Full name | Practical meaning |
| --- | --- | --- |
| **AWS** | **Amazon Web Services** | Cloud platform of option A2. |
| **VPC** | **Virtual Private Cloud** | An isolated AWS network. |
| **VPN** | **Virtual Private Network** | A secure network connection. An employee's Client VPN differs from Site-to-Site VPN between networks. |
| **TGW** | **Transit Gateway** | A router for multiple VPCs and networks. Not mandatory for a single staging VPC. |
| **CIDR** | **Classless Inter-Domain Routing** | Notation for IP address ranges, e.g. 10.0.0.0/16. |
| **ALB** | **Application Load Balancer** | Accepts HTTPS and distributes requests among applications. |
| **ASG** | **Auto Scaling Group** | Maintains and adjusts the number of EC2 instances according to rules. |
| **RDS** | **Relational Database Service** | AWS-managed MySQL; Multi-AZ standby is not a read replica. |
| **SQS** | **Simple Queue Service** | AWS-managed message queue. |
| **SSM** | **AWS Systems Manager** | Managed access to servers, configuration and operations without permanent RDP access. |
| **IAM** | **Identity and Access Management** | AWS access roles and policies. |
| **SCP** | **Service Control Policy** | Organisation-level limit on AWS account permissions. |
| **SSO** | **Single Sign-On** | Unified sign-in to multiple systems. |
| **SAML** | **Security Assertion Markup Language** | Sign-in federation protocol, here Microsoft Entra ID for Client VPN. |
| **OIDC** | **OpenID Connect** | GitHub Actions identity federation with AWS without permanent keys. |
| **STS** | **Security Token Service** | Temporary AWS credentials when assuming a role. |
| **MFA** | **Multi-Factor Authentication** | Sign-in verification with an additional factor. |
| **WAF** | **Web Application Firewall** | HTTP request filter; Cloudflare or AWS WAF and origin protection against bypass. |
| **KMS** | **Key Management Service** | AWS encryption-key management. |
| **TLS** | **Transport Layer Security** | Encryption of data in transit. |
| **PII** | **Personally Identifiable Information** | Data that can identify a person; technical logs may also contain it. |
| **GDPR** | **General Data Protection Regulation** | European rules for personal data protection. |
| **DPA** | **Data Processing Agreement** | Data-processing agreement with a supplier/processor. |
| **OTel** | **OpenTelemetry** | Standardised telemetry: metrics, logs and distributed traces. |

## Load and analytics

| Term | What it means |
| --- | --- |
| **RPS** (Requests Per Second) | HTTP requests per second. Do not confuse this with the number of **events** per second: one batch may contain many events. |
| **p95 / p99** | The 95th / 99th latency percentile: respectively 95% / 99% of observations do not exceed it. |
| **IOPS** (Input/Output Operations Per Second) | Number of storage read/write operations per second. |
| **LLM** (Large Language Model) | A large language model generating AI reports on the server. |
| **GenAI** (Generative Artificial Intelligence) | Generative artificial intelligence. |
| **CDN** (Content Delivery Network) | A network delivering content close to users. |

**Example of an important distinction:** 1 million events in a peak hour averages approximately **277.8 events/s in that hour**. With ten events in one HTTP batch, there will be about **27.8 requests/s**, not 277.8.
