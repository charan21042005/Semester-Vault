# 🔐 UNIT V — PART 3: CLOUD SECURITY MEASURES AND IAM

> **Covered in this document:** cloud security principles and the **shared responsibility model** by service type → the cloud security layers (identity, network, data, workload, detection, governance) → **IAM from scratch** (users, groups, roles, policies, principals, ARNs) → the **root user** → **IAM policy anatomy** (Effect, Action, Resource, Condition, Principal) → identity-based vs resource-based vs trust policies → **policy evaluation logic** (explicit deny wins) → **least privilege in practice** (custom policies, conditions, tags/ABAC, permission boundaries, SCPs) → **roles and STS** (AssumeRole, temporary credentials, instance profiles, cross-account, OIDC/web identity) → **MFA** (types, enforcing it with policy) → **RBAC design** (job-function groups) → IAM Access Analyzer, credential report, unused-access cleanup → **IAM Identity Center (SSO)** → **Azure Entra ID/RBAC comparison** → **network security** (VPC, SG vs NACL, WAF, Shield, private endpoints) → **data protection** (encryption at rest/in transit, S3 Block Public Access, KMS) → **detection and governance services** (CloudTrail, Config, GuardDuty, Security Hub, Inspector, Macie, Detective) → **CSPM** (Prowler, CIS benchmarks) → **instance metadata security (IMDSv2)** and the Capital One lesson → incident response basics → a security checklist for a new AWS account → common mistakes → viva → master sheet. (CLI practice and the full IAM lab are in **Part 8 / Practical 2**.)

---

Absolutely mate. 😤🔥 Part 2 secured the pipeline. Part 3 secures the **cloud** itself, with **IAM** (Identity and Access Management) as the star. Practical 2 comes from here.

---

# 1️⃣ CLOUD SECURITY PRINCIPLES 🌩️

> **Cloud security** = the policies, technologies and controls that protect cloud **data, applications, identities and infrastructure**.

## 1.1 The shared responsibility model (recap from Unit I, now in depth) ⭐⭐⭐

```
PROVIDER (AWS/Azure/GCP) secures the cloud itself:      YOU secure what you put and configure IN the cloud:
 physical data centers, hardware, hypervisor,             identities & access (IAM), data & encryption choices, network rules,
 global network, managed-service internals                 OS patches (IaaS), applications, configurations, logging, compliance
```

| Service type | Provider handles | You handle |
|---|---|---|
| **IaaS** (EC2, Azure VM) | Facilities, hardware, virtualization | Guest OS patching, firewall rules, apps, data, IAM |
| **PaaS** (RDS, Elastic Beanstalk, App Service) | + OS and runtime/platform | App code, data, access control, configuration |
| **SaaS** (Microsoft 365, Gmail) | + the application | Users, data classification, access settings, MFA |
| **Serverless** (Lambda) | + servers/runtime | Function code, permissions (IAM role), secrets, event inputs |

**Most cloud breaches are customer-side misconfigurations** (public buckets, over-permissive roles, exposed credentials), not provider hacks.

## 1.2 Security layers (defense in depth in the cloud)

```
IDENTITY      who can do what          → IAM, MFA, SSO, least privilege, short-lived credentials
NETWORK       what can talk to what    → VPC design, security groups, NACLs, WAF, private endpoints
DATA          protect the information  → encryption (KMS), classification, backups, S3 Block Public Access
WORKLOAD      protect compute          → patching, hardened images, container/K8s security, runtime protection
DETECTION     see and respond          → CloudTrail, GuardDuty, Security Hub, logging + alerting (Unit IV)
GOVERNANCE    keep it consistent       → Organizations/SCPs, Config rules, policy as code, tagging, compliance
```

## 1.3 Cloud-specific threats

| Threat | Example | Control |
|---|---|---|
| Misconfiguration | Public S3 bucket, `0.0.0.0/0` on SSH | CSPM, IaC scanning, Block Public Access, Config rules |
| Stolen/leaked credentials | Access keys in GitHub | Secrets scanning, rotation, MFA, short-lived creds |
| Over-privileged identities | `AdministratorAccess` on an app role | Least privilege, Access Analyzer |
| Insecure APIs | Unauthenticated endpoints | API Gateway auth, WAF |
| Account takeover | Phished root/admin | MFA/passkeys, no root usage, SCPs |
| Metadata service abuse (SSRF) | Capital One 2019 | IMDSv2, SSRF protection, least-privilege roles |
| Insider threat | Employee exports data | Least privilege, logging, DLP |
| Data exposure | Unencrypted snapshots shared publicly | Encryption by default, sharing controls |
| Denial of service/cost attack | Crypto-mining on stolen account | GuardDuty, budgets/alarms (Unit VI) |

---

# 2️⃣ IAM FROM ABSOLUTE SCRATCH ⭐⭐⭐

> **AWS IAM** is the service that controls **who (authentication)** can do **what (authorization)** on **which resources**, under **which conditions**. IAM is **global** (not regional) and **free**.

Hotel analogy 🏨: **Authentication** = showing ID at reception (who you are). **Authorization** = the key card that opens only certain rooms (what you may do). IAM issues the ID and defines the key cards.

## 2.1 Core IAM building blocks

