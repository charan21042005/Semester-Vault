# 🔮 UNIT V — PART 7: EMERGING TRENDS IN DEVOPS SECURITY

> **Covered in this document:** how to answer a "trends" question (trend → why → tools → impact) → the **15 big trends**: (1) software supply-chain security (SBOM, VEX, SLSA, Sigstore, trusted publishing, reproducible builds), (2) pipeline and tooling hardening after the 2025-2026 attacks, (3) zero trust and workload identity (SPIFFE/SPIRE), (4) phishing-resistant authentication (passkeys, FIDO2) and identity threat detection, (5) policy as code and guardrails everywhere, (6) CNAPP/CSPM/CIEM/ASPM unified platforms, (7) eBPF-based runtime security, (8) risk-based prioritization (reachability, EPSS, KEV, CTEM) instead of "scan everything", (9) AI-assisted development and its security risks, (10) securing AI/LLM systems (OWASP Top 10 for LLM applications, agents, MCP, AI-BOM), (11) AI for defense (triage, auto-remediation, SOC copilots) with guardrails, (12) post-quantum cryptography and crypto-agility, (13) confidential computing and secure enclaves, (14) secure-by-design, memory-safe languages and regulation (EU CRA, NIS2, SSDF, DPDP), (15) platform engineering and "paved road" security, DevSecOps metrics and security chaos engineering → an emerging-tools table → what is changing in Kubernetes and GitHub security → a learning roadmap → exam template → viva → master sheet.

---

Absolutely mate. 😤🔥 Your syllabus ends the unit with **"emerging trends in DevOps security."** Examiners reward answers that are structured (trend → reason → example tool → impact) and honest that this field changes fast.

⚠️ **Accuracy note:** vendors, standards dates and product names change quickly. This file is checked to late 2026; in exams give the **ideas and categories** and use phrases like "increasingly" or "as of 2026". Where dates matter, they are marked "check the current schedule".

---

# 1️⃣ HOW TO ANSWER A "TRENDS" QUESTION 🧭

```
TREND  →  WHY it is happening (the problem/attack that drove it)  →  EXAMPLE tools/standards  →  IMPACT on DevOps teams
```

Close with two lines: *"DevSecOps is moving from scanning for issues to proving trust (provenance, identity, policy) and from human-driven checks to automated, risk-based and AI-assisted controls, while securing the new AI-era attack surface."*

---

# 2️⃣ TREND 1: SOFTWARE SUPPLY-CHAIN SECURITY ⭐⭐⭐

**Why:** Log4Shell, SolarWinds, xz, tj-actions, npm worms and the 2026 Trivy compromise (Part 1/2) proved attackers target **dependencies, build systems and tools**. OWASP moved supply-chain risk to **A03 (2025)**.

| Practice/Standard | What it is | Tools |
|---|---|---|
| **SBOM** | Machine-readable inventory of components | CycloneDX, SPDX; Syft, Trivy, pip-audit, cdxgen |
| **VEX** | "Is this CVE actually exploitable in our product?" statements to cut noise | OpenVEX, CSAF VEX, vendor VEX |
| **AIBOM / ML-BOM** | Inventory of models, datasets and ML dependencies | CycloneDX ML-BOM, SPDX 3 AI profile |
| **SLSA** (Supply-chain Levels for Software Artifacts) | Levels for build integrity and **provenance** (L1-L3 in v1.x) | SLSA GitHub generator, in-toto attestations |
| **Sigstore** | Keyless signing: **cosign** (sign/verify), **Fulcio** (short-lived certs from OIDC), **Rekor** (transparency log) | cosign, gitsign, policy-controller, Kyverno verifyImages |
| **Artifact attestations** | Signed statements (build provenance, SBOM, scan results) attached to artifacts | GitHub artifact attestations, in-toto, `cosign attest` |
| **Trusted publishing** | Publish packages from CI via **OIDC** instead of long-lived API tokens | PyPI/npm/RubyGems trusted publishing, npm provenance |
| **Reproducible builds** | Same source → bit-identical output, so builds can be independently verified | Bazel, Nix, Debian/Reproducible Builds project |
| **Dependency pinning + cooldowns + mirrors** | Pin hashes, delay adopting brand-new releases, use curated internal registries | Renovate/Dependabot cooldown settings, Artifactory/Nexus/CodeArtifact |
| **Package health/malware analysis** | Detect malicious packages, typosquatting, install scripts | Socket, OSV-Scanner, GUAC, OpenSSF Scorecard |
| **Minimal/hardened images with attestations** | Fewer components, signed, SBOM included | Distroless, Chainguard, Docker Hardened Images, UBI micro |

**Impact:** deploy-time **verification** ("only run images built by our pipeline from this repo") becomes standard; SBOMs become a customer/regulator requirement; "trust but verify" replaces "trust the tag".

