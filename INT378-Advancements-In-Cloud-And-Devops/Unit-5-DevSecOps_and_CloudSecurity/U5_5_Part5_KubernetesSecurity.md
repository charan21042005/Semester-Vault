# ☸️ UNIT V — PART 5: KUBERNETES SECURITY

> **Covered in this document:** Kubernetes recap and its attack surface → the **4Cs of cloud-native security** (Cloud, Cluster, Container, Code) → **OWASP Kubernetes Top 10** → **authentication** (users, service accounts, OIDC, anonymous access) → **authorization with RBAC** (Role, ClusterRole, bindings, verbs, dangerous permissions, `kubectl auth can-i`, a tested least-privilege example) → **ServiceAccounts and tokens** → **Pod Security Standards and Pod Security Admission** (privileged/baseline/restricted; PSP removal) → **securityContext** deep dive → **NetworkPolicy** (default deny, allow rules) → **Secrets** (base64 ≠ encryption, etcd encryption, KMS, External Secrets) → **admission control and policy as code** (ValidatingAdmissionPolicy, Kyverno, OPA Gatekeeper) → **image security** → **resource governance** (limits, quotas) → **control plane hardening** (API server, etcd, kubelet, audit logs) → **ingress/edge security** (TLS, the ingress-nginx retirement and IngressNightmare, Gateway API, WAF) → **runtime security** (Falco, seccomp, AppArmor) → **EKS specifics** (endpoint access, IAM mapping, IRSA/Pod Identity, KMS envelope encryption, logging) with AKS/GKE notes → **CIS benchmark and scanning tools** (kube-bench, kubescape, Trivy, Checkov) → a **tested insecure vs secure manifest comparison** → a **hardening checklist** → common mistakes → viva → master sheet.

---

Absolutely mate. 😤🔥 Unit I mentioned Kubernetes as the orchestrator and Unit IV showed how to monitor it. Part 5 covers **securing it** (syllabus: "Kubernetes security").

---

# 1️⃣ WHY KUBERNETES SECURITY IS HARD 🧩

Kubernetes is a **platform of many components with powerful APIs** and **permissive defaults**:

```
CONTROL PLANE: kube-apiserver (the front door) · etcd (all cluster state incl. Secrets) · scheduler · controller-manager
NODES:         kubelet (agent with its own API) · container runtime · kube-proxy/CNI · the workloads (Pods)
By default: any pod can talk to any pod, pods can run as root, ServiceAccount tokens are mounted, Secrets are only base64-encoded.
```

## 1.1 Attack surface map

```
 Internet ──▶ Ingress/LoadBalancer ──▶ Services ──▶ PODS ──▶ (node, kubelet, cloud metadata, secrets, other pods)
   │                                                     ▲
   └──▶ kube-apiserver (kubectl, CI/CD, controllers) ────┘     etcd (crown jewels) ◀── only the API server should reach it
```

Typical attacker path: **vulnerable app → shell in a pod → read mounted ServiceAccount token → use over-permissive RBAC → read Secrets / create privileged pod → escape to node → cloud credentials → whole account.**

## 1.2 The 4Cs of cloud-native security ⭐

```
CODE       (your app: secure coding, dependencies, secrets)           ← Parts 1-2
CONTAINER  (images, runtime settings)                                  ← Part 4
CLUSTER    (RBAC, network policy, admission, API/etcd/kubelet)         ← this part
CLOUD/INFRA(IAM, VPC, nodes, managed control plane)                    ← Part 3
Each outer layer protects the inner ones; a weakness in an outer layer undermines the inner layers.
```

## 1.3 OWASP Kubernetes Top 10 (2022 edition) ⭐

| ID | Risk | Short fix |
|---|---|---|
| **K01** | Insecure Workload Configurations | Pod Security Standards, securityContext, policy as code |
| **K02** | Supply Chain Vulnerabilities | Scan/sign images, pin digests, trusted registries |
| **K03** | Overly Permissive RBAC | Least privilege, no wildcards, review bindings |
| **K04** | Lack of Centralized Policy Enforcement | Admission policies (Kyverno/Gatekeeper/VAP) |
| **K05** | Inadequate Logging and Monitoring | Audit logs, Falco, Prometheus/Loki (Unit IV) |
| **K06** | Broken Authentication Mechanisms | OIDC/SSO, disable anonymous, short-lived tokens |
| **K07** | Missing Network Segmentation Controls | NetworkPolicies, default deny |
| **K08** | Secrets Management Failures | Encrypt etcd, external secrets, least-privilege access |
| **K09** | Misconfigured Cluster Components | CIS benchmark, harden API server/kubelet/etcd |
| **K10** | Outdated and Vulnerable Kubernetes Components | Upgrade regularly (supported versions) |

(Check OWASP for newer editions; the themes stay the same.)

---

# 2️⃣ AUTHENTICATION: WHO ARE YOU? 🪪

