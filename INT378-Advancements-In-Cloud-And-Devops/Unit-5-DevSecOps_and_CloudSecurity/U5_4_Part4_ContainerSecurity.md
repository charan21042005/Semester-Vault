# 🐳 UNIT V — PART 4: CONTAINER SECURITY

> **Covered in this document:** why containers need their own security thinking → how container isolation actually works and where it is weak (shared kernel, namespaces, cgroups, capabilities, seccomp, AppArmor/SELinux) → the **container threat model** (image, build, registry, host/daemon, runtime, orchestrator) → **secure images** (minimal base images, multi-stage builds, pinned digests, no secrets, non-root, no unnecessary tools) → the **hardened Dockerfile** side by side with the insecure one (Hadolint-tested) → **image scanning** (Trivy, Grype, Docker Scout, registry scanning, rescans) → **registry security** (private registries, ECR/ACR, immutable tags, access control, signing) → **runtime hardening** (`docker run` flags: non-root, read-only, drop capabilities, no-new-privileges, limits, seccomp/AppArmor, no `--privileged`, no docker.sock) → **Docker daemon and host security** (rootless mode, userns-remap, TLS on the API, patching, CIS Docker Benchmark/Docker Bench) → **network and secrets handling** → **sandboxed runtimes** (gVisor, Kata) → **runtime detection with Falco** (rules, example) → **container escape history and lessons** → a **container security checklist** → common mistakes → viva → master sheet.

---

Absolutely mate. 😤🔥 You built and pushed containers in Unit I and deployed them in the Unit III pipeline. Part 4 asks: **how could an attacker abuse them, and how do we stop it?** (Syllabus: "container security".)

---

# 1️⃣ WHY CONTAINERS NEED SPECIAL SECURITY 📦

```
Unit I: a container is NOT a mini-VM. It is a normal Linux PROCESS with fences (namespaces + cgroups) that SHARES the host kernel.
→ A kernel bug, a misconfiguration (e.g., --privileged) or a mounted docker.sock can let code inside the container reach the HOST.
```

| VM | Container |
|---|---|
| Separate guest kernel; hypervisor boundary | **Shared host kernel**; boundary is Linux features |
| Strong isolation | Lighter, **weaker isolation by default** |
| Attack must break the hypervisor | Attack may need only a kernel flaw, a misconfig, or a powerful mount |

So container security = **harden the image + harden the runtime + harden the host + monitor**.

---

# 2️⃣ ISOLATION MECHANISMS (WHAT PROTECTS YOU) 🧱

| Mechanism | What it limits | Notes |
|---|---|---|
| **Namespaces** (PID, NET, MNT, UTS, IPC, USER) | What the process can **see** | USER namespace maps container-root to an unprivileged host user (not default in Docker) |
| **cgroups** | What it can **use** (CPU, memory, PIDs, I/O) | Stops resource exhaustion/DoS (`--memory`, `--cpus`, `--pids-limit`) |
| **Linux capabilities** | Splits "root" into ~40 privileges (e.g., `NET_ADMIN`, `SYS_ADMIN`) | Docker drops many by default; **drop ALL, add back only what's needed** |
| **seccomp** | Filters **system calls** | Docker's default profile blocks dozens of dangerous syscalls (never disable with `seccomp=unconfined`) |
| **AppArmor / SELinux** | Mandatory access control on files/processes | Default profiles on Ubuntu (AppArmor) / RHEL (SELinux) |
| **Read-only root filesystem** | Prevents writing/tampering inside the container | `--read-only` + `tmpfs` for temp dirs |
| **no-new-privileges** | Stops gaining privileges via setuid binaries | `--security-opt no-new-privileges:true` |
| **Rootless mode / userns-remap** | Daemon and containers don't run as host root | Strong mitigation for escapes |

---

# 3️⃣ THE CONTAINER THREAT MODEL ⭐⭐

```
 DEVELOPER ─▶ DOCKERFILE ─▶ BUILD ─▶ IMAGE ─▶ REGISTRY ─▶ HOST + DAEMON ─▶ CONTAINER RUNTIME ─▶ ORCHESTRATOR (K8s)
  (secrets    (bad base,    (secrets  (vulns, (public/     (exposed API,     (privileged, mounts,   (RBAC, network,
   in code)    root user)    in layers) malware) tamper)    old kernel)       root user, no limits)   secrets)  → Part 5
```

