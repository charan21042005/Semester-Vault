# 🏛️ UNIT VI — PART 6: SECURE CLOUD ARCHITECTURE

> **Covered in this document:** what "secure architecture" means and the **design principles** (defense in depth, least privilege, zero trust, secure by default, assume breach, automation, traceability) → the **AWS Well-Architected Framework** (six pillars, tools, lenses, review process) with **Azure and Google equivalents** → the **Security pillar** in seven areas → **threat modeling an architecture** (data-flow diagram, STRIDE, mitigations) → **reference architectures**: (1) secure 3-tier web application with a **validated CloudFormation network baseline**, (2) secure serverless API, (3) secure container/Kubernetes platform, (4) multi-account hub-and-spoke network → **network architecture** (VPC design, subnets, SG vs NACL, endpoints/PrivateLink, egress control, edge protection, hybrid connectivity) → **identity architecture** → **data architecture** (classification, encryption, keys, backups, ransomware resilience) → **application-layer security** → **logging, detection and response architecture** → **reliability and disaster recovery** (HA, fault isolation, availability math, the **four DR strategies** with RTO/RPO/cost, multi-region patterns) → performance, operational excellence and **sustainability** pillars → **trade-offs and architecture decision records (ADRs)** → **architecture review checklist** → common mistakes → viva → master sheet.

---

Absolutely mate. 😤🔥 Part 5 told you how to govern. Part 6 is the final theory piece: **"secure cloud architecture"**: putting everything from Units I-VI together into designs that are **secure, resilient, efficient and compliant**.

---

# 1️⃣ WHAT IS SECURE CLOUD ARCHITECTURE? ⭐⭐⭐

> **Secure cloud architecture** is the deliberate design of cloud workloads so that **security, resilience, compliance and cost** are built in from the start (not bolted on), using layered controls, least privilege, strong identity, encryption, segmentation, monitoring and automation.

```
BUILDING analogy 🏢: a secure building has a perimeter fence, a guarded lobby, key cards per floor, locked server rooms, cameras, alarms, fire exits and an emergency plan.
No single control is trusted alone. Cloud architecture does the same with identity, network, data, workload and detection layers.
```

## 1.1 Core design principles ⭐⭐⭐

| Principle | Meaning | Example in this course |
|---|---|---|
| **Defense in depth** | Multiple independent layers | CDN/WAF → ALB → SG → app auth → DB SG → encryption → logging |
| **Least privilege** | Minimum access for minimum time | IAM roles per workload (Unit V Part 3) |
| **Zero trust** | Never trust by location; verify identity, device, context every time | mTLS, per-request authZ, no flat networks |
| **Secure by default** | Safe configurations out of the box | S3 Block Public Access, encrypted volumes, IMDSv2 |
| **Assume breach** | Design to limit blast radius and detect quickly | Segmentation, per-service roles, short-lived creds, Falco |
| **Minimize attack surface** | Expose and install only what's needed | Private subnets, no SSH, minimal images, few ports |
| **Segregate and isolate** | Separate environments, tiers and tenants | Multi-account, VPC tiers, namespaces, NetworkPolicies |
| **Encrypt everywhere** | At rest and in transit; protect keys | KMS, TLS 1.2+/1.3 (Unit V Part 6) |
| **Automate security** | Controls as code, continuous checks | IaC + policy-as-code + auto-remediation (Parts 5, Unit V) |
| **Traceability and observability** | Log everything, alert on anomalies | CloudTrail, Flow Logs, Prometheus/Grafana (Unit IV) |
| **Design for failure** | Redundancy, graceful degradation, tested recovery | Multi-AZ, DR, chaos (Part 1, Unit IV) |
| **Keep people away from data** | Reduce manual access | Pipelines deploy, SSM Session Manager, JIT access |
| **Balance trade-offs consciously** | Security vs cost vs performance vs usability | ADRs (Section 13) |

---

# 2️⃣ THE AWS WELL-ARCHITECTED FRAMEWORK ⭐⭐⭐⭐

> **The AWS Well-Architected Framework** is a set of **best practices, design principles and questions** that help you evaluate and improve cloud architectures. It is organized into **six pillars**.

| # | Pillar | Goal | Key design principles (short) |
|---|---|---|---|
| 1 | **Operational Excellence** | Run and monitor systems, continuously improve | Operations as code, small reversible changes, refine procedures, anticipate failure, learn from failures |
| 2 | **Security** | Protect data, systems, assets | Strong identity foundation, traceability, security at all layers, automate security, protect data in transit/at rest, keep people away from data, prepare for security events |
| 3 | **Reliability** | Workloads perform their function correctly and recover from failure | Automatically recover, test recovery procedures, scale horizontally, stop guessing capacity, manage change through automation |
| 4 | **Performance Efficiency** | Use resources efficiently as demand and technology change | Democratize advanced technologies, go global in minutes, use serverless, experiment more often, mechanical sympathy |
| 5 | **Cost Optimization** | Deliver business value at the lowest price point | Cloud financial management, consumption model, measure efficiency, stop spending on undifferentiated heavy lifting, analyze/attribute expenditure (Parts 3-4) |
| 6 | **Sustainability** | Minimize environmental impact | Understand impact, set goals, maximize utilization, adopt efficient hardware/software, use managed services, reduce downstream impact |

Memory trick: **O-S-R-P-C-S** → "**O**ur **S**ystems **R**un **P**retty **C**ool **S**ustainably" (Operational excellence, Security, Reliability, Performance efficiency, Cost optimization, Sustainability). (Sustainability was added in 2021; the original framework had five pillars.)

