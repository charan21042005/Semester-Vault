# 🏆 UNIT V — GRAND CONSOLIDATION

## DevSecOps and Cloud Security — From Scratch → End-to-End

> **Covered in this document:** the whole unit in one sentence → the complete story → part-by-part revision (Parts 1-8) → master comparison tables (DevOps vs DevSecOps, SAST/DAST/SCA, identity-based vs resource-based vs trust policies, IAM user/group/role, SG vs NACL, VM vs container isolation, secret stores, symmetric vs asymmetric, encryption vs hashing vs encoding, RBAC vs ABAC, PSS profiles, Kyverno vs Gatekeeper, Secrets Manager vs Parameter Store vs Vault) → cheat sheets (scanner commands, IAM policy skeleton, hardened `docker run`, Kubernetes securityContext, KMS/Secrets CLI) → decision tables → common errors table → master security checklist → lab ideas → 3 real-world scenarios → 30 best viva questions with answers → common traps → what to write (and not write) in an exam → master sheet → memory maps → how Unit V connects to Units I-IV and VI.

---

# 🚀 THE ENTIRE UNIT V IN ONE SENTENCE

> **DevSecOps builds security into every stage of delivery (shift left, automate, share responsibility): secure the CI/CD pipeline and its artifacts with scanning gates, least-privilege credentials, signing and SBOMs; control cloud access with IAM (least privilege, MFA, roles, RBAC); harden containers and Kubernetes (non-root, read-only, dropped capabilities, RBAC, Pod Security, NetworkPolicy, admission policy); protect secrets and keys with managers, KMS envelope encryption, rotation and secretless workload identity; and keep up with emerging trends such as supply-chain provenance, zero trust, passkeys, AI security and post-quantum cryptography.**

---

# 1️⃣ THE COMPLETE UNIT V STORY

```
WHY             Fast delivery without security = fast breaches ; CIA triad, risk, STRIDE, OWASP Top 10:2025 ; shift left + shift right            [Part 1]
PIPELINE        Pipelines hold secrets + deploy rights ; OWASP CI/CD Top 10 ; gates: gitleaks, SAST, SCA/SBOM, IaC, image scan, DAST, sign       [Part 2]
CLOUD + IAM     Shared responsibility ; users/groups/roles/policies ; evaluation (explicit deny wins) ; least privilege, MFA, STS, boundaries, SCPs   [Part 3]
CONTAINERS      Shared kernel ; hardened image + registry + runtime flags ; scanning ; Falco ; never --privileged / docker.sock                 [Part 4]
KUBERNETES      4Cs ; RBAC ; ServiceAccounts ; Pod Security ; securityContext ; NetworkPolicy ; Secrets ; admission policy ; control plane ; EKS     [Part 5]
SECRETS + KEYS  Lifecycle ; crypto basics ; KMS envelope encryption ; Secrets Manager / Vault ; OIDC ; External Secrets ; certificates ; leak response [Part 6]
TRENDS          SBOM/SLSA/Sigstore ; pipeline hardening ; zero trust ; passkeys ; policy as code ; CNAPP ; eBPF ; AI security ; post-quantum ; regulation [Part 7]
PROVE IT        P2: IAM groups/policies/MFA/role assumption/RBAC ; P7: Jenkins DevSecOps pipeline with gates, secrets handling and reports           [Part 8]
```

---

# 2️⃣ PART-BY-PART REVISION

## Part 1: DevSecOps from scratch
```
CIA (Confidentiality, Integrity, Availability) + AuthN/AuthZ/Accountability ; risk = threat × vulnerability × impact ; attack surface ; defense in depth
DevSecOps = security in EVERY phase, automated, shared ; shift left (+ right) ; security as code ; least privilege ; zero trust ; compliance as code
Secure SDLC: requirements → design (STRIDE) → code (hooks, SAST) → build (SCA, secrets, SBOM) → test (DAST) → release (scan, sign) → deploy (policy) → operate (runtime)
STRIDE: Spoofing, Tampering, Repudiation, Information disclosure, DoS, Elevation of privilege
OWASP Top 10:2025: Broken Access Control, Misconfiguration, Supply Chain Failures, Crypto Failures, Injection, Insecure Design, Auth Failures, Integrity Failures, Logging/Alerting Failures, Exceptional Conditions
Testing: SAST, SCA, secrets, IaC, container scan, DAST, IAST, fuzzing, pen-test ; vuln mgmt: CVE/CWE/CVSS/EPSS/KEV/VEX ; incidents: SolarWinds, Codecov, Log4Shell, Capital One, Uber, CircleCI, xz, tj-actions, Trivy 2026
```

## Part 2: Securing CI/CD pipelines
```
Pipeline = crown jewel ; OWASP CI/CD Top 10 (flow control, IAM, dependency abuse, poisoned pipeline execution, PBAC, credentials, insecure config, 3rd-party services, artifact integrity, logging)
Blueprint: pre-commit → gitleaks → Bandit/Semgrep → pip-audit + SBOM → Checkov + Hadolint → build → Trivy → ZAP → cosign sign → policy → deploy → Falco
Gates = non-zero exit code ; block secrets, fixable High/Critical, critical IaC, unsigned ; tested: vulnerable demo fails, secure demo passes
Integrity: checksums, pin by SHA/digest, cosign (Fulcio/Rekor), SLSA provenance, SBOM (CycloneDX/SPDX)
Jenkins: SSO+MFA, RBAC, 0 controller executors, ephemeral agents, HTTPS, plugin patching, credentials store, script security ; GitHub: branch protection, SHA-pinned actions, least-privilege token, OIDC
```

