# 🧪 PRACTICAL 2 — IAM USERS, GROUPS, ROLES AND CUSTOM POLICIES · MFA · LEAST PRIVILEGE · ROLE ASSUMPTION · RBAC VERIFICATION

> **Syllabus line:** *Create IAM users, groups, roles, and custom policies in AWS. Configure Multi-Factor Authentication (MFA), assign least-privilege permissions, test role assumption, and verify authentication and authorization using Role-Based Access Control (RBAC).*
>
> **Course:** INT378 · **Unit:** V (DevSecOps and Cloud Security) · **Difficulty:** Beginner-Intermediate · **Time:** 2-3 hours · **Cost:** ≈ $0 (IAM is free; one tiny S3 bucket)

---

## 📌 HOW TO USE THIS MANUAL

```
1. Read Section 0 (goal, safety) and Section 1 (concepts: the minimum you need).
2. PART A prepare → PART B do everything with the CONSOLE, one numbered step at a time → PART C the same with CLI SCRIPTS → PART D prove the logic with the OFFLINE POLICY SIMULATOR →
   PART E verify with the RBAC matrix, troubleshoot, clean up, report.
3. Every policy / script is shown IN FULL with a LINE-BY-LINE explanation.
4. Capture the screenshots in the evidence checklist. Finish with the cleanup.
```

**What was tested for this manual ✅:** all 7 policy JSON files are valid; an **offline policy simulator** (code included, Part D) ran **18 permission tests and 4 role-trust tests, all matching the expected results**; the three CLI scripts (`01_setup_iam.sh`, `02_assume_role_with_mfa.sh`, `99_cleanup_iam.sh`) ran end to end against a local AWS emulator and created/removed groups, users, policies, the role (with the MFA trust condition), the bucket and the assume-role call. **Not tested ⚠️:** the AWS console screens, real MFA enrollment, and real AWS policy enforcement (the emulator does not enforce conditions, and it does not report the permissions boundary: real AWS does). Follow the steps in a **sandbox account** and compare with the expected results shown.

---

# 0️⃣ OVERVIEW

## 0.1 What you will build

```
 ACCOUNT
 ├─ GROUPS (RBAC)                  POLICIES (custom + managed)                               USERS
 │   Developers  ───────────────▶  S3ReadReports (custom)  +  Ec2DevStartStop (custom)  ──▶  dev-user
 │                                 + inline: AllowAssumeS3ReportsReader
 │   Auditors    ───────────────▶  SecurityAudit (AWS managed, read-only audit)           ──▶  auditor-user
 │   AllUsers    ───────────────▶  EnforceMFA (custom: DENY everything until MFA)          ──▶  both users
 ├─ ROLE  S3ReportsReaderRole       trust policy: only dev-user, only WITH MFA (< 1 hour old)
 │                                  permissions: S3ReadReports      → temporary credentials via STS
 ├─ USER  boundary-user             AdministratorAccess + PERMISSIONS BOUNDARY (DevBoundary) → still cannot touch IAM
 └─ S3 BUCKET  iam-lab-<account>-<n>   /reports/a.txt (allowed to dev-user)   /secret/b.txt (NOT allowed)
```

## 0.2 Learning outcomes

You can: create users, groups, roles and **custom JSON policies**; enforce **MFA** with a policy; give **least privilege** (specific actions + resources + conditions); **assume a role** and prove the temporary identity; use a **permission boundary**; verify access with tests, the **IAM Policy Simulator**, the credential report and CloudTrail; and clean up.

## 0.3 Safety rules 🔐

```
• Use a SANDBOX/learning AWS account. Never experiment with IAM in a production account.
• Do NOT use the root user for the lab. Use an administrator IAM/SSO user with MFA to create the lab, and only the lab users for testing.
• Never paste real secrets/keys into chat, GitHub or screenshots. Blur account IDs and keys in your report where possible.
• IAM changes apply almost immediately and can lock you out: keep one admin session open while testing the deny policies.
• Delete the lab users, access keys and policies when finished (Part E).
```

## 0.4 Prerequisites

| Need | Detail |
|---|---|
| AWS sandbox account | Admin access (not root) for setup |
| Authenticator app on a phone | Google Authenticator, Microsoft Authenticator, Authy, 1Password... (for MFA) |
| Browser with a **private/incognito window** | To sign in as the lab users while staying signed in as admin |
| AWS CLI v2 | `aws --version`; configured admin profile (`aws configure` or SSO) |
| Text editor | To view/edit JSON policies |

---

# 1️⃣ CONCEPTS (ONLY WHAT YOU NEED)

## 1.1 The IAM building blocks

| Entity | Meaning | Lab object |
|---|---|---|
| **Root user** | The account owner (email login) with unlimited power: protect with MFA, avoid daily use | Not used |
| **IAM user** | A person/app identity with long-term credentials (password and/or access keys) | `dev-user`, `auditor-user`, `boundary-user` |
| **IAM group** | A set of users; **attach permissions to groups** (RBAC) | `Developers`, `Auditors`, `AllUsers` |
| **IAM role** | An identity **without permanent credentials**; trusted principals **assume** it and get **temporary credentials** from STS | `S3ReportsReaderRole` |
| **Policy** | A JSON document defining permissions | 4 custom + 1 managed + 1 inline |
| **Permissions boundary** | A policy that sets the **maximum** permissions an identity can ever have | `DevBoundary` |
| **STS** | Security Token Service: issues temporary credentials (key, secret, **session token**, expiry) | `assume-role`, `get-session-token` |
| **MFA** | A second factor (code from an app/hardware key) proving "something you have" | Authenticator app |

## 1.2 Anatomy of a policy (memorize this)

```json
{
  "Version": "2012-10-17",                 ← language version: always this value
  "Statement": [                           ← list of permission rules
    {
      "Sid": "ReadReportObjects",          ← optional label for humans
      "Effect": "Allow",                   ← Allow or Deny
      "Action": "s3:GetObject",            ← WHAT API call(s)   (NotAction = everything EXCEPT)
      "Resource": "arn:aws:s3:::bucket/reports/*",   ← ON WHICH resource(s) (ARN)
      "Condition": { "Bool": { "aws:MultiFactorAuthPresent": "true" } }   ← only WHEN true (optional)
    }
  ]
}
```

| Element | Plain meaning |
|---|---|
| **Effect** | Allow or Deny |
| **Action** | The operations, written `service:Operation` (`s3:GetObject`); wildcards like `ec2:Describe*` |
| **Resource** | The ARNs affected. **ARN** = Amazon Resource Name, e.g. `arn:aws:s3:::my-bucket/reports/a.txt` |
| **Condition** | Extra tests on the request (MFA used? tag value? IP? time?) |
| **Principal** | WHO (used only in trust/resource policies, not in identity policies) |

## 1.3 How AWS decides: policy evaluation ⭐⭐⭐

```
1. Everything is DENIED by default (implicit deny).
2. An EXPLICIT DENY anywhere ALWAYS wins.
3. Otherwise you need an explicit ALLOW (from an identity policy).
4. If a PERMISSIONS BOUNDARY (or SCP/session policy) exists, it must ALSO allow the action.
   Effective permissions = (identity policies) ∩ (boundary).
```

```
Request ─▶ any explicit Deny? ──yes──▶ DENIED
                 │no
                 ▼
          boundary/SCP allow it? ──no──▶ DENIED (implicit)
                 │yes
                 ▼
          identity policy has an Allow? ──yes──▶ ALLOWED       ──no──▶ DENIED (implicit)
```

## 1.4 Roles: two policies, temporary credentials

```
TRUST POLICY       = WHO may assume this role (and under which conditions, e.g. MFA)       ← Principal appears here
PERMISSIONS POLICY = WHAT the role may do once assumed
The caller ALSO needs permission to call sts:AssumeRole on that role (identity side).
```

