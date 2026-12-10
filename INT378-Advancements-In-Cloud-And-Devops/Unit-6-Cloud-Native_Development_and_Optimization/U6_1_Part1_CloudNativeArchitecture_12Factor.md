# 🟢 UNIT VI — PART 1: CLOUD-NATIVE ARCHITECTURE AND THE 12-FACTOR APP

> **Covered in this document:** Unit VI roadmap → what **cloud-native** means (CNCF definition, pillars, cloud-native vs "cloud-hosted") → monolith vs microservices vs serverless → the **migration strategies (6 Rs)** → **cloud-native building blocks** (containers, orchestration, service mesh, declarative APIs, immutable infrastructure, CI/CD, observability) → the **12-factor app methodology**, factor by factor, with violations, fixes, code and links to Units I-V → beyond 12 factors → **cloud-native design patterns** (API gateway, service discovery, retry with backoff, circuit breaker, bulkhead, timeouts, idempotency, saga, CQRS/event sourcing, sidecar, strangler fig) with **tested code** → data in cloud-native systems (stateless apps, managed databases, caching, eventual consistency, CAP) → scalability and resilience principles → **twelve-factor checklist** → an end-to-end **12-factor Flask app** (tested) → common mistakes → viva → master sheet.

---

Absolutely mate. 😤🔥 Unit VI is the last unit. Same system as Units I-V:

> Absolute scratch → intuition → concept → diagram → code → dry run → practical thinking → exam/viva → STOP.

Your Unit VI syllabus is:

> **Cloud-Native Development and Optimization:** Cloud-native architecture, emphasizing the 12-factor app methodology and serverless architectures, cloud cost optimization strategies, billing models, and cost monitoring, Governance, compliance auditing, and secure cloud architecture.

Practicals attached to this unit:

```
Practical 10 → Develop and deploy a serverless application using AWS Lambda, integrate it with API Gateway (optional), test function execution,
               monitor logs using CloudWatch, and analyze execution metrics
Practical 11 → Analyze AWS Cost Explorer and billing reports, implement cloud cost optimization strategies, configure AWS Budgets with alerts,
               identify underutilized resources, and recommend cost-saving measures based on usage analysis
```

---

# 🚀 UNIT VI — ROADMAP

```
PART 1 — Cloud-Native Architecture + the 12-Factor App ⭐                               (this file)
PART 2 — Serverless Architecture (Lambda, API Gateway, events, Step Functions, patterns) 🔥
PART 3 — Cloud Cost Optimization Strategies + Billing Models 💰
PART 4 — Cost Monitoring and FinOps Tooling (Cost Explorer, Budgets, CUR, anomaly detection, tagging) 📊
PART 5 — Governance and Compliance Auditing (multi-account, guardrails, Config, audit evidence) 📜
PART 6 — Secure Cloud Architecture (Well-Architected, reference designs, DR patterns) 🏛️
PART 7 — Practical Lab Guide (Practical 10: Lambda + Practical 11: Cost optimization) 🧪

🏆 GRAND CONSOLIDATION — revision, tables, calculators, 30 viva Qs, traps, master sheet
```

---

# 1️⃣ WHAT IS "CLOUD-NATIVE"? ⭐⭐⭐

## 1.1 The problem with "lift and shift"

```
LIFT-AND-SHIFT: copy an old on-premises app onto a cloud VM unchanged.
Result: you pay cloud prices but keep old limits: fixed-size servers, manual deployments, one big failure domain, slow releases, no elasticity.
CLOUD-NATIVE: design and build the app FOR the cloud so it exploits elasticity, automation, managed services and resilience from day one.
```

## 1.2 Definition (CNCF) ⭐

> **Cloud-native technologies empower organizations to build and run scalable applications in modern, dynamic environments such as public, private and hybrid clouds.** Containers, service meshes, microservices, immutable infrastructure and declarative APIs exemplify this approach. These techniques enable **loosely coupled systems that are resilient, manageable and observable**. Combined with robust automation, they allow engineers to make **high-impact changes frequently and predictably with minimal toil**. (Cloud Native Computing Foundation, paraphrased.)

## 1.3 Cloud-native vs cloud-hosted ⭐

| | **Cloud-hosted / lift-and-shift** | **Cloud-native** |
|---|---|---|
| Design | Built for fixed servers | Built for elastic, distributed cloud |
| Architecture | Monolith, stateful, tightly coupled | Microservices/functions, stateless, loosely coupled |
| Scaling | Vertical, manual | Horizontal, automatic |
| Failure model | "Don't fail" (pets) | "Expect failure" (cattle), self-healing |
| Deployment | Infrequent, manual | CI/CD, many times a day (Unit III) |
| Infrastructure | Hand-configured servers | IaC, immutable (Unit II) |
| Data | One big shared DB | Managed, per-service data stores |
| Operations | Reactive | Observability-driven (Unit IV) |
| Cost | Pay for peak capacity 24×7 | Pay for what you use; optimize continuously (Parts 3-4) |