## Part 3: Cloud security and IAM
```
Shared responsibility (IaaS/PaaS/SaaS/serverless) ; layers: identity, network, data, workload, detection, governance
IAM: root (MFA, no keys), users, groups (RBAC), roles (STS temporary creds), policies, boundaries, SCPs, Identity Center ; policy = Version, Statement{Effect, Action, Resource, Condition, Principal}
Evaluation: default deny → explicit deny wins → need allow ; SCP/boundary/session must also allow ; types: identity, resource, trust, boundary, SCP
Least privilege: scoped actions/ARNs/conditions, ABAC tags, Access Analyzer ; MFA enforcement policy ; role = trust policy + permission policy
Network: SG (stateful) vs NACL (stateless), private subnets, SSM, WAF, Shield, endpoints ; data: KMS, TLS, S3 Block Public Access ; detect: CloudTrail, Config, GuardDuty, Security Hub, Inspector, Macie ; IMDSv2 (Capital One)
Azure: Entra ID, Azure RBAC, Managed Identity, Conditional Access, PIM, Key Vault, Defender
```

## Part 4: Container security
```
Container = process sharing host kernel ; isolation: namespaces, cgroups, capabilities, seccomp, AppArmor/SELinux, read-only FS, rootless
Image: minimal pinned base, multi-stage, non-root USER, COPY not ADD, no secrets, HEALTHCHECK, Hadolint ; scan: Trivy/Grype/Scout (CI + registry + rescans) ; sign
Registry: private, RBAC, immutable tags, scan-on-push ; Runtime: --user, --read-only, --cap-drop ALL, no-new-privileges, limits ; NEVER --privileged, docker.sock, host namespaces
Host: patch runc/containerd, rootless/userns-remap, API mTLS, CIS Docker Benchmark ; detect: Falco ; sandbox: gVisor/Kata
```

## Part 5: Kubernetes security
```
4Cs (Code, Container, Cluster, Cloud) ; OWASP K8s Top 10 ; authN: OIDC, bound SA tokens, anonymous off ; authZ: RBAC (Role/ClusterRole + bindings) ; kubectl auth can-i
ServiceAccounts: dedicated, automount off, workload identity (IRSA/Pod Identity) ; Pod Security Standards (privileged/baseline/restricted) via PSA labels (enforce/audit/warn) ; PSP removed 1.25
securityContext: runAsNonRoot, allowPrivilegeEscalation false, readOnlyRootFilesystem, drop ALL, seccomp RuntimeDefault, limits
NetworkPolicy: default deny + allow ; Secrets: base64 ≠ encryption → etcd KMS, RBAC, External Secrets/CSI ; admission: VAP (CEL), Kyverno, Gatekeeper ; signed images
Control plane: API private, audit logs, etcd mTLS/encrypted/backups, kubelet hardened ; ingress-nginx retired (Mar 2026), IngressNightmare ; tools: kube-bench, Kubescape, Trivy, Checkov, Falco
```

## Part 6: Secrets and key management
```
Secrets lifecycle: generate → store → distribute → use → rotate → revoke → destroy (+ audit) ; never in code/images/logs ; prefer identity over secrets
Crypto: AES-256-GCM, RSA≥3072/ECC/Ed25519, SHA-256, HMAC, signatures ; encryption ≠ hashing ≠ encoding ; passwords: Argon2id/bcrypt + salt ; TLS 1.2/1.3 ; PQC (ML-KEM, ML-DSA)
Envelope encryption: KMS master key wraps per-object data key ; KMS: key types, key policy + IAM, encryption context, rotation, deletion wait
Secrets Manager (rotation) vs Parameter Store vs Vault (dynamic secrets, transit, seal/unseal, leases) vs Key Vault ; CI/CD: withCredentials, OIDC trust (aud + sub) ; K8s: ESO/CSI/Sealed Secrets/SOPS
Certificates: ACM, Let's Encrypt, cert-manager, shrinking lifetimes → automate ; leak response: revoke → investigate → contain → rotate → learn
```

## Part 7: Emerging trends
```
Supply chain (SBOM/VEX/SLSA/Sigstore/trusted publishing/reproducible builds) · pipeline + tool hardening · zero trust + SPIFFE · passkeys/ITDR/CIEM · policy as code · CNAPP/CSPM/ASPM
· eBPF runtime security · risk-based prioritization (KEV/EPSS/reachability/CTEM) · AI-assisted dev risks · LLM security (OWASP LLM Top 10, excessive agency) · AI for defense
· post-quantum + crypto-agility · confidential computing · secure by design + regulation (CRA, NIS2, SSDF, PCI 4.0, DPDP) · platform engineering paved roads + security chaos
```

## Part 8: Practicals 2 and 7
```
P2: bucket → 3 custom policies (S3 prefix read, EC2 tag-based, EnforceMFA) → groups (Developers, Auditors, AllUsers) → users → MFA → deny-before/allow-after MFA
    → allowed/denied tests → role with MFA trust policy + assume-role (+ negative tests) → permission boundary → Policy Simulator RBAC matrix → credential report/CloudTrail → cleanup
P7: install scanners with checksums → manual scans (vuln fails, secure passes) → Jenkins secret credential → pipeline with gate() + ENFORCE_GATES → Run 1 fail / Run 2 unstable+reports / Run 3 secure deploy
    → secret masking + container hardening verified → SECURITY_SUMMARY.md → assessment report
```

---

# 3️⃣ MASTER COMPARISON TABLES