Deploy-time enforcement idea (Kyverno `verifyImages`, conceptual):

```yaml
rules:
  - name: verify-signature
    match: { any: [ { resources: { kinds: ["Pod"] } } ] }
    verifyImages:
      - imageReferences: ["registry.example.com/myapp*"]
        attestors:
          - entries:
              - keyless:
                  issuer: https://token.actions.githubusercontent.com
                  subject: https://github.com/myorg/myrepo/.github/workflows/release.yml@refs/heads/main
```

---

# 3️⃣ TREND 2: HARDENING PIPELINES AND SECURITY TOOLS THEMSELVES ⭐⭐

**Why:** attackers moved **up the stack** into CI/CD: compromised Actions (tj-actions, 2025), malicious packages stealing CI tokens (npm worm waves in 2025), and in **March 2026** a campaign tampered with the **Trivy** scanner's releases and GitHub Action tags (Part 2). Security tools run with powerful tokens and are trusted by default.

| Direction | Practice |
|---|---|
| **Immutable references** | Pin Actions/images/tools by **commit SHA or digest**, update via reviewed PRs |
| **Dependency locking for workflows** | GitHub's **2026 Actions security roadmap** (March 2026) announced workflow dependency locking, stronger policy controls (e.g., enforcing pinning/allow-lists), scoped secrets and runner network/egress controls: check what has shipped |
| **Ephemeral, isolated, egress-restricted runners** | Fresh runner per job, deny-by-default outbound traffic with allow-lists |
| **Scoped, short-lived credentials** | OIDC, per-job roles, no org-wide tokens |
| **Verify tools** | Checksums/signatures for downloaded binaries; mirror and scan your own copies |
| **Separate trust zones** | Untrusted PR builds ≠ release pipelines ≠ production deploy |
| **Pipeline detection** | Monitor CI audit logs and runner network calls (Unit IV), alert on new Actions/secrets use |
| **Software "bill of pipelines"** | Inventory of actions, plugins, tools and their versions |

**Impact:** "securing the pipeline" is now a first-class discipline (CI/CD security posture management, OWASP CI/CD Top 10).

---

# 4️⃣ TREND 3: ZERO TRUST AND WORKLOAD IDENTITY ⭐⭐⭐

> **Zero trust** (NIST SP 800-207): **never trust, always verify**: no implicit trust from network location; every request is authenticated, authorized, encrypted and continuously evaluated.

```
OLD "castle and moat":  inside the network = trusted
ZERO TRUST:             identity (user + device + workload) + context (location, risk, posture) + least privilege + micro-segmentation + continuous verification
```

| Pillar | DevOps examples |
|---|---|
| **Identity** | SSO + MFA/passkeys; **workload identity** (IRSA, Pod Identity, Azure/GKE Workload Identity, **SPIFFE/SPIRE** IDs) |
| **Device** | Managed/compliant devices, device posture for developer access |
| **Network** | Micro-segmentation: Kubernetes NetworkPolicy, Cilium, security groups; **service mesh mTLS** (Istio/Linkerd) |
| **Application/Workload** | Per-request authorization (OPA/Cedar/OpenFGA), short-lived tokens |
| **Data** | Classification, encryption, DLP, access logging |
| **Visibility/Automation** | Central logging (Unit IV), automated response |
| **Access** | Identity-aware proxies/ZTNA (AWS Verified Access, Cloudflare Access, Google IAP, Teleport), **just-in-time access** (PIM, Teleport), no standing admin |

Policy languages for fine-grained authorization: **OPA/Rego**, **AWS Cedar** (Verified Permissions), **OpenFGA/Zanzibar-style** relationship-based access control.

**Impact:** VPN-only security is replaced by identity-centric access; internal services authenticate each other; breaches are contained by segmentation.

---

# 5️⃣ TREND 4: PHISHING-RESISTANT AUTH AND IDENTITY THREAT DETECTION 🪪

**Why:** most breaches start with **stolen credentials** or **MFA bypass** (MFA fatigue in the Uber 2022 case, session-token theft, adversary-in-the-middle phishing kits).

| Direction | Details |
|---|---|
| **Passkeys / FIDO2 / WebAuthn** | Public-key credentials bound to the site origin: **phishing-resistant**, no shared secret; required for admins by many organizations |
| **Passwordless + device-bound sessions** | Token binding/DPoP, continuous access evaluation shorten the life of stolen sessions |
| **Number matching / MFA fatigue protection** | Better than simple push approvals; prefer FIDO2 |
| **ITDR (Identity Threat Detection & Response)** | Detect abnormal logins, impossible travel, privilege escalation, rogue OAuth apps/tokens |
| **CIEM (Cloud Infrastructure Entitlement Management)** | Find and shrink excessive cloud permissions (IAM Access Analyzer unused access, vendor CIEM) |
| **Machine identity management** | Inventory and lifecycle of service accounts, API keys, certificates (they outnumber humans) |

