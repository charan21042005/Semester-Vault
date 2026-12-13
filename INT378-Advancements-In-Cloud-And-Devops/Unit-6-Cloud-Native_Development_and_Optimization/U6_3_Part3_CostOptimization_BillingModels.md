# 💰 UNIT VI — PART 3: CLOUD COST OPTIMIZATION STRATEGIES AND BILLING MODELS

> **Covered in this document:** cloud economics (CapEx → OpEx, TCO, why bills surprise people) → **billing models** (pay-as-you-go, per-second/per-ms metering, subscriptions, reserved/committed use, spot/preemptible, tiered pricing, free tiers incl. the **2025 AWS Free Tier plan model**) → **what you are actually charged for** (compute, storage, requests, **data transfer**, NAT, IPv4 addresses, load balancers, logs, support) → **hidden and surprise costs** → **FinOps** (framework, principles, personas, lifecycle: Inform, Optimize, Operate) → the **Cost Optimization pillar** of the Well-Architected Framework → **the optimization toolbox** (rightsizing, scheduling, autoscaling, pricing-model mix: On-Demand/Savings Plans/Reserved/Spot, storage tiering and lifecycle, network savings, database savings, serverless and containers, Graviton/ARM, licensing, waste elimination, architecture-level savings, observability cost) → **worked savings calculations (tested)** → **commitment management** (coverage and utilization, Savings Plans vs RIs) → **unit economics and tagging for allocation** → **Azure and GCP equivalents** → **tested scripts** (cost-saving EC2 scheduler Lambda, waste finder) → an **optimization workflow and playbook** → anti-patterns → exam template → viva → master sheet. (Monitoring tools and the lab are in **Part 4** and **Part 7**.)

---

Absolutely mate. 😤🔥 Part 2 touched pricing for Lambda. Part 3 covers the **syllabus items "cloud cost optimization strategies" and "billing models"**, the theory behind **Practical 11**.

---

# 1️⃣ CLOUD ECONOMICS: WHY BILLS SURPRISE PEOPLE 💸

## 1.1 From CapEx to OpEx (Unit I recap, now with consequences)

```
ON-PREMISES: buy hardware (CapEx) → cost is fixed and visible up front → you can't "overspend" by accident, but you waste idle capacity.
CLOUD:       rent by usage (OpEx) → every engineer with an account can create cost → spending is VARIABLE, DECENTRALIZED and DELAYED (you see it on the bill later).
```

The cloud gives **agility and elasticity**, but without **visibility and governance** you get: forgotten test servers, oversized instances, orphaned volumes, expensive data transfer, and "bill shock". Cost optimization is a **continuous practice** (people + process + tools), not a one-time cleanup.

## 1.2 TCO: Total Cost of Ownership

> **TCO** = all costs of running a workload over its lifetime, not only the sticker price.

| On-premises TCO includes | Cloud TCO includes |
|---|---|
| Hardware, licences, data-center space, power, cooling | Compute, storage, network/data transfer, managed service fees |
| Networking, security appliances | Support plan, licences (BYOL or included) |
| Staff for operations, patching, hardware lifecycle | Engineering time for migration/operations (smaller, but not zero) |
| Over-provisioning for peak, depreciation, downtime risk | Cost of waste if unmanaged; commitments (Reserved/Savings Plans) |

Tools: **AWS Pricing Calculator** (estimate before building), **AWS Migration Evaluator/TCO tools**, **Azure Pricing Calculator/TCO calculator**, **Infracost** (cost estimate for Terraform in pull requests: Unit II link).

## 1.3 The "cost = price × quantity" mindset ⭐

```
COST  =  UNIT PRICE  ×  QUANTITY (usage)
Optimize the PRICE side:    pricing models (Savings Plans, RIs, Spot), cheaper services/regions/architectures (Graviton, gp3, tiered storage)
Optimize the QUANTITY side: right-size, turn off, scale to demand, delete waste, reduce data movement, cache, compress
→ Do QUANTITY first (eliminate/reduce), THEN lock in discounts on the remaining steady usage (otherwise you commit to waste).
```

---

# 2️⃣ BILLING MODELS ⭐⭐⭐ (SYLLABUS: "BILLING MODELS")

| Model | How you pay | Example | Pros | Cons |
|---|---|---|---|---|
| **Pay-as-you-go (On-Demand)** | Per second/minute/hour of usage, no commitment | EC2 On-Demand, Lambda, S3 per GB-month | Flexible, no upfront | Highest unit price for steady use |
| **Metered per request/unit** | Per API call, GB, message, query | Lambda requests, SQS requests, API Gateway calls, DynamoDB read/write units | Fine-grained, aligns cost to value | Hard to forecast; chatty designs cost more |
| **Provisioned capacity** | Pay for reserved capacity whether used or not | RDS instance, provisioned IOPS, provisioned concurrency, DynamoDB provisioned mode | Predictable performance | Idle capacity is paid |
| **Reserved / committed use** | 1- or 3-year commitment for a discount | **Reserved Instances**, **Savings Plans**, Azure Reservations, GCP Committed Use Discounts | Big discounts (often 30-70%+) | Lock-in, risk of over-commitment |
| **Spot / preemptible (market)** | Spare capacity at deep discount; can be reclaimed | EC2 Spot (≈ up to 90% off), Azure Spot VMs, GCP Spot VMs | Cheapest compute | Interruptions (2-minute notice on AWS) |
| **Subscription / per-seat / per-licence** | Monthly fee per user/licence | Microsoft 365, SaaS tools, marketplace products | Predictable | May not scale with usage |
| **Tiered (volume) pricing** | Unit price falls as usage rises | Data transfer out, S3 storage tiers, Lambda tiers | Rewards scale | Complex to calculate |
| **Free tier** | Free allowance, then pay | AWS Free Tier (below), Lambda 1M requests | Learning/low volume free | Easy to exceed accidentally |
| **Support plans** | Percentage-of-spend or fixed monthly | AWS Basic (free), Developer, Business, Enterprise | Access to engineers/TAM | Can be a significant % of the bill |
| **Credits/enterprise discount programs** | Prepaid credits, negotiated discounts (EDP/PPA) | Startup credits, private pricing | Lower effective cost | Commit/expiry rules |