Why roles beat access keys: **no long-lived secret**, credentials **expire** (minutes to hours), every use is attributable in CloudTrail, and conditions (MFA) can be required.

## 1.5 RBAC vs ABAC

- **RBAC (Role-Based Access Control):** permissions follow a job function: put people in the right **group/role** (`Developers`, `Auditors`).
- **ABAC (Attribute-Based):** permissions depend on **tags/attributes** (our EC2 policy allows start/stop only when `Environment=dev`).

---

# 🅰️ PART A — PREPARE (10 MINUTES)

1. Sign in to the AWS Console with your **admin IAM user (with MFA)**; choose region **Asia Pacific (Mumbai) ap-south-1** (IAM itself is global, S3 and EC2 are regional).
2. Note your **12-digit Account ID** (top-right menu). In this manual it appears as `ACCOUNT_ID` (the examples use `123456789012`).
3. Optional but friendly: **IAM → Dashboard → Account Alias → Create** (for example `int378-lab-yourname`). The user sign-in URL becomes `https://int378-lab-yourname.signin.aws.amazon.com/console`.
4. Create the **Zero-spend budget** if you haven't (Billing → Budgets → Zero spend budget).
5. Create a working folder on your computer and download/unzip the code bundle `P02_code.zip` (folders `policies/`, `scripts/`, `tools/`).

---

# 🅱️ PART B — CONSOLE METHOD, STEP BY STEP

## B.1 Create the test S3 bucket with two "folders"

1. **S3 → Create bucket** → name `iam-lab-<ACCOUNT_ID>-<4 random digits>` (globally unique), Region ap-south-1, keep **Block all public access ON**, Create.
2. Open the bucket → **Create folder** `reports` → upload a text file `a.txt` containing `public report`.
3. Back at the bucket root → **Create folder** `secret` → upload `b.txt` containing `TOP SECRET payroll`.

Result: `reports/a.txt` and `secret/b.txt`. The goal: `dev-user` may read **only** `reports/`.

## B.2 Create the custom policies (IAM → Policies → Create policy → JSON tab)

For each policy below: paste the JSON → **Next** → Policy name → Description → **Create policy**. Replace `YOUR-LAB-BUCKET` with your bucket name.

### Policy 1: `S3ReadReports` (least privilege on S3)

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

| Line | Explanation |
|---|---|
| `"Version": "2012-10-17"` | Policy language version (always this) |
| 1st statement `Sid: ListOnlyReportsPrefix` | Allows **listing** the bucket, but only when the request asks for a prefix that matches `reports/*` |
| `"Action": "s3:ListBucket"` | The "show me the files" call. **Applies to the BUCKET ARN** (no `/*`) |
| `"Resource": "arn:aws:s3:::YOUR-LAB-BUCKET"` | The bucket itself |
| `"Condition": {"StringLike": {"s3:prefix": ["reports/*"]}}` | `s3:prefix` is the folder the user asks to list; `StringLike` allows `*` wildcards. So listing `secret/` is not allowed |
| 2nd statement `ReadReportObjects` | Allows reading file contents |
| `"Action": "s3:GetObject"` | Download an object. **Applies to OBJECT ARNs** (`.../*`) |
| `"Resource": ".../reports/*"` | Only objects inside `reports/`, so `secret/b.txt` is not readable |

> 💡 **Classic mistake:** putting `ListBucket` on the object ARN (`.../*`) or `GetObject` on the bucket ARN. They need **different resources**, which is why there are two statements.

### Policy 2: `Ec2DevStartStop` (attribute-based, ABAC)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DescribeAll",
      "Effect": "Allow",
      "Action": ["ec2:Describe*"],
      "Resource": "*"
    },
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

| Line | Explanation |
|---|---|
| `"Action": ["ec2:Describe*"]`, `"Resource": "*"` | Read-only "list/inspect" calls on all resources (Describe calls don't support resource-level restriction) |
| `"Action": ["ec2:StartInstances", ...]` | Power operations |
| `"Resource": "arn:aws:ec2:*:*:instance/*"` | Any instance in any region/account part (`*:*`); narrowed by the condition |
| `"StringEquals": {"aws:ResourceTag/Environment": "dev"}` | `aws:ResourceTag/<key>` reads the tag of the instance being acted on. Only instances tagged `Environment=dev` can be started/stopped (production-tagged ones cannot) |

### Policy 3: `EnforceMFA` (deny everything until MFA is used)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowViewAccountInfo",
      "Effect": "Allow",
      "Action": ["iam:GetAccountPasswordPolicy", "iam:ListVirtualMFADevices"],
      "Resource": "*"
    },
    {
      "Sid": "AllowManageOwnPasswordsAndMFA",
      "Effect": "Allow",
      "Action": [
        "iam:ChangePassword", "iam:GetUser",
        "iam:CreateVirtualMFADevice", "iam:DeleteVirtualMFADevice",
        "iam:EnableMFADevice", "iam:ListMFADevices", "iam:ResyncMFADevice"
      ],
      "Resource": [
        "arn:aws:iam::*:user/${aws:username}",
        "arn:aws:iam::*:mfa/${aws:username}"
      ]
    },
    {
      "Sid": "DenyEverythingExceptMfaSetupWhenNoMFA",
      "Effect": "Deny",
      "NotAction": [
        "iam:CreateVirtualMFADevice", "iam:EnableMFADevice", "iam:GetUser",
        "iam:ListMFADevices", "iam:ListVirtualMFADevices", "iam:ResyncMFADevice",
        "iam:ChangePassword", "iam:GetAccountPasswordPolicy", "sts:GetSessionToken"
      ],
      "Resource": "*",
      "Condition": { "BoolIfExists": { "aws:MultiFactorAuthPresent": "false" } }
    }
  ]
}
```

| Part | Explanation |
|---|---|
| Statement 1 | Lets any user read the password policy and list MFA devices (needed to set up MFA in the console) |
| Statement 2 | Lets a user manage **only their own** password and MFA device. `${aws:username}` is a **policy variable**: AWS substitutes the signed-in user's name, so `dev-user` can only touch `user/dev-user` and `mfa/dev-user` |
| Statement 3 `Effect: Deny` + `NotAction [...]` | **Deny everything EXCEPT** the listed actions (those remain available so a user without MFA can still enrol MFA and change the password) |
| `Condition: BoolIfExists aws:MultiFactorAuthPresent = false` | The deny applies when MFA was **not** used. `BoolIfExists` is crucial: with **long-term access keys** the key `aws:MultiFactorAuthPresent` is **absent**; `IfExists` makes the condition true when the key is missing, so access-key users are also blocked until they use an MFA-based session |
| Why Deny and not just "not allowing"? | An **explicit deny beats any allow** from other policies (for example `Developers`), so MFA cannot be bypassed |

### Policy 4: `DevBoundary` (permissions boundary)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "MaximumAllowedServices",
      "Effect": "Allow",
      "Action": ["s3:*", "ec2:*", "cloudwatch:*", "logs:*"],
      "Resource": "*"
    },
    {
      "Sid": "NeverAllowPrivilegeEscalation",
      "Effect": "Deny",
      "Action": ["iam:*", "organizations:*", "account:*"],
      "Resource": "*"
    }
  ]
}
```

| Part | Explanation |
|---|---|
| Allow `s3:*, ec2:*, cloudwatch:*, logs:*` | The **ceiling**: even an admin with this boundary can only ever use these services |
| Deny `iam:*, organizations:*, account:*` | Prevents the classic privilege-escalation path (creating a new admin user/role) |
| A boundary **never grants** anything by itself | It only limits what the identity policies can give |

📸 **Screenshot 1:** the policy list showing the four customer-managed policies.

