# 📜 UNIT VI — PART 5: GOVERNANCE AND COMPLIANCE AUDITING

> **Covered in this document:** what **cloud governance** is and why it exists (speed with control) → governance domains (cost, security, compliance, operations, resources, identity, data) → the **AWS Cloud Adoption Framework (CAF)** perspectives → **policy → standard → guardrail** hierarchy and the four guardrail types (**preventive, detective, responsive, proactive**) → **multi-account strategy and landing zones** (Organizations, OUs, Control Tower, account vending) → **preventive controls** (SCPs, tag policies, IAM boundaries, CloudFormation Hooks/Guard, Service Catalog, IaC-only) with **validated policies** → **detective controls** (**AWS Config** rules and conformance packs, CloudTrail, Security Hub, GuardDuty, Access Analyzer, Inspector, Macie) with a **validated Config template** → **responsive controls** (auto-remediation with EventBridge/Lambda/SSM) → **governance of identity, resources, data, cost and operations** → **compliance fundamentals** (frameworks and regulations: ISO 27001, SOC 2, PCI DSS, HIPAA, GDPR, India's DPDP Act, NIST, CIS; shared responsibility in audits; AWS Artifact) → **compliance auditing** (audit lifecycle, controls, evidence, audit trails, continuous compliance, AWS Audit Manager) → a **tested compliance auditor script** (find, report, remediate, re-audit) → **control-to-evidence mapping** → **data governance** (classification, residency, retention, privacy) → **risk management** (risk register, treatment options) → **resilience/BCP governance** → **operating model** (CCoE, RACI, review cadence) → **Azure and GCP governance equivalents** → a **governance baseline checklist** → common mistakes → viva → master sheet.

---

Absolutely mate. 😤🔥 Parts 1-4 built and optimized. Part 5 is the syllabus item **"Governance, compliance auditing"**: how organizations keep thousands of cloud resources **safe, compliant, cost-aware and consistent** without slowing teams down.

---

# 1️⃣ WHAT IS CLOUD GOVERNANCE? ⭐⭐⭐

> **Cloud governance** is the set of **policies, processes, roles and technical controls** that ensure cloud resources are used **securely, compliantly, cost-effectively and in line with business objectives**, while still allowing teams to move quickly.

```
Traffic-rules analogy 🚦: governance is the road system. Speed limits, lanes, signals and cameras don't stop you from driving;
they let thousands of drivers move quickly WITHOUT crashing. Bad governance = either no rules (chaos) or a toll booth at every junction (nobody ships).
GOAL: "guardrails, not gates" - safe by default, self-service within boundaries, evidence generated automatically.
```

## 1.1 Why governance is needed in the cloud

| Cloud trait (Units I-V) | Governance risk |
|---|---|
| Self-service provisioning in minutes | Shadow IT, sprawl, untracked resources |
| Variable, pay-as-you-go cost | Budget overruns (Parts 3-4) |
| Shared responsibility | Misconfigurations on the customer side (Unit V) |
| Many accounts/regions/teams | Inconsistent standards |
| Fast delivery pipelines | Changes without review/evidence |
| Regulated data | Compliance violations, fines, breaches |
| Vendor-specific services | Lock-in and exit risk |

## 1.2 The governance domains ⭐

| Domain | Questions governance answers | Typical controls |
|---|---|---|
| **Identity & access** | Who can do what? | SSO/MFA, least privilege, boundaries, access reviews |
| **Security** | Are workloads and data protected? | Baselines, encryption, network rules, scanning, detection |
| **Compliance** | Do we meet laws, standards, contracts? | Frameworks, evidence, audits, policy-as-code |
| **Cost** | Are we spending wisely? | Tags, budgets, quotas, approvals (Parts 3-4) |
| **Operations/reliability** | Can we run and recover? | Monitoring, backups, DR, change management |
| **Resource management** | Is the estate consistent and inventoried? | Naming, tagging, IaC, golden templates, lifecycle |
| **Data** | Where is data, who owns it, how long do we keep it? | Classification, residency, retention, privacy |
| **Vendor/third-party** | Are suppliers and lock-in managed? | Contracts/SLAs, exit plans, portability |

## 1.3 AWS Cloud Adoption Framework (CAF) perspectives ⭐

| Perspective | Focus |
|---|---|
| **Business** | Strategy, value, portfolio, FinOps alignment |
| **People** | Culture, skills, change management, CCoE |
| **Governance** | Policies, risk, programs, cloud financial management |
| **Platform** | Architecture, landing zone, CI/CD, platform engineering |
| **Security** | Controls, IAM, detection, response |
| **Operations** | Observability, incident, change, reliability |

(Azure has a similar **Cloud Adoption Framework** with strategy, plan, ready, adopt, govern, manage stages; Google has its own **Cloud Adoption Framework**.)

---

# 2️⃣ FROM POLICY TO GUARDRAIL ⭐⭐⭐

```
POLICY      (WHAT and WHY)        "All production data must be encrypted at rest."
STANDARD    (HOW, in general)     "Use AES-256 with a customer-managed KMS key; keys rotate yearly."
PROCEDURE   (steps for people)    "How to request a KMS key."
GUARDRAIL   (automated rule)      SCP/Config rule/Kyverno policy/IaC check that PREVENTS or DETECTS violations automatically.
EVIDENCE    (proof)               Config compliance report, CloudTrail logs, Audit Manager assessment.
```

## 2.1 The four types of guardrails ⭐⭐⭐ (very common exam question)

| Type | When it acts | Purpose | Examples |
|---|---|---|---|
| **Preventive** | **Before** the action (blocks it) | Make violations impossible | **SCPs** (deny unsupported regions), IAM permission boundaries, **tag enforcement** (`aws:RequestTag`), CloudFormation **Hooks**, Service Catalog constraints, S3 Block Public Access |
| **Proactive** | **Before provisioning**, in the pipeline (checks templates) | Catch non-compliant IaC early (shift-left) | Checkov/cfn-guard/OPA/Conftest in CI (Units II, V), CloudFormation Hooks, Control Tower proactive controls, Infracost policies |
| **Detective** | **After** the resource exists | Find drift/non-compliance and alert | **AWS Config rules**, Security Hub, GuardDuty, Access Analyzer, Inspector, CloudTrail analysis, Trusted Advisor |
| **Responsive (corrective)** | **After detection**, automatically fixes | Shorten exposure time | Config remediation (SSM Automation), EventBridge → Lambda (e.g., re-enable S3 Block Public Access), quarantine security group |

```
BEST PRACTICE: layer them: PREVENT what you can (hard rules), CATCH the rest early (proactive in CI/CD), DETECT drift (Config), and AUTO-REMEDIATE safely.
```

---

# 3️⃣ MULTI-ACCOUNT STRATEGY AND LANDING ZONES ⭐⭐⭐

> **A landing zone** is a pre-configured, secure, multi-account cloud environment with baseline networking, identity, logging, security and governance: the "paved foundation" where workloads are deployed.

## 3.1 Why multiple accounts?

```
An AWS ACCOUNT is the strongest boundary for: security (blast radius), billing/cost allocation, quotas, compliance scope, team autonomy.
Instead of one account for everything, use many accounts organized by purpose.
```

## 3.2 AWS Organizations structure (typical)

```
Management (payer) account                  ← billing only; almost no workloads; tightly secured
 └── Root
      ├── OU: Security        → Log Archive account (immutable logs) · Security Tooling/Audit account (GuardDuty, Security Hub, Config aggregator)
      ├── OU: Infrastructure  → Network account (Transit Gateway, shared VPCs, DNS) · Shared Services (CI/CD, registries)
      ├── OU: Workloads
      │    ├── OU: Prod        → app-A-prod, app-B-prod       (strictest SCPs)
      │    └── OU: NonProd     → app-A-dev, app-A-test        (more permissive, budget actions)
      ├── OU: Sandbox         → learner/experiment accounts (strict budgets, auto-cleanup)
      └── OU: Suspended       → decommissioned accounts (deny-all SCP)
```

| Concept | Meaning |
|---|---|
| **Organization / Root / OU / Account** | Hierarchy; policies attach at root, OU or account and are **inherited** downward |
| **Management account** | Creates the org, pays the bill; SCPs do **not** restrict it: keep it minimal |
| **Delegated administrator** | Run services (GuardDuty, Config, Security Hub, Cost tools) from a member account instead of the management account |
| **Consolidated billing** | One bill, shared discounts and commitments (Part 4) |
| **Policy types** | **SCPs** (permission guardrails), **tag policies**, **backup policies**, **AI services opt-out policies**, resource control policies |
| **Account vending (Account Factory)** | Automated creation of new accounts with baselines/budgets/tags (Control Tower, Terraform/AFT) |

## 3.3 AWS Control Tower ⭐

> **AWS Control Tower** sets up and governs a secure multi-account landing zone using **blueprints, controls (guardrails), Account Factory and a dashboard**, built on Organizations, IAM Identity Center, Config, CloudTrail, CloudFormation StackSets and SCPs.

| Feature | Meaning |
|---|---|
| **Landing zone** | Management, Log Archive and Audit accounts + OUs + baseline |
| **Controls** (formerly guardrails) | **Preventive** (SCPs), **detective** (Config rules), **proactive** (CloudFormation Hooks); categorized as mandatory, strongly recommended, elective |
| **Account Factory / AFT / Customizations (CfCT)** | Standardized, automated account provisioning and baseline customizations |
| **Dashboard** | Compliance status of controls across accounts and OUs |
| **IAM Identity Center integration** | Central SSO and permission sets |

Alternatives/extensions: **AWS Landing Zone Accelerator**, **Terraform Account Factory (AFT)**, **Cloud Foundation Toolkit**, Azure **Landing Zones (Enterprise-Scale)**, GCP **Cloud Foundation**.

---

# 4️⃣ PREVENTIVE CONTROLS ⭐⭐⭐ (VALIDATED EXAMPLES)

## 4.1 Service Control Policies (SCPs) (`scp-guardrails.json`, validated)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Sid": "DenyLeavingOrganization", "Effect": "Deny", "Action": "organizations:LeaveOrganization", "Resource": "*" },
    { "Sid": "DenyDisablingSecurityServices", "Effect": "Deny",
      "Action": ["cloudtrail:StopLogging", "cloudtrail:DeleteTrail", "config:StopConfigurationRecorder", "config:DeleteConfigurationRecorder", "guardduty:DeleteDetector"],
      "Resource": "*" },
    { "Sid": "DenyRootUserActions", "Effect": "Deny", "Action": "*", "Resource": "*",
      "Condition": { "StringLike": { "aws:PrincipalArn": "arn:aws:iam::*:root" } } },
    { "Sid": "DenyUnapprovedRegions", "Effect": "Deny",
      "NotAction": ["iam:*", "organizations:*", "sts:*", "support:*", "cloudfront:*", "route53:*", "budgets:*", "ce:*"],
      "Resource": "*", "Condition": { "StringNotEquals": { "aws:RequestedRegion": ["ap-south-1", "us-east-1"] } } },
    { "Sid": "RequireIMDSv2", "Effect": "Deny", "Action": "ec2:RunInstances", "Resource": "arn:aws:ec2:*:*:instance/*",
      "Condition": { "StringNotEquals": { "ec2:MetadataHttpTokens": "required" } } }
  ]
}
```

What each statement enforces: **account cannot leave the org**; **security logging can't be switched off**; **root user is blocked in member accounts** (use roles); **only approved regions** (also reduces attack surface and data-residency risk); **IMDSv2 required** (Unit V Part 3 SSRF defense).

```bash
aws organizations create-policy --name org-guardrails --description "Baseline guardrails" --type SERVICE_CONTROL_POLICY --content file://scp-guardrails.json
aws organizations attach-policy --policy-id p-xxxxxxxx --target-id ou-xxxx-xxxxxxxx           # attach to an OU (test on a sandbox OU first!)
aws organizations list-policies-for-target --target-id ou-xxxx-xxxxxxxx --filter SERVICE_CONTROL_POLICY
```

⚠️ **SCP rules:** SCPs only **limit** (never grant) permissions; they don't affect the management account; test in a sandbox OU first (a mistake can lock everyone out); keep a break-glass path; effective permissions = IAM policies ∩ SCPs ∩ boundaries.

## 4.2 Tag policies (`tag-policy.json`, validated)

```json
{ "tags": {
    "Environment": { "tag_key": { "@@assign": "Environment" },
                     "tag_value": { "@@assign": ["dev", "test", "staging", "prod"] },
                     "enforced_for": { "@@assign": ["ec2:instance", "rds:db"] } },
    "CostCenter":  { "tag_key": { "@@assign": "CostCenter" } } } }