## 1.4 The characteristics (memorize) ✅

```
1. MICROSERVICES / FUNCTIONS    small independently deployable services around business capabilities
2. CONTAINERS (or serverless)   portable, lightweight packaging (Unit I)
3. DYNAMIC ORCHESTRATION        Kubernetes/ECS/serverless platforms schedule, scale and heal workloads
4. API-FIRST / LOOSE COUPLING   communicate through well-defined APIs and events
5. STATELESS PROCESSES          state lives in backing services, so any instance can serve any request
6. AUTOMATION                   CI/CD, IaC, GitOps; no manual snowflakes (Units II-III)
7. RESILIENCE                   timeouts, retries, circuit breakers, redundancy, graceful degradation
8. OBSERVABILITY                metrics, logs, traces, SLOs (Unit IV)
9. SECURITY BY DESIGN           zero trust, least privilege, secrets management (Unit V)
10. ELASTIC + COST-AWARE        scale to demand, pay-per-use, FinOps (Parts 3-4)
```

---

# 2️⃣ ARCHITECTURE STYLES: MONOLITH → MICROSERVICES → SERVERLESS ⭐⭐⭐

```
MONOLITH                         MICROSERVICES                              SERVERLESS / EVENT-DRIVEN
┌──────────────────────┐        ┌───────┐ ┌───────┐ ┌───────┐             event ─▶ [function] ─▶ event ─▶ [function]
│ UI + Orders + Payments│        │ Users │ │Orders │ │Payment│             (managed runtime, scale-to-zero,
│ + Inventory + Reports │        │service│ │service│ │service│              pay per execution, no servers to manage)
│ one codebase, one DB  │        └──┬────┘ └──┬────┘ └──┬────┘
└──────────────────────┘           │ own DB  │ own DB  │ own DB    (API/events between services)
```

| | Monolith | Microservices | Serverless (FaaS + managed services) |
|---|---|---|---|
| Deployable unit | Whole app | Each service | Each function |
| Scaling | Scale everything together | Scale services independently | Automatic per event, to zero |
| Team model | One big team | Small autonomous teams (two-pizza, Unit I/III) | Small teams, product-focused |
| Complexity | Simple to start, hard later | **Distributed-system complexity** (network, consistency, tracing) | Event flows, limits, cold starts, vendor-specific |
| Failure blast radius | Whole app | Per service | Per function |
| Tech freedom | One stack | Polyglot | Per function runtime |
| Ops burden | Manage servers | Manage clusters/platform | **Least** (provider-managed) |
| Cost | Fixed capacity | Per-service capacity | **Pay per use** (can be cheapest for spiky load, expensive at constant high load) |
| Best for | Small apps, early startups, tight domains | Large, evolving systems and many teams | Spiky/event-driven workloads, glue, APIs, automation |

**Honest advice:** start with a well-structured **modular monolith** unless you have scale or team pressure; microservices add operational cost. (Netflix/Amazon/Uber in Unit I moved to microservices because of scale and organization size.)

## 2.1 Microservices: benefits and costs ⚖️

| Benefits | Costs/Challenges |
|---|---|
| Independent deploy/scale/failure | Network latency, partial failures |
| Team autonomy, faster releases | Distributed data consistency (no cross-service ACID transactions) |
| Technology flexibility | Operational complexity: service discovery, tracing, versioning |
| Fault isolation | Testing across services; contract testing needed |
| Matches Conway's Law (Unit III) | Needs strong DevOps/observability maturity |

---

# 3️⃣ MIGRATION STRATEGIES: THE 6 Rs ⭐⭐

| R | Meaning | Effort | Example |
|---|---|---|---|
| **Rehost** | Lift-and-shift to VMs | Low | Move a VM to EC2 (Unit I Practical 1) |
| **Replatform** | Lift, tinker and shift: small optimizations | Low-Med | Move self-managed MySQL to RDS |
| **Repurchase** | Replace with SaaS | Med | CRM → Salesforce |
| **Refactor / Re-architect** | Redesign as cloud-native | **High** | Monolith → microservices/serverless |
| **Retire** | Turn off what's not needed | Low | Decommission unused apps |
| **Retain** | Keep on-premises (for now) | None | Compliance/latency reasons |
| *(Relocate)* | Move VMware workloads to cloud without changes | Low | VMware Cloud on AWS |