## 2.1 Tools and process

| Item | Detail |
|---|---|
| **AWS Well-Architected Tool** (console) | Free; answer questions per pillar per workload; get **improvement plans** with risks rated High/Medium |
| **Lenses** | Extra guidance for specific domains: **Serverless**, SaaS, Machine Learning, Data Analytics, IoT, Financial Services, Container Build, Generative AI and more |
| **Review process** | Define workload → answer questions → identify high-risk issues (HRIs) → prioritize improvements → track milestones → repeat (before launch, after major changes, periodically) |
| **Well-Architected Labs** | Hands-on labs (including cost and security dashboards) |
| **Partner reviews** | AWS partners can run reviews |

## 2.2 Equivalent frameworks ☁️

| Provider | Framework | Pillars |
|---|---|---|
| **Azure** | **Azure Well-Architected Framework** | Reliability, Security, Cost Optimization, Operational Excellence, Performance Efficiency |
| **Google Cloud** | **Google Cloud Architecture Framework** (Well-Architected Framework) | System design, Operational excellence, Security/privacy/compliance, Reliability, Cost optimization, Performance optimization |
| **Industry** | NIST CSF 2.0, CIS Benchmarks, ISO 27001, Zero Trust (NIST 800-207), **CNCF/12-factor** for app design (Part 1) |

---

# 3️⃣ THE SECURITY PILLAR IN SEVEN AREAS ⭐⭐⭐

| Area | Questions it asks | Typical controls (Unit V links) |
|---|---|---|
| **1. Security foundations** | Who owns security? How do you govern accounts and workloads? | Multi-account, SCPs, shared responsibility, threat modeling (Part 5, Unit V Part 1) |
| **2. Identity and access management** | How do you manage identities and permissions? | SSO/MFA, roles, least privilege, boundaries, no long-lived keys (Unit V Part 3) |
| **3. Detection** | How do you detect security events? | CloudTrail, Config, GuardDuty, Security Hub, central logs, alerting (Unit IV) |
| **4. Infrastructure protection** | How do you protect networks and compute? | VPC design, SGs, WAF, Shield, patching, hardened images, container/K8s security (Unit V Parts 4-5) |
| **5. Data protection** | How do you classify, encrypt and protect data? | KMS, TLS, classification, backups, Block Public Access, secrets management (Unit V Part 6) |
| **6. Incident response** | How do you prepare for and respond to incidents? | Runbooks, forensics readiness, isolation automation, game days |
| **7. Application security** | How do you build and test secure software? | DevSecOps pipelines, SAST/SCA/DAST, SBOM, signing (Unit V Parts 1-2) |

---

# 4️⃣ THREAT MODELING AN ARCHITECTURE ⭐⭐

Steps (Unit V Part 1): **draw the data-flow diagram → mark trust boundaries → apply STRIDE → rate risk → choose mitigations → verify**.

## 4.1 Data-flow diagram for a web application

```
 [User browser] ─HTTPS─▶ [CDN/WAF] ─▶ [Load balancer] ═══ trust boundary ═══ [App servers/containers] ─▶ [Database]
                                                                                  │                         ▲
                                                                                  └──▶ [Secrets Manager] ───┘ (keys)
```

## 4.2 STRIDE on this design

| Threat (STRIDE) | Where | Mitigation |
|---|---|---|
| **S**poofing | Login, API calls | MFA/passkeys, JWT validation, mTLS between services |
| **T**ampering | Requests, artifacts, DB records | TLS, WAF, input validation, signed images, parameterized queries, integrity monitoring |
| **R**epudiation | "I didn't do that" | CloudTrail, application audit logs, immutable log archive |
| **I**nformation disclosure | DB, backups, logs, S3 | Encryption (KMS), private subnets, least privilege, secret management, log redaction |
| **D**enial of service | Public endpoints | CloudFront/Shield/WAF rate limits, autoscaling, queues, throttling |
| **E**levation of privilege | IAM roles, containers | Least privilege, non-root, boundaries, patching, IMDSv2, no wildcard policies |

Document the results as **architecture decisions and security requirements**, and revisit when the design changes.

---

# 5️⃣ REFERENCE ARCHITECTURE 1: SECURE 3-TIER WEB APPLICATION ⭐⭐⭐ (VALIDATED TEMPLATE)

## 5.1 Diagram

```
                        Internet
                           │
                  ┌────────▼────────┐   Route 53 (DNS, health checks) → CloudFront (CDN) + AWS WAF + Shield + ACM TLS
                  │   Edge layer    │   (blocks common attacks, rate limits, caches static content)
                  └────────┬────────┘
┌──────────────────────────▼───────────────────────────────────────────────── VPC 10.0.0.0/16 (2 AZs) ──────────────┐
│  PUBLIC SUBNETS (a,b):      Application Load Balancer (HTTPS 443 only) ── SG alb-sg: 443 from internet             │
│                              NAT Gateway (egress for private app tier)                                             │
│                                   │                                                                                │
│  PRIVATE APP SUBNETS (a,b): EC2 Auto Scaling group / ECS / EKS pods ── SG app-sg: 8080 ONLY from alb-sg            │
│                              IAM instance role (least privilege) · SSM Session Manager (no SSH) · patched AMI       │
│                                   │                                                                                │
│  ISOLATED DATA SUBNETS (a,b): RDS Multi-AZ (encrypted with KMS) ── SG db-sg: 3306 ONLY from app-sg · no internet route │
│                                                                                                                    │
│  Gateway endpoint → S3 (private)  ·  VPC Flow Logs → S3 (encrypted, versioned)  ·  CloudTrail/Config/GuardDuty on  │
└────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
        Secrets Manager (DB credentials, rotation) · KMS keys (customer managed, rotation) · CloudWatch/Prometheus + alarms (Unit IV)
```