## 2.1 The AWS Free Tier (updated model for new accounts) ⭐

```
• Accounts created on/after 15 July 2025 choose a FREE PLAN or a PAID PLAN:
    FREE PLAN: up to about $200 in credits (roughly $100 on sign-up + up to $100 more by completing guided activities), usable for 6 months or until
               the credits are used; the account can't incur charges beyond credits while on the free plan (some services are restricted); upgrade to the paid plan to continue.
    PAID PLAN: pay-as-you-go with the same credits applied; no service restrictions.
• ALWAYS-FREE offers still exist for some services (monthly allowances), e.g., Lambda 1M requests + 400,000 GB-seconds, DynamoDB 25 GB storage, CloudWatch basics, SNS/SQS allowances.
• Older accounts (created before 15 July 2025) keep the previous model: 12-month free tier for some services (e.g., 750 hours/month of a t2/t3.micro EC2), plus always-free and trial offers.
ALWAYS read the current Free Tier page and the Billing → Free Tier dashboard for YOUR account; terms change.
```

## 2.2 Pricing dimensions: what you are charged for (by service type) ⭐⭐

| Category | Typical charge dimensions | Examples |
|---|---|---|
| **Compute (VMs)** | Instance type × time (per second, 60 s minimum for Linux), region, OS/licence | EC2, Azure VM |
| **Serverless compute** | Requests + GB-seconds (Lambda); vCPU-seconds + GB-seconds (Fargate) | Lambda, Fargate |
| **Block/file/object storage** | GB-month stored (+ IOPS/throughput for some), **requests**, retrieval fees, minimum duration for cold tiers | EBS gp3, EFS, S3 |
| **Databases** | Instance-hours or capacity units, storage GB-month, I/O, backups beyond free allowance | RDS, Aurora, DynamoDB |
| **Networking** | **Data transfer out to internet**, cross-AZ and cross-region transfer, NAT Gateway hours + GB, load balancer hours + LCUs, VPN/Direct Connect, **public IPv4 addresses (hourly)** | VPC, ELB |
| **Observability** | Metrics (custom), **log ingestion + storage**, dashboards, alarms, traces | CloudWatch |
| **Security** | Per finding/GB analyzed/rule evaluations | GuardDuty, Config, WAF |
| **Messaging/integration** | Per million requests/messages | SQS, SNS, API Gateway, EventBridge |
| **Support & marketplace** | Percentage or fixed fee | Business Support, AMI subscriptions |

---

# 3️⃣ HIDDEN AND SURPRISE COSTS ⚠️ (VERY COMMON IN INTERVIEWS)

| Hidden cost | Why it bites | Typical fix |
|---|---|---|
| **Data transfer OUT** (internet, cross-region) | Inbound is free, outbound is billed per GB (first ~100 GB/month free, then tiered, around $0.09/GB in major regions) | CDN (CloudFront), compress, cache, keep traffic in-region, VPC endpoints |
| **Cross-AZ traffic** | Traffic between AZs is billed per GB each way (about $0.01/GB each direction) | Keep chatty components in the same AZ when acceptable; balance HA vs cost |
| **NAT Gateway** | ≈ $0.045/hour (**~$32.85/month per gateway**) **plus $0.045 per GB processed** | VPC **gateway endpoints** for S3/DynamoDB (free), interface endpoints, one NAT per AZ only where needed, IPv6/egress-only IGW |
| **Public IPv4 addresses** | Charged ≈ $0.005/hour each (**~$3.65/month**) since 2024, including idle Elastic IPs | Release unused EIPs, use IPv6/private networking, share via load balancers |
| **Idle/forgotten resources** | Stopped instances still pay for EBS; unattached volumes; old snapshots; idle load balancers; unused RDS | Waste finder + scheduler (tested scripts below) |
| **Over-provisioned instances/storage** | Paying for 8% CPU use | Right-size (Compute Optimizer) |
| **Logs and metrics** | CloudWatch Logs ingestion + indefinite retention; high-cardinality custom metrics | Retention policies, sample/trim logs, drop debug logs (Unit IV cost note) |
| **Provisioned throughput/IOPS/concurrency** | Paid even when unused | Use on-demand modes or autoscale |
| **Managed service minimums** | e.g., OpenSearch/MSK/NAT/ELB base hourly fees | Consolidate, choose serverless/smaller options |
| **Snapshots/backups sprawl** | Accumulate forever | Lifecycle policies (AWS Backup, DLM) |
| **S3 request and retrieval fees** | Millions of tiny GET/PUT; Glacier retrieval and minimum-duration fees | Batch objects, choose the right class, Intelligent-Tiering |
| **Cross-account/region data replication** | Doubles storage + transfer | Replicate only what's needed |
| **Dev/test left running 24×7** | 70% of the hours are nights/weekends | Scheduling |
| **Free tier exceeded silently** | Usage beyond allowance is billed | Budgets and alerts from day 1 |
| **Support plan and Marketplace subscriptions** | Percentage-of-spend or auto-renewing | Review regularly |
| **Cost of mistakes** (leaked keys → crypto mining, runaway Lambda loops, recursive S3 triggers) | Bills can spike by thousands in hours | Guardrails, budgets, anomaly detection (Part 4), IAM security (Unit V), concurrency limits |