## 3.1 DevOps vs DevSecOps

| | DevOps | DevSecOps |
|---|---|---|
| Focus | Speed of delivery | Speed **and** security |
| Security timing | Late/ignored | Continuous, from first commit |
| Ownership | Dev + Ops | Everyone (shared) |
| Feedback | None/late | Minutes, in PR/pipeline |
| Tools | CI/CD, IaC | + SAST/SCA/secrets/IaC/image scans, policy, signing |

## 3.2 Security testing types

| | SAST | SCA | Secrets scan | IaC scan | Image scan | DAST |
|---|---|---|---|---|---|---|
| Checks | Your source | Dependencies | Credentials in code/history | Terraform/K8s/Dockerfile | OS + libs in images | Running app |
| View | White-box | Inventory | Pattern/entropy | Config | Packages | Black-box |
| When | Commit/PR | Build | Pre-commit + CI | PR | After build | Staging |
| Example | Bandit | pip-audit | gitleaks | Checkov/Hadolint | Trivy | OWASP ZAP |

## 3.3 IAM entities and policy types

| Entity | Credentials | Use |
|---|---|---|
| User | Long-term (password/keys) | Humans/legacy apps |
| Group | None | Attach permissions (RBAC) |
| Role | **Temporary** (STS) | Services, cross-account, federation, elevation |

| Policy | Attached to | Answers |
|---|---|---|
| Identity-based | User/group/role | What can this identity do? |
| Resource-based | Resource | Who can access this resource? |
| Trust policy | Role | Who can assume this role? |
| Permission boundary | User/role | Maximum permissions |
| SCP | Org/OU/account | Guardrail for accounts |

## 3.4 Network controls and isolation

| | Security Group | NACL |
|---|---|---|
| Level / state | Instance, **stateful** | Subnet, **stateless** |
| Rules | Allow only | Allow + deny |

| | VM | Container |
|---|---|---|
| Kernel | Own guest kernel | **Shared host kernel** |
| Isolation | Strong (hypervisor) | Weaker (namespaces/cgroups) |
| Hardening focus | OS patching, network | Image, runtime flags, host, daemon |

## 3.5 Cryptography

| | Symmetric | Asymmetric |
|---|---|---|
| Keys | One shared | Public/private pair |
| Speed/use | Fast, bulk data (AES-GCM) | Slow; key exchange, signatures, certs (RSA/ECC) |

| | Encryption | Hashing | Encoding |
|---|---|---|---|
| Reversible | Yes (key) | **No** | Yes (no key) |
| Purpose | Confidentiality | Integrity/passwords | Format (Base64) |

## 3.6 RBAC vs ABAC

| | RBAC | ABAC |
|---|---|---|
| Based on | Role/group membership | Attributes/tags/conditions |
| Pros | Simple, auditable | Scales, fine-grained |
| Example | Group `Developers` | `ResourceTag/Environment = dev` |

## 3.7 Kubernetes

| Pod Security profile | Meaning |
|---|---|
| Privileged | Unrestricted |
| Baseline | Blocks known privilege escalations |
| **Restricted** | Hardening best practice (non-root, drop ALL, seccomp) |

| | Kyverno | OPA Gatekeeper | ValidatingAdmissionPolicy |
|---|---|---|---|
| Language | Kubernetes YAML | Rego | CEL (built in) |
| Strength | Validate/mutate/generate/verify images | Powerful, shared with OPA | No webhook needed |

## 3.8 Secret stores

| | Secrets Manager | Parameter Store | Vault/OpenBao | Azure Key Vault | K8s Secret |
|---|---|---|---|---|---|
| Rotation | **Built-in** | Manual | Dynamic secrets | Policies | Manual |
| Encryption | KMS | KMS (SecureString) | Built-in sealed | HSM/software | Base64 (encrypt etcd!) |
| Best for | AWS rotating secrets | AWS config | Multi-cloud/dynamic/PKI | Azure | In-cluster config |

## 3.9 Cloud detection services

| Service | Question it answers |
|---|---|
| CloudTrail | Who did what, when? |
| Config | What changed/is it compliant? |
| GuardDuty | Is something malicious happening? |
| Security Hub | Where are all findings/standards? |
| Inspector | Which workloads have vulnerabilities? |
| Macie | Where is sensitive data? |

---

# 4️⃣ CHEAT SHEETS ⌨️

## 4.1 Pipeline scanners (all tested on the bundle)

```bash
gitleaks dir . --redact --no-banner                              # secrets (exit 1 if found) ; gitleaks git . for full history
bandit -r app.py -ll -ii                                          # SAST gate (medium+ severity & confidence)
pip-audit -r requirements.txt --no-deps --disable-pip            # SCA ; add -f cyclonedx-json -o sbom.json for an SBOM
checkov -d terraform --framework terraform --check CKV_AWS_24,CKV_AWS_16,CKV_AWS_17 --compact --quiet     # IaC gate
hadolint --failure-threshold error Dockerfile                    # Dockerfile gate
trivy image --scanners vuln,secret --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 IMAGE:TAG       # image gate
trivy image --format cyclonedx --output sbom-image.cdx.json IMAGE:TAG                                       # image SBOM
cosign sign --yes REGISTRY/IMAGE@sha256:DIGEST ; cosign verify REGISTRY/IMAGE@sha256:DIGEST --certificate-identity-regexp ... --certificate-oidc-issuer ...
```

## 4.2 IAM policy skeleton