## 5.2 Why each choice matters

| Element | Security/reliability benefit |
|---|---|
| **Three tiers in separate subnets** | Segmentation: compromise of web tier doesn't expose the DB directly |
| **SG chaining (db-sg only from app-sg, app-sg only from alb-sg)** | Identity-based rather than IP-based rules; no CIDR sprawl |
| **Data subnets with no internet route** | Database cannot call out or be reached from outside |
| **Multi-AZ everywhere** | Survives an AZ failure (Unit I, Section 12 below) |
| **NAT for private egress; S3 gateway endpoint** | Patches/packages possible without public IPs; S3 traffic stays private and avoids NAT charges (Part 3) |
| **WAF + CDN + Shield** | OWASP rule sets, rate limiting, DDoS absorption |
| **SSM Session Manager instead of SSH/bastion** | No open admin ports, session logging, IAM-controlled |
| **Instance role, no keys** | Temporary credentials only |
| **Flow Logs + CloudTrail** | Forensics and detection (Unit IV/V) |
| **KMS + TLS** | Encryption at rest and in transit |

## 5.3 Validated CloudFormation baseline (`secure-network-baseline.yaml`, passes `cfn-lint`)

The bundle contains a template creating: **VPC, 2 public + 2 private-app + 2 isolated-data subnets across 2 AZs, Internet Gateway, one NAT Gateway, route tables (data tier has no default route), S3 gateway endpoint, three chained security groups, a customer-managed KMS key with rotation, an encrypted/versioned/public-blocked S3 log bucket with a deny-insecure-transport policy, and VPC Flow Logs to S3**. Key excerpts:

```yaml
AlbSecurityGroup:
  Type: AWS::EC2::SecurityGroup
  Properties:
    GroupDescription: Load balancer - HTTPS from the internet
    VpcId: !Ref VPC
    SecurityGroupIngress: [ { IpProtocol: tcp, FromPort: 443, ToPort: 443, CidrIp: 0.0.0.0/0, Description: HTTPS from internet } ]
AppSecurityGroup:
  Type: AWS::EC2::SecurityGroup
  Properties:
    GroupDescription: App tier - only from the load balancer
    VpcId: !Ref VPC
    SecurityGroupIngress: [ { IpProtocol: tcp, FromPort: 8080, ToPort: 8080, SourceSecurityGroupId: !Ref AlbSecurityGroup, Description: App port from ALB only } ]
DbSecurityGroup:
  Type: AWS::EC2::SecurityGroup
  Properties:
    GroupDescription: Data tier - only from the app tier
    VpcId: !Ref VPC
    SecurityGroupIngress: [ { IpProtocol: tcp, FromPort: 3306, ToPort: 3306, SourceSecurityGroupId: !Ref AppSecurityGroup, Description: MySQL from app tier only } ]

DataRouteTable: { Type: AWS::EC2::RouteTable, Properties: { VpcId: !Ref VPC } }      # NO internet route: fully isolated tier
S3GatewayEndpoint:
  Type: AWS::EC2::VPCEndpoint
  Properties: { VpcId: !Ref VPC, ServiceName: !Sub "com.amazonaws.${AWS::Region}.s3", VpcEndpointType: Gateway, RouteTableIds: [ !Ref AppRouteTable, !Ref DataRouteTable ] }
FlowLog:
  Type: AWS::EC2::FlowLog
  Properties: { ResourceId: !Ref VPC, ResourceType: VPC, TrafficType: ALL, LogDestinationType: s3, LogDestination: !GetAtt LogBucket.Arn }
```

Deploy and verify (use a sandbox account; the NAT Gateway and public IPv4 cost money: delete the stack after the lab; see Part 3 hidden costs):

```bash
aws cloudformation validate-template --template-body file://secure-network-baseline.yaml
aws cloudformation create-stack --stack-name secure-net --template-body file://secure-network-baseline.yaml --parameters ParameterKey=Environment,ParameterValue=dev
aws cloudformation wait stack-create-complete --stack-name secure-net
aws ec2 describe-security-groups --filters Name=vpc-id,Values=<vpc-id> --query "SecurityGroups[].[GroupName,IpPermissions[].UserIdGroupPairs[].GroupId]"
aws cloudformation delete-stack --stack-name secure-net          # (the log bucket has DeletionPolicy Retain: delete it manually after emptying)
```

Cost-saving variants: **one NAT per AZ for production HA**, a single NAT (as here) for dev; use **VPC interface endpoints** for Secrets Manager/ECR/CloudWatch where traffic is high; consider IPv6 egress-only gateways.

## 5.4 Application tier choices

| Option | Notes |
|---|---|
| **EC2 + Auto Scaling + ALB** | Full control; patched golden AMI; Unit I labs |
| **ECS/Fargate** | Container tasks without managing servers; task roles; private subnets |
| **EKS** | Kubernetes with the Unit V Part 5 controls |
| **Elastic Beanstalk/App Runner** | Higher-level PaaS |

---

# 6️⃣ REFERENCE ARCHITECTURE 2: SECURE SERVERLESS API ⭐⭐