---

# 4️⃣ FinOps: CLOUD FINANCIAL MANAGEMENT ⭐⭐⭐

> **FinOps** (Cloud Financial Operations) is a cultural practice and framework that brings **engineering, finance and business** together to make **data-driven spending decisions**, maximizing **business value** of cloud (not just cutting cost). Governed by the **FinOps Foundation** (a Linux Foundation project).

## 4.1 FinOps principles (summarized)

```
1. Teams collaborate (engineering + finance + product)       4. Everyone takes ownership of their cloud usage
2. Business value drives technology decisions                5. FinOps data should be accessible, timely and accurate
3. Take advantage of the variable cost model of the cloud    6. A centralized team drives FinOps (enablement, not policing)
```

## 4.2 The FinOps lifecycle (three phases) ⭐

```
   ┌─────────────┐        ┌─────────────┐        ┌─────────────┐
   │   INFORM    │ ─────▶ │  OPTIMIZE   │ ─────▶ │   OPERATE   │ ──┐
   │ visibility, │        │ rate + usage│        │ governance, │   │ continuous
   │ allocation, │        │ reduce waste│        │ automation, │   │ loop
   │ benchmarks  │        │ commitments │        │ culture     │   │
   └─────────────┘        └─────────────┘        └─────────────┘   │
          ▲──────────────────────────────────────────────────────────┘
```

| Phase | Activities | Outputs |
|---|---|---|
| **Inform** | Tagging/account structure, cost allocation, showback/chargeback, dashboards, forecasting, unit costs | "Who spends what, on what, and why?" |
| **Optimize** | Rightsizing, scheduling, commitments (SP/RI), spot, storage tiering, architecture changes, waste removal | Lower rate and lower usage |
| **Operate** | Budgets/alerts, policies, automation, KPIs, reviews, engineering workflows, training | Sustained efficiency and accountability |

**FinOps maturity:** **Crawl** (basic visibility, reactive), **Walk** (allocation, regular optimization, forecasting), **Run** (automation, unit economics, real-time decisions). (The framework has been updated to cover wider "scopes" beyond public cloud such as SaaS and AI/data-center spend: check the FinOps Foundation site for the current version.)

## 4.3 Showback vs chargeback ⭐

| | **Showback** | **Chargeback** |
|---|---|---|
| Meaning | Show teams their costs (information) | Actually bill teams/cost centers internally |
| Effect | Awareness, accountability culture | Financial accountability |
| Needs | Good tagging/allocation | Accurate allocation + agreed rules |

## 4.4 The AWS Well-Architected **Cost Optimization** pillar ⭐

| Area | Meaning |
|---|---|
| **Practice Cloud Financial Management** | FinOps function, budgets, culture |
| **Expenditure and usage awareness** | Governance, tagging, monitoring, cost attribution |
| **Cost-effective resources** | Right service, right size, right pricing model |
| **Manage demand and supply resources** | Scale with demand, buffer/throttle |
| **Optimize over time** | Review new services/features regularly (e.g., Graviton, new storage classes) |

---

# 5️⃣ THE OPTIMIZATION TOOLBOX ⭐⭐⭐⭐

## 5.1 Rightsizing (usage side)

```
Match resource size to ACTUAL utilization. Typical rule: sustained CPU < 20-30% and memory low over 2+ weeks → downsize one or more steps.
Signals: CloudWatch/Prometheus (Unit IV) CPU, memory, network ; AWS Compute Optimizer (EC2, EBS, Lambda, ECS-on-Fargate recommendations) ; Azure Advisor ; GCP Recommender
Example (illustrative us-east-1 list prices): m5.2xlarge $0.384/h at ~8% CPU → m5.large $0.096/h:  $280.32/month → $70.08/month = 75% saving
Also rightsize: EBS volume sizes/types (gp2 → gp3 is cheaper and independently tunable), RDS instance classes, Lambda memory (Part 2), Kubernetes requests/limits.
```

## 5.2 Scheduling and turning things off ⭐ (biggest easy win for non-production)

```
A dev/test instance used 10 hours × 22 working days = 220 h/month vs 730 h running 24×7  →  saves ~70% (tested: 10 instances at $0.10/h: $730 → $220)
Tools: AWS Instance Scheduler solution, EventBridge Scheduler + Lambda (tested script below), SSM Automation, Azure Automation/auto-shutdown, GCP instance schedules,
       Kubernetes cluster autoscaler/KEDA scale-to-zero for non-prod namespaces
Add: "Environment=dev" + "Schedule=office-hours" tags drive the automation (governance by tags)
```

## 5.3 Autoscaling and elasticity (Unit I Part 4)

```
Provision for typical load and SCALE for peaks (target tracking on CPU/requests/queue depth). Scale IN aggressively enough (cooldowns) so you don't pay for yesterday's peak.
Use scheduled scaling for known patterns; predictive scaling for recurring ones; set sensible min/max to cap runaway cost.
```

## 5.4 Pricing-model mix: On-Demand, Savings Plans, Reserved Instances, Spot ⭐⭐⭐