**Impact:** admin and developer access moves to hardware keys/passkeys; non-human identities become the main audit focus.

---

# 6️⃣ TREND 5: POLICY AS CODE AND GUARDRAILS EVERYWHERE ⭐⭐

**Why:** manual reviews don't scale at continuous-delivery speed; compliance needs evidence.

```
WRITE the rule once (code) → ENFORCE it in many places → PROVE it with logs/reports
  IaC plan (Conftest/OPA, Checkov, Sentinel)  → CI gates  → Kubernetes admission (Kyverno, Gatekeeper, ValidatingAdmissionPolicy)
  → Cloud guardrails (SCPs, AWS Config, Azure Policy)   → Runtime (Falco rules)   → Compliance evidence (automatic reports)
```

Trends inside this trend: **CEL-based native admission policies** (Kubernetes ValidatingAdmissionPolicy), **policy testing in CI**, **policy exceptions as code with expiry**, **compliance-as-code frameworks** (OSCAL, Inspec, Prowler/Steampipe benchmarks), **GitOps for security policy** (reviewed, versioned, auditable).

**Impact:** "secure by default" paved roads; auditors read pipeline evidence instead of screenshots.

---

# 7️⃣ TREND 6: CNAPP, CSPM, CIEM, ASPM: UNIFIED PLATFORMS ⭐⭐

| Acronym | Meaning | Focus |
|---|---|---|
| **CSPM** | Cloud Security Posture Management | Misconfigurations vs benchmarks (Part 3) |
| **CWPP** | Cloud Workload Protection Platform | VM/container/serverless runtime protection |
| **CIEM** | Cloud Infrastructure Entitlement Mgmt | Over-privileged identities |
| **DSPM** | Data Security Posture Management | Where sensitive data lives and who can reach it |
| **KSPM** | Kubernetes Security Posture Mgmt | Cluster misconfigurations (Part 5) |
| **ASPM** | Application Security Posture Management | Aggregates SAST/SCA/secrets/IaC findings across repos, de-duplicates, prioritizes by context/ownership |
| **CNAPP** | Cloud-Native Application Protection Platform | **Combines** the above from code to cloud with **attack-path analysis** (e.g., "internet-exposed pod with a critical CVE and an admin role → data store") |
| **SIEM/SOAR/XDR** | Detection, orchestration and response | Central operations |

Examples (open-source and commercial): Prowler, Kubescape, Trivy, Steampipe, OpenSSF Scorecard; commercial CNAPP/ASPM suites from major security vendors (names change often; evaluate by capabilities).

**Impact:** fewer disconnected dashboards; findings ranked by **real attack paths** instead of raw counts.

---

# 8️⃣ TREND 7: eBPF-BASED RUNTIME SECURITY AND OBSERVABILITY 🐝

(Unit IV Part 7 introduced eBPF for observability.)

| Use | Tools |
|---|---|
| **Runtime threat detection** | Falco, Tetragon (Cilium), Tracee |
| **Network security/observability** | Cilium, Hubble, Pixie |
| **Enforcement** | Tetragon enforcement, Cilium network policies (identity-based, L7/FQDN) |
| **Cloud workload protection** | GuardDuty Runtime Monitoring, Defender for Containers agents |

Why it's rising: **kernel-level visibility without modifying apps**, low overhead, works across languages and containers; paired with **Kubernetes user namespaces** and sandbox runtimes (gVisor/Kata) for defense in depth. Limits: kernel/version requirements, privileged agents (secure the agent itself), learning curve for rules.

---

# 9️⃣ TREND 8: RISK-BASED PRIORITIZATION: "FIX WHAT MATTERS" ⭐⭐

**Why:** scanners produce thousands of findings; developers ignore noise ("alert fatigue" from Unit IV applies to security too).

```
SHIFT-LEFT everything  →  SHIFT-SMART: prioritize by actual risk
Signals: Exploited in the wild (CISA KEV) · exploit probability (EPSS) · REACHABILITY (is the vulnerable function actually called?) · internet exposure ·
         asset criticality/data sensitivity · identity/privilege context · fix availability · VEX statements
```

| Concept | Meaning |
|---|---|
| **Reachability analysis** | SCA that checks whether your code actually calls the vulnerable function (cuts false positives dramatically) |
| **CTEM** (Continuous Threat Exposure Management) | A cycle: scope → discover → prioritize → validate → mobilize (fix) across code, cloud, identity and attack surface |
| **Exposure management / attack-path graphs** | Link findings into exploit chains |
| **Auto-fix PRs** | Renovate/Dependabot/Snyk/AI-suggested patches with tests |
| **Security SLAs by risk tier** | Faster for KEV/internet-facing/crown-jewel assets |

