# 🔥 UNIT V — PART 2: SECURING CI/CD PIPELINES

> **Covered in this document:** why the pipeline is a crown-jewel target → the **OWASP Top 10 CI/CD Security Risks** → the **secure pipeline blueprint** (stage-by-stage tools and gates) → **pre-commit and PR security** → **secrets scanning** (gitleaks) → **SAST** (Bandit/Semgrep/SonarQube/CodeQL) → **SCA and SBOM** (pip-audit, CycloneDX/SPDX) → **IaC and Dockerfile scanning** (Checkov, Hadolint) → **container image scanning** (Trivy) → **DAST** (OWASP ZAP) → **quality gates and exit codes** (tested on a vulnerable vs a secure app) → **artifact integrity** (checksums, signing with cosign, provenance, SLSA) → **Jenkins hardening** (controller, agents, credentials, plugins, Script Console, Jenkinsfile review) → **GitHub/GitHub Actions hardening** (permissions, SHA pinning, OIDC, branch protection, 2026 roadmap) → **GitLab/others** → **secrets in pipelines** → **ephemeral runners and isolation** → **policy gates and approvals** → **security reports** → **case study: the March 2026 Trivy compromise** → **findings triage workflow** → common mistakes → viva → master sheet.

---

Absolutely mate. 😤🔥 In Unit III you built the CI/CD pipeline. Attackers love pipelines: they hold **secrets**, run **third-party code**, have **write access to production** and are trusted by everyone. Part 2 is the first syllabus item: **"Securing CI/CD pipelines through DevSecOps principles."**

---

# 1️⃣ WHY THE PIPELINE IS A CROWN-JEWEL TARGET 👑

```
A pipeline typically has:   source code access  +  cloud/deploy credentials  +  registry push rights  +  production deploy rights
                            + runs code from many contributors and third-party tools/actions
If an attacker controls the pipeline they control: what you build, what you ship, and your secrets.
```

Two goals for pipeline security:

```
1. SECURE THE PIPELINE ITSELF  (who can change it, what it can access, what code it runs)
2. SECURE WHAT THE PIPELINE PRODUCES (scan, test, sign, verify every artifact before it reaches production)
```

---

# 2️⃣ OWASP TOP 10 CI/CD SECURITY RISKS ⭐⭐⭐

OWASP published a list specifically for pipelines:

| ID | Risk | Meaning | Mitigation |
|---|---|---|---|
| **CICD-SEC-1** | **Insufficient Flow Control Mechanisms** | One person can push code and deploy to prod without review | Branch protection, required reviews, approvals, protected environments |
| **CICD-SEC-2** | **Inadequate Identity and Access Management** | Too many/over-privileged accounts, stale users, no MFA | SSO + MFA, least privilege, review access, remove stale accounts |
| **CICD-SEC-3** | **Dependency Chain Abuse** | Malicious/vulnerable packages, typosquatting, dependency confusion | Lockfiles, hashes, private registry, SCA, scoped packages |
| **CICD-SEC-4** | **Poisoned Pipeline Execution (PPE)** | Attacker modifies pipeline config or code that the pipeline runs (e.g., a malicious PR changes `Jenkinsfile`) | Review pipeline changes, don't run untrusted PRs with secrets, separate trusted config |
| **CICD-SEC-5** | **Insufficient Pipeline-Based Access Controls (PBAC)** | Jobs have more access than needed (all secrets, broad cloud role) | Per-job least privilege, scoped credentials, no shared admin tokens |
| **CICD-SEC-6** | **Insufficient Credential Hygiene** | Secrets in code/logs, long-lived tokens, shared credentials | Secret managers, masking, rotation, OIDC short-lived tokens |
| **CICD-SEC-7** | **Insecure System Configuration** | Unpatched/default-config CI servers, exposed UI, weak settings | Hardening, patching, network isolation, TLS |
| **CICD-SEC-8** | **Ungoverned Usage of 3rd-Party Services** | Unvetted plugins, actions, SaaS integrations with broad permissions | Allow-lists, pin versions/SHAs, review permissions |
| **CICD-SEC-9** | **Improper Artifact Integrity Validation** | No checks that artifacts are what the pipeline built | Checksums, signatures, provenance, verify before deploy |
| **CICD-SEC-10** | **Insufficient Logging and Visibility** | Can't detect abuse or reconstruct events | Audit logs, alerts, centralized logging (Unit IV) |

Memory hook: **Flow control, IAM, Dependencies, Poisoned execution, Pipeline access, Credentials, Config, 3rd-party, Artifact integrity, Logging.**

---

# 3️⃣ THE SECURE PIPELINE BLUEPRINT ⭐⭐⭐

```
 DEV LAPTOP                SOURCE CONTROL            CI/CD PIPELINE (ephemeral, least-privilege)                         REGISTRY/DEPLOY
┌───────────────┐        ┌────────────────┐   ┌──────────────────────────────────────────────────────────────┐   ┌──────────────────┐
│ IDE plugins   │        │ branch rules   │   │ 1 secrets scan ─▶ 2 SAST ─▶ 3 SCA+SBOM ─▶ 4 IaC/Dockerfile    │   │ sign + verify    │
│ pre-commit:   │─push──▶│ 2 reviewers    │──▶│ ─▶ 5 build ─▶ 6 image scan ─▶ 7 DAST (staging) ─▶ 8 sign/attest│──▶│ admission policy │
│ gitleaks,     │        │ signed commits │   │ gates: FAIL on critical/high with a fix, secrets, critical IaC │   │ runtime detection│
│ bandit, lint  │        │ status checks  │   │ reports archived; secrets injected just-in-time; OIDC creds   │   │ audit + monitoring│
└───────────────┘        └────────────────┘   └──────────────────────────────────────────────────────────────┘   └──────────────────┘
```