| Stage | Threats | Controls |
|---|---|---|
| **Image/base** | Vulnerable OS packages, malware, typosquatted public images, huge attack surface | Minimal, trusted, pinned base images; scan; update regularly |
| **Dockerfile/build** | Secrets in `ENV`/`ARG`/layers, `curl | sh`, running as root, unpinned packages | Hardened Dockerfile, BuildKit secrets, multi-stage, Hadolint |
| **Registry** | Tampering, unauthorized pulls/pushes, stale vulnerable images | Private registry, RBAC, immutable tags, scanning, signing |
| **Host/daemon** | Exposed Docker API (2375), outdated kernel/runtime, docker group = root | Rootless, TLS, patching, restricted group, CIS benchmark |
| **Runtime** | Privileged containers, host mounts, `docker.sock`, excess capabilities, resource abuse | Hardened `docker run`/K8s securityContext, limits, seccomp/AppArmor |
| **Network** | Lateral movement between containers | User-defined networks, network policies, egress filtering |
| **Secrets** | Env vars in `docker inspect`, files in images | Runtime secret injection, secret managers (Part 6) |
| **Monitoring** | Undetected abuse | Falco, audit logs, metrics (Unit IV) |

---

# 4️⃣ SECURE IMAGES ⭐⭐⭐

## 4.1 Choose small, trusted base images

| Base image | Size/surface | Notes |
|---|---|---|
| `ubuntu`, `debian` (full) | Large; many packages | More CVEs, more tools for attackers |
| `python:3.12-slim` | Medium-small | Good balance for Python |
| `alpine` | Very small (musl libc) | Fewer CVEs; check compatibility |
| **Distroless** (`gcr.io/distroless/...`) | Tiny; no shell, no package manager | Hard for attackers to "live off the land"; harder to debug |
| `scratch` | Empty | For static binaries (Go) |
| **Hardened/minimal vendor images** (e.g., Chainguard, Docker Hardened Images, Red Hat UBI minimal) | Curated, frequently patched, often with SBOM/signatures | Check current offerings and terms |

Rules: use **official/verified publisher** images, **pin versions** (`python:3.12-slim`, best **by digest** `@sha256:...`), **rebuild regularly** to pick up patches, and avoid `:latest`.

## 4.2 Dockerfile hardening: insecure vs secure (tested with Hadolint) ⭐⭐⭐

```dockerfile
# ✘ INSECURE (demo/vuln/Dockerfile)                 # ✔ SECURE (demo/secure/Dockerfile)
FROM python:3.8                                     FROM python:3.12-slim
ENV SECRET_KEY=hardcoded-secret                     ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
ADD . /app                                          WORKDIR /app
WORKDIR /app                                        COPY requirements.txt .
RUN apt-get update && apt-get install -y curl       RUN pip install --no-cache-dir -r requirements.txt
RUN pip install -r requirements.txt                 COPY app.py .
EXPOSE 22 5000                                      RUN useradd --create-home --uid 10001 appuser
CMD python app.py                                   USER 10001
                                                    EXPOSE 5000
                                                    HEALTHCHECK --interval=30s --timeout=3s \
                                                      CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:5000/health')" || exit 1
                                                    CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "2", "app:app"]
```

| Problem in the insecure version | Why it's dangerous | Fix in the secure version |
|---|---|---|
| `FROM python:3.8` (old, full) | End-of-life Python + big OS image = many CVEs | Current `slim` image, pinned tag |
| `ENV SECRET_KEY=...` | Secret baked into image metadata; visible with `docker inspect`/`history` | Inject at runtime (env var by name, secret manager) |
| `ADD . /app` | Copies everything (incl. `.git`, `.env`), can fetch URLs/extract archives | `COPY` only needed files + `.dockerignore` |
| `apt-get install curl` (no cleanup, unpinned) | Extra tools for attackers; bigger image; cache left behind | Install nothing unnecessary |
| `pip install` without `--no-cache-dir` | Larger layers | `--no-cache-dir` |
| Copy code **before** installing deps | Poor caching (Unit I) | Copy requirements first |
| **Runs as root** | Escape/compromise = root in container | `USER 10001` non-root |
| `EXPOSE 22` | Suggests SSH in a container (anti-pattern) | Expose only the app port; use `exec`, not SSH |
| `CMD python app.py` (Flask dev server, debug) | Dev server is not for production | `gunicorn` (exec form) |
| No `HEALTHCHECK` | Orchestrators can't detect a broken container | Healthcheck |