**Impact:** fewer, better findings; security metrics shift from "number of vulnerabilities" to **time-to-remediate exploitable risk**.

---

# 🔟 TREND 9: AI-ASSISTED DEVELOPMENT AND ITS SECURITY RISKS ⭐⭐⭐

AI coding assistants and agents (Copilot-style tools, chat-based assistants, autonomous coding agents) now write a large share of code in many teams.

## 10.1 Risks

| Risk | Example | Mitigation |
|---|---|---|
| **Insecure generated code** | SQL injection, weak crypto, missing authz checks | Treat AI code as untrusted: review + SAST/SCA/tests on every PR |
| **Hallucinated or typosquatted packages ("slopsquatting")** | Assistant suggests a package name that doesn't exist; attacker registers it with malware | Verify packages exist and are reputable; lockfiles; allow-listed registries; SCA |
| **Secrets in prompts/context** | Developers paste keys/logs/PII into chat tools | Policies, DLP, secret scanning, enterprise tools with data controls |
| **Prompt-injection in repos/issues/docs** | Malicious text in a README/issue instructs an agent to exfiltrate secrets or run commands | Treat all retrieved content as untrusted, constrain tools, human approval for risky actions |
| **Over-privileged coding agents** | Agent has admin tokens, can push to main or run shell | Least privilege, sandboxed ephemeral environments, scoped tokens, protected branches, approvals |
| **License/IP contamination** | Generated code resembling licensed code | Policy + scanning for code snippets/licences |
| **Skill erosion/over-trust** | Developers stop understanding the code | Code review standards, pairing, tests |

## 10.2 Controls checklist ✅

```
✔ Same pipeline gates for AI-written and human-written code (secrets, SAST, SCA, IaC, tests, review)
✔ Agents run in sandboxes with short-lived, narrowly scoped credentials; no production access; network egress allow-lists
✔ Human-in-the-loop approvals for destructive/privileged actions (deploy, delete, secret access, permission changes)
✔ Log agent actions (audit trail) and monitor them (Unit IV observability for AI agents)
✔ Prefer enterprise AI tools with no-training/data-retention guarantees; DLP and prompt redaction
✔ Maintain an allow-list of dependencies/registries; verify new packages
```

---

# 1️⃣1️⃣ TREND 10: SECURING AI/LLM SYSTEMS ⭐⭐⭐

Applications now embed LLMs, RAG (retrieval-augmented generation) and **agents** that call tools. New attack surface:

## 11.1 OWASP Top 10 for LLM Applications (2025 edition) ⭐

| ID | Risk | Meaning |
|---|---|---|
| **LLM01** | **Prompt Injection** | Crafted input (direct or hidden in retrieved content) makes the model ignore instructions or misuse tools |
| **LLM02** | Sensitive Information Disclosure | Model leaks secrets/PII from training data, context or connected systems |
| **LLM03** | Supply Chain | Vulnerable/malicious models, datasets, plugins, packages |
| **LLM04** | Data and Model Poisoning | Tainted training/fine-tuning/RAG data alters behavior |
| **LLM05** | Improper Output Handling | Model output executed/rendered without validation (XSS, SQL, shell) |
| **LLM06** | **Excessive Agency** | Too many permissions/tools/autonomy for the agent |
| **LLM07** | System Prompt Leakage | Hidden instructions or secrets in prompts exposed |
| **LLM08** | Vector and Embedding Weaknesses | RAG store poisoning, cross-tenant leakage |
| **LLM09** | Misinformation | Confident wrong output relied upon |
| **LLM10** | Unbounded Consumption | Cost/DoS via huge prompts, loops, model extraction |

