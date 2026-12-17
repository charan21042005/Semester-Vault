# 🏆 UNIT VI — GRAND CONSOLIDATION

## Cloud-Native Development and Optimization — From Scratch → End-to-End

> **Covered in this document:** the whole unit in one sentence → the complete story → part-by-part revision (Parts 1-7) → master comparison tables (cloud-native vs lift-and-shift, monolith/microservices/serverless, 12 factors, Lambda vs containers vs VMs, pricing models, Savings Plans vs RIs vs Spot, cost tools, guardrail types, DR strategies, Well-Architected pillars) → cheat sheets (Lambda handler/CLI/SAM, cost formulas, Cost Explorer/Budgets CLI, governance CLI) → decision tables → **calculators with tested numbers** → common errors table → master checklist → project ideas → 3 real-world scenarios → 30 viva Qs with answers → traps → exam writing guide → master sheet → memory maps → how Unit VI connects to Units I-V and a **complete INT378 course map**.

---

# 🚀 THE ENTIRE UNIT VI IN ONE SENTENCE

> **Build cloud-native applications that follow the 12-factor principles and resilience patterns (increasingly as serverless functions and managed services), run them cost-consciously by understanding billing models and applying FinOps (visibility with Cost Explorer/Budgets/tags, then rightsizing, scheduling, storage tiering and the right commitment mix), and keep everything under control with governance (multi-account guardrails, Config/CloudTrail evidence, compliance auditing) inside a secure, resilient Well-Architected design.**

---

# 1️⃣ THE COMPLETE UNIT VI STORY

```
DESIGN        Cloud-native vs lift-and-shift · microservices/serverless · 6 Rs · 12-factor app · resilience patterns                       [Part 1]
BUILD         Serverless: Lambda lifecycle (INIT/INVOKE), invocation types, API Gateway, SQS/SNS/EventBridge, Step Functions, SAM, pricing   [Part 2]
PAY           Billing models · hidden costs · FinOps (Inform-Optimize-Operate) · rightsizing, scheduling, storage tiering, SP/RI/Spot       [Part 3]
WATCH SPEND   Cost Explorer · Budgets (actual/forecast/actions) · anomaly detection · tags · CUR+Athena · Infracost · governance cadence   [Part 4]
GOVERN        Multi-account landing zone · preventive/proactive/detective/responsive guardrails · Config · compliance auditing · risk/DR   [Part 5]
ARCHITECT     Well-Architected (6 pillars) · secure 3-tier/serverless/K8s/hub-and-spoke · network/identity/data · HA + 4 DR strategies   [Part 6]
PROVE IT      P10: Lambda + API Gateway + CloudWatch + memory/cost analysis · P11: Cost Explorer + Budgets + waste finding + savings report  [Part 7]
```

---

# 2️⃣ PART-BY-PART REVISION

## Part 1: Cloud-native architecture and the 12-factor app
```
Cloud-native (CNCF): scalable apps in dynamic clouds · containers, service mesh, microservices, immutable infra, declarative APIs · loosely coupled, resilient, manageable, observable · automation → frequent change
Lift-and-shift = same app on cloud VMs ; cloud-native = designed for elasticity, failure, automation, managed services, observability, cost
Styles: monolith → microservices → serverless ; modular monolith first ; 6 Rs: Rehost, Replatform, Repurchase, Refactor, Retire, Retain ; strangler fig
12 FACTORS: I Codebase · II Dependencies · III Config (env) · IV Backing services · V Build-Release-Run · VI Processes (stateless) · VII Port binding · VIII Concurrency · IX Disposability · X Dev/prod parity · XI Logs (stdout) · XII Admin processes
Patterns: API gateway · service discovery · timeouts · retry+backoff+jitter · circuit breaker · bulkhead · idempotency · saga · CQRS · pub-sub · sidecar · cache-aside ; CAP ; availability series vs parallel
```

## Part 2: Serverless architecture
```
Serverless = no server mgmt · auto scale (to zero) · pay per use · event-driven ; FaaS (Lambda) + BaaS (DynamoDB, S3, Cognito, API GW, SQS/SNS/EventBridge)
Lambda: function · handler · event · context · execution role ; lifecycle INIT → INVOKE → SHUTDOWN ; cold vs warm ; init clients outside handler ; /tmp ephemeral
Invocation: sync (API GW) · async (S3/SNS/EventBridge: 2 retries + DLQ/destinations) · poll (SQS/Kinesis/DDB streams) ; partial batch response ; idempotent handlers
Limits (verify): memory 128 MB–10 GB (CPU ∝ memory; ~1 vCPU at 1,769 MB) · timeout 15 min · sync payload 6 MB · concurrency 1,000/region soft · versions + aliases · layers
API Gateway: HTTP API (cheap, JWT) · REST API (features) · Function URL ; Step Functions (Standard vs Express, saga) ; observability: CloudWatch Logs/REPORT/metrics/Insights/X-Ray ; SAM/CDK/Terraform
Pricing: $0.20/M requests + $0.0000166667/GB-s (x86) ; free 1M req + 400k GB-s ; INIT billed (Aug 2025) ; cold-start tuning: memory, arm64, SnapStart, provisioned concurrency
```

