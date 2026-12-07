# 🧪 UNIT V — PART 8: PRACTICAL LAB GUIDE (PRACTICAL 2: AWS IAM + PRACTICAL 7: DEVSECOPS IN JENKINS)

> **Covered in this document:** lab rules and what was **tested** → **PRACTICAL 2 (IAM)**: prepare a test bucket → create groups → create **custom policies** (S3 read-only prefix, tag-based EC2 control, enforce-MFA) → attach managed and custom policies (least privilege) → create users and add to groups → set up **MFA** → verify **MFA enforcement** → test **allowed vs denied** actions → create a **role** with an MFA trust policy and **test role assumption** → **permission boundary** demo → **RBAC verification matrix** (Policy Simulator) → credential report and CloudTrail evidence → cleanup → **PRACTICAL 7 (DevSecOps pipeline)**: install the scanners **with checksum verification** → project layout (vulnerable vs secure demo) → run each scanner by hand (**real outputs**) → Jenkins credentials for app secrets → the DevSecOps `Jenkinsfile` explained (gate helper, `ENFORCE_GATES`) → three pipeline runs (vulnerable enforced, vulnerable report-only, secure + deploy) → security summary report → verifying secret handling and container hardening → bonus extensions → troubleshooting → evidence checklists → cleanup → report templates → practical viva → quick checklists.

---

Absolutely mate. 😤🔥 Here is the final lab manual for Unit V. Your syllabus lines:

> **P2:** *Create IAM users, groups, roles, and custom policies in AWS. Configure Multi-Factor Authentication (MFA), assign least-privilege permissions, test role assumption, and verify authentication and authorization using Role-Based Access Control (RBAC).*
>
> **P7:** *Integrate DevSecOps practices into a Jenkins pipeline by performing source code analysis, scanning Docker images for vulnerabilities, securely managing application secrets, and generating security assessment reports.*

---

# 0️⃣ RULES AND WHAT WAS TESTED

```
• Use a learning/sandbox AWS account (not production). IAM itself is free; S3/EC2 used here cost almost nothing, but clean up.
• Never put real secrets in the demo; the demo credentials are FAKE and deliberately insecure (training only).
• Restrict any server ports to your IP (Unit III/IV rules). Terminate EC2 instances when finished.
• Free Tier terms for new AWS accounts changed in 2025: check Billing.
```

**Tested before delivery ✅** (real tools run on the demo projects): Bandit, gitleaks, pip-audit, Hadolint, Checkov, Trivy (secrets/misconfig mode), the installer's checksum verification, `security_summary.py`, the Secrets Manager/KMS demo (with `moto`), all IAM policy JSON (valid), Kubernetes manifests (kubeconform + Checkov), and the exit-code behavior of every gate (**vulnerable app fails, secure app passes**).
**Not tested here ⚠️:** the IAM CLI commands against a real AWS account, the Jenkins pipeline run itself, and Trivy's vulnerability scan (it needs to download its vulnerability database from the internet). Follow the steps and use the troubleshooting tables if something differs.

**Lab bundle:** `U5_lab_files.zip` contains `iam/*.json`, `Jenkinsfile.devsecops`, `install_security_tools.sh`, `security_summary.py`, `demo/vuln`, `demo/secure`, `demo/terraform_*`, `k8s/*.yaml`, `sample_reports/`, `secrets_kms_demo.py`, `pre-commit-config.yaml`.

---

# 🅰️ PRACTICAL 2: AWS IAM, MFA, LEAST PRIVILEGE, ROLES AND RBAC

## A.1 What you will build

```
GROUPS                      POLICIES                                        USERS
 Developers  ─────────▶  S3ReadReports (custom)  + Ec2DevStartStop (custom)   dev-user
 Auditors    ─────────▶  SecurityAudit (AWS managed, read-only audit)          auditor-user
 AllUsers    ─────────▶  EnforceMFA (custom: deny everything until MFA)        (both users)
ROLE  S3ReportsReaderRole: trust = dev-user WITH MFA ; permissions = S3ReadReports   → temporary credentials via STS
```

## A.2 Step 1: prepare variables and a test bucket

Use CloudShell or a terminal with an **admin** profile.

```bash
export AWS_REGION=ap-south-1
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
BUCKET=iam-lab-$ACCOUNT_ID-$RANDOM           # must be globally unique
aws s3 mb s3://$BUCKET --region $AWS_REGION
echo "public report"  > a.txt ; echo "TOP SECRET payroll" > b.txt
aws s3 cp a.txt s3://$BUCKET/reports/a.txt
aws s3 cp b.txt s3://$BUCKET/secret/b.txt
aws s3 ls s3://$BUCKET/ --recursive
echo "ACCOUNT_ID=$ACCOUNT_ID BUCKET=$BUCKET"
```

(The lab proves `dev-user` can read **only** `reports/` and not `secret/`.)

## A.3 Step 2: prepare policy files from the bundle

```bash
cd iam                                                   # folder from U5_lab_files.zip
sed "s/YOUR-LAB-BUCKET/$BUCKET/g" s3-read-reports.json > /tmp/s3-read-reports.json
sed "s/ACCOUNT_ID/$ACCOUNT_ID/g"  trust-policy-mfa.json > /tmp/trust-policy-mfa.json
cp ec2-dev-start-stop.json enforce-mfa.json permissions-boundary-dev.json /tmp/
python3 -m json.tool /tmp/s3-read-reports.json > /dev/null && echo "policy JSON is valid"
```

## A.4 Step 3: create the three custom managed policies

```bash
aws iam create-policy --policy-name S3ReadReports   --policy-document file:///tmp/s3-read-reports.json    --description "Read-only access to the reports/ prefix"
aws iam create-policy --policy-name Ec2DevStartStop --policy-document file:///tmp/ec2-dev-start-stop.json  --description "Start/stop only EC2 tagged Environment=dev"
aws iam create-policy --policy-name EnforceMFA      --policy-document file:///tmp/enforce-mfa.json         --description "Deny all except MFA setup until MFA is used"
aws iam list-policies --scope Local --query "Policies[].[PolicyName,Arn]" --output table
```