```json
{ "Version": "2012-10-17",
  "Statement": [ { "Sid": "Name", "Effect": "Allow", "Action": ["s3:GetObject"],
                   "Resource": "arn:aws:s3:::BUCKET/prefix/*",
                   "Condition": { "Bool": { "aws:MultiFactorAuthPresent": "true" } } } ] }
```

## 4.2b IAM CLI essentials

```bash
aws sts get-caller-identity
aws iam create-policy --policy-name X --policy-document file://p.json
aws iam create-group --group-name G ; aws iam attach-group-policy --group-name G --policy-arn ARN
aws iam create-user --user-name U ; aws iam add-user-to-group --user-name U --group-name G
aws iam create-role --role-name R --assume-role-policy-document file://trust.json
aws sts assume-role --role-arn ARN --role-session-name s --serial-number MFA_ARN --token-code 123456
aws sts get-session-token --serial-number MFA_ARN --token-code 123456
aws iam simulate-principal-policy --policy-source-arn ARN --action-names s3:GetObject --resource-arns ARN
aws iam generate-credential-report ; aws iam get-credential-report
```

## 4.3 Hardened container run

```bash
docker run -d --user 10001:10001 --read-only --tmpfs /tmp --cap-drop ALL --security-opt no-new-privileges:true \
  --memory 256m --cpus 0.5 --pids-limit 100 -p 127.0.0.1:5000:5000 -e DB_PASSWORD IMAGE:TAG
```

## 4.4 Kubernetes securityContext + commands

```yaml
securityContext: { runAsNonRoot: true, runAsUser: 10001, seccompProfile: { type: RuntimeDefault } }     # pod
containers: [ { securityContext: { allowPrivilegeEscalation: false, readOnlyRootFilesystem: true, capabilities: { drop: ["ALL"] } } } ]
```
```bash
kubectl auth can-i list pods -n NS --as=USER ; kubectl label ns NS pod-security.kubernetes.io/enforce=restricted
kubeconform -strict -summary k8s/*.yaml ; checkov -f k8s/app.yaml --framework kubernetes ; kube-bench run ; kubescape scan k8s/
```

## 4.5 KMS / Secrets / Vault

```bash
aws kms create-key ; aws kms enable-key-rotation --key-id K ; aws kms generate-data-key --key-id K --key-spec AES_256
aws secretsmanager create-secret --name N --secret-string file://s.json ; aws secretsmanager get-secret-value --secret-id N
aws secretsmanager rotate-secret --secret-id N --rotation-lambda-arn ARN --rotation-rules AutomaticallyAfterDays=30
vault kv put secret/app k=v ; vault read database/creds/app ; vault write transit/encrypt/key plaintext=$(base64 <<< data)
```

---

# 5️⃣ DECISION TABLES 🎯

## 5.1 Which scanner for which risk?

| Risk | Tool/type |
|---|---|
| Hard-coded credentials | gitleaks / push protection |
| Insecure code patterns | SAST (Bandit, Semgrep, CodeQL, SonarQube) |
| Vulnerable libraries | SCA (pip-audit, Dependency-Check, Snyk) + SBOM |
| Cloud/K8s/Dockerfile misconfig | Checkov, Trivy config, Hadolint, kubeconform |
| Vulnerable image packages | Trivy/Grype/Inspector |
| Runtime web flaws | DAST (ZAP) |
| Tampered artifacts | cosign signing + verification, SLSA provenance |
| Live attacks | Falco, GuardDuty |

## 5.2 Which AWS identity mechanism?

| Need | Use |
|---|---|
| Humans (workforce) | IAM Identity Center/SSO + MFA (not IAM users) |
| EC2/Lambda/ECS access to AWS | Instance/execution/task **role** |
| Pods in EKS | IRSA / Pod Identity |
| CI/CD (GitHub/GitLab) | OIDC federation to a role |
| Cross-account access | Role with trust policy (+ ExternalId for third parties) |
| Limit what admins can delegate | Permission boundary |
| Org-wide guardrail | SCP |

## 5.3 Where to store which secret?

| Secret | Store |
|---|---|
| DB credentials needing rotation (AWS) | Secrets Manager (managed master password for RDS) |
| App config / non-rotating values | Parameter Store |
| Dynamic per-request creds, PKI, encryption-as-a-service, multi-cloud | Vault/OpenBao |
| CI/CD tokens | Platform secret store + OIDC where possible |
| TLS certificates | ACM / cert-manager / Let's Encrypt (automated) |
| Encryption keys | KMS/HSM (never in code) |

## 5.4 Which Kubernetes control for which threat?

| Threat | Control |
|---|---|
| Privileged/root pods | Pod Security `restricted` + securityContext |
| Lateral movement | NetworkPolicy default-deny, mesh mTLS |
| Stolen SA token | automount off, minimal RBAC, bound tokens |
| Secret exposure | etcd KMS encryption, External Secrets/CSI, RBAC |
| Untrusted images | Signature verification (Kyverno), approved registries, digests |
| Misconfig drift | Admission policies, Kubescape/kube-bench, GitOps |
| Runtime compromise | Falco/Tetragon, quarantine policy |

---

# 6️⃣ COMMON ERRORS TABLE 🛠️