| Identity type | Mechanism | Notes |
|---|---|---|
| **Human users** | Client certificates, **OIDC** (SSO via Entra ID/Okta/Google/Dex), cloud IAM integration (EKS/AKS/GKE) | Kubernetes has **no user objects**; identity comes from the authenticator; prefer **OIDC with MFA** and short-lived tokens |
| **ServiceAccounts** | Kubernetes-managed identities for pods; **bound, projected tokens** (short-lived, audience-scoped) | Each pod runs as a ServiceAccount |
| **Static token/basic auth files** | Legacy | Avoid |
| **Anonymous requests** | `system:anonymous` | Disable (`--anonymous-auth=false` where possible; managed services disable by default; verify) |
| **Webhook token auth** | External service verifies tokens | e.g., AWS IAM Authenticator |

Checks: `kubectl auth whoami` (newer versions) or `kubectl config view`; `kubectl get --raw /healthz` without credentials should be **denied**.

---

# 3️⃣ AUTHORIZATION WITH RBAC ⭐⭐⭐

> **RBAC (Role-Based Access Control)** in Kubernetes decides **what an authenticated identity can do** to which API resources.

## 3.1 The four objects

| Object | Scope | Meaning |
|---|---|---|
| **Role** | One namespace | Set of permissions (rules) |
| **ClusterRole** | Cluster-wide (or reusable template) | Permissions incl. non-namespaced resources (nodes, PVs) |
| **RoleBinding** | One namespace | Grants a Role/ClusterRole to subjects **in that namespace** |
| **ClusterRoleBinding** | Cluster-wide | Grants a ClusterRole to subjects **everywhere** |

Subjects: **User**, **Group**, **ServiceAccount**.

```
Subject (user/group/SA) ──RoleBinding──▶ Role (rules: apiGroups + resources + verbs) in a namespace
```