Hadolint result (tested): the insecure Dockerfile **fails** (exit 1); the secure one is **clean**. Typical Hadolint rules: DL3006/DL3007 (tag versions), DL3008/DL3013 (pin packages), DL3020 (use COPY not ADD), DL3002 (last user should not be root), DL3059 (consolidate RUN).

## 4.3 Multi-stage builds (smaller, safer)

```dockerfile
# stage 1: build with compilers and dev tools
FROM python:3.12 AS build
WORKDIR /src
COPY requirements.txt .
RUN pip wheel --no-cache-dir --wheel-dir /wheels -r requirements.txt

# stage 2: runtime image has ONLY what is needed (no compilers, no pip cache, no source tests)
FROM python:3.12-slim
WORKDIR /app
COPY --from=build /wheels /wheels
RUN pip install --no-cache-dir --no-index --find-links=/wheels /wheels/* && rm -rf /wheels
COPY app.py .
USER 10001
CMD ["gunicorn", "--bind", "0.0.0.0:5000", "app:app"]
```

## 4.4 Never put secrets in images ⚠️

```bash
docker history --no-trunc myimage          # shows every layer's command, including ENV/ARG/RUN with secrets
docker inspect myimage | grep -i secret    # ENV values are readable by anyone who can pull the image
```

Even if a later layer deletes the file, the secret still exists in the **earlier layer**. Use **runtime injection** or **BuildKit secret mounts** (Part 2), and add a `.dockerignore`:

```
.git
.env
*.pem
*.key
venv
__pycache__
tests
Jenkinsfile
```

## 4.5 Image hygiene summary ✅

```
✔ minimal trusted base, pinned (digest) ✔ multi-stage ✔ non-root USER ✔ COPY not ADD ✔ no secrets ✔ remove build tools/package caches
✔ HEALTHCHECK ✔ one process per container ✔ labels (source, version) ✔ rebuild on base-image updates ✔ scan before and after push ✔ sign
```

---

# 5️⃣ IMAGE SCANNING ⭐⭐⭐

| Tool | Notes |
|---|---|
| **Trivy** | OS + language dependencies, secrets, misconfig, SBOM; CLI/CI friendly (tested modes in Part 2). **Pin and verify the tool itself** (March 2026 incident, Part 2) |
| **Grype + Syft** (Anchore) | Grype scans images/SBOMs; Syft generates SBOMs |
| **Docker Scout** | Built into Docker Desktop/Hub; policy and recommendations |
| **Clair**, **Snyk Container**, **Prisma Cloud**, **Aqua**, **Amazon Inspector (ECR)**, **Microsoft Defender for Containers** | Registry/enterprise scanning |

```bash
trivy image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 myapp:1.0     # CI gate
trivy image --scanners vuln,secret,misconfig myapp:1.0                             # include embedded secrets and config issues
grype myapp:1.0 --fail-on high
docker scout cves myapp:1.0
```

When to scan: **(1)** on every build in CI, **(2)** on push to the registry (ECR scan-on-push / Inspector continuous scanning), **(3)** **continuously/rescan** images already deployed (new CVEs appear after release), **(4)** at admission in Kubernetes (Part 5).

Interpreting results: sort by **fix available + exploitability + exposure**; most findings come from the **base image**: updating/rebuilding or switching to a smaller base often removes most of them. Document accepted risks in `.trivyignore` with an expiry.

---

# 6️⃣ REGISTRY SECURITY ⭐

| Control | Detail |
|---|---|
| **Private registry** | Docker Hub private repos, **AWS ECR**, **Azure ACR**, Harbor, GitHub Container Registry |
| **Access control** | IAM/RBAC per repository: CI can **push**, clusters can only **pull**; no shared admin credentials; short-lived tokens (ECR `get-login-password`) |
| **Immutable tags** | ECR "tag immutability" so a version can't be overwritten silently |
| **Scan on push** | ECR basic/enhanced scanning (Inspector) |
| **Signing and verification** | cosign signatures; admission policies verify before pods start (Parts 2, 5) |
| **Pull through cache/mirrors** | Reduce dependency on public registries and rate limits; scan what enters |
| **Lifecycle policies** | Delete old/untagged images; keep recent known-good versions for rollback |
| **Encryption/TLS and network** | Private endpoints; encryption at rest |
| **Audit** | Who pushed/pulled what (CloudTrail for ECR) |