### Also needed later (inline policy text, created in step B.9): `AllowAssumeS3ReportsReader`

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowAssumeS3ReportsReader",
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::ACCOUNT_ID:role/S3ReportsReaderRole"
    }
  ]
}
```

It lets the `Developers` group call `sts:AssumeRole` on **exactly one role** (a role can only be assumed if **both** the trust policy and the caller's identity policy allow it).

## B.3 Create the groups (RBAC) and attach policies

**IAM → User groups → Create group.** Create three groups:

| Group name | Attach policies (Step "Attach permissions policies") |
|---|---|
| `Developers` | `S3ReadReports`, `Ec2DevStartStop` |
| `Auditors` | `SecurityAudit` (AWS managed: search for it; it grants read-only security/audit access) |
| `AllUsers` | `EnforceMFA` |

📸 **Screenshot 2:** each group's **Permissions** tab.

> **Why groups?** When a new developer joins, you add them to `Developers` and they inherit exactly those permissions; when they leave you remove/disable them. Never attach policies one-by-one to individuals.

## B.4 Create the users

**IAM → Users → Create user.** Do this twice.

| Field | `dev-user` | `auditor-user` |
|---|---|---|
| User name | `dev-user` | `auditor-user` |
| Provide user access to the AWS Management Console | ☑ | ☑ |
| User type | I want to create an IAM user | same |
| Console password | **Custom password** (strong) | same |
| Users must create a new password at next sign-in | ☑ | ☑ |
| Set permissions → **Add user to groups** | `Developers` **and** `AllUsers` | `Auditors` **and** `AllUsers` |
| Tags | `Project=int378-p2` | same |

Create user → **Download .csv** or copy the **console sign-in URL** and password (shown once).

📸 **Screenshot 3:** user list and the group membership of `dev-user`.

## B.5 First sign-in as `dev-user` (use a private window) and see MFA enforcement

1. Open a **private/incognito window** → the sign-in URL (`https://<ACCOUNT_ID or alias>.signin.aws.amazon.com/console`) → IAM user name `dev-user` + the initial password → set a **new password** when asked.
2. Click through the console (S3, EC2). You will see **"You don't have permissions..."** almost everywhere. That is **the EnforceMFA deny working**: the user has not used MFA yet.
3. What still works: **IAM → your user → Security credentials** (needed to enable MFA) and changing your password.

📸 **Screenshot 4:** an "Access denied/not authorized" page before MFA.

## B.6 Configure MFA ⭐

As `dev-user` (private window): top-right menu → **Security credentials → Multi-factor authentication (MFA) → Assign MFA device.**

| Step | Action |
|---|---|
| 1 | Device name `dev-user` (this becomes the serial ARN `arn:aws:iam::<ACCOUNT_ID>:mfa/dev-user`) |
| 2 | Choose **Authenticator app** (or a passkey/security key if you have one: phishing-resistant, preferred) |
| 3 | **Show QR code** → scan it with your authenticator app |
| 4 | Enter **MFA code 1**, wait for the next 30-second code, enter **MFA code 2** → **Add MFA** |

> The two consecutive codes prove your app's clock and secret are in sync. **Back up** your authenticator (or note the secret key) so you aren't locked out; as admin you can resync/remove the device.

**Important:** your current browser session was created **without** MFA, so it stays restricted. **Sign out and sign in again** as `dev-user`: the console now asks for the MFA code, and the session carries `MultiFactorAuthPresent = true`.

Repeat the MFA enrolment for `auditor-user` if you want to test it as well.

📸 **Screenshot 5:** the assigned MFA device in Security credentials; **Screenshot 6:** the MFA prompt at sign-in.

## B.7 Test least privilege in the console (as `dev-user`, signed in WITH MFA)

> The S3 console home page lists all buckets (`s3:ListAllMyBuckets`), which `dev-user` was **not** given: a good lesson, because least privilege means the home page shows "access denied" while specific actions still work. Use the **direct bucket URL**:
> `https://s3.console.aws.amazon.com/s3/buckets/<YOUR-BUCKET>?region=ap-south-1&prefix=reports/`

| Try | Expected | Why |
|---|---|---|
| Open `.../buckets/<bucket>?prefix=reports/` | ✅ You see `a.txt`; open/download works | `ListBucket` with prefix `reports/` and `GetObject` on `reports/*` |
| Open `...?prefix=secret/` | ❌ Access denied | Prefix condition not satisfied |
| Upload a file into `reports/` | ❌ Access denied | No `PutObject` permission |
| EC2 console → Instances | ✅ list visible | `ec2:Describe*` |
| Stop an instance tagged `Environment=dev` | ✅ allowed | Tag condition satisfied |
| Stop an instance tagged `Environment=prod` (or untagged) | ❌ Access denied | Tag condition fails |
| IAM → Users | ❌ Access denied | No IAM permissions |

(If you have no EC2 instance, skip the EC2 rows and prove them with the Policy Simulator in B.11.)

📸 **Screenshots 7-8:** allowed `reports/` listing and denied `secret/` listing.

## B.8 Test from the CLI: long-term key vs MFA session ⭐⭐

### Step 1: create an access key for `dev-user` (lab only)

As **admin**: IAM → Users → `dev-user` → Security credentials → **Create access key → Command Line Interface (CLI)** → acknowledge → create → **copy the Access key ID and Secret** (shown once).

```bash
aws configure --profile dev-user
# AWS Access Key ID: AKIA...        AWS Secret Access Key: ...        Default region: ap-south-1        Default output: json
aws sts get-caller-identity --profile dev-user          # Arn: arn:aws:iam::<id>:user/dev-user   (note: calling this works even without MFA)
```

### Step 2: with the plain long-term key (no MFA) → DENIED

```bash
aws s3 ls s3://<YOUR-BUCKET>/reports/ --profile dev-user
# An error occurred (AccessDenied) when calling the ListObjectsV2 operation: User: arn:aws:iam::...:user/dev-user is not authorized to perform:
# s3:ListBucket ... with an explicit deny in an identity-based policy
```

**Read the message:** "*explicit deny in an identity-based policy*" = the `EnforceMFA` policy.

### Step 3: get an MFA-backed session

```bash
aws sts get-session-token --profile dev-user \
    --serial-number arn:aws:iam::<ACCOUNT_ID>:mfa/dev-user \
    --token-code 123456                                   # the CURRENT 6-digit code from your authenticator app
```

Output contains `AccessKeyId` (starts with `ASIA...`), `SecretAccessKey`, `SessionToken`, `Expiration`. Export them:

```bash
export AWS_ACCESS_KEY_ID=ASIA...
export AWS_SECRET_ACCESS_KEY=...
export AWS_SESSION_TOKEN=...
aws sts get-caller-identity          # still user/dev-user, but now using TEMPORARY credentials
```

(Windows PowerShell: `$env:AWS_ACCESS_KEY_ID="ASIA..."` etc.)

### Step 4: run the permission tests

```bash
aws s3 ls s3://<YOUR-BUCKET>/reports/              # ✅ allowed
aws s3 cp s3://<YOUR-BUCKET>/reports/a.txt -       # ✅ prints: public report
aws s3 ls s3://<YOUR-BUCKET>/secret/               # ❌ AccessDenied (implicit deny)
aws s3 cp s3://<YOUR-BUCKET>/secret/b.txt -        # ❌ AccessDenied
echo hi > x.txt && aws s3 cp x.txt s3://<YOUR-BUCKET>/reports/x.txt   # ❌ AccessDenied (no PutObject)
aws iam list-users                                 # ❌ AccessDenied
aws ec2 describe-instances --region ap-south-1     # ✅ allowed
```

When done: `unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN` (PowerShell: `Remove-Item Env:AWS_*`).

📸 **Screenshot 9:** denied without MFA; **Screenshot 10:** allowed/denied after MFA.

## B.9 Create the role and test role assumption ⭐⭐⭐

### Step 1: create the role (as admin)