| Option | Commitment | Typical discount* | Flexibility | Best for |
|---|---|---|---|---|
| **On-Demand** | None | 0% | Full | Unpredictable, short-lived, new workloads |
| **Compute Savings Plan** | $/hour for 1 or 3 years | up to ~66% | **Most flexible**: any instance family/size/region/OS, also **Fargate and Lambda** | Broad steady baseline |
| **EC2 Instance Savings Plan** | $/hour for 1/3 years for a family in a region | up to ~72% | Size/OS flexibility within a family+region | Stable family usage |
| **Standard Reserved Instance** | 1/3 years for specific attributes | up to ~72% | Low (can sell on the RI Marketplace) | Very predictable (also RDS, ElastiCache, OpenSearch RIs) |
| **Convertible RI** | 1/3 years | up to ~66% | Can exchange attributes | Evolving needs |
| **Spot Instances** | None | up to ~90% | Can be interrupted (2-minute warning) | Stateless, fault-tolerant, batch, CI runners, big data, containers with checkpointing |
| **Dedicated Hosts/Capacity Reservations** | Optional | Varies | Compliance/licensing/capacity guarantees | BYOL, regulatory |

\*Discounts depend on term, payment option (**No upfront / Partial upfront / All upfront**), instance type and region; they change over time. Use the AWS Pricing Calculator for your numbers.

**Commitment strategy (what mature teams do):**

```
1. First RIGHT-SIZE and eliminate waste (don't commit to waste).
2. Cover the STEADY BASELINE (minimum usage that is always on) with Compute Savings Plans (+ RIs for databases).
3. Let AUTOSCALING + ON-DEMAND handle the variable peaks.
4. Use SPOT for interruption-tolerant work (batch, CI, dev, containers with Spot capacity providers).
5. Track COVERAGE (% of eligible spend covered by commitments) and UTILIZATION (% of the commitment you actually use) in Cost Explorer (Part 4). Aim for high utilization (≈95%+); coverage 60-80% of steady baseline is common.
6. Stagger commitments (laddering) and review at least quarterly; remember AWS commitments are per-account/organization-wide sharing.
```

Spot best practices: diversify instance types/AZs (capacity-optimized allocation), handle the **interruption notice** (instance metadata / EventBridge event), checkpoint state, use Auto Scaling groups with mixed instances (On-Demand base + Spot), EKS/ECS Spot node groups, **Fargate Spot** for tolerant tasks.

## 5.5 Worked savings example (tested arithmetic) 🧮

Assume an illustrative On-Demand price of **$0.10/hour**, 730 hours/month:

| Scenario | Monthly cost | Saving vs baseline |
|---|---|---|
| **Baseline:** 4 instances On-Demand 24×7 | 4 × 730 × 0.10 = **$292.00** | - |
| 4 instances on a 1-year Savings Plan (illustrative 30% off) | 4 × 730 × 0.07 = **$204.40** | 30% |
| **Mixed:** 2 on Savings Plan 24×7 + 2 On-Demand for 180 peak hours | $102.20 + $36.00 = **$138.20** | **52.7%** |
| Batch job: 10 instances × 100 h On-Demand | **$100.00** | - |
| Same batch on Spot (illustrative 70% off) | **$30.00** | 70% |
| Dev fleet: 10 instances 24×7 | **$730.00** | - |
| Dev fleet scheduled 10 h × 22 days (220 h) | **$220.00** | **69.9%** |
| Rightsize m5.2xlarge → m5.large (1 instance) | $280.32 → **$70.08** | **75%** |

Combining measures (right-size + schedule non-prod + commit the baseline + Spot for batch) commonly yields **30-60% overall reduction** in practice (depends on starting waste).

## 5.6 Storage optimization ⭐⭐

| Technique | Detail |
|---|---|
| **S3 storage classes** | Standard → **Intelligent-Tiering** (automatic, for unknown patterns) → Standard-IA / One Zone-IA → Glacier Instant/Flexible/Deep Archive (Unit I Part 2); mind **minimum storage duration** and **retrieval fees** |
| **S3 lifecycle rules** | Transition and expire automatically (JSON below); also expire incomplete multipart uploads and old versions |
| **EBS** | **gp2 → gp3** (cheaper, set IOPS independently), delete unattached volumes, right-size, snapshot lifecycle (Data Lifecycle Manager) |
| **EFS** | Lifecycle management to Infrequent Access, One Zone for non-critical data |
| **Compression/dedup/format** | Parquet/ORC, gzip/zstd, avoid storing huge raw logs |
| **Data retention policies** | Delete what you don't need (also a privacy/compliance win) |
| **Backups** | Right retention, avoid duplicate cross-region copies unless needed |

Illustrative: 10 TB in S3 Standard (≈ $0.023/GB-month) = **$235.52/month**; moving 80% to a cheaper archive-instant class (≈ $0.004/GB-month) = **$79.87/month** (**≈66% saving**), if access patterns allow (always check retrieval fees).

S3 lifecycle configuration example:

```json
{
  "Rules": [
    {
      "ID": "logs-tiering-and-expiry",
      "Status": "Enabled",
      "Filter": { "Prefix": "logs/" },
      "Transitions": [
        { "Days": 30, "StorageClass": "STANDARD_IA" },
        { "Days": 90, "StorageClass": "GLACIER_IR" }
      ],
      "Expiration": { "Days": 365 },
      "AbortIncompleteMultipartUpload": { "DaysAfterInitiation": 7 }
    }
  ]
}
```

```bash
aws s3api put-bucket-lifecycle-configuration --bucket my-bucket --lifecycle-configuration file://lifecycle.json
```

## 5.7 Network cost optimization ⭐

```
• Use CDN (CloudFront) to cut origin egress and latency ; compress responses ; cache aggressively
• Prefer VPC GATEWAY ENDPOINTS for S3/DynamoDB (free) instead of sending traffic through NAT (which charges per GB)
• Minimize NAT: one per AZ only where needed ; consider NAT instances for small dev setups ; IPv6 + egress-only IGW
• Keep chatty services in the same AZ/region when HA allows ; avoid unnecessary cross-region replication
• Release unused Elastic IPs ; consolidate load balancers (host/path routing instead of one ALB per service)
• Use private links/Direct Connect only when traffic volume justifies ; monitor data transfer by service in Cost Explorer
```