(Check OWASP's GenAI Security Project for the latest list and the companion *Agentic AI* guidance.)

## 11.2 Controls

```
✔ Treat model output as UNTRUSTED input (validate, encode, sandbox before executing or rendering)
✔ Least privilege for tools/agents: scoped credentials, read-only by default, per-action approvals, rate/cost limits
✔ Separate instructions from data; filter/inspect retrieved content; constrain tool use; use allow-listed actions
✔ Secrets never in prompts; retrieve data with the USER's permissions (authorization at retrieval time), not the agent's super-permissions
✔ Model supply chain: signed models, safe serialization formats (avoid arbitrary-code pickles), model/dataset provenance, AIBOM
✔ Guardrails/classifiers for PII, jailbreaks, toxicity; red-teaming (e.g., PyRIT, garak) and evaluation in CI
✔ Monitor prompts, tool calls, cost and anomalies; log securely with privacy controls
✔ Standards/frameworks: NIST AI RMF, ISO/IEC 42001, MITRE ATLAS (adversary tactics for AI), EU AI Act obligations
```

**Impact:** "AI security" joins DevSecOps: pipelines scan prompts, models and agent permissions the way they scan code and containers. **MCP (Model Context Protocol) servers and tool plugins** are a new supply-chain/permission surface: treat them like third-party code with least privilege and review.

---

# 1️⃣2️⃣ TREND 11: AI FOR DEFENSE (WITH GUARDRAILS) 🤖

| Use | Examples | Caution |
|---|---|---|
| **Vulnerability triage and explanation** | Summarize findings, explain exploitability, suggest fixes | Verify; models can be wrong |
| **Auto-remediation PRs** | Dependency upgrades, IaC fixes, patch suggestions with tests | Require review and passing tests |
| **SOC copilots/alert correlation** | Summarize incidents, enrich with context, draft response steps | Keep humans in control |
| **Natural-language queries** | Hunt in logs/cloud inventory | Validate query results |
| **Code review assistants** | Flag risky patterns in PRs | Not a replacement for SAST/review |
| **Anomaly detection/UEBA** | Detect unusual behavior (Unit IV AIOps) | Tune to reduce false positives |
| **Attack-path reasoning** | Prioritize exposures | Explainability |

Also expect **attackers using AI**: more convincing phishing/deepfake voice and video, faster vulnerability discovery, automated exploit development, and malware variation. Defense: phishing-resistant auth, out-of-band verification for sensitive requests, faster patching, behavioral detection, and security awareness updates.

---

# 1️⃣3️⃣ TREND 12: POST-QUANTUM CRYPTOGRAPHY AND CRYPTO-AGILITY ⭐⭐

**Why:** a large fault-tolerant quantum computer could break **RSA, DH and elliptic-curve** cryptography (Shor's algorithm). Adversaries can already **"harvest now, decrypt later"**: record encrypted traffic today for future decryption.

| Fact | Detail |
|---|---|
| **NIST standards (Aug 2024)** | **FIPS 203 ML-KEM** (key encapsulation, from Kyber), **FIPS 204 ML-DSA** (signatures, from Dilithium), **FIPS 205 SLH-DSA** (hash-based signatures, from SPHINCS+); a further code-based KEM (**HQC**) was selected for standardization in 2025 |
| **Symmetric crypto** | AES-256 and SHA-256/384 remain considered safe (Grover's algorithm only halves effective strength) |
| **Hybrid key exchange in TLS** | Combines classical ECDH (X25519) with ML-KEM (e.g., "X25519MLKEM768"); already deployed by major browsers and CDNs: check support in your stack |
| **Migration plan** | 1) **Inventory** cryptography (CBOM: cryptographic bill of materials) 2) prioritize long-lived/sensitive data and long-lived signatures 3) adopt **crypto-agility** (configurable algorithms, short-lived certs) 4) pilot hybrid TLS/SSH/VPN, update libraries (OpenSSL 3.5+ and others support PQC; check versions) 5) track national timelines (e.g., NSA CNSA 2.0, NIST deprecation guidance) |

**Impact for DevOps:** automate certificate/key rotation, avoid hard-coded algorithms, monitor library support, and include cryptography inventory in SBOM/CBOM efforts.

---

# 1️⃣4️⃣ TREND 13: CONFIDENTIAL COMPUTING AND SECURE ENCLAVES 🔒

> **Confidential computing** protects data **in use** (not just at rest/in transit) by running workloads in hardware-based **Trusted Execution Environments (TEEs)** with encrypted memory and **remote attestation**.

| Tech | Notes |
|---|---|
| Intel TDX/SGX, AMD SEV-SNP, ARM CCA | CPU-level TEEs |
| **AWS Nitro Enclaves**, Azure Confidential VMs/containers, Google Confidential VMs/GKE nodes | Cloud offerings |
| **Confidential Containers (CoCo)** | Kubernetes pods in TEEs |
| Use cases | Multi-party analytics, regulated data, key handling, AI model/data protection |

Attestation lets a verifier (e.g., your KMS or Vault) release keys **only to a verified enclave image**: a strong link to key management (Part 6).

---

# 1️⃣5️⃣ TREND 14: SECURE BY DESIGN, MEMORY-SAFE LANGUAGES AND REGULATION ⭐⭐

## 15.1 Secure by design / by default

```
CISA "Secure by Design/Default" principles: vendors take ownership of customer security outcomes, build in secure defaults (MFA on, no default passwords),
publish SBOMs/vulnerability disclosure, reduce entire classes of vulnerabilities (e.g., adopt MEMORY-SAFE languages like Rust, Go, Java, C#, Swift for new code),
and avoid charging extra for basic security features.
```

## 15.2 Regulation and standards shaping DevSecOps (check current dates)