**IAM → Roles → Create role.**

| Field | Value |
|---|---|
| Trusted entity type | **Custom trust policy** |
| Trust policy JSON | (below: replace `ACCOUNT_ID`) |
| Permissions | attach `S3ReadReports` |
| Role name | `S3ReportsReaderRole` |
| Description | `Read reports/ - assumable with MFA` |
| Max session duration (role page, after creating) | 1 hour |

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

| Line | Explanation |
|---|---|
| `"Principal": {"AWS": "arn:...:user/dev-user"}` | **Who may assume**: only this user |
| `"Action": "sts:AssumeRole"` | The call used to become the role |
| `Bool aws:MultiFactorAuthPresent = true` | The caller must have authenticated with MFA |
| `NumericLessThan aws:MultiFactorAuthAge = 3600` | MFA must be **fresh** (less than 3,600 seconds old) |

### Step 2: let the Developers group assume it (identity-side permission)

**IAM → User groups → Developers → Permissions → Add permissions → Create inline policy → JSON** → paste the `AllowAssumeS3ReportsReader` policy shown in B.2 → name `AllowAssumeS3ReportsReader` → Create.

### Step 3: assume the role in the console (as `dev-user` with MFA)

User menu (top-right) → **Switch role** → Account = your account ID, Role = `S3ReportsReaderRole`, Display name `S3 Reader`, colour → **Switch Role.** The banner shows you are now **S3ReportsReaderRole**. Open the bucket URL with `prefix=reports/` → works; `prefix=secret/` → denied. **Switch back** from the menu.

### Step 4: assume the role from the CLI

**Method A: one command**

```bash
aws sts assume-role --profile dev-user \
  --role-arn arn:aws:iam::<ACCOUNT_ID>:role/S3ReportsReaderRole \
  --role-session-name lab-session \
  --serial-number arn:aws:iam::<ACCOUNT_ID>:mfa/dev-user \
  --token-code 123456
# returns Credentials {AccessKeyId ASIA..., SecretAccessKey, SessionToken, Expiration}
export AWS_ACCESS_KEY_ID=...  AWS_SECRET_ACCESS_KEY=...  AWS_SESSION_TOKEN=...
aws sts get-caller-identity
#   "Arn": "arn:aws:sts::<ACCOUNT_ID>:assumed-role/S3ReportsReaderRole/lab-session"      ← you ARE the role now
aws s3 ls s3://<YOUR-BUCKET>/reports/      # ✅
aws s3 ls s3://<YOUR-BUCKET>/secret/       # ❌ AccessDenied
```

**Method B: profile-based (the CLI does the work and asks for the MFA code)** add to `~/.aws/config`:

```ini
[profile reports-reader]
role_arn = arn:aws:iam::<ACCOUNT_ID>:role/S3ReportsReaderRole
source_profile = dev-user
mfa_serial = arn:aws:iam::<ACCOUNT_ID>:mfa/dev-user
role_session_name = lab-session
```

```bash
aws s3 ls s3://<YOUR-BUCKET>/reports/ --profile reports-reader      # prompts: Enter MFA code for arn:aws:iam::...:mfa/dev-user:
```

**Method C: the helper script from the bundle** `scripts/02_assume_role_with_mfa.sh` (explained in Part C):

```bash
eval "$(./scripts/02_assume_role_with_mfa.sh 123456)"
```

### Step 5: negative tests (they earn marks!)

| Test | How | Expected |
|---|---|---|
| Assume **without MFA** | run `assume-role` **without** `--serial-number/--token-code` | ❌ `AccessDenied ... is not authorized to perform: sts:AssumeRole` (trust policy needs MFA) |
| Assume as **another user** | as `auditor-user` run `assume-role` for the same role | ❌ AccessDenied (not the trusted principal; no assume permission) |
| Use **expired** credentials | wait until `Expiration` passes | ❌ `ExpiredToken` |
| Wrong MFA code | wrong 6 digits | ❌ `MultiFactorAuthentication failed with invalid MFA one time pass code` |

📸 **Screenshots 11-13:** trust policy, `get-caller-identity` showing `assumed-role/...`, and the negative-test errors.

## B.10 Permissions boundary demo ⭐

1. **IAM → Users → Create user** `boundary-user` (no console access needed).
2. Permissions: **Attach policies directly → AdministratorAccess**.
3. Open the user → **Permissions → Permissions boundary → Set permissions boundary →** choose **DevBoundary** → Set.
4. Test with the simulator (next step) or by creating an access key: `aws iam create-user --user-name x` fails with **explicit deny in a permissions boundary** although the user is an administrator, while `aws s3 ls` works.

## B.11 Verify with the IAM Policy Simulator ⭐⭐ (safe, no real calls)

Open **https://policysim.aws.amazon.com/** (or IAM → Users/Roles → *Simulate*).

1. Select **Users, Groups, and Roles → User → `dev-user`**.
2. Under **Select service** choose *Amazon S3*; **Select actions** `GetObject`, `ListBucket`, `PutObject`; add the resource ARNs (`arn:aws:s3:::<bucket>/reports/a.txt`, `.../secret/b.txt`).
3. **Simulation Settings → Add context key** `aws:MultiFactorAuthPresent` = `true` (boolean) to simulate "with MFA"; leave it out to simulate "without MFA".
4. **Run Simulation.** Results show *allowed* / *denied*, and click a result to see **which policy statement** matched (including explicit deny from `EnforceMFA`).

CLI version:

```bash
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::<ACCOUNT_ID>:user/dev-user \
  --action-names s3:GetObject \
  --resource-arns arn:aws:s3:::<BUCKET>/reports/a.txt \
  --context-entries ContextKeyName=aws:MultiFactorAuthPresent,ContextKeyValues=true,ContextKeyType=boolean \
  --query "EvaluationResults[].[EvalActionName,EvalDecision]" --output table
```

📸 **Screenshot 14:** simulator results with and without the MFA context key.

## B.12 Collect evidence of authentication and authorization 🔎

| Evidence | Where / command | What it proves |
|---|---|---|
| **Credential report** | IAM → Credential report → Download; or `aws iam generate-credential-report && aws iam get-credential-report --query Content --output text \| base64 -d` | Per user: password enabled, **MFA active**, access key age/last use |
| **CloudTrail events** | CloudTrail → Event history → filter *Event name* `AssumeRole`, `GetSessionToken`, `ConsoleLogin`; or `aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=AssumeRole --max-results 5` | **Who** assumed which role, **when**, from which IP, with MFA (`mfaAuthenticated: true` in the event); also AccessDenied events |
| **Access Advisor** | IAM → user → *Access Advisor* tab | Services actually used (basis for tightening permissions) |
| **IAM Access Analyzer** (optional) | IAM → Access Analyzer → Create analyzer | External/unused access findings |
| **Account summary** | `aws iam get-account-summary` | Counts: users, groups, roles, MFA devices |

📸 **Screenshot 15:** credential report (MFA column) and a CloudTrail AssumeRole event.

---

# 🅲 PART C — AUTOMATE WITH CLI SCRIPTS

> Run with an **admin profile in a sandbox account**. Scripts are idempotent-friendly only for the first run: if something already exists you get `EntityAlreadyExists` (clean up first with script 99).

## C.1 `01_setup_iam.sh` (creates everything)