```
Client ─HTTPS─▶ CloudFront + WAF ─▶ API Gateway (HTTP/REST)  ── JWT/Cognito or IAM authorizer, throttling, request validation, CORS locked, access logs
                                          │
                                          ▼
                                    Lambda (one function per job; least-privilege role; env config only; secrets from Secrets Manager; reserved concurrency)
                                          │
              ┌───────────────────────────┼───────────────────────────────┐
              ▼                           ▼                               ▼
        DynamoDB (KMS, PITR)        S3 (BPA, SSE-KMS)              SQS/SNS/EventBridge (DLQ + alarms)
 Observability: CloudWatch Logs (retention) + metrics + alarms + X-Ray ; Governance: tags, budgets, Config rules ; CI/CD: SAM/Terraform + SAST/SCA scans + code signing
```

Security checklist for this design (links to Part 2 §15 and Unit V): per-function IAM roles; validate all input; WAF rules; authorizers; **no secrets in env vars**; encrypt data stores with KMS; DLQs + alarms; dependency scanning; private integration (VPC endpoints) for sensitive data paths; throttling and reserved concurrency to avoid runaway cost and DoS; separate accounts for prod.

---

# 7️⃣ REFERENCE ARCHITECTURE 3: SECURE CONTAINER/KUBERNETES PLATFORM ⭐

```
Developers → Git (branch protection) → CI (Jenkins/GitHub Actions: SAST, SCA, IaC, image scan, SBOM, cosign sign) → Private registry (ECR, immutable tags, scan on push)
      → GitOps (Argo CD/Flux) → EKS cluster (private API endpoint, KMS-encrypted secrets, audit logs, managed node groups/Bottlerocket)
            namespaces per team: Pod Security "restricted" · NetworkPolicies default-deny · RBAC via SSO groups · Kyverno (signed images only, no latest, resource limits)
            workloads: non-root, read-only FS, drop ALL caps, IRSA/Pod Identity for AWS access, External Secrets → Secrets Manager
            ingress: ALB/Gateway API + WAF + TLS (cert-manager/ACM) ; egress: controlled NAT/proxy ; mesh mTLS (optional)
            observability: Prometheus + Grafana + Loki + OpenTelemetry (Unit IV) ; runtime: Falco/GuardDuty EKS ; compliance: kube-bench/Kubescape ; cost: OpenCost/Kubecost, Karpenter/Spot
```

This is the integration of **Units I-V** into one platform.

---

# 8️⃣ REFERENCE ARCHITECTURE 4: MULTI-ACCOUNT HUB-AND-SPOKE NETWORK ⭐⭐

```
                          ┌─────────────── Network (Hub) account ───────────────┐
 On-premises ─VPN/DX────▶ │ Transit Gateway  ·  central egress (NAT/Firewall)     │ ──▶ Internet (inspected)
                          │ Inspection VPC (AWS Network Firewall / appliances)    │
                          │ Route 53 Resolver · shared services DNS · IPAM        │
                          └──────┬────────────────┬───────────────┬──────────────┘
                                 │                │               │
                         ┌───────▼──────┐  ┌──────▼───────┐ ┌─────▼────────┐
                         │ Prod spoke   │  │ NonProd spoke│ │ Shared svc    │  (each spoke = separate account + VPC; no spoke-to-spoke unless allowed)
                         │ account/VPC  │  │ account/VPC  │ │ (CI/CD, ECR)  │
                         └──────────────┘  └──────────────┘ └──────────────┘
 Security OU accounts: Log Archive (immutable logs) · Security Tooling (GuardDuty/Security Hub/Config aggregator) ; SCP guardrails at the Org (Part 5)
```

Benefits: **central control** of egress/inspection, **segmentation** between environments, **simplified connectivity** to on-premises, **non-overlapping CIDRs** via IPAM, reduced NAT/egress duplication. Alternatives: VPC peering (simple, not transitive), **PrivateLink** (expose one service privately without opening whole networks), **AWS Cloud WAN**.

---

# 9️⃣ NETWORK ARCHITECTURE PRINCIPLES ⭐⭐⭐

| Topic | Guidance |
|---|---|
| **CIDR planning** | Plan non-overlapping ranges up front (on-prem + all VPCs); leave room to grow (e.g., /16 per VPC, /24 per subnet tier); use IPAM |
| **Subnet tiers** | Public (load balancers/NAT only), private app, isolated data; same layout per AZ |
| **AZ strategy** | At least **two AZs** (three for critical); symmetrical capacity so one AZ loss doesn't overload the rest |
| **Security groups vs NACLs** | SGs: stateful, reference other SGs (primary control). NACLs: stateless subnet backstop for explicit denies/compliance |
| **Endpoints / PrivateLink** | Gateway endpoints for S3/DynamoDB (free); interface endpoints for other AWS APIs and partner services; endpoint policies restrict what's reachable |
| **Egress control** | Private subnets egress via NAT; restrict with DNS firewall/Network Firewall/proxy allow-lists; block unexpected outbound (limits malware/exfiltration) |
| **Edge protection** | CloudFront + WAF (managed rules, rate limits, bot control) + Shield; TLS with ACM; HTTP→HTTPS redirect; HSTS |
| **Admin access** | **SSM Session Manager**/EC2 Instance Connect Endpoint/VPN; no inbound SSH/RDP from the internet; MFA + logging |
| **Hybrid connectivity** | Site-to-Site VPN (encrypted over the internet) vs **Direct Connect** (dedicated, consistent latency; add MACsec/VPN for encryption) |
| **DNS** | Route 53 public/private hosted zones, health checks/failover, DNSSEC where relevant, Resolver rules |
| **Service-to-service** | mTLS (service mesh/App Mesh/VPC Lattice), identity-based authorization, no flat east-west trust |
| **Observability** | VPC Flow Logs, Traffic Mirroring (selective), ALB access logs, DNS query logs → analytics (Unit IV) |
| **Multi-tenancy** | Account/VPC/namespace isolation depending on risk |