## 3.1 Tool and gate table ⭐

| # | Stage | Control | Example tools | Gate (fail when) |
|---|---|---|---|---|
| 0 | Developer machine | Pre-commit hooks, IDE security plugins | **pre-commit**, gitleaks, Bandit | Commit blocked on secrets |
| 1 | Source | Branch protection, required reviews, signed commits, CODEOWNERS | GitHub/GitLab/Bitbucket settings | Merge blocked without approvals + green checks |
| 2 | Secrets scan | Detect credentials in code/history | **gitleaks**, TruffleHog, detect-secrets | **Any** verified/likely secret |
| 3 | SAST | Analyze code | **Bandit** (Python), Semgrep, SonarQube, CodeQL | New High/Medium findings (by severity+confidence) |
| 4 | SCA | Vulnerable dependencies, licenses | **pip-audit**, OWASP Dependency-Check, Snyk, npm audit | Critical/High with fix; KEV-listed |
| 5 | SBOM | Ingredient list for the build | **CycloneDX/SPDX** via pip-audit, Syft, Trivy | Missing SBOM (policy) |
| 6 | IaC scan | Terraform/CloudFormation/K8s misconfig | **Checkov**, Trivy config, tfsec, KICS | Critical misconfig (public bucket, open SSH) |
| 7 | Dockerfile lint | Image build hygiene | **Hadolint** | Errors |
| 8 | Build | Reproducible, isolated, pinned base images | Docker/BuildKit, Kaniko | — |
| 9 | Image scan | OS packages/libs/secrets in the image | **Trivy**, Grype, Docker Scout | High/Critical with a fix |
| 10 | DAST | Attack the running staging app | **OWASP ZAP**, Burp | High-risk alerts |
| 11 | Sign + attest | Prove who built what, from which source | **cosign**, in-toto, SLSA provenance | Unsigned artifact can't deploy |
| 12 | Deploy policy | Admission/policy as code | Kyverno, OPA Gatekeeper, Conftest | Violations blocked |
| 13 | Runtime | Detect abnormal behavior | **Falco**, CloudTrail/GuardDuty | Alert |

## 3.2 Where each tool lives in a Jenkinsfile (tested pipeline in Part 8)

```
Checkout → gitleaks → Bandit → pip-audit (+ SBOM) → Checkov → Hadolint → docker build → Trivy image (+ SBOM) → [DAST] → sign → deploy (secrets injected)
```

---

# 4️⃣ PRE-COMMIT AND PULL-REQUEST SECURITY 🧑‍💻

## 4.1 Pre-commit hooks (catch secrets before they enter Git history)

```bash
pip install pre-commit
# .pre-commit-config.yaml (provided in the lab bundle)
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.30.0
    hooks: [ { id: gitleaks } ]
  - repo: https://github.com/PyCQA/bandit
    rev: 1.9.4
    hooks: [ { id: bandit, args: ["-ll", "-ii"] } ]
  - repo: https://github.com/hadolint/hadolint
    rev: v2.14.0
    hooks: [ { id: hadolint-docker } ]
pre-commit install            # now every `git commit` runs the checks
pre-commit run --all-files    # run manually
```

⚠️ **A removed secret is still in Git history.** Deleting a leaked key from the latest commit does **not** protect you (tested: gitleaks still reported 2 leaks in history after the secret was removed from the working file). If a secret ever reaches a remote: **revoke/rotate it immediately**, then (optionally) clean history with `git filter-repo`/BFG.

## 4.2 Pull-request controls

```
✔ Require ≥ 1-2 approving reviews (CODEOWNERS for infra/pipeline files like Jenkinsfile, Dockerfile, *.tf)
✔ Require status checks (build, tests, security scans) before merge
✔ Dismiss stale approvals; restrict force pushes; require linear history (optional)
✔ Require signed commits/tags (GPG/SSH/Sigstore gitsign) for protected branches
✔ Treat PRs from forks as UNTRUSTED: no secrets, read-only token (Section 12)
```

---

# 5️⃣ SECRETS SCANNING WITH GITLEAKS ⭐⭐

```bash
gitleaks dir demo/vuln --redact --no-banner                    # scan a folder (working tree)
gitleaks git . --redact --no-banner                            # scan the full Git history
gitleaks dir . --report-format sarif --report-path reports/gitleaks.sarif    # machine-readable report
# exit code: 0 = clean, 1 = leaks found  → perfect pipeline gate
```

Sample result on the vulnerable demo (tested):

```
Finding:     AWS_SECRET_ACCESS_KEY = "REDACTED"     RuleID: generic-api-key   File: vuln/app.py  Line: 13   Entropy: 5.32
Finding:     ...WS_ACCESS_KEY_ID = "REDACTED"       RuleID: aws-access-token  File: vuln/app.py  Line: 12   Entropy: 3.75
WRN leaks found: 2
```