## Part 3: Cost optimization and billing models
```
CapEx → OpEx ; TCO ; cost = price × quantity → reduce QUANTITY first, then optimize PRICE
Billing models: pay-as-you-go · per-request · provisioned · reserved/committed (RI, Savings Plans) · spot · subscription · tiered · free tier (new accounts: free plan ≈$200 credits/6 months or paid plan) · support
Hidden costs: data transfer out · cross-AZ · NAT ($0.045/h + $0.045/GB) · public IPv4 ($0.005/h) · idle resources · logs · provisioned capacity
FinOps: Inform → Optimize → Operate ; showback vs chargeback ; Well-Architected cost pillar
Levers: rightsize · schedule non-prod (~70%) · autoscale · SP/RI baseline + Spot + On-Demand peaks · S3 lifecycle/Intelligent-Tiering · gp3 · endpoints/CDN · Graviton · serverless · delete zombies · tags · architecture
Metrics: coverage · utilization (≈95%+) · unit cost · waste %
```

## Part 4: Cost monitoring
```
Tools: Billing console/Free Tier · Cost Explorer (history, forecast, group-by, RI/SP reports, rightsizing) · Budgets (cost/usage/RI-SP ; ACTUAL vs FORECASTED ; email/SNS/Chatbot ; ACTIONS) · Cost Anomaly Detection · CUR/Data Exports + Athena · Cost Categories · tags (ACTIVATE!) · Compute Optimizer · Trusted Advisor · Pricing Calculator
Cost types: unblended · blended · amortized · net ; analysis recipe: service → usage type (daily) → exclude tax/credits → tag/account → region → forecast vs budget
Billing alarm: AWS/Billing EstimatedCharges (us-east-1) ; Infracost in PRs ; multi-account consolidated billing ; cadence: daily anomalies, weekly movers, monthly finance review, quarterly commitments
```

## Part 5: Governance and compliance auditing
```
Governance = policies + processes + roles + automated guardrails ("guardrails, not gates") ; domains: identity, security, compliance, cost, operations, resources, data, vendors ; CAF perspectives
Guardrails: PREVENTIVE (SCP, boundaries, tag enforcement) · PROACTIVE (IaC checks) · DETECTIVE (Config, Security Hub, GuardDuty, CloudTrail) · RESPONSIVE (auto-remediation)
Landing zone: Organizations (OUs, SCPs, tag policies) · Control Tower · Log Archive + Audit accounts · account vending · delegated admin
Compliance: ISO 27001, SOC 2 (Type I/II), PCI DSS, HIPAA, GDPR, DPDP 2023, NIST, CIS ; shared responsibility → AWS Artifact ; audit lifecycle: scope → controls → evidence → test → findings → remediate → report → monitor
Evidence: IAM credential report, CloudTrail (org, validated, Object Lock), Config, Audit Manager ; continuous compliance ; risk register ; RTO/RPO ; CCoE/RACI
```

## Part 6: Secure cloud architecture
```
Principles: defense in depth · least privilege · zero trust · secure by default · assume breach · encrypt everywhere · automate · traceability · design for failure
Well-Architected 6 pillars: Operational Excellence · Security · Reliability · Performance Efficiency · Cost Optimization · Sustainability (Azure: 5 pillars; Google Architecture Framework)
Security pillar (7): foundations · IAM · detection · infrastructure protection · data protection · incident response · application security ; threat model: DFD + STRIDE
Reference designs: 3-tier (CloudFront+WAF → ALB → private app → isolated DB, SG chaining, endpoints, flow logs) · serverless API · K8s platform · hub-and-spoke (Transit Gateway)
HA: multi-AZ, stateless, health checks ; DR: Backup&Restore (hours) → Pilot Light → Warm Standby → Active/Active ; RTO vs RPO ; immutable cross-account backups ; ADRs for trade-offs
```

## Part 7: Practicals 10 and 11
```
P10: Lambda (console + CLI) → test cold/warm → API Gateway HTTP API (+permission) → SAM Tasks API (DynamoDB) + unit tests → load → CloudWatch Logs/Insights/metrics/alarm → memory/duration/cost experiment → cleanup
P11: Cost Explorer analysis → CLI + cost_report.py → tags (activate) → Budgets (zero-spend + monthly, actual+forecast) → billing alarm + anomaly detection → find idle/waste (Compute Optimizer, CloudWatch, finders) → optimize → savings report → cleanup
```

---

# 3️⃣ MASTER COMPARISON TABLES

## 3.1 Cloud-native vs lift-and-shift

| | Lift-and-shift | Cloud-native |
|---|---|---|
| Design | For fixed servers | For elastic, failing, automated cloud |
| Scaling | Vertical/manual | Horizontal/automatic |
| Failure model | Prevent failure | Expect and recover |
| Deployment | Manual, rare | CI/CD, frequent |
| Data | Shared big DB | Per-service managed stores |
| Cost | Pay for peak 24×7 | Pay for use, continuously optimized |

## 3.2 Monolith vs microservices vs serverless

| | Monolith | Microservices | Serverless |
|---|---|---|---|
| Unit of deploy/scale | Whole app | Service | Function |
| Ops burden | Servers | Platform/cluster | Provider-managed |
| Complexity | Low at start | High (distributed) | Event flows, limits |
| Cost shape | Fixed capacity | Per-service capacity | Pay per use |
| Best for | Small/early | Large, many teams | Spiky, event-driven, glue |