---

# 🔟 IDENTITY AND DATA ARCHITECTURE ⭐⭐

## 10.1 Identity architecture

```
HUMANS:      IdP (Entra ID/Okta/Google) ──SAML/OIDC──▶ IAM Identity Center ──▶ permission sets ──▶ short-lived role sessions in accounts (MFA/passkeys; JIT for admin)
WORKLOADS:   instance/task/execution roles · IRSA/Pod Identity · OIDC federation for CI/CD · SPIFFE/mTLS for service identity    (no long-lived keys)
CUSTOMERS:   Cognito/Auth0/OIDC provider for app users (MFA, token lifetimes, social login), API authorizers
GOVERNANCE:  SCPs + boundaries + tag/ABAC conditions ; access reviews ; break-glass roles with alarms ; centralized audit logging
```

## 10.2 Data architecture

| Layer | Pattern |
|---|---|
| **Classification** | Public / Internal / Confidential / Restricted → tag `DataClass`; controls scale with class |
| **Encryption at rest** | KMS CMKs per environment/data class; S3 SSE-KMS, EBS/RDS encryption by default; key policies with separation of duties |
| **Encryption in transit** | TLS 1.2+/1.3 everywhere, internal too; mTLS for sensitive service-to-service paths |
| **Key custody** | CMK + rotation; CloudHSM/XKS/BYOK where regulation requires |
| **Secrets** | Secrets Manager/Parameter Store/Vault; rotation; no secrets in code (Unit V Part 6) |
| **Access** | IAM + resource policies + VPC endpoint policies + (RDS IAM auth, row/column-level controls, Lake Formation) |
| **Backups** | Automated, cross-account/cross-region copies, **AWS Backup Vault Lock (WORM)** for ransomware resilience, tested restores |
| **Data lifecycle** | Retention, archiving, deletion (privacy laws), versioning + MFA delete/Object Lock for critical data |
| **Data discovery and loss prevention** | Macie, DLP, tokenization/masking in non-prod |
| **Residency** | Region choice and SCP region guardrails (Part 5) |

**Ransomware resilience pattern:** immutable backups in a separate account + versioned S3 with Object Lock + least-privilege deletion + detection (GuardDuty/Macie) + **practiced restore**.

---

# 1️⃣1️⃣ APPLICATION-LAYER AND DETECTION/RESPONSE ARCHITECTURE ⭐⭐

## 11.1 Application layer

```
✔ DevSecOps pipeline (Unit V): secrets scan, SAST, SCA/SBOM, IaC + image scan, DAST, signing, admission policy    ✔ OWASP Top 10 controls: authZ everywhere, parameterized queries, validation, safe error handling
✔ API security: auth (OAuth2/OIDC/JWT/IAM), schema validation, rate limiting, WAF, least-privileged scopes        ✔ Session/token hygiene: short lifetimes, rotation, secure cookies, CSRF protection
✔ Dependency and base-image update automation (Renovate/Dependabot)                                              ✔ Feature flags + canary releases (Unit III) to limit blast radius
```

## 11.2 Logging, detection and response architecture ⭐

```
SOURCES: CloudTrail (org) · Config · VPC Flow Logs · ALB/WAF/CloudFront logs · DNS logs · OS/app/container logs · K8s audit · IAM Access Analyzer
   ──▶ LOG ARCHIVE ACCOUNT (S3, Object Lock, KMS)  ──▶ analytics: Athena/OpenSearch/SIEM (Security Lake, Splunk, Sentinel, Elastic) ──▶ detections + dashboards (Grafana, Unit IV)
   ──▶ GuardDuty · Security Hub (aggregated, delegated admin) ──▶ EventBridge ──▶ SOAR/Lambda playbooks (isolate instance, disable key, notify) ──▶ ticketing/on-call (Alertmanager/PagerDuty)
RESPONSE: prepare (runbooks, forensics accounts/snapshots) → detect → contain → eradicate → recover → learn ; test via game days / tabletop exercises
```

---

# 1️⃣2️⃣ RELIABILITY AND DISASTER RECOVERY ⭐⭐⭐⭐

## 12.1 High availability within a region

```
✔ Multi-AZ (compute across ≥2 AZs behind a load balancer; Multi-AZ databases; EFS/S3 are regional)       ✔ Health checks + auto-healing + Auto Scaling
✔ Stateless tiers (Part 1 Factor VI) so any instance can serve                                              ✔ Decouple with queues; timeouts, retries with backoff, circuit breakers (Part 1)
✔ Static stability: pre-provisioned capacity so an AZ failure doesn't depend on launching new instances    ✔ Limit blast radius: cell-based architecture, per-customer shards, separate accounts
✔ Capacity/quotas planned ; change management via CI/CD with safe deployments (blue/green, canary: Unit III)  ✔ Chaos engineering/game days (Unit IV)
```

## 12.2 Availability math (recap from Part 1) 🧮

```
SERIES (all must work):      A = A1 × A2 × ...         0.999 × 0.999 = 0.998   (99.8%)  → long dependency chains hurt
PARALLEL (any one suffices): A = 1 − (1−A1)(1−A2)...   1 − (0.001 × 0.001) = 0.999999 (99.9999%) → redundancy helps (if failures are independent)
Downtime per month at 99.9% ≈ 43.8 min ; 99.99% ≈ 4.4 min ; 99.999% ≈ 26 s (Unit IV nines table)
```