Notes: tools use **regex rules + entropy**; AWS's documented example key (`AKIAIOSFODNN7EXAMPLE`) is deliberately allow-listed, so use non-example fake values when testing. Suppress known false positives with `.gitleaksignore` (fingerprints) or an allowlist in `.gitleaks.toml`, with a comment and review.

---

# 6️⃣ SAST: STATIC CODE ANALYSIS ⭐⭐

## 6.1 Bandit (Python)

```bash
pip install bandit
bandit -r app.py                         # all findings
bandit -r app.py -ll -ii                 # GATE: only severity >= MEDIUM and confidence >= MEDIUM
bandit -r app.py -f json -o reports/bandit.json
bandit -r app.py -f html -o reports/bandit.html
# exit code 1 when issues are found at/above the chosen level
```

Findings on the vulnerable demo (tested; 11 issues: **4 High, 4 Medium, 3 Low**):

| Bandit ID | Severity | Issue | Fix |
|---|---|---|---|
| B602 | High | `subprocess` with `shell=True` (command injection) | Avoid shell; pass a list; validate input |
| B506 | High (older) / varies | `yaml.load` unsafe | `yaml.safe_load` |
| B201 | High | Flask `debug=True` | Never in production; use gunicorn |
| B324 | High | MD5 weak hash | Use bcrypt/argon2/PBKDF2 (`werkzeug.security`) |
| B608 | Medium | SQL built by string formatting (SQL injection) | Parameterized queries |
| B501 | High | `requests(..., verify=False)` | Keep TLS verification on |
| B113 | Medium | `requests` without timeout | Always set `timeout` |
| B104 | Medium | Binding to `0.0.0.0` | Bind deliberately; in containers use a server + network policy |
| B105/B106 | Low | Hard-coded password strings | Secrets manager/env vars |

(Exact IDs/severities depend on the Bandit version; the lesson is the **pattern → fix** mapping.)

## 6.2 Other SAST tools

| Tool | Notes |
|---|---|
| **Semgrep** | Fast, rule-based, multi-language, custom rules in YAML; community and commercial rulesets |
| **SonarQube / SonarCloud** | Quality + security; quality gates; PR decoration (Unit III link) |
| **CodeQL** | GitHub's semantic query-based code analysis |
| **SpotBugs + FindSecBugs (Java), ESLint security plugins (JS), gosec (Go), Brakeman (Ruby)** | Language-specific |

SAST tips: gate on **new** findings in the PR (not the whole legacy backlog); tune rules; mark false positives with justification; combine with code review.

---

# 7️⃣ SCA AND SBOM ⭐⭐⭐

## 7.1 SCA with pip-audit

```bash
pip install pip-audit
pip-audit -r requirements.txt                       # resolves and checks against the PyPI advisory database
pip-audit -r requirements.txt --no-deps --disable-pip -f json -o reports/pip-audit.json    # fast, needs fully pinned file
# exit code 1 if vulnerabilities are found
```

Tested on the demo: `flask==0.12.2`, `requests==2.19.0`, `PyYAML==5.3`, `Jinja2==2.10` → **many known vulnerabilities** (each with an advisory ID and a **fix version**); the secure set `flask==3.1.3, requests==2.33.0, PyYAML==6.0.3, Jinja2==3.1.6, gunicorn==23.0.0` → **"No known vulnerabilities found."**

Other SCA tools: **OWASP Dependency-Check** (Java/others; uses NVD data), **npm audit / yarn audit**, **Snyk**, **Trivy fs**, **Dependabot / Renovate** (automatic update PRs), **OSV-Scanner** (Google).

## 7.2 SBOM: Software Bill of Materials ⭐

> An **SBOM** is a machine-readable inventory of all components (names, versions, licenses, hashes) in your software, like the ingredient list on food.

| Format | Notes |
|---|---|
| **CycloneDX** (OWASP) | Security-focused, JSON/XML |
| **SPDX** (Linux Foundation, ISO/IEC 5962) | Licensing + security, widely used in compliance |

```bash
pip-audit -r requirements.txt -f cyclonedx-json -o reports/sbom-python.cdx.json     # tested
trivy image --format cyclonedx --output reports/sbom-image.cdx.json myimage:tag      # image SBOM
syft myimage:tag -o spdx-json=reports/sbom.spdx.json                                  # alternative tool
grype sbom:reports/sbom.spdx.json                                                      # scan an SBOM for vulnerabilities
```

Why SBOMs matter: when the next **Log4Shell** is announced you can answer "**are we affected, and where?**" in minutes instead of days; regulators and customers increasingly request them. Pair with **VEX** to say "this CVE exists in a component but is not exploitable in our product."

## 7.3 Dependency hygiene ✅

```
✔ Pin exact versions + use hashes (pip: --require-hashes; npm: package-lock.json; Maven: dependency locking)
✔ Use a private registry/proxy (Artifactory, Nexus, CodeArtifact) and scoped names to stop dependency confusion
✔ Automate updates (Dependabot/Renovate) but review and test them; wait a short "cooldown" before adopting brand-new releases
✔ Remove unused dependencies; prefer well-maintained packages; check maintainers/popularity for new packages (typosquatting!)
✔ Install in CI with the lockfile only (npm ci, pip install -r requirements.txt)
```

---

# 8️⃣ IaC AND DOCKERFILE SCANNING ⭐

## 8.1 Checkov (Terraform, CloudFormation, Kubernetes, Dockerfile, more)