| Regulation/Standard | Why it matters for DevOps |
|---|---|
| **EU Cyber Resilience Act (CRA)** | Cybersecurity requirements for **products with digital elements**; entered into force in Dec 2024 with phased application: **vulnerability/incident reporting obligations from September 2026** and main requirements from **December 2027** (verify the latest timeline): needs SBOMs, vulnerability handling, secure updates |
| **EU NIS2** | Security and incident-reporting duties for essential/important entities, including supply-chain security |
| **NIST SSDF (SP 800-218, v1.1) and EO 14028 / OMB attestations** | Secure development attestations for software sold to US government; SBOM and provenance expectations |
| **PCI DSS 4.0/4.0.1** | Stronger requirements (MFA, scripts, vulnerability management); 4.0 future-dated items became mandatory in 2025 |
| **India DPDP Act 2023 and Rules** | Personal data protection duties: consent, breach notification, security safeguards (check the current implementation phases) |
| **GDPR, HIPAA, SOC 2, ISO 27001/27701/42001** | Data protection, assurance and AI management systems |
| **SEC cyber disclosure rules (US), DORA (EU financial sector)** | Incident disclosure and operational resilience |
| **EU AI Act** | Risk-based obligations for AI systems |

**Impact:** SBOM generation, vulnerability disclosure processes, signed releases and audit-ready pipeline evidence become **legal/commercial requirements**, not optional.

---

# 1️⃣6️⃣ TREND 15: PLATFORM ENGINEERING, PAVED ROADS AND SECURITY CHAOS 🏗️

| Direction | Details |
|---|---|
| **Paved roads / golden paths** | Platform teams provide **secure-by-default templates**: pipeline libraries with all gates, hardened base images, approved Terraform modules, standard K8s policies, so the secure way is the easy way (Unit II/III) |
| **Developer-first security** | Findings in the IDE/PR with fix suggestions, low false positives, SLAs by risk; security champions |
| **Security as a product** | Security teams publish reusable controls with docs/SLAs |
| **Policy + GitOps** | All security config in Git with review and drift detection (Unit II) |
| **DevSecOps metrics** | MTTR-fix for exploitable vulns, % artifacts signed with provenance, % workloads on restricted policies, secret rotation time, scan coverage, DORA + SPACE (Unit III/IV) |
| **Security chaos engineering** | Inject security failures (revoked credentials, blocked egress, misconfigured permissions, simulated compromised pod) to verify detection and response, extending Chaos Monkey ideas (Unit I/IV) |
| **Purple teaming and continuous red teaming** | Offense and defense collaborate; automated attack simulation (Atomic Red Team, Caldera, Stratus Red Team for cloud) |
| **Bug bounty and VDP** | Coordinated vulnerability disclosure; `security.txt` |

---

# 1️⃣7️⃣ WHAT IS CHANGING IN KUBERNETES AND GITHUB SECURITY (CHECKED NOTES) ✅

```
• Kubernetes: PodSecurityPolicy was removed in 1.25 → Pod Security Admission + policy engines; ValidatingAdmissionPolicy (CEL) became GA in 1.30;
  user namespaces support has been maturing (isolating container root from host root); bound/short-lived ServiceAccount tokens are the default.
• Kubernetes ingress-nginx (community) was retired in March 2026 after the 2025 "IngressNightmare" vulnerabilities: migrate to maintained controllers or Gateway API.
• GitHub: March 2026 "Actions security roadmap" (dependency locking for workflows, policy controls such as SHA-pinning enforcement, scoped secrets, runner egress controls);
  artifact attestations, trusted publishing and secret-scanning push protection are mainstream.
• Supply-chain incidents in 2025-2026 (compromised Actions, npm/PyPI worms, the Trivy action/release compromise) accelerated pinning, provenance and egress-control adoption.
```

---

# 1️⃣8️⃣ EMERGING TOOLS CHEAT TABLE 🧰