Common approach: **strangler fig** (Unit III Part 6): put a facade in front of the legacy system and gradually replace pieces with cloud-native services.

---

# 4️⃣ CLOUD-NATIVE BUILDING BLOCKS 🧱

| Block | Role | You met it in |
|---|---|---|
| **Containers + registries** | Portable packaging | Unit I (Docker) |
| **Orchestration** (Kubernetes, ECS, Fargate) | Scheduling, scaling, self-healing | Unit I/V |
| **Serverless platforms** (Lambda, Cloud Functions, Azure Functions) | Run code without servers | Part 2 |
| **Service mesh** (Istio, Linkerd) | mTLS, retries, traffic shifting, telemetry for service-to-service calls | Unit IV/V |
| **API gateway** | Single entry: auth, rate limits, routing | Part 2 |
| **Messaging/eventing** (SQS, SNS, EventBridge, Kafka) | Decoupling, async | Unit I |
| **Managed databases/caches** (RDS/Aurora, DynamoDB, ElastiCache) | Offload ops | Unit I |
| **Declarative APIs + IaC + GitOps** | Desired state, reproducibility | Unit II/III |
| **CI/CD** | Fast safe delivery | Unit III |
| **Observability** | Understand running systems | Unit IV |
| **Security/policy** | IAM, secrets, admission, scanning | Unit V |
| **FinOps** | Cost visibility and optimization | Parts 3-4 |

---

# 5️⃣ THE TWELVE-FACTOR APP METHODOLOGY ⭐⭐⭐⭐ (CORE SYLLABUS ITEM)

> **The Twelve-Factor App** is a methodology (written by engineers at Heroku, ~2011, by Adam Wiggins) for building **software-as-a-service apps** that are **portable, scalable, deployable on modern cloud platforms** and suitable for **continuous deployment**. It is now maintained as an open-source project.

## 5.1 Overview table (the 12 at a glance) ⭐

| # | Factor | One-line rule | Typical cloud tool |
|---|---|---|---|
| I | **Codebase** | One codebase in version control, many deploys | Git |
| II | **Dependencies** | Explicitly declare and isolate dependencies | `requirements.txt`, `package.json`, Docker |
| III | **Config** | Store config in the **environment** | Env vars, Secrets Manager, Parameter Store |
| IV | **Backing services** | Treat databases/queues/caches as **attached resources** | RDS, SQS, Redis via URLs |
| V | **Build, release, run** | Strictly separate build, release and run stages | CI/CD, immutable images |
| VI | **Processes** | Execute the app as one or more **stateless** processes | Containers, Lambda |
| VII | **Port binding** | Export services via **port binding** (self-contained) | Gunicorn on `$PORT` |
| VIII | **Concurrency** | Scale out via the **process model** | Auto Scaling, K8s replicas |
| IX | **Disposability** | Fast startup and **graceful shutdown**; robust against sudden death | SIGTERM handling, spot instances |
| X | **Dev/prod parity** | Keep development, staging and production as **similar** as possible | Docker, IaC |
| XI | **Logs** | Treat logs as **event streams** (stdout) | CloudWatch, Loki (Unit IV) |
| XII | **Admin processes** | Run admin/management tasks as **one-off processes** | `kubectl exec/job`, ECS run-task, migrations |

Memory trick: **C**odebase, **D**ependencies, **C**onfig, **B**acking services, **B**uild-release-run, **P**rocesses, **P**ort binding, **C**oncurrency, **D**isposability, **D**ev/prod parity, **L**ogs, **A**dmin processes.

## 5.2 Factor I: Codebase 📁

```
RULE: One codebase tracked in version control; MANY deploys (dev, staging, prod) of the SAME codebase at different versions.
✘ VIOLATIONS: copy-pasting code between repos for each environment; shared code duplicated in many apps; "prod branch" with different code
✔ FIX: one repo per app/service (shared code → libraries/packages); environments differ only by CONFIG, not code; Git branching/trunk-based (Unit III)
```

## 5.3 Factor II: Dependencies 📦

```
RULE: Declare ALL dependencies explicitly (manifest) and isolate them (virtualenv/container) ; never rely on system-wide packages "being there".
✘ VIOLATION: "works on my machine because curl/ImageMagick/libX happens to be installed"
✔ FIX: requirements.txt/package.json with PINNED versions + lockfile; Dockerfile installs everything; same artifact everywhere (Unit I/V supply-chain: pin and scan)
```

```text
# requirements.txt (pinned)
flask==3.1.3
gunicorn==23.0.0
```

## 5.4 Factor III: Config ⚙️ (most examined)