## 3.3 Lambda vs containers vs VMs

| | VM (EC2) | Containers (ECS/EKS/Fargate) | Lambda |
|---|---|---|---|
| Scale to zero | No | Rarely | **Yes** |
| Max run time | Unlimited | Unlimited | **15 min** |
| Billing | Capacity-time | vCPU/GB-time | Requests + GB-seconds |
| Control | Full OS | Image/runtime | Code only |
| Ideal | Legacy/steady heavy | Microservices, long-running | Spiky/event-driven/automation |

## 3.4 Pricing models and discounts

| Option | Commitment | Typical discount* | Risk |
|---|---|---|---|
| On-Demand | None | 0% | Highest unit price |
| Compute Savings Plan | $/h 1-3 yr | up to ~66% | Over-commit |
| EC2 Instance Savings Plan | $/h 1-3 yr (family+region) | up to ~72% | Less flexible |
| Standard RI | 1-3 yr specific | up to ~72% | Lock-in |
| Convertible RI | 1-3 yr, exchangeable | up to ~66% | Complexity |
| Spot | None | up to ~90% | 2-minute interruption |

\*Illustrative; check current pricing.

## 3.5 Cost tools

| Tool | Purpose |
|---|---|
| Cost Explorer | Analyze/forecast past spend |
| Budgets | Thresholds, alerts, actions |
| Anomaly Detection | ML alerts on unusual spend |
| CUR/Data Exports + Athena | Line-item analysis |
| Cost allocation tags/Categories | Ownership and allocation |
| Compute Optimizer / Trusted Advisor / Hub | Recommendations |
| Pricing Calculator / Infracost | Estimate before building |

## 3.6 Guardrails

| Type | When | Example |
|---|---|---|
| Preventive | Before action | SCP deny region, tag-required deny |
| Proactive | Before provisioning (CI) | Checkov/cfn-guard/Hooks |
| Detective | After creation | AWS Config rule, Security Hub |
| Responsive | After detection | Lambda/SSM auto-remediation |

## 3.7 DR strategies

| Strategy | RTO | RPO | Cost |
|---|---|---|---|
| Backup & Restore | Hours | Hours | $ |
| Pilot Light | 10s of minutes | Minutes | $$ |
| Warm Standby | Minutes | Seconds-minutes | $$$ |
| Multi-site Active/Active | ≈ 0 | ≈ 0 | $$$$ |

## 3.8 Well-Architected pillars

| Pillar | Key question |
|---|---|
| Operational Excellence | Can we run, monitor and improve it? |
| Security | Is it protected end to end? |
| Reliability | Does it recover and stay available? |
| Performance Efficiency | Is it using resources efficiently? |
| Cost Optimization | Are we paying only for value? |
| Sustainability | Is the footprint minimized? |

## 3.9 Cost metrics

| Metric | Meaning |
|---|---|
| Unblended | Actual charge on usage date |
| Blended | Averaged across accounts (legacy) |
| Amortized | Commitment fees spread over usage period |
| Net | After discounts/credits |

---

# 4️⃣ CHEAT SHEETS ⌨️

## 4.1 Lambda: handler, CLI, SAM

```python
def lambda_handler(event, context):
    return {"statusCode": 200, "body": "ok"}      # API Gateway proxy response ; print() → CloudWatch Logs ; init clients OUTSIDE the handler
```
```bash
zip fn.zip handler.py
aws lambda create-function --function-name fn --runtime python3.12 --architectures arm64 --handler handler.lambda_handler --zip-file fileb://fn.zip --role ROLE_ARN
aws lambda invoke --function-name fn --payload file://event.json --cli-binary-format raw-in-base64-out --log-type Tail --query LogResult --output text out.json | base64 -d
aws lambda update-function-code --function-name fn --zip-file fileb://fn.zip ; aws lambda update-function-configuration --function-name fn --memory-size 512 --timeout 15
aws lambda publish-version --function-name fn ; aws lambda create-alias --function-name fn --name prod --function-version 1
aws logs tail /aws/lambda/fn --follow ; aws logs put-retention-policy --log-group-name /aws/lambda/fn --retention-in-days 14
sam build && sam deploy --guided ; sam local invoke Fn -e event.json ; sam logs -n Fn --stack-name S --tail ; sam delete
```

## 4.2 Cost formulas (tested)

```
LAMBDA: cost = (requests − 1M free) × $0.20/M + (GB-seconds − 400k free) × $0.0000166667 ; GB-s = requests × seconds × GB
   3M req, 200 ms, 512 MB → $0.40 ; 50M req → $86.47 ; 50M req, 100 ms, 256 MB → $23.97 ; break-even vs a $15.18/month VM ≈ 12M req/month
EC2 (illustrative $0.10/h, 730 h): 4 On-Demand = $292.00 · 4 on SP(30% off) = $204.40 · 2 SP + 2 OD(180 h) = $138.20 (−52.7%)
SCHEDULE: 730 h → 220 h = −69.9% ($730 → $220 for 10 instances)    RIGHTSIZE: m5.2xlarge $280.32 → m5.large $70.08 (−75%)
S3 10 TB: Standard $235.52 → 20% Std + 80% Glacier IR $79.87 (−66%)    NAT ≈ $32.85/month + $0.045/GB ; public IPv4 ≈ $3.65/month
UNIT COST = total cost ÷ business unit (e.g., $12,000 ÷ 2,000,000 orders = $0.006/order)    SAVINGS RATE = (OD-equivalent − actual) ÷ OD-equivalent
AVAILABILITY: series A1×A2 (0.999×0.999 = 99.8%) ; parallel 1−(1−A)² (99.9999%) ; downtime/month: 99.9% ≈ 43.8 min
```