```

Tag policies standardize **keys and allowed values** (and, with `enforced_for`, block non-compliant tagging for supported resource types). Combine with the **required-tag deny** condition (Part 4 §8.3) and the Config `required-tags` rule.

## 4.3 Other preventive/proactive mechanisms

| Mechanism | Use |
|---|---|
| **IAM permission boundaries** | Delegate role creation safely (Unit V Part 3) |
| **S3 Block Public Access (account/org level)** | Make public buckets impossible |
| **Service Catalog** | Publish **approved, pre-hardened products** (CloudFormation/Terraform) developers can launch; constraints and launch roles |
| **IaC only + CI/CD** | Humans don't click in prod; pipelines enforce checks (Units II-III) |
| **CloudFormation Hooks / cfn-guard** | Validate resources **before** provisioning |
| **Policy as code** (OPA/Conftest, Checkov, Sentinel, Kyverno) | Reviewable, testable rules (Unit V) |
| **Service Quotas** | Cap resource counts (prevent runaway GPU clusters) |
| **Budgets with actions** | Cost-based preventive responses (Part 4) |
| **VPC/network baselines** | No default VPC use, private subnets, central egress (Part 6) |
| **Approved AMIs/images** (EC2 Image Builder, ECR policies) | Only hardened images run |

---

# 5️⃣ DETECTIVE CONTROLS ⭐⭐⭐

## 5.1 AWS Config: continuous configuration compliance

> **AWS Config** records the **configuration history** of resources and evaluates them against **rules** (managed or custom), reporting **COMPLIANT / NON_COMPLIANT** continuously. It answers "what changed?" and "does it comply?".

| Concept | Meaning |
|---|---|
| **Configuration recorder** | Records resource configurations/changes (turn on in each region/account) |
| **Configuration item** | Snapshot of a resource's configuration at a time |
| **Config rule** | Check evaluated on change or periodically; **managed rules** (AWS-provided, 300+) or **custom** (Lambda/Guard) |
| **Conformance pack** | A bundle of rules + remediation as one deployable unit (e.g., CIS, PCI, NIST, "Operational Best Practices") |
| **Aggregator** | Combine compliance data across accounts/regions (delegated admin/audit account) |
| **Remediation action** | Auto/manual fix via **SSM Automation** documents |
| **Advanced queries** | SQL-like queries over the resource inventory |

### Validated baseline template (`config-baseline.yaml`, passes `cfn-lint`)

```yaml
Resources:
  S3NoPublicRead:   { Type: AWS::Config::ConfigRule, Properties: { ConfigRuleName: s3-bucket-public-read-prohibited,  Source: { Owner: AWS, SourceIdentifier: S3_BUCKET_PUBLIC_READ_PROHIBITED } } }
  S3NoPublicWrite:  { Type: AWS::Config::ConfigRule, Properties: { ConfigRuleName: s3-bucket-public-write-prohibited, Source: { Owner: AWS, SourceIdentifier: S3_BUCKET_PUBLIC_WRITE_PROHIBITED } } }
  EncryptedVolumes: { Type: AWS::Config::ConfigRule, Properties: { ConfigRuleName: encrypted-volumes,                  Source: { Owner: AWS, SourceIdentifier: ENCRYPTED_VOLUMES } } }
  RestrictedSSH:    { Type: AWS::Config::ConfigRule, Properties: { ConfigRuleName: restricted-ssh,                     Source: { Owner: AWS, SourceIdentifier: INCOMING_SSH_DISABLED } } }
  RequiredTags:
    Type: AWS::Config::ConfigRule
    Properties:
      ConfigRuleName: required-tags
      InputParameters: { tag1Key: Owner, tag2Key: Environment }
      Scope: { ComplianceResourceTypes: ["AWS::EC2::Instance", "AWS::EC2::Volume", "AWS::RDS::DBInstance", "AWS::S3::Bucket"] }
      Source: { Owner: AWS, SourceIdentifier: REQUIRED_TAGS }
  RootMfa:          { Type: AWS::Config::ConfigRule, Properties: { ConfigRuleName: root-account-mfa-enabled,           Source: { Owner: AWS, SourceIdentifier: ROOT_ACCOUNT_MFA_ENABLED } } }
  IamUserMfa:       { Type: AWS::Config::ConfigRule, Properties: { ConfigRuleName: iam-user-mfa-enabled,               Source: { Owner: AWS, SourceIdentifier: IAM_USER_MFA_ENABLED } } }
  CloudTrailOn:     { Type: AWS::Config::ConfigRule, Properties: { ConfigRuleName: cloudtrail-enabled,                 Source: { Owner: AWS, SourceIdentifier: CLOUD_TRAIL_ENABLED } } }
  RdsEncrypted:     { Type: AWS::Config::ConfigRule, Properties: { ConfigRuleName: rds-storage-encrypted,              Source: { Owner: AWS, SourceIdentifier: RDS_STORAGE_ENCRYPTED } } }
  RdsNotPublic:     { Type: AWS::Config::ConfigRule, Properties: { ConfigRuleName: rds-instance-public-access-check,   Source: { Owner: AWS, SourceIdentifier: RDS_INSTANCE_PUBLIC_ACCESS_CHECK } } }
  Imdsv2:           { Type: AWS::Config::ConfigRule, Properties: { ConfigRuleName: ec2-imdsv2-check,                   Source: { Owner: AWS, SourceIdentifier: EC2_IMDSV2_CHECK } } }