```bash
#!/usr/bin/env bash
# Practical 2 - create the whole IAM lab: bucket, custom policies, groups, users, role, permission boundary.
# Usage: ./01_setup_iam.sh        (run with an ADMIN profile in a SANDBOX account)
set -euo pipefail

HERE="$(cd "$(dirname "$0")" && pwd)"
POLICY_DIR="$HERE/../policies"
BUILD_DIR="$HERE/.build"
STATE_FILE="$HERE/.p2-state.env"
mkdir -p "$BUILD_DIR"

export AWS_DEFAULT_REGION="${AWS_REGION:-ap-south-1}"
# AWS managed policies used in the lab (override only when testing against an emulator)
AUDIT_POLICY_ARN="${AUDIT_POLICY_ARN:-arn:aws:iam::aws:policy/SecurityAudit}"
ADMIN_POLICY_ARN="${ADMIN_POLICY_ARN:-arn:aws:iam::aws:policy/AdministratorAccess}"
ACCOUNT_ID="$(aws sts get-caller-identity --query Account --output text)"
BUCKET="iam-lab-${ACCOUNT_ID}-${RANDOM}"
echo ">> Account: $ACCOUNT_ID   Region: $AWS_DEFAULT_REGION   Bucket: $BUCKET"

# ---------- 1) test bucket with two folders (prefixes) ----------
if [ "$AWS_DEFAULT_REGION" = "us-east-1" ]; then
  aws s3api create-bucket --bucket "$BUCKET" >/dev/null
else
  aws s3api create-bucket --bucket "$BUCKET" --create-bucket-configuration "LocationConstraint=$AWS_DEFAULT_REGION" >/dev/null
fi
echo "public report" > "$BUILD_DIR/a.txt"
echo "TOP SECRET payroll" > "$BUILD_DIR/b.txt"
aws s3 cp "$BUILD_DIR/a.txt" "s3://$BUCKET/reports/a.txt" >/dev/null
aws s3 cp "$BUILD_DIR/b.txt" "s3://$BUCKET/secret/b.txt" >/dev/null

# ---------- 2) fill the placeholders in the policy templates ----------
sed "s/YOUR-LAB-BUCKET/$BUCKET/g" "$POLICY_DIR/s3-read-reports.json"   > "$BUILD_DIR/s3-read-reports.json"
sed "s/ACCOUNT_ID/$ACCOUNT_ID/g"  "$POLICY_DIR/trust-policy-mfa.json"  > "$BUILD_DIR/trust-policy-mfa.json"
sed "s/ACCOUNT_ID/$ACCOUNT_ID/g"  "$POLICY_DIR/assume-role-s3reader.json" > "$BUILD_DIR/assume-role-s3reader.json"
cp "$POLICY_DIR/ec2-dev-start-stop.json" "$POLICY_DIR/enforce-mfa.json" "$POLICY_DIR/permissions-boundary-dev.json" "$BUILD_DIR/"
for f in "$BUILD_DIR"/*.json; do python3 -m json.tool "$f" >/dev/null || { echo "Invalid JSON: $f"; exit 1; }; done

# ---------- 3) customer managed policies ----------
mkpol() { aws iam create-policy --policy-name "$1" --policy-document "file://$2" --description "$3" --query 'Policy.Arn' --output text; }
S3_ARN=$(mkpol S3ReadReports   "$BUILD_DIR/s3-read-reports.json"          "Read-only access to the reports/ prefix")
EC2_ARN=$(mkpol Ec2DevStartStop "$BUILD_DIR/ec2-dev-start-stop.json"      "Start/stop only EC2 tagged Environment=dev")
MFA_ARN=$(mkpol EnforceMFA      "$BUILD_DIR/enforce-mfa.json"             "Deny all except MFA setup until MFA is used")
BND_ARN=$(mkpol DevBoundary     "$BUILD_DIR/permissions-boundary-dev.json" "Permissions boundary for developers")

# ---------- 4) groups (RBAC) ----------
for G in Developers Auditors AllUsers; do aws iam create-group --group-name "$G" >/dev/null; done
aws iam attach-group-policy --group-name Developers --policy-arn "$S3_ARN"
aws iam attach-group-policy --group-name Developers --policy-arn "$EC2_ARN"
aws iam attach-group-policy --group-name Auditors   --policy-arn "$AUDIT_POLICY_ARN"
aws iam attach-group-policy --group-name AllUsers   --policy-arn "$MFA_ARN"
aws iam put-group-policy --group-name Developers --policy-name AllowAssumeS3ReportsReader \
     --policy-document "file://$BUILD_DIR/assume-role-s3reader.json"

# ---------- 5) users, membership, console passwords ----------
gen_password() { echo "$(openssl rand -base64 12 | tr -d '/+=')Aa1!"; }
DEV_PW="$(gen_password)"; AUD_PW="$(gen_password)"
aws iam create-user --user-name dev-user      --tags Key=Project,Value=int378-p2 >/dev/null
aws iam create-user --user-name auditor-user  --tags Key=Project,Value=int378-p2 >/dev/null
for U in dev-user auditor-user; do aws iam add-user-to-group --user-name "$U" --group-name AllUsers; done
aws iam add-user-to-group --user-name dev-user     --group-name Developers
aws iam add-user-to-group --user-name auditor-user --group-name Auditors
aws iam create-login-profile --user-name dev-user     --password "$DEV_PW" --password-reset-required >/dev/null
aws iam create-login-profile --user-name auditor-user --password "$AUD_PW" --password-reset-required >/dev/null

# ---------- 6) role that dev-user may assume ONLY with MFA ----------
aws iam create-role --role-name S3ReportsReaderRole --assume-role-policy-document "file://$BUILD_DIR/trust-policy-mfa.json" \
    --max-session-duration 3600 --description "Read reports/ - assumable with MFA" >/dev/null
aws iam attach-role-policy --role-name S3ReportsReaderRole --policy-arn "$S3_ARN"

# ---------- 7) permission boundary demo user ----------
aws iam create-user --user-name boundary-user --permissions-boundary "$BND_ARN" --tags Key=Project,Value=int378-p2 >/dev/null
aws iam attach-user-policy --user-name boundary-user --policy-arn "$ADMIN_POLICY_ARN"

cat > "$STATE_FILE" <<STATE
ACCOUNT_ID=$ACCOUNT_ID
BUCKET=$BUCKET
AWS_DEFAULT_REGION=$AWS_DEFAULT_REGION
S3_ARN=$S3_ARN
EC2_ARN=$EC2_ARN
MFA_ARN=$MFA_ARN
BND_ARN=$BND_ARN
STATE
chmod 600 "$STATE_FILE"

echo
echo "=============================================================="
echo " IAM lab created."
echo " Console sign-in URL : https://$ACCOUNT_ID.signin.aws.amazon.com/console"
echo " dev-user      initial password: $DEV_PW   (must be changed at first sign-in)"
echo " auditor-user  initial password: $AUD_PW"
echo " Role to assume      : arn:aws:iam::$ACCOUNT_ID:role/S3ReportsReaderRole"
echo " Test bucket         : $BUCKET  (reports/a.txt, secret/b.txt)"
echo " NEXT: sign in as dev-user, set up MFA, then follow Part B steps B.8 onward."
echo "=============================================================="
```

**Line-by-line explanation**