Explain in the report what each policy does (see Part 3 §4): **S3ReadReports** = `ListBucket` on the bucket ARN restricted by `s3:prefix` + `GetObject` on `reports/*`; **Ec2DevStartStop** = ABAC using `aws:ResourceTag/Environment = dev`; **EnforceMFA** = explicit **Deny** (with `NotAction` + `BoolIfExists MultiFactorAuthPresent=false`) so a user without MFA can only manage their own MFA/password.

## A.5 Step 4: create groups and attach policies (RBAC) ⭐

```bash
aws iam create-group --group-name Developers
aws iam create-group --group-name Auditors
aws iam create-group --group-name AllUsers

POL_ARN() { aws iam list-policies --scope Local --query "Policies[?PolicyName=='$1'].Arn" --output text; }
aws iam attach-group-policy --group-name Developers --policy-arn $(POL_ARN S3ReadReports)
aws iam attach-group-policy --group-name Developers --policy-arn $(POL_ARN Ec2DevStartStop)
aws iam attach-group-policy --group-name Auditors   --policy-arn arn:aws:iam::aws:policy/SecurityAudit
aws iam attach-group-policy --group-name AllUsers   --policy-arn $(POL_ARN EnforceMFA)
aws iam list-attached-group-policies --group-name Developers
```

## A.6 Step 5: create users and put them in groups

```bash
aws iam create-user --user-name dev-user
aws iam create-user --user-name auditor-user
aws iam add-user-to-group --user-name dev-user      --group-name Developers
aws iam add-user-to-group --user-name dev-user      --group-name AllUsers
aws iam add-user-to-group --user-name auditor-user  --group-name Auditors
aws iam add-user-to-group --user-name auditor-user  --group-name AllUsers

# console access: set a temporary password and force a change at first login (use a strong generated value)
aws iam create-login-profile --user-name dev-user --password 'ChangeMe-Str0ng!2026' --password-reset-required
aws iam get-group --group-name Developers --query "Users[].UserName"
```

For CLI testing create an **access key** for `dev-user` (lab only; delete it at cleanup):

```bash
aws iam create-access-key --user-name dev-user      # save AccessKeyId/SecretAccessKey securely (shown once)
aws configure --profile dev-user                     # enter them; region ap-south-1
aws sts get-caller-identity --profile dev-user       # shows the dev-user ARN
```

📸 Screenshots: groups with attached policies; users and group membership.

## A.7 Step 6: configure MFA ⭐

**Console method (recommended):** sign in as `dev-user` (account ID/alias sign-in URL) → set new password → **Security credentials → Assign MFA device → Authenticator app** → scan the QR code with an authenticator app → enter two consecutive codes → done. (Use a FIDO2 security key/passkey for phishing-resistant MFA if available.)

**CLI method for the virtual MFA device (admin creates, user enables):**

```bash
aws iam create-virtual-mfa-device --virtual-mfa-device-name dev-user-mfa --outfile qr.png --bootstrap-method QRCodePNG
aws iam enable-mfa-device --user-name dev-user --serial-number arn:aws:iam::$ACCOUNT_ID:mfa/dev-user-mfa \
    --authentication-code1 123456 --authentication-code2 654321        # two consecutive TOTP codes
aws iam list-mfa-devices --user-name dev-user
```

(Delete `qr.png` after scanning; it contains the seed secret.)

## A.8 Step 7: prove MFA enforcement ⭐⭐

```
BEFORE MFA is enabled:
  dev-user (CLI, long-term key):  aws s3 ls s3://$BUCKET/reports/ --profile dev-user
      → An error occurred (AccessDenied) ... explicit deny in an identity-based policy (EnforceMFA)
AFTER MFA is enabled, get a temporary session WITH MFA:
  aws sts get-session-token --serial-number arn:aws:iam::$ACCOUNT_ID:mfa/dev-user-mfa --token-code <6-digit> --profile dev-user
  → returns AccessKeyId, SecretAccessKey, SessionToken, Expiration   (these credentials carry MultiFactorAuthPresent=true)
  export AWS_ACCESS_KEY_ID=... AWS_SECRET_ACCESS_KEY=... AWS_SESSION_TOKEN=...
  aws s3 ls s3://$BUCKET/reports/      → allowed
```

Explain: the explicit **Deny** wins (policy evaluation, Part 3) until `aws:MultiFactorAuthPresent` is true. In the console the same happens automatically: after MFA sign-in, actions work.

## A.9 Step 8: test least privilege (allowed vs denied) ✅

With the **MFA session** exported (A.8):

```bash
aws s3 ls s3://$BUCKET/reports/                     # ✔ allowed  (ListBucket with prefix reports/)
aws s3 cp s3://$BUCKET/reports/a.txt -              # ✔ allowed  (GetObject on reports/*)
aws s3 ls s3://$BUCKET/secret/                      # ✘ AccessDenied (prefix not allowed)
aws s3 cp s3://$BUCKET/secret/b.txt -               # ✘ AccessDenied
aws s3 cp a.txt s3://$BUCKET/reports/new.txt        # ✘ AccessDenied (no PutObject)
aws iam list-users                                  # ✘ AccessDenied (no IAM permissions)
aws ec2 describe-instances                          # ✔ allowed (Describe*)
```