## 4.3 Cost Explorer, Budgets, anomaly CLI

```bash
aws ce get-cost-and-usage --time-period Start=2026-12-01,End=2026-12-18 --granularity DAILY --metrics UnblendedCost --group-by Type=DIMENSION,Key=SERVICE
aws ce get-cost-and-usage ... --group-by Type=TAG,Key=Environment          ;  aws ce get-cost-forecast --time-period Start=...,End=... --metric UNBLENDED_COST --granularity MONTHLY
aws ce update-cost-allocation-tags-status --cost-allocation-tags-status TagKey=Environment,Status=Active
aws budgets create-budget --account-id ID --budget file://budget.json --notifications-with-subscribers file://notifications.json
aws ce create-anomaly-monitor --anomaly-monitor file://anomaly-monitor.json ; aws ce create-anomaly-subscription --anomaly-subscription '{...}'
aws compute-optimizer get-ec2-instance-recommendations ; aws ce get-savings-plans-utilization --time-period Start=...,End=...
```

## 4.4 Governance and security CLI

```bash
aws organizations create-policy --type SERVICE_CONTROL_POLICY --name guardrails --content file://scp-guardrails.json ; aws organizations attach-policy --policy-id p-xxx --target-id ou-xxx
aws configservice describe-compliance-by-config-rule ; aws cloudtrail create-trail --name org-trail --s3-bucket-name BUCKET --is-multi-region-trail --is-organization-trail --enable-log-file-validation
aws securityhub enable-security-hub --enable-default-standards ; aws cloudformation validate-template --template-body file://secure-network-baseline.yaml
```

---

# 5️⃣ DECISION TABLES 🎯

## 5.1 Which compute?

| Situation | Choose |
|---|---|
| Spiky/event-driven, < 15 min tasks, scheduled automation | Lambda (+EventBridge) |
| Containerized microservices, long-running | ECS/EKS/Fargate |
| Legacy, full OS control, GPU, steady heavy load with commitments | EC2 |
| Multi-step workflow with retries/compensation | Step Functions |
| Scale-to-zero containers without a cluster | Fargate/App Runner/Cloud Run |

## 5.2 Which pricing option?

| Workload | Option |
|---|---|
| Unpredictable/new/short | On-Demand |
| Steady 24×7 baseline | Savings Plan/RI (after rightsizing) |
| Batch, CI runners, stateless fault-tolerant | Spot |
| Dev/test business hours | Schedule (stop off-hours) |
| Variable DB | Serverless/on-demand mode; steady DB → RI |

## 5.3 Which cost control?

| Need | Tool |
|---|---|
| See where money goes | Cost Explorer, CUR + Athena |
| Stop overspend early | Budgets (forecast + actions) |
| Catch surprises | Anomaly Detection, billing alarm |
| Allocate to teams | Tags + Cost Categories |
| Find waste | Compute Optimizer, Trusted Advisor, finder scripts |
| Estimate before building | Pricing Calculator, Infracost |

## 5.4 Which DR strategy?

| Business need | Strategy |
|---|---|
| Hours of downtime tolerable, low budget | Backup & Restore |
| Tens of minutes, moderate budget | Pilot Light |
| Minutes, important system | Warm Standby |
| Near-zero downtime/data loss, critical | Active/Active |

## 5.5 Which guardrail?

| Requirement | Guardrail |
|---|---|
| "Never use unapproved regions" | Preventive SCP |
| "No public buckets in templates" | Proactive IaC check + preventive BPA |
| "Alert on unencrypted volumes" | Detective Config rule |
| "Fix open SSH automatically" | Responsive remediation |

---

# 6️⃣ COMMON ERRORS TABLE 🛠️

| Symptom | Cause | Fix |
|---|---|---|
| Lambda `HandlerNotFound` | Wrong handler string | `file.function` |
| Task timed out after 3 s | Default timeout | Raise timeout; optimize |
| API Gateway `Internal Server Error` | Bad proxy response/exception | Return `{statusCode, body:string}`; read logs |
| API Gateway `Forbidden` | Missing invoke permission/authorizer | `lambda add-permission` for apigateway |
| No logs | Role missing logging permissions/region | AWSLambdaBasicExecutionRole |
| High p99 latency | Cold starts | Init optimization, provisioned concurrency, memory |
| Unexpected Lambda bill | Recursive trigger, infinite log retention | Avoid loops, DLQ/limits, retention |
| Cost Explorer empty | Not enabled/new account | Enable, wait ~24 h |
| Tags missing in reports | Not activated | Activate cost allocation tags |
| Budget alert not received | Email unconfirmed/data lag/forecast type | Confirm subscription; add forecast alert |
| SCP lockout | Applied untested to prod | Test in sandbox OU; break-glass |
| Config shows nothing | Recorder not enabled | Enable configuration recorder/delivery channel |
| DR failed in a drill | Untested/outdated runbooks | Regular failover tests, IaC both regions |
| Commitment underused | Over-purchased | Right-size first; ladder purchases |