```
RULE: Strict separation of CONFIG (things that vary between deploys: DB URLs, credentials, API keys, feature flags, hostnames) from CODE; store config in ENVIRONMENT VARIABLES.
TEST: could you open-source the codebase right now without leaking any credential? If not, config is in code.
✘ VIOLATIONS: hard-coded DB_URL in app.py; config/prod.yml committed with passwords; "if ENV == 'prod'" branches
✔ FIX: os.environ["DATABASE_URL"]; secrets from Secrets Manager/Vault injected at runtime (Unit V Part 6); per-environment values in the platform (Lambda env vars, ECS task def, K8s ConfigMap/Secret)
```

```python
import os
DATABASE_URL = os.environ["DATABASE_URL"]            # fail fast if missing
GREETING = os.environ.get("GREETING", "Hello")       # sensible default for non-secret config
```

Note: env vars are simple but can leak (crash dumps, `docker inspect`); for secrets prefer mounted files/secret managers (Unit V).

## 5.5 Factor IV: Backing services 🔌

```
RULE: A backing service (database, queue, cache, SMTP, object store, third-party API) is an ATTACHED RESOURCE reached via a URL/locator in config. Swap local MySQL for RDS by changing config, not code.
✔ EXAMPLE: DATABASE_URL=postgresql://user:pass@host:5432/app ; REDIS_URL=redis://cache:6379/0 ; S3 bucket name from env
✔ BENEFITS: replace a failing DB, switch providers, point staging at a test service
```

## 5.6 Factor V: Build, release, run 🏗️

```
BUILD   (code + dependencies → executable ARTIFACT, e.g., Docker image)         ← CI (Unit III)
RELEASE (artifact + CONFIG → a numbered immutable RELEASE)                       ← deploy tooling
RUN     (launch release processes in the execution environment)                  ← orchestrator/runtime
RULES: strict separation ; every release has a unique ID (build number/Git SHA) ; releases are IMMUTABLE ; rollback = redeploy an older release ; never edit code in production
```

Connects to **"build once, deploy many"** (Unit III) and **immutable infrastructure** (Unit II).

## 5.7 Factor VI: Processes (stateless) 🔄

```
RULE: The app executes as one or more STATELESS, SHARE-NOTHING processes. Any data that must persist lives in a stateful backing service (database, object store, cache).
✘ VIOLATIONS: sticky sessions; storing uploads/sessions on local disk; in-memory counters assumed to survive restarts
✔ FIX: sessions in Redis/DB/JWT; uploads to S3; background state in queues/DB ; local disk/memory only as a short single-request cache
WHY: instances come and go (autoscaling, spot, deployments); any instance must be able to serve any request.
```

## 5.8 Factor VII: Port binding 🔌

```
RULE: The app is SELF-CONTAINED and exports its service by binding to a PORT (given by the environment) ; it doesn't depend on an external web server injected at runtime (e.g., a Tomcat/Apache container).
✔ Python: gunicorn --bind 0.0.0.0:$PORT app:app ; Node: app.listen(process.env.PORT) ; one app can become another app's backing service via its URL
```

## 5.9 Factor VIII: Concurrency 📈

```
RULE: Scale OUT via the PROCESS MODEL: run more processes (and different process types: web, worker, scheduler) rather than making one process bigger.
✔ web processes handle HTTP ; worker processes consume queues (SQS/Celery) ; scale each type independently ; the platform (K8s replicas, ASG, Lambda concurrency) does the scaling
✔ Applications should not daemonize or write PID files; the process manager/orchestrator supervises them
```

## 5.10 Factor IX: Disposability 🗑️

```
RULE: Processes are DISPOSABLE: start FAST (seconds), shut down GRACEFULLY on SIGTERM, and be ROBUST against sudden death.
✔ Graceful shutdown: stop accepting new work, finish in-flight requests, release resources, then exit (orchestrators send SIGTERM, then SIGKILL after a grace period)
✔ Workers: return unfinished jobs to the queue (visibility timeout / acks) ; make jobs idempotent
✔ Enables: rapid scaling, safe deploys, spot/preemptible instances (Unit I Part 4)
```

(Tested sample below: SIGTERM handler logs a shutdown event and exits with code 0.)

## 5.11 Factor X: Dev/prod parity 🪞

```
RULE: Keep development, staging and production as SIMILAR as possible: small TIME gap (deploy hours not weeks), small PERSONNEL gap (devs deploy and watch), small TOOLS gap (same DB engine/services).
✘ VIOLATION: SQLite in dev, PostgreSQL in prod ; "it worked locally"
✔ FIX: Docker/Compose locally with the same Postgres/Redis versions ; IaC creating identical environments (Unit II) ; CI/CD deploying the same image to every environment (Unit III)
```