| Section | Explanation |
|---|---|
| `set -euo pipefail` | Stop on any error / undefined variable / failed pipe (never leave a half-built IAM setup silently) |
| `HERE=...`, `POLICY_DIR`, `BUILD_DIR`, `STATE_FILE` | Locates the script folder so it works from any directory; `.build` holds policy copies with placeholders filled; the state file remembers names for cleanup |
| `AUDIT_POLICY_ARN`, `ADMIN_POLICY_ARN` defaults | The two AWS **managed** policies; overridable via environment variables (used for emulator testing) |
| `ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)` | Asks "who am I?" and extracts the account number |
| `BUCKET="iam-lab-${ACCOUNT_ID}-${RANDOM}"` | Globally unique name: account ID + random number |
| `create-bucket` (two variants) | `us-east-1` must **not** pass `LocationConstraint`; other regions must |
| `aws s3 cp ... s3://$BUCKET/reports/a.txt` | S3 has no real folders: the **key** `reports/a.txt` simply contains a slash (prefix) |
| `sed "s/YOUR-LAB-BUCKET/$BUCKET/g"` | Fills the placeholder in the policy template, writing a copy to `.build` |
| `python3 -m json.tool` loop | Validates each JSON file before sending it to AWS (catches syntax errors early) |
| `mkpol()` function | Wraps `create-policy`; `--query 'Policy.Arn' --output text` returns only the new policy's ARN into a variable |
| `create-group`, `attach-group-policy` | Builds the RBAC groups and attaches the right policies |
| `put-group-policy` | Adds the **inline** policy (`AllowAssumeS3ReportsReader`) only to `Developers` |
| `gen_password()` | Random password: 12 random bytes in base64, special characters removed, plus `Aa1!` to satisfy complexity rules |
| `create-user`, `add-user-to-group` | Each user is in `AllUsers` (MFA enforcement) plus their job group |
| `create-login-profile ... --password-reset-required` | Gives console access and forces a password change at first sign-in |
| `create-role ... --assume-role-policy-document file://trust-policy-mfa.json` | Creates the role with the **trust policy** requiring MFA |
| `attach-role-policy` | Gives the role its **permissions** (S3ReadReports) |
| `create-user ... --permissions-boundary "$BND_ARN"` | Creates `boundary-user` with the boundary attached from the start |
| `attach-user-policy ... AdministratorAccess` | Gives the demo user full admin; the boundary will still cap it |
| `cat > "$STATE_FILE"` + `chmod 600` | Saves values for the other scripts; private file permissions |
| Final `echo` block | Prints sign-in URL and the **one-time** initial passwords |

## C.2 `02_assume_role_with_mfa.sh` (helper to get role credentials)

```bash
#!/usr/bin/env bash
# Practical 2 - get TEMPORARY credentials by assuming the role with an MFA code.
# Usage (run as dev-user with the long-term keys profile):
#   eval "$(./02_assume_role_with_mfa.sh 123456)"      # 123456 = current 6-digit code from your authenticator app
# It prints 'export ...' lines; eval exports them into your shell. Then:  aws sts get-caller-identity
set -euo pipefail
CODE="${1:?Usage: $0 <6-digit-MFA-code>}"
PROFILE="${AWS_PROFILE_LONG:-dev-user}"                      # profile that holds dev-user's long-term access key
HERE="$(cd "$(dirname "$0")" && pwd)"
# shellcheck disable=SC1091
source "$HERE/.p2-state.env"
MFA_SERIAL="${MFA_SERIAL:-arn:aws:iam::${ACCOUNT_ID}:mfa/dev-user}"      # the MFA device ARN (console: Security credentials)
ROLE_ARN="arn:aws:iam::${ACCOUNT_ID}:role/S3ReportsReaderRole"

read -r AK SK TOKEN EXPIRY < <(aws sts assume-role --profile "$PROFILE" --role-arn "$ROLE_ARN" \
    --role-session-name "lab-session-$(date +%s)" --serial-number "$MFA_SERIAL" --token-code "$CODE" \
    --duration-seconds 3600 \
    --query 'Credentials.[AccessKeyId,SecretAccessKey,SessionToken,Expiration]' --output text)

echo "export AWS_ACCESS_KEY_ID=$AK"
echo "export AWS_SECRET_ACCESS_KEY=$SK"
echo "export AWS_SESSION_TOKEN=$TOKEN"
echo "echo 'Temporary credentials valid until $EXPIRY'" 
```

