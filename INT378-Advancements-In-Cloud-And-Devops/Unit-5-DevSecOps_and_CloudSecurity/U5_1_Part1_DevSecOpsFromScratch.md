# 🟢 UNIT V — PART 1: DevSecOps FROM ABSOLUTE SCRATCH

> **Covered in this document:** Unit V roadmap → why security is a delivery problem (speed without security = fast breaches) → security fundamentals (CIA triad, assets, threats, vulnerabilities, risk, attack surface, attackers, common attacks) → **DevOps vs DevSecOps** → **DevSecOps principles** (shift left, automation, least privilege, defense in depth, zero trust, shared responsibility, security as code) → the **Secure SDLC** → **threat modeling (STRIDE)** → **OWASP Top 10:2025** → **types of security testing** (SAST, DAST, IAST, SCA, secrets, IaC, container, pen-test) → **vulnerability management** (CVE, CVSS, EPSS, KEV, triage, SLAs) → **supply-chain security basics** → **compliance and frameworks** (NIST CSF, ISO 27001, SOC 2, CIS, GDPR, India's DPDP Act) → **real incidents and lessons** (SolarWinds, Codecov, Log4Shell, Capital One, Uber, CircleCI, xz, tj-actions, Trivy 2026) → DevSecOps culture, roles and metrics → maturity model → common mistakes → a tested hands-on teaser → viva → master sheet.

---

Absolutely mate. 😤🔥 Sorry for the wait; here is Unit V, built the same way as Units I-IV (scratch → concept → diagram → code → dry run → viva).

Your Unit V syllabus is:

> **DevSecOps and Cloud Security:** Securing CI/CD pipelines through DevSecOps principles, cloud security measures like IAM, Kubernetes security and container security, secrets and key management, and emerging trends in DevOps security.

Practicals attached to this unit:

```
Practical 2 → Create IAM users, groups, roles and custom policies in AWS. Configure MFA, assign least-privilege permissions,
              test role assumption, and verify authentication and authorization using Role-Based Access Control (RBAC)
Practical 7 → Integrate DevSecOps practices into a Jenkins pipeline: source code analysis, Docker image vulnerability scanning,
              securely managing application secrets, and generating security assessment reports
```

---

# 🚀 UNIT V — ROADMAP

```
PART 1 — DevSecOps from Absolute Scratch ⭐                                  (this file)
PART 2 — Securing CI/CD Pipelines (threats, secure stages, Jenkins/GitHub hardening, signing, SBOM) 🔥
PART 3 — Cloud Security + IAM (shared responsibility, policies, roles, MFA, boundaries, detection services) 🔐
PART 4 — Container Security (image, build, runtime, scanning, Falco) 🐳
PART 5 — Kubernetes Security (RBAC, Pod Security, NetworkPolicy, admission, secrets, runtime) ☸️
PART 6 — Secrets and Key Management (Secrets Manager, KMS, Vault, rotation, OIDC, TLS) 🗝️
PART 7 — Emerging Trends in DevOps Security (SBOM/SLSA/Sigstore, zero trust, AI security, post-quantum, regulation) 🔮
PART 8 — Practical Lab Guide (Practical 2: IAM + Practical 7: Jenkins DevSecOps pipeline) 🧪

🏆 GRAND CONSOLIDATION — revision, tables, 30 viva Qs, traps, master sheet
```

---

# 1️⃣ WHY SECURITY IS A DELIVERY PROBLEM 🛡️

## 1.1 The story so far

```
Unit I   → you run workloads in the cloud and in containers
Unit II  → you define them as code
Unit III → a pipeline ships changes many times a day
Unit IV  → you watch them in production
Unit V   → ...and every one of those layers can be ATTACKED
```

Speed analogy 🚗: a faster car needs better brakes and seat belts. CI/CD makes you **faster**; DevSecOps makes sure you are **faster safely**.

## 1.2 The old way vs the DevSecOps way

```
OLD:  Dev builds → Ops deploys → Security audits at the END ("security gate")
      → findings arrive after months of work → expensive fixes, delayed releases, tension between teams

NEW:  Security is part of EVERY stage, automated, owned by everyone
      plan → code → build → test → release → deploy → operate → monitor     (security checks at each step)
```

**Cost of a defect rises sharply the later it is found** (a typo-level fix at coding time can become a major incident and recovery project in production).

---

# 2️⃣ SECURITY FUNDAMENTALS (THE VOCABULARY) 📖

## 2.1 The CIA triad ⭐⭐⭐

| Goal | Meaning | Example attack | Example control |
|---|---|---|---|
| **Confidentiality** | Only authorized parties can read data | Data breach, leaked secrets | Encryption, IAM, access control |
| **Integrity** | Data/code can't be altered without detection | Tampered build artifact, SQL injection changing records | Hashing, signing, checksums, code review |
| **Availability** | Systems work when needed | DDoS, ransomware | Redundancy, autoscaling, backups, WAF/DDoS protection |

Extra "A"s: **Authentication** (who are you?), **Authorization** (what may you do?), **Accountability/Non-repudiation** (who did what, provably: logs).

## 2.2 Core terms ⭐

| Term | Meaning | Example |
|---|---|---|
| **Asset** | Anything valuable | Customer data, source code, cloud account |
| **Vulnerability** | A weakness | Outdated library with a known flaw; open port |
| **Threat** | Potential danger/actor | Criminal group, malicious insider |
| **Exploit** | Code/technique that abuses a vulnerability | Public proof-of-concept |
| **Risk** | Likelihood × impact of a threat exploiting a vulnerability | "High chance + high impact = high risk" |
| **Attack surface** | All the points an attacker can try | Public endpoints, APIs, dependencies, CI/CD, cloud consoles |
| **Attack vector** | The path used | Phishing, stolen token, vulnerable dependency |
| **Zero-day** | Vulnerability with no fix yet | |
| **CVE** | Public ID of a vulnerability (CVE-2021-44228) | |
| **Control/Mitigation** | Measure that reduces risk | Patch, MFA, firewall |
| **Defense in depth** | Multiple layers of controls | Network + IAM + app + data encryption + monitoring |

```
RISK = THREAT × VULNERABILITY × IMPACT
Reduce risk by removing vulnerabilities, blocking threats, and limiting impact (blast radius).
```

## 2.3 Common attack types (know these for exams) ⚔️

| Attack | What happens | Typical defense |
|---|---|---|
| **SQL injection** | Untrusted input changes a database query | Parameterized queries, input validation |
| **XSS (cross-site scripting)** | Malicious script runs in a victim's browser | Output encoding, CSP |
| **CSRF** | Forged request using the user's session | Anti-CSRF tokens, SameSite cookies |
| **SSRF** | Server tricked into calling internal/cloud-metadata URLs | Allow-lists, IMDSv2, network egress rules |
| **Command injection** | Input reaches a shell | Avoid shell, strict validation |
| **Broken access control / IDOR** | User accesses others' data by changing an ID | Server-side authorization checks |
| **Credential stuffing/brute force** | Reused/guessed passwords | MFA, rate limiting, breached-password checks |
| **Phishing/social engineering** | Tricks people into giving access | Training, MFA/passkeys, email security |
| **Malware/ransomware** | Malicious software encrypts/steals data | Patching, EDR, backups, least privilege |
| **DDoS** | Overwhelm availability | CDN/WAF/Shield, autoscaling |
| **Supply-chain attack** | Compromise a dependency/tool/vendor | SCA, signing, SBOM, pinning, review |
| **Man-in-the-middle** | Intercept traffic | TLS everywhere, certificate validation |
| **Privilege escalation** | Gain more rights than allowed | Least privilege, patching, boundaries |
| **Insider threat** | Misuse by trusted people | Least privilege, audit logs, separation of duties |

---

# 3️⃣ DevOps vs DevSecOps ⭐⭐⭐

> **DevSecOps** = **Development + Security + Operations**: integrating security **practices, tools and responsibility** into every phase of the DevOps lifecycle, automated and continuous, instead of a late, separate security review.

| | Traditional security | DevOps (without security) | **DevSecOps** |
|---|---|---|---|
| When security happens | At the end (audit/pen-test before release) | Often forgotten | **Continuously, from the first commit** |
| Who owns it | Security team only | Nobody clearly | **Everyone (shared responsibility)** with security as enabler |
| Speed | Slows releases | Fast but risky | **Fast and secure** (automation) |
| Feedback | Weeks later, PDF reports | None | **Minutes: in the IDE/PR/pipeline** |
| Approach | Gatekeeping | Ignore | **Guardrails + paved roads** |
| Tools | Manual scans | — | **Automated SAST/DAST/SCA/secrets/IaC/container in CI/CD** |

```
        PLAN ─ CODE ─ BUILD ─ TEST ─ RELEASE ─ DEPLOY ─ OPERATE ─ MONITOR
         │      │      │       │       │         │         │         │
   threat    IDE    SAST     DAST    sign/    IaC &     runtime   SIEM,
   modeling  hooks  SCA      IAST    SBOM     policy    protection detection,
   req.     secrets container pen-    approve  gates     (Falco,   incident
            scan    scan     tests                      WAF)      response
```

---

# 4️⃣ DevSecOps PRINCIPLES ⭐⭐

| Principle | Meaning | Example |
|---|---|---|
| **Shift left** | Find/fix issues as early as possible | Pre-commit secret scan, SAST on every PR |
| **Shift right** | Also protect and observe in production | Runtime protection, anomaly detection, red-team exercises |
| **Automate everything** | Repeatable security checks in the pipeline | Gitleaks, Bandit, Trivy as pipeline stages |
| **Security as code** | Policies, IaC, pipeline config under version control, reviewed | OPA/Kyverno policies, IAM in Terraform |
| **Least privilege** | Minimum access needed, for minimum time | Narrow IAM policies, short-lived credentials |
| **Defense in depth** | Layers so one failure isn't fatal | WAF + auth + validation + encryption + monitoring |
| **Zero trust** | "Never trust, always verify"; no implicit trust from network location | MFA, mTLS, per-request authorization |
| **Shared responsibility** | Cloud provider secures the cloud; you secure what you put in it (Unit I) | You configure IAM, data, OS, apps |
| **Immutable infrastructure** | Replace instead of patching in place | New image per release |
| **Continuous monitoring and feedback** | Telemetry drives improvement (Unit IV) | Security alerts → backlog → fix |
| **Collaboration and culture** | Security champions, blameless learning | Developers + security pair on threat models |
| **Compliance as code** | Evidence from pipelines | Policy checks, audit logs, reports |
| **Fail fast, fail safe** | Gates block risky changes; secure defaults | Break the build on critical findings |

---

# 5️⃣ THE SECURE SDLC ⭐⭐

| Phase | Security activities | Outputs/tools |
|---|---|---|
| **Plan/Requirements** | Security requirements, abuse cases, compliance needs, data classification | Security user stories ("As an attacker, I try...") |
| **Design** | **Threat modeling**, secure architecture, least-privilege design | STRIDE diagrams, OWASP Threat Dragon |
| **Code** | Secure coding standards, pre-commit hooks, IDE plugins, peer review | gitleaks, Bandit, Semgrep, linters |
| **Build** | SAST, SCA, secrets scan, dependency pinning, SBOM | pip-audit, OWASP Dependency-Check, Snyk, syft |
| **Test** | DAST, IAST, fuzzing, security unit tests, API security tests | OWASP ZAP, Burp, schemathesis |
| **Package/Release** | Image scan, IaC scan, signing, provenance | Trivy, Checkov, cosign |
| **Deploy** | Policy gates, secrets injection, least-privilege deploy roles, approvals | OPA/Kyverno, Vault/Secrets Manager |
| **Operate/Monitor** | Runtime detection, logging, patching, incident response, backups | Falco, GuardDuty, SIEM, Prometheus (Unit IV) |
| **Retire** | Data deletion, key revocation, decommissioning | |

---

# 6️⃣ THREAT MODELING AND STRIDE ⭐⭐

> **Threat modeling** = systematically asking **"What are we building? What can go wrong? What will we do about it? Did we do a good job?"** before and during development.

## 6.1 Steps

```
1. Draw the system: data flow diagram (users, services, data stores, trust boundaries)
2. Identify threats at each element and boundary (STRIDE)
3. Rate risk (likelihood × impact; DREAD/CVSS-like)
4. Decide mitigations (reduce / avoid / transfer / accept)
5. Validate and keep updating when the design changes
```

## 6.2 STRIDE ⭐⭐⭐ (memorize)

| Letter | Threat | Violates | Example | Mitigation |
|---|---|---|---|---|
| **S** | **Spoofing** identity | Authentication | Using stolen token | MFA, strong auth, mTLS |
| **T** | **Tampering** with data/code | Integrity | Modified artifact, altered request | Signing, hashing, validation |
| **R** | **Repudiation** (denying actions) | Non-repudiation | No audit trail | Logging, audit trails, timestamps |
| **I** | **Information disclosure** | Confidentiality | Secrets in logs, public bucket | Encryption, access control, secret management |
| **D** | **Denial of service** | Availability | Flooding an API | Rate limiting, autoscaling, WAF |
| **E** | **Elevation of privilege** | Authorization | Normal user becomes admin | Least privilege, input validation, patching |

Tiny example (the Flask CI/CD app from Unit III): *Spoofing:* attacker calls `/admin` without login → require auth. *Tampering:* attacker modifies Docker image in registry → image signing. *Info disclosure:* DB password in source → secrets manager. *DoS:* flood `/slow` → rate limit. *EoP:* container runs as root → non-root user (Part 4).

---

# 7️⃣ OWASP TOP 10:2025 ⭐⭐⭐

OWASP (Open Worldwide Application Security Project) publishes the most-cited list of web application risks. The **2025 edition** (released late 2025) is:

| # | Category (2025) | Plain meaning |
|---|---|---|
| **A01** | **Broken Access Control** | Users can act outside their permissions (includes SSRF now) |
| **A02** | **Security Misconfiguration** | Insecure defaults, open services, verbose errors |
| **A03** | **Software Supply Chain Failures** | Compromised/vulnerable dependencies, build systems, distribution |
| **A04** | **Cryptographic Failures** | Weak/no encryption, bad key handling |
| **A05** | **Injection** | SQL/OS/LDAP/XSS-style injection |
| **A06** | **Insecure Design** | Missing threat modeling/secure design patterns |
| **A07** | **Authentication Failures** | Weak login, session handling, credential stuffing |
| **A08** | **Software or Data Integrity Failures** | Unsigned updates, insecure CI/CD, deserialization |
| **A09** | **Security Logging & Alerting Failures** | Can't detect/respond (links to Unit IV) |
| **A10** | **Mishandling of Exceptional Conditions** | Poor error handling that causes failures/leaks |

Compared with the **2021** list: Supply-chain risk moved up and became its own category (A03), SSRF was folded into A01, and a new category for exceptional-condition handling was added. (If your syllabus book still shows the 2021 list, mention both: *"OWASP Top 10:2021 had Injection at A03 and Insecure Design at A04; the 2025 edition reorganized it."*)

Other OWASP lists to know: **OWASP API Security Top 10**, **OWASP Top 10 CI/CD Security Risks** (Part 2), **OWASP Kubernetes Top 10**, **OWASP LLM Top 10** (Part 7), **OWASP ASVS** (verification standard), **OWASP SAMM / DSOMM** (maturity models).

---

# 8️⃣ TYPES OF SECURITY TESTING ⭐⭐⭐ (THE TOOLBOX)

| Type | Full name | What it tests | When | Examples |
|---|---|---|---|---|
| **SAST** | Static Application Security Testing | **Source code** without running it (white-box) | Commit/PR/build | **Bandit**, Semgrep, SonarQube, CodeQL |
| **SCA** | Software Composition Analysis | **Third-party dependencies** and licenses | Build | **pip-audit**, OWASP Dependency-Check, Snyk, npm audit, Trivy |
| **Secrets scanning** | | Hard-coded credentials in code/history | Pre-commit + CI | **gitleaks**, TruffleHog, detect-secrets |
| **IaC scanning** | | Misconfigurations in Terraform/CloudFormation/K8s/Dockerfile | PR/build | **Checkov**, Trivy config, tfsec, KICS, Hadolint (Dockerfile) |
| **Container image scanning** | | OS packages + libs in images, secrets, misconfig | After build, in registry | **Trivy**, Grype, Docker Scout, Clair |
| **DAST** | Dynamic Application Security Testing | **Running app** from outside (black-box) | Staging | **OWASP ZAP**, Burp Suite, Nikto |
| **IAST** | Interactive AST | Instrumented running app during tests (grey-box) | QA | Contrast, Seeker |
| **Fuzzing** | | Random/malformed inputs to find crashes | Test | AFL++, OSS-Fuzz, Jazzer |
| **Pen-test / red team** | | Human experts simulate attackers | Periodic | Manual + tools |
| **Runtime protection (RASP/CWPP)** | | Attacks in production | Operate | Falco, cloud workload protection |
| **Cloud posture (CSPM)** | | Misconfigured cloud accounts | Continuous | Prowler, ScoutSuite, Security Hub |
| **Compliance scanning** | | Benchmarks (CIS) | Continuous | kube-bench, Docker Bench, Inspec |

```
SAST = "read the code"   SCA = "check the ingredients"   DAST = "attack the running app"   IaC/Container = "check the blueprint and the box"
```

## 8.1 SAST vs DAST ⭐ (classic viva)

| | SAST | DAST |
|---|---|---|
| View | White-box (code) | Black-box (running app) |
| When | Early (no deployment needed) | Later (needs running app) |
| Finds | Injection patterns, hard-coded secrets, insecure functions | Runtime issues: auth flaws, misconfig, server issues |
| False positives | More | Fewer, but misses code paths |
| Coverage | All code paths (in theory) | Only what it can reach/crawl |
| Speed | Fast | Slower |

Use **both** (plus SCA and secrets scanning).

---

# 9️⃣ VULNERABILITY MANAGEMENT ⭐⭐

## 9.1 Identifiers and scores

| Item | Meaning |
|---|---|
| **CVE** | Common Vulnerabilities and Exposures: public ID (`CVE-2021-44228`) |
| **CWE** | Common Weakness Enumeration: weakness type (`CWE-89` SQL injection) |
| **CVSS** | Common Vulnerability Scoring System: severity 0.0-10.0 (**Low 0.1-3.9, Medium 4.0-6.9, High 7.0-8.9, Critical 9.0-10.0**) |
| **EPSS** | Exploit Prediction Scoring System: probability a CVE will be exploited soon |
| **KEV** | CISA **Known Exploited Vulnerabilities** catalog: confirmed exploited in the wild (fix first!) |
| **VEX** | Vulnerability Exploitability eXchange: statement whether a CVE actually affects your product |
| **Advisory databases** | NVD, OSV, GitHub Advisory DB, vendor advisories |

## 9.2 Triage: don't just sort by CVSS

```
Prioritize using: exploited in the wild (KEV/EPSS)  +  reachable in your code/exposed to the internet
                  +  severity (CVSS)  +  business criticality of the asset  +  availability of a fix
```

Typical remediation SLAs (examples; set your own): **Critical 7 days, High 30 days, Medium 90 days, Low backlog**, faster for KEV-listed items.

## 9.3 Handling findings in a pipeline

| Action | When |
|---|---|
| **Fail the build** | New Critical/High with a fix, secrets found, IaC critical misconfig |
| **Warn / ticket** | Medium/Low, no fix available |
| **Suppress with justification and expiry** | False positive or accepted risk (`.trivyignore`, `# nosec` with comment, VEX) |
| **Track as debt** | Link to Unit III technical-debt management |

---

# 🔟 SUPPLY-CHAIN SECURITY BASICS ⭐⭐ (A03 in OWASP 2025)

> Modern apps are mostly **other people's code**: dependencies, base images, build tools, CI actions. Attackers target these because one compromise reaches thousands of victims.

```
SOURCE ──▶ BUILD SYSTEM ──▶ DEPENDENCIES ──▶ ARTIFACT/REGISTRY ──▶ DEPLOY ──▶ RUN
 (code)    (CI/CD, runners)  (npm/PyPI/Maven)  (images, packages)   (IaC, K8s)
   Each arrow is an attack path.
```

| Threat | Example | Defense |
|---|---|---|
| Vulnerable dependency | Log4Shell | SCA, patching, SBOM |
| Malicious package (typosquatting, dependency confusion, hijacked maintainer) | Fake `reqeusts` package | Lockfiles, hash pinning, private registries, review |
| Compromised build/CI | Backdoored build tool/action | Pin by commit SHA, least privilege, ephemeral runners, verify signatures |
| Tampered artifact | Image swapped in registry | Sign images, verify provenance, immutable tags/digests |
| Compromised maintainer account | Stolen publish token | MFA/passkeys, trusted publishing (OIDC), short-lived tokens |

Key practices (details in Parts 2 and 7): **SBOM** (list of ingredients), **pin versions and checksums**, **sign and verify** (Sigstore cosign), **SLSA** provenance levels, **minimal base images**, **private mirrors**, **review tool upgrades**.

---

# 1️⃣1️⃣ COMPLIANCE AND FRAMEWORKS 📜

| Framework/Regulation | Focus |
|---|---|
| **NIST Cybersecurity Framework (CSF 2.0)** | Govern, Identify, Protect, Detect, Respond, Recover |
| **NIST SSDF (SP 800-218)** | Secure Software Development Framework (practices for producers) |
| **ISO/IEC 27001** | Information Security Management System (ISMS) certification |
| **SOC 2** | Service-organization controls (security, availability, confidentiality...) |
| **CIS Benchmarks / CIS Controls** | Hardening guides (OS, Docker, Kubernetes, AWS) |
| **PCI DSS** | Payment card data |
| **HIPAA** | Health data (US) |
| **GDPR** (EU) and **DPDP Act 2023** (India) | Personal data protection, breach notification, consent |
| **EU NIS2 / Cyber Resilience Act (CRA)** | Cyber obligations for organizations and for products with digital elements (phased dates; check current timelines) |
| **US Executive Order 14028 / CISA Secure by Design** | Software supply-chain and SBOM expectations |

**Compliance as code:** pipelines produce **evidence** (scan reports, approvals, audit logs) automatically; policies (OPA/Kyverno/Config rules) enforce controls continuously. Compliance ≠ security, but good security makes compliance easier.

---

# 1️⃣2️⃣ REAL INCIDENTS AND LESSONS 📰 ⭐ (GREAT FOR CASE-STUDY ANSWERS)

(Summaries are simplified; details come from public reports. Present as "reported/publicly documented".)

| Incident | What happened (short) | Lesson |
|---|---|---|
| **SolarWinds (2020)** | Attackers compromised the vendor's **build process** and shipped a backdoored update to thousands of customers | Secure the **build system**; verify artifacts; supply-chain trust |
| **Codecov (2021)** | A modified uploader script in CI exfiltrated environment variables (secrets) from customers' pipelines | Don't expose secrets to untrusted scripts; verify checksums; least-privilege CI credentials |
| **Log4Shell (2021)** | Critical remote code execution in the Log4j library used everywhere | Know your dependencies (**SBOM**), patch fast, detect exposure |
| **Capital One (2019)** | SSRF + over-permissive IAM role let an attacker read S3 data | **Least-privilege IAM**, SSRF protection, IMDSv2, monitoring |
| **Uber (2022)** | Social engineering of a contractor ("MFA fatigue") + hard-coded admin credentials found in internal scripts gave broad access | Phishing-resistant MFA, **no secrets in code**, segmentation |
| **CircleCI (2023)** | Malware on an engineer's laptop led to stolen session and customer secrets exposure; customers urged to rotate secrets | Rotate secrets, short-lived credentials, endpoint security, OIDC |
| **xz Utils backdoor (2024)** | A long-term, patient maintainer takeover planted a backdoor in a widely used compression library, discovered by luck | Open-source maintainer health, reproducible builds, anomaly detection |
| **tj-actions/changed-files (2025)** | A popular GitHub Action was compromised and leaked secrets from workflow logs | **Pin actions to commit SHA**, restrict permissions, avoid secrets in logs |
| **Trivy / GitHub Actions compromise (March 2026)** | Attackers published malicious Trivy releases and tampered GitHub Action tags in a campaign attributed to a group tracked as TeamPCP, aiming to steal CI secrets | **Even security tools are attack surface**: pin by digest/SHA, verify checksums/signatures, restrict secrets to the jobs that need them, follow the vendor advisory and rotate exposed credentials |

Pattern across all: **credentials + trust in third-party code + powerful CI** = high-value target. That is why Part 2 treats the pipeline itself as critical infrastructure.

---

# 1️⃣3️⃣ CULTURE, ROLES AND METRICS 👥📊

## 13.1 Culture

```
✔ Blameless learning from incidents (Unit III/IV)     ✔ Security CHAMPIONS inside dev teams (train + advocate)
✔ Paved roads: secure templates, base images, shared pipeline libraries make the secure way the EASY way
✔ Developer-friendly tools: fast, accurate, low false positives, results in PRs and IDEs
✔ Security tickets in the same backlog; SLAs; visible dashboards ✔ Regular training, threat modeling workshops, capture-the-flag, game days
✘ "Security says no" → ✔ "Security enables safe yes"
```

## 13.2 Roles

| Role | Responsibility |
|---|---|
| Developers | Secure coding, fix findings, write security tests |
| DevOps/Platform | Secure pipelines, images, infrastructure, secrets handling |
| Security engineers/AppSec | Tooling, policies, threat modeling, triage support |
| SRE/Ops | Detection, response, patching, resilience |
| Security champions | Bridge between teams |
| Leadership/Risk/Compliance | Risk appetite, governance, audits |

## 13.3 Metrics 📊

| Metric | Meaning |
|---|---|
| **Mean time to remediate (MTTR-fix)** by severity | Speed of fixing |
| **Vulnerability age / backlog** | Debt |
| **% builds with security scans; % repos covered** | Adoption |
| **Escaped vulnerabilities** (found in prod vs pipeline) | Shift-left effectiveness |
| **Secrets found/rotated, time to rotate** | Hygiene |
| **False-positive rate** | Tool quality/trust |
| **Pipeline failure rate due to security gates** | Friction |
| **Dependency freshness, % pinned and signed artifacts** | Supply-chain health |
| **Detection and response times (MTTD/MTTR, Unit IV)** | Operations |
| **Training/champion coverage** | Culture |

---

# 1️⃣4️⃣ DevSecOps MATURITY LADDER 🪜

| Level | Description |
|---|---|
| **1. Reactive** | Security at the end; manual audits; secrets in code |
| **2. Basic** | Some scans in CI (non-blocking), shared secrets store, basic IAM hygiene |
| **3. Defined** | Gates on critical findings, secrets scanning, image scanning, IaC scanning, least-privilege roles, SBOMs |
| **4. Managed** | Policy as code, signing/verification, threat modeling, runtime detection, metrics, security champions |
| **5. Optimizing** | Continuous verification (zero trust), provenance (SLAs/SLSA), automated remediation, chaos/purple-team exercises, risk-based prioritization |

Models for self-assessment: **OWASP DSOMM**, **OWASP SAMM**, **BSIMM**.

---

# 1️⃣5️⃣ COMMON MISTAKES 🚨

| Mistake | Impact | Fix |
|---|---|---|
| Buying tools without process | Alert noise, ignored reports | Define gates, owners, SLAs |
| Scanning only at the end | Late, costly fixes | Shift left: IDE + pre-commit + PR |
| Failing builds on every low finding | Developers bypass security | Gate on critical/high with a fix; ticket the rest |
| Treating CVSS as the only priority | Wasted effort | Add exploitability, exposure, asset value |
| Secrets in Git "just for now" | Permanent in history | Secret manager + scanning + rotation |
| Ignoring the pipeline's own security | Pipeline becomes the breach path | Part 2 hardening |
| One-time pen-test as the program | Gaps between tests | Continuous testing |
| No ownership/SLAs for fixes | Endless backlog | Assign owners, track MTTR-fix |
| Over-trusting third-party actions/images | Supply-chain compromise | Pin, verify, minimal images |
| Security without monitoring | No detection | Logging/alerting (Unit IV) |

---

# 1️⃣6️⃣ TESTED HANDS-ON TEASER 🧪 (FROM THE LAB BUNDLE)

The bundle contains an **intentionally vulnerable** Flask app (`demo/vuln`) and a **fixed** one (`demo/secure`). These real tools were run on both:

| Tool (type) | `demo/vuln` | `demo/secure` |
|---|---|---|
| **Bandit** (SAST) | **11 issues** (4 High: SQL injection, command injection with `shell=True`, unsafe YAML, `debug=True`; plus weak MD5, no-timeout/verify=False requests, binding 0.0.0.0, hard-coded passwords) | **0 issues** |
| **gitleaks** (secrets) | **2 leaks** (AWS-style access key and a high-entropy secret key) | none |
| **pip-audit** (SCA) | **dozens of known vulnerabilities** in `flask 0.12.2`, `requests 2.19.0`, `PyYAML 5.3`, `Jinja2 2.10` | **No known vulnerabilities** |
| **Hadolint** (Dockerfile) | Fails (unpinned/ old base, `ADD`, root user, etc.) | Clean |
| **Checkov** (Terraform) | 20 failed / 12 passed checks (public S3 ACL, SSH open to the world, unencrypted public RDS with hard-coded password) | 7 failed / 29 passed |

(Exact finding counts change as vulnerability databases and tool rules update; the pattern, **vulnerable fails, secure passes**, is the lesson.) Full commands and pipeline are in **Part 8**.

---

# 1️⃣7️⃣ EXAM ANSWER TEMPLATE ✍️

**Q. What is DevSecOps? Explain its principles and how it differs from DevOps.**

```
1. Intro: DevSecOps integrates security into every DevOps phase, automated and shared.
2. CIA triad one-liner + why late security fails (cost of fixing late).
3. Comparison table (traditional vs DevOps vs DevSecOps): timing, ownership, speed, feedback, tools.
4. Principles: shift left/right, automation, least privilege, defense in depth, zero trust, security as code, shared responsibility.
5. Pipeline diagram with security tools per stage (secrets, SAST, SCA, IaC, container scan, DAST, signing, runtime monitoring).
6. Benefits (faster fixes, lower cost, compliance evidence) and challenges (culture, false positives, skills).
7. Example incident (SolarWinds/Codecov/Capital One) and conclusion.
```

---

# 1️⃣8️⃣ VIVA QUESTIONS (PART 1) 🎯

**Q1. What is DevSecOps?** Integrating security practices and automated checks into every stage of the DevOps lifecycle with shared responsibility.

**Q2. DevOps vs DevSecOps?** DevOps focuses on speed of delivery; DevSecOps adds continuous, automated security from the first commit so speed and safety go together.

**Q3. What is shift-left security?** Moving security testing earlier in the lifecycle (design, code, pull request) where fixes are cheaper.

**Q4. Explain the CIA triad.** Confidentiality (authorized access only), Integrity (no undetected tampering), Availability (systems usable when needed).

**Q5. Vulnerability vs threat vs risk?** A weakness; a potential danger/actor; the likelihood and impact of a threat exploiting a weakness.

**Q6. What is STRIDE?** Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege: a threat modeling mnemonic.

**Q7. SAST vs DAST vs SCA?** Source-code analysis; testing the running app from outside; checking third-party dependencies for known vulnerabilities.

**Q8. What are CVE, CWE, CVSS, EPSS, KEV?** Vulnerability ID; weakness type; severity score 0-10; exploit probability; catalog of vulnerabilities exploited in the wild.

**Q9. Name OWASP Top 10:2025 items.** Broken Access Control, Security Misconfiguration, Software Supply Chain Failures, Cryptographic Failures, Injection, Insecure Design, Authentication Failures, Software/Data Integrity Failures, Logging & Alerting Failures, Mishandling of Exceptional Conditions.

**Q10. What is defense in depth?** Multiple layered controls so a single failure doesn't cause a breach.

**Q11. What is zero trust?** Never implicitly trust based on network location; authenticate and authorize every request and device.

**Q12. What is a software supply-chain attack? Give an example.** Compromising a dependency, build tool or update channel to reach many victims, e.g., SolarWinds or a compromised GitHub Action.

**Q13. Why not fail the build on every finding?** It causes alert fatigue and bypassing; gate on critical/high with fixes and ticket the rest.

**Q14. What is compliance as code?** Encoding controls as policies/checks in pipelines so evidence and enforcement are automatic.

**Q15. How do you measure DevSecOps success?** Time to remediate, scan coverage, escaped vulnerabilities, secrets rotation time, false-positive rate, dependency freshness.

---

# 🧠 PART 1 MASTER SHEET

```
SECURITY BASICS: CIA (Confidentiality, Integrity, Availability) + AuthN/AuthZ/Accountability ; risk = threat × vulnerability × impact ; attack surface ; defense in depth
DEVSECOPS: security in EVERY phase, automated, shared ; shift left (+ shift right) ; security as code ; least privilege ; zero trust ; shared responsibility ; compliance as code
SECURE SDLC: requirements → design (threat model STRIDE) → code (hooks, SAST) → build (SCA, secrets, SBOM) → test (DAST/IAST) → release (scan, sign) → deploy (policy) → operate (runtime, logs)
STRIDE: Spoofing, Tampering, Repudiation, Info disclosure, DoS, Elevation of privilege
OWASP Top 10:2025: A01 Broken Access Control · A02 Misconfiguration · A03 Supply Chain Failures · A04 Crypto Failures · A05 Injection · A06 Insecure Design ·
                    A07 Auth Failures · A08 Integrity Failures · A09 Logging/Alerting Failures · A10 Exceptional Conditions
TESTING: SAST (Bandit/Semgrep/CodeQL) | SCA (pip-audit/Snyk/Dependency-Check) | Secrets (gitleaks) | IaC (Checkov/Hadolint) | Container (Trivy) | DAST (ZAP) | IAST | fuzz | pen-test
VULN MGMT: CVE/CWE/CVSS(0-10)/EPSS/KEV/VEX ; prioritize by exploitability + exposure + asset value ; gate Critical/High with fix ; suppress with expiry
SUPPLY CHAIN: SBOM, pin + verify, sign (cosign), SLSA provenance, minimal images, least-privilege CI ; incidents: SolarWinds, Codecov, Log4Shell, xz, tj-actions, Trivy 2026
CULTURE: champions, paved roads, blameless ; METRICS: fix time, coverage, escapes, secrets rotation, false positives ; MATURITY: reactive → basic → defined → managed → optimizing
```

---

## 🫡 PART 1 STATUS

You now understand why DevSecOps exists, the security vocabulary, STRIDE, OWASP Top 10:2025, the testing toolbox, vulnerability management, supply-chain basics, compliance and real incidents.

**STOP here.** Next up:

> **PART 2 — Securing CI/CD Pipelines (threats, secure pipeline stages, Jenkins/GitHub hardening, signing, SBOM, gates) 🔥**