## 12.3 RTO, RPO and the four DR strategies ⭐⭐⭐ (very common exam question)

```
RTO = how long can we be DOWN?     RPO = how much DATA can we LOSE (time since last good copy)?
Lower RTO/RPO ⇒ higher cost and complexity.
```

| Strategy | Idea | Typical **RTO** | Typical **RPO** | Relative cost | Example |
|---|---|---|---|---|---|
| **Backup & Restore** | Back up data (and IaC) to another region/account; rebuild after a disaster | **Hours** | Hours (last backup) | **$** lowest | AWS Backup cross-region copies + CloudFormation/Terraform redeploy |
| **Pilot Light** | Core data layer always replicated and running; compute stays **off/minimal** and is scaled up on failover | **10s of minutes** | Minutes (continuous replication) | **$$** | Aurora/RDS replica in DR region + AMIs/IaC; start app servers on disaster |
| **Warm Standby** | A scaled-down but **fully functional** copy runs in the DR region; scale up on failover | **Minutes** | Seconds-minutes | **$$$** | Smaller ASG + replicated DB in region B, Route 53 failover |
| **Multi-site Active/Active** | Workload runs in **multiple regions simultaneously**, serving traffic | **Near zero** (seconds) | Near zero | **$$$$** highest | DynamoDB global tables, Aurora Global Database, Route 53 latency/weighted routing |

```
STEPS: classify workloads by criticality → set RTO/RPO per tier → choose strategy → automate failover (Route 53 health checks, scripts, IaC) → TEST regularly (a DR plan not tested is a hope).
```

## 12.4 Building blocks for multi-region designs

| Need | AWS service/pattern |
|---|---|
| Data replication | **S3 Cross-Region Replication**, **DynamoDB global tables**, **Aurora Global Database**, RDS cross-region read replicas, EBS snapshot copy, **AWS Backup** cross-region/cross-account |
| Traffic management | **Route 53** failover/latency/weighted routing + health checks, **Global Accelerator**, CloudFront origin failover |
| Infrastructure recreation | IaC (CloudFormation StackSets/Terraform) deployed to both regions (Unit II) |
| Orchestration | **AWS Elastic Disaster Recovery (DRS)** for server replication, Route 53 Application Recovery Controller (ARC) for readiness/routing control |
| Secrets/keys | Replicated secrets, **multi-Region KMS keys** (Unit V Part 6) |
| Testing | Game days, failover drills, chaos experiments (**AWS Fault Injection Service**), restore tests with timing records |

## 12.5 Backup best practices ✅

```
3-2-1 rule: 3 copies, 2 different media/services, 1 offsite (other region/account) · immutable/WORM backups (Vault Lock) · encrypted · cross-account · lifecycle/retention aligned to compliance (Part 5)
automated + monitored (alerts for failed backups) · RESTORE tests with measured RTO · include configuration/IaC/secrets/DNS, not only databases
```

---

# 1️⃣3️⃣ PERFORMANCE, OPERATIONS AND SUSTAINABILITY PILLARS (SHORT) 🌱

| Pillar | Architecture practices |
|---|---|
| **Performance efficiency** | Choose the right compute (serverless/containers/instances/GPU), caching (CDN, ElastiCache, DAX), read replicas, async processing, right-sized data stores, global edge, load testing, **performance budgets** (SLOs: Unit IV) |
| **Operational excellence** | IaC + CI/CD (Units II-III), runbooks and playbooks, observability (Unit IV), small frequent changes, post-incident reviews, game days, change/release automation, documentation as code, **ADRs** |
| **Sustainability** | Pick low-carbon regions where feasible, maximize utilization (right-size, autoscale, Spot/serverless), Graviton/efficient hardware, storage lifecycle/data minimization, managed services (shared infrastructure), reduce data movement, measure with the **Customer Carbon Footprint Tool** |
| **Cost optimization** | Parts 3-4; architecture choices (serverless vs always-on, caching, data transfer design) |

---

# 1️⃣4️⃣ TRADE-OFFS AND ARCHITECTURE DECISION RECORDS (ADRs) ⚖️⭐⭐

> Good architecture is **conscious trade-offs**. Record each significant decision in an **Architecture Decision Record (ADR)**: *context → decision → alternatives → consequences*.

| Trade-off | Examples |
|---|---|
| **Security vs usability** | MFA friction vs account takeover risk → adaptive MFA/passkeys |
| **Security vs cost** | One NAT per AZ, WAF, GuardDuty, multi-region DR cost money → risk-based decisions |
| **Reliability vs cost** | Active/active vs backup-and-restore |
| **Performance vs cost/consistency** | Strong consistency vs latency (CAP, Part 1), caching |
| **Managed vs self-managed** | Less operations and good security defaults vs lock-in and unit cost |
| **Monolith vs microservices vs serverless** | Complexity and team size vs flexibility (Part 1) |
| **Single-cloud vs multi-cloud** | Depth of managed services vs portability and resilience complexity |
| **Speed vs control** | Self-service with guardrails (Part 5) rather than gates |

ADR template:

```
# ADR-007: Use a single NAT Gateway in non-production
Status: Accepted (2026-12-01)
Context: Dev/test environments cost $33/month per NAT per AZ (Part 3); outages in dev are tolerable.
Decision: One NAT Gateway in AZ-a for dev/test; one per AZ in production.
Alternatives: NAT per AZ everywhere (higher cost); NAT instance (more ops); VPC endpoints only (not enough for internet egress).
Consequences: Cost saving ≈ $33/month per extra AZ avoided; AZ-a failure interrupts dev egress; revisit if dev becomes production-like.
```