| Symptom | Cause | Fix |
|---|---|---|
| Scanner not found in Jenkins | Not on `jenkins` user PATH | Install system-wide; restart Jenkins |
| Pipeline passes despite findings | `|| true` on the gate / `ENFORCE_GATES=false` | Use real gate (non-zero exit) |
| Secret leaked after being "deleted" | Still in Git history | Revoke/rotate; clean history optionally |
| IAM `AccessDenied` after MFA setup | Using long-term keys, not MFA session | `get-session-token` with MFA |
| `MalformedPolicyDocument` | JSON error / leftover placeholder | Validate JSON, substitute variables |
| S3 policy "works for none" | ListBucket on object ARN / GetObject on bucket ARN | Bucket ARN for List, `/*` for Get |
| `assume-role` denied | Trust policy missing principal/MFA, no `sts:AssumeRole` permission | Fix both sides |
| Container escapes/over-privileged | `--privileged`, docker.sock mount | Remove; drop caps; non-root |
| Image full of CVEs | Old/full base image | Slim/distroless pinned base, rebuild regularly |
| K8s pod rejected by PSA | Violates restricted profile | Add securityContext, non-root, drop ALL |
| Pods can all talk | No NetworkPolicy/CNI not enforcing | Default-deny + enforcing CNI |
| Secret "encrypted" but readable | Base64 only | `base64 -d`; enable etcd KMS encryption |
| Trivy DB download fails | No internet/rate limit | Cache/mirror, retry |
| Certificate expired | Manual renewal | ACME/ACM/cert-manager + expiry alerts |

---

# 7️⃣ MASTER SECURITY CHECKLIST ✅

```
CODE/PIPELINE: ☐ pre-commit secrets/SAST  ☐ branch protection + reviews  ☐ gates (secrets, SAST, SCA, IaC, image)  ☐ SBOM + signed artifacts  ☐ pinned SHAs/digests, verified tools
               ☐ least-privilege per-job credentials (OIDC)  ☐ ephemeral isolated runners  ☐ Jenkins/GitHub hardened and patched  ☐ audit logs
CLOUD/IAM:     ☐ root MFA + no keys  ☐ SSO/roles, few IAM users  ☐ MFA enforced  ☐ least privilege, ABAC, boundaries, SCPs  ☐ CloudTrail/Config/GuardDuty/Security Hub on
               ☐ S3 Block Public Access  ☐ encryption (KMS/TLS)  ☐ IMDSv2  ☐ no 0.0.0.0/0 admin ports  ☐ Access Analyzer reviews
CONTAINERS:    ☐ minimal pinned base  ☐ non-root  ☐ no secrets in image  ☐ scanned + signed  ☐ hardened runtime flags  ☐ no privileged/docker.sock  ☐ patched runtime, CIS benchmark  ☐ Falco
KUBERNETES:    ☐ OIDC + RBAC least privilege  ☐ SA automount off  ☐ PSA restricted  ☐ NetworkPolicies  ☐ etcd encryption + external secrets  ☐ admission policies  ☐ audit logs
               ☐ supported version/upgrade plan  ☐ no public dashboards  ☐ kube-bench/Kubescape
SECRETS/KEYS:  ☐ manager not code  ☐ runtime fetch  ☐ rotation  ☐ KMS envelope encryption  ☐ OIDC/workload identity (secretless)  ☐ certificate automation  ☐ leak runbook
OPERATIONS:    ☐ monitoring/alerts (Unit IV)  ☐ incident response + postmortems  ☐ metrics (fix time, coverage, signed %)  ☐ training/champions  ☐ compliance evidence from pipelines
```

---

# 8️⃣ LAB IDEAS BEYOND THE SYLLABUS

| Lab | Idea |
|---|---|
| A | Add **OWASP ZAP baseline** as a Jenkins stage against a staging container |
| B | **Sign** the built image with cosign (keyless in GitHub Actions) and verify it in a Kyverno policy on a local cluster (kind/minikube) |
| C | Build the same pipeline in **GitHub Actions** with SHA-pinned actions, OIDC to AWS, SARIF upload |
| D | Write **Terraform** for the IAM lab (groups, policies, roles, boundaries) and scan it with Checkov |
| E | Run **Prowler**/Security Hub CIS checks on a sandbox account and fix 5 findings |
| F | Deploy `k8s/secure-app.yaml` to kind with Pod Security `restricted` and prove `insecure-deployment.yaml` is **rejected** |
| G | Install **Falco** and trigger a "shell in container" alert; forward to Alertmanager (Unit IV) |
| H | Set up **Vault dev mode**: KV secret, AppRole, dynamic DB credentials |
| I | Add **External Secrets Operator** with AWS Secrets Manager on EKS/kind |
| J | Implement **pre-commit** with gitleaks and show it blocking a fake key |
| K | Generate and compare SBOMs (pip-audit, Trivy, Syft) and scan an SBOM with Grype |
| L | Threat model the Flask CI/CD app with **STRIDE** and draw a data-flow diagram |

---

# 9️⃣ THREE REAL-WORLD SCENARIOS

## Scenario A: "A developer committed AWS keys to GitHub"
```
1) Revoke/deactivate the key now  2) check CloudTrail for use (new users/roles/instances, S3 access)  3) contain (deny policy, rotate related secrets)
4) remove persistence  5) move to roles/OIDC/Secrets Manager  6) enable push protection + pre-commit gitleaks + CI scan  7) blameless postmortem
Concepts: secrets lifecycle, IAM, leak response (Parts 3, 6)
```

## Scenario B: "Our CI pipeline was used to steal secrets via a compromised third-party action"
```
Pin actions to SHA, restrict GITHUB_TOKEN permissions, remove static cloud keys (OIDC), per-job scoped secrets, ephemeral runners with egress allow-list,
verify tool checksums/signatures, rotate every secret the job could read, monitor CI audit logs and egress
Concepts: pipeline security, supply chain (Parts 1, 2, 7)
```