## 5.8 Database optimization

```
• Right-size instances; use Graviton (db.r6g/r7g) ; Aurora Serverless v2 for variable load ; DynamoDB on-demand for unpredictable, provisioned + autoscaling for steady
• Reserved Instances for steady production databases ; stop/snapshot dev databases when idle ; delete old snapshots
• Add read replicas/caching (ElastiCache) instead of upsizing the primary ; archive cold data to S3 ; tune queries/indexes (your DB course 🔗) to reduce capacity needs
• Use Multi-AZ where required only ; storage autoscaling thresholds ; Performance Insights for hotspots
```

## 5.9 Compute modernization: Graviton, serverless, containers ⭐

| Move | Effect |
|---|---|
| **ARM/Graviton** (`t4g`, `m7g`, Lambda `arm64`, RDS Graviton) | Often ~20% lower price for similar or better performance (test compatibility) |
| **Serverless for spiky/low traffic** | Scale to zero, no idle cost (Part 2 tested numbers) |
| **Containers on shared nodes / Fargate Spot / bin-packing** | Higher utilization per node; Karpenter/Cluster Autoscaler right-sizes nodes; request/limit tuning |
| **Managed services instead of self-managed** | Lower operations cost (people time), though sometimes higher unit price: count engineering time |
| **Latest generation instances** | Better price/performance than older generations |
| **Burstable (T) instances for light workloads** | Cheap baseline (watch CPU credit and "unlimited mode" surplus charges) |

## 5.10 Licensing and software

```
Windows/SQL Server/Oracle licences can dominate cost: use BYOL/Hybrid Benefit (Azure), License Manager (AWS), open-source engines (PostgreSQL/Aurora), Linux where possible,
license-included only when needed ; review marketplace subscriptions and SaaS seats regularly.
```

## 5.11 Eliminate waste (the "zombie" hunt) 🧟

Checklist: stopped-but-not-terminated instances (EBS still billed), **unattached EBS volumes**, **old snapshots/AMIs**, **unassociated Elastic IPs**, idle **load balancers/NAT gateways**, unused RDS/ElastiCache/OpenSearch clusters, orphaned log groups with infinite retention, empty or unused S3 buckets with versioned junk, unused Lambda provisioned concurrency, forgotten test environments, idle SageMaker/Notebook instances, abandoned CloudFormation/Terraform stacks. Use **tags with owners and TTLs**, **Cost Optimization Hub/Trusted Advisor/Compute Optimizer**, and automated reports.

## 5.12 Architecture-level savings

```
Decouple with queues to smooth peaks (smaller fleets) · cache results (CDN, ElastiCache, API caching) · batch and compress · async instead of waiting · event-driven (no polling) ·
right database for the access pattern · multi-AZ only where RTO/RPO require · design for data locality · avoid chatty microservice calls · use the cheapest storage class that meets access needs ·
choose region wisely (price + latency + compliance) · ephemeral environments created/destroyed by IaC (Unit II) · test environments sized smaller than production
```

## 5.13 Observability and CI/CD cost (Units III-IV) 📊

```
Logs: set retention, sample/trim noisy logs, avoid DEBUG in prod, cheaper tiers/archives ; Metrics: control custom-metric cardinality ; Traces: sampling ;
CI/CD: cache dependencies, auto-stop self-hosted runners, spot runners, shorter pipelines, delete old artifacts/images (ECR lifecycle policies)
```

---

# 6️⃣ TESTED AUTOMATION: SCHEDULER AND WASTE FINDER 🧪

## 6.1 Cost-saving EC2 scheduler (Lambda) (`scheduler_handler.py`)

```python
import os
import boto3

TAG_KEY = os.environ.get("TAG_KEY", "Schedule")
TAG_VALUE = os.environ.get("TAG_VALUE", "office-hours")

def lambda_handler(event, context):
    action = event.get("action", "stop")               # {"action": "stop"} in the evening, {"action": "start"} in the morning
    ec2 = boto3.client("ec2")
    state = "running" if action == "stop" else "stopped"
    ids = []
    for page in ec2.get_paginator("describe_instances").paginate(
            Filters=[{"Name": f"tag:{TAG_KEY}", "Values": [TAG_VALUE]}, {"Name": "instance-state-name", "Values": [state]}]):
        for res in page["Reservations"]:
            ids += [i["InstanceId"] for i in res["Instances"]]
    if ids:
        (ec2.stop_instances if action == "stop" else ec2.start_instances)(InstanceIds=ids)
    print({"action": action, "instances": ids})
    return {"action": action, "count": len(ids), "instances": ids}
```

Tested with a local AWS mock: **only the two tagged instances were stopped; the untagged instance kept running; `start` brought the two back.** Deploy with a least-privilege role (`ec2:DescribeInstances`, `ec2:StopInstances`, `ec2:StartInstances`, plus logs) and trigger with **EventBridge Scheduler**:

```bash
# stop at 20:00 IST Mon-Fri, start at 09:00 IST (cron in UTC offset handled by timezone parameter)
aws scheduler create-schedule --name stop-dev-evening --schedule-expression "cron(0 20 ? * MON-FRI *)" --schedule-expression-timezone "Asia/Kolkata" \
  --flexible-time-window Mode=OFF --target '{"Arn":"arn:aws:lambda:ap-south-1:ACCOUNT_ID:function:ec2-scheduler","RoleArn":"arn:aws:iam::ACCOUNT_ID:role/scheduler-invoke","Input":"{\"action\":\"stop\"}"}'
```