```

(The bundle's full file uses expanded YAML; rule identifiers evolve: check the Config managed-rules list for current names. The Config **recorder and delivery channel must exist** before rules evaluate.)

```bash
aws configservice describe-configuration-recorders
aws configservice describe-compliance-by-config-rule --query "ComplianceByConfigRules[].[ConfigRuleName,Compliance.ComplianceType]" --output table
aws configservice get-compliance-details-by-config-rule --config-rule-name s3-bucket-public-read-prohibited --compliance-types NON_COMPLIANT
aws configservice get-resource-config-history --resource-type AWS::EC2::SecurityGroup --resource-id sg-0123456789abcdef0     # who/what changed
aws configservice select-resource-config --expression "SELECT resourceId, resourceType WHERE resourceType = 'AWS::EC2::Instance' AND tags.tag = 'Environment=dev'"
```

## 5.2 The detective services (recap and roles) ⭐

| Service | Role in governance/audit |
|---|---|
| **CloudTrail** (organization trail, all regions, log file validation, immutable S3 + Object Lock, CloudTrail Lake queries) | **Audit trail**: who did what, when, from where (accountability) |
| **AWS Config** | Resource configuration history + continuous compliance |
| **Security Hub** | Aggregates findings; runs standards (**AWS Foundational Security Best Practices, CIS AWS Foundations, PCI DSS, NIST 800-53**) |
| **GuardDuty** | Threat detection (Unit V) |
| **IAM Access Analyzer** | External and unused access findings; policy validation |
| **Inspector / Macie** | Vulnerabilities / sensitive-data discovery |
| **Trusted Advisor** | Best-practice checks (cost, security, limits, fault tolerance) |
| **Systems Manager (Compliance, Patch Manager, State Manager)** | Patch and configuration compliance of instances |
| **Audit Manager** | Collects evidence automatically against frameworks (Section 9) |
| **Azure/GCP** | Azure Policy compliance + Defender for Cloud; GCP Security Command Center |

```bash
# organization-wide, tamper-evident audit trail
aws cloudtrail create-trail --name org-trail --s3-bucket-name my-org-cloudtrail-logs --is-multi-region-trail --is-organization-trail --enable-log-file-validation
aws cloudtrail start-logging --name org-trail
aws securityhub enable-security-hub --enable-default-standards
aws securityhub get-findings --filters '{"SeverityLabel":[{"Value":"CRITICAL","Comparison":"EQUALS"}],"RecordState":[{"Value":"ACTIVE","Comparison":"EQUALS"}]}' --max-items 5
```

---

# 6️⃣ RESPONSIVE CONTROLS: AUTO-REMEDIATION 🔧

```
DETECT (Config rule NON_COMPLIANT / Security Hub finding / GuardDuty alert)
   → EventBridge rule → Lambda or SSM Automation → FIX (re-enable S3 Block Public Access, remove 0.0.0.0/0 from a security group, stop/quarantine instance,
                                                    attach deny policy to a compromised key, add missing tag, enable encryption) → NOTIFY (SNS/Slack) + record evidence