## Scenario C: "A pod was compromised; the attacker tried to reach the database and the cloud account"
```
Defenses that limit the blast radius: non-root + read-only + dropped caps (no escape), SA token not mounted, minimal RBAC, NetworkPolicy default-deny (no path to DB),
block metadata IP/IMDSv2 + IRSA narrow role (no cloud pivot), secrets via external manager with rotation, Falco alert, quarantine policy, incident runbook
Concepts: container/K8s security, IAM, detection (Parts 3, 4, 5)
```

---

# 🔟 30 BEST UNIT V VIVA QUESTIONS 🔥 (WITH ANSWERS)

**DevSecOps and pipelines**

1. **What is DevSecOps and shift-left?** Integrating automated security into every phase of DevOps with shared ownership; shift-left moves checks earlier where fixes are cheaper.
2. **State the CIA triad and STRIDE.** Confidentiality/Integrity/Availability; Spoofing, Tampering, Repudiation, Information disclosure, DoS, Elevation of privilege.
3. **SAST vs DAST vs SCA?** Source-code analysis vs testing the running app vs checking third-party dependencies.
4. **Which tools did you use in the pipeline and for what?** gitleaks (secrets), Bandit (SAST), pip-audit (SCA/SBOM), Checkov (IaC), Hadolint (Dockerfile), Trivy (image).
5. **What is a quality gate?** A scanner command returning non-zero on policy violation so the pipeline stops before deployment.
6. **Why is the pipeline a high-value target?** It holds secrets and deploy rights and runs third-party code, so compromise reaches production and the supply chain.
7. **Name OWASP CI/CD risks.** Flow control, IAM, dependency chain abuse, poisoned pipeline execution, PBAC, credential hygiene, insecure config, third-party services, artifact integrity, logging.
8. **What is an SBOM and why sign artifacts?** A component inventory (CycloneDX/SPDX) for impact analysis; signing (cosign) proves origin and integrity so only trusted builds deploy.
9. **Why pin Actions to commit SHAs?** Tags are mutable and can be repointed by attackers (tj-actions, Trivy 2026).

**Cloud and IAM**

10. **Shared responsibility model?** Provider secures the cloud; you secure what you configure/put in it (IAM, data, OS on IaaS, apps).
11. **User vs group vs role?** Person/app with long-term credentials; collection for permissions; assumable identity with temporary credentials.
12. **IAM policy evaluation?** Default deny; explicit deny wins; otherwise an allow is required, subject to SCPs/boundaries/session policies.
13. **How do you enforce least privilege and MFA?** Narrow actions/ARNs/conditions, ABAC, Access Analyzer; Deny-unless-MFA policy and MFA in trust policies.
14. **Role assumption steps and the two role policies?** Trust policy (who) and permissions policy (what); caller needs `sts:AssumeRole`; STS returns temporary credentials.
15. **Permission boundary vs SCP?** User/role maximum vs account-level guardrail; neither grants permissions.
16. **SG vs NACL; CloudTrail vs Config vs GuardDuty?** Stateful instance vs stateless subnet; API activity vs configuration/compliance vs threat detection.

**Containers and Kubernetes**

17. **Why is container isolation weaker than VMs?** Shared host kernel and Linux-feature isolation; misconfig or kernel bugs can reach the host.
18. **Dockerfile and runtime hardening essentials?** Minimal pinned base, multi-stage, non-root, no secrets, COPY; `--read-only`, `--cap-drop ALL`, no-new-privileges, limits; never `--privileged` or docker.sock.
19. **How do you scan images and when?** Trivy/Grype in CI, on push and scheduled rescans, gating on fixable High/Critical.
20. **Kubernetes RBAC objects?** Role/ClusterRole (permissions) and RoleBinding/ClusterRoleBinding (grant to users, groups, ServiceAccounts).
21. **Pod Security Standards?** Privileged, Baseline, Restricted enforced by Pod Security Admission labels; replaced PodSecurityPolicy.
22. **NetworkPolicy best practice?** Default deny all, then explicitly allow required ingress/egress (including DNS).
23. **Are Kubernetes Secrets encrypted?** Only base64; enable etcd (KMS) encryption, restrict RBAC and use external secret managers.
24. **Admission controllers and policy engines?** Validate/mutate API requests before persistence; Kyverno, OPA Gatekeeper, ValidatingAdmissionPolicy.

**Secrets, keys and trends**

25. **Secrets lifecycle and golden rules?** Generate-store-distribute-use-rotate-revoke-destroy with audit; never in code/images/logs; runtime fetch; short-lived; rotate; scan.
26. **Encryption vs hashing vs encoding; symmetric vs asymmetric?** Reversible with key / one-way / reversible without key; one shared key (AES) vs public/private pair (RSA/ECC).
27. **What is envelope encryption?** Data encrypted with a data key, which is encrypted by a KMS master key; only the encrypted data key is stored.
28. **Secrets Manager vs Parameter Store vs Vault?** Rotation-enabled secret storage; config/cheap secrets; dynamic secrets, PKI, transit, multi-cloud with seal/unseal.
29. **How to avoid static cloud keys in CI?** OIDC federation with a trust policy limited by repo/branch so the pipeline gets short-lived credentials.
30. **Name emerging trends in DevOps security.** Supply-chain provenance (SBOM/SLSA/Sigstore), zero trust and workload identity, passkeys, policy as code, CNAPP, eBPF runtime security, risk-based prioritization, AI security (OWASP LLM Top 10), post-quantum cryptography, regulation (EU CRA).

---

# 1️⃣1️⃣ COMMON UNIT V TRAPS 🚨