---

# 7️⃣ UNIT VI MASTER CHECKLIST ✅

```
CLOUD-NATIVE: ☐ 12-factor compliant (config in env, stateless, logs to stdout, disposable, build/release/run) ☐ timeouts/retries+jitter/circuit breakers ☐ health checks ☐ idempotent handlers
SERVERLESS:   ☐ least-privilege role per function ☐ validated input ☐ DLQs + alarms ☐ log retention ☐ right-sized memory (arm64?) ☐ reserved concurrency where needed ☐ IaC (SAM/Terraform) ☐ versions/aliases
COST:         ☐ tags enforced + activated ☐ budgets (actual + forecast) ☐ anomaly detection ☐ non-prod scheduled ☐ waste removed ☐ rightsized ☐ lifecycle rules ☐ baseline covered by SP/RI (coverage/utilization tracked) ☐ unit-cost KPIs ☐ monthly review
GOVERNANCE:   ☐ multi-account + SCPs ☐ Config rules/conformance packs ☐ org CloudTrail (validated, immutable) ☐ Security Hub ☐ auto-remediation (notify first) ☐ exception expiry ☐ evidence automation (Audit Manager)
ARCHITECTURE: ☐ multi-AZ ☐ tiered network, SG chaining ☐ encryption (KMS/TLS) ☐ no admin ports (SSM) ☐ centralized logs ☐ RTO/RPO + DR strategy TESTED ☐ immutable backups ☐ ADRs ☐ Well-Architected review
```

---

# 8️⃣ MINI-PROJECT IDEAS 💡

| Project | What it covers |
|---|---|
| **Serverless URL shortener** | API Gateway + Lambda + DynamoDB, 12-factor config, alarms, budget, SAM, cost estimate |
| **Cost-saver bot** | EventBridge Scheduler + Lambda (stop dev instances, delete unattached volumes, report to Slack via SNS), IAM least privilege, tests with moto |
| **FinOps dashboard** | CUR → Athena → Grafana; unit cost per request/order; anomaly annotations |
| **Compliance-as-code pack** | Config rules + SCPs + auditor script + Audit Manager evidence for CIS/PCI subset |
| **Secure 3-tier with DR** | The validated network baseline + RDS Multi-AZ + warm standby in a second region (Terraform) |
| **Event-driven image pipeline** | S3 → Lambda thumbnails → DynamoDB → SQS/DLQ, retries and idempotency |
| **12-factor migration** | Take a legacy Flask app, refactor to 12 factors, containerize, deploy with the Unit III pipeline |

---

# 9️⃣ THREE REAL-WORLD SCENARIOS

## Scenario A: "Our bill doubled and nobody knows why"
```
Cost Explorer: daily by service → usage type → account/region/tag ; find spike (e.g., NAT data processing, a forgotten GPU cluster, log ingestion)
Contain (stop/delete/limit), check CloudTrail for the creator (and compromised credentials, Unit V), add budget + anomaly alerts + tag enforcement, schedule non-prod, review monthly
Concepts: hidden costs, tools, governance (Parts 3-5)
```

## Scenario B: "Traffic is spiky; the always-on servers are expensive and idle at night"
```
Move stateless APIs to Lambda/Fargate or autoscale + schedule ; buffer with SQS ; right-size memory ; compare break-even (≈12M req/month for a small VM) ; keep DB on Aurora Serverless/on-demand DynamoDB
Concepts: serverless, cost model, 12-factor (Parts 1-3)
```

## Scenario C: "An auditor asks for proof that encryption, MFA and logging are enforced"
```
Show SCPs (preventive), Config conformance pack results (detective), org CloudTrail with validation + Object Lock, Security Hub standards score, IAM credential report, pipeline scan reports;
export Audit Manager assessment; map controls to the framework; fix findings with owners and dates; automate evidence for the next cycle
Concepts: governance + compliance auditing (Part 5), secure architecture (Part 6)
```

---

# 🔟 30 BEST UNIT VI VIVA QUESTIONS 🔥 (WITH ANSWERS)

**Cloud-native and 12-factor**

1. **What is cloud-native?** Designing and running apps for the cloud using containers/microservices/serverless, automation and observability to be scalable, resilient and frequently deployable.
2. **Cloud-native vs lift-and-shift?** Lift-and-shift moves an unchanged app to cloud VMs; cloud-native redesigns it to use elasticity, managed services and automation.
3. **Name the 12 factors.** Codebase, Dependencies, Config, Backing services, Build-release-run, Processes, Port binding, Concurrency, Disposability, Dev/prod parity, Logs, Admin processes.
4. **Why config in environment variables?** It separates deploy-specific settings and secrets from code so one artifact runs everywhere.
5. **Why stateless processes and graceful shutdown?** Any instance can serve any request and instances can scale/die freely; SIGTERM handling avoids dropped work during deploys.
6. **Retry with backoff and jitter vs circuit breaker?** Retries handle transient errors without synchronized storms; the breaker stops calling a failing dependency and probes for recovery.

**Serverless**