| Entity | What it is | Use |
|---|---|---|
| **Root user** | The account owner (email + password) with **unrestricted** access | Only for a few account-level tasks; lock down with MFA; **don't use daily** |
| **IAM user** | A person or application identity with long-term credentials (password, access keys) | Humans (prefer SSO instead), legacy apps |
| **IAM group** | A collection of users; permissions attach to the group | **RBAC**: `Developers`, `Auditors`, `DevOps` |
| **IAM role** | An identity **without** permanent credentials; assumed temporarily by users, services, accounts or federated identities | EC2/Lambda/ECS permissions, cross-account access, CI/CD (OIDC), admin elevation |
| **Policy** | A JSON document that defines permissions | Attached to users/groups/roles, or to resources |
| **Permission boundary** | A policy that sets the **maximum** permissions an identity can ever get | Delegated admin safety |
| **Service Control Policy (SCP)** | Organization-level guardrail that limits what accounts can do | Block regions/services across accounts |
| **Identity provider (IdP)** | External identity source (Google, Entra ID, Okta, GitHub OIDC) | SSO/federation |

```
USER ──member of──▶ GROUP ──has──▶ POLICIES (permissions)
USER/SERVICE/EXTERNAL ──assumes──▶ ROLE ──has──▶ POLICIES      (temporary credentials via STS)
```

## 2.2 ARN: how AWS names things

```
arn:aws:<service>:<region>:<account-id>:<resource>
arn:aws:s3:::my-lab-bucket                    (S3 bucket)
arn:aws:s3:::my-lab-bucket/reports/a.pdf      (an object)
arn:aws:iam::123456789012:user/dev-user       (IAM is global: no region)
arn:aws:ec2:ap-south-1:123456789012:instance/i-0abc...
```

## 2.3 The root user: protect it ⭐

```
✔ Enable MFA on the root user (AWS now requires MFA for root; use a hardware key/passkey if possible)
✔ Don't create root access keys (delete if present) ; use a shared mailbox + strong unique password stored securely
✔ Use root ONLY for tasks that require it (e.g., change account settings, close account, restore IAM access)
✔ Create an admin via IAM Identity Center / an IAM role for day-to-day work
✔ Set up billing alerts and account contacts (security, operations)
```

---

# 3️⃣ IAM POLICIES: ANATOMY AND TYPES ⭐⭐⭐

## 3.1 Policy structure

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadReportObjects",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-lab-bucket/reports/*",
      "Condition": { "IpAddress": { "aws:SourceIp": "203.0.113.0/24" } }
    }
  ]
}
```

| Element | Meaning |
|---|---|
| **Version** | Policy language version: always `"2012-10-17"` |
| **Statement** | One or more permission statements |
| **Sid** | Optional statement ID (label) |
| **Effect** | `Allow` or `Deny` |
| **Action / NotAction** | API operations (`s3:GetObject`, `ec2:StartInstances`, wildcards like `s3:Get*`) |
| **Resource / NotResource** | ARNs the statement applies to |
| **Principal** | **Who** (used only in **resource-based** and **trust** policies) |
| **Condition** | Extra requirements (MFA present, source IP, tags, time, region, TLS) |

## 3.2 Types of policies ⭐

| Type | Attached to | Purpose | Example |
|---|---|---|---|
| **Identity-based** | User/group/role | What that identity can do | `AmazonS3ReadOnlyAccess`, custom policy |
| **Resource-based** | The resource (S3 bucket, KMS key, SQS, Lambda) | Who can access the resource (has `Principal`) | Bucket policy allowing another account |
| **Trust policy** (role) | The role | **Who may assume the role** | Allow `dev-user` with MFA to assume |
| **Permission boundary** | User/role | **Maximum** permissions | Developers can't grant IAM admin |
| **SCP** | Org/OU/Account | Guardrail for all principals in accounts | Deny unsupported regions |
| **Session policy** | A role session | Further restricts a temporary session | Scoped CI session |
| **ACLs** (legacy) | S3 objects/buckets | Avoid; disable with "Bucket owner enforced" | |

Managed policy kinds: **AWS managed** (maintained by AWS, e.g., `ReadOnlyAccess`, `ViewOnlyAccess`), **customer managed** (yours, versioned: **preferred**), **inline** (embedded; avoid except for strict one-to-one cases).

## 3.3 Policy evaluation logic ⭐⭐⭐ (very common viva question)

```
1. By default EVERYTHING is implicitly DENIED.
2. An EXPLICIT DENY anywhere (identity policy, resource policy, boundary, SCP, session policy) ALWAYS WINS.
3. Otherwise an explicit ALLOW is needed (identity-based or resource-based; for same-account access either can grant).
4. Permission boundaries, SCPs and session policies must ALSO allow it (they filter the maximum).
```

```
Request ─▶ explicit Deny anywhere? ─yes▶ DENIED
                │ no
                ▼
        SCP allows? ─no▶ DENIED     Boundary allows? ─no▶ DENIED     Session policy allows? ─no▶ DENIED
                │ yes
                ▼
        identity policy or resource policy has Allow? ─no▶ DENIED (implicit)   ─yes▶ ALLOWED
```

Cross-account access needs **both**: the identity's policy in the caller account **and** the resource policy/trust policy in the owning account to allow it.

---

# 4️⃣ LEAST PRIVILEGE IN PRACTICE ⭐⭐⭐

> **Least privilege** = grant only the permissions needed to do the job, on only the needed resources, for only the needed time.

## 4.1 Bad vs good

```json
// ✘ BAD: full admin for an app that only reads one bucket
{ "Effect": "Allow", "Action": "*", "Resource": "*" }