## 3.2 Least-privilege example (tested with kubeconform) `k8s/rbac-readonly.yaml`

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: secure-apps
rules:
  - apiGroups: [""]
    resources: ["pods", "pods/log"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: pod-reader-binding
  namespace: secure-apps
subjects:
  - kind: Group
    name: developers
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

Verbs: `get, list, watch, create, update, patch, delete, deletecollection` plus special verbs **`impersonate`, `bind`, `escalate`, `approve`** (powerful!).

## 3.3 Verify permissions ✅

```bash
kubectl auth can-i list pods -n secure-apps --as=jane --as-group=developers      # yes
kubectl auth can-i delete pods -n secure-apps --as=jane --as-group=developers    # no
kubectl auth can-i --list -n secure-apps --as=system:serviceaccount:secure-apps:flask-sa
kubectl get rolebindings,clusterrolebindings -A -o wide | grep -i cluster-admin  # who is cluster-admin?
```

## 3.4 Dangerous permissions to watch ⚠️

| Permission | Why dangerous |
|---|---|
| `*` on `*` / `cluster-admin` | Full control |
| `get/list/watch` on **secrets** (cluster-wide) | Read every credential, including tokens |
| `create pods` (esp. in kube-system or with privileged allowed) | Run a privileged pod → node takeover |
| `pods/exec`, `pods/attach`, `pods/portforward` | Shell into workloads |
| `create/patch` on **deployments, daemonsets, cronjobs** | Indirectly create pods |
| `impersonate`, `bind`, `escalate` | Privilege escalation |
| `nodes/proxy`, `nodes/*` | Access kubelet API |
| `create serviceaccounts/token` | Mint tokens |
| Binding `system:authenticated` / `system:unauthenticated` groups to roles | Gives everyone access |

## 3.5 RBAC best practices ✅

```
✔ Namespace-scoped Roles + RoleBindings; avoid ClusterRoleBindings unless truly cluster-wide
✔ Bind to GROUPS from your IdP, not individual users; automate via IaC/GitOps (Unit II)
✔ One ServiceAccount per workload with only the rules it needs; most apps need NO API access at all
✔ No wildcards in verbs/resources; no cluster-admin for apps or CI (use scoped deploy roles)
✔ Review bindings regularly (tools: kubectl-who-can, rbac-tool, KubiScan, Kubescape); remove stale access
✔ Break-glass admin access via PIM/JIT with logging
```

---

# 4️⃣ SERVICEACCOUNTS AND TOKENS ⭐⭐

```
Every pod gets a ServiceAccount (default: "default"). By default a token is MOUNTED at /var/run/secrets/kubernetes.io/serviceaccount/token.
If the app is compromised, the attacker can use that token against the API server → limited only by RBAC.
```

Hardening:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: flask-sa
  namespace: secure-apps
automountServiceAccountToken: false          # the app doesn't call the Kubernetes API → don't give it a token
---
# in the Pod spec as well:
#   serviceAccountName: flask-sa
#   automountServiceAccountToken: false
```

| Practice | Detail |
|---|---|
| Don't use the `default` ServiceAccount for workloads | Create dedicated ones |
| Disable auto-mount unless needed | Reduces token exposure |
| Use **bound (projected) tokens** | Time-limited and audience-bound (the default in modern Kubernetes) |
| Don't create long-lived Secret-based tokens | Legacy |
| Cloud access via **workload identity** | EKS IRSA/Pod Identity, AKS Workload Identity, GKE Workload Identity: **no cloud keys in pods** (Section 13) |

---

# 5️⃣ POD SECURITY STANDARDS AND ADMISSION ⭐⭐⭐

> **Pod Security Standards (PSS)** define three profiles; **Pod Security Admission (PSA)** is the built-in admission controller that **enforces** them per namespace. (It **replaced PodSecurityPolicy**, which was removed in Kubernetes 1.25.)

| Profile | Meaning | Examples of what it blocks |
|---|---|---|
| **Privileged** | Unrestricted | nothing (system/infrastructure workloads only) |
| **Baseline** | Prevents **known privilege escalations**; minimally restrictive | `privileged: true`, hostNetwork/hostPID/hostIPC, hostPath volumes, dangerous capabilities, unsafe sysctls |
| **Restricted** | Current **hardening best practice** | Requires **non-root**, `allowPrivilegeEscalation: false`, drop ALL capabilities, seccomp `RuntimeDefault`/`Localhost`, restricted volume types |

Three **modes** per namespace (labels):

| Mode | Behavior |
|---|---|
| **enforce** | Violating pods are **rejected** |
| **audit** | Violations recorded in the audit log |
| **warn** | User sees a warning |

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: secure-apps
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/enforce-version: latest
    pod-security.kubernetes.io/warn: restricted
    pod-security.kubernetes.io/audit: restricted
```

Roll-out tip: start with `warn` + `audit` to see what would break, fix workloads, then switch to `enforce`. Dry run: `kubectl label --dry-run=server --overwrite ns app pod-security.kubernetes.io/enforce=restricted`.

---

# 6️⃣ securityContext: HARDENING THE POD AND CONTAINER ⭐⭐⭐ (TESTED MANIFEST)

Tested with kubeconform (valid) and Checkov (insecure: 21 failed checks; secure: 3 failed): `k8s/secure-app.yaml`:

```yaml
spec:
  serviceAccountName: flask-sa
  automountServiceAccountToken: false
  securityContext:                        # POD level
    runAsNonRoot: true
    runAsUser: 10001
    runAsGroup: 10001
    fsGroup: 10001
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: app
      image: myuser/flask-secure:1.0.0    # pinned version (best: @sha256 digest)
      securityContext:                    # CONTAINER level
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop: ["ALL"]
      resources:
        requests: { cpu: 100m, memory: 128Mi }
        limits:   { cpu: 500m, memory: 256Mi }
      env:
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef: { name: flask-secrets, key: DB_PASSWORD }
      volumeMounts:
        - { name: tmp, mountPath: /tmp }
  volumes:
    - { name: tmp, emptyDir: {} }
```

| Field | Effect |
|---|---|
| `runAsNonRoot` / `runAsUser` | Refuse to start as root |
| `allowPrivilegeEscalation: false` | Blocks setuid gains (no-new-privileges) |
| `readOnlyRootFilesystem: true` | Immutable FS (use `emptyDir` for temp) |
| `capabilities.drop: [ALL]` | Minimal capabilities |
| `seccompProfile: RuntimeDefault` | Default syscall filter |
| `privileged: false` (default) | Never true |
| `resources.limits` | Prevent resource abuse |
| `hostNetwork/hostPID/hostIPC: false` | Keep namespace isolation |
| Probes | Health and availability |

The **insecure** counterpart (`k8s/insecure-deployment.yaml`: `privileged: true`, `runAsUser: 0`, `hostNetwork: true`, hostPath `/` mounted, `:latest`, plaintext password in `env`) is what attackers hope to find; Pod Security `restricted`/`baseline` would **reject** it.

Remaining Checkov findings on the secure manifest (tested): *use an image digest* (CKV_K8S_43), *prefer secrets as files rather than env vars* (CKV_K8S_35), *imagePullPolicy* (CKV_K8S_15): good discussion points, not critical failures.

---

# 7️⃣ NETWORK POLICIES ⭐⭐⭐

By default **all pods can talk to all pods** (and to the internet). **NetworkPolicy** is a firewall for pods (needs a CNI that enforces it: Calico, Cilium, Antrea; some managed defaults need enabling).

## 7.1 The pattern: default deny, then allow

```yaml
# 1) default deny all ingress and egress in the namespace
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: default-deny-all, namespace: secure-apps }
spec:
  podSelector: {}
  policyTypes: ["Ingress", "Egress"]
---
# 2) allow ingress to the app only from the "ingress" namespace on port 5000
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: allow-ingress-to-flask, namespace: secure-apps }
spec:
  podSelector:
    matchLabels: { app: flask-secure }
  policyTypes: ["Ingress"]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels: { kubernetes.io/metadata.name: ingress }
      ports: [ { protocol: TCP, port: 5000 } ]
---
# 3) allow DNS egress to kube-system
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: allow-dns-egress, namespace: secure-apps }
spec:
  podSelector: {}
  policyTypes: ["Egress"]
  egress:
    - to:
        - namespaceSelector:
            matchLabels: { kubernetes.io/metadata.name: kube-system }
      ports: [ { protocol: UDP, port: 53 }, { protocol: TCP, port: 53 } ]
```

Rules to remember: policies are **additive allow-lists**; a pod selected by any policy becomes **isolated** for that direction; remember **DNS egress**; also block egress to the **cloud metadata IP** (`169.254.169.254`) unless needed; use **Cilium/Calico** for L7/FQDN/global policies; **service mesh mTLS** (Istio/Linkerd) adds identity-based encryption between services.

---

# 8️⃣ SECRETS IN KUBERNETES ⭐⭐⭐

```
A Kubernetes Secret is base64-ENCODED, not encrypted. Anyone with `get secrets` permission, or access to etcd/backups, can read it.
```

```bash
kubectl get secret flask-secrets -n secure-apps -o jsonpath='{.data.DB_PASSWORD}' | base64 -d      # trivially decoded
```

| Control | Detail |
|---|---|
| **Encrypt etcd at rest** | API server `--encryption-provider-config` (`EncryptionConfiguration`) with **aescbc/secretbox** or, better, a **KMS provider** (envelope encryption with AWS KMS/Azure Key Vault/GCP KMS); managed services offer it as an option (EKS: envelope encryption with a KMS key) |
| **Restrict access with RBAC** | Few identities with `get/list/watch secrets`; namespace-scoped |
| **Prefer files over env vars** | Env vars leak via crash dumps, `/proc`, child processes, logs; mount secrets as files (and use `readOnly`) |
| **Don't store plain secrets in Git** | Use **Sealed Secrets** (encrypted in Git), **SOPS** (encrypted YAML with KMS/age), or **External Secrets Operator / Secrets Store CSI Driver** to sync from **AWS Secrets Manager / Vault / Key Vault** (Part 6) |
| **Short-lived/dynamic secrets** | Vault dynamic DB credentials, IRSA instead of keys |
| **Rotation** | Automate; restart/reload pods on change (Reloader) |
| **Audit** | Audit log on secret access; alert on unusual `get secrets` |

---

# 9️⃣ ADMISSION CONTROL AND POLICY AS CODE ⭐⭐⭐

> **Admission controllers** intercept API requests **after authentication/authorization and before persistence**. **Validating** controllers allow/deny; **mutating** controllers modify (e.g., inject sidecars/defaults).

```
kubectl apply → API server → AuthN → AuthZ (RBAC) → MUTATING admission → schema validation → VALIDATING admission → etcd
```

| Mechanism | Notes |
|---|---|
| **Pod Security Admission** | Built-in PSS enforcement (Section 5) |
| **ValidatingAdmissionPolicy (VAP, CEL)** | Built-in, declarative policies written in CEL (GA in Kubernetes 1.30); no webhook needed |
| **Kyverno** | Kubernetes-native policy engine (YAML): validate, mutate, generate, **verify image signatures**, report |
| **OPA Gatekeeper** | Rego-based constraints and templates (`ConstraintTemplate` + `Constraint`) |
| **Webhooks (custom)** | Your own validating/mutating logic |
| **ImagePolicyWebhook / Sigstore policy-controller / Kyverno verifyImages** | Enforce signed images (Part 2) |

Kyverno examples (tested YAML syntax in the bundle `k8s/kyverno-policies.yaml`):

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata: { name: disallow-latest-tag }
spec:
  validationFailureAction: Enforce
  background: true
  rules:
    - name: require-image-tag
      match: { any: [ { resources: { kinds: ["Pod"] } } ] }
      validate:
        message: "Images must use an explicit, non-latest tag (or a digest)."
        pattern:
          spec:
            containers:
              - image: "!*:latest"
```

Typical policy set ("guardrails"): no `:latest`; only images from approved registries; signed images only; no privileged/host namespaces; require non-root, resource limits, labels (owner), probes; block `NodePort`/public LoadBalancer without approval; require NetworkPolicy per namespace.

Roll out policies in **Audit** mode first, fix violations, then **Enforce**; keep policies in Git (GitOps, Unit II/III) and unit-test them (Kyverno CLI, `conftest`).

---

# 🔟 IMAGE AND SUPPLY-CHAIN SECURITY IN CLUSTERS 📦

```
✔ Pull only from trusted private registries; reference images by DIGEST in production manifests
✔ Admission policy: verify cosign signatures + require SBOM/provenance attestations (Part 2)
✔ Continuous scanning of running workloads: Trivy Operator, Kubescape, ECR/Inspector, Defender for Containers
✔ imagePullSecrets scoped per namespace; short-lived registry credentials
✔ Avoid public images in prod unless mirrored and scanned; block unknown registries with policy
✔ Keep base images updated → automated rebuild + redeploy (GitOps)
```

---

# 1️⃣1️⃣ RESOURCE GOVERNANCE (ANTI-DoS) ⚖️

| Object | Purpose |
|---|---|
| **requests/limits** on containers | Fair scheduling; stops one pod from starving the node |
| **LimitRange** | Default/min/max limits per namespace |
| **ResourceQuota** | Cap total CPU/memory/objects per namespace/team |
| **PodDisruptionBudget, priority classes** | Availability and fairness |
| **Rate limiting at ingress/WAF** | Application-level DoS protection |

```yaml
apiVersion: v1
kind: ResourceQuota
metadata: { name: team-quota, namespace: secure-apps }
spec:
  hard: { requests.cpu: "4", requests.memory: 8Gi, limits.cpu: "8", limits.memory: 16Gi, pods: "30" }
```

---

# 1️⃣2️⃣ CONTROL PLANE, ETCD AND KUBELET HARDENING ⭐⭐

| Component | Hardening |
|---|---|
| **API server** | TLS; authentication on; **anonymous auth off**; RBAC (+Node) authorization; admission plugins enabled (`NodeRestriction`, PSA); **audit logging** enabled; restrict network access (private endpoint / allow-list CIDRs); no insecure port |
| **etcd** | Reachable **only** by the API server; **mutual TLS**; encrypted at rest; encrypted/tested **backups**; separate from workload nodes |
| **kubelet** | `--anonymous-auth=false`, `--authorization-mode=Webhook`, disable read-only port (10255), TLS, protect `/var/lib/kubelet`; NodeRestriction |
| **Controller manager/scheduler** | Bind to localhost, service-account credentials rotation |
| **Nodes** | Minimal OS (Bottlerocket/Flatcar/Talos), automatic patching, SSH disabled (use SSM/debug), no public IPs, encrypted disks |
| **Versions** | Stay on a **supported minor release** (the Kubernetes project supports roughly the three most recent minors, about 12-14 months each); managed services (EKS/AKS/GKE) publish their own support windows: plan **regular upgrades** |
| **Audit logs** | Policy capturing secrets access, exec/attach, RBAC changes, admission denials; ship to central logging (Unit IV) and alert |
| **Backups/DR** | etcd snapshots/Velero; test restores |

Audit policy sketch:

```yaml
apiVersion: audit.k8s.io/v1
kind: Policy
rules:
  - level: Metadata
    resources: [ { group: "", resources: ["secrets", "configmaps"] } ]     # who touched secrets (metadata only, never log secret bodies)
  - level: RequestResponse
    verbs: ["create", "update", "patch", "delete"]
    resources: [ { group: "rbac.authorization.k8s.io" } ]                  # RBAC changes in full
  - level: Request
    resources: [ { group: "", resources: ["pods/exec", "pods/attach"] } ]
```

---

# 1️⃣3️⃣ INGRESS AND EDGE SECURITY 🚪

```
✔ TLS everywhere: cert-manager + Let's Encrypt/ACM; redirect HTTP→HTTPS; HSTS; modern TLS versions
✔ WAF in front (AWS WAF/CloudFront, Cloudflare, ModSecurity/Coraza) ; rate limits ; authentication at the edge (OIDC proxy) for admin UIs
✔ Don't expose dashboards (Kubernetes Dashboard, Grafana, Prometheus, Argo CD) publicly without auth ; restrict by IP/VPN
✔ Limit Services of type LoadBalancer/NodePort; use internal load balancers for internal apps ; egress through controlled NAT/proxy
```

**Ingress-NGINX retirement and IngressNightmare ⭐ (recent, good exam fact):**

```
• March 2025: "IngressNightmare" (CVE-2025-1974 and related) showed that a flaw in ingress-nginx's admission webhook could allow remote code execution and
  exposure of cluster secrets in affected setups, so it mattered who could reach the webhook and how much privilege the controller held.
• The Kubernetes project announced the RETIREMENT of the community ingress-nginx controller: best-effort maintenance until March 2026, after which no
  further releases or security fixes. Clusters still running it should migrate (e.g., to the Gateway API with a maintained implementation, or another ingress controller).
LESSON: ingress controllers are privileged, internet-facing components. Keep them patched, restrict webhook access, use maintained projects, and plan migrations early.
```

**Gateway API** (successor to Ingress) offers role-oriented resources (`GatewayClass`, `Gateway`, `HTTPRoute`) with finer-grained RBAC and policy attachment.

---

# 1️⃣4️⃣ RUNTIME SECURITY ⭐

| Layer | Tools/features |
|---|---|
| **seccomp** | `seccompProfile: RuntimeDefault` (restricted PSS requires it); custom profiles via the Security Profiles Operator |
| **AppArmor/SELinux** | Profiles per pod/container |
| **Behavior detection** | **Falco** (DaemonSet, eBPF), **Tetragon**, **Tracee**; cloud: GuardDuty EKS Runtime Monitoring, Defender for Containers |
| **Network detection** | Cilium Hubble flows, VPC Flow Logs |
| **Forensics/response** | Isolate a compromised pod with a quarantine NetworkPolicy + label, cordon/drain the node, snapshot, capture evidence, rotate secrets/tokens |
| **Sandboxing** | gVisor/Kata RuntimeClass for untrusted workloads (Part 4) |

Quarantine example: label the pod `quarantine=true` and apply a NetworkPolicy selecting that label with empty ingress/egress rules to cut it off while preserving it for analysis.

---

# 1️⃣5️⃣ AMAZON EKS SECURITY (UNIT I LINK) ⭐⭐

| Area | Practice |
|---|---|
| **Cluster endpoint** | Prefer **private endpoint** (or public with a tight CIDR allow-list); control plane logging (audit, authenticator, api) to CloudWatch |
| **Human access** | **EKS access entries / IAM Identity Center** mapping IAM principals to Kubernetes RBAC groups (legacy: `aws-auth` ConfigMap: avoid editing by hand); least-privilege IAM, MFA |
| **Pod → AWS access** | **IRSA** (IAM Roles for Service Accounts via OIDC) or **EKS Pod Identity**: each pod gets a **narrow IAM role**; **no node-role sharing**, no access keys. Block pod access to node role via IMDSv2 hop limit 1 / network policy |
| **Secrets** | Envelope encryption with a **KMS key** for Secrets; External Secrets Operator or Secrets Store CSI driver for Secrets Manager/SSM |
| **Network** | VPC CNI with **network policies** (or Calico/Cilium); security groups for pods; private subnets for nodes; VPC endpoints |
| **Nodes** | Managed node groups/Bottlerocket AMI, automatic patching, IMDSv2 required, minimal node IAM role, Fargate for isolation of some workloads |
| **Detection** | GuardDuty EKS Protection, Inspector for ECR/nodes, CloudTrail, Security Hub, Falco |
| **Images** | ECR with scanning + immutable tags, signed images (cosign/Notation) verified by policy |
| **Upgrades** | Track EKS version support windows; upgrade add-ons (CoreDNS, kube-proxy, CNI) |

Azure AKS: Entra ID integration + Azure RBAC for Kubernetes, **Workload Identity**, Azure Policy for Kubernetes (Gatekeeper-based), Defender for Containers, Key Vault CSI. Google GKE: Workload Identity, Binary Authorization, GKE Sandbox (gVisor), Shielded nodes.

---

# 1️⃣6️⃣ CIS BENCHMARK AND SCANNING TOOLS ⭐⭐

| Tool | What it checks |
|---|---|
| **kube-bench** (Aqua) | CIS Kubernetes Benchmark on control plane/nodes (`kube-bench run`; managed clusters have EKS/AKS/GKE profiles) |
| **Kubescape** (CNCF) | Posture against NSA/CISA hardening, CIS, MITRE ATT&CK; scans manifests, Helm charts and live clusters (`kubescape scan`) |
| **Trivy** (`trivy k8s`, Trivy Operator) | Image vulns, misconfig, secrets, RBAC issues in a running cluster |
| **Checkov / KICS / kube-linter / kubeconform / Polaris** | **Manifest** scanning/validation in CI (tested: Checkov + kubeconform) |
| **kube-hunter / peirates / Kubernetes-goat** | Offensive testing and training (authorized environments only) |
| **Falco** | Runtime detection |
| **kubectl-who-can / rbac-tool / KubiScan** | RBAC analysis |
| **Popeye, Sloop, kubeaudit** | Linting/auditing |

CI example (tested commands on the bundle manifests):

```bash
kubeconform -strict -summary k8s/*.yaml                         # schema validation → "Valid: 10, Invalid: 0"
checkov -f k8s/secure-app.yaml --framework kubernetes           # policy checks → insecure: 21 failed, secure: 3 failed
trivy config k8s/                                               # misconfiguration scan
kubescape scan k8s/                                             # posture scan of manifests
```

---

# 1️⃣7️⃣ INSECURE vs SECURE: THE SIDE-BY-SIDE (TESTED) 🧪

| Setting | Insecure (`insecure-deployment.yaml`) | Secure (`secure-app.yaml`) |
|---|---|---|
| Image | `myuser/flask-demo:latest` | `myuser/flask-secure:1.0.0` (digest recommended) |
| User | `runAsUser: 0` (root) | `runAsNonRoot: true`, UID 10001 |
| Privileges | `privileged: true` | `allowPrivilegeEscalation: false`, `capabilities: drop [ALL]` |
| Host access | `hostNetwork: true`, hostPath `/` | none |
| Filesystem | writable | `readOnlyRootFilesystem: true` + `emptyDir` for `/tmp` |
| Secret | plaintext `value:` in env | `secretKeyRef` (+ external secret manager in real life) |
| Resources | none | requests + limits |
| Seccomp | none | `RuntimeDefault` |
| ServiceAccount token | auto-mounted default SA | dedicated SA, `automountServiceAccountToken: false` |
| Network | allow-all | default-deny + explicit allows + DNS egress |
| Namespace policy | none | Pod Security `restricted` enforced |
| Checkov (tested) | 68 passed / **21 failed** | 89 passed / **3 failed** |
| kubeconform (tested) | valid | valid |

---

# 1️⃣8️⃣ KUBERNETES SECURITY CHECKLIST ✅

```
IDENTITY:  ☐ OIDC/SSO + MFA for humans  ☐ anonymous auth off  ☐ dedicated ServiceAccounts, automount off by default  ☐ workload identity (IRSA/Pod Identity) not static keys
RBAC:      ☐ least-privilege Roles/RoleBindings  ☐ no wildcards, minimal cluster-admin  ☐ bind to groups  ☐ regular review (who-can/rbac-tool)
WORKLOADS: ☐ Pod Security "restricted" (enforce)  ☐ non-root, read-only FS, drop ALL, seccomp RuntimeDefault, no privileged/host access  ☐ limits/quotas
NETWORK:   ☐ default-deny NetworkPolicies + explicit allows  ☐ block metadata IP  ☐ TLS ingress + WAF  ☐ no public dashboards/NodePorts  ☐ (mesh mTLS)
SECRETS:   ☐ etcd encryption (KMS)  ☐ external secret manager/CSI  ☐ files not env  ☐ RBAC on secrets  ☐ rotation  ☐ no plaintext in Git
POLICY:    ☐ admission policies (Kyverno/Gatekeeper/VAP) in Enforce  ☐ signed images only  ☐ approved registries  ☐ no :latest
CONTROL:   ☐ API private/allow-listed  ☐ etcd isolated + mTLS + backups  ☐ kubelet hardened  ☐ audit logging on  ☐ supported version + upgrade plan
NODES:     ☐ minimal OS, patched, IMDSv2/hop limit, no SSH, encrypted  ☐ CIS benchmark (kube-bench)
DETECT:    ☐ Falco/GuardDuty runtime  ☐ logs/metrics to Unit IV stack  ☐ alerts on exec, secret reads, RBAC changes  ☐ incident runbook (quarantine, rotate)
SUPPLY:    ☐ scan in CI + in cluster (Trivy Operator/Kubescape)  ☐ SBOMs/provenance  ☐ GitOps with reviewed changes
```

---

# 1️⃣9️⃣ COMMON MISTAKES 🚨

| Mistake | Impact | Fix |
|---|---|---|
| `cluster-admin` for CI/CD or apps | Cluster takeover if leaked | Scoped roles per namespace/pipeline |
| Default ServiceAccount token mounted everywhere | Token theft → API abuse | Disable automount; dedicated SAs |
| Running as root/privileged "to fix a permission error" | Node escape | Fix file permissions/fsGroup; PSA restricted |
| No NetworkPolicies | Flat network, easy lateral movement | Default deny + allows |
| Believing Secrets are encrypted | Credential exposure | etcd KMS encryption, external secrets, RBAC |
| Exposing the API server/dashboard to the internet | Cluster compromise | Private endpoints, auth, allow-lists |
| Unsupported/old Kubernetes or controllers (e.g., retired ingress) | Unpatched CVEs | Upgrade cadence, migrate off retired projects |
| Policies only in "audit" forever | No enforcement | Move to enforce after cleanup |
| No audit logs/monitoring | Blind to attacks | Enable audit, Falco, alerts |
| Using `hostPath`/docker.sock mounts | Host access | Avoid; use CSI/ephemeral volumes |

---

# 2️⃣0️⃣ EXAM ANSWER TEMPLATE ✍️

**Q. Explain Kubernetes security: RBAC, Pod Security, network policies and secrets management.**

```
1. Intro: Kubernetes has powerful APIs and permissive defaults; 4Cs model; attack path example.
2. AuthN/AuthZ: OIDC/service accounts ; RBAC objects (Role, ClusterRole, bindings) + least-privilege YAML + `kubectl auth can-i`.
3. Workload hardening: Pod Security Standards (privileged/baseline/restricted) via PSA labels ; securityContext fields (non-root, drop ALL, read-only FS, seccomp).
4. NetworkPolicy: default deny + allow pattern with example.
5. Secrets: base64 ≠ encryption ; etcd KMS encryption ; External Secrets/CSI ; RBAC ; files not env.
6. Admission/policy as code: VAP, Kyverno, Gatekeeper ; signed images.
7. Control plane/etcd/kubelet hardening, audit logs ; EKS specifics (IRSA, private endpoint, KMS).
8. Tools: kube-bench, Kubescape, Trivy, Checkov, Falco ; table insecure vs secure manifest.
9. Checklist + conclusion.
```

---

# 2️⃣1️⃣ VIVA QUESTIONS (PART 5) 🎯

**Q1. What are the 4Cs of cloud-native security?** Cloud, Cluster, Container, Code: layered security where outer layers protect inner ones.

**Q2. Explain Kubernetes RBAC.** Roles/ClusterRoles define permissions (verbs on resources); RoleBindings/ClusterRoleBindings grant them to users, groups or ServiceAccounts.

**Q3. Role vs ClusterRole?** Role is namespace-scoped; ClusterRole is cluster-wide (or reusable) and covers non-namespaced resources.

**Q4. How do you check if a user can perform an action?** `kubectl auth can-i <verb> <resource> --as=<user>`.

**Q5. What are Pod Security Standards?** Privileged, Baseline, Restricted profiles enforced by Pod Security Admission via namespace labels (enforce, audit, warn); they replaced PodSecurityPolicy (removed in 1.25).

**Q6. Name key securityContext settings.** runAsNonRoot, allowPrivilegeEscalation false, readOnlyRootFilesystem, capabilities drop ALL, seccompProfile RuntimeDefault, privileged false.

**Q7. What does a default-deny NetworkPolicy do?** Selects all pods and allows no ingress/egress, so only explicitly allowed traffic works.

**Q8. Are Kubernetes Secrets encrypted?** By default only base64-encoded; enable etcd encryption (preferably KMS), restrict RBAC and use external secret managers.

**Q9. What is an admission controller?** A hook that validates or mutates API requests after authN/authZ and before persistence (e.g., PSA, Kyverno, Gatekeeper).

**Q10. Kyverno vs OPA Gatekeeper?** Kyverno uses Kubernetes-style YAML policies (validate/mutate/generate/verify images); Gatekeeper uses Rego constraints and templates.

**Q11. Why disable ServiceAccount token auto-mount?** A compromised pod could use the token against the API; most apps don't need API access.

**Q12. How do pods access AWS securely on EKS?** IRSA or EKS Pod Identity gives each pod a narrow IAM role without static keys.

**Q13. How do you harden etcd and the API server?** etcd reachable only by the API server with mTLS and encryption at rest and backups; API server with TLS, RBAC, no anonymous auth, audit logging and restricted network access.

**Q14. What is kube-bench?** A tool that checks a cluster against the CIS Kubernetes Benchmark.

**Q15. What was IngressNightmare and what happened to ingress-nginx?** A 2025 set of vulnerabilities in ingress-nginx's admission controller enabling RCE and secret exposure in some setups; the community project was later retired (best-effort until March 2026), so users should migrate to maintained alternatives such as Gateway API implementations.

---

# 🧠 PART 5 MASTER SHEET

```
SURFACE: API server · etcd · kubelet · nodes · pods · ingress ; attack path: app bug → pod shell → SA token → RBAC → secrets/privileged pod → node → cloud
4Cs: Code · Container · Cluster · Cloud ; OWASP K8s Top 10 (2022): insecure workloads, supply chain, permissive RBAC, no policy enforcement, logging, authN, network segmentation, secrets, misconfigured components, outdated components
AUTHN: OIDC/SSO+MFA, bound SA tokens, anonymous off ; AUTHZ: RBAC (Role/ClusterRole + RoleBinding/ClusterRoleBinding) least privilege ; kubectl auth can-i ; avoid wildcards, secrets get/list, pods/exec, create pods, impersonate/bind/escalate
SERVICEACCOUNT: dedicated, automountServiceAccountToken:false, workload identity (IRSA/Pod Identity)
POD SECURITY: PSS (privileged/baseline/restricted) via PSA labels enforce/audit/warn ; PSP removed 1.25 ; securityContext: runAsNonRoot, allowPrivilegeEscalation:false, readOnlyRootFilesystem, drop ALL, seccomp RuntimeDefault, limits
NETWORKPOLICY: default-deny + allow (ingress from ingress ns, DNS egress) ; needs enforcing CNI ; block metadata IP ; mesh mTLS
SECRETS: base64 ≠ encryption → etcd KMS encryption + RBAC + External Secrets/CSI/Sealed Secrets/SOPS + files not env + rotation
ADMISSION: PSA · ValidatingAdmissionPolicy (CEL, GA 1.30) · Kyverno · OPA Gatekeeper · verify image signatures ; audit → enforce
CONTROL PLANE: API private/allow-list, audit logs, etcd mTLS+encryption+backups, kubelet hardened, supported versions ; INGRESS: TLS, WAF, ingress-nginx retired (Mar 2026), IngressNightmare, Gateway API
RUNTIME: Falco/Tetragon/Tracee, GuardDuty EKS, seccomp/AppArmor, gVisor/Kata, quarantine NetworkPolicy
EKS: private endpoint, access entries, IRSA/Pod Identity, KMS envelope, control-plane logs, VPC CNI policies, Bottlerocket, GuardDuty, ECR scanning
TOOLS: kube-bench (CIS), Kubescape, Trivy/Operator, Checkov, kubeconform, kube-linter, Falco ; TESTED: insecure manifest 21 failed checks vs secure 3
```

---

## 🫡 PART 5 STATUS

You can explain and apply Kubernetes security: RBAC, ServiceAccounts, Pod Security Standards and securityContext, NetworkPolicies, Secrets protection, admission policies, control-plane and EKS hardening, runtime detection and benchmark scanning, with a tested insecure vs secure manifest comparison.

**STOP here.** Next up:

> **PART 6 — Secrets and Key Management (Secrets Manager, KMS envelope encryption, Vault, rotation, OIDC, TLS/certificates) 🗝️**