7. **What is serverless?** Provider-managed servers with automatic scaling, event-driven execution and pay-per-use billing.
8. **Explain the Lambda lifecycle and cold start.** INIT (download code, start runtime, run global code) then INVOKE; cold start happens when a new environment is created, warm reuses it.
9. **Invocation types?** Synchronous (API Gateway), asynchronous (S3/SNS/EventBridge with retries and DLQ/destinations), poll-based (SQS/Kinesis/DynamoDB streams).
10. **Key Lambda limits?** Up to 10 GB memory (CPU proportional), 15-minute timeout, 6 MB synchronous payload, default 1,000 regional concurrency (soft).
11. **Reserved vs provisioned concurrency?** Reserved caps and guarantees concurrency; provisioned pre-initializes environments to avoid cold starts at extra cost.
12. **Lambda pricing?** Requests plus GB-seconds, with 1M requests and 400,000 GB-seconds free monthly; INIT time is billed for managed ZIP runtimes since Aug 2025.
13. **When not to use Lambda?** Long-running/steady heavy workloads, strict ultra-low latency without provisioned concurrency, or when OS/runtime control is needed.

**Cost**

14. **Main billing models?** Pay-as-you-go, per-request metering, provisioned, reserved/committed (RI, Savings Plans), spot, subscription, tiered, free tier.
15. **Savings Plans vs RIs vs Spot?** SPs commit to hourly spend with flexibility; RIs commit to specific attributes; Spot uses spare capacity at deep discount with interruption risk.
16. **Hidden cloud costs?** Data transfer out, cross-AZ, NAT Gateway, public IPv4, idle/unattached resources, log retention, provisioned capacity.
17. **What is FinOps?** A cross-functional practice (Inform, Optimize, Operate) that manages cloud spend for business value.
18. **Top optimization levers?** Rightsizing, scheduling non-prod, autoscaling, pricing mix, storage tiering, network endpoints/CDN, Graviton/serverless, deleting waste, tags.
19. **Why optimize before committing?** Commitments lock spend; committing to waste costs for 1-3 years.

**Cost monitoring**

20. **Tools for cost monitoring?** Cost Explorer, Budgets, Anomaly Detection, CUR/Data Exports with Athena, tags/Cost Categories, Compute Optimizer, Trusted Advisor.
21. **Unblended vs amortized cost?** Unblended is the charge on the usage date; amortized spreads upfront/recurring commitment fees across the usage period.
22. **Budgets: actual vs forecasted alerts and actions?** Actual fires after crossing the threshold, forecasted warns in advance; actions can apply IAM/SCP policies or stop instances.
23. **Why activate cost allocation tags?** They only appear in Cost Explorer/CUR after activation and only for later usage.

**Governance, compliance and architecture**

24. **What is cloud governance and guardrail types?** Policies, processes and automated controls ensuring secure, compliant, cost-effective use: preventive, proactive, detective, responsive.
25. **What are SCPs, Config and Control Tower?** SCPs limit permissions org-wide; Config records/evaluates resource compliance; Control Tower sets up a governed multi-account landing zone.
26. **Compliance audit lifecycle and evidence?** Scope, map controls, collect evidence, test, findings, remediate, report, monitor; evidence from CloudTrail, Config, IAM reports, logs, tickets.
27. **Shared responsibility in compliance?** Provider certifications (AWS Artifact) cover infrastructure; you must configure and evidence your own controls.
28. **Six pillars of the Well-Architected Framework?** Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability.
29. **RTO/RPO and the four DR strategies?** Max downtime/max data loss; backup & restore, pilot light, warm standby, multi-site active/active with rising cost and falling RTO/RPO.
30. **How do you design a secure 3-tier app?** Edge (CDN/WAF), ALB in public subnets, app tier in private subnets with SG chaining and roles, DB in isolated encrypted subnets, endpoints, flow logs, centralized logging, multi-AZ, tested DR.

---

# 1️⃣1️⃣ COMMON UNIT VI TRAPS 🚨

```
1. Calling a lift-and-shifted VM "cloud-native" ; confusing 12-factor "config in env" with "put secrets in plain env vars" (use secret managers)
2. Thinking serverless means "no servers" or "always cheapest" (high steady load can cost more) ; forgetting the 15-min limit and cold starts
3. Lambda errors: counting HTTP 4xx/5xx from handled code as Lambda Errors ; calling Lambda from Lambda synchronously ; S3-trigger recursion
4. Forgetting INIT is billed now; ignoring log retention; assuming memory only affects RAM (it also scales CPU)
5. Committing to Savings Plans/RIs before rightsizing; confusing coverage with utilization
6. Forgetting data transfer, NAT, cross-AZ and public IPv4 charges; treating free tier as free forever
7. Not activating cost allocation tags (and expecting retroactive data) ; using blended instead of amortized for commitment analysis
8. Budgets with only ACTUAL alerts; alerts to one person; billing metrics only in us-east-1
9. SCPs granting permissions (they never do) or applying them untested to prod ; ignoring that the management account isn't restricted by SCPs
10. Treating provider compliance certificates as proof YOUR app is compliant ; compliance as an annual panic instead of continuous evidence
11. Untested DR; confusing RTO (time) with RPO (data) ; backups in the same account without immutability
12. Single-AZ designs; DB in public subnets; SSH open to the world; no central logging
13. Quoting exact prices/limits/dates (Free Tier, Lambda limits, regulations) as permanent: say "as of 2026, check current pricing"
14. Forgetting cleanup after labs (NAT gateways, EIPs, endpoints, log groups, provisioned concurrency)
```