---

# 1️⃣5️⃣ ARCHITECTURE REVIEW CHECKLIST ✅ (USE FOR ANY DESIGN OR EXAM CASE STUDY)

```
IDENTITY:     ☐ SSO+MFA/passkeys ☐ roles not keys ☐ least privilege + boundaries ☐ separation of duties ☐ break-glass
NETWORK:      ☐ tiered subnets, data tier isolated ☐ SG chaining, no 0.0.0.0/0 admin ports ☐ endpoints/PrivateLink ☐ controlled egress ☐ WAF/CDN/Shield ☐ TLS everywhere ☐ flow logs
COMPUTE:      ☐ hardened/patched images ☐ non-root, minimal ☐ IMDSv2 ☐ no SSH (SSM) ☐ autoscaling + health checks ☐ container/K8s controls (Unit V)
DATA:         ☐ classified ☐ encrypted at rest (KMS) and in transit ☐ secrets managed/rotated ☐ backups immutable + tested ☐ retention/residency
APPLICATION:  ☐ DevSecOps pipeline ☐ input validation/authZ ☐ dependency + image scanning ☐ signed artifacts ☐ rate limiting
DETECTION:    ☐ org CloudTrail + Config + GuardDuty + Security Hub ☐ centralized immutable logs ☐ alerts + runbooks (Unit IV) ☐ incident response practiced
RELIABILITY:  ☐ multi-AZ ☐ no single points of failure ☐ stateless tiers ☐ timeouts/retries/circuit breakers ☐ RTO/RPO defined, DR strategy chosen and TESTED ☐ chaos/game days
GOVERNANCE:   ☐ multi-account + SCPs ☐ tags/naming ☐ IaC-only + policy-as-code ☐ compliance mapping + evidence ☐ budgets/anomaly detection ☐ ADRs
COST/SUSTAIN: ☐ right-sized ☐ pricing mix ☐ lifecycle policies ☐ Graviton/serverless where suitable ☐ unit-cost KPIs
OPERATIONS:   ☐ observability (metrics/logs/traces/SLOs) ☐ runbooks ☐ safe deployments (canary/blue-green) ☐ post-incident reviews ☐ documentation
```

---

# 1️⃣6️⃣ COMMON MISTAKES 🚨

| Mistake | Impact | Fix |
|---|---|---|
| Everything in public subnets with public IPs | Large attack surface | Private tiers, ALB only public |
| Flat networks/shared "allow all" security groups | Easy lateral movement | SG chaining, segmentation, NetworkPolicies |
| Single AZ / single instance databases | One failure = outage | Multi-AZ, replicas |
| DR plan never tested | Fails when needed | Regular failover drills with measured RTO/RPO |
| Backups in the same account/region with delete rights | Ransomware/deletion wipes backups | Cross-account, immutable vault lock |
| Bastion hosts with open SSH | Brute-force entry | SSM Session Manager/Instance Connect Endpoint |
| Security added after launch | Costly redesign | Threat model + security requirements early |
| Over-engineering (multi-region active/active for a hobby app) | Cost/complexity | Match architecture to RTO/RPO and risk |
| Ignoring egress and data-transfer design | Cost + exfiltration risk | Endpoints, egress filtering, CDN |
| No central logging/detection | Breach goes unnoticed | Centralized immutable logs + alerts |
| Hard-coded environment/region assumptions | Not portable | 12-factor config, IaC parameters |
| No decision records | Repeated debates, lost rationale | ADRs |

---

# 1️⃣7️⃣ EXAM ANSWER TEMPLATE ✍️

**Q. Design a secure, highly available three-tier web application on AWS. Explain the security controls and DR strategy.**

```
1. Principles: defense in depth, least privilege, zero trust, assume breach, encrypt everywhere, automate, log everything (Well-Architected Security pillar).
2. Architecture diagram: Route 53 → CloudFront + WAF/Shield → ALB (public subnets, 2 AZs) → app tier (private subnets, Auto Scaling) → RDS Multi-AZ (isolated data subnets)
   + NAT, S3 endpoint, Secrets Manager, KMS, CloudTrail/Config/GuardDuty/Flow Logs.
3. Controls table by layer: identity (roles/MFA/SSO), network (SG chaining, no internet route for DB, SSM not SSH), data (KMS/TLS/backups), application (DevSecOps, input validation), detection/response.
4. Threat model: DFD + STRIDE with mitigations.
5. Reliability: multi-AZ, stateless, health checks; availability math; DR strategy chosen with RTO/RPO (e.g., warm standby) and failover test.
6. Governance and cost: multi-account, SCPs, tags, budgets, right-sizing/Savings Plans.
7. Trade-offs/ADR (e.g., single NAT in dev) ; conclusion with Well-Architected review.
```

---

# 1️⃣8️⃣ VIVA QUESTIONS (PART 6) 🎯

**Q1. What is secure cloud architecture?** Designing cloud workloads with layered controls (identity, network, data, application, detection) and resilience built in from the start, following principles like least privilege, defense in depth and zero trust.

**Q2. Name the six pillars of the AWS Well-Architected Framework.** Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization and Sustainability.

**Q3. What are the seven areas of the Security pillar?** Security foundations, identity and access management, detection, infrastructure protection, data protection, incident response and application security.

**Q4. What is defense in depth and give a cloud example?** Multiple independent layers such as WAF, load balancer, security groups, authentication, encryption and logging so one failure doesn't cause a breach.