```bash
pip install checkov
checkov -d terraform --framework terraform                          # scan a folder
checkov -d terraform --check CKV_AWS_24,CKV_AWS_16,CKV_AWS_17 --compact --quiet   # run ONLY chosen checks (GATE)
checkov -d terraform -o junitxml --output-file-path reports --soft-fail            # report for Jenkins junit, never fails
```

Tested on the demo (Terraform):

| Project | Passed | Failed | Example failed checks |
|---|---|---|---|
| `terraform_insecure` | 12 | **20** | S3 `public-read` ACL, no encryption/versioning, SSH `0.0.0.0/0`, RDS public + unencrypted + hard-coded password |
| `terraform_secure` | 29 | **7** | Remaining lower-severity best practices (e.g., cross-region replication, access logging, event notifications) |

The same tool scans **Kubernetes manifests** (tested: insecure deployment 21 failed vs secure 3 failed; Part 5).

## 8.2 Hadolint (Dockerfile linter)

```bash
hadolint Dockerfile                                       # findings
hadolint --failure-threshold error -f json Dockerfile     # GATE on errors, JSON output
```

Tested: the insecure Dockerfile (`FROM python:3.8`, `ADD`, unpinned `apt-get`, runs as root, `EXPOSE 22`) fails; the secure one (slim pinned base, `COPY`, non-root `USER`, HEALTHCHECK, gunicorn) is clean.

## 8.3 Other IaC/Policy tools

Trivy config, tfsec (merged into Trivy), KICS, Terrascan, **OPA/Conftest** and **Sentinel** (custom policies), **cfn-lint/cfn-guard** (CloudFormation; Unit II), AWS Config rules (runtime).

---

# 9️⃣ CONTAINER IMAGE SCANNING WITH TRIVY ⭐⭐⭐

```bash
trivy image myapp:1.0                                               # OS + language packages vulnerabilities
trivy image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 myapp:1.0     # GATE: fail on fixable High/Critical
trivy image --scanners vuln,secret,misconfig myapp:1.0              # also find secrets and image misconfig
trivy image --format json --output reports/trivy-image.json myapp:1.0
trivy image --format cyclonedx --output reports/sbom-image.cdx.json myapp:1.0     # SBOM
trivy fs .                                                          # scan a project folder (dependencies, secrets, misconfig)
trivy config .                                                      # IaC/Dockerfile/K8s misconfiguration
trivy k8s --report summary cluster                                  # scan a running Kubernetes cluster
```

Typical output shape (illustrative; produced after Trivy downloads its vulnerability database, which needs internet access on your Jenkins server):

```
myapp:1.0 (debian 12.x)
Total: 3 (HIGH: 2, CRITICAL: 1)
┌──────────────┬────────────────┬──────────┬──────────────┬───────────────────┬──────────────────────────────┐
│   Library    │ Vulnerability  │ Severity │ Installed    │ Fixed Version     │ Title                        │
├──────────────┼────────────────┼──────────┼──────────────┼───────────────────┼──────────────────────────────┤
│ libssl3      │ CVE-XXXX-XXXXX │ CRITICAL │ 3.0.x        │ 3.0.y             │ openssl: ...                 │
```