Saving example: scheduling 10 non-production instances from 730 h to 220 h saves ≈ **70%** of their compute cost (stopped instances still pay for attached EBS storage).

## 6.2 Waste finder (`waste_finder.py`, read-only)

```python
def find_waste(region="ap-south-1", snapshot_days=90):
    ec2 = boto3.client("ec2", region_name=region)
    vols = [(v["VolumeId"], v["Size"]) for v in ec2.describe_volumes(Filters=[{"Name": "status", "Values": ["available"]}])["Volumes"]]
    eips = [a["PublicIp"] for a in ec2.describe_addresses()["Addresses"] if "AssociationId" not in a]
    cutoff = dt.datetime.now(dt.timezone.utc) - dt.timedelta(days=snapshot_days)
    snaps = [s["SnapshotId"] for s in ec2.describe_snapshots(OwnerIds=["self"])["Snapshots"] if s["StartTime"] < cutoff]
    return {"unattached_volumes": vols, "unassociated_eips": eips, "old_snapshots": snaps}
```

Tested result on a mock account: `waste finder -> {'unattached_volumes': 1, 'unassociated_eips': 1, 'old_snapshots': 0}`. Equivalent CLI one-liners (Practical 11):

```bash
aws ec2 describe-volumes --filters Name=status,Values=available --query "Volumes[].[VolumeId,Size,CreateTime]" --output table
aws ec2 describe-addresses --query "Addresses[?AssociationId==null].[PublicIp,AllocationId]" --output table
aws ec2 describe-snapshots --owner-ids self --query "Snapshots[?StartTime<='2026-06-01'].[SnapshotId,VolumeSize,StartTime]" --output table
aws elbv2 describe-load-balancers --query "LoadBalancers[].[LoadBalancerName,CreatedTime]" --output table    # then check RequestCount metric for idle ones
aws ec2 describe-instances --filters Name=instance-state-name,Values=stopped --query "Reservations[].Instances[].[InstanceId,StateTransitionReason]" --output table
```

---

# 7️⃣ SERVERLESS vs ALWAYS-ON: THE BREAK-EVEN (TESTED NUMBERS) ⚖️

Always-on small VM (illustrative **$0.0208/h → $15.18/month**) vs Lambda at **200 ms and 512 MB per request** (excluding API Gateway and DB):

| Requests / month | Lambda cost | Cheaper |
|---:|---:|---|
| 1,000,000 | **$0.00** (free tier) | Lambda |
| 5,000,000 | **$2.47** | Lambda |
| 12,000,000 (≈ 4.6 req/s average) | ≈ **$15.5** | break-even |
| 20,000,000 | **$30.47** | VM |
| 50,000,000 | **$86.47** | VM (if one VM can handle the load) |
| 100,000,000 | **$179.80** | VM/containers |

Interpretation: below roughly **10-12M such requests per month** Lambda wins on compute cost; above that, steady load favors always-on capacity **if** a VM can actually serve the traffic and you count operations effort. Real decisions must include API Gateway, DynamoDB, logs, availability needs and engineering time.

---

# 8️⃣ COMMITMENT MANAGEMENT METRICS 📏

| Metric | Formula | Target |
|---|---|---|
| **Savings Plan/RI utilization** | Used commitment ÷ purchased commitment | ≈ 95-100% (below 90% = over-committed) |
| **Coverage** | Spend covered by commitments ÷ eligible On-Demand-equivalent spend | Cover the steady baseline (e.g., 60-80%); leave headroom |
| **Effective savings rate** | (On-Demand equivalent − actual cost) ÷ On-Demand equivalent | Track monthly |
| **Waste %** | Idle/unattached/oversized spend ÷ total | Drive down continuously |
| **Unit cost** | Cost ÷ business unit (orders, active users, requests, GB processed) | Should fall or stay flat as you scale |

**Unit economics example:** monthly bill $12,000 for 2,000,000 orders → **$0.006 per order**. If the bill rises 30% but orders rise 60%, unit cost **fell**: growth, not waste. FinOps focuses on **efficiency (unit cost)**, not only absolute spend.

---

# 9️⃣ TAGGING AND COST ALLOCATION ⭐⭐ (BRIDGE TO PART 4)

```
Standard tags: Owner (team/email) · Project/Application · Environment (dev/test/prod) · CostCenter · DataClass · Schedule · TTL/ExpiryDate · ManagedBy (Terraform/CFN)
Enforce: IaC modules add default tags (Terraform `default_tags`, Unit II) · Tag policies + SCPs/Config rules (Part 5) · Lambda/automation to tag-on-create · deny untagged creation via policy
Activate COST ALLOCATION TAGS in Billing so tags appear in Cost Explorer and CUR (they are NOT reported until activated, and only for usage after activation)
Multi-account strategy: separate accounts per environment/team (Organizations) + consolidated billing (volume discounts and shared Savings Plans)
Untagged/shared costs: allocate by usage proportion or fixed rules (shared services, support, networking) → showback/chargeback
```

---

# 🔟 AZURE AND GCP EQUIVALENTS ☁️

| Idea | AWS | Azure | Google Cloud |
|---|---|---|---|
| Pay-as-you-go | On-Demand | Pay-as-you-go | On-demand |
| Commitment discounts | Savings Plans, Reserved Instances | **Reservations**, **Azure Savings Plan for compute** | **Committed Use Discounts (CUDs)** (+ automatic **sustained-use discounts** on some VMs) |
| Spare capacity | Spot | **Spot VMs** | **Spot VMs** (formerly preemptible) |
| Licence savings | License Manager/BYOL | **Azure Hybrid Benefit** | BYOL/sole-tenant nodes |
| Cost tools | Cost Explorer, Budgets, Compute Optimizer, Trusted Advisor, Cost Optimization Hub | **Cost Management + Billing**, **Azure Advisor**, Azure Budgets | **Cloud Billing reports, Budgets & alerts, Recommender, FinOps Hub** |
| Pricing calculator | AWS Pricing Calculator | Azure Pricing Calculator | Google Cloud Pricing Calculator |
| Free offers | Free Tier (plans/credits + always-free) | Free account (credits + 12-month + always-free) | Free Trial credits + Free Tier |
| Scheduling | Instance Scheduler | Auto-shutdown/Automation | Instance schedules |