| Tool / standard | Category | One-line purpose |
|---|---|---|
| **Sigstore (cosign, Fulcio, Rekor)** | Signing | Keyless signing and transparency log |
| **SLSA, in-toto** | Provenance | Build integrity levels, signed attestations |
| **CycloneDX / SPDX / VEX / CBOM / AIBOM** | Inventory | SBOMs for software, crypto, AI |
| **OpenSSF Scorecard, Allstar** | Repo health | Score projects' security practices |
| **GUAC** | Graph | Aggregate SBOM/attestation data for impact analysis |
| **SPIFFE/SPIRE** | Workload identity | Cryptographic IDs for services |
| **OPA, Cedar, OpenFGA, Kyverno, VAP** | Policy | Authorization and admission policy |
| **Kubescape, Trivy, Prowler, Steampipe** | Posture | Open-source CSPM/KSPM/scanning |
| **Falco, Tetragon, Tracee, Cilium** | Runtime/network | eBPF detection and enforcement |
| **Renovate / Dependabot (+cooldowns)** | Dependency updates | Controlled updates |
| **gitleaks, TruffleHog (verification), push protection** | Secrets | Prevent and detect leaks |
| **Vault/OpenBao, ESO, cert-manager** | Secrets/PKI | Dynamic secrets, certs |
| **Passkeys/FIDO2, Teleport, ZTNA** | Access | Phishing-resistant, JIT, identity-aware access |
| **PyRIT, garak, NeMo Guardrails, LLM firewalls** | AI security | Red-teaming and guardrails for LLM apps |
| **ML-KEM/ML-DSA (liboqs, OpenSSL 3.5+)** | Post-quantum | Quantum-resistant crypto |
| **Nitro Enclaves, Confidential VMs, CoCo** | Confidential computing | Protect data in use |
| **Atomic Red Team, Caldera, Stratus Red Team** | Attack simulation | Validate detections |
| **Backstage + security scorecards** | Platform | Developer portal with golden paths |

---

# 1️⃣9️⃣ LEARNING ROADMAP 🗺️

```
Level 1  Part 1-2 basics: CIA, OWASP, STRIDE, pipeline scanners (gitleaks, Bandit, pip-audit, Trivy, Checkov) + gates
Level 2  IAM least privilege, MFA, roles/OIDC (Part 3) ; container + Kubernetes hardening (Parts 4-5) ; secrets/KMS/Vault (Part 6)
Level 3  SBOM + signing (cosign) + provenance (SLSA) ; policy as code (Kyverno/OPA) ; runtime detection (Falco) ; CSPM (Prowler)
Level 4  Zero trust/workload identity (SPIFFE), phishing-resistant auth, CTEM/risk-based prioritization, security chaos/purple teaming
Level 5  AI security (OWASP LLM Top 10, agent guardrails), post-quantum migration planning, confidential computing, compliance automation (CRA/SSDF/DPDP)
Portfolio: repo with Jenkins/GitHub pipeline running all scanners with gates, signed images + SBOM, Kyverno policies, IAM least-privilege Terraform, README with threat model
```

---

# 2️⃣0️⃣ EXAM ANSWER TEMPLATE ✍️

**Q. Discuss emerging trends in DevOps security.**

```
INTRO: DevOps security is shifting from scanning for issues to proving trust (provenance, identity, policy), using risk-based automation and securing AI.
TRENDS (each: why → tool → impact; 2 lines):
 1 Software supply-chain security: SBOM, VEX, SLSA, Sigstore, trusted publishing, reproducible builds
 2 Hardening pipelines/tools: SHA pinning, ephemeral runners, egress control, scoped secrets
 3 Zero trust + workload identity (SPIFFE, IRSA, mTLS)
 4 Phishing-resistant auth: passkeys/FIDO2, ITDR, machine identity management
 5 Policy as code (OPA, Kyverno, VAP, Config) + compliance as code
 6 CNAPP/CSPM/CIEM/ASPM and attack-path analysis
 7 eBPF runtime security (Falco, Tetragon, Cilium)
 8 Risk-based prioritization: reachability, EPSS, KEV, CTEM
 9 AI-assisted development risks + controls ; 10 securing LLM/agent apps (OWASP LLM Top 10)
 11 AI for defense (with guardrails) ; 12 post-quantum crypto (ML-KEM, ML-DSA) and crypto-agility
 13 Confidential computing ; 14 Secure by design, memory-safe languages, regulation (CRA, NIS2, SSDF, DPDP)
 15 Platform engineering paved roads, security chaos engineering, DevSecOps metrics
TABLE of emerging tools (6-8 rows) ; CHALLENGES: skills, tool sprawl, false positives, AI governance, compliance cost
CONCLUSION: trust is verified automatically, identity replaces network location, and AI is both attack surface and defense tool.
```

---

# 2️⃣1️⃣ VIVA QUESTIONS (PART 7) 🎯

**Q1. What is an SBOM and VEX?** SBOM is a machine-readable inventory of components; VEX states whether a known vulnerability is actually exploitable in the product.

**Q2. What is SLSA?** A framework of levels for build integrity and provenance of software artifacts.

**Q3. What is Sigstore?** An open-source keyless signing ecosystem: cosign (sign/verify), Fulcio (short-lived certificates from OIDC identities), Rekor (transparency log).

**Q4. Why pin dependencies and Actions to hashes/SHAs?** Tags and versions can be repointed or poisoned; immutable references prevent silent substitution.

**Q5. What is zero trust?** Never trust by network location; authenticate, authorize and encrypt every request with continuous verification and least privilege.

**Q6. What is SPIFFE/SPIRE?** A standard and runtime for issuing cryptographic identities to workloads, enabling mTLS and secretless service authentication.