| Line | Explanation |
|---|---|
| `CODE="${1:?Usage...}"` | First argument is the MFA code; if missing, print usage and stop |
| `PROFILE=...dev-user` | Uses the CLI profile with dev-user's long-term keys to call STS |
| `source .p2-state.env` | Loads `ACCOUNT_ID` |
| `MFA_SERIAL=...` | The ARN of the virtual MFA device you enrolled (default pattern `mfa/dev-user`) |
| `aws sts assume-role ... --serial-number ... --token-code ...` | The key call: becomes the role **only if** trust policy (MFA) and identity permission allow it |
| `--query 'Credentials.[...]' --output text` + `read -r AK SK TOKEN EXPIRY < <(...)` | Extracts four fields into four shell variables without needing `jq` |
| `echo "export ..."` | Prints commands; with `eval "$(...)"` they run in **your current shell**, setting the temporary credentials (a script cannot change its parent shell's environment directly) |

## C.3 `99_cleanup_iam.sh` (delete everything)

```bash
#!/usr/bin/env bash
# Practical 2 - delete everything created by 01_setup_iam.sh (order matters: detach -> delete).
set -uo pipefail
HERE="$(cd "$(dirname "$0")" && pwd)"
STATE_FILE="$HERE/.p2-state.env"
[ -f "$STATE_FILE" ] || { echo "No state file: nothing to clean"; exit 0; }
# shellcheck disable=SC1090
source "$STATE_FILE"
export AWS_DEFAULT_REGION
arn() { aws iam list-policies --scope Local --query "Policies[?PolicyName=='$1'].Arn" --output text; }

for U in dev-user auditor-user boundary-user; do
  echo ">> cleaning user $U"
  for K in $(aws iam list-access-keys --user-name "$U" --query 'AccessKeyMetadata[].AccessKeyId' --output text 2>/dev/null); do
    aws iam delete-access-key --user-name "$U" --access-key-id "$K"
  done
  aws iam delete-login-profile --user-name "$U" 2>/dev/null
  for S in $(aws iam list-mfa-devices --user-name "$U" --query 'MFADevices[].SerialNumber' --output text 2>/dev/null); do
    aws iam deactivate-mfa-device --user-name "$U" --serial-number "$S"
    aws iam delete-virtual-mfa-device --serial-number "$S" 2>/dev/null
  done
  for G in $(aws iam list-groups-for-user --user-name "$U" --query 'Groups[].GroupName' --output text 2>/dev/null); do
    aws iam remove-user-from-group --user-name "$U" --group-name "$G"
  done
  for P in $(aws iam list-attached-user-policies --user-name "$U" --query 'AttachedPolicies[].PolicyArn' --output text 2>/dev/null); do
    aws iam detach-user-policy --user-name "$U" --policy-arn "$P"
  done
  aws iam delete-user-permissions-boundary --user-name "$U" 2>/dev/null
  aws iam delete-user --user-name "$U"
done

echo ">> cleaning role S3ReportsReaderRole"
for P in $(aws iam list-attached-role-policies --role-name S3ReportsReaderRole --query 'AttachedPolicies[].PolicyArn' --output text 2>/dev/null); do
  aws iam detach-role-policy --role-name S3ReportsReaderRole --policy-arn "$P"
done
aws iam delete-role --role-name S3ReportsReaderRole

for G in Developers Auditors AllUsers; do
  echo ">> cleaning group $G"
  for P in $(aws iam list-attached-group-policies --group-name "$G" --query 'AttachedPolicies[].PolicyArn' --output text 2>/dev/null); do
    aws iam detach-group-policy --group-name "$G" --policy-arn "$P"
  done
  for N in $(aws iam list-group-policies --group-name "$G" --query 'PolicyNames[]' --output text 2>/dev/null); do
    aws iam delete-group-policy --group-name "$G" --policy-name "$N"
  done
  aws iam delete-group --group-name "$G"
done

for N in S3ReadReports Ec2DevStartStop EnforceMFA DevBoundary; do
  A="$(arn "$N")"; [ -n "$A" ] && { echo ">> deleting policy $N"; aws iam delete-policy --policy-arn "$A"; }
done

if [ -n "${BUCKET:-}" ]; then
  echo ">> deleting bucket $BUCKET"
  aws s3 rm "s3://$BUCKET" --recursive >/dev/null 2>&1
  aws s3api delete-bucket --bucket "$BUCKET"
fi
rm -rf "$HERE/.build" "$STATE_FILE"
echo ">> IAM lab cleaned up. Remove local credential profiles with:  aws configure list-profiles  (and edit ~/.aws/credentials)"
```

**Why this order?** IAM refuses to delete an entity while it still has attachments. Per user: delete **access keys, login profile, MFA devices**, remove from **groups**, detach **managed policies**, remove the **boundary**, then delete the user. Roles/groups: detach policies (managed and inline) first. Policies last. `set -uo pipefail` **without `-e`** lets the cleanup continue even when one item is already gone. `2>/dev/null` hides "not found" noise.

---

# 🅳 PART D — PROVE THE LOGIC OFFLINE: THE POLICY SIMULATOR TOOL

Before touching AWS you can **predict** every result with a small Python tool (included, **tested**). It models the evaluation rules from Section 1.3 using the **same policy JSON files**. It is a teaching approximation, not AWS itself: confirm in the real Policy Simulator.

## D.1 Run it

```bash
cd tools
python3 test_iam_lab.py
```

Tested output:

```
WHO                  ACTION / SCENARIO                                RESULT        EXPECTED
--------------------------------------------------------------------------------------------------
dev-user (NO MFA)    list reports/ prefix                             explicitDeny  explicitDeny  OK
dev-user (NO MFA)    change own password (allowed w/o MFA)            allowed       allowed       OK
dev-user (MFA)       list reports/ prefix                             allowed       allowed       OK
dev-user (MFA)       list secret/ prefix                              implicitDeny  implicitDeny  OK
dev-user (MFA)       read reports/a.txt                               allowed       allowed       OK
dev-user (MFA)       read secret/b.txt                                implicitDeny  implicitDeny  OK
dev-user (MFA)       upload reports/x.txt                             implicitDeny  implicitDeny  OK
dev-user (MFA)       iam:ListUsers                                    implicitDeny  implicitDeny  OK
dev-user (MFA)       ec2:DescribeInstances                            allowed       allowed       OK
dev-user (MFA)       stop instance tagged Environment=dev             allowed       allowed       OK
dev-user (MFA)       stop instance tagged Environment=prod            implicitDeny  implicitDeny  OK
auditor-user (MFA)   iam:ListUsers (audit read)                       allowed       allowed       OK
auditor-user (MFA)   read reports/a.txt (data)                        implicitDeny  implicitDeny  OK
auditor-user (MFA)   ec2:StopInstances                                implicitDeny  implicitDeny  OK
admin + boundary     s3:ListAllMyBuckets                              allowed       allowed       OK
admin + boundary     iam:CreateUser (blocked by boundary)             explicitDeny  explicitDeny  OK
admin + boundary     rds:DescribeDBInstances (outside boundary)       implicitDeny  implicitDeny  OK
admin (no boundary)  iam:CreateUser                                   allowed       allowed       OK

ROLE TRUST POLICY (who may assume S3ReportsReaderRole):
  dev-user WITH MFA (age 600 s)      -> ALLOWED  (expected ALLOWED) OK
  dev-user WITHOUT MFA               -> DENIED   (expected DENIED) OK
  dev-user MFA too old (7200 s)      -> DENIED   (expected DENIED) OK
  auditor-user WITH MFA              -> DENIED   (expected DENIED) OK

ALL CHECKS PASSED
```

(The `auditor-user` rows use a small stand-in policy `security-audit-lite.json`; the real `SecurityAudit` managed policy is much larger but has the same read-only nature.)

## D.2 The engine, explained (`tools/iam_policy_lab.py`)

| Function | What it does |
|---|---|
| `as_list(x)` | Policies allow a single string or a list: normalizes to a list |
| `substitute(text, ctx)` | Replaces policy variables such as `${aws:username}` using the request context dictionary |
| `match_action(patterns, action)` | Case-insensitive wildcard match (`ec2:Describe*` matches `ec2:DescribeInstances`) using `fnmatch` |
| `match_resource(patterns, resource, ctx)` | Wildcard match of the ARN after variable substitution |
| `condition_ok(condition, ctx)` | Evaluates each operator: `StringEquals/NotEquals/Like`, `Bool`, `Null`, `NumericLessThan...`; supports the **`IfExists`** suffix (missing key → condition satisfied) and treats negated operators on missing keys as true, like AWS |
| `statement_applies(...)` | A statement applies if the action matches (`Action` or `NotAction`), the resource matches (`Resource`/`NotResource`) and the conditions pass |
| `evaluate(identity_policies, action, resource, ctx, boundary)` | **Step 1:** explicit Deny anywhere → `explicitDeny`. **Step 2:** need an Allow in identity policies else `implicitDeny`. **Step 3:** if a boundary exists it must also Allow else `implicitDeny`. Otherwise `allowed` |
| `can_assume(trust_policy, principal_arn, ctx)` | Checks a role trust policy: is the principal listed and do the MFA conditions hold? |
| `load(path, **replacements)` | Reads a JSON policy and substitutes placeholders like `ACCOUNT_ID` |

The **request context** (`ctx`) is just a dictionary of condition keys, for example `{"aws:MultiFactorAuthPresent": "true", "aws:MultiFactorAuthAge": "600", "s3:prefix": "reports/"}`. With **long-term keys** the MFA key is simply **absent** (that is exactly what `BoolIfExists` handles).

> **Try it yourself:** edit `enforce-mfa.json` changing `BoolIfExists` to `Bool`, re-run the tests: the "NO MFA" cases stop being denied for long-term keys because the key is absent and plain `Bool` then fails. This is the most common real-world MFA-policy bug.

---

# 🅴 PART E — VERIFY, TROUBLESHOOT, CLEAN UP, REPORT

## E.1 RBAC verification matrix (fill with YOUR real results) ✍️

| # | Principal | Action | Expected | Actual | Evidence |
|---|---|---|---|---|---|
| 1 | dev-user, **no MFA** (long-term key) | `s3 ls reports/` | ❌ explicit deny (EnforceMFA) | | |
| 2 | dev-user, no MFA | change own password / `get-session-token` | ✅ allowed | | |
| 3 | dev-user **with MFA** | list/get `reports/a.txt` | ✅ | | |
| 4 | dev-user with MFA | list/get `secret/b.txt` | ❌ implicit deny | | |
| 5 | dev-user with MFA | upload to `reports/` | ❌ | | |
| 6 | dev-user with MFA | `iam list-users` | ❌ | | |
| 7 | dev-user with MFA | stop EC2 tagged `Environment=dev` / `prod` | ✅ / ❌ | | |
| 8 | dev-user via **role** with MFA | list `reports/` | ✅ | | |
| 9 | dev-user role **without MFA** | `assume-role` | ❌ | | |
| 10 | auditor-user | `assume-role` of S3ReportsReaderRole | ❌ | | |
| 11 | auditor-user (with MFA) | `iam list-users` / `ec2 stop-instances` | ✅ / ❌ | | |
| 12 | boundary-user (admin + boundary) | `iam create-user` / `s3 ls` | ❌ / ✅ | | |

## E.2 Troubleshooting table 🛠️

| Symptom | Cause | Fix |
|---|---|---|
| Everything is "AccessDenied" for dev-user even after MFA enrolment | Session started **before** MFA (console) or using long-term keys (CLI) | Sign out/in with MFA; use `get-session-token` and export the temporary credentials |
| `MalformedPolicyDocument` | JSON syntax error, placeholder left (`YOUR-LAB-BUCKET`, `ACCOUNT_ID`), wrong `Version` | `python3 -m json.tool file.json`; substitute placeholders |
| Cannot list `reports/` | `ListBucket` resource not the **bucket** ARN, or the prefix condition wrong | Use the policy exactly as shown; list with `prefix=reports/` |
| S3 console home "Access denied" | Home page needs `s3:ListAllMyBuckets` (not granted by design) | Use the direct bucket URL or CLI |
| `An error occurred (AccessDenied) when calling the AssumeRole operation` | Trust policy principal/MFA mismatch, caller lacks `sts:AssumeRole` permission, MFA missing/old/wrong code | Check both sides; pass `--serial-number` and a fresh `--token-code` |
| `MultiFactorAuthentication failed with invalid MFA one time pass code` | Wrong/expired code or clock drift | Use the next code; sync phone time; resync MFA device in IAM |
| `Cannot perform the operation on the protected role` / delete fails | Entities still attached | Follow the cleanup order |
| `EntityAlreadyExists` | Re-running setup | Run `99_cleanup_iam.sh` first |
| `LimitExceeded` | Too many access keys/policies | Delete old keys/versions |
| Policy change seems ignored | Propagation delay (seconds) or cached credentials | Wait ~10-60 s; re-assume the role |
| Simulator says denied but real call works (or vice versa) | Missing context keys (MFA, tags), resource-based policies, SCPs not modeled | Add context keys; remember bucket/resource policies and SCPs |
| Locked yourself out | Applied deny to your admin | Use the root user (with MFA) to fix, or another admin; keep a second admin session during tests |

## E.3 Best-practice review ✅ (write this in your report)

```
✔ Groups (RBAC) instead of per-user policies                  ✔ Least privilege: specific actions, resources AND conditions (prefix, tag)
✔ MFA enforced by an explicit-deny policy (BoolIfExists)      ✔ Role with trust policy requiring FRESH MFA (temporary credentials, no standing keys)
✔ Permissions boundary prevents privilege escalation          ✔ Evidence via credential report, CloudTrail, simulator
✘ Still better in production: IAM Identity Center (SSO) instead of IAM users, phishing-resistant MFA (FIDO2/passkeys), no long-lived access keys,
  SCPs in AWS Organizations, Access Analyzer reviews, break-glass admin role, alerts for root login/IAM changes (Units IV-VI)
```

## E.4 Cleanup 🧹 (MANDATORY)

**CLI:** `./scripts/99_cleanup_iam.sh` (then delete the local CLI profile `dev-user` from `~/.aws/credentials`).
**Console:** delete access keys → deactivate/delete MFA devices → remove users from groups → delete users (`dev-user`, `auditor-user`, `boundary-user`) → delete role `S3ReportsReaderRole` → delete groups (detach policies first) → delete the four custom policies → empty and delete the S3 bucket → remove the authenticator-app entries from your phone.
**Check:** IAM dashboard shows no leftover lab users; Billing shows no charges.

## E.5 Evidence checklist 📸

```
☐ 1 Custom policies list                          ☐ 2 Groups with attached policies (Developers, Auditors, AllUsers)       ☐ 3 Users + group membership
☐ 4 Access denied before MFA (console)            ☐ 5 MFA device assigned + MFA prompt at sign-in                          ☐ 6 Allowed reports/ vs denied secret/ (console)
☐ 7 CLI: denied with long-term key, allowed after get-session-token (MFA)        ☐ 8 Role trust policy + permissions policy
☐ 9 assume-role output and get-caller-identity showing assumed-role/...          ☐ 10 Negative tests (no MFA, wrong user, expired)
☐ 11 Permissions boundary demo (admin blocked from IAM)                          ☐ 12 Policy Simulator results (with/without MFA key)
☐ 13 Credential report (MFA column) + CloudTrail AssumeRole event                ☐ 14 Offline simulator output (ALL CHECKS PASSED)       ☐ 15 Cleanup proof
```

## E.6 Report template ✍️

```
Title: Practical 2 - IAM Users, Groups, Roles, Custom Policies, MFA and RBAC
Aim: (syllabus line)      Requirements: AWS sandbox account, authenticator app, AWS CLI, browser
Theory: IAM entities, policy structure (Effect/Action/Resource/Condition), evaluation logic, STS and roles (trust vs permission policy), MFA, least privilege, RBAC vs ABAC, permission boundary
Architecture diagram: Section 0.1
Procedure: Steps B.1-B.12 (with screenshots and a one-line WHY for each)        Policies: the four custom policies + trust policy + inline policy with explanations
Observations: RBAC verification matrix (expected vs actual) + simulator results + CloudTrail evidence
Result: users authenticate with MFA; authorization limited to reports/ and dev-tagged EC2; role assumption works only with fresh MFA; boundary blocks IAM actions for admin
Conclusion and precautions: least privilege, MFA, temporary credentials, protect keys, cleanup
```

## E.7 Viva questions 🎯

**Q1. Difference between authentication and authorization?** Authentication proves who you are (password + MFA); authorization decides what you may do (policies).

**Q2. User vs group vs role?** A user is a long-term identity; a group is a collection for attaching permissions; a role has no permanent credentials and is assumed to get temporary ones.

**Q3. What are the two policies of a role?** A trust policy (who can assume it) and a permissions policy (what it can do); the caller also needs `sts:AssumeRole` permission.

**Q4. How does AWS evaluate permissions?** Default deny; explicit deny always wins; otherwise an allow is needed; boundaries/SCPs must also allow.

**Q5. Why does the S3 policy have two statements?** `ListBucket` applies to the bucket ARN (with a prefix condition) and `GetObject` to the object ARNs (`/reports/*`).

**Q6. How does the EnforceMFA policy work and why `BoolIfExists`?** An explicit Deny with `NotAction` for MFA-setup actions when MFA is absent; `IfExists` makes it apply to long-term keys where the MFA key is missing.

**Q7. Why do access-key calls need `get-session-token`?** Long-term keys carry no MFA information; `get-session-token` with an MFA code returns temporary credentials marked as MFA-authenticated.

**Q8. What is a permissions boundary?** A policy that caps the maximum permissions of a user/role; effective permissions are the intersection of the identity policy and the boundary.

**Q9. What is RBAC and how did you implement it?** Permissions are assigned to roles/groups by job function (`Developers`, `Auditors`), and users get them by membership.

**Q10. What is ABAC?** Access based on attributes such as tags: our EC2 policy allows start/stop only when `Environment=dev`.

**Q11. How do you verify authorization without breaking anything?** IAM Policy Simulator / `simulate-principal-policy`, plus testing with the real identity and checking CloudTrail.

**Q12. Why prefer roles over access keys?** No long-lived secrets, automatic expiry, auditability and conditions like MFA.

**Q13. What does `${aws:username}` do?** It is a policy variable replaced with the caller's user name, so users can manage only their own resources.

**Q14. What does an STS session token contain?** AccessKeyId (ASIA...), SecretAccessKey, SessionToken and an expiration time.

**Q15. How would you improve this setup in a company?** IAM Identity Center with SSO/MFA, no IAM users or keys, SCP guardrails, Access Analyzer, tag/ABAC strategy, central logging and alerts on IAM changes.

---

## ✅ QUICK COMMAND CHEAT SHEET

```bash
aws sts get-caller-identity                                        # who am I?
aws iam create-policy --policy-name X --policy-document file://p.json
aws iam create-group --group-name G ; aws iam attach-group-policy --group-name G --policy-arn ARN
aws iam create-user --user-name U ; aws iam add-user-to-group --user-name U --group-name G
aws iam create-role --role-name R --assume-role-policy-document file://trust.json ; aws iam attach-role-policy --role-name R --policy-arn ARN
aws sts get-session-token --serial-number MFA_ARN --token-code 123456
aws sts assume-role --role-arn ROLE_ARN --role-session-name s --serial-number MFA_ARN --token-code 123456
aws iam simulate-principal-policy --policy-source-arn USER_ARN --action-names s3:GetObject --resource-arns OBJECT_ARN
aws iam generate-credential-report ; aws iam get-credential-report
```

**🫡 PRACTICAL 2 COMPLETE.** Next manual: **Practical 3: AWS CloudFormation, update stacks, change sets, rollback, and CloudFormation vs Terraform.**