---

# 1️⃣1️⃣ THE OPTIMIZATION WORKFLOW AND PLAYBOOK ✅⭐⭐⭐ (PRACTICAL 11 LINK)

```
STEP 1  INFORM    Turn on Cost Explorer; activate cost allocation tags; enable billing alerts/Budgets; review the last 3-6 months (by service, account, tag, region)
STEP 2  FIND TOP  Identify the top 5 cost drivers (usually EC2, RDS, S3, data transfer, NAT, CloudWatch) and the fastest-growing items
STEP 3  WASTE     Delete/stop zombies (volumes, EIPs, snapshots, idle LBs, stopped instances) → quick wins, zero risk
STEP 4  RIGHTSIZE Use Compute Optimizer/CloudWatch to downsize underutilized instances/volumes/databases (test; then change)
STEP 5  SCHEDULE  Stop non-production outside work hours (scheduler)
STEP 6  STORAGE   Lifecycle rules, Intelligent-Tiering, gp2→gp3, retention policies
STEP 7  NETWORK   Gateway endpoints, CDN, reduce NAT/cross-AZ/egress
STEP 8  COMMIT    Cover the steady baseline with Savings Plans/RIs (after steps 3-7); Spot for tolerant workloads
STEP 9  ARCHITECT Serverless/containers, Graviton, caching, decoupling, managed services
STEP 10 OPERATE   Budgets + anomaly detection, monthly reviews, KPIs (unit cost, utilization, waste %), policy as code, training
Verify savings in Cost Explorer; document recommendations with estimated monthly savings, risk and owner.
```

## 11.1 Sample recommendation table (use in Practical 11 report) ✍️

| # | Finding (evidence) | Recommendation | Est. monthly saving | Risk | Effort |
|---|---|---|---|---|---|
| 1 | 3 unattached EBS volumes (300 GB gp2) | Snapshot (if needed) then delete; migrate others to gp3 | ~$30 + 20% on gp3 | Low | Low |
| 2 | Dev EC2 running 24×7 (CPU < 5% nights) | Schedule Mon-Fri 9-19 | ~70% of those instances | Low | Low |
| 3 | `m5.2xlarge` at 8% average CPU | Downsize to `m5.large` | ~$210 (75%) | Medium (test) | Medium |
| 4 | NAT Gateway carrying S3 traffic | Add S3 gateway endpoint | Saves $0.045/GB processed | Low | Low |
| 5 | CloudWatch log groups with no retention | Set 14-30 days retention | Varies | Low | Low |
| 6 | Steady 6 instances 24×7 | Compute Savings Plan on baseline | ~30-40% of baseline | Commit risk | Low |
| 7 | 5 TB S3 Standard, rarely read | Lifecycle to IA/Glacier IR | ~50-65% of that data cost | Low (check retrieval) | Low |

---

# 1️⃣2️⃣ ANTI-PATTERNS 🚨

| Anti-pattern | Why bad | Better |
|---|---|---|
| Buying Savings Plans before cleaning waste | Locks in over-provisioning | Optimize usage first, then commit |
| Over-committing (utilization < 90%) | Paying for unused commitment | Commit to the proven baseline; ladder purchases |
| No tags/ownership | Can't allocate or act | Mandatory tags + policy |
| Only watching the monthly invoice | Too late | Daily Cost Explorer, Budgets, anomaly alerts |
| Cheapest-instance-only thinking | Ignores performance, ops time | Cost per unit of work; total cost |
| Ignoring data-transfer/NAT costs in design | Architecture-driven surprises | Cost review in design (Infracost, calculator) |
| Right-sizing without testing/monitoring | Outages | Gradual changes, metrics, rollback |
| Spot for stateful/critical singletons | Interruptions cause outages | Spot only for fault-tolerant work |
| Cost-cutting that harms reliability/security (turning off logs/backups) | Bigger incidents later | Cut waste, not safeguards |
| One-off "cost saving project" | Waste returns | Continuous FinOps practice |

---

# 1️⃣3️⃣ EXAM ANSWER TEMPLATE ✍️

**Q. Explain cloud billing models and cost optimization strategies.**

```
1. Intro: cloud = OpEx, variable cost; need FinOps (Inform-Optimize-Operate) to control spending.
2. Billing models table: pay-as-you-go, per-request metering, provisioned, reserved/savings plans, spot, subscription, tiered, free tier (+ AWS Free Tier plans/credits).
3. What you pay for: compute, storage, requests, data transfer, NAT/IPv4/LB, logs; hidden costs (egress, cross-AZ, idle resources).
4. Optimization strategies (each: idea + example + saving): rightsizing, scheduling, autoscaling, pricing-model mix (On-Demand/SP/RI/Spot), storage tiering/lifecycle,
   network (endpoints/CDN), databases, serverless/Graviton, waste elimination, architecture, tagging/governance.
5. Worked numeric example (mixed SP + On-Demand = 52.7% saving; scheduling 70%; rightsizing 75%).
6. Tools (Cost Explorer, Budgets, Compute Optimizer, Trusted Advisor, Pricing Calculator) and metrics (coverage, utilization, unit cost).
7. Pitfalls and conclusion: optimize usage first, then commit; continuous practice.
```