```
1. Saying "base64 is encryption" (Kubernetes Secrets are only encoded)
2. Thinking deleting a secret from the latest commit fixes a leak (history + rotate!)
3. Mixing up IAM user/role (roles have temporary credentials, no permanent keys) and groups (cannot be principals in trust policies)
4. Forgetting explicit Deny always wins; or that SCPs/boundaries never GRANT permissions
5. S3 policies: ListBucket needs the bucket ARN (+ s3:prefix), GetObject needs object ARN (/*)
6. Using root or AdministratorAccess for daily/app work; no MFA on root/admin
7. Believing containers are as isolated as VMs; using --privileged or mounting docker.sock "to make it work"
8. Using :latest and never rebuilding images; secrets in ENV/ARG/layers
9. Treating CVSS as the only priority (use exploitability, exposure, asset value, KEV/EPSS)
10. Failing builds on every low finding (alert fatigue) or never failing at all (non-blocking forever)
11. Pinning Actions/tools by tag instead of SHA/digest; trusting security tools blindly (Trivy 2026)
12. Giving CI/CD cluster-admin or cloud-admin keys; static keys instead of OIDC
13. Confusing authentication (who) with authorization (what) ; encryption with hashing with encoding
14. Using MD5/SHA-1/unsalted hashes for passwords ; hard-coding encryption keys
15. NetworkPolicy without an enforcing CNI ; forgetting DNS egress when applying default-deny
16. Expired certificates from manual renewal (automate with ACME/ACM/cert-manager)
17. Stating exact versions/dates (OWASP list, CRA deadlines, tool versions) as permanent facts
18. Leaving lab resources, IAM users, access keys or EC2 instances running after practicals
```

---

# 1️⃣2️⃣ WHAT TO WRITE IN AN EXAM ✍️

| Question type | Structure |
|---|---|
| **DevSecOps / shift-left** | Definition + DevOps vs DevSecOps table + principles + pipeline diagram with tools + benefits/challenges |
| **Securing CI/CD** | Why target + OWASP CI/CD risks + stage-tool-gate table + Jenkins/GitHub hardening + signing/SBOM + secrets + example incident |
| **IAM and cloud security** | Shared responsibility + IAM entities diagram + policy JSON + evaluation logic + least privilege/MFA/roles/RBAC + detection services (+ Azure equivalents) |
| **Container security** | Isolation limits + insecure vs secure Dockerfile + scanning + registry + runtime flags + host hardening + Falco + checklist |
| **Kubernetes security** | 4Cs + RBAC YAML + Pod Security/securityContext + NetworkPolicy + Secrets + admission + control plane + EKS + tools |
| **Secrets and key management** | Lifecycle + rules + crypto basics + envelope encryption diagram + KMS/Secrets Manager/Vault table + CI/CD and K8s patterns + certificates + leak response |
| **Emerging trends** | 8-10 trends: trend → why → tool → impact + table of tools + challenges + conclusion |
| **Practical 2 / 7** | Aim, requirements, architecture diagram, numbered commands/pipeline, outputs (allowed/denied; pass/fail runs), assessment table, cleanup, result |

Writing habits: underline keywords (least privilege, explicit deny, MFA, STS, SBOM, gate, envelope encryption, zero trust), draw one diagram, include one policy/config snippet, give a tool name for every control, and finish with a short checklist.

---

# 1️⃣3️⃣ WHAT NOT TO WRITE ❌

```
✘ "The cloud provider is responsible for all security"          ✘ Policies with "Action": "*", "Resource": "*" presented as acceptable
✘ Hard-coded passwords/keys in sample code or Jenkinsfiles       ✘ "Scanning once before release is enough"
✘ "Containers are VMs" / "Secrets are safe in base64"             ✘ Tool names without saying what they check
✘ Exact deadlines/versions as permanent facts                     ✘ Ignoring culture/process (security champions, blameless learning)
```

---

# 1️⃣4️⃣ UNIT V MASTER SHEET 🧠🔥

```
DEVSECOPS  security in every phase, automated, shared · shift left/right · least privilege · defense in depth · zero trust · security & compliance as code
THREATS    CIA · risk = threat×vuln×impact · STRIDE · OWASP Top 10:2025 (A01 access control, A02 misconfig, A03 supply chain, A04 crypto, A05 injection, A06 insecure design, A07 auth, A08 integrity, A09 logging, A10 exceptional conditions)
PIPELINE   gitleaks → Bandit → pip-audit (SBOM) → Checkov/Hadolint → build → Trivy → ZAP → cosign → policy → deploy ; gates by exit code ; OWASP CI/CD Top 10 ; SHA pinning ; OIDC ; ephemeral runners
IAM        root MFA · users/groups/roles · policy JSON · explicit deny wins · identity/resource/trust/boundary/SCP · STS temporary creds · MFA enforcement · RBAC groups · ABAC tags · Identity Center · Access Analyzer
CLOUD      SG vs NACL · private subnets/SSM · WAF/Shield · KMS/TLS · S3 Block Public Access · CloudTrail/Config/GuardDuty/Security Hub/Inspector/Macie · IMDSv2 · CSPM (Prowler)
CONTAINERS shared kernel · namespaces/cgroups/caps/seccomp · minimal non-root image · scan+sign · --read-only --cap-drop ALL no-new-privileges · no --privileged/docker.sock · rootless · Falco
KUBERNETES 4Cs · RBAC least privilege · SA automount off · PSS restricted · securityContext · NetworkPolicy default-deny · Secrets (etcd KMS, ESO/CSI) · Kyverno/Gatekeeper/VAP · API/etcd/kubelet hardening · kube-bench/Kubescape
SECRETS    lifecycle · never in code/images/logs · KMS envelope encryption · Secrets Manager (rotation) / Parameter Store / Vault (dynamic, transit) · OIDC/IRSA (secretless) · certs automated · leak = revoke+rotate
CRYPTO     AES-GCM · RSA/ECC/Ed25519 · SHA-256 · HMAC · Argon2id/bcrypt · TLS 1.3 · encryption≠hashing≠encoding · PQC (ML-KEM/ML-DSA)
TRENDS     SBOM/VEX/SLSA/Sigstore · pipeline/tool hardening · zero trust+SPIFFE · passkeys · policy as code · CNAPP · eBPF · risk-based (KEV/EPSS) · AI dev + LLM security · AI defense · PQC · confidential computing · CRA/NIS2/SSDF/DPDP
LABS       P2: groups+3 custom policies+MFA+role assumption+boundary+simulator RBAC matrix ; P7: checksum-verified scanners + Jenkins gates (enforce/report) + secret handling + SECURITY_SUMMARY ; ALWAYS clean up
```