Hub notes (Unit I): use **access tokens** instead of passwords; beware public-image typosquatting; check publisher badges ("Docker Official Image", "Verified Publisher").

---

# 7️⃣ RUNTIME HARDENING ⭐⭐⭐ (`docker run` FLAGS)

## 7.1 The hardened run command (used in the Part 8 pipeline)

```bash
docker run -d --name app \
  --user 10001:10001 \                    # non-root (or rely on USER in the image)
  --read-only --tmpfs /tmp \              # immutable filesystem; writable temp only
  --cap-drop ALL \                        # drop every Linux capability (add back only what's required with --cap-add)
  --security-opt no-new-privileges:true \ # block privilege escalation via setuid
  --memory 256m --cpus 0.5 --pids-limit 100 \   # resource limits (anti-DoS / fork bombs)
  -p 127.0.0.1:5000:5000 \                # bind to localhost (or a private interface) unless it must be public
  -e DB_PASSWORD \                        # pass a secret BY NAME from the environment (value not on the command line)
  --restart unless-stopped \
  myapp:1.0
```

| Flag | Purpose |
|---|---|
| `--user` | Run as non-root |
| `--read-only` / `--tmpfs` | Read-only root FS; writable memory-backed temp |
| `--cap-drop ALL` / `--cap-add X` | Minimal capabilities (e.g., `NET_BIND_SERVICE` to bind port 80 as non-root) |
| `--security-opt no-new-privileges:true` | No privilege gain |
| `--security-opt seccomp=profile.json` / `apparmor=profile` | Custom/stricter syscall/file policies (default profiles are already good: don't use `unconfined`) |
| `--memory`, `--cpus`, `--pids-limit` | Resource limits |
| `-p 127.0.0.1:...` | Limit exposure |
| `--network` (user-defined) | Isolate groups of containers; avoid `--network host` |
| `--restart` | Availability |

## 7.2 Things you must NOT do ⚠️

| Dangerous option | Why |
|---|---|
| **`--privileged`** | Gives (almost) all capabilities and device access: effectively root on the host |
| **Mounting `/var/run/docker.sock`** into a container | Whoever controls the container controls the Docker daemon = root on the host |
| **`-v /:/host`** or mounting sensitive host paths (`/etc`, `/proc`, `/sys`, `/var/lib/docker`) | Direct host access |
| `--pid=host`, `--net=host`, `--ipc=host`, `--uts=host` | Breaks namespace isolation |
| `--cap-add SYS_ADMIN` / `ALL` | Near-privileged |
| `--security-opt seccomp=unconfined` / `apparmor=unconfined` | Removes syscall/MAC protection |
| Running as root with writable root FS and no limits | Easy post-exploitation, resource exhaustion |
| Publishing the **Docker daemon** TCP port 2375 without TLS | Unauthenticated remote root |
| Storing secrets in env vars visible via `docker inspect` on shared hosts | Anyone with Docker access can read them (use secrets mechanisms) |

Quick checks: `docker inspect --format '{{.HostConfig.Privileged}} {{.Config.User}} {{.HostConfig.ReadonlyRootfs}} {{.HostConfig.CapDrop}}' app` and `docker ps --quiet | xargs docker inspect --format '{{.Name}} {{.HostConfig.Privileged}}'`.

---

# 8️⃣ DOCKER DAEMON AND HOST SECURITY ⭐⭐

| Area | Hardening |
|---|---|
| **Daemon access** | `docker` group membership = root-equivalent: restrict it; never expose the API on TCP without **mutual TLS** (`--tlsverify`); use SSH contexts (`docker context`) for remote access |
| **Rootless mode** | Run the daemon and containers as a normal user (`dockerd-rootless-setuptool.sh install`): major mitigation for escapes (some features limited) |
| **User namespace remap** | `"userns-remap": "default"` in `/etc/docker/daemon.json`: container root ≠ host root |
| **Daemon config** | `"no-new-privileges": true`, `"live-restore": true`, `"icc": false` (inter-container comms), log rotation, default ulimits, `"userland-proxy": false` where suitable |
| **Host OS** | Minimal container-optimized OS (Bottlerocket, Flatcar, Amazon Linux 2023), automatic security updates, current kernel, SSH hardened, auditd, firewall |
| **Runtime patches** | Keep Docker/containerd/runc updated (container-escape CVEs are fixed in runtime releases) |
| **File integrity & auditing** | auditd rules for `/var/lib/docker`, `/etc/docker`, docker socket; ship logs (Unit IV) |
| **CIS Docker Benchmark** | Prescriptive checklist; audit with **Docker Bench for Security** (`docker-bench-security.sh`) or Trivy/Inspec |

Example `/etc/docker/daemon.json`:

```json
{
  "userns-remap": "default",
  "no-new-privileges": true,
  "live-restore": true,
  "icc": false,
  "log-driver": "json-file",
  "log-opts": { "max-size": "10m", "max-file": "3" }
}
```

(Apply after testing; `userns-remap` changes volume ownership behavior.)

---

# 9️⃣ NETWORK AND SECRETS FOR CONTAINERS 🌐🔑

```
NETWORK: user-defined bridge networks per application (DNS by name, isolation) ; don't use --network host ; publish only needed ports ;
         bind published ports to private interfaces ; egress filtering (iptables/firewall/K8s NetworkPolicy) ; TLS between services (mTLS via mesh) ; no SSH servers in containers
SECRETS: never in image/Dockerfile/ENV defaults ; prefer files/secret stores over env vars where possible ;
         Docker Swarm secrets (/run/secrets), Kubernetes Secrets + external secret managers (Part 6), Vault agent/sidecar, AWS Secrets Manager via role
         BuildKit --mount=type=secret for build-time secrets ; rotate ; restrict who can `docker inspect`/`exec`
```

---

# 🔟 SANDBOXED RUNTIMES (EXTRA ISOLATION) 🧪

| Runtime | Idea | Trade-off |
|---|---|---|
| **gVisor (runsc)** | User-space kernel intercepts syscalls so containers don't talk to the host kernel directly | Some overhead/compat limits |
| **Kata Containers** | Each container/pod runs in a lightweight **micro-VM** with its own kernel | More memory/startup cost; strong isolation |
| **AWS Firecracker** | Micro-VM tech behind Lambda/Fargate | Managed by provider |
| **Confidential containers** | Hardware-encrypted memory (TEE) | Emerging (Part 7) |

Use for **multi-tenant or untrusted code** (CI runners for forks, SaaS plugins).

---

# 1️⃣1️⃣ RUNTIME DETECTION WITH FALCO ⭐⭐

> **Falco** (CNCF) watches **kernel events** (syscalls via eBPF) and alerts on **suspicious behavior** inside containers and hosts, using readable rules.

Examples of what it detects: a **shell spawned in a container**, reading `/etc/shadow`, writing to `/bin`, unexpected outbound connections, privilege escalation, crypto-miner processes, container started with privileged mode.

Rule example:

```yaml
- rule: Terminal shell in container
  desc: A shell was spawned in a container with an attached terminal
  condition: >
    spawned_process and container and shell_procs and proc.tty != 0 and container_entrypoint
  output: >
    Shell opened in container (user=%user.name container=%container.name image=%container.image.repository
    shell=%proc.name parent=%proc.pname cmdline=%proc.cmdline)
  priority: NOTICE
  tags: [container, shell, mitre_execution]
```

Quick test: run Falco on the host, then `docker exec -it app sh` → Falco prints the alert. Ship alerts to **Falcosidekick** → Slack/Alertmanager/Loki (Unit IV observability): detection becomes part of your monitoring stack. Alternatives: **Tetragon (Cilium)**, **Tracee (Aqua)**, cloud workload protection (GuardDuty Runtime Monitoring, Defender for Containers).

---

# 1️⃣2️⃣ CONTAINER ESCAPES: HISTORY AND LESSONS 📰

(Public vulnerability history, simplified.)

| Event | Lesson |
|---|---|
| **runc CVE-2019-5736 (2019)** | A malicious container could overwrite the host `runc` binary → host root. Lesson: patch the **runtime**, run rootless/non-root, restrict who can run untrusted images |
| **"Leaky Vessels" runc/BuildKit flaws (Jan 2024, e.g., CVE-2024-21626)** | File-descriptor leaks enabled escapes during container start/build. Lesson: keep runc/BuildKit updated; don't build untrusted Dockerfiles on sensitive hosts |
| **Exposed Docker API (2375)** attacks | Internet scanners find unauthenticated daemons and deploy crypto-miners. Lesson: never expose; TLS + auth + firewall |
| **Cryptojacking via poisoned public images** | Malicious images on public registries mine cryptocurrency. Lesson: trust only verified images, scan, restrict egress |

---

# 1️⃣3️⃣ CONTAINER SECURITY CHECKLIST ✅

```
BUILD:    ☐ minimal pinned base (digest)  ☐ multi-stage  ☐ non-root USER  ☐ COPY not ADD  ☐ no secrets/.env/.git in image  ☐ Hadolint clean
          ☐ scan in CI (Trivy/Grype; fail on fixable High/Critical)  ☐ SBOM generated  ☐ image signed (cosign)
REGISTRY: ☐ private + RBAC  ☐ immutable tags  ☐ scan on push + scheduled rescans  ☐ lifecycle cleanup  ☐ pull by digest in prod
RUNTIME:  ☐ non-root  ☐ --read-only + tmpfs  ☐ --cap-drop ALL (+ minimal add)  ☐ no-new-privileges  ☐ memory/CPU/pids limits  ☐ default seccomp/AppArmor
          ☐ NO --privileged  ☐ NO docker.sock mount  ☐ NO host namespaces/sensitive host mounts  ☐ healthcheck  ☐ bind to private interfaces
HOST:     ☐ Docker/containerd/runc patched  ☐ rootless or userns-remap  ☐ API not exposed (or mTLS)  ☐ minimal OS  ☐ CIS benchmark audited
OPERATE:  ☐ Falco/runtime detection  ☐ logs/metrics centralized (Unit IV)  ☐ secrets via manager  ☐ network segmentation  ☐ incident runbook
```

---

# 1️⃣4️⃣ COMMON MISTAKES 🚨

| Mistake | Impact | Fix |
|---|---|---|
| Running as root with `--privileged` "to make it work" | Host takeover | Find the exact capability/device needed |
| `docker.sock` mounted into CI containers | Daemon-level root for any compromised job | Rootless Docker, Kaniko/BuildKit builders, separate build hosts |
| `:latest` and never rebuilding | Stale vulnerable images | Pin + scheduled rebuilds |
| Secrets as `ENV` in the Dockerfile | Leaked via image/inspect | Runtime injection/secret store |
| Big full OS base + build tools in final image | Large attack surface | Slim/distroless + multi-stage |
| Scanning only once at build | New CVEs unseen | Rescan registry/running images |
| Ignoring scanner findings entirely or failing on everything | Alert fatigue/bypass | Gate on fixable High/Critical; track the rest |
| Public registry images used blindly | Malware/typosquats | Verified publishers, mirror, scan, sign |
| Exposing Docker API/SSH in containers | Remote compromise | Never; use proper access paths |
| No resource limits | DoS/noisy neighbor | memory/cpu/pids limits |

---

# 1️⃣5️⃣ EXAM ANSWER TEMPLATE ✍️

**Q. Explain container security. How do you secure Docker images and containers at build, registry and runtime?**

```
1. Intro: containers share the host kernel → weaker isolation than VMs; security must cover image, registry, host/daemon, runtime, network, secrets.
2. Isolation mechanisms: namespaces, cgroups, capabilities, seccomp, AppArmor/SELinux (table).
3. Image/build: minimal pinned base, multi-stage, non-root, no secrets, COPY, Hadolint (insecure vs secure Dockerfile table).
4. Scanning: Trivy/Grype in CI + registry + rescans; SBOM; signing (cosign).
5. Registry: private, RBAC, immutable tags, scan-on-push.
6. Runtime: docker run hardened flags (--read-only, --cap-drop ALL, no-new-privileges, limits), never --privileged/docker.sock.
7. Host/daemon: rootless/userns, API TLS, patching, CIS Docker Benchmark.
8. Runtime detection: Falco ; sandboxed runtimes (gVisor/Kata) for untrusted code.
9. Checklist + conclusion.
```

---

# 1️⃣6️⃣ VIVA QUESTIONS (PART 4) 🎯

**Q1. Why is container isolation weaker than VM isolation?** Containers share the host kernel and rely on Linux features (namespaces, cgroups), so kernel bugs or misconfigurations can lead to host compromise.

**Q2. Which Linux features isolate containers?** Namespaces, cgroups, capabilities, seccomp, AppArmor/SELinux (plus optional user namespaces).

**Q3. Name five Dockerfile security best practices.** Minimal pinned base image, multi-stage build, non-root USER, COPY instead of ADD, no secrets in layers/ENV.

**Q4. Why is `--privileged` dangerous?** It grants nearly all capabilities and device access, effectively giving root on the host.

**Q5. Why not mount `/var/run/docker.sock` in a container?** Access to the Docker socket allows creating privileged containers and controlling the daemon, i.e. root on the host.

**Q6. How do you scan images and when?** With Trivy/Grype/Docker Scout in CI, on registry push and by scheduled rescans, gating on fixable High/Critical vulnerabilities.

**Q7. What does `--cap-drop ALL` do?** Removes all Linux capabilities so the container process can only do unprivileged operations unless specific capabilities are added back.

**Q8. What is rootless Docker?** Running the daemon and containers as an unprivileged user so a container escape doesn't yield host root.

**Q9. How do you keep secrets out of images?** Don't use ENV/ARG for secrets, use runtime injection or BuildKit secret mounts, add `.dockerignore`, scan for secrets.

**Q10. What is Falco?** A CNCF runtime security tool that detects suspicious container/host behavior using syscall events and rules.

**Q11. What is a distroless image?** A minimal image with only the application and its runtime dependencies (no shell or package manager), reducing attack surface.

**Q12. How do immutable tags and digests help?** They ensure the same image content is deployed, preventing silent overwrites; digests (`@sha256`) are content-addressed.

**Q13. What is the CIS Docker Benchmark?** A security configuration guideline for Docker hosts, daemon and containers; audited with Docker Bench for Security.

**Q14. gVisor vs Kata?** Both add isolation: gVisor intercepts syscalls in user space; Kata runs containers in lightweight VMs with their own kernel.

**Q15. How would you harden a `docker run`?** Non-root user, read-only root filesystem with tmpfs, drop all capabilities, no-new-privileges, memory/CPU/pids limits, bind to private interfaces, pass secrets at runtime.

---

# 🧠 PART 4 MASTER SHEET

```
CONTAINER = process with fences sharing the host kernel → harden IMAGE + REGISTRY + RUNTIME + HOST + monitor
ISOLATION: namespaces (see) · cgroups (use) · capabilities (privileges) · seccomp (syscalls) · AppArmor/SELinux · read-only FS · no-new-privileges · rootless/userns
IMAGE: minimal trusted pinned (digest) base · multi-stage · USER non-root · COPY not ADD · no secrets (ENV/ARG/layers) · .dockerignore · HEALTHCHECK · Hadolint clean
SCAN: Trivy/Grype/Scout/Inspector in CI + on push + scheduled rescans ; gate fixable High/Critical ; SBOM ; sign (cosign) ; verify at admission
REGISTRY: private, RBAC, immutable tags, scan-on-push, lifecycle policies, short-lived tokens, audit
RUNTIME: --user · --read-only+tmpfs · --cap-drop ALL · no-new-privileges · memory/cpus/pids limits · default seccomp/AppArmor · bind private
         NEVER: --privileged · docker.sock mount · host namespaces/sensitive mounts · seccomp=unconfined · exposed 2375
HOST: patch runtime (runc CVEs) · rootless/userns-remap · API mTLS · minimal OS · CIS Docker Benchmark / Docker Bench
DETECT: Falco/Tetragon/Tracee (+ Falcosidekick → Alertmanager/Loki) ; sandbox: gVisor/Kata/Firecracker
SECRETS: runtime injection, secret managers, BuildKit secret mounts, rotate
```

---

## 🫡 PART 4 STATUS

You can explain container isolation limits, harden Dockerfiles and `docker run` settings, scan and sign images, secure registries and hosts, and detect runtime threats with Falco.

**STOP here.** Next up:

> **PART 5 — Kubernetes Security (RBAC, Pod Security, NetworkPolicy, admission, secrets, runtime, EKS) ☸️**