---

# 1️⃣2️⃣ WHAT TO WRITE IN AN EXAM ✍️

| Question type | Structure |
|---|---|
| **Cloud-native / 12-factor** | Definition + comparison table + building blocks + the 12 factors (table with rule/example) + patterns + benefits/challenges |
| **Serverless/Lambda** | Definition (FaaS+BaaS) + lifecycle diagram (INIT/INVOKE) + invocation types + event sources + limits/config + architecture diagram + pricing formula with example + pros/cons + use cases |
| **Billing models and cost optimization** | Billing models table + hidden costs + FinOps phases + optimization levers with numeric examples + commitments (SP/RI/Spot) + conclusion |
| **Cost monitoring** | Tools table + Cost Explorer analysis steps + Budgets (types, actual/forecast, actions) + tags + anomaly detection + governance cadence |
| **Governance and compliance auditing** | Domains + guardrail types + multi-account/Control Tower diagram + SCP/Config/CloudTrail + compliance frameworks + audit lifecycle + evidence table + continuous compliance |
| **Secure cloud architecture** | Principles + Well-Architected pillars + reference diagram (3-tier) + controls by layer + STRIDE + HA/DR (4 strategies table) + trade-offs |
| **Practical 10/11** | Aim, requirements, architecture diagram, numbered commands/steps, outputs (REPORT lines, metrics table, memory-cost table; budget config, savings table), cleanup, result |

Writing habits: draw one diagram, include one formula/example with numbers, name a tool for every concept, finish with a checklist or conclusion, and write "as of 2026" for prices/limits.

---

# 1️⃣3️⃣ WHAT NOT TO WRITE ❌

```
✘ "Serverless means there are no servers" (the provider manages them)     ✘ "Lambda is always cheaper" or "Savings Plans always save money"
✘ Secrets or keys in sample code/templates                                 ✘ "Compliance = security" or "AWS is compliant so we are"
✘ Exact prices/limits as permanent facts                                   ✘ DR plans without RTO/RPO and testing
✘ Cost cutting that removes backups/logging/security                       ✘ Governance as manual approvals for everything
```

---

# 1️⃣4️⃣ UNIT VI MASTER SHEET 🧠🔥

```
CLOUD-NATIVE   containers · microservices/serverless · IaC · CI/CD · observability · resilience · elastic · cost-aware ; 6 Rs ; strangler fig ; modular monolith first
12-FACTOR      Codebase · Dependencies · Config(env) · Backing services · Build-Release-Run · Processes(stateless) · Port binding · Concurrency · Disposability(SIGTERM) · Dev/prod parity · Logs(stdout) · Admin processes
PATTERNS       retry+backoff+jitter · circuit breaker · bulkhead · timeouts · idempotency · saga · pub-sub · API gateway · cache-aside · CAP
SERVERLESS     FaaS+BaaS · INIT→INVOKE · cold/warm · sync/async/poll · DLQ/destinations/partial batch · versions+aliases · reserved vs provisioned concurrency · limits (15 min, 10 GB, 6 MB) · SAM ·
               API Gateway HTTP/REST/Function URL · Step Functions (saga) · CloudWatch logs/metrics/Insights/X-Ray · pricing $0.20/M + $0.0000166667/GB-s, free 1M + 400k GB-s
BILLING        pay-as-you-go · metered · provisioned · reserved/SP · spot · subscription · tiered · free tier (new: credits+6 months) · hidden: egress, cross-AZ, NAT, IPv4, idle, logs
FINOPS         Inform → Optimize → Operate ; showback/chargeback ; unit cost ; coverage/utilization ; waste %
OPTIMIZE       rightsize (−75% ex.) · schedule (−70%) · autoscale · SP/RI baseline + Spot + OD peaks (−52.7% ex.) · S3 tiering (−66% ex.) · gp3 · endpoints/CDN · Graviton · serverless (break-even ≈12M req) · delete zombies
MONITOR COST   Cost Explorer (group-by, daily, forecast, RI/SP) · Budgets (actual+forecast, actions) · Anomaly Detection · CUR+Athena · tags (activate) · Cost Categories · billing alarm (us-east-1) · Infracost · cadence
GOVERNANCE     guardrails: preventive/proactive/detective/responsive · Organizations+SCP+tag policy · Control Tower · Config/CloudTrail/Security Hub · auto-remediation · exceptions expire · CCoE/RACI
COMPLIANCE     ISO 27001 · SOC 2 · PCI DSS · HIPAA · GDPR · DPDP · NIST · CIS ; shared responsibility → Artifact ; audit lifecycle ; evidence automation ; risk register ; RTO/RPO
ARCHITECTURE   Well-Architected 6 pillars · security pillar 7 areas · STRIDE · 3-tier/serverless/K8s/hub-spoke · multi-AZ · 4 DR strategies · immutable backups · ADRs
LABS           P10: Lambda+API GW+SAM+CloudWatch+memory tuning ; P11: Cost Explorer+Budgets+tags+idle finders+savings report ; ALWAYS clean up
```