## 5.12 Factor XI: Logs 📜

```
RULE: Treat logs as EVENT STREAMS: the app never manages log files; it writes unbuffered to STDOUT/STDERR; the ENVIRONMENT captures, routes and stores them.
✔ Container runtime/Lambda captures stdout → CloudWatch Logs/Loki/ELK ; use structured JSON logs (Unit IV Part 7) with trace IDs ; no secrets/PII in logs (Unit V)
```

## 5.13 Factor XII: Admin processes 🛠️

```
RULE: Run one-off ADMIN/MANAGEMENT tasks (DB migrations, REPL, one-time scripts) as ONE-OFF PROCESSES in the same environment/release as the app (same code, same config).
✔ Kubernetes Job/`kubectl exec`, ECS `run-task`, Heroku `run`, Lambda invoke ; migrations as a release step (Flyway/Alembic) in the pipeline ; no SSH to prod to "fix data by hand"
```

## 5.14 12-factor ↔ earlier units (cross-reference) 🔗

| Factor | Where you applied it |
|---|---|
| I Codebase | Git/GitHub repos, trunk-based (Unit III) |
| II Dependencies | `requirements.txt`, Dockerfile, SCA/SBOM (Units I, V) |
| III Config | Env vars, Secrets Manager/Vault, Jenkins credentials (Units III, V) |
| IV Backing services | RDS/DynamoDB/Redis URLs; MongoDB (your Unit V DB course) |
| V Build-release-run | Jenkins pipeline, immutable image tags (Unit III) |
| VI Processes | Containers, autoscaling (Units I, IV) |
| VII Port binding | `app.run(host="0.0.0.0", port=PORT)`/gunicorn (Units I, III) |
| VIII Concurrency | Auto Scaling Groups, K8s replicas, Lambda concurrency (Units I, IV) |
| IX Disposability | Spot instances, rolling deploys, SIGTERM (Unit I Part 4) |
| X Dev/prod parity | Docker + IaC + same pipeline (Units I-III) |
| XI Logs | stdout → Loki/CloudWatch (Unit IV) |
| XII Admin | Migrations in pipelines; `docker exec`, Kubernetes Jobs |

## 5.15 TESTED 12-FACTOR SAMPLE APP 🧪 (`app12.py`)

```python
import json, logging, os, signal, sys
from flask import Flask, jsonify

PORT = int(os.environ.get("PORT", "5000"))                       # VII port binding (from environment)
GREETING = os.environ.get("GREETING", "Hello")                   # III config in env
DATABASE_URL = os.environ.get("DATABASE_URL")                    # IV backing service by URL
logging.basicConfig(stream=sys.stdout, level=os.environ.get("LOG_LEVEL", "INFO"), format="%(message)s")   # XI logs to stdout
log = logging.getLogger("app")

app = Flask(__name__)                                            # VI stateless: no local state between requests

@app.route("/")
def home():
    log.info(json.dumps({"event": "request", "path": "/"}))
    return jsonify(message=f"{GREETING} from a 12-factor app", db_configured=bool(DATABASE_URL))

@app.route("/health")
def health():
    return jsonify(status="ok")

def shutdown(signum, frame):                                     # IX disposability: graceful SIGTERM
    log.info(json.dumps({"event": "shutdown", "signal": signum}))
    sys.exit(0)

signal.signal(signal.SIGTERM, shutdown)

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=PORT)                           # use gunicorn in production
```

Run (tested): `PORT=5055 GREETING=Namaste python3 app12.py` → `curl localhost:5055/` returns `{"db_configured":false,"message":"Namaste from a 12-factor app"}`; sending SIGTERM prints `{"event": "shutdown", "signal": 15}` and exits cleanly. Change behavior **only by environment variables** (`GREETING`, `DATABASE_URL`, `PORT`), never by editing code. In production add a Dockerfile (Unit V hardened version) and `gunicorn --bind 0.0.0.0:$PORT app12:app`.

## 5.16 Beyond 12 factors: "Beyond the Twelve-Factor App" (Kevin Hoffman) ⭐

```
13 API first   14 Telemetry (metrics, health, domain events: Unit IV)   15 Authentication and authorization (security: Unit V)
```

Modern guidance also stresses **observability, security, declarative configuration, idempotency, and cost awareness (FinOps)**.

## 5.17 12-factor vs serverless ⭐

Serverless functions naturally satisfy many factors (stateless processes, disposability, scaling by concurrency, logs to stdout/CloudWatch, config via environment variables), but some factors change shape: **port binding** is replaced by the platform's event invocation, **concurrency** is managed by the provider, and **build/release/run** is packaging + versioned aliases (Part 2).