Flags to know: `--severity`, `--ignore-unfixed` (don't fail on issues with no fix), `--exit-code 1` (gate), `--ignorefile .trivyignore` (documented suppressions with expiry), `--scanners`, `--format`, `--cache-dir` (speed up pipelines), `--skip-db-update` (air-gapped with a mirrored DB).

Reducing image findings: **smaller base images** (slim, distroless, Alpine), multi-stage builds, update base images regularly, remove build tools from the final image (Part 4).

---

# 🔟 DAST WITH OWASP ZAP (STAGING) 🕷️

```bash
# baseline scan: passive checks against a running URL (safe for staging)
docker run --rm -v $(pwd)/reports:/zap/wrk:rw -t ghcr.io/zaproxy/zaproxy:stable \
   zap-baseline.py -t http://staging.example.com:5000 -r zap-report.html -J zap.json
# full active scan (attacks!) only on test environments you own
```

Use DAST **after deployment to staging**, on **systems you are authorized to test**. Typical findings: missing security headers, cookies without flags, reflected XSS, information disclosure. Tune with a ZAP config file for false positives; fail the stage on **High** alerts.

---

# 1️⃣1️⃣ QUALITY GATES AND EXIT CODES ⭐⭐ (TESTED)

A **gate** = a command that returns **non-zero** when policy is violated → the CI stage fails → later stages (deploy) never run.

| Tool and gate command | `demo/vuln` | `demo/secure` |
|---|---|---|
| `gitleaks dir <dir> --redact` | **exit 1** (2 leaks) | exit 0 |
| `bandit -r app.py -ll -ii` | **exit 1** | exit 0 |
| `pip-audit -r requirements.txt --no-deps --disable-pip` | **exit 1** | exit 0 |
| `checkov -d terraform --check CKV_AWS_24,CKV_AWS_16,CKV_AWS_17` | **exit 1** | exit 0 |
| `hadolint --failure-threshold error Dockerfile` | **exit 1** | exit 0 |
| `trivy image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1` | fails (typical, old base image) | passes if base image is current |

Gate design rules:

```
✔ Block on: secrets, critical/high vulns WITH a fix, critical IaC misconfig, unsigned artifacts
✔ Report-only on: low/medium, no-fix vulns, style issues (create tickets)
✔ Make failures ACTIONABLE (link to report, show fix version)
✔ Allow time-boxed exceptions: suppression file entry with owner + expiry + justification, reviewed in PR
✔ Start non-blocking for a few weeks to learn the baseline, then turn gates on for NEW findings, then tighten
```

---

# 1️⃣2️⃣ ARTIFACT INTEGRITY: CHECKSUMS, SIGNING, PROVENANCE ⭐⭐⭐

## 12.1 Verify what you download (tools and base images)

```bash
# checksums (the lab installer script does this for gitleaks, hadolint, trivy)
sha256sum -c tool_checksums.txt --ignore-missing
# pin base images by DIGEST (immutable), not just tag:
FROM python:3.12-slim@sha256:<digest>
```

## 12.2 Sign and verify images with Sigstore cosign

```bash
# keyless signing in CI (OIDC identity from the pipeline; no long-lived private key to steal)
cosign sign --yes registry.example.com/myapp@sha256:<digest>
# verify before deploy (or enforce in the cluster with a Kyverno/policy-controller rule)
cosign verify registry.example.com/myapp@sha256:<digest> \
  --certificate-identity-regexp "https://github.com/myorg/myrepo/.github/workflows/.*" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
# attach an SBOM as an attestation
cosign attest --yes --predicate reports/sbom-image.cdx.json --type cyclonedx registry.example.com/myapp@sha256:<digest>
```

Sigstore components: **cosign** (sign/verify), **Fulcio** (short-lived certificates from OIDC identities), **Rekor** (public transparency log). Alternatives: Notary v2, Docker Content Trust (older), GPG for packages.

## 12.3 Provenance and SLSA ⭐

**SLSA** ("salsa", Supply-chain Levels for Software Artifacts) is a framework of levels describing build integrity:

| Build level (SLSA v1.x) | Meaning |
|---|---|
| **L1** | Build process documented; **provenance** (who/what/how built) exists |
| **L2** | Hosted build service generates **signed** provenance |
| **L3** | Hardened, isolated builds; provenance **hard to forge** |

Goal: at deploy time you can verify **"this image was built from this source commit by this trusted pipeline"** and reject anything else. Tools: SLSA GitHub generator, in-toto attestations, `cosign verify-attestation`, GUAC.

## 12.4 Immutable, traceable artifacts (link to Unit III)

```
Build once, promote the same artifact ; tag = version + commit SHA ; deploy by DIGEST ; keep registry immutable-tags ON ; scan again on a schedule (new CVEs appear after build)
```

---

# 1️⃣3️⃣ JENKINS HARDENING ⭐⭐⭐ (UNIT III JENKINS → SECURE JENKINS)

| Area | Hardening |
|---|---|
| **Access** | Disable anonymous read; **SSO/LDAP + MFA**; **Matrix/role-based authorization** (Role-based Authorization Strategy plugin); admins few; no shared accounts |
| **Controller isolation** | **0 executors on the controller**; builds on **agents**; don't run builds that need secrets on the controller |
| **Agents** | **Ephemeral** (Docker/Kubernetes pods) so no state/secret leftovers; separate agents per trust level (prod deploy agents ≠ PR build agents); network-restrict agents |
| **Network/TLS** | HTTPS via reverse proxy (Nginx/ALB); restrict `:8080` to VPN/IP ranges; GitHub webhook IP allow-list (Unit III Part 8); no public Script Console |
| **Updates** | Patch Jenkins LTS and **plugins** regularly (follow Jenkins Security Advisories); remove unused plugins; test upgrades in staging |
| **Script Console / CLI** | Admin-only; it executes arbitrary Groovy on the controller |
| **Pipeline security** | **Script Security sandbox** on; review changes to `Jenkinsfile`/shared libraries like production code (CODEOWNERS); don't allow untrusted PRs to modify and run pipelines with secrets (PPE) |
| **Credentials** | Credentials Store with **folder-scoped** credentials; use `withCredentials`; mask output; single-quote shell strings; prefer **short-lived** tokens (OIDC/assume-role) over static keys |
| **CSRF** | Keep CSRF protection enabled (default) |
| **Agent → controller security** | Keep the default "Agent to controller security" enabled |
| **Audit & monitoring** | Audit Trail plugin; ship logs to central logging; alerts on failed logins/config changes; Prometheus plugin (Unit IV) |
| **Backup & DR** | Back up `JENKINS_HOME` (config, credentials.xml encrypted with secrets/master.key), test restore; JCasC + Git (Unit II/III) |
| **Docker access** | The `docker` group = root-equivalent: prefer rootless Docker, Kaniko/BuildKit builders, or separate build agents |

Secure `Jenkinsfile` patterns:

```groovy
// ✔ credentials injected only inside the block; passed to docker BY NAME (not on the command line); single-quoted shell
withCredentials([string(credentialsId: 'demo-db-password', variable: 'DB_PASSWORD')]) {
    sh 'docker run -d -e DB_PASSWORD myapp:${TAG}'
}
// ✘ never: echo "$DB_PASSWORD"  |  sh "curl -H 'Authorization: ${TOKEN}' ..."  (double quotes interpolate the secret into the command text)
// ✘ never: store secrets in the Jenkinsfile, job config, or environment{} as plain text
```

---

# 1️⃣4️⃣ GITHUB / GITHUB ACTIONS HARDENING ⭐⭐

## 14.1 Repository and org settings

```
✔ Branch protection/rulesets: PR required, ≥1-2 reviews, CODEOWNERS review, required status checks, no force-push, signed commits (optional)
✔ Enforce MFA/passkeys + SSO for the organization; least-privilege teams; review deploy keys and PATs; prefer fine-grained tokens/GitHub Apps
✔ Enable: secret scanning + push protection, Dependabot alerts/updates, code scanning (CodeQL), private vulnerability reporting
✔ Environments with required reviewers for production; environment-scoped secrets
```

## 14.2 Workflow (Actions) hardening ⭐⭐⭐

```yaml
name: ci
on: [pull_request]                       # untrusted PRs from forks: NO secrets by default
permissions:                              # default to READ-ONLY token; grant extra per job
  contents: read
jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write                     # only where OIDC to the cloud is needed
    steps:
      # ✔ PIN third-party actions to a full commit SHA (tags can be moved by attackers)
      - uses: actions/checkout@<full-40-char-commit-sha>   # v4.x.y
      - name: Safe use of untrusted input
        env:
          PR_TITLE: ${{ github.event.pull_request.title }}     # pass through env, never inline in a shell script (script injection)
        run: echo "$PR_TITLE"
      # ✔ OIDC: short-lived cloud credentials, no static AWS keys stored in GitHub secrets
      - uses: aws-actions/configure-aws-credentials@<full-sha>
        with:
          role-to-assume: arn:aws:iam::123456789012:role/gha-deploy-role
          aws-region: ap-south-1
```

| Risk | Mitigation |
|---|---|
| **Script injection** via `${{ github.event.* }}` in `run:` | Use env vars; avoid `pull_request_target` with untrusted checkout |
| **Tag-moving attacks** (tj-actions 2025, Trivy actions 2026) | **Pin to commit SHA**; Dependabot to update pins; allow-list actions in org settings |
| **Over-broad `GITHUB_TOKEN`** | `permissions:` read-only default; org setting "read-only by default" |
| **Long-lived cloud keys in secrets** | **OIDC** federation with a trust policy limited to repo/branch/environment |
| **Secrets exposed to PRs from forks** | Don't run secret-using workflows on untrusted PRs; use `pull_request`, approval for first-time contributors |
| **Self-hosted runners persisting state** | Ephemeral/JIT runners; isolate; never on public repos |
| **Secrets printed in logs** | Masking is best-effort; never echo; rotate if exposed |

GitHub announced a **2026 Actions security roadmap** (March 2026) after the supply-chain incidents: themes include **dependency locking for workflows**, stronger **policy controls** (e.g., enforcing SHA pinning/allow-lists), **scoped secrets** and **egress/network controls** for runners. Check the current GitHub documentation for what has shipped.

## 14.3 GitLab CI / others

Same ideas: protected branches/variables, masked variables, ephemeral runners, `id_tokens` (OIDC) for cloud auth, built-in SAST/DAST/secret detection templates, pipeline-execution policies, signed commits.

---

# 1️⃣5️⃣ SECRETS IN PIPELINES ⭐⭐ (FULL DEPTH IN PART 6)

```
✘ NEVER in: source code, Dockerfile ENV/ARG, image layers, build logs, artifacts, URLs, wikis, chat, test fixtures, .env committed to Git
✔ Store in: Jenkins/GitHub/GitLab secret stores, or (better) a secrets manager (AWS Secrets Manager, Vault) fetched at runtime
✔ Prefer: OIDC/short-lived credentials > static keys ; per-environment, per-job, least-privilege credentials ; rotation ; masking ; audit logs
✔ Docker: pass secrets at RUNTIME (env var by name, mounted file, orchestrator secret) or use BuildKit secrets for build-time; never ARG/ENV a secret
```

BuildKit build-time secret (not stored in layers):

```dockerfile
# syntax=docker/dockerfile:1
RUN --mount=type=secret,id=pip_token PIP_INDEX_URL="https://__token__:$(cat /run/secrets/pip_token)@pypi.example/simple" pip install -r requirements.txt
```

```bash
docker build --secret id=pip_token,env=PIP_TOKEN -t myapp .
```

---

# 1️⃣6️⃣ EPHEMERAL RUNNERS, ISOLATION AND LEAST PRIVILEGE 🧱

```
EPHEMERAL: each job runs in a fresh container/VM destroyed afterwards → no persistence of secrets, malware or workspace state
ISOLATION: separate runners/agents for: (a) untrusted PR builds, (b) trusted main-branch builds, (c) production deploys
NETWORK:   egress allow-lists for builders (only package registries/your services); no direct access to production networks from PR builds
CLOUD ACCESS: one narrow role per pipeline/job (e.g., "push image to ECR repo X" or "deploy to dev only") via OIDC/assume-role; never admin keys
SEPARATION OF DUTIES: the person/job that writes code ≠ the approval to deploy to prod; protected environments with reviewers
```

---

# 1️⃣7️⃣ POLICY GATES AND APPROVALS 🚧

| Mechanism | Example |
|---|---|
| **Policy as code in CI** | Conftest/OPA on Terraform plans (`terraform show -json plan.out | conftest test -`) |
| **Admission control in the cluster** | Kyverno/Gatekeeper: only signed images from our registry, no `:latest`, no privileged pods (Part 5) |
| **Protected environments / manual approval** | Jenkins `input` step, GitHub environment reviewers (Continuous Delivery from Unit III) |
| **Change windows & freeze rules** | Block prod deploys during incidents using flags/pipeline checks |
| **Exception workflow** | Time-boxed waivers tracked in Git with owners |

---

# 1️⃣8️⃣ SECURITY REPORTS ⭐ (PRACTICAL 7 DELIVERABLE)

| Report | Source | Format |
|---|---|---|
| Secrets findings | gitleaks | SARIF/JSON |
| SAST | Bandit/Semgrep | JSON/HTML/SARIF |
| Dependencies | pip-audit/Trivy | JSON, SBOM (CycloneDX) |
| IaC/Dockerfile | Checkov/Hadolint | JUnit XML/JSON/SARIF |
| Image | Trivy | JSON/table/SARIF, SBOM |
| DAST | ZAP | HTML/JSON |
| Summary | Pipeline | Archived artifacts + a one-page **security assessment** (findings by severity, gate results, fixes, residual risk) |

Jenkins publishing: `archiveArtifacts artifacts: 'reports/**'`, `junit 'reports/results_junitxml.xml'`, HTML Publisher plugin for HTML reports, Warnings Next Generation plugin (`recordIssues`) for SARIF/JSON trends. GitHub: upload SARIF to **Code Scanning**.

---

# 1️⃣9️⃣ CASE STUDY: THE MARCH 2026 TRIVY SUPPLY-CHAIN COMPROMISE 📰⭐

(Based on public advisories and vendor write-ups; details simplified.)

```
WHAT: In March 2026 attackers abused access to Trivy's release and GitHub Action infrastructure: malicious Trivy releases/images were published and
      version tags of Trivy GitHub Actions were repointed to malicious code. Pipelines that ran those tags executed credential-stealing code.
      The campaign was attributed to a group tracked as "TeamPCP" and was part of a wider wave of attacks on developer tooling and packages.
WHY IT WORKED: many pipelines referenced actions by a mutable TAG (e.g., @v0.x), auto-updated tools, and gave the scanning job broad secrets.
WHAT TO DO (lessons):
  1. Pin Actions/tools/images by immutable commit SHA or digest; update deliberately via reviewed PRs (Dependabot/Renovate).
  2. Verify checksums/signatures (cosign) of downloaded tools; mirror and scan your own copies.
  3. Give each job the MINIMUM secrets/permissions; a scanner job should not hold cloud-admin or registry-push secrets.
  4. Prefer OIDC short-lived credentials; if exposure is suspected, ROTATE every secret the job could read.
  5. Monitor egress and audit logs; detect unexpected network calls from CI.
  6. Follow vendor advisories (this lab's install script pins versions that the advisory lists as unaffected; always re-check before bumping).
IRONY LESSON: security tools are software too: they are part of your attack surface.
```

---

# 2️⃣0️⃣ FINDINGS TRIAGE WORKFLOW 🧭

```
Finding appears (PR comment/report)
   ├─ Is it a SECRET?            → revoke/rotate NOW → remove from code → add secret manager → check history/logs/access
   ├─ Is it exploitable HERE?    (reachable code, exposed service, KEV/EPSS high?)
   │      yes → fix now (upgrade/patch/code change) → rerun pipeline
   │      no  → document (VEX/suppression with reason, owner, expiry)
   ├─ Fix available?             yes → upgrade ; no → mitigate (WAF rule, config, isolate) + track
   └─ Record: ticket, severity, SLA, owner ; report metrics (age, MTTR-fix)
```

---

# 2️⃣1️⃣ COMMON MISTAKES 🚨

| Mistake | Impact | Fix |
|---|---|---|
| Actions/images referenced by mutable tag | Supply-chain compromise | Pin SHA/digest |
| Secrets exposed to PR builds from forks | Secret theft | No secrets on untrusted PRs; approvals |
| Pipeline runs as cloud admin | Total compromise | Per-job least-privilege roles via OIDC |
| Scanners non-blocking forever | Findings ignored | Gate new critical/high; track metrics |
| Same Jenkins agent for PRs and prod deploy | Lateral movement | Separate trust zones |
| Echoing secrets / double-quoted secret interpolation | Leaks in logs | `withCredentials`, single quotes, no echo |
| Never updating Jenkins/plugins | Known exploits | Patch cadence |
| Scanning once at build time | New CVEs missed | Scheduled rescans of images in the registry |
| No review for pipeline-config changes | Poisoned pipeline | CODEOWNERS + review for Jenkinsfile/workflows |
| Trusting scanner output blindly | False sense of security | Combine tools, review, threat model, pen-test |

---

# 2️⃣2️⃣ EXAM ANSWER TEMPLATE ✍️

**Q. Explain how to secure a CI/CD pipeline using DevSecOps principles.**

```
1. Intro: pipelines are high-value targets (secrets + production access); secure the pipeline AND its outputs.
2. Risks: OWASP CI/CD Top 10 (flow control, IAM, dependency abuse, poisoned pipeline execution, credentials, third-party services, artifact integrity...).
3. Diagram: commit → pre-commit → secrets scan → SAST → SCA/SBOM → IaC/Dockerfile → build → image scan → DAST → sign → policy → deploy → runtime.
4. Table: stage, control, tool, gate.
5. Pipeline hardening: Jenkins (RBAC, agents, credentials, patching), GitHub (branch protection, SHA pinning, OIDC, least-privilege token).
6. Artifact integrity: checksums, cosign signing, provenance (SLSA), SBOM.
7. Secrets handling and quality gates (fail on critical/high with fix, secrets).
8. Example incident (SolarWinds/Codecov/Trivy 2026) and conclusion.
```

---

# 2️⃣3️⃣ VIVA QUESTIONS (PART 2) 🎯

**Q1. Why is the CI/CD pipeline a high-value target?** It holds secrets, builds what you ship and has deploy rights, so compromising it compromises production and the supply chain.

**Q2. Name some OWASP CI/CD Top 10 risks.** Insufficient flow control, inadequate IAM, dependency chain abuse, poisoned pipeline execution, insufficient PBAC, credential hygiene, insecure system configuration, ungoverned third-party services, artifact integrity validation, insufficient logging.

**Q3. What is Poisoned Pipeline Execution?** An attacker alters pipeline configuration or code the pipeline runs (e.g., through a malicious pull request) to execute commands with the pipeline's privileges.

**Q4. List security stages in a pipeline and a tool for each.** Secrets (gitleaks), SAST (Bandit), SCA (pip-audit), IaC (Checkov), Dockerfile (Hadolint), image (Trivy), DAST (ZAP), signing (cosign).

**Q5. What is a quality gate?** A check that returns a non-zero exit code on policy violation so the pipeline stops before deployment.

**Q6. What is an SBOM and why use it?** A machine-readable inventory of software components (CycloneDX/SPDX) enabling fast impact analysis for new vulnerabilities and compliance.

**Q7. How do you secure secrets in pipelines?** Use secret stores/managers, inject at runtime, mask logs, avoid ENV/ARG in images, prefer short-lived OIDC credentials, rotate.

**Q8. Why pin GitHub Actions to a commit SHA?** Tags are mutable; attackers can repoint them to malicious code; a full SHA is immutable.

**Q9. What is OIDC in CI/CD?** Federated identity letting the pipeline obtain short-lived cloud credentials by proving its identity, avoiding stored static keys.

**Q10. How do you harden Jenkins?** SSO+MFA, role-based access, zero executors on controller, ephemeral agents, HTTPS/restricted access, patching plugins, credentials store, script security, audit logging, backups.

**Q11. What does cosign do?** Signs and verifies container images/artifacts (Sigstore), enabling deploy-time verification.

**Q12. What is SLSA?** A framework of levels for build integrity and provenance of software artifacts.

**Q13. SAST vs SCA vs secrets scanning?** SAST analyzes your code, SCA checks third-party dependencies, secrets scanning finds credentials in code/history.

**Q14. A secret was committed and then deleted. Is it safe?** No; it remains in Git history and may be cloned; revoke and rotate it immediately.

**Q15. What lesson does the 2026 Trivy compromise teach?** Security tools and actions are part of the supply chain: pin by digest/SHA, verify signatures, limit secrets per job and rotate on exposure.

---

# 🧠 PART 2 MASTER SHEET

```
PIPELINE = crown jewel (secrets + build + deploy) ; secure the pipeline AND its outputs
OWASP CI/CD TOP 10: Flow control · IAM · Dependency chain abuse · Poisoned pipeline execution · PBAC · Credential hygiene · Insecure config · 3rd-party services · Artifact integrity · Logging
BLUEPRINT: pre-commit → secrets (gitleaks) → SAST (Bandit/Semgrep/SonarQube/CodeQL) → SCA+SBOM (pip-audit/Snyk/Dependency-Check; CycloneDX/SPDX) → IaC+Dockerfile (Checkov/Hadolint)
           → build → image scan (Trivy) → DAST (ZAP) → sign/attest (cosign, SLSA) → policy (Kyverno/OPA) → deploy → runtime (Falco)
GATES: non-zero exit stops pipeline ; block secrets, critical/high WITH fix, critical IaC, unsigned ; ticket the rest ; suppress with owner+expiry
TESTED: vulnerable demo FAILS every gate, secure demo PASSES (gitleaks, bandit -ll -ii, pip-audit, checkov, hadolint)
INTEGRITY: verify checksums ; pin by digest/SHA ; cosign sign+verify ; provenance ; immutable artifacts
JENKINS: SSO+MFA, RBAC, 0 controller executors, ephemeral agents, HTTPS, patch plugins, credentials store + withCredentials, script security, audit, backups
GITHUB: branch protection, CODEOWNERS, SHA-pinned actions, least-privilege GITHUB_TOKEN, OIDC, no secrets for fork PRs, ephemeral runners, secret scanning + push protection
SECRETS: never in code/images/logs ; runtime injection ; OIDC ; rotation ; BuildKit secrets ; removed secret still in history → ROTATE
CASES: SolarWinds (build), Codecov (CI script), tj-actions 2025 (tag), Trivy 2026 (tool/action supply chain)
```

---

## 🫡 PART 2 STATUS

You can now explain and build a secure CI/CD pipeline: OWASP CI/CD risks, stage-by-stage tools and gates (tested), artifact signing and SBOMs, Jenkins and GitHub hardening, secrets handling and the lessons of recent supply-chain attacks.

**STOP here.** Next up:

> **PART 3 — Cloud Security + IAM (shared responsibility, IAM policies/roles/MFA, boundaries, detection services, Azure comparison) 🔐**