**Q5. Why place the database in an isolated subnet?** With no internet route and a security group allowing only the app tier, it can't be reached or call out directly, limiting exposure and exfiltration.

**Q6. Security groups vs NACLs?** SGs are stateful, attached to ENIs and can reference other SGs; NACLs are stateless subnet-level rules useful as an extra backstop.

**Q7. What are VPC endpoints and PrivateLink for?** Private access to AWS services or hosted services without traversing the internet/NAT, reducing exposure and NAT cost.

**Q8. How do you manage administrative access without opening SSH?** AWS Systems Manager Session Manager or EC2 Instance Connect Endpoint with IAM control, MFA and session logging.

**Q9. Define RTO and RPO.** Recovery Time Objective is the maximum acceptable downtime; Recovery Point Objective is the maximum acceptable data loss measured in time.

**Q10. Describe the four DR strategies.** Backup and restore (hours), pilot light (core data live, compute off), warm standby (scaled-down full copy), multi-site active/active (near-zero RTO/RPO), with increasing cost.

**Q11. How does redundancy affect availability?** Components in series multiply availability (lower overall), while parallel redundant components greatly raise availability if failures are independent.

**Q12. How do you protect backups from ransomware?** Cross-account/cross-region copies, immutable vaults (Vault Lock/Object Lock), least-privilege delete rights, monitoring and regular restore tests.

**Q13. What is a hub-and-spoke network?** A central hub (Transit Gateway) connecting separate spoke VPCs/accounts with central egress/inspection, segmenting environments while simplifying connectivity.

**Q14. What is an ADR?** An Architecture Decision Record documenting context, decision, alternatives and consequences so trade-offs are explicit and reviewable.

**Q15. How would you review an architecture?** Use the Well-Architected Tool and checklists across pillars, threat model with STRIDE, identify high-risk issues, prioritize fixes and re-review periodically.

---

# 🧠 PART 6 MASTER SHEET

```
SECURE ARCHITECTURE: security + resilience + compliance + cost built in ; principles: defense in depth · least privilege · zero trust · secure by default · assume breach · minimize attack surface · segregate · encrypt everywhere · automate · traceability · design for failure
WELL-ARCHITECTED (6): Operational Excellence · Security · Reliability · Performance Efficiency · Cost Optimization · Sustainability ; Tool + lenses (Serverless, SaaS, ML...) ; review → high-risk issues → improve ; Azure WAF (5 pillars) · Google Architecture Framework
SECURITY PILLAR (7): foundations · IAM · detection · infrastructure protection · data protection · incident response · application security
THREAT MODEL: DFD + trust boundaries + STRIDE → mitigations → ADRs
3-TIER REF (validated CFN): Route 53 → CloudFront+WAF+Shield → ALB (public) → app (private, ASG, SSM, role) → RDS Multi-AZ KMS (isolated, no internet route) ; SG chaining alb→app→db ; NAT + S3 gateway endpoint ; Flow Logs ; Secrets Manager ; CloudTrail/Config/GuardDuty
SERVERLESS REF: CloudFront+WAF → API GW (authorizer, throttling) → Lambda (least-privilege, secrets mgr) → DynamoDB/S3/SQS (KMS, DLQ) ; K8S REF: signed images, PSA restricted, NetworkPolicy, Kyverno, IRSA, ESO, Falco, GitOps
HUB-AND-SPOKE: Network account (Transit Gateway, central egress/inspection, IPAM) + spoke accounts per env/team + Security OU (Log Archive, Audit) ; peering (non-transitive) · PrivateLink · Cloud WAN
NETWORK: non-overlapping CIDRs · public/app/data tiers · ≥2 AZs · SG (stateful) + NACL (stateless) · endpoints · egress control · WAF/CDN/Shield · TLS · SSM not SSH · VPN/Direct Connect · flow logs
IDENTITY: IdP → Identity Center → permission sets ; workload roles/IRSA/OIDC ; Cognito for customers ; DATA: classify · KMS · TLS · secrets · immutable cross-account backups (Vault Lock) · lifecycle · residency
DETECTION: org CloudTrail/Config/Flow Logs/WAF/DNS → Log Archive (Object Lock) → SIEM/Athena + GuardDuty/Security Hub → EventBridge → playbooks ; practice IR
RELIABILITY: multi-AZ · stateless · health checks · static stability · timeouts/retries/circuit breakers ; series ×, parallel 1−(1−A)(1−A)
DR: Backup&Restore (hours) → Pilot Light (10s of min) → Warm Standby (minutes) → Active/Active (≈0) ; RTO (downtime) vs RPO (data loss) ; Route 53/Global Accelerator, S3 CRR, DynamoDB global tables, Aurora Global, AWS Backup, Elastic DR ; TEST failovers ; 3-2-1 backups
SUSTAINABILITY: right-size, utilization, Graviton, serverless, lifecycle, region choice, carbon tool ; TRADE-OFFS: security/usability/cost/performance → ADRs ; validated: secure-network-baseline.yaml (cfn-lint OK)
```

---

## 🫡 PART 6 STATUS

You can explain and design secure cloud architectures: Well-Architected pillars and the Security pillar's seven areas, threat modeling, four reference architectures (3-tier with a validated template, serverless, Kubernetes, hub-and-spoke), network/identity/data/detection patterns, HA and the four DR strategies, and record trade-offs with ADRs.

**STOP here.** Next up:

> **PART 7 — Practical Lab Guide (Practical 10: Lambda + API Gateway + CloudWatch, Practical 11: Cost Explorer + Budgets + optimization) 🧪**