**Q7. Why are passkeys phishing-resistant?** They use public-key credentials bound to the real site origin, so there is no reusable secret to phish.

**Q8. What is CNAPP?** A platform combining posture management, workload protection, identity entitlements and data security from code to cloud with attack-path analysis.

**Q9. What is risk-based prioritization?** Ranking vulnerabilities using exploitability (EPSS/KEV), reachability, exposure and asset value instead of raw severity counts.

**Q10. Name key risks of AI-assisted coding.** Insecure generated code, hallucinated/typosquatted packages, secrets in prompts, prompt injection, and over-privileged agents.

**Q11. Name items from the OWASP Top 10 for LLM applications.** Prompt injection, sensitive information disclosure, supply chain, data and model poisoning, improper output handling, excessive agency, system prompt leakage, vector/embedding weaknesses, misinformation, unbounded consumption.

**Q12. What is "harvest now, decrypt later" and the response?** Adversaries store encrypted data to decrypt with future quantum computers; respond with crypto-agility and migration to post-quantum algorithms (ML-KEM, ML-DSA), starting with hybrid key exchange.

**Q13. What is confidential computing?** Protecting data in use with hardware TEEs and remote attestation.

**Q14. Name regulations driving SBOMs and secure development.** EU Cyber Resilience Act, NIS2, NIST SSDF/US EO 14028, PCI DSS 4.0, DPDP Act (data protection).

**Q15. What is security chaos engineering?** Deliberately injecting security failures to verify detection, response and resilience.

---

# 🧠 PART 7 MASTER SHEET

```
TREND → WHY → TOOLS → IMPACT
1 SUPPLY CHAIN: SBOM (CycloneDX/SPDX) · VEX · SLSA · Sigstore (cosign/Fulcio/Rekor) · attestations · trusted publishing · reproducible builds · cooldowns/mirrors
2 PIPELINE/TOOL HARDENING: pin SHA/digest · ephemeral+egress-restricted runners · scoped short-lived creds · verify tools ; GitHub Actions 2026 roadmap ; Trivy 2026 lesson
3 ZERO TRUST + WORKLOAD IDENTITY: NIST 800-207 · SPIFFE/SPIRE · IRSA · mTLS/mesh · ZTNA/JIT · OPA/Cedar/OpenFGA
4 PHISHING-RESISTANT AUTH: passkeys/FIDO2 · ITDR · CIEM · machine identity mgmt
5 POLICY AS CODE: OPA/Kyverno/VAP/Config/Sentinel · compliance as code (OSCAL, Prowler)
6 UNIFIED PLATFORMS: CSPM/CWPP/CIEM/DSPM/KSPM/ASPM → CNAPP + attack paths
7 eBPF RUNTIME: Falco/Tetragon/Tracee/Cilium
8 RISK-BASED: KEV + EPSS + reachability + exposure + criticality ; CTEM ; auto-fix PRs
9 AI-ASSISTED DEV RISKS: insecure code, slopsquatting, secrets in prompts, prompt injection, over-privileged agents → same gates + sandbox + approvals
10 AI/LLM SECURITY: OWASP LLM Top 10 (prompt injection, excessive agency...) · AIBOM · guardrails · NIST AI RMF/ISO 42001/MITRE ATLAS
11 AI FOR DEFENSE: triage, remediation PRs, SOC copilots (human in loop)
12 POST-QUANTUM: NIST FIPS 203 ML-KEM / 204 ML-DSA / 205 SLH-DSA (2024), HQC (2025) · hybrid TLS · CBOM · crypto-agility
13 CONFIDENTIAL COMPUTING: TEEs + attestation (Nitro Enclaves, SEV-SNP, TDX)
14 SECURE BY DESIGN + REGULATION: memory-safe languages · EU CRA (reporting Sept 2026, main Dec 2027) · NIS2 · SSDF/EO 14028 · PCI DSS 4.0 · DPDP
15 PLATFORM ENGINEERING: paved roads · developer-first security · security chaos · purple teaming · metrics (fix time, signed artifacts, coverage)
KUBERNETES/GITHUB NOW: PSP removed 1.25 → PSA + VAP (GA 1.30) · ingress-nginx retired Mar 2026 → Gateway API · Actions: pinning, attestations, push protection
```

---

## 🫡 PART 7 STATUS

You can discuss 15 emerging DevOps security trends with reasons, tools and impact, including supply-chain provenance, zero trust, passkeys, policy as code, CNAPP, eBPF, risk-based prioritization, AI development and LLM security, post-quantum crypto, confidential computing and regulation.

**STOP here.** Next up:

> **PART 8 — Practical Lab Guide (Practical 2: IAM + Practical 7: Jenkins DevSecOps pipeline) 🧪**