---

# 6️⃣ CLOUD-NATIVE DESIGN PATTERNS ⭐⭐⭐

| Pattern | Problem it solves | Idea |
|---|---|---|
| **API Gateway** | Many clients, many services | One entry point: routing, auth, throttling, caching, aggregation (AWS API Gateway, Kong, Envoy) |
| **Service discovery** | Instances change IP constantly | Registry/DNS (Kubernetes Services, AWS Cloud Map, Consul, Eureka) |
| **Load balancing** | Distribute traffic | L4/L7 (Unit I Part 4) |
| **Timeouts** | Hung calls consume threads | Always set client timeouts |
| **Retry with exponential backoff + jitter** | Transient failures | Retry safely; avoid retry storms |
| **Circuit breaker** | Failing dependency drags everything down | Stop calling; fail fast; test recovery |
| **Bulkhead** | One failure exhausts shared resources | Isolate pools/queues per dependency |
| **Idempotency** | Retries could duplicate actions | Idempotency keys so repeated requests have one effect |
| **Saga** | No distributed transactions across services | Sequence of local transactions + compensating actions (orchestrated via Step Functions or choreographed via events) |
| **CQRS / Event sourcing** | Different read/write needs; audit | Separate models for commands and queries; store events as truth |
| **Event-driven/pub-sub** | Tight coupling | Publish events (SNS/EventBridge/Kafka); consumers react |
| **Sidecar / ambassador** | Cross-cutting concerns | Co-deployed helper (mesh proxy, log shipper, Vault agent) |
| **Strangler fig** | Big-bang rewrites are risky | Gradually replace legacy behind a facade |
| **Cache-aside** | Slow/expensive reads | Check cache, else DB, then fill cache (Redis/ElastiCache) |
| **Throttling / rate limiting / backpressure** | Overload | Reject/queue excess load gracefully |
| **Health checks + graceful degradation** | Partial outages | Readiness/liveness probes; serve reduced functionality |

## 6.1 Retry with exponential backoff and jitter + circuit breaker: TESTED CODE 🧪

```python
import random, time

def retry(fn, attempts=4, base=0.05, cap=1.0):
    """Retry with exponential backoff and full jitter."""
    for i in range(attempts):
        try:
            return fn()
        except Exception as exc:
            if i == attempts - 1:
                raise
            delay = random.uniform(0, min(cap, base * (2 ** i)))
            print(f"  attempt {i + 1} failed ({exc}); sleeping {delay:.3f}s")
            time.sleep(delay)

class CircuitBreaker:
    """CLOSED -> (failures >= threshold) -> OPEN -> (after reset_timeout) -> HALF_OPEN -> success -> CLOSED."""
    def __init__(self, threshold=3, reset_timeout=0.3):
        self.threshold, self.reset_timeout = threshold, reset_timeout
        self.failures, self.opened_at, self.state = 0, None, "CLOSED"

    def call(self, fn):
        if self.state == "OPEN":
            if time.time() - self.opened_at >= self.reset_timeout:
                self.state = "HALF_OPEN"
            else:
                raise RuntimeError("circuit open: failing fast")
        try:
            result = fn()
        except Exception:
            self.failures += 1
            if self.state == "HALF_OPEN" or self.failures >= self.threshold:
                self.state, self.opened_at = "OPEN", time.time()
            raise
        self.failures, self.state = 0, "CLOSED"
        return result
```

Observed output (tested):

```
  attempt 1 failed (temporary network error); sleeping 0.007s
  attempt 2 failed (temporary network error); sleeping 0.085s
retry demo -> OK
call 1: TimeoutError: downstream timeout | state=CLOSED
call 2: TimeoutError: downstream timeout | state=OPEN
call 3: RuntimeError: circuit open: failing fast | state=OPEN
call 4: RuntimeError: circuit open: failing fast | state=OPEN
after cool-down -> recovered | state = CLOSED
```

Why **jitter**? If 1,000 clients all retry at exactly 1 s, 2 s, 4 s, they hammer the recovering service together ("thundering herd"); random jitter spreads the load. Only retry **idempotent** operations (or use idempotency keys). In practice use proven libraries (tenacity, resilience4j, Polly) or mesh/SDK retry settings (the AWS SDKs already retry with backoff).

## 6.2 Idempotency key example

```python
processed = {}                       # in real life: DynamoDB/Redis with a TTL, not process memory (Factor VI!)

def charge(idempotency_key, amount):
    if idempotency_key in processed:           # a retry of the same request returns the same result
        return processed[idempotency_key]
    result = {"charged": amount}               # perform the side effect once
    processed[idempotency_key] = result
    return result
```