EC2 tag-based control (optional with one tiny instance tagged `Environment=dev` and another tagged `prod`): `aws ec2 stop-instances --instance-ids <dev-id>` ✔ allowed; for the prod-tagged instance ✘ `UnauthorizedOperation`. (If you don't want to launch instances, prove it with the simulator in A.12.)

📸 Screenshots: allowed and denied outputs.

## A.10 Step 9: create a role and test role assumption ⭐⭐⭐

```bash
# 1. role with the MFA-required trust policy (replace the user name in the file if yours differs)
aws iam create-role --role-name S3ReportsReaderRole --assume-role-policy-document file:///tmp/trust-policy-mfa.json --max-session-duration 3600
# 2. permissions of the role
aws iam attach-role-policy --role-name S3ReportsReaderRole --policy-arn $(POL_ARN S3ReadReports)
# 3. allow dev-user to call sts:AssumeRole on THIS role only (identity-side permission)
cat > /tmp/assume-role-policy.json <<EOF
{ "Version": "2012-10-17",
  "Statement": [ { "Effect": "Allow", "Action": "sts:AssumeRole", "Resource": "arn:aws:iam::$ACCOUNT_ID:role/S3ReportsReaderRole" } ] }
EOF
aws iam put-group-policy --group-name Developers --policy-name AllowAssumeS3ReportsReader --policy-document file:///tmp/assume-role-policy.json
```

Assume it **with MFA** (as `dev-user` using a long-term profile, not the already-assumed session):

```bash
aws sts assume-role --role-arn arn:aws:iam::$ACCOUNT_ID:role/S3ReportsReaderRole --role-session-name lab-session \
    --serial-number arn:aws:iam::$ACCOUNT_ID:mfa/dev-user-mfa --token-code <6-digit> --profile dev-user
# → Credentials {AccessKeyId, SecretAccessKey, SessionToken, Expiration}
export AWS_ACCESS_KEY_ID=... AWS_SECRET_ACCESS_KEY=... AWS_SESSION_TOKEN=...
aws sts get-caller-identity          # Arn: arn:aws:sts::<id>:assumed-role/S3ReportsReaderRole/lab-session
aws s3 ls s3://$BUCKET/reports/      # ✔ allowed
aws s3 ls s3://$BUCKET/secret/       # ✘ AccessDenied
```

**Negative tests (very good for marks):**

```
1. Assume the role WITHOUT --serial-number/--token-code → AccessDenied (trust policy requires aws:MultiFactorAuthPresent=true)
2. auditor-user tries to assume it → AccessDenied (not a trusted principal and no sts:AssumeRole permission)
3. After the session Expiration time → ExpiredToken (temporary credentials stop working)
```

Profile-based alternative (`~/.aws/config`):

```ini
[profile reports-reader]
role_arn = arn:aws:iam::ACCOUNT_ID:role/S3ReportsReaderRole
source_profile = dev-user
mfa_serial = arn:aws:iam::ACCOUNT_ID:mfa/dev-user-mfa
```

`aws s3 ls s3://$BUCKET/reports/ --profile reports-reader` (the CLI prompts for the MFA code).

## A.11 Step 10: permission boundary demo (optional, impressive)

```bash
aws iam create-policy --policy-name DevBoundary --policy-document file:///tmp/permissions-boundary-dev.json
aws iam create-user --user-name boundary-user --permissions-boundary arn:aws:iam::$ACCOUNT_ID:policy/DevBoundary
aws iam attach-user-policy --user-name boundary-user --policy-arn arn:aws:iam::aws:policy/AdministratorAccess
# Effective permissions = AdministratorAccess ∩ boundary → s3/ec2/cloudwatch/logs allowed, ALL iam:* denied
aws iam simulate-principal-policy --policy-source-arn arn:aws:iam::$ACCOUNT_ID:user/boundary-user \
    --action-names s3:ListAllMyBuckets iam:CreateUser --query "EvaluationResults[].[EvalActionName,EvalDecision]" --output table
# expected: s3:ListAllMyBuckets → allowed ; iam:CreateUser → implicitDeny/explicitDeny
```

Explain: even though the user has `AdministratorAccess`, the **boundary** blocks privilege escalation.

## A.12 Step 11: verify RBAC with the Policy Simulator ⭐ (no real resources needed)

```bash
SIM() { aws iam simulate-principal-policy --policy-source-arn "$1" --action-names $2 --resource-arns "$3" \
        --query "EvaluationResults[].[EvalActionName,EvalDecision]" --output text; }
DEV=arn:aws:iam::$ACCOUNT_ID:user/dev-user ; AUD=arn:aws:iam::$ACCOUNT_ID:user/auditor-user
SIM $DEV s3:GetObject arn:aws:s3:::$BUCKET/reports/a.txt        # allowed
SIM $DEV s3:GetObject arn:aws:s3:::$BUCKET/secret/b.txt         # implicitDeny
SIM $AUD s3:GetObject arn:aws:s3:::$BUCKET/reports/a.txt        # implicitDeny (SecurityAudit is metadata/read-audit, not data read)
SIM $DEV ec2:StartInstances "arn:aws:ec2:$AWS_REGION:$ACCOUNT_ID:instance/*"   # depends on tag context
```

(Note: the simulator doesn't know your MFA state unless you pass context keys: use `--context-entries ContextKeyName=aws:MultiFactorAuthPresent,ContextKeyValues=true,ContextKeyType=boolean` to simulate "with MFA". The console Policy Simulator at `policysim.aws.amazon.com` does this graphically.)

### RBAC verification matrix (fill in with your results) ✍️

| Principal | Action | Expected | Actual |
|---|---|---|---|
| dev-user (no MFA) | `s3:ListBucket reports/` | **Denied** (EnforceMFA) | |
| dev-user (with MFA) | list/get `reports/` | Allowed | |
| dev-user (with MFA) | get `secret/b.txt` | Denied (implicit) | |
| dev-user (with MFA) | `s3:PutObject reports/x` | Denied | |
| dev-user (with MFA) | `iam:ListUsers` | Denied | |
| dev-user via **role** with MFA | list `reports/` | Allowed | |
| dev-user via role **without MFA** | assume role | Denied (trust policy) | |
| auditor-user | assume `S3ReportsReaderRole` | Denied | |
| auditor-user | `iam:ListUsers`/`iam:GetAccountSummary` | Allowed (SecurityAudit read) | |
| auditor-user | `ec2:StopInstances` | Denied | |
| boundary-user (Admin + boundary) | `iam:CreateUser` | Denied | |

## A.13 Step 12: evidence from reports and logs

```bash
aws iam generate-credential-report ; sleep 5
aws iam get-credential-report --query Content --output text | base64 -d | cut -d, -f1,4,8,9 | column -s, -t     # user, password enabled, MFA active, key1 active
aws iam get-account-summary | head -20
aws iam list-users --query "Users[].UserName" ; aws iam get-account-password-policy
# CloudTrail (events appear within minutes): AssumeRole and AccessDenied events
aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=AssumeRole --max-results 5 \
    --query "Events[].[EventTime,Username,EventName]" --output table
aws cloudtrail lookup-events --lookup-attributes AttributeKey=Username,AttributeValue=dev-user --max-results 10 --query "Events[].[EventTime,EventName]" --output table
```

Optional hygiene extras: **IAM Access Analyzer** (`aws accessanalyzer create-analyzer --analyzer-name lab --type ACCOUNT`, then view findings), set an **account password policy** (`aws iam update-account-password-policy --minimum-password-length 14 --require-symbols --require-numbers --max-password-age 90 --password-reuse-prevention 5`).

📸 Screenshots: credential report (MFA column), CloudTrail AssumeRole event, simulator results.

## A.14 Cleanup (Practical 2) 🧹

```bash
# keys, login profiles, MFA, group membership, policies, users, roles, groups, bucket (in this order)
aws iam list-access-keys --user-name dev-user --query "AccessKeyMetadata[].AccessKeyId" --output text | xargs -n1 -I{} aws iam delete-access-key --user-name dev-user --access-key-id {}
aws iam delete-login-profile --user-name dev-user
aws iam deactivate-mfa-device --user-name dev-user --serial-number arn:aws:iam::$ACCOUNT_ID:mfa/dev-user-mfa
aws iam delete-virtual-mfa-device --serial-number arn:aws:iam::$ACCOUNT_ID:mfa/dev-user-mfa
for U in dev-user auditor-user; do for G in Developers Auditors AllUsers; do aws iam remove-user-from-group --user-name $U --group-name $G 2>/dev/null; done; done
aws iam delete-user --user-name dev-user ; aws iam delete-user --user-name auditor-user
aws iam detach-user-policy --user-name boundary-user --policy-arn arn:aws:iam::aws:policy/AdministratorAccess ; aws iam delete-user --user-name boundary-user
aws iam detach-role-policy --role-name S3ReportsReaderRole --policy-arn $(POL_ARN S3ReadReports) ; aws iam delete-role --role-name S3ReportsReaderRole
aws iam delete-group-policy --group-name Developers --policy-name AllowAssumeS3ReportsReader
aws iam detach-group-policy --group-name Developers --policy-arn $(POL_ARN S3ReadReports)
aws iam detach-group-policy --group-name Developers --policy-arn $(POL_ARN Ec2DevStartStop)
aws iam detach-group-policy --group-name Auditors   --policy-arn arn:aws:iam::aws:policy/SecurityAudit
aws iam detach-group-policy --group-name AllUsers   --policy-arn $(POL_ARN EnforceMFA)
for G in Developers Auditors AllUsers; do aws iam delete-group --group-name $G; done
for P in S3ReadReports Ec2DevStartStop EnforceMFA DevBoundary; do aws iam delete-policy --policy-arn $(POL_ARN $P); done
aws s3 rm s3://$BUCKET --recursive && aws s3 rb s3://$BUCKET
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN ; rm -f qr.png a.txt b.txt
```

## A.15 Troubleshooting (Practical 2) 🛠️

| Symptom | Cause | Fix |
|---|---|---|
| `AccessDenied` even after MFA | Using the long-term key, not the MFA session credentials | Run `get-session-token` with MFA and export the session variables |
| `explicit deny ... EnforceMFA` for everything | MFA not present on the credentials | Sign in with MFA / use session token |
| Can't list `reports/` | `ListBucket` resource must be the **bucket ARN** with the `s3:prefix` condition; `GetObject` needs `/reports/*` | Check the policy JSON |
| `MalformedPolicyDocument` | JSON syntax/placeholder left (`YOUR-LAB-BUCKET`, `ACCOUNT_ID`) | Run the `sed` substitutions; validate with `python3 -m json.tool` |
| `assume-role` AccessDenied | Missing MFA args, wrong principal in trust policy, no `sts:AssumeRole` permission for the user | Fix both sides (trust policy + identity policy) |
| `EntityAlreadyExists` | Re-running steps | Skip or delete the existing item |
| `NoSuchEntity` on cleanup | Order/typos | Follow the cleanup order; list items first |
| Console sign-in fails | Wrong account ID/alias URL, password reset required | Use the account sign-in URL; set new password |
| Simulator says "implicitDeny" for allowed action | Missing context (tags, MFA) | Add context entries/resource ARNs |

## A.16 Evidence checklist: Practical 2 📸

```
☐ Groups + attached policies   ☐ Custom policy JSONs (3) + explanation   ☐ Users + group membership   ☐ MFA device enabled
☐ MFA enforcement proof (denied before MFA, allowed after)   ☐ Allowed/denied S3 tests   ☐ Role trust policy + assume-role output (assumed-role ARN)
☐ Negative tests (no MFA, wrong user, expired)   ☐ Permission boundary demo   ☐ RBAC matrix filled   ☐ Credential report / CloudTrail events   ☐ Cleanup done
```

---

# 🅱️ PRACTICAL 7: DEVSECOPS IN A JENKINS PIPELINE

## B.1 Architecture

```
git push ─▶ Jenkins ─▶ Checkout ─▶ 1 gitleaks ─▶ 2 Bandit ─▶ 3 pip-audit (+SBOM) ─▶ 4 Checkov ─▶ 5 Hadolint ─▶ 6 docker build ─▶ 7 Trivy (+SBOM)
                         ─▶ 8 security summary report ─▶ 9 secure deploy (secret injected from Jenkins credentials; hardened container)
   ENFORCE_GATES=true: first failing gate stops the build (deploy never happens)     ENFORCE_GATES=false: run ALL scanners, build UNSTABLE, review reports
```

| Syllabus requirement | How satisfied |
|---|---|
| **Source code analysis** | **Bandit** (SAST) + **gitleaks** (secrets in code) + **Checkov** (IaC) + **Hadolint** (Dockerfile) |
| **Docker image vulnerability scanning** | **Trivy image** (vulnerabilities + secrets, with SBOM) |
| **Dependency scanning** | **pip-audit** (SCA, SBOM) |
| **Securely managing application secrets** | Jenkins **Credentials** + `withCredentials`, passed to Docker **by name**; no secrets in code/images/logs; Secrets Manager variant |
| **Security assessment reports** | Archived JSON/HTML/SARIF/XML reports + generated `SECURITY_SUMMARY.md` |

## B.2 Prerequisites

```
☐ Jenkins server from Unit III Practical 6 (EC2 t3.small/medium, Docker installed, jenkins user in docker group, port 8080 restricted)
☐ A GitHub repo (can reuse flask-cicd-demo or create devsecops-demo) and Jenkins pipeline job skills from Unit III
☐ Internet access from the Jenkins server (pip-audit and Trivy download vulnerability data)
☐ The bundle U5_lab_files.zip (copy to the server: scp -i lab-key.pem U5_lab_files.zip ubuntu@<IP>:~/)
```

## B.3 Step 1: install the scanners with checksum verification ⭐ (tested script)

```bash
ssh -i lab-key.pem ubuntu@<JENKINS_IP>
sudo apt install -y unzip python3-venv python3-pip curl
unzip U5_lab_files.zip && cd bundle
sudo INSTALL_DIR=/usr/local/bin ./install_security_tools.sh
```

What the script does (explain in your report): downloads **gitleaks, hadolint, trivy** at **pinned versions**, **verifies SHA-256 checksums** (`sha256sum -c`), installs them, and installs **bandit, pip-audit, checkov** into a virtualenv at `/opt/secvenv` (symlinked to `/usr/local/bin`). Expected end of output:

```
== installed versions ==
8.30.0
Haskell Dockerfile Linter 2.14.0
Version: 0.69.3
Bandit 1.9.x
```

Verify as the Jenkins user: `sudo -u jenkins bash -c 'gitleaks version; hadolint --version; trivy --version | head -1; bandit --version | head -1; pip-audit --version; checkov --version'`.

⚠️ **Why pinned and verified?** In March 2026 Trivy releases and GitHub Action tags were compromised (Part 2). The pinned Trivy version is one the official advisory lists as unaffected, but **always re-check the advisory and use the latest official release** before bumping versions.

## B.4 Step 2: understand the demo projects (and scan them by hand first) 🧪

```
demo/vuln/    app.py (SQL injection, command injection shell=True, yaml.load, requests verify=False, MD5, debug=True, 0.0.0.0, hard-coded fake AWS keys/password)
              requirements.txt (flask 0.12.2, requests 2.19.0, PyYAML 5.3, Jinja2 2.10) ; Dockerfile (python:3.8, ENV secret, ADD, root, EXPOSE 22, dev server)
demo/secure/  fixed app.py (parameterized SQL, input validation, safe_load, allow-list + timeout, salted hash, secrets from env), pinned patched dependencies, hardened Dockerfile
demo/terraform_insecure|secure   S3/SG/RDS samples for Checkov
```

Run each scanner manually (these are the **real outputs** observed on the bundle; exact numbers vary slightly with tool versions and vulnerability databases):

```bash
cd ~/bundle
gitleaks dir demo/vuln --redact --no-banner                                  # → WRN leaks found: 2          (exit 1)   | demo/secure → no leaks found (exit 0)
bandit -r demo/vuln/app.py -ll -ii                                           # → 11 issues total: High 4, Medium 4, Low 3 (before -ll filter) (exit 1) | demo/secure → no issues (exit 0)
pip-audit -r demo/vuln/requirements.txt --no-deps --disable-pip              # → ~34 vulnerabilities in 4 packages (exit 1) | demo/secure → "No known vulnerabilities found" (exit 0)
hadolint --failure-threshold error demo/vuln/Dockerfile                      # → findings incl. DL3006/DL3020/DL3002... (exit 1) | demo/secure → clean (exit 0)
checkov -d demo/terraform_insecure --framework terraform --quiet --compact   # → 12 passed / 20 failed | demo/terraform_secure → 29 passed / 7 failed
```

Sample `SECURITY_SUMMARY.md` generated by `security_summary.py` for the **vulnerable** reports (tested):

```
| Control               | Findings | Detail                                         | Result     |
|-----------------------|---------:|------------------------------------------------|------------|
| SAST (Bandit)         | 11       | High 4, Medium 4, Low 3                        | FAIL       |
| SCA (pip-audit)       | 34       | 4 vulnerable package(s)                        | FAIL       |
| Secrets (gitleaks)    | 2        | hard-coded credentials                         | FAIL       |
| Dockerfile (Hadolint) | 6        | error 1, warning 4, info/style 1               | FAIL       |
| IaC (Checkov)         | 20       | 20 failed of 32 checks                         | REVIEW     |
Overall gate result: FAIL
```

…and for the **secure** reports: SAST 0 PASS, SCA 0 PASS, Secrets 0 PASS, Dockerfile 0 PASS, IaC 7 failed of 36 checks (REVIEW: lower-severity best practices) → **Overall gate result: PASS**. The sample outputs are in `sample_reports/vuln` and `sample_reports/secure` in the bundle.

📸 Screenshots: each manual scan output (vuln failing, secure passing).

## B.5 Step 3: add the project to a GitHub repo

```bash
mkdir devsecops-demo && cd devsecops-demo && git init -b main
cp -r ../bundle/demo . ; cp ../bundle/Jenkinsfile.devsecops Jenkinsfile ; cp ../bundle/security_summary.py . ; cp ../bundle/pre-commit-config.yaml .pre-commit-config.yaml
printf 'reports/\nvenv/\n__pycache__/\n*.pyc\n.env\n' > .gitignore
git add . && git commit -m "feat: DevSecOps demo (vulnerable + secure) with Jenkins pipeline" && git remote add origin https://github.com/<you>/devsecops-demo.git && git push -u origin main
```

⚠️ The repo intentionally contains **fake** secrets. Make it a **private/throwaway** repo, and expect GitHub **secret scanning/push protection** to warn you: that is the control working. (If push protection blocks the push, that itself is good evidence; use the allow option only for these fake demo values in a private repo.)

## B.6 Step 4: create the Jenkins secret (secure secrets management) ⭐

```
Manage Jenkins → Credentials → (global or a folder) → Add Credentials
   Kind: Secret text     Secret: <a random lab value, e.g. generated with: openssl rand -base64 24>     ID: demo-db-password     Description: demo DB password
```

Explain in the report: the secret is stored **encrypted** in Jenkins; pipelines refer to it by **ID only**; `withCredentials` exposes it as an environment variable **only inside the block** and **masks** it in logs; the pipeline passes it to Docker **by name** (`-e DB_PASSWORD`) so the value never appears on the command line. (Production variant: fetch from **AWS Secrets Manager** at deploy time with the instance role:
`DB_PASSWORD=$(aws secretsmanager get-secret-value --secret-id prod/app/db --query SecretString --output text | python3 -c 'import sys,json;print(json.load(sys.stdin)["password"])')`.)

## B.7 Step 5: create the pipeline job

```
New Item → devsecops-pipeline → Pipeline
   Pipeline: "Pipeline script from SCM" → Git → repo URL → branch */main → Script Path: Jenkinsfile
   (optional) Build Triggers: GitHub hook trigger for GITScm polling (Unit III webhook steps)
Save → Build with Parameters (first run creates the parameters; run once, then the form appears)
```

## B.8 Step 6: the Jenkinsfile explained ⭐⭐⭐ (`Jenkinsfile.devsecops`)

| Part | Explanation |
|---|---|
| `def gate(name, cmd)` | Runs a scanner with `sh(returnStatus: true)`. **If it returns non-zero:** `ENFORCE_GATES=true` → `error(...)` fails the build; `false` → `unstable(...)` records findings but continues so you can see **all** results |
| `parameters` | `APP_DIR` (`demo/secure` or `demo/vuln`), `ENFORCE_GATES`, `DEPLOY` |
| **1 gitleaks** | Secrets in the folder; SARIF report; fail on any leak |
| **2 Bandit** | First writes HTML/JSON reports (never failing), then gates on **medium+ severity and confidence** (`-ll -ii`) |
| **3 pip-audit** | Generates a **CycloneDX SBOM**, then gates on known vulnerabilities; JSON report |
| **4 Checkov** | JUnit XML report (soft-fail, shown in Jenkins) + a hard gate on specific critical checks (public S3 ACL, encryption, open SSH-style checks) |
| **5 Hadolint** | Dockerfile lint; fails on errors; JSON report |
| **6 Build image** | `docker build` of the chosen app |
| **7 Trivy** | Image **SBOM** and JSON report, then gate: **HIGH/CRITICAL, fixable only** (`--ignore-unfixed --exit-code 1`), scanning vulnerabilities **and secrets** |
| **8 Summary** | `security_summary.py` creates `reports/SECURITY_SUMMARY.md` |
| **9 Secure deploy** | Runs only if `DEPLOY` is true **and the build is fully SUCCESS**; injects the secret with `withCredentials`; runs the container **read-only, cap-drop ALL, no-new-privileges, memory/CPU/PID limits**; health-check |
| `post` | Archives `reports/**`, publishes Checkov JUnit results, prunes images, prints a result message |

## B.9 Step 7: three runs that prove everything ⭐⭐⭐

### Run 1: vulnerable app, gates ENFORCED (expect FAILURE at stage 1)

`Build with Parameters`: `APP_DIR=demo/vuln`, `ENFORCE_GATES=true`, `DEPLOY=false`.

```
[Pipeline] stage (1. Secrets scan (gitleaks))
... WRN leaks found: 2
ERROR: gitleaks gate FAILED (exit code 1)
Finished: FAILURE      → later stages (build, scan, deploy) never run: nothing insecure is deployed
```

### Run 2: vulnerable app, gates NOT enforced (expect UNSTABLE, all reports produced)

`APP_DIR=demo/vuln`, `ENFORCE_GATES=false`.

```
gitleaks reported findings ... (unstable)     Bandit reported findings ... (unstable)     pip-audit reported findings ... (unstable)
Checkov ... (unstable)    Hadolint ... (unstable)    Trivy ... (unstable; needs the vulnerability DB download)
Finished: UNSTABLE      → archive contains reports/ with every scanner output + SECURITY_SUMMARY.md (Overall gate result: FAIL)
```

Open **Build → Artifacts**: `bandit.html`, `bandit.json`, `pip-audit.json`, `sbom-python.cdx.json`, `gitleaks.sarif`, `results_junitxml.xml`, `hadolint.json`, `trivy-image.json`, `sbom-image.cdx.json`, `SECURITY_SUMMARY.md`. **Test Result** shows the Checkov checks (pass/fail list).

### Run 3: secure app, gates enforced, deploy (expect SUCCESS)

`APP_DIR=demo/secure`, `ENFORCE_GATES=true`, `DEPLOY=true`.

```
All gates passed (exit 0)  → docker build → Trivy gate passes (python:3.12-slim + patched dependencies; if Trivy reports a fixable HIGH/CRITICAL in the base image,
rebuild with a newer base image tag/digest, that is the control working) → SECURITY_SUMMARY.md: Overall gate result: PASS
→ Secure deploy: container devsecops-demo started → curl /health → {"status":"ok"} → Finished: SUCCESS
```

## B.10 Step 8: verify the secret handling and container hardening ✅

```bash
# 1. the secret is masked in the console log (shows ****), and not in the image:
docker history --no-trunc devsecops-demo:<build> | grep -i -E "password|secret" || echo "no secrets in image layers"
docker inspect devsecops-demo --format '{{json .Config.Env}}' | tr ',' '\n' | grep -v DB_PASSWORD | head     # check env contents
# 2. container hardening flags took effect:
docker inspect devsecops-demo --format 'ReadOnly={{.HostConfig.ReadonlyRootfs}} CapDrop={{.HostConfig.CapDrop}} Privileged={{.HostConfig.Privileged}} SecOpt={{.HostConfig.SecurityOpt}} Mem={{.HostConfig.Memory}}'
# expected: ReadOnly=true CapDrop=[ALL] Privileged=false SecOpt=[no-new-privileges:true] Mem=268435456
docker exec devsecops-demo id                    # uid=10001(appuser) → non-root
curl -s localhost:5000/health                    # {"status":"ok"}
curl -s "localhost:5000/fetch?url=http://169.254.169.254/latest/meta-data/"    # → 400 URL not allowed (SSRF protection in the secure app)
```

Reflection for the report: the value of `DB_PASSWORD` **is** visible to anyone who can `docker inspect`/`exec` on the host (environment variables are not perfect). Better options: mount secrets as files, use a secrets manager with the instance role, or Vault dynamic credentials (Part 6).

## B.11 Step 9: the security assessment report ✍️

Use `SECURITY_SUMMARY.md` + the archived reports to write a one-page assessment:

```
1. SCOPE: application, repo/commit, pipeline build number, date, tools and versions
2. RESULT TABLE (from SECURITY_SUMMARY.md): control, findings, severity detail, gate result (vulnerable vs secure)
3. KEY FINDINGS (top 5) with evidence and fix:  SQL injection (Bandit B608 → parameterized queries) · command injection (B602 → no shell/validation)
   · hard-coded secrets (gitleaks → secrets manager + rotate) · vulnerable dependencies (pip-audit → upgrade to fixed versions) ·
   root container + old base image (Hadolint/Trivy → non-root, slim pinned base) · public S3/open SSH/unencrypted RDS (Checkov → fix IaC)
4. REMEDIATION: before/after table showing the secure version passes the same gates
5. RESIDUAL RISK AND ACCEPTED ITEMS: e.g., lower-severity Checkov best-practice checks, secrets via env var → move to Secrets Manager/Vault, DAST not yet run
6. RECOMMENDATIONS: pin by digest, sign images (cosign), add DAST (ZAP) in staging, enable GitHub push protection, schedule image rescans, security training
```

## B.12 Optional bonus extensions ⭐

| Extension | How |
|---|---|
| **SonarQube** quality gate | Run SonarQube in Docker; add `sonar-scanner` + `waitForQualityGate abortPipeline: true` (Unit III Part 6) |
| **DAST with OWASP ZAP** | After deploy to a staging container: `docker run --rm -v $PWD/reports:/zap/wrk:rw -t ghcr.io/zaproxy/zaproxy:stable zap-baseline.py -t http://<host>:5000 -r zap.html` (only against systems you own) |
| **Sign the image (cosign)** | `cosign sign --yes <registry>/<image>@sha256:<digest>` + verify before deploy (Part 2 §12) |
| **Pre-commit hooks** | `pre-commit install` with the bundle's config: secrets/SAST/Dockerfile checks before every commit |
| **GitHub Actions equivalent** | Same scanners with SHA-pinned actions, `permissions: contents: read`, SARIF upload to Code Scanning |
| **Publish HTML reports** | HTML Publisher plugin for `bandit.html`; Warnings NG plugin for SARIF trends |
| **Trivy DB caching/mirror** | `--cache-dir` on a persistent path; mirror DB if rate-limited |
| **Dependabot/Renovate** | Automatic dependency-update PRs with CI gates |
| **Fail on KEV/EPSS** | Use OSV/VEX tooling to prioritize actively exploited CVEs |

## B.13 Troubleshooting (Practical 7) 🛠️

| Symptom | Cause | Fix |
|---|---|---|
| `gitleaks: command not found` in the pipeline | Not installed/on PATH for the `jenkins` user | Run the installer; `sudo -u jenkins which gitleaks`; restart Jenkins |
| Installer: checksum mismatch / `sha256sum: ... FAILED` | Wrong version/partial download/tampered file | Do **not** install; re-download; check the version and the vendor advisory |
| `bandit`/`pip-audit`/`checkov` not found | venv symlinks missing (installer ran without sudo) | Re-run installer with `sudo`; or `pip install` into a venv and add to PATH |
| `pip-audit` errors "Could not resolve" / network | No internet/proxy; unpinned requirements with `--no-deps` | Allow outbound; use fully pinned requirements |
| `trivy` DB download fails / rate limit | No internet or registry limit | Retry later, use `--cache-dir`, mirror DB (`--db-repository`), check proxy |
| `docker: permission denied` | `jenkins` not in docker group / not restarted | `usermod -aG docker jenkins && systemctl restart jenkins` |
| Stage fails but no reports | The command failed before writing output | Check the console log; run the same command manually as `jenkins` |
| Everything passes for `demo/vuln` | Gates not wired / `|| true` copied into the gate command | Use the provided `gate()` calls; check `ENFORCE_GATES` |
| `Scripts not permitted to use method...` | Script Security sandbox blocking Groovy | Use the provided functions (plain `sh`, `error`, `unstable`); avoid unapproved methods |
| `unstable` step not found | Very old Jenkins/pipeline plugin | Update plugins |
| GitHub rejects push (secret detected) | Push protection catches the fake demo keys | Use a private throwaway repo and allow the fake values, or keep secrets-scan demo local |
| Deploy stage skipped | `DEPLOY=false` or build not SUCCESS (UNSTABLE) | Use `demo/secure`, `ENFORCE_GATES=true`, `DEPLOY=true` |
| Credentials ID not found | Wrong ID/scope | Use `demo-db-password` exactly; check folder scope |
| Container exits immediately | Read-only FS or missing env | Check `docker logs`; the secure app needs `/tmp` tmpfs (provided) |
| Trivy finds HIGH/CRITICAL in secure image | Base image updates since build | Rebuild with the latest `python:3.12-slim` (or digest); this is expected maintenance |

## B.14 Evidence checklist: Practical 7 📸

```
☐ Tools installed with verified checksums (installer output)    ☐ Manual scans: vulnerable vs secure (all five tools)
☐ Jenkins credential (ID only; value hidden)                    ☐ Jenkinsfile with the gate() helper and stages
☐ Run 1: FAILED at gate (nothing deployed)                      ☐ Run 2: UNSTABLE with all reports archived (artifact list)
☐ SECURITY_SUMMARY.md (vuln: FAIL, secure: PASS)                ☐ Run 3: SUCCESS + deployed container health check
☐ Secret masked in log; docker history clean; hardening flags   ☐ Security assessment one-pager (findings, fixes, residual risk)
☐ Cleanup done
```

## B.15 Cleanup (Practical 7) 🧹

```bash
docker rm -f devsecops-demo ; docker image prune -af
rm -rf ~/bundle ~/devsecops-demo ; sudo rm -rf /opt/secvenv    # optional
# Jenkins: delete the 'demo-db-password' credential and the job if no longer needed ; GitHub: delete the throwaway repo/tokens
# AWS: terminate the Jenkins EC2 instance (or stop it), release Elastic IP, delete security groups/key pair if unused
```

---

# 📝 REPORT TEMPLATES

```
PRACTICAL 2 REPORT: Aim (syllabus line) · Requirements · Theory (IAM entities, policy anatomy, evaluation logic, least privilege, MFA, STS/roles, RBAC)
   Procedure (steps A.2-A.13 with commands) · Policies (JSON + explanation) · Outputs (allowed/denied, MFA enforcement, role assumption, boundary, simulator)
   RBAC matrix (expected vs actual) · Result · Precautions (no root usage, cleanup, no keys left) · Viva

PRACTICAL 7 REPORT: Aim · Requirements · Theory (DevSecOps, shift-left, SAST/SCA/secrets/IaC/container scanning, SBOM, secrets management, quality gates)
   Architecture diagram · Procedure (B.3-B.10) · Jenkinsfile with explanation · Run results table (Run 1/2/3) · Security summary + reports
   Assessment (findings → fixes → residual risk) · Secret-handling evidence · Result · Precautions (fake secrets, private repo, pinned verified tools, cleanup) · Viva
```

---

# 🎯 PRACTICAL VIVA QUESTIONS

**Q1. Why create groups instead of attaching policies to users?** Groups implement RBAC: permissions follow job function, so onboarding/offboarding is just changing membership.

**Q2. Explain your S3 policy: why two statements?** `ListBucket` applies to the bucket ARN (restricted by `s3:prefix`) while `GetObject` applies to object ARNs (`/reports/*`).

**Q3. How does the EnforceMFA policy work?** An explicit Deny with `NotAction` for MFA/password management and a `BoolIfExists aws:MultiFactorAuthPresent=false` condition, so everything else is denied until MFA is used.

**Q4. What is the difference between a user's long-term key and a session from `get-session-token`?** Long-term keys have no MFA context; the session credentials are temporary and carry `MultiFactorAuthPresent=true`.

**Q5. What are the two policies on a role?** A trust policy (who may assume) and a permissions policy (what it can do); the user also needs `sts:AssumeRole` permission.

**Q6. What happens if you try to assume the role without MFA?** AccessDenied because the trust policy requires `aws:MultiFactorAuthPresent`.

**Q7. What does a permission boundary do?** It caps the maximum permissions: effective permissions are the intersection of the identity policy and the boundary.

**Q8. How did you verify RBAC?** By testing actions as each user/role, using the Policy Simulator, and checking CloudTrail/credential reports.

**Q9. Which tools performed SAST, SCA, secrets scanning, IaC and image scanning in your pipeline?** Bandit, pip-audit, gitleaks, Checkov (+Hadolint for Dockerfile), and Trivy.

**Q10. How does the pipeline stop insecure code from being deployed?** Each scanner returns a non-zero exit code on violations; the `gate()` helper fails the stage and later stages (including deploy) don't run.

**Q11. What is the purpose of `ENFORCE_GATES=false`?** To run every scanner and collect all findings in one UNSTABLE run for reporting/triage without blocking.

**Q12. How are application secrets handled securely in the pipeline?** Stored in Jenkins credentials, injected only inside `withCredentials`, masked in logs, passed to Docker by name, never in code/images; production uses a secrets manager or Vault.

**Q13. What is an SBOM and where did your pipeline create one?** A component inventory; pip-audit created a CycloneDX SBOM for Python dependencies and Trivy created one for the image.

**Q14. Why pin and verify the scanner binaries?** Tools are part of the supply chain (the 2026 Trivy compromise); checksums and pinned versions prevent silent substitution.

**Q15. How would you extend this pipeline?** Add DAST (ZAP) on staging, image signing/verification (cosign), policy-as-code admission in Kubernetes, scheduled rescans and GitHub secret push protection.

---

# ✅ QUICK CHECKLISTS

**Practical 2:** bucket + prefixes → 3 custom policies → groups + attachments → users + membership → MFA → prove deny-before/allow-after MFA → allowed/denied tests → role with MFA trust policy + assume-role (+ negative tests) → permission boundary → simulator RBAC matrix → credential report + CloudTrail → cleanup.

**Practical 7:** install scanners (checksums) → run each scanner on vuln vs secure → Jenkins credential `demo-db-password` → pipeline job + Jenkinsfile → Run 1 (enforced, fails) → Run 2 (report-only, UNSTABLE, reports) → Run 3 (secure, deploy, SUCCESS) → verify masking/hardening → security assessment one-pager → cleanup.

---

## 🫡 PART 8 STATUS

Both Unit V practicals are fully scripted: IAM groups, custom policies, MFA enforcement, role assumption and RBAC verification; and a Jenkins DevSecOps pipeline with secrets scanning, SAST, SCA, IaC, Dockerfile and image scanning, SBOMs, secure secret injection and generated assessment reports (tools and gates tested on the bundle).

**STOP here.** Last file:

> **🏆 GRAND CONSOLIDATION: Unit V full revision, tables, cheat sheets, 30 viva Qs, traps, master sheet**