---

# 1️⃣4️⃣ VIVA QUESTIONS (PART 3) 🎯

**Q1. What are the main cloud billing models?** Pay-as-you-go, per-request/unit metering, provisioned capacity, reserved/committed use (Reserved Instances, Savings Plans), spot, subscription/licence, tiered pricing and free tiers.

**Q2. Savings Plans vs Reserved Instances?** Both trade a 1- or 3-year commitment for discounts; Savings Plans commit to an hourly spend and are more flexible (Compute SPs cover EC2, Fargate, Lambda across families/regions), while RIs commit to specific instance attributes (convertible RIs allow exchanges).

**Q3. What is Spot and its risk?** Spare capacity at up to ~90% discount that AWS can reclaim with a 2-minute notice; suitable only for fault-tolerant workloads.

**Q4. What is FinOps?** A cross-functional practice (engineering, finance, business) managing cloud cost for business value through Inform, Optimize and Operate phases.

**Q5. Name major hidden cloud costs.** Data transfer out, cross-AZ traffic, NAT Gateway processing, public IPv4 addresses, idle/unattached resources, log retention, provisioned capacity, support plans.

**Q6. What is rightsizing and how do you decide?** Matching resource size to actual usage using monitoring/Compute Optimizer; sustained low CPU/memory over weeks indicates downsizing candidates.

**Q7. Why schedule non-production resources?** They are needed only during work hours; running 220 instead of 730 hours saves about 70% of compute cost.

**Q8. How do you optimize storage cost?** Lifecycle rules, Intelligent-Tiering, cheaper classes for cold data, gp2→gp3, deleting unattached volumes and old snapshots, retention policies.

**Q9. Why optimize usage before buying commitments?** Commitments lock spend; committing to waste or oversized resources wastes money for 1-3 years.

**Q10. What are commitment coverage and utilization?** Coverage is the share of eligible spend covered by commitments; utilization is the share of the commitment actually used (aim ≈ 95%+).

**Q11. What are showback and chargeback?** Showback reports costs to teams for awareness; chargeback bills teams internally.

**Q12. What is unit economics in FinOps?** Cost per business unit (order, user, request), showing efficiency as the business grows.

**Q13. Why must cost allocation tags be activated?** Tags only appear in Cost Explorer and CUR after activation in Billing, and only for usage after activation.

**Q14. When is Lambda cheaper than a VM?** For low or spiky traffic (scale-to-zero plus free tier); at very high steady volume an always-on instance with commitments can be cheaper.

**Q15. How does the AWS Free Tier work for new accounts?** New accounts (after July 2025) choose a free plan with up to about $200 in credits for six months or until credits are used, or a paid plan; some always-free allowances remain; older accounts keep the previous 12-month free tier model.

---

# 🧠 PART 3 MASTER SHEET

```
ECONOMICS: CapEx → OpEx ; variable, decentralized, delayed cost ; TCO ; cost = price × quantity → reduce QUANTITY first, then optimize PRICE
BILLING MODELS: pay-as-you-go · per-request metering · provisioned · reserved/committed (RI, Savings Plans) · spot · subscription/licence · tiered · free tier · support plans · credits/EDP
FREE TIER: accounts from 15 Jul 2025 → free plan (≈$200 credits, 6 months) or paid plan ; always-free allowances (e.g., Lambda 1M req + 400k GB-s) ; older accounts 12-month model
PRICE DIMENSIONS: instance-time · GB-month · requests · data transfer OUT (in free) · cross-AZ ~$0.01/GB each way · NAT ~$0.045/h + $0.045/GB · public IPv4 ~$0.005/h · LB hours/LCU · log ingestion/retention
FINOPS: Inform → Optimize → Operate ; crawl/walk/run ; showback vs chargeback ; Well-Architected Cost pillar (financial mgmt, awareness, cost-effective resources, demand/supply, optimize over time)
TOOLBOX: rightsize (Compute Optimizer) · schedule non-prod (~70%) · autoscale · SP/RI baseline + On-Demand peaks + Spot batch · S3 lifecycle/Intelligent-Tiering · gp3 · endpoints/CDN/NAT trim · DB RIs/serverless ·
         Graviton ~20% · serverless · delete zombies · tags · architecture (cache, queue, async)
TESTED MATHS: 4×OD $292 → mixed SP+OD $138.20 (−52.7%) · dev schedule $730→$220 (−69.9%) · rightsize $280.32→$70.08 (−75%) · S3 10TB $235.52→$79.87 (−66%) · Lambda break-even ≈ 12M req/mo vs $15.18 VM
COMMITMENTS: coverage (baseline 60-80%) · utilization ≈95%+ · stagger/ladder · review quarterly ; spot: diversify, handle 2-min notice
TAGGING: Owner/Project/Environment/CostCenter/Schedule/TTL ; activate cost allocation tags ; enforce with IaC + policy ; multi-account + consolidated billing
AUTOMATION (tested): EC2 scheduler Lambda (tag-driven stop/start) · waste finder (unattached EBS, unassociated EIP, old snapshots)
WORKFLOW: inform → top drivers → waste → rightsize → schedule → storage → network → commit → architect → operate ; verify in Cost Explorer ; unit cost KPIs
```

---

## 🫡 PART 3 STATUS

You can explain every major billing model, the hidden costs behind surprise bills, FinOps and the Well-Architected cost pillar, and apply a full optimization toolbox with tested calculations and automation (scheduler and waste finder).

**STOP here.** Next up:

> **PART 4 — Cost Monitoring and FinOps Tooling (Cost Explorer, Budgets, CUR/Data Exports, anomaly detection, tagging, billing alarms) 📊**