```

Rules for safe auto-remediation: **start with notify-only**, then auto-fix low-risk items; use **least-privilege remediation roles**; keep **exception tags/lists** with expiry; make fixes **idempotent**; log every action; never auto-delete data; test in non-prod. Config **remediation actions** can run managed SSM documents (e.g., disable public access, enable encryption) in manual or automatic mode.

---

# 7️⃣ GOVERNING IDENTITY, RESOURCES, DATA, COST AND OPERATIONS 🧱

| Area | Governance practices |
|---|---|
| **Identity** | SSO + MFA only; no long-lived keys; permission sets by role; access reviews (quarterly) and unused-access cleanup; break-glass procedure; separation of duties; privileged access via PIM/JIT (Unit V) |
| **Resources** | Mandatory **tagging**, **naming convention** (`<env>-<app>-<resource>-<region>`), **IaC only**, golden AMIs/modules/Service Catalog products, **drift detection** (Unit II), lifecycle (TTL tags, decommission process), **Service Quotas** |
| **Network** | Central network account, approved CIDR plan (IPAM), no public subnets for data tier, central egress/inspection (Part 6) |
| **Data** | Classification, ownership, retention, encryption, residency (Section 11) |
| **Cost** | Budgets/anomaly/tags/approval for large spend (Part 4) |
| **Change management** | Pull-request review, CI/CD pipelines, approvals for prod, change records generated automatically (Unit III), maintenance windows, rollback plans |
| **Operations** | Standard monitoring/alerting baselines (Unit IV), runbooks, on-call, SLOs, patching policy, backup policy |
| **Vendors/third parties** | Risk assessment, contracts/SLAs, data processing agreements, exit strategy, SaaS inventory |

---

# 8️⃣ COMPLIANCE FUNDAMENTALS ⭐⭐⭐

> **Compliance** = demonstrating that you meet **laws, regulations, standards and contractual obligations**. **Governance** defines the rules; **compliance** proves you follow them (and **auditing** is the independent check).

## 8.1 Common frameworks and regulations ⭐

| Framework/Regulation | Scope | Key ideas |
|---|---|---|
| **ISO/IEC 27001** (+27017 cloud, 27018 PII in cloud, 27701 privacy) | Information security management system (ISMS) | Risk-based controls (Annex A), certification by accredited auditors |
| **SOC 2** (AICPA) | Service organizations: Security, Availability, Processing integrity, Confidentiality, Privacy | Type I (design at a point in time) vs Type II (operating effectiveness over a period) |
| **PCI DSS 4.0/4.0.1** | Payment card data | Network segmentation, encryption, MFA, logging, vulnerability management |
| **HIPAA** (US) | Health information | Safeguards, BAAs with providers |
| **GDPR** (EU) | Personal data of EU residents | Lawful basis/consent, data subject rights, breach notification within 72 h, DPAs, cross-border transfer rules |
| **India DPDP Act 2023 (and Rules)** | Digital personal data in India | Consent, purpose limitation, data principal rights, breach reporting, significant data fiduciary duties (check current implementation timelines) |
| **CERT-In directions (India, 2022)** | Cyber incidents | Report specified incidents within **6 hours**; keep logs for 180 days (check the current text) |
| **NIST CSF 2.0 / NIST SP 800-53** | Cybersecurity framework / control catalog | Govern, Identify, Protect, Detect, Respond, Recover |
| **CIS Benchmarks/Controls** | Hardening baselines (AWS, Azure, Linux, Docker, Kubernetes) | Level 1 (basic) / Level 2 (defense in depth) |
| **FedRAMP, StateRAMP, IRAP, C5, MTCS** | Government cloud authorizations by country | Provider-side assurance |
| **Sector rules** (RBI, SEBI, IRDAI, DORA/NIS2 in EU) | Financial/critical sectors | Outsourcing, resilience, exit plans, incident reporting |

(Always cite the framework version/year and say "as of" in exams; requirements evolve.)

## 8.2 Shared responsibility in compliance ⭐

```
PROVIDER: certifies its infrastructure and services (ISO 27001, SOC 1/2/3, PCI DSS, FedRAMP...). Evidence: AWS ARTIFACT (download compliance reports and agreements such as BAAs/DPAs on demand).
YOU:      must configure services compliantly and prove it: a service being "PCI compliant" does NOT make YOUR application compliant.
→ Use the provider's reports as INHERITED controls, then implement and evidence YOUR controls (IAM, encryption, logging, patching, data handling).
```

## 8.3 Data residency, sovereignty and privacy

| Concept | Meaning | Controls |
|---|---|---|
| **Data residency** | Where data is stored | Choose regions; SCP region deny; replication rules |
| **Data sovereignty** | Which country's laws apply | Contracts, sovereign clouds/regions, key custody (HYOK/BYOK) |
| **Data classification** | Public / Internal / Confidential / Restricted | Tags (`DataClass`), Macie discovery, access/encryption policy by class |
| **Retention and deletion** | Keep as required, delete when due | S3 lifecycle, backup policies, legal holds (Object Lock) |
| **Privacy by design** | Minimize, mask, pseudonymize | Tokenization, field-level encryption, log redaction (Unit IV/V) |
| **Data subject rights** | Access, correction, erasure | Searchable data maps, deletion workflows |

---

# 9️⃣ COMPLIANCE AUDITING ⭐⭐⭐ (SYLLABUS: "COMPLIANCE AUDITING")

> A **compliance audit** is a systematic, independent examination of whether controls are **designed properly and operating effectively** and whether **evidence** proves compliance with a standard or regulation.

## 9.1 Audit types

| Type | By whom | Purpose |
|---|---|---|
| **Internal audit** | Your own audit/GRC team | Readiness, continuous improvement |
| **External audit/certification** | Accredited third party (ISO, SOC 2 CPA firm, QSA for PCI) | Formal attestation/certificate |
| **Customer/regulator audit** | Customers or authorities | Contractual/legal oversight |
| **Self-assessment** | Team with checklists (CIS, Well-Architected review) | Quick posture check |
| **Penetration test / vulnerability assessment** | Security testers | Technical control validation (Unit V) |

## 9.2 The audit lifecycle ⭐⭐⭐

```
1. SCOPE         which accounts, systems, data, locations, time period, standards?
2. CONTROLS      map requirements → your controls (control matrix); identify inherited (provider) vs your controls
3. EVIDENCE      collect proof: configurations, policies, logs, tickets, screenshots, reports (automate!)
4. TEST          sample/verify design effectiveness and operating effectiveness over the audit period
5. FINDINGS      non-conformities/gaps rated by severity with root cause
6. REMEDIATE     fix, assign owners and dates, re-test
7. REPORT        audit report/attestation/certificate; management response
8. MONITOR       continuous compliance, internal audits, annual surveillance; feed lessons back into governance
```

## 9.3 Evidence: what auditors ask for (and where it comes from) ⭐⭐

| Control objective | Example control | AWS evidence source |
|---|---|---|
| Access is restricted and reviewed | Least privilege, MFA, quarterly access review | IAM credential report, Access Analyzer, Identity Center assignments, access-review tickets |
| All activity is logged and tamper-evident | Org CloudTrail with validation, immutable log bucket | CloudTrail config, log file validation, S3 Object Lock, CloudTrail Lake queries |
| Data encrypted at rest/in transit | KMS-encrypted EBS/S3/RDS, TLS-only | Config rules (encrypted-volumes, rds-storage-encrypted), KMS key policies, bucket policies |
| Network is segmented | Private subnets, restricted SGs | Config rules (restricted-ssh), VPC Flow Logs, SG/NACL exports |
| Changes are controlled | PR review, CI/CD approvals, IaC | Git history, pipeline logs, change tickets, CloudFormation/Terraform plans (Units II-III) |
| Vulnerabilities are managed | Scanning + patch SLAs | Inspector findings, Patch Manager compliance, pipeline scan reports (Unit V) |
| Backups and DR tested | Backup policy, restore tests | AWS Backup reports, DR test records |
| Incidents are handled | IR plan, detection, postmortems | GuardDuty/Security Hub findings, incident tickets, postmortems (Unit IV) |
| Asset inventory exists | Tagging, CMDB | Config inventory, Resource Explorer, tag reports |
| Personnel and vendors managed | Training, contracts | HR/GRC records, AWS Artifact agreements |

## 9.4 Audit trail requirements ✅

```
✔ Centralized, immutable logs (separate Log Archive account; S3 Object Lock/WORM; log file validation) ✔ Retention matching regulation (e.g., 1 year hot + archive; CERT-In 180 days minimum)
✔ Time synchronization (NTP) and consistent time zones/UTC ✔ Log integrity: who can delete logs? (nobody, via SCP + bucket policy)
✔ Coverage: management events (all), data events for sensitive S3/Lambda, VPC Flow Logs, DNS logs, application audit logs ✔ Alerts on trail tampering (StopLogging, DeleteTrail)
✔ Evidence of review: log reviews/alert triage tickets
```

## 9.5 Continuous compliance and compliance-as-code ⭐

```
OLD: annual audit panic - gather screenshots for weeks.       NEW: controls run continuously; evidence is collected automatically; auditors get read-only access to dashboards/reports.
Pipeline: IaC scanning (Checkov/cfn-guard) → deploy → Config rules/Security Hub detect drift → auto-remediate/ticket → Audit Manager collects evidence → dashboards/KPIs.
```

**AWS Audit Manager:** prebuilt assessment frameworks (SOC 2, PCI DSS, HIPAA, NIST 800-53, GDPR, ISO 27001 mappings and custom), **automatically collects evidence** (from CloudTrail, Config, Security Hub, API calls), organizes it by control, supports **assessment reports** and delegation to reviewers. **AWS Artifact:** provider compliance reports and agreements. **Azure:** Defender for Cloud **regulatory compliance dashboard**, **Microsoft Purview Compliance Manager**, Service Trust Portal. **GCP:** Security Command Center compliance reports, Assured Workloads, Compliance Reports Manager.

---

# 🔟 TESTED COMPLIANCE AUDITOR SCRIPT (FIND → REPORT → REMEDIATE → RE-AUDIT) 🧪 (`compliance_audit.py`)

A small read-only auditor demonstrating the audit idea for four common controls (S3 Block Public Access, no world-open SSH, encrypted EBS volumes, required tags):

```python
def check_open_ssh(ec2):
    bad = []
    for sg in ec2.describe_security_groups()["SecurityGroups"]:
        for perm in sg.get("IpPermissions", []):
            lo, hi = perm.get("FromPort", 0), perm.get("ToPort", 65535)
            if lo <= 22 <= hi and any(r.get("CidrIp") == "0.0.0.0/0" for r in perm.get("IpRanges", [])):
                bad.append(sg["GroupId"])
    return sorted(set(bad))