---

# 1️⃣5️⃣ MEMORY MAPS 🗺️

## Unit map
```
Unit VI ─┬─ BUILD:   cloud-native + 12-factor → serverless
         ├─ PAY:     billing models → optimization → monitoring (FinOps loop)
         ├─ CONTROL: governance → compliance auditing
         └─ DESIGN:  secure, resilient, well-architected → DR
```

## FinOps loop
```
INFORM (tags, Cost Explorer, dashboards) → OPTIMIZE (waste, rightsize, schedule, commit) → OPERATE (budgets, anomaly, reviews, policy) → back to INFORM
```

## Serverless request path
```
Client → API Gateway (auth/throttle) → Lambda (INIT once, INVOKE each) → DynamoDB/S3/SQS → logs/metrics → CloudWatch/X-Ray → alarms
```

## Governance layers
```
PREVENT (SCP, boundaries) → PROACTIVE (IaC checks) → DETECT (Config, Security Hub) → RESPOND (auto-fix) → EVIDENCE (CloudTrail, Audit Manager) → AUDIT → IMPROVE
```

---

# 1️⃣6️⃣ HOW UNIT VI CONNECTS TO THE REST OF INT378 🔗

| Unit | Connection |
|---|---|
| **Unit I** Cloud and Docker | Pricing models, instance families, autoscaling, storage classes now optimized; containers → Fargate/Lambda images; case studies (Netflix/Amazon/Uber) as cloud-native examples |
| **Unit II** IaC | SAM/CloudFormation/Terraform for serverless and governance; Infracost in PRs; policy-as-code; tags via default_tags; drift detection |
| **Unit III** Agile and CI/CD | 12-factor build/release/run = pipelines; canary with Lambda aliases; DoD includes cost/security; trunk-based delivery |
| **Unit IV** Monitoring | CloudWatch/Prometheus/Grafana for Lambda and cost dashboards; SLOs; alerting; chaos/game days for DR |
| **Unit V** DevSecOps and security | Least-privilege Lambda roles, secrets management, SCPs/Config, secure reference architectures, compliance evidence |

## 🧭 COMPLETE INT378 COURSE MAP

```
Unit I   Advanced Cloud Infrastructure and Services        → WHAT runs and where (AWS/Azure, containers, Docker)         Practicals 1, 4
Unit II  Infrastructure as Code                            → DEFINE it as code (CloudFormation, Terraform)                Practicals 3, 5
Unit III Agile and CI/CD for Scalable Product Development  → DELIVER continuously (Agile, TDD/BDD, Jenkins)               Practical 6
Unit IV  Monitoring and Observability                      → OBSERVE it (Prometheus, Grafana, alerting, scaling)          Practicals 8, 9
Unit V   DevSecOps and Cloud Security                      → SECURE it (pipeline, IAM, containers, K8s, secrets, trends)  Practicals 2, 7
Unit VI  Cloud-Native Development and Optimization         → OPTIMIZE and GOVERN it (12-factor, serverless, cost, compliance, architecture)   Practicals 10, 11
```

---

# 🏆 UNIT VI — FINAL TAKEAWAY

```
1. Cloud-native = design for the cloud: 12-factor apps, stateless disposable processes, config in the environment, resilience patterns, automation and observability.
2. Serverless (Lambda + API Gateway + managed services) removes server operations and scales to zero; know the lifecycle, limits, event sources, error handling, pricing and when containers/VMs are better.
3. Cloud cost = price × quantity: understand billing models and hidden costs; apply FinOps (Inform → Optimize → Operate) with rightsizing, scheduling, storage tiering, the SP/RI/Spot mix, and cleanup.
4. Monitor spend like performance: Cost Explorer, Budgets (actual + forecast + actions), anomaly detection, tags/allocation, CUR + Athena, and a regular review cadence.
5. Governance gives guardrails not gates: multi-account landing zones, SCPs/tag policies, Config/CloudTrail/Security Hub, auto-remediation; compliance auditing = scope, controls, evidence, testing, remediation, continuous monitoring.
6. Secure architecture follows the Well-Architected pillars: defense in depth, least privilege, segmentation, encryption, logging, multi-AZ and a tested DR strategy chosen by RTO/RPO.
7. You can prove it: a Lambda/API Gateway/DynamoDB app monitored in CloudWatch with a memory-vs-cost analysis, and a cost-optimization study with budgets, waste detection and a quantified savings report.
```

---

## 🫡 UNIT VI STATUS

✅ Part 1 Cloud-native architecture and the 12-factor app
✅ Part 2 Serverless architecture
✅ Part 3 Cost optimization strategies and billing models
✅ Part 4 Cost monitoring and FinOps tooling
✅ Part 5 Governance and compliance auditing
✅ Part 6 Secure cloud architecture
✅ Part 7 Practical lab guide (Practicals 10 and 11)
✅ Grand Consolidation
✅ Lab bundle: `U6_lab_files.zip`

# 🎓 INT378 COMPLETE: ALL SIX UNITS DONE 🎓

Units I-VI (plus your Unit V MongoDB notes at the start) now cover the full syllabus, with theory, tested labs, viva questions and consolidations. Good luck with your exams and practicals, mate. 🔥💪