---

# 7️⃣ DATA IN CLOUD-NATIVE SYSTEMS 🗄️

| Principle | Detail |
|---|---|
| **Stateless compute, stateful services** | Keep state out of app instances |
| **Database per service** | Each microservice owns its data; others access via API/events (avoid a shared database) |
| **Polyglot persistence** | Use the right store: relational (RDS/Aurora), key-value (DynamoDB), document (MongoDB/DocumentDB: Unit V of your DB course), cache (Redis), search (OpenSearch), object (S3), streams (Kinesis/Kafka) |
| **Managed services first** | Offload backups, patching, HA, scaling (cost vs lock-in trade-off) |
| **Eventual consistency** | Distributed data is often consistent "eventually"; design UX/logic accordingly |
| **CAP theorem** | During a network partition choose **Consistency or Availability** (partition tolerance is mandatory) (Unit I Amazon Dynamo case study) |
| **Caching layers** | CDN → API cache → in-memory cache → DB; define invalidation/TTL |
| **Backups and DR** | RPO/RTO targets, cross-region replication (Part 6) |

---

# 8️⃣ SCALABILITY AND RESILIENCE PRINCIPLES 🏔️

```
SCALE OUT (horizontal), not up ; AUTOSCALE on demand signals (CPU, queue depth, requests) ; make components stateless ; decouple with queues/events ;
CACHE aggressively ; partition/shard data ; use CDNs ; apply backpressure ; load test (k6/Locust) ; design for N+1/multi-AZ redundancy ;
EXPECT failure: timeouts, retries, circuit breakers, bulkheads, graceful degradation, chaos testing (Unit IV) ; automate recovery (health checks, self-healing)
```

Availability math (Unit IV recap): two independent components in **series** multiply availability (0.999 × 0.999 = 99.8%); in **parallel (redundant)** unavailability multiplies (1 − (0.001 × 0.001) = 99.9999%). This is why **multi-AZ redundancy** matters and why long chains of synchronous microservice calls reduce overall availability.

---

# 9️⃣ TWELVE-FACTOR / CLOUD-NATIVE CHECKLIST ✅

```
☐ One repo per service; same code in all environments                 ☐ Dependencies pinned, declared, containerized, scanned
☐ ALL config from environment/secret manager; nothing environment-specific in code    ☐ Databases/queues/caches attached via URLs; swappable
☐ CI builds an immutable versioned artifact; releases = artifact + config; rollbacks are redeploys                ☐ Stateless processes; sessions/uploads externalized
☐ Binds to $PORT; health endpoints (/health, readiness/liveness)      ☐ Scales out by running more processes; web/worker split
☐ Starts fast; handles SIGTERM; jobs idempotent                        ☐ Dev ≈ staging ≈ prod (containers + IaC)
☐ Logs to stdout (structured), no files/PII/secrets                    ☐ Admin tasks as one-off jobs from the same release
☐ Timeouts, retries with backoff+jitter, circuit breakers on remote calls    ☐ Metrics/traces/SLOs; security and cost tags built in
```

---

# 🔟 COMMON MISTAKES 🚨

| Mistake | Impact | Fix |
|---|---|---|
| "Microservices" that share one database and deploy together | Distributed monolith: all costs, no benefits | True service boundaries, own data, independent deploys |
| Config/credentials baked into the image or code | Can't promote artifacts; leaks | Env/secret manager (Factor III, Unit V) |
| Sticky sessions or local file storage | Breaks scaling/disposability | Externalize state |
| Writing log files inside containers | Lost on restart, disk fills | stdout + central logging |
| No timeouts/retries/backoff | Cascading failures, retry storms | Resilience patterns + libraries |
| Rebuilding per environment | Tested ≠ shipped | Build once, configure per environment |
| Treating cloud as another data center (lift-and-shift forever) | High cost, low agility | Refactor gradually (6 Rs, strangler fig) |
| Over-engineering with microservices too early | Operational overload | Modular monolith first |
| Ignoring cost in design | Surprise bills | FinOps from day one (Parts 3-4) |
| No health checks/graceful shutdown | Dropped requests during deploys | Probes + SIGTERM handling |

---

# 1️⃣1️⃣ EXAM ANSWER TEMPLATE ✍️

**Q. What is cloud-native architecture? Explain the 12-factor app methodology.**

```
1. Intro: cloud-native = apps designed for the cloud (containers, microservices/serverless, automation, observability); CNCF definition keywords: scalable, resilient, manageable, observable.
2. Cloud-native vs lift-and-shift table (architecture, scaling, failure model, deployment, cost).
3. Building blocks: containers, orchestration, API gateway, messaging, managed services, IaC, CI/CD, observability.
4. 12 factors: table with factor, rule, example (write all 12 names; 1 line each).
5. Diagram: build → release → run with config injection and backing services.
6. Patterns (retry/backoff, circuit breaker, API gateway, saga) and data principles.
7. Benefits and challenges; link to serverless and cost optimization. Conclusion.
```