def check_required_tags(ec2):
    bad = []
    for r in ec2.describe_instances()["Reservations"]:
        for i in r["Instances"]:
            if i["State"]["Name"] in ("terminated", "shutting-down"):
                continue
            keys = {t["Key"] for t in i.get("Tags", [])}
            missing = [t for t in REQUIRED_TAGS if t not in keys]
            if missing:
                bad.append(f"{i['InstanceId']} (missing {','.join(missing)})")
    return bad
```

Run against a **deliberately non-compliant mock account** (tested):

```
COMPLIANCE AUDIT REPORT
======================================================================
[FAIL] S3 buckets block public access
        - open-bucket-demo
[FAIL] No security group allows SSH (22) from 0.0.0.0/0
        - sg-c6b393ace23abebc2
[FAIL] EBS volumes are encrypted
        - vol-043904ffffbad3fde
        - vol-29f06cb479552eeae
[FAIL] Instances carry required tags ('Owner', 'Environment')
        - i-959d6bf4af8c9521c (missing Owner,Environment)
======================================================================
Controls passed: 0/4
```

After remediation (enable Block Public Access, revoke the world-open SSH rule, remove non-compliant volumes/instances) the **re-audit** printed **`Controls passed: 4/4`**. This is the governance loop in miniature: **detect → report → remediate → re-verify → keep evidence**. In real life use **AWS Config + Security Hub + Audit Manager** for scale, history and attestation (the script exits non-zero when any control fails, so it can also be a **pipeline gate**).

---

# 1️⃣1️⃣ RISK MANAGEMENT AND RESILIENCE GOVERNANCE ⭐⭐

## 11.1 Risk register and treatment

```
RISK = LIKELIHOOD × IMPACT (score 1-5 each → 1-25)         Example: "S3 bucket with customer data becomes public": likelihood 3, impact 5 → 15 (High)
TREATMENT OPTIONS: MITIGATE (reduce: Block Public Access, Config rule) · AVOID (don't store the data) · TRANSFER (insurance, outsourcing/contract) · ACCEPT (document and approve)
REGISTER FIELDS: risk ID, description, owner, likelihood, impact, controls, residual risk, status, review date
```

Typical cloud risks: misconfiguration, credential compromise, insider misuse, provider outage, vendor lock-in, data residency violation, runaway cost, shadow IT, third-party breach, skills gap.

## 11.2 Business continuity and disaster recovery governance

| Term | Meaning |
|---|---|
| **RTO** (Recovery Time Objective) | Maximum acceptable downtime |
| **RPO** (Recovery Point Objective) | Maximum acceptable data loss (time since last good backup) |
| **BCP / DRP** | Business continuity plan / disaster recovery plan; roles, communication, procedures |
| **Governance activities** | Classify workloads by criticality (tiers), set RTO/RPO per tier, choose DR strategy (Part 6), run **DR tests/game days** (Unit IV), maintain **backup policies** (AWS Backup, Organizations backup policies), document and review |

## 11.3 Vendor lock-in and exit strategy

```
Mitigations: open standards (containers, Kubernetes, PostgreSQL, OpenTelemetry) · IaC abstraction (Terraform) · data export paths · multi-region/multi-cloud for critical systems where justified ·
documented exit plan and tested data portability · weigh lock-in against productivity benefits of managed services (decision recorded in an ADR).
```

---

# 1️⃣2️⃣ OPERATING MODEL: WHO DOES GOVERNANCE? 👥

| Role/team | Responsibility |
|---|---|
| **Cloud Center of Excellence (CCoE)** | Cross-functional team that sets standards, builds the landing zone/platform, trains teams, curates patterns ("paved roads") |
| **Platform/Cloud engineering** | Builds guardrails, golden pipelines, account vending |
| **Security (SecOps/AppSec) / GRC** | Control design, monitoring, audits, risk register |
| **FinOps** | Cost governance (Parts 3-4) |
| **Application/product teams** | Own their workloads within guardrails ("you build it, you run it") |
| **Internal audit / external auditors** | Independent assurance |
| **Executive sponsor/steering committee** | Risk appetite, funding, decisions on exceptions |

**RACI example for "encrypt all production data":** Responsible = application team + platform (templates); Accountable = CISO/system owner; Consulted = GRC; Informed = audit.

**Exception process:** request → risk assessment → time-boxed approval (expiry date) → compensating controls → tracked in the register → reviewed. Exceptions must **expire**.

**Review cadence:** weekly (findings triage), monthly (compliance dashboard, drift), quarterly (access reviews, DR test, policy review), annually (audit, framework updates, risk register refresh).

---

# 1️⃣3️⃣ AZURE AND GCP GOVERNANCE EQUIVALENTS ☁️

| Capability | AWS | Azure | Google Cloud |
|---|---|---|---|
| Hierarchy | Organizations → OUs → accounts | **Management groups → subscriptions → resource groups** | **Organization → folders → projects** |
| Preventive guardrails | **SCPs**, tag policies, boundaries | **Azure Policy** (effects: `deny`, `audit`, `modify`, `deployIfNotExists`), RBAC | **Organization Policy Service** (constraints), IAM deny policies |
| Detective/compliance | Config, Security Hub, Audit Manager | Policy compliance, **Defender for Cloud** (regulatory compliance), Purview | **Security Command Center**, Cloud Asset Inventory |
| Audit logs | CloudTrail | **Activity Log**, Entra audit/sign-in logs | **Cloud Audit Logs** |
| Landing zone | **Control Tower**, LZA | **Azure Landing Zones** (CAF Enterprise-Scale), Blueprints (being replaced by Template Specs/Deployment Stacks) | **Cloud Foundation Toolkit**, Assured Workloads |
| Service catalog | Service Catalog | Template Specs / Managed Applications | Service Catalog / Config Controller |
| Privileged access | IAM Identity Center + roles | **Privileged Identity Management (PIM)** | IAM conditions/PAM |
| Compliance reports | **Artifact** | **Service Trust Portal** | **Compliance Reports Manager** |
| Cost governance | Budgets/Cost tools | Cost Management + Policy | Billing budgets + org policies |

Azure Policy example (JSON): deny resources outside approved regions (similar intent to the SCP above):

```json
{ "if": { "not": { "field": "location", "in": ["centralindia", "southindia"] } },
  "then": { "effect": "deny" } }
```

---

# 1️⃣4️⃣ GOVERNANCE BASELINE CHECKLIST ✅

```
STRUCTURE:   ☐ Organizations with OUs (Security, Infrastructure, Workloads/Prod/NonProd, Sandbox, Suspended) ☐ landing zone (Control Tower/LZA/Terraform AFT) ☐ account vending with baselines
PREVENTIVE:  ☐ SCPs (regions, no leaving org, protect logging/security services, no root, IMDSv2) ☐ tag policies + required-tag enforcement ☐ S3 Block Public Access (org) ☐ boundaries for delegated admins
PROACTIVE:   ☐ IaC-only ☐ policy-as-code checks in CI (Checkov/cfn-guard/OPA) ☐ Service Catalog golden products ☐ approved images/modules
DETECTIVE:   ☐ org CloudTrail (validated, immutable) ☐ Config recorder + conformance packs + aggregator ☐ Security Hub standards ☐ GuardDuty ☐ Access Analyzer ☐ Inspector/Macie as needed
RESPONSIVE:  ☐ auto-remediation for low-risk findings (notify first) ☐ incident response runbooks ☐ exception process with expiry
IDENTITY:    ☐ SSO+MFA ☐ least-privilege permission sets ☐ quarterly access reviews ☐ break-glass
DATA:        ☐ classification tags ☐ encryption (KMS) ☐ retention/lifecycle ☐ residency controls ☐ privacy processes
COST:        ☐ budgets/anomaly detection/tags/quotas (Part 4)
RESILIENCE:  ☐ RTO/RPO per tier ☐ backup policies ☐ DR tests ☐ exit/portability plan
COMPLIANCE:  ☐ framework mapping/control matrix ☐ Artifact reports stored ☐ Audit Manager/evidence automation ☐ internal audit cadence ☐ risk register reviewed
PEOPLE:      ☐ CCoE ☐ RACI ☐ training ☐ executive sponsor ☐ KPIs (compliant resources %, mean time to remediate, exceptions open, tag coverage)
```

---

# 1️⃣5️⃣ COMMON MISTAKES 🚨

| Mistake | Impact | Fix |
|---|---|---|
| One giant account for everything | Huge blast radius, no cost/compliance boundaries | Multi-account with OUs |
| Rules only in documents, not enforced | Policies ignored | Guardrails as code (SCP/Config/CI) |
| Governance as a gate that blocks everything | Shadow IT, slow delivery | Guardrails + self-service paved roads |
| Applying SCPs straight to production | Outages/lockouts | Test in sandbox OU, staged rollout, break-glass |
| Compliance = annual screenshot hunt | Stale, costly, error-prone | Continuous compliance and automated evidence |
| Assuming provider certification covers you | Gaps in customer-side controls | Shared responsibility mapping; own controls |
| Mutable/deletable audit logs | Evidence inadmissible | Immutable central logging, validation |
| Auto-remediation without safeguards | Breaks workloads | Notify-first, exceptions, least-privilege remediation roles |
| No exception expiry | Permanent loopholes | Time-boxed exceptions |
| Ignoring data residency | Legal violations | Region controls, classification, contracts |
| No owner for findings | Backlog rots | Assign owners, SLAs, KPIs |
| Inconsistent tags/naming | Can't audit or allocate | Tag/naming policies enforced |

---

# 1️⃣6️⃣ EXAM ANSWER TEMPLATE ✍️

**Q. Explain cloud governance and compliance auditing. How are governance controls implemented in AWS?**

```
1. Intro: governance = policies + processes + controls for secure, compliant, cost-effective cloud use; "guardrails not gates"; domains table.
2. Hierarchy: policy → standard → guardrail → evidence ; four guardrail types: preventive, proactive, detective, responsive (examples).
3. Multi-account landing zone: Organizations/OUs/Control Tower diagram ; SCPs, tag policies (with a short JSON) ; IaC/Service Catalog/policy-as-code.
4. Detective: CloudTrail (org trail), Config rules/conformance packs, Security Hub, GuardDuty, Access Analyzer ; auto-remediation flow.
5. Compliance: frameworks (ISO 27001, SOC 2, PCI DSS, GDPR, DPDP, NIST, CIS) ; shared responsibility + AWS Artifact.
6. Compliance auditing: lifecycle (scope → controls → evidence → test → findings → remediate → report → monitor), evidence sources table, audit trail requirements, Audit Manager, continuous compliance.
7. Risk register/BCP-DR/vendor risk ; operating model (CCoE, RACI, cadence).
8. Azure/GCP equivalents (Azure Policy, Defender, management groups) ; conclusion.
```

---

# 1️⃣7️⃣ VIVA QUESTIONS (PART 5) 🎯

**Q1. What is cloud governance?** The policies, processes, roles and automated controls that keep cloud use secure, compliant, cost-effective and aligned with business goals without blocking teams.

**Q2. Name the types of guardrails.** Preventive (stop actions, e.g., SCPs), proactive (check IaC before deployment), detective (find drift, e.g., Config rules), responsive/corrective (auto-remediate).

**Q3. What is a landing zone and what is AWS Control Tower?** A pre-configured secure multi-account baseline; Control Tower automates it with controls, Account Factory and a compliance dashboard on top of Organizations.

**Q4. What is an SCP and what are its limits?** An Organizations policy that restricts the maximum permissions in accounts; it never grants permissions and doesn't apply to the management account.

**Q5. What does AWS Config do?** Records resource configuration history and evaluates resources against managed/custom rules to report compliance, with optional remediation.

**Q6. CloudTrail vs Config vs Security Hub?** CloudTrail logs API activity (who did what); Config tracks configuration and compliance (what changed/does it comply); Security Hub aggregates findings and runs security standards.

**Q7. What is a compliance audit and its lifecycle?** A systematic check that controls are designed and operating effectively with evidence: scope, map controls, collect evidence, test, findings, remediate, report, monitor.

**Q8. Name compliance frameworks.** ISO 27001, SOC 2, PCI DSS, HIPAA, GDPR, India's DPDP Act, NIST CSF/800-53, CIS Benchmarks.

**Q9. How does shared responsibility affect compliance?** The provider certifies its infrastructure (AWS Artifact reports), but you must configure and evidence your own controls; provider compliance doesn't make your application compliant.

**Q10. What is AWS Audit Manager?** A service that automatically collects evidence from AWS services against prebuilt/custom frameworks and produces audit-ready reports.

**Q11. How do you make audit logs trustworthy?** Org-wide CloudTrail with log file validation, centralized immutable storage (Object Lock) in a separate account, restricted deletion, retention per regulation and alerts on tampering.

**Q12. What is continuous compliance?** Automated, ongoing control checks (IaC scanning, Config rules, auto-remediation) with automatic evidence collection instead of periodic manual audits.

**Q13. How are tags governed?** Tag policies for keys/values, IaC default tags, deny-without-tag conditions, Config `required-tags` and activation of cost allocation tags.

**Q14. What are RTO and RPO?** Maximum tolerable downtime and maximum tolerable data loss; used to select DR strategies and backup frequency.

**Q15. What is a CCoE?** A Cloud Center of Excellence: cross-functional team that defines standards, builds the platform/landing zone, enables teams and drives governance.

---

# 🧠 PART 5 MASTER SHEET

```
GOVERNANCE = policies + processes + roles + automated controls → secure, compliant, cost-effective, consistent ; "guardrails, not gates" ; domains: identity, security, compliance, cost, operations, resources, data, vendors
CAF PERSPECTIVES: Business · People · Governance · Platform · Security · Operations
HIERARCHY: policy (what/why) → standard (how) → procedure → guardrail (automated) → evidence
GUARDRAILS: PREVENTIVE (SCP, boundaries, tag enforcement, S3 BPA) · PROACTIVE (IaC checks: Checkov/cfn-guard/Hooks) · DETECTIVE (Config, Security Hub, GuardDuty, Access Analyzer, CloudTrail) · RESPONSIVE (EventBridge/Lambda/SSM auto-fix)
MULTI-ACCOUNT: Organizations (root, OUs, accounts, inherited policies) · management account minimal · Security OU (Log Archive, Audit) · Infrastructure OU · Workloads (Prod/NonProd) · Sandbox · Suspended ·
               Control Tower (landing zone, controls, Account Factory, dashboard) · delegated admin · consolidated billing
SCP (validated): deny leaving org, disabling CloudTrail/Config/GuardDuty, root user, unapproved regions, non-IMDSv2 · limits only, test in sandbox OU
TAG POLICY (validated) + required-tag deny + Config required-tags
CONFIG: recorder · rules (managed/custom) · conformance packs · aggregator · remediation (SSM) · validated baseline template (cfn-lint) ; CLOUDTRAIL org trail + log validation + Object Lock ; Security Hub standards (FSBP, CIS, PCI, NIST)
COMPLIANCE: ISO 27001/27017/27018/27701 · SOC 2 (Type I vs II) · PCI DSS 4.0 · HIPAA · GDPR (72h) · DPDP 2023 · CERT-In 6h · NIST CSF 2.0/800-53 · CIS ; shared responsibility → AWS Artifact (inherit) + your controls
AUDIT LIFECYCLE: scope → controls → evidence → test (design + operating effectiveness) → findings → remediate → report → monitor ; internal vs external ; Audit Manager auto-evidence ; continuous compliance
EVIDENCE: IAM credential report · CloudTrail · Config rules · KMS/bucket policies · Git/pipeline logs · Inspector/Patch · Backup reports · GuardDuty/Security Hub · inventory
TESTED: compliance_audit.py (0/4 → 4/4 after remediation) · config-baseline.yaml (cfn-lint OK) · scp-guardrails.json + tag-policy.json (valid)
RISK: likelihood × impact ; mitigate/avoid/transfer/accept ; register ; BCP/DR: RTO/RPO, tiers, backup policies, DR tests ; vendor lock-in: open standards, IaC, exit plan
OPERATING MODEL: CCoE · platform · security/GRC · FinOps · app teams · audit · RACI · exceptions with expiry · cadence weekly/monthly/quarterly/annual
AZURE/GCP: management groups/Azure Policy (deny/audit/modify/deployIfNotExists)/Defender for Cloud/PIM · org policy/SCC/Assured Workloads
```

---

## 🫡 PART 5 STATUS

You can explain governance (domains, guardrail types, multi-account landing zones), implement preventive/detective/responsive controls with validated SCP, tag-policy and Config templates, and run compliance audits end to end (lifecycle, evidence, audit trails, continuous compliance) with a tested auditor script.

**STOP here.** Next up:

> **PART 6 — Secure Cloud Architecture (Well-Architected Framework, reference designs, network/data/identity patterns, DR strategies) 🏛️**