// ✔ GOOD: specific action, specific resource, condition
{ "Effect": "Allow", "Action": "s3:GetObject", "Resource": "arn:aws:s3:::my-lab-bucket/reports/*" }
```

## 4.2 Custom policy 1: read-only access to one prefix (`iam/s3-read-reports.json`)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListOnlyReportsPrefix",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::YOUR-LAB-BUCKET",
      "Condition": { "StringLike": { "s3:prefix": ["reports/*"] } }
    },
    {
      "Sid": "ReadReportObjects",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR-LAB-BUCKET/reports/*"
    }
  ]
}
```

Why two statements? `ListBucket` applies to the **bucket ARN**, `GetObject` applies to **object ARNs** (`/*`). Mixing them up is a classic mistake.

## 4.3 Custom policy 2: tag-based EC2 control (ABAC) (`iam/ec2-dev-start-stop.json`)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Sid": "DescribeAll", "Effect": "Allow", "Action": ["ec2:Describe*"], "Resource": "*" },
    {
      "Sid": "StartStopOnlyDevTaggedInstances",
      "Effect": "Allow",
      "Action": ["ec2:StartInstances", "ec2:StopInstances", "ec2:RebootInstances"],
      "Resource": "arn:aws:ec2:*:*:instance/*",
      "Condition": { "StringEquals": { "aws:ResourceTag/Environment": "dev" } }
    }
  ]
}
```

**ABAC (Attribute-Based Access Control)** uses tags/attributes (`Environment=dev`, `Team=payments`, principal tags) instead of long lists of ARNs: scales better than pure RBAC.

## 4.4 Useful condition keys ⭐

| Condition key | Use |
|---|---|
| `aws:MultiFactorAuthPresent`, `aws:MultiFactorAuthAge` | Require MFA / recent MFA |
| `aws:SourceIp`, `aws:SourceVpc`, `aws:SourceVpce` | Restrict network origin |
| `aws:RequestedRegion` | Limit regions |
| `aws:PrincipalTag/*`, `aws:ResourceTag/*`, `aws:RequestTag/*` | ABAC |
| `aws:SecureTransport` | Require HTTPS (S3 bucket policy deny when `false`) |
| `aws:PrincipalOrgID` | Only principals from your AWS Organization |
| `s3:prefix`, `s3:x-amz-server-side-encryption` | S3 specifics |
| `aws:CurrentTime` | Time windows |
| `ec2:MetadataHttpTokens` | Require IMDSv2 on launch |

Condition operators: `StringEquals`, `StringLike`, `Bool`, `BoolIfExists`, `IpAddress`, `NumericLessThan`, `ArnLike`, `DateGreaterThan`, with set modifiers `ForAllValues:` / `ForAnyValue:`.

## 4.5 How to **find** the right permissions (process)

```
1. Start with a read-only/ViewOnly or a minimal custom policy.
2. Use CloudTrail + IAM Access Analyzer "policy generation" to create a policy from ACTUAL usage.
3. Check "last accessed" data (IAM → user/role → Access Advisor) and remove unused services.
4. Validate policies with IAM Access Analyzer policy validation and the IAM Policy Simulator.
5. Review regularly (quarterly); automate with unused-access findings.
```

## 4.6 Permission boundaries ⭐ (`iam/permissions-boundary-dev.json`)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Sid": "MaximumAllowedServices", "Effect": "Allow", "Action": ["s3:*", "ec2:*", "cloudwatch:*", "logs:*"], "Resource": "*" },
    { "Sid": "NeverAllowPrivilegeEscalation", "Effect": "Deny", "Action": ["iam:*", "organizations:*", "account:*"], "Resource": "*" }
  ]
}
```

Effective permissions = **identity policy ∩ boundary**. A developer with `AdministratorAccess` **and** this boundary can still never touch IAM. Typical use: let developers create roles for their apps **only if** those roles carry the boundary (prevents privilege escalation).

## 4.7 SCPs (AWS Organizations guardrails) (`iam/scp-deny-regions-example.json`)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyOutsideAllowedRegions",
      "Effect": "Deny",
      "NotAction": ["iam:*", "organizations:*", "sts:*", "support:*", "cloudfront:*", "route53:*"],
      "Resource": "*",
      "Condition": { "StringNotEquals": { "aws:RequestedRegion": ["ap-south-1", "us-east-1"] } }
    }
  ]
}
```

SCPs **never grant** permissions; they only **limit** what identities in member accounts can be given. They don't affect the management account's own principals.

---

# 5️⃣ ROLES AND STS: TEMPORARY CREDENTIALS ⭐⭐⭐

> A **role** has **no password or permanent keys**. A trusted principal **assumes** it and receives **temporary credentials** (access key + secret + session token) from **AWS STS (Security Token Service)**, valid for minutes to hours.

## 5.1 Two policies on every role

```
TRUST POLICY       → WHO may assume this role (Principal)
PERMISSION POLICY  → WHAT the role can do once assumed
```

Trust policy requiring MFA (`iam/trust-policy-mfa.json`):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::ACCOUNT_ID:user/dev-user" },
      "Action": "sts:AssumeRole",
      "Condition": {
        "Bool": { "aws:MultiFactorAuthPresent": "true" },
        "NumericLessThan": { "aws:MultiFactorAuthAge": "3600" }
      }
    }
  ]
}
```

## 5.2 Assume a role (CLI)

```bash
aws sts get-caller-identity                                    # who am I right now?
aws sts assume-role --role-arn arn:aws:iam::ACCOUNT_ID:role/S3ReportsReader \
    --role-session-name lab-session --serial-number arn:aws:iam::ACCOUNT_ID:mfa/dev-user --token-code 123456
# → returns AccessKeyId, SecretAccessKey, SessionToken, Expiration  (use them as env vars)
export AWS_ACCESS_KEY_ID=...  AWS_SECRET_ACCESS_KEY=...  AWS_SESSION_TOKEN=...
aws sts get-caller-identity                                    # now shows assumed-role/S3ReportsReader/lab-session
# profile-based (recommended): ~/.aws/config
#   [profile reports-reader]
#   role_arn = arn:aws:iam::ACCOUNT_ID:role/S3ReportsReader
#   source_profile = default
#   mfa_serial = arn:aws:iam::ACCOUNT_ID:mfa/dev-user
aws s3 ls s3://YOUR-LAB-BUCKET/reports/ --profile reports-reader
```

## 5.3 Types of roles and uses

| Role use | Who assumes | Example |
|---|---|---|
| **Service role / instance profile** | EC2, Lambda, ECS tasks, CodeBuild | App on EC2 reads Secrets Manager **without keys on disk** |
| **Cross-account role** | Users/roles from another account | Central security account audits others |
| **Human elevation (break-glass)** | Admins with MFA | Temporary admin |
| **Federated/Web identity (OIDC)** | GitHub Actions, EKS pods (IRSA), Google/Cognito | CI deploys without static keys (Part 2) |
| **SAML/SSO roles** | Corporate identities via IAM Identity Center | Workforce access |
| **Service-linked roles** | AWS services | Managed by AWS |

Why roles beat access keys: **no long-lived secret to leak**, automatic rotation, auditable sessions, easy revocation (deny all sessions issued before a time).

## 5.4 EC2 instance role example (no keys on the server)

```
1. Create role "web-app-role" (trusted entity: EC2) with a policy allowing secretsmanager:GetSecretValue on ONE secret ARN
2. Attach as instance profile to the EC2 instance
3. Code (boto3) simply calls the SDK: credentials are fetched automatically from the instance metadata service (IMDSv2)
```

---

# 6️⃣ MFA: MULTI-FACTOR AUTHENTICATION ⭐⭐

| Factor type | Examples |
|---|---|
| Something you **know** | Password, PIN |
| Something you **have** | Authenticator app (TOTP), hardware key (FIDO2/YubiKey), passkey, SMS (weakest) |
| Something you **are** | Biometrics |

AWS MFA types: **virtual authenticator app**, **FIDO2 security keys/passkeys** (phishing-resistant: best), hardware TOTP. SMS is discouraged.

## 6.1 Enforce MFA with policy (`iam/enforce-mfa.json`)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Sid": "AllowViewAccountInfo", "Effect": "Allow",
      "Action": ["iam:GetAccountPasswordPolicy", "iam:ListVirtualMFADevices"], "Resource": "*" },
    { "Sid": "AllowManageOwnPasswordsAndMFA", "Effect": "Allow",
      "Action": ["iam:ChangePassword", "iam:GetUser", "iam:CreateVirtualMFADevice", "iam:DeleteVirtualMFADevice",
                 "iam:EnableMFADevice", "iam:ListMFADevices", "iam:ResyncMFADevice"],
      "Resource": ["arn:aws:iam::*:user/${aws:username}", "arn:aws:iam::*:mfa/${aws:username}"] },
    { "Sid": "DenyEverythingExceptMfaSetupWhenNoMFA", "Effect": "Deny",
      "NotAction": ["iam:CreateVirtualMFADevice", "iam:EnableMFADevice", "iam:GetUser", "iam:ListMFADevices",
                    "iam:ListVirtualMFADevices", "iam:ResyncMFADevice", "iam:ChangePassword",
                    "iam:GetAccountPasswordPolicy", "sts:GetSessionToken"],
      "Resource": "*",
      "Condition": { "BoolIfExists": { "aws:MultiFactorAuthPresent": "false" } } }
  ]
}
```

Effect: a user **without MFA can only manage their own password/MFA**; everything else is denied until they sign in with MFA. Attach to a group (e.g., `AllUsers`).

CLI session with MFA: `aws sts get-session-token --serial-number arn:aws:iam::ACCOUNT_ID:mfa/dev-user --token-code 123456` (temporary credentials that carry `MultiFactorAuthPresent=true`).

---

# 7️⃣ RBAC DESIGN ⭐⭐

> **RBAC (Role-Based Access Control):** permissions are assigned to **roles/groups by job function**; people get access by **membership**.

| Group (job function) | Typical permissions | Notes |
|---|---|---|
| **Admins** | Admin on a limited set, MFA required, ideally via a role | Few people; break-glass |
| **Developers** | Dev-account/dev-tag access to compute/storage/logs; no IAM; no prod | Permission boundary + ABAC |
| **DevOps/Platform** | CI/CD, infrastructure deployment roles (via OIDC/assume-role) | Scoped to environments |
| **Auditors/Security** | `SecurityAudit`, `ViewOnlyAccess`, read logs | Read-only everywhere |
| **ReadOnly/Analysts** | Data/reporting read access | |
| **Billing/FinOps** | Cost Explorer/Budgets (Unit VI) | |

```
New hire → add to group "Developers" → gets exactly that group's permissions. Leaves → remove from group/disable (offboarding is one step).
```

RBAC vs ABAC: **RBAC** = by role (simple, coarse); **ABAC** = by attributes/tags (flexible, scales); real systems combine them. Also known in the wider world: **DAC, MAC, PBAC/policy-based**.

Verification tools: **IAM Policy Simulator**, `aws iam simulate-principal-policy`, trying actions as the test user/role (Practical 2), **CloudTrail** to see allowed/denied calls, **Access Analyzer**.

---

# 8️⃣ IAM HYGIENE AND ANALYSIS TOOLS 🧹

| Tool/feature | What it gives you |
|---|---|
| **Credential report** | CSV of all users: password age, MFA status, access-key age/last use (`aws iam generate-credential-report` then `get-credential-report`) |
| **Access Advisor / last accessed** | Which services a principal actually used → remove the rest |
| **IAM Access Analyzer** | External-access findings (public/cross-account S3, roles, KMS), **unused access** findings, **policy validation**, **policy generation from CloudTrail** |
| **Policy Simulator** | "Would this user be allowed to do X on Y?" |
| **AWS Config rules** | Continuous checks: MFA on root, no root keys, access keys rotated, no `*:*` policies |
| **Trusted Advisor / Security Hub / Prowler** | Posture checks and CIS benchmark results |
| **Organizations + SCPs** | Guardrails across accounts |

Hygiene checklist:

```
☐ Root: MFA, no access keys              ☐ Every human uses SSO/roles; IAM users minimized; no shared accounts
☐ MFA enforced for all console users     ☐ Access keys: none if possible; otherwise rotate ≤ 90 days and delete unused
☐ No wildcard Admin for apps             ☐ Password policy (length, rotation as needed, reuse prevention)
☐ Use groups/roles, not per-user policies ☐ Review Access Analyzer findings; delete unused users/roles/keys
☐ CloudTrail on in all regions           ☐ Alerts for root login, IAM policy changes, console login without MFA
```

---

# 9️⃣ IAM IDENTITY CENTER (SSO) AND FEDERATION 🌐

> **IAM Identity Center** (formerly AWS SSO) gives workforce users **single sign-on** to many AWS accounts/apps using a central directory or an external IdP (Entra ID, Okta, Google). Users log in once and pick an **account + permission set**; AWS issues **temporary credentials**: no IAM users or long-term keys needed.

```
Employee ──SSO login (MFA)──▶ Identity Center ──▶ choose account + permission set ("PowerUser", "ReadOnly") ──▶ temporary role session
CLI: aws configure sso → aws sso login --profile myprofile
```

Benefits: centralized onboarding/offboarding, MFA at the IdP, short-lived credentials, audit trail, no key sprawl. **Federation** standards: **SAML 2.0**, **OIDC**, **OAuth 2.0** (authorization), **SCIM** (user provisioning).

---

# 🔟 AZURE COMPARISON: ENTRA ID AND AZURE RBAC (UNIT I LINK) 🔵

| Concept | AWS | Azure |
|---|---|---|
| Identity directory | IAM (accounts) + IAM Identity Center | **Microsoft Entra ID** (formerly Azure AD): tenant-wide users, groups, apps |
| Access control model | IAM policies (JSON allow/deny) | **Azure RBAC**: role assignments = **principal + role definition + scope** |
| Scope hierarchy | Org → OU → Account → Resource | Tenant → Management group → Subscription → Resource group → Resource |
| Built-in roles | AWS managed policies | **Owner, Contributor, Reader**, User Access Administrator, service-specific roles |
| Workload identity | IAM roles / instance profiles / IRSA | **Managed Identities** (system/user-assigned), workload identity federation |
| Conditional access | Policy conditions + SSO IdP | **Conditional Access** policies (device/location/risk/MFA) |
| Just-in-time access | Role assumption/break-glass | **Privileged Identity Management (PIM)** |
| Guardrails | SCPs, Config | **Azure Policy**, management groups |
| Secrets/keys | Secrets Manager, KMS | **Key Vault** |
| Security posture | Security Hub, GuardDuty | **Microsoft Defender for Cloud**, Sentinel (SIEM) |

Azure CLI example: `az role assignment create --assignee user@org.com --role "Reader" --scope /subscriptions/<id>/resourceGroups/rg-demo`.

---

# 1️⃣1️⃣ NETWORK SECURITY ⭐⭐

| Control | What it does | Notes |
|---|---|---|
| **VPC design** | Public subnets only for load balancers/NAT; **private subnets** for apps/DBs | Multi-AZ (Unit I) |
| **Security groups (SG)** | Stateful instance-level allow rules | Reference **other SGs** instead of broad CIDRs; never `0.0.0.0/0` for SSH/RDP/DB |
| **NACLs** | Stateless subnet-level allow/deny | Extra layer for deny lists |
| **No inbound admin ports** | Use **SSM Session Manager** / bastion with MFA / VPN instead of public SSH | Removes a whole attack surface |
| **VPC endpoints / PrivateLink** | Private access to S3/DynamoDB/APIs without internet | Reduces exposure; endpoint policies |
| **AWS WAF** | Layer-7 filter on ALB/CloudFront/API Gateway (SQLi/XSS rules, rate limits, bot control) | OWASP managed rule groups |
| **AWS Shield (Standard/Advanced)** | DDoS protection | Standard automatic and free |
| **Network Firewall / Gateway Load Balancer** | Deep packet inspection, egress filtering | Centralized inspection |
| **Flow Logs** | Record IP traffic metadata for forensics/detection | Send to CloudWatch/S3 (Unit IV) |
| **TLS everywhere** | ACM certificates, HTTPS-only listeners, HSTS | Redirect HTTP→HTTPS |
| **Zero-trust access** | Identity-aware proxies, ZTNA (Verified Access) | Don't rely on "inside the network" |

Security group rule of thumb: `web-sg` allows 443 from the internet; `app-sg` allows 8080 **only from web-sg**; `db-sg` allows 3306 **only from app-sg**.

---

# 1️⃣2️⃣ DATA PROTECTION ⭐⭐

## 12.1 Encryption

| | At rest | In transit |
|---|---|---|
| Meaning | Data stored encrypted (disks, S3, RDS, snapshots) | Data encrypted over the network (TLS 1.2+) |
| AWS | **KMS** keys (AWS managed or customer managed CMKs); S3 SSE-S3/SSE-KMS; EBS/RDS encryption | ACM certs, HTTPS endpoints, `aws:SecureTransport` condition |
| Tip | Encrypt by default; use separate keys per environment/data class; key policies + rotation | Enforce with bucket policy denying non-TLS |

(Key management in depth: **Part 6**.)

## 12.2 S3 security essentials ⭐

```
✔ S3 Block Public Access ON (account level and bucket level)    ✔ Bucket owner enforced (ACLs disabled)
✔ Default encryption (SSE-KMS)                                    ✔ Versioning + MFA delete/Object Lock for critical data
✔ Bucket policy: deny non-TLS, restrict to org/VPC endpoint       ✔ Access logging / CloudTrail data events for sensitive buckets
✔ Lifecycle + backups; Macie to find PII                           ✔ Presigned URLs with short expiry instead of public objects
```

Deny non-TLS bucket policy example:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "DenyInsecureTransport", "Effect": "Deny", "Principal": "*", "Action": "s3:*",
    "Resource": ["arn:aws:s3:::my-lab-bucket", "arn:aws:s3:::my-lab-bucket/*"],
    "Condition": { "Bool": { "aws:SecureTransport": "false" } }
  }]
}
```

## 12.3 Other data controls

Backups and cross-region copies (ransomware resilience), data classification and tagging, DLP/Macie, database auth (IAM DB auth, no shared admin), field-level encryption, retention and deletion policies (GDPR/DPDP), secure snapshots (never public).

---

# 1️⃣3️⃣ DETECTION AND GOVERNANCE SERVICES ⭐⭐⭐

| Service | Purpose | Key facts |
|---|---|---|
| **AWS CloudTrail** | **Who did what, when, from where**: API activity log | Turn on **organization trail in all regions**, log file validation, send to a locked-down S3 bucket + CloudWatch Logs; data events for S3/Lambda if needed |
| **AWS Config** | Resource inventory + **configuration history** + rules for compliance | e.g., "S3 buckets must not be public", "EBS must be encrypted"; conformance packs (CIS) |
| **Amazon GuardDuty** | Threat detection from CloudTrail, VPC Flow Logs, DNS logs, EKS audit, runtime | Finds compromised credentials, crypto-mining, unusual API calls |
| **AWS Security Hub** | Aggregates findings; runs **security standards** (AWS Foundational, CIS) | Central dashboard; cross-account/region |
| **Amazon Inspector** | Vulnerability scanning for EC2, ECR images, Lambda | Continuous CVE detection (SCA at runtime) |
| **Amazon Macie** | Discovers sensitive data (PII) in S3 | Data classification |
| **Amazon Detective** | Investigation graphs from logs | Root-cause analysis |
| **IAM Access Analyzer** | External/unused access, policy checks | See Section 8 |
| **AWS KMS / Secrets Manager / Certificate Manager** | Keys, secrets, certs | Part 6 |
| **AWS Organizations + Control Tower** | Multi-account guardrails | SCPs, baseline |
| **AWS Audit Manager / Artifact** | Compliance evidence/reports | |

Azure/GCP equivalents: **Activity Log + Azure Policy + Defender for Cloud + Sentinel**; **Cloud Audit Logs + Security Command Center**.

Detection alerts to create (link to Unit IV alerting): root account login; console login without MFA; IAM policy/role changes; CloudTrail disabled; S3 bucket policy made public; security group opened to `0.0.0.0/0`; GuardDuty high-severity findings; unusual API calls from new regions.

---

# 1️⃣4️⃣ CSPM AND BENCHMARKS 🧭

> **CSPM (Cloud Security Posture Management)** continuously scans cloud accounts for **misconfigurations and compliance gaps** against benchmarks.

| Tool | Notes |
|---|---|
| **Prowler** | Open-source AWS/Azure/GCP/K8s security assessments (CIS, PCI, etc.) |
| **ScoutSuite**, **CloudSploit**, **Steampipe** | Open-source auditors |
| **AWS Security Hub**, **Config**, **Trusted Advisor** | AWS-native |
| **Microsoft Defender for Cloud**, **GCP Security Command Center** | Azure/GCP-native |
| **Commercial CNAPP** (Wiz, Prisma Cloud, Orca, Defender CSPM...) | Posture + workload + identity + data in one platform (Part 7) |
| **CIS Benchmarks** | Prescriptive hardening checklists for AWS, Azure, Linux, Docker, Kubernetes |

Example Prowler run (read-only credentials): `prowler aws --compliance cis_4.0_aws` (names/versions change; check the current docs).

---

# 1️⃣5️⃣ INSTANCE METADATA (IMDS) AND THE CAPITAL ONE LESSON ⭐

EC2 instances can read their **role credentials** from the metadata service at `http://169.254.169.254/`. If the app has an **SSRF** bug, an attacker can make the server fetch that URL and steal the role's temporary credentials.

```
Capital One (2019, publicly documented): SSRF on a misconfigured WAF → fetched instance role credentials from IMDSv1 → role was over-permissive (could read S3) → data exfiltrated.
```

Defenses:

```
✔ Require IMDSv2 (session-token based; blocks simple SSRF):  aws ec2 modify-instance-metadata-options --instance-id i-... --http-tokens required --http-endpoint enabled
✔ Set the default for new instances (account-level IMDS defaults) and enforce with SCP/Config (ec2:MetadataHttpTokens condition)
✔ Least-privilege instance roles (this is the real blast-radius control)
✔ Validate/allow-list URLs in server-side fetch code (SSRF protection; see the secure demo app)
✔ Egress filtering; GuardDuty alerts on credential exfiltration; hop limit 1 for containers where appropriate
```

---

# 1️⃣6️⃣ INCIDENT RESPONSE BASICS 🚨

```
PREPARE  → logging on, contacts, runbooks, backups, break-glass roles
DETECT   → GuardDuty/Security Hub/CloudTrail alerts (Unit IV)
CONTAIN  → disable/rotate the compromised key, attach a Deny-all session policy, isolate the instance (quarantine SG), revoke role sessions
ERADICATE→ remove persistence (rogue users/roles/keys/Lambda), patch the vulnerability
RECOVER  → restore from clean backups/IaC (Unit II), verify, monitor closely
LEARN    → blameless postmortem, update controls and runbooks
```

If an access key leaks: **deactivate → investigate CloudTrail for its use → rotate dependent systems → delete → find root cause**. AWS also quarantines exposed keys it finds publicly with a policy (`AWSCompromisedKeyQuarantine`); don't rely on it.

---

# 1️⃣7️⃣ NEW AWS ACCOUNT SECURITY CHECKLIST ✅

```
☐ Root: MFA enabled, no access keys, strong unique password, alerting on root use
☐ Create admin access via IAM Identity Center or an IAM admin role with MFA; no daily root use
☐ Enable CloudTrail (org/all regions) + log file validation; Config; GuardDuty; Security Hub; (Inspector, Macie as needed)
☐ S3 Block Public Access at account level; default encryption; EBS default encryption
☐ Billing alerts/Budgets (Unit VI); security contact details set
☐ IMDSv2 required by default; no 0.0.0.0/0 on 22/3389; SSM Session Manager instead of open SSH
☐ Least-privilege roles for workloads; permission boundaries for delegated admins; SCPs in multi-account setups
☐ Tag standards (Owner, Environment, DataClass); IaC for everything (Unit II) scanned with Checkov (Part 2)
☐ Regular reviews: Access Analyzer, credential report, unused resources
```

---

# 1️⃣8️⃣ COMMON MISTAKES 🚨

| Mistake | Impact | Fix |
|---|---|---|
| `AdministratorAccess`/`*:*` for apps and developers | Full compromise from one leak | Least privilege, boundaries, role per workload |
| Long-lived access keys in code/CI | Credential theft | Roles, OIDC, Secrets Manager, rotation |
| No MFA, especially root/admin | Account takeover | Enforce MFA, passkeys/FIDO2 |
| Using root for daily work | Max blast radius | Dedicated admin roles |
| Public S3 buckets/snapshots | Data breach | Block Public Access, Config rules |
| `0.0.0.0/0` on SSH/RDP/DB ports | Brute force/exploits | SG referencing, SSM, VPN |
| Forgetting resource vs bucket ARNs (`/*`) | Policy doesn't work or too broad | Test with Policy Simulator |
| CloudTrail not enabled/protected | No forensics | Org trail, immutable bucket |
| Trust policy `Principal: "*"` | Anyone can assume the role | Specific principals + conditions (MFA, ExternalId for 3rd parties) |
| Never reviewing unused access | Permission creep | Access Analyzer, last accessed |
| IMDSv1 enabled with powerful roles | SSRF → credential theft | IMDSv2 + least privilege |
| Believing "the cloud provider handles security" | Misconfigurations | Know the shared responsibility model |

---

# 1️⃣9️⃣ EXAM ANSWER TEMPLATE ✍️

**Q. Explain IAM and cloud security measures. How do you implement least privilege and RBAC?**

```
1. Intro: cloud security = identity, network, data, workload, detection, governance ; shared responsibility model (table by IaaS/PaaS/SaaS).
2. IAM components: root, users, groups, roles, policies (+ boundaries, SCPs) with a small diagram.
3. Policy anatomy (Effect/Action/Resource/Condition) with a 5-line JSON and the evaluation logic (explicit deny wins, default deny).
4. Least privilege: scoped actions/resources/conditions, ABAC, Access Analyzer, short-lived credentials via roles/STS.
5. MFA enforcement and root protection ; RBAC via job-function groups ; IAM Identity Center for SSO.
6. Other measures: network (SG/NACL/WAF/private endpoints), encryption (KMS/TLS), logging/detection (CloudTrail, Config, GuardDuty, Security Hub).
7. Example incident (Capital One) and mitigations (IMDSv2, least privilege). Conclusion.
```

---

# 2️⃣0️⃣ VIVA QUESTIONS (PART 3) 🎯

**Q1. What is the shared responsibility model?** The provider secures the cloud infrastructure; the customer secures identities, data, configuration, OS (on IaaS), and applications.

**Q2. What is IAM?** The service that manages authentication and authorization to AWS resources through users, groups, roles and policies.

**Q3. User vs group vs role?** A user is a person/app identity with long-term credentials; a group is a collection of users for assigning permissions; a role is an assumable identity with temporary credentials and no permanent keys.

**Q4. What are the main parts of an IAM policy statement?** Effect, Action, Resource, and optionally Condition (and Principal in resource/trust policies).

**Q5. Explain IAM policy evaluation.** Default implicit deny; explicit deny always wins; otherwise an applicable allow is required, subject to SCPs, boundaries and session policies.

**Q6. What is least privilege and how do you achieve it?** Granting only required permissions on required resources: narrow actions/ARNs/conditions, ABAC, Access Analyzer-generated policies, short-lived roles and regular reviews.

**Q7. Identity-based vs resource-based vs trust policy?** Attached to an identity (what it can do), attached to a resource (who can access it), attached to a role (who may assume it).

**Q8. What is a permission boundary and an SCP?** Boundary: maximum permissions for a user/role; SCP: organization guardrail limiting what accounts can do; neither grants permissions.

**Q9. What is STS and AssumeRole?** The Security Token Service issues temporary credentials when a principal assumes a role allowed by its trust policy.

**Q10. How do you enforce MFA?** Enable MFA devices and attach a policy denying all actions except MFA/password management unless `aws:MultiFactorAuthPresent` is true; require MFA in role trust policies.

**Q11. What is RBAC and how did you implement it?** Permissions assigned to job-function groups/roles; users get access by membership (e.g., Developers, Auditors, Admins).

**Q12. How do you verify permissions?** IAM Policy Simulator, `simulate-principal-policy`, testing as the user/role, CloudTrail and Access Analyzer.

**Q13. SG vs NACL?** Security groups are stateful instance-level allow rules; NACLs are stateless subnet-level allow/deny rules.

**Q14. CloudTrail vs Config vs GuardDuty?** CloudTrail logs API activity (who did what); Config tracks resource configuration and compliance; GuardDuty detects threats from logs.

**Q15. What is IMDSv2 and why use it?** Session-token-based instance metadata service that blocks simple SSRF theft of role credentials; require it on instances.

**Q16. Azure equivalents for IAM roles?** Entra ID + Azure RBAC role assignments, Managed Identities, Conditional Access, PIM, Azure Policy.

---

# 🧠 PART 3 MASTER SHEET

```
SHARED RESPONSIBILITY: provider secures the cloud ; you secure IN the cloud (IAM, data, config, OS on IaaS, apps) ; most breaches = customer misconfiguration
LAYERS: identity · network · data · workload · detection · governance
IAM: root (MFA, no keys, rare use) · users · groups (RBAC) · roles (temporary creds via STS) · policies (JSON) · boundaries · SCPs · Identity Center (SSO) · IAM is global & free
POLICY: Version 2012-10-17 · Statement{Sid, Effect, Action, Resource, Condition, Principal*} ; types: identity, resource, trust, boundary, SCP, session
EVALUATION: default deny → explicit DENY wins → need an Allow ; SCP/boundary/session policy must also allow ; cross-account needs both sides
LEAST PRIVILEGE: scoped Action/Resource/Condition (MFA, SourceIp, tags, region, TLS) ; ABAC tags ; Access Analyzer/last accessed ; ListBucket (bucket ARN) vs GetObject (/*)
ROLES: trust policy (who) + permission policy (what) ; service/instance roles (no keys), cross-account, OIDC (GitHub, IRSA) ; assume-role CLI ; get-caller-identity
MFA: app/FIDO2/passkey (SMS weakest) ; enforce via Deny-unless-MFA policy ; trust policy aws:MultiFactorAuthPresent
RBAC: groups by job function (Admins, Developers, DevOps, Auditors, ReadOnly) ; verify with Policy Simulator + testing
NETWORK: private subnets · SG (stateful) vs NACL (stateless) · SSM not SSH · VPC endpoints · WAF · Shield · Flow Logs · TLS
DATA: KMS at rest · TLS in transit · S3 Block Public Access · deny non-TLS · versioning/backups ; DETECT: CloudTrail · Config · GuardDuty · Security Hub · Inspector · Macie · Access Analyzer
CSPM: Prowler, Security Hub, Defender for Cloud ; CIS Benchmarks ; IMDSv2 + least-privilege roles (Capital One) ; AZURE: Entra ID, RBAC, Managed Identity, Conditional Access, PIM, Key Vault, Defender
```

---

## 🫡 PART 3 STATUS

You can explain cloud security layers, design IAM users/groups/roles/policies with least privilege, MFA and RBAC, use roles and STS, and name the detection and governance services (with Azure equivalents).

**STOP here.** Next up:

> **PART 4 — Container Security (image, build, runtime, scanning, Falco) 🐳**