---

# 1️⃣2️⃣ VIVA QUESTIONS (PART 1) 🎯

**Q1. What is cloud-native?** Building and running applications designed for the cloud using containers, microservices or serverless, declarative automation and observability to be scalable, resilient and frequently deployable.

**Q2. Cloud-native vs lift-and-shift?** Lift-and-shift moves an unchanged app to cloud servers; cloud-native redesigns it to exploit elasticity, managed services, automation and resilience.

**Q3. Name the 12 factors.** Codebase, Dependencies, Config, Backing services, Build-release-run, Processes, Port binding, Concurrency, Disposability, Dev/prod parity, Logs, Admin processes.

**Q4. Why store config in environment variables?** It separates what varies between deployments from code, lets the same artifact run anywhere, and avoids committing secrets.

**Q5. What does "stateless process" mean and why does it matter?** The app keeps no persistent state locally; state lives in backing services, so any instance can handle any request and instances can scale or die freely.

**Q6. Explain build, release, run.** Build creates an artifact from code and dependencies; release combines it with config into an immutable numbered release; run executes it; rollback means redeploying a previous release.

**Q7. What is disposability?** Fast startup and graceful shutdown (handle SIGTERM), robustness to sudden termination, enabling autoscaling and safe deploys.

**Q8. Dev/prod parity: three gaps?** Time gap, personnel gap, tools gap, all minimized (containers, IaC, CI/CD).

**Q9. What is a backing service?** Any resource consumed over the network (database, cache, queue, SMTP, external API), attached via a URL/credentials in config and swappable.

**Q10. Monolith vs microservices vs serverless?** One deployable unit; many independently deployable services; event-triggered managed functions with automatic scaling and pay-per-use.

**Q11. What are the 6 Rs of migration?** Rehost, Replatform, Repurchase, Refactor, Retire, Retain (plus Relocate in some lists).

**Q12. Retry with backoff and jitter: why?** Exponential delays plus randomness prevent retry storms and give the failing service time to recover.

**Q13. What does a circuit breaker do?** After repeated failures it opens and fails fast, then allows trial calls (half-open) to test recovery, protecting both caller and dependency.

**Q14. What is idempotency and why is it needed?** Repeating a request has the same effect as doing it once; necessary because retries and duplicate events happen.

**Q15. Name factors beyond the twelve.** API first, telemetry, authentication/authorization.

---

# 🧠 PART 1 MASTER SHEET

```
CLOUD-NATIVE (CNCF): scalable apps in dynamic clouds ; containers · service mesh · microservices · immutable infra · declarative APIs ; loosely coupled, resilient, manageable, observable ; automation → frequent, predictable change
VS LIFT-AND-SHIFT: design for elasticity, failure, automation, managed services, observability, cost
STYLES: monolith → microservices (independent deploy/scale; distributed complexity) → serverless (FaaS + managed services; pay per use) ; modular monolith first ; 6 Rs: Rehost, Replatform, Repurchase, Refactor, Retire, Retain
12 FACTORS: I Codebase · II Dependencies · III Config (env) · IV Backing services · V Build-Release-Run · VI Processes (stateless) · VII Port binding · VIII Concurrency · IX Disposability (SIGTERM) · X Dev/prod parity · XI Logs (stdout) · XII Admin processes
BEYOND: API first · Telemetry · AuthN/AuthZ
PATTERNS: API gateway · service discovery · timeouts · retry+backoff+jitter · circuit breaker · bulkhead · idempotency · saga · CQRS/event sourcing · pub-sub · sidecar · strangler fig · cache-aside
DATA: stateless compute/stateful services · DB per service · polyglot · managed first · eventual consistency · CAP
AVAILABILITY: series multiplies (0.999×0.999=99.8%) ; parallel redundancy → 99.9999% ; multi-AZ
TESTED: 12-factor Flask app (env config, stdout logs, SIGTERM) ; retry/backoff + circuit breaker demo
```

---

## 🫡 PART 1 STATUS

You understand cloud-native architecture, how it differs from lift-and-shift, microservices vs serverless, the 6 Rs, all 12 factors with fixes and cross-links, and the key resilience patterns (tested code).

**STOP here.** Next up:

> **PART 2 — Serverless Architecture (Lambda, API Gateway, event sources, patterns, limits, pricing, Step Functions) 🔥**
