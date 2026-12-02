# Acronyms and terms explained

This glossary accompanies the [English edition](../README.md) and the [Russian edition](../../RU/docs/ABBREVIATIONS.md). The language is deliberately plain. Examples are not approved production targets unless the specification explicitly says otherwise.

## Reliability and operations

| Term | Full name | What it means in this design |
| --- | --- | --- |
| **RTO** | **Recovery Time Objective** | The maximum target time to restore a service after an outage. An illustrative RTO of one hour means the recovery *target* is one hour; it has not been demonstrated. |
| **RPO** | **Recovery Point Objective** | The maximum acceptable amount of recent data loss, measured in time. An RPO of 15 minutes is a loss-window target, **not** the time to repair the system. |
| **SLA** | **Service Level Agreement** | A contractual service commitment, with agreed terms and exclusions. |
| **SLO** | **Service Level Objective** | A measurable service-quality goal, such as successful durable acknowledgements during business hours. An internal SLO is not automatically an SLA. |
| **SLI** | **Service Level Indicator** | The actual measurement used to evaluate an SLO: success ratio, p95 latency, queue age, etc. |
| **RCA** | **Root Cause Analysis** | An evidence-based account of why an incident happened, distinguishing facts from hypotheses. |
| **MTTR** | **Mean Time to Restore/Recover** | Observed average recovery duration over incidents; not the same as the target RTO. |
| **HA** | **High Availability** | Redundancy that keeps a service usable when a component or availability zone fails. |
| **DR** | **Disaster Recovery** | Procedures, staff, data and tested mechanisms for recovery after a major failure. |
| **PITR** | **Point-in-Time Recovery** | Restoring a database to an earlier moment from backups and logs. Queue acknowledgements must be reconciled with the restored state. |
| **N−1 capacity** | Remaining capacity after one failure | Enough capacity must remain after one server or availability zone is lost. |
| **Backpressure** | Controlled overload handling | Slow or reject incoming work explicitly instead of acknowledging data that will be lost. |
| **Idempotency** | Safe repeat processing | Retrying the same event or batch does not create duplicate business records. |
| **Durable ACK** | Durable acknowledgement | A success response follows confirmed durable queue storage, not necessarily final MySQL processing. |
| **DLQ** | **Dead-Letter Queue** | A queue for messages that could not be processed normally after permitted retries. |

## Architecture and delivery

| Term | Full name | Practical meaning |
| --- | --- | --- |
| **IaC** | **Infrastructure as Code** | Version-controlled, reviewable provisioning of servers, roles, networks and services with Terraform/OpenTofu/CDK. |
| **ADR** | **Architecture Decision Record** | Why a design option was chosen, what was rejected, and the implications. |
| **DDD** | **Domain-Driven Design** | Organising business rules around domain boundaries; it does not design the VPC for you. |
| **DFD** | **Data Flow Diagram** | Shows data transfers, stores, processes and trust boundaries. |
| **C4** | **Context, Containers, Components, Code** | A hierarchy of software-architecture diagram levels. |
| **PRD** | **Product Requirements Document** | Describes user needs, product value, scope and outcomes. |
| **SDD** | **Specification-Driven Development** | Building and validating the system against explicit testable requirements. |
| **TC** | **Test Case / acceptance requirement** | A numbered acceptance criterion; see [TC-001 through TC-036](../specs/001-hosted-foundation/spec.md). |
| **PoC** | **Proof of Concept** | A limited experiment that tests whether an assumption is technically feasible. |
| **CI/CD** | **Continuous Integration / Continuous Delivery (or Deployment)** | Automated build, tests and controlled delivery of immutable artifacts. |
| **SAST** | **Static Application Security Testing** | Code-oriented security analysis without running the application. |
| **DAST** | **Dynamic Application Security Testing** | Security tests against a running application. |
| **SCA** | **Software Composition Analysis** | Audits third-party and transitive dependencies, vulnerabilities and licences. |
| **SBOM** | **Software Bill of Materials** | The inventory of components used to build a specific release. |
| **B2B / B2C** | **Business-to-Business / Business-to-Consumer** | Selling to organisations / individual customers. |
| **OSS** | **Open-Source Software** | Source-available under an open-source licence. OSS does not make servers, staffing, support or inference free. |
| **TCO** | **Total Cost of Ownership** | Full resource costs plus the work, support, recovery, security and other operational obligations. |
| **FinOps** | **Financial Operations** | Managing and explaining cloud and AI expenditure against actual workload and business value. |

## Cloud, identity and security

| Term | Full name or meaning |
| --- | --- |
| **AWS** | **Amazon Web Services**, the cloud platform in paid option A2. |
| **VPC** | **Virtual Private Cloud**, an isolated AWS network. |
| **VPN** | **Virtual Private Network**. A user's Client VPN is distinct from a network-to-network Site-to-Site VPN. |
| **TGW** | **Transit Gateway**, a transit router for multiple VPCs and networks. Not needed automatically for one staging VPC. |
| **CIDR** | **Classless Inter-Domain Routing**, the notation for IP ranges (e.g. 10.0.0.0/16). |
| **ALB** | **Application Load Balancer**, the HTTPS entry point for application target groups. |
| **ASG** | **Auto Scaling Group**, which maintains and adjusts EC2 capacity. |
| **RDS** | **Relational Database Service**, managed MySQL in this proposal. Multi-AZ standby is not a read replica. |
| **SQS** | **Simple Queue Service**, AWS's managed message queue. |
| **SSM** | **AWS Systems Manager**, for managed access and operations without routine RDP. |
| **IAM** | **Identity and Access Management**, AWS permissions and roles. |
| **SCP** | **Service Control Policy**, an organisation-wide permission boundary. |
| **SSO** | **Single Sign-On**, shared sign-in across services. |
| **SAML** | **Security Assertion Markup Language**, here used with Microsoft Entra ID for engineers' Client VPN. |
| **OIDC** | **OpenID Connect**, used to federate GitHub Actions into AWS without permanent credentials. |
| **STS** | **Security Token Service**, issues temporary AWS credentials for an assumed role. |
| **MFA** | **Multi-Factor Authentication**, an additional login verification factor. |
| **WAF** | **Web Application Firewall**, HTTP filtering via AWS WAF or Cloudflare in this design. |
| **KMS** | **Key Management Service**, AWS encryption-key management. |
| **TLS** | **Transport Layer Security**, encryption in transit. |
| **PII** | **Personally Identifiable Information**; technical logs may contain it too. |
| **GDPR** | **General Data Protection Regulation**, European personal-data law. |
| **DPA** | **Data Processing Agreement**, contractual rules for processing personal data. |
| **OTel** | **OpenTelemetry**, instrumentation for metrics, logs and distributed traces. |

## Measurements and AI

| Term | Explanation |
| --- | --- |
| **RPS** | **Requests Per Second**, usually HTTP requests. It is not the number of business events per second; a single batch can contain many events. |
| **p95 / p99** | The 95th / 99th latency percentile: 95% / 99% of observations are at or below it. |
| **IOPS** | **Input/Output Operations Per Second**, storage operation throughput. |
| **LLM** | **Large Language Model**, used by the server to produce AI activity reports. |
| **GenAI** | **Generative Artificial Intelligence**. |
| **CDN** | **Content Delivery Network**. |

**One useful calculation:** one million *events* during a peak hour average **277.8 events/second for that hour**. With ten events in each HTTP batch, the request rate is about **27.8 batches/second**, not 277.8.