---

# 1️⃣5️⃣ MEMORY MAPS 🗺️

## Unit map
```
Unit V ─┬─ WHY: DevSecOps principles, CIA, STRIDE, OWASP
        ├─ PIPELINE: scanners + gates + signing + hardening
        ├─ CLOUD: IAM (users/groups/roles/policies/MFA) + network + data + detection
        ├─ WORKLOADS: containers → Kubernetes
        ├─ SECRETS/KEYS: manager, KMS, Vault, OIDC, certs
        └─ FUTURE: supply chain, zero trust, AI, PQC, regulation
```

## Pipeline security map
```
commit ─▶ [secrets][SAST][SCA+SBOM][IaC][Dockerfile] ─▶ build ─▶ [image scan] ─▶ [DAST] ─▶ [sign+attest] ─▶ [admission policy] ─▶ deploy ─▶ [runtime detect]
            any gate fails = stop and report · secrets only via runtime injection/OIDC · reports archived
```

## IAM decision flow
```
Request ─▶ explicit Deny? ─yes▶ DENIED ─no▶ SCP/boundary/session allow? ─no▶ DENIED ─yes▶ identity or resource policy Allow? ─yes▶ ALLOWED / ─no▶ DENIED (implicit)
```

## Defense in depth (cloud-native)
```
Code → Container → Cluster → Cloud : each layer hardened; identity + network + data + detection across all
```

---

# 1️⃣6️⃣ HOW UNIT V CONNECTS TO THE REST OF INT378 🔗

| Unit | Connection |
|---|---|
| **Unit I** Cloud and Docker | Shared responsibility, IAM/VPC/SG foundations, Docker images/registries now hardened and scanned; case-study companies' security practices |
| **Unit II** IaC | Scan Terraform/CloudFormation with Checkov; IAM, KMS, policies as code; state files protect secrets; policy-as-code gates |
| **Unit III** Agile and CI/CD | The Jenkins pipeline gains security gates; branch protection, reviews, DoD with security; secure deployment strategies; technical/security debt |
| **Unit IV** Monitoring and observability | Security monitoring: audit logs, Falco/GuardDuty alerts to Alertmanager, SLOs and incident response, securing Prometheus/Grafana |
| **Unit VI** Cloud-native and cost | Serverless IAM/secrets, 12-factor config/secrets, governance, compliance auditing and secure cloud architecture, security tooling costs |

```
Unit I (what runs) → II (define as code) → III (deliver continuously) → IV (observe) → V (secure it) → VI (optimize, govern and comply)
```

---

# 🏆 UNIT V — FINAL TAKEAWAY

```
1. Security is a delivery property: build it into every stage, automate it, and share ownership (DevSecOps).
2. Treat the pipeline as critical infrastructure: gate on secrets, vulnerable code/dependencies, misconfigurations and images; pin, verify and sign; least-privilege, short-lived credentials.
3. In the cloud, identity is the new perimeter: IAM least privilege, MFA, roles with temporary credentials, RBAC/ABAC, guardrails, logging and detection.
4. Containers and Kubernetes share kernels and powerful APIs: harden images, runtime, RBAC, Pod Security, networks, secrets and the control plane.
5. Secrets and keys are the crown jewels: never in code; use managers, KMS envelope encryption, rotation, OIDC/workload identity (secretless) and automated certificates.
6. Trends: provenance and SBOMs, zero trust, passkeys, policy as code, risk-based prioritization, AI-era security and post-quantum readiness.
7. You can do it yourself: IAM groups/policies/MFA/role assumption with an RBAC matrix, and a Jenkins DevSecOps pipeline whose gates fail the vulnerable app and pass the secure one.
```

---

## 🫡 UNIT V STATUS

✅ Part 1 DevSecOps from scratch
✅ Part 2 Securing CI/CD pipelines
✅ Part 3 Cloud security and IAM
✅ Part 4 Container security
✅ Part 5 Kubernetes security
✅ Part 6 Secrets and key management
✅ Part 7 Emerging trends in DevOps security
✅ Part 8 Practical lab guide (IAM + DevSecOps pipeline)
✅ Grand Consolidation
✅ Lab bundle: `U5_lab_files.zip`

## Next up in your syllabus: UNIT VI, Cloud-Native Development and Optimization (12-factor app, serverless, cost optimization, billing models, governance, compliance auditing, secure cloud architecture) 🚀

Send the go-ahead and I'll build the final unit the same way.
