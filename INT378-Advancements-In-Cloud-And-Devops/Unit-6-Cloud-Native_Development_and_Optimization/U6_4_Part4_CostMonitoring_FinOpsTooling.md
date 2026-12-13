# 📊 UNIT VI — PART 4: COST MONITORING AND FinOps TOOLING

> **Covered in this document:** why cost needs the same monitoring discipline as performance (Unit IV link) → the **AWS billing and cost management toolset** (Billing console, **Cost Explorer**, **Budgets**, **Cost Anomaly Detection**, **Cost and Usage Report / Data Exports**, **Cost Categories**, **cost allocation tags**, Compute Optimizer, Trusted Advisor, Cost Optimization Hub, Pricing Calculator, Free Tier dashboard) → **reading a bill** (blended vs unblended vs amortized costs, credits, tax, refunds, usage types) → **Cost Explorer in depth** (views, granularity, group-by, filters, forecasts, reports, RI/Savings Plans utilization and coverage, API and CLI) → **AWS Budgets in depth** (budget types, thresholds, actual vs forecasted, notifications, **budget actions**, CLI with tested JSON) → **billing alarms with CloudWatch** → **Cost Anomaly Detection** → **tagging strategy and activation** → **Cost and Usage Report with Athena** (SQL examples) → **dashboards** (QuickSight, Grafana + CloudWatch/Athena, links to Unit IV) → **cost in CI/CD** (Infracost) → **multi-account cost management** (Organizations, consolidated billing, shared commitments) → **cost reports with Python** (tested reporter) → **cost governance and review cadence** → Azure and GCP equivalents → a **cost-monitoring setup checklist** → common mistakes → viva → master sheet.

---

Absolutely mate. 😤🔥 Part 3 told you **what to optimize**. Part 4 is **how to see it**: the syllabus item **"cost monitoring."** This is the foundation of **Practical 11**.

---

# 1️⃣ COST MONITORING = OBSERVABILITY FOR MONEY 💸

```
Unit IV: metrics → dashboards → alerts → SLOs → incident response       (for PERFORMANCE and RELIABILITY)
Unit VI: cost data → dashboards → budgets/alerts → anomaly detection → savings actions   (for SPEND)
Same loop: MEASURE → VISUALIZE → ALERT → ACT → REVIEW. And the same rule: "you can't optimize what you can't see."
```

## 1.1 Questions cost monitoring must answer

```
1. WHAT are we spending (by service, account, region, environment, team, product)?        4. WHERE are the anomalies/spikes and why?
2. WHO owns it (tags, accounts, cost categories)?                                           5. ARE we on budget? What will the month-end bill be (forecast)?
3. HOW is it trending (daily/monthly, vs last period, vs business growth: unit cost)?       6. WHAT can we save, and did the savings land?
```

---

# 2️⃣ THE AWS COST MANAGEMENT TOOLSET ⭐⭐⭐

| Tool | What it does | Cost |
|---|---|---|
| **Billing and Cost Management console (Billing home)** | Month-to-date spend, bills, invoices, payment methods, Free Tier usage dashboard | Free |
| **AWS Cost Explorer** | Interactive charts/tables of past cost and usage, **forecasts**, RI/Savings Plans reports, rightsizing recommendations | UI free (must be enabled; API requests ≈ $0.01 each) |
| **AWS Budgets** | Set cost/usage/coverage/utilization budgets; alerts (actual or forecasted); **budget actions** | Basic use free; check current pricing for actions/extra budgets |
| **AWS Cost Anomaly Detection** | ML-based detection of unusual spend; alerts with root-cause hints | Free |
| **Cost and Usage Report (CUR) / Data Exports** | The **most detailed** billing data (line items per resource/hour) delivered to S3 (CSV/Parquet) for Athena/QuickSight/BI | Free (S3/Athena costs apply); **CUR 2.0** via **Data Exports** |
| **Cost allocation tags + Cost Categories** | Attribute costs to teams/projects; group costs with rules | Free |
| **Compute Optimizer** | Rightsizing recommendations (EC2, EBS, Lambda, ECS on Fargate, ASG) from CloudWatch metrics | Free tier of recommendations; enhanced metrics optional |
| **Trusted Advisor** (cost optimization checks) | Idle resources, underutilized instances, unassociated EIPs (full checks need Business/Enterprise support) | Basic checks free |
| **Cost Optimization Hub** | Central list of optimization recommendations across accounts/regions with estimated savings | Free |
| **Savings Plans / Reservations pages** | Purchase recommendations, utilization, coverage | Free |
| **AWS Pricing Calculator** | Estimate costs for planned architectures before building | Free |
| **Billing Conductor / Organizations consolidated billing** | Combined billing and custom pricing views for multi-account setups | Varies |
| **CloudWatch billing metrics (`EstimatedCharges`)** | Simple alarm on estimated charges | Alarm cost minimal |
| **Third-party/open-source** | **Infracost** (Terraform cost in PRs), **OpenCost/Kubecost** (Kubernetes cost), Vantage, CloudHealth, Cloudability, Grafana/QuickSight dashboards | Varies |

Enabling notes: **Cost Explorer** must be turned on by an admin (data may take up to ~24 hours to appear); IAM users need billing permissions (the root user must enable "IAM user/role access to Billing information" in Account settings for non-root access); use **IAM policies** with `ce:*`, `budgets:*`, `cur:*`, `aws-portal`/`billing:*` actions as appropriate (least privilege, Unit V).

---

# 3️⃣ READING A BILL AND COST TYPES ⭐⭐

## 3.1 Where costs show up

```
Billing → Bills: charges by SERVICE and REGION for the billing period, plus tax and credits
Billing → Invoices: PDF invoices ; Payments ; Free Tier dashboard ; Cost allocation tags ; Cost Categories ; Budgets ; Cost Explorer
```

## 3.2 Cost metrics you can choose ⭐⭐⭐ (common viva question)

| Metric | Meaning | When to use |
|---|---|---|
| **Unblended cost** | The cost as charged for the usage, on the date of usage | Default; simple view |
| **Blended cost** | Average rate across member accounts in an Organization (smooths RI/volume pricing across accounts) | Legacy; can confuse |
| **Amortized cost** | Spreads **upfront and recurring RI/Savings Plan fees** across the usage period | Best for **comparing** On-Demand vs committed spend and allocating commitment cost fairly |
| **Net unblended / net amortized** | Include discounts (e.g., enterprise discounts, credits applied) | Reflects actual payable amount |
| **Normalized usage / usage quantity** | Usage in standard units (hours, GB) | Compare usage regardless of price |

## 3.3 Typical line items and usage types (CUR terminology)

| CUR column (examples) | Meaning |
|---|---|
| `line_item_product_code` | Service (AmazonEC2, AmazonS3, AWSLambda...) |
| `line_item_usage_type` | What was used (e.g., `BoxUsage:t3.micro`, `DataTransfer-Out-Bytes`, `NatGateway-Bytes`) |
| `line_item_usage_start_date` | Hour of usage |
| `line_item_resource_id` | Resource ID (if resource IDs are enabled) |
| `line_item_unblended_cost` | Cost for the line |
| `product_instance_type`, `product_region_code` | Dimensions |
| `resource_tags_user_<tagname>` | Your cost allocation tags |
| `pricing_term`, `savings_plan_*`, `reservation_*` | Commitment accounting |
| `line_item_line_item_type` | Usage, Tax, Credit, Refund, SavingsPlanCoveredUsage, RIFee, DiscountedUsage, etc. |

(CUR 2.0/Data Exports uses a similar but not identical column schema. Check the data dictionary for your export.)

---

# 4️⃣ COST EXPLORER IN DEPTH ⭐⭐⭐ (PRACTICAL 11)

## 4.1 Enabling and the first look

```
Billing and Cost Management → Cost Explorer → "Launch Cost Explorer" (first time; data appears within ~24 h)
Default view: "Monthly costs by service" for the last 6 months with a forecast.
```

## 4.2 Controls you must know

| Control | Options | Use |
|---|---|---|
| **Date range** | Last 7 days … last 12 months; custom; **forecast up to 12 months** (needs history) | Trend and planning |
| **Granularity** | **Monthly, Daily, Hourly** (hourly and resource-level are opt-in, limited history, extra cost) | Spike hunting needs daily/hourly |
| **Group by** | Service, Linked account, Region, Usage type, **Usage type group**, Instance type, API operation, Charge type, **Tag**, Cost category, Platform, Purchase option, Database engine... | Slice the spend |
| **Filters** | Service, region, tag, account, usage type, charge type (exclude Credits/Refunds/Support/Tax to see "real" usage), purchase option | Isolate a team/project |
| **Chart types** | Bar, stacked bar, line, table | Reading |
| **Metric** | Unblended / Blended / Amortized / Net / Usage quantity | See Section 3.2 |
| **Saved reports** | Save a configured view, schedule, share | Repeatable reviews |
| **Preconfigured reports** | Monthly costs by service/linked account, EC2 monthly cost & usage, Daily costs, **RI/Savings Plans utilization and coverage**, RI savings | Quick start |
| **Rightsizing recommendations** | EC2 instances with low utilization (terminate or downsize suggestions with estimated savings) | Optimization |
| **Resource-level data** | Per-resource costs (opt-in, last 14 days) | Find the exact expensive resource |

## 4.3 A repeatable analysis recipe (use in the lab) ✅

```
1. Monthly, last 6 months, group by SERVICE → which services dominate and which grew?
2. Zoom into the top service: switch to DAILY, group by USAGE TYPE → find spikes (e.g., NatGateway-Bytes, DataTransfer-Out-Bytes, BoxUsage).
3. Filter out Tax/Support/Credits (Charge type) to see engineering-driven spend.
4. Group by TAG (Environment, Project) or LINKED ACCOUNT → who owns it? Large "No tag" bucket = tagging problem.
5. Group by REGION → unexpected regions can mean forgotten resources or compromised credentials (Unit V).
6. Check RI/Savings Plans utilization and coverage reports; check the rightsizing recommendations page.
7. Use the FORECAST to compare with the budget; save the report for monthly review.
```

## 4.4 Cost Explorer CLI/API ⭐ (each API request costs about $0.01: don't loop wildly)

```bash
# Month-to-date cost by service (daily granularity), as JSON
aws ce get-cost-and-usage --time-period Start=2026-11-01,End=2026-12-01 --granularity DAILY \
    --metrics UnblendedCost --group-by Type=DIMENSION,Key=SERVICE --output json > ce.json

# Monthly total for the last 3 months, excluding credits/refunds
aws ce get-cost-and-usage --time-period Start=2026-09-01,End=2026-12-01 --granularity MONTHLY --metrics UnblendedCost \
    --filter '{"Not":{"Dimensions":{"Key":"RECORD_TYPE","Values":["Credit","Refund"]}}}'

# Cost by tag (Environment) after the tag is activated
aws ce get-cost-and-usage --time-period Start=2026-11-01,End=2026-12-01 --granularity MONTHLY --metrics AmortizedCost \
    --group-by Type=TAG,Key=Environment

# Filter to dev-tagged resources only (file from the bundle)
aws ce get-cost-and-usage --time-period Start=2026-11-01,End=2026-12-01 --granularity DAILY --metrics UnblendedCost --filter file://ce-filter-dev.json

# Forecast to month-end
aws ce get-cost-forecast --time-period Start=2026-11-11,End=2026-12-01 --metric UNBLENDED_COST --granularity MONTHLY

# Savings Plans / RI coverage and utilization
aws ce get-savings-plans-utilization --time-period Start=2026-11-01,End=2026-11-30
aws ce get-savings-plans-coverage    --time-period Start=2026-11-01,End=2026-11-30
aws ce get-reservation-utilization   --time-period Start=2026-11-01,End=2026-11-30

# Rightsizing recommendations
aws ce get-rightsizing-recommendation --service AmazonEC2

# Dimension values (discover SERVICE names, USAGE_TYPE values)
aws ce get-dimension-values --dimension SERVICE --time-period Start=2026-11-01,End=2026-11-30
```

(The `End` date is **exclusive**. Dates must be within the allowed history. Use `--output table`/`jq` to explore.)

## 4.5 TESTED cost report script (`cost_report.py`) 🧪

```python
def summarize(data, days_in_month=30):
    by_service, daily_total = defaultdict(float), defaultdict(float)
    for period in data["ResultsByTime"]:
        day = period["TimePeriod"]["Start"]
        for g in period.get("Groups", []):
            amount = float(g["Metrics"]["UnblendedCost"]["Amount"])
            by_service[g["Keys"][0]] += amount
            daily_total[day] += amount
    total = sum(by_service.values())
    forecast = total / max(len(daily_total), 1) * days_in_month          # naive run-rate forecast
    return total, forecast, sorted(by_service.items(), key=lambda kv: kv[1], reverse=True), daily_total
```

Result on a **synthetic 10-day Cost Explorer response** (tested):

```
Total so far: $43.84 over 10 day(s)  |  naive month-end forecast: $131.53

Service                            Cost (USD)   Share
-----------------------------------------------------
Amazon Elastic Compute Cloud - C        18.67   42.6%
Amazon Relational Database Servi         7.87   18.0%
EC2 - Other                              6.57   15.0%
Tax                                      4.01    9.1%
Amazon Virtual Private Cloud             3.39    7.7%
AmazonCloudWatch                         2.01    4.6%
Amazon Simple Storage Service            1.22    2.8%
AWS Lambda                               0.10    0.2%

Highest-spend day: 2026-11-08 ($5.36)  <- investigate spikes
```

Reading it: EC2 compute is the top driver (42.6%); **"EC2 - Other"** (EBS, NAT, data transfer, IPs) is a classic hidden bucket worth drilling into; **Tax** is not optimizable; **day 8 spike** → group by usage type for that day (NAT/data transfer?). A run-rate forecast ($131.53) beats waiting for the invoice; compare it with your budget.

---

# 5️⃣ AWS BUDGETS IN DEPTH ⭐⭐⭐ (PRACTICAL 11)

> **AWS Budgets** lets you set custom budgets and get alerts when costs or usage **exceed (or are forecast to exceed)** thresholds.

## 5.1 Budget types

| Type | Tracks | Example |
|---|---|---|
| **Cost budget** | Spend in USD | $10/month for the lab account |
| **Usage budget** | Service usage quantity | 750 EC2 hours/month, 100 GB data transfer |
| **Reservation utilization budget** | % of RI used | Alert if RI utilization < 90% |
| **Reservation coverage budget** | % of instance-hours covered by RIs | Coverage target |
| **Savings Plans utilization / coverage budgets** | Same for Savings Plans | Alert if utilization falls |

Scope options: all costs, or **filtered** by service, linked account, region, tag, usage type, etc. Period: monthly/quarterly/yearly/daily; fixed/recurring/**auto-adjusting** budgets (based on past spend).

## 5.2 Alerts: actual vs forecasted ⭐

| Alert type | Fires when | Value |
|---|---|---|
| **ACTUAL** | Real spend crosses the threshold (e.g., 80% of $10) | You are already spending |
| **FORECASTED** | Predicted month-end spend will cross (e.g., 100%) | **Early warning** before it happens |

Notifications go to **email** (up to several addresses), **Amazon SNS** (→ Slack via AWS Chatbot, Lambda, PagerDuty), or **AWS Chatbot** directly. Use multiple thresholds: **50% / 80% / 100% actual + 100% forecasted** (the bundle's example).

## 5.3 Budget actions ⭐ (automatic response)

When a threshold is hit a budget can **automatically**: attach an **IAM policy** (e.g., deny launching new EC2/EBS), apply an **SCP** (Organizations), or **stop specific EC2/RDS instances**. Approval can be automatic or manual. Use cautiously (don't stop production); excellent for **sandbox/training accounts** (guardrail against runaway spend; ties to Unit V Part 3 IAM and Part 5 governance here).

## 5.4 Creating a budget with the CLI (tested JSON)

`budget.json` (a $10 monthly cost budget) and `notifications.json` (3 alerts) from the bundle:

```json
{ "BudgetName": "monthly-lab-budget",
  "BudgetLimit": { "Amount": "10", "Unit": "USD" },
  "TimeUnit": "MONTHLY", "BudgetType": "COST",
  "CostTypes": { "IncludeTax": true, "IncludeSubscription": true, "UseBlended": false, "IncludeRefund": false, "IncludeCredit": false,
                 "IncludeUpfront": true, "IncludeRecurring": true, "IncludeOtherSubscription": true, "IncludeSupport": true,
                 "IncludeDiscount": true, "UseAmortized": false } }
```

```json
[ { "Notification": { "NotificationType": "ACTUAL",     "ComparisonOperator": "GREATER_THAN", "Threshold": 50,  "ThresholdType": "PERCENTAGE" },
    "Subscribers": [ { "SubscriptionType": "EMAIL", "Address": "you@example.com" } ] },
  { "Notification": { "NotificationType": "ACTUAL",     "ComparisonOperator": "GREATER_THAN", "Threshold": 80,  "ThresholdType": "PERCENTAGE" },
    "Subscribers": [ { "SubscriptionType": "EMAIL", "Address": "you@example.com" } ] },
  { "Notification": { "NotificationType": "FORECASTED", "ComparisonOperator": "GREATER_THAN", "Threshold": 100, "ThresholdType": "PERCENTAGE" },
    "Subscribers": [ { "SubscriptionType": "EMAIL", "Address": "you@example.com" } ] } ]
```

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
aws budgets create-budget --account-id $ACCOUNT_ID --budget file://budget.json --notifications-with-subscribers file://notifications.json
aws budgets describe-budgets --account-id $ACCOUNT_ID --query "Budgets[].[BudgetName,BudgetLimit.Amount,CalculatedSpend.ActualSpend.Amount]" --output table
aws budgets describe-notifications-for-budget --account-id $ACCOUNT_ID --budget-name monthly-lab-budget
aws budgets delete-budget --account-id $ACCOUNT_ID --budget-name monthly-lab-budget      # cleanup
```

Console path: **Billing and Cost Management → Budgets → Create budget → Use a template (Zero spend budget / Monthly cost budget) or Customize** → set amount, scope, thresholds, recipients → Create. The **"Zero spend budget"** template alerts as soon as you exceed the free tier/free usage: perfect for beginners.

Terraform equivalent (Unit II): `aws_budgets_budget` with `notification` blocks.

## 5.5 Budget design tips ✅

```
• One budget for the whole account (safety net) + budgets per team/environment/project (tag filters) + usage budgets for risky services (NAT GB, data transfer, Lambda requests)
• Always add a FORECASTED alert; send alerts to a shared mailbox/SNS topic read by humans (not one person's inbox)
• Budgets can lag (billing data refreshes several times a day), so also use anomaly detection and billing alarms
• Review and tune thresholds quarterly; automate creation with IaC for every new account
```

---

# 6️⃣ CLOUDWATCH BILLING ALARM (SIMPLE SAFETY NET) 🚨

```
Prerequisite: Billing preferences → enable "Receive CloudWatch billing alerts" (root/billing admin) ; metrics live ONLY in us-east-1 ; namespace AWS/Billing ; metric EstimatedCharges ; dimension Currency=USD ; updated roughly every few hours
```

```bash
aws sns create-topic --name billing-alerts --region us-east-1
aws sns subscribe --topic-arn arn:aws:sns:us-east-1:ACCOUNT_ID:billing-alerts --protocol email --notification-endpoint you@example.com --region us-east-1   # then CONFIRM the e-mail
aws cloudwatch put-metric-alarm --region us-east-1 --alarm-name estimated-charges-over-10-usd \
   --namespace AWS/Billing --metric-name EstimatedCharges --dimensions Name=Currency,Value=USD \
   --statistic Maximum --period 21600 --evaluation-periods 1 --threshold 10 --comparison-operator GreaterThanThreshold \
   --alarm-actions arn:aws:sns:us-east-1:ACCOUNT_ID:billing-alerts
```

Budgets are generally preferred (forecasts, filters, actions); the CloudWatch billing alarm is a simple extra layer that fits existing alarm/dashboards (Unit IV).

---

# 7️⃣ COST ANOMALY DETECTION ⭐⭐

> **AWS Cost Anomaly Detection** uses machine learning to learn your normal spend pattern and alerts on **unexpected increases**, including a **root-cause analysis** (which service/account/region/usage type drove it).

| Component | Meaning |
|---|---|
| **Monitor** | What to watch: AWS services (all), linked accounts, cost allocation tags, or cost categories |
| **Alert subscription** | Who is notified, how (email/SNS), frequency (individual alerts, daily/weekly summaries) and **threshold** (absolute $ impact and/or % above expected) |
| **Anomaly** | A detected unusual spend event with impact (total $ above expected) and root causes |

```bash
aws ce create-anomaly-monitor --anomaly-monitor file://anomaly-monitor.json
# → returns MonitorArn ; then subscribe (threshold: alert when impact > $20)
aws ce create-anomaly-subscription --anomaly-subscription '{
  "SubscriptionName": "daily-anomalies", "Frequency": "DAILY",
  "MonitorArnList": ["arn:aws:ce::ACCOUNT_ID:anomalymonitor/MONITOR_ID"],
  "Subscribers": [ { "Type": "EMAIL", "Address": "you@example.com" } ],
  "ThresholdExpression": { "Dimensions": { "Key": "ANOMALY_TOTAL_IMPACT_ABSOLUTE", "MatchOptions": ["GREATER_THAN_OR_EQUAL"], "Values": ["20"] } } }'
aws ce get-anomalies --date-interval StartDate=2026-11-01,EndDate=2026-11-30
```

(`anomaly-monitor.json` is in the bundle: `{"MonitorName":"AllServicesMonitor","MonitorType":"DIMENSIONAL","MonitorDimension":"SERVICE"}`.)

**Typical anomaly causes:** a runaway loop (Lambda ↔ S3 recursion), a crypto-mining intrusion after leaked keys (Unit V), a mis-sized autoscaling policy, a data-transfer surge (viral download), a forgotten GPU cluster, or a new region used unexpectedly. **Respond:** identify the resource (Cost Explorer + CloudTrail), contain (stop/delete/block), rotate credentials if compromise is suspected, fix root cause, add a budget/guardrail.

---

# 8️⃣ TAGGING: ENFORCEMENT AND ACTIVATION ⭐⭐⭐

## 8.1 Tag strategy (recap from Part 3, now operational)

```
REQUIRED: Owner · Project · Environment (dev/test/prod) · CostCenter       OPTIONAL: Schedule · TTL · DataClass · Application · ManagedBy
RULES: consistent keys (case-sensitive!) · limited values (use allowed lists) · applied by IaC defaults · enforced by policy · audited regularly
```

## 8.2 Activating cost allocation tags

```
Billing → Cost allocation tags → select user-defined tags → Activate   (takes up to ~24 h; applies to usage AFTER activation; AWS-generated tags like aws:createdBy are separate)
CLI:  aws ce update-cost-allocation-tags-status --cost-allocation-tags-status TagKey=Environment,Status=Active TagKey=Project,Status=Active
```

## 8.3 Enforce tagging (Unit II + Unit V link)

| Mechanism | How |
|---|---|
| **IaC defaults** | Terraform `provider "aws" { default_tags { tags = { Owner = "...", Environment = "dev" } } }`; CloudFormation stack-level tags; CDK `Tags.of(app).add(...)` |
| **Organizations Tag Policies** | Standardize tag keys/values (compliance reporting) |
| **SCP / IAM conditions** | Deny creation without required tags: `aws:RequestTag/Environment` with `Null` condition |
| **AWS Config rule `required-tags`** | Detect non-compliant resources (Part 5) |
| **Auto-tagging** | EventBridge + Lambda to tag on creation (copy tags from the creator/stack) |
| **Tag Editor / Resource Groups** | Find and fix untagged resources |

Example IAM/SCP-style condition (deny EC2 launch without an Environment tag):

```json
{ "Version": "2012-10-17",
  "Statement": [ { "Sid": "RequireEnvironmentTag", "Effect": "Deny", "Action": "ec2:RunInstances", "Resource": "arn:aws:ec2:*:*:instance/*",
                   "Condition": { "Null": { "aws:RequestTag/Environment": "true" } } } ] }
```

## 8.4 Cost Categories

Group costs with rules independent of tags (e.g., accounts + tags + services → "Platform", "Data", "Shared"), then use them in Cost Explorer, Budgets, and CUR. Great for **showback** and for allocating **shared costs**.

---

# 9️⃣ COST AND USAGE REPORT + ATHENA ⭐⭐

## 9.1 Setup

```
Billing → Data Exports (CUR 2.0) or Cost and Usage Reports (legacy CUR) → Create export → hourly or daily granularity, include resource IDs, format Parquet (recommended),
S3 bucket (encrypt, restrict, enable lifecycle) → Athena integration (CloudFormation template/crawler) → query with SQL ; QuickSight/Grafana/Power BI on top
```

## 9.2 Example Athena queries (legacy CUR column names; adapt to your export's schema)

```sql
-- 1) Top 10 services this month
SELECT line_item_product_code AS service, ROUND(SUM(line_item_unblended_cost), 2) AS cost
FROM cur_database.cur_table
WHERE year = '2026' AND month = '11' AND line_item_line_item_type = 'Usage'
GROUP BY 1 ORDER BY cost DESC LIMIT 10;

-- 2) Daily cost trend to spot spikes
SELECT date(line_item_usage_start_date) AS day, ROUND(SUM(line_item_unblended_cost), 2) AS cost
FROM cur_database.cur_table WHERE year = '2026' AND month = '11'
GROUP BY 1 ORDER BY 1;

-- 3) Cost by Environment tag (shows untagged spend as empty)
SELECT COALESCE(NULLIF(resource_tags_user_environment, ''), '(untagged)') AS environment, ROUND(SUM(line_item_unblended_cost), 2) AS cost
FROM cur_database.cur_table WHERE year = '2026' AND month = '11' GROUP BY 1 ORDER BY cost DESC;

-- 4) NAT Gateway and data-transfer cost (hidden-cost hunters)
SELECT line_item_usage_type, ROUND(SUM(line_item_unblended_cost), 2) AS cost, ROUND(SUM(line_item_usage_amount), 1) AS usage_amount
FROM cur_database.cur_table
WHERE year = '2026' AND month = '11' AND (line_item_usage_type LIKE '%NatGateway%' OR line_item_usage_type LIKE '%DataTransfer%')
GROUP BY 1 ORDER BY cost DESC;

-- 5) Most expensive individual resources (needs resource IDs in the report)
SELECT line_item_resource_id, line_item_product_code, ROUND(SUM(line_item_unblended_cost), 2) AS cost
FROM cur_database.cur_table WHERE year = '2026' AND month = '11' AND line_item_resource_id <> ''
GROUP BY 1, 2 ORDER BY cost DESC LIMIT 20;

-- 6) EC2 spend by instance type and purchase option (On-Demand vs Savings Plan/Spot signals)
SELECT product_instance_type, line_item_line_item_type, ROUND(SUM(line_item_unblended_cost), 2) AS cost, ROUND(SUM(line_item_usage_amount), 0) AS hours
FROM cur_database.cur_table WHERE year = '2026' AND month = '11' AND line_item_product_code = 'AmazonEC2' AND line_item_usage_type LIKE '%BoxUsage%'
GROUP BY 1, 2 ORDER BY cost DESC;
```

Partition filters (`year`, `month`) keep Athena scans (and cost) small. CUR can also feed **Kubernetes cost allocation** (split cluster cost by namespace using OpenCost/Kubecost or the EKS split cost allocation).

---

# 🔟 DASHBOARDS AND ALERTING FOR COST (UNIT IV LINK) 📈

| Option | Notes |
|---|---|
| **Cost Explorer saved reports** | Fast, no setup |
| **QuickSight** on CUR/Athena | Rich BI dashboards, **Cost Intelligence Dashboard / CUDOS / KPI dashboards** from the AWS Well-Architected Labs (open-source CloudFormation) |
| **Grafana** | **CloudWatch data source** for billing metrics (`AWS/Billing EstimatedCharges`), **Athena data source** for CUR SQL, **Prometheus** with `yet-another-cloudwatch-exporter`/cost exporters for unified dashboards; alert with Alertmanager (Unit IV) |
| **OpenCost / Kubecost** | Kubernetes cost per namespace/deployment/label with Prometheus metrics; integrates with Grafana |
| **Slack/Teams bots** | SNS → AWS Chatbot for budget/anomaly alerts; daily cost digest Lambda (script idea below) |
| **Infracost** | Pre-deployment cost estimate in pull requests |

Grafana panel ideas: month-to-date spend (stat), forecast vs budget (gauge), cost by service (bar), daily cost trend with anomaly annotations (time series), top untagged resources (table), unit cost per order (time series), Savings Plan utilization/coverage (stat/gauge).

## 10.1 Daily cost digest idea (Lambda + EventBridge Scheduler + SNS/Slack)

```
EventBridge Scheduler (08:00 daily) → Lambda calls ce:GetCostAndUsage (yesterday, group by SERVICE) → formats top 5 + total + month-to-date vs budget → publishes to SNS/Slack
Keep API calls minimal (each Cost Explorer API request ≈ $0.01) ; give the function ce:GetCostAndUsage permission only
```

---

# 1️⃣1️⃣ COST IN CI/CD: INFRACOST ⭐ (UNIT II/III LINK)

```bash
# estimate the monthly cost of a Terraform change BEFORE applying
infracost breakdown --path . --format table
infracost diff --path . --compare-to infracost-base.json         # "this pull request adds $184/month"
```

Pull-request comment example: *"Monthly cost will increase by **$184** (+12%): `aws_nat_gateway.main` +$33, `aws_instance.worker` ×3 +$150."* Add **policy checks** (fail if the increase exceeds a threshold or if untagged resources are created). Result: engineers see cost **at design/review time** (shift-left FinOps).

---

# 1️⃣2️⃣ MULTI-ACCOUNT COST MANAGEMENT ⭐

| Concept | Detail |
|---|---|
| **AWS Organizations + consolidated billing** | One payer (management) account pays for all member accounts; **combined usage** unlocks volume discounts (tiered pricing), and **RIs/Savings Plans are shared** across accounts (can be turned off per account) |
| **Account-per-environment/team** | Natural cost boundary + security boundary (Part 5) |
| **Linked-account views** | Cost Explorer "group by linked account"; per-account budgets |
| **Delegated administrator** for Cost Management features | Central FinOps team visibility without using the management account |
| **Billing Conductor** | Create custom billing groups/pricing for chargeback/resellers |
| **Control Tower / landing zone** | Pre-wired accounts, budgets, guardrails (Part 5) |
| **Sandbox accounts with strict budgets + actions** | Safe experimentation; automatic cleanup (aws-nuke/Cloud Custodian/CloudFormation StackSets) |

---

# 1️⃣3️⃣ GOVERNANCE CADENCE: THE REVIEW RHYTHM 📅

| Frequency | Activity | Owner |
|---|---|---|
| **Daily** | Check anomaly alerts; look at spend-vs-budget dashboard | FinOps/Cloud team |
| **Weekly** | Review top movers, untagged spend, new resources; apply quick wins (waste, schedules) | Engineering leads + FinOps |
| **Monthly** | Cost review with finance: forecast vs budget, unit costs, savings realized, commitment utilization/coverage | Finance + engineering + product |
| **Quarterly** | Commitment planning (Savings Plans/RIs), architecture reviews, budget re-baselining, tag policy audits | FinOps + architects |
| **Per project** | Pricing Calculator estimate at design; budget created at launch; decommission plan | Project team |

KPIs: **forecast accuracy**, **tag coverage %**, **commitment utilization/coverage**, **waste %**, **unit cost**, **time to remediate anomalies**, **savings realized vs target**.

---

# 1️⃣4️⃣ AZURE AND GCP EQUIVALENTS ☁️

| Capability | AWS | Azure | Google Cloud |
|---|---|---|---|
| Cost analysis | Cost Explorer | **Cost Management → Cost analysis** | **Cloud Billing reports / Cost breakdown** |
| Budgets and alerts | AWS Budgets (+actions) | **Budgets** (+ action groups/automation) | **Budgets & alerts** (+ Pub/Sub programmatic actions) |
| Anomalies | Cost Anomaly Detection | **Anomaly alerts** (Cost Management) | **Anomaly detection** in billing |
| Detailed export | CUR / Data Exports | **Cost exports** to Storage | **Billing export to BigQuery** |
| Recommendations | Compute Optimizer, Trusted Advisor, Cost Optimization Hub | **Azure Advisor** | **Recommender / FinOps Hub** |
| Tags | Cost allocation tags | **Tags + Cost Management tag inheritance** | **Labels** |
| Multi-account grouping | Organizations, OUs | Management groups, subscriptions, enrollments | Organization, folders, projects, billing accounts |
| Calculator | AWS Pricing Calculator | Azure Pricing Calculator | Google Cloud Pricing Calculator |

---

# 1️⃣5️⃣ COST-MONITORING SETUP CHECKLIST ✅ (DAY 1 OF A NEW ACCOUNT)

```
☐ Root/admin MFA (Unit V) and enable IAM access to Billing for the finance/FinOps role
☐ Cost Explorer enabled ; saved reports (by service, by account, by tag, daily)
☐ Zero-spend or small monthly Budget with 50/80/100% actual + forecasted alerts to a shared mailbox/SNS
☐ Cost Anomaly Detection monitor + subscription (e.g., ≥ $20 impact)
☐ (Optional) CloudWatch billing alarm in us-east-1
☐ Cost allocation tags activated (Owner, Project, Environment, CostCenter) + tag policy/IaC defaults
☐ Data Exports/CUR to S3 (Parquet) + Athena (or QuickSight/Grafana dashboard)
☐ Compute Optimizer + Cost Optimization Hub opted in ; Trusted Advisor checks reviewed
☐ Free Tier usage dashboard checked ; sandbox accounts with budget actions
☐ Pricing Calculator estimate and Infracost in CI for new architectures
☐ Monthly cost review scheduled ; owner for every recommendation
```

---

# 1️⃣6️⃣ COMMON MISTAKES 🚨

| Mistake | Impact | Fix |
|---|---|---|
| Only looking at the invoice at month-end | Surprises, no time to act | Daily views, budgets, anomaly alerts |
| Budgets with only ACTUAL alerts | You learn after overspending | Add FORECASTED alerts |
| Alerts to one person's inbox | Missed alerts | Shared mailbox/SNS/chat channel |
| Forgetting to activate cost allocation tags | Tags missing in reports | Activate in Billing; wait ~24 h |
| Inconsistent tag keys (`env`, `Env`, `environment`) | Split/missing allocation | Tag policies, IaC defaults |
| Analyzing with blended cost when using commitments | Misleading comparisons | Use amortized/net amortized |
| Ignoring "EC2 - Other", data transfer and NAT in analysis | Hidden drivers remain | Group by usage type |
| No billing access for FinOps/finance roles | No visibility | IAM billing permissions (least privilege) |
| Thinking free tier means free forever | Unexpected charges | Free Tier dashboard + zero-spend budget |
| Hammering Cost Explorer API in loops | API charges | Cache results; use CUR/Athena for large analysis |
| Leaving sandbox accounts without guardrails | Runaway spend | Budget actions, SCPs, auto-cleanup |
| Treating cost as finance's problem only | No engineering ownership | FinOps culture, showback to teams |

---

# 1️⃣7️⃣ EXAM ANSWER TEMPLATE ✍️

**Q. How do you monitor and control cloud costs? Explain Cost Explorer, Budgets and cost allocation tags.**

```
1. Intro: cost visibility = observability for spend ; loop: measure → visualize → alert → act → review ; FinOps Inform/Optimize/Operate.
2. Toolset table: Cost Explorer, Budgets, Anomaly Detection, CUR/Data Exports + Athena, Cost Categories, tags, Compute Optimizer, Trusted Advisor, Pricing Calculator.
3. Cost Explorer: views, granularity, group-by/filter (service, usage type, tag, account), forecast, RI/SP utilization & coverage, rightsizing ; analysis recipe.
4. Budgets: types (cost/usage/RI/SP), thresholds (actual vs forecasted), notifications (email/SNS), budget actions ; CLI snippet.
5. Anomaly Detection and billing alarms (CloudWatch EstimatedCharges in us-east-1).
6. Tagging: required tags, activation, enforcement (IaC defaults, tag policies, SCP/Config), cost categories, showback/chargeback.
7. CUR + Athena example query ; dashboards (QuickSight/Grafana) ; Infracost in CI.
8. Governance cadence + KPIs ; conclusion.
```

---

# 1️⃣8️⃣ VIVA QUESTIONS (PART 4) 🎯

**Q1. Which AWS tools monitor cost?** Cost Explorer, Budgets, Cost Anomaly Detection, Cost and Usage Report/Data Exports, Cost Categories/tags, Compute Optimizer, Trusted Advisor and the billing/Free Tier dashboards.

**Q2. What does Cost Explorer do?** Visualizes and analyzes historical cost and usage by service, account, region, usage type or tag, with forecasts and RI/Savings Plans reports.

**Q3. Blended vs unblended vs amortized cost?** Unblended is the actual charge on the usage date; blended averages rates across member accounts; amortized spreads upfront/recurring commitment fees across the usage period.

**Q4. What is AWS Budgets and what alert types exist?** A service for cost/usage/coverage/utilization budgets with alerts on actual or forecasted values via email/SNS, plus optional budget actions.

**Q5. Why use forecasted alerts?** They warn before the threshold is actually crossed, allowing corrective action during the month.

**Q6. What are budget actions?** Automatic responses (apply an IAM policy/SCP or stop EC2/RDS instances) when a budget threshold is exceeded.

**Q7. How does Cost Anomaly Detection work?** ML learns normal spend patterns per monitor and alerts on unexpected increases with root-cause details to subscribers.

**Q8. Why activate cost allocation tags?** Tags only appear in Cost Explorer and CUR after activation, and only for subsequent usage, enabling per-team/project cost views.

**Q9. What is the CUR and how is it used?** The most granular billing dataset delivered to S3; queried with Athena or visualized in QuickSight/Grafana for detailed analysis.

**Q10. Where do CloudWatch billing metrics live?** In `AWS/Billing` (`EstimatedCharges`) in the us-east-1 region, after enabling billing alerts.

**Q11. How would you find a sudden cost spike?** Cost Explorer daily view grouped by service then usage type/account/region/tag, check CloudTrail for the creating identity, then contain and fix the root cause.

**Q12. What are showback and chargeback?** Reporting costs to teams versus billing them internally, both based on good tagging/allocation.

**Q13. What is consolidated billing?** Organizations combine usage of member accounts into one bill, enabling shared volume discounts and shared RI/Savings Plans.

**Q14. How can cost be monitored in CI/CD?** Infracost estimates Terraform cost changes in pull requests with threshold policies.

**Q15. Name KPIs of cost governance.** Forecast accuracy, tag coverage, commitment utilization/coverage, waste percentage, unit cost, anomaly remediation time and realized savings.

---

# 🧠 PART 4 MASTER SHEET

```
COST MONITORING = measure → visualize → alert → act → review ; answers: what/who/how/where/on budget/savings
AWS TOOLS: Billing console + Free Tier dashboard · Cost Explorer (12-mo history, 12-mo forecast, daily/hourly, group-by service/account/region/usage type/tag, RI/SP reports, rightsizing, API ≈ $0.01/req)
           Budgets (cost/usage/RI-SP utilization+coverage ; ACTUAL vs FORECASTED ; email/SNS/Chatbot ; ACTIONS) · Cost Anomaly Detection (ML, root cause, free) · CUR/Data Exports → S3 → Athena/QuickSight
           Cost Categories · cost allocation tags (activate!) · Compute Optimizer · Trusted Advisor · Cost Optimization Hub · Pricing Calculator · CloudWatch EstimatedCharges (us-east-1)
COST TYPES: unblended (actual) · blended (averaged) · amortized (spread commitments) · net (after discounts) · usage quantity
ANALYSIS RECIPE: monthly by service → daily by usage type for spikes → exclude tax/credits → by tag/account → by region → RI/SP + rightsizing → forecast vs budget
BUDGET CLI: aws budgets create-budget --account-id ID --budget file://budget.json --notifications-with-subscribers file://notifications.json ; thresholds 50/80/100 actual + forecasted
ANOMALY: aws ce create-anomaly-monitor + create-anomaly-subscription (threshold impact) ; causes: runaway loops, compromised keys, autoscaling, data transfer, forgotten GPUs
TAGGING: Owner/Project/Environment/CostCenter · activate · enforce (IaC default_tags, tag policies, SCP RequestTag, Config required-tags, auto-tag) · cost categories for shared costs
CUR+ATHENA: top services · daily trend · cost by tag · NAT/DataTransfer usage types · top resources · EC2 by instance type/purchase option
DASHBOARDS: QuickSight CID/CUDOS · Grafana (CloudWatch + Athena + Prometheus) · OpenCost/Kubecost · Infracost in PRs · Chatbot/Slack
MULTI-ACCOUNT: Organizations consolidated billing · shared RI/SP · account per env/team · delegated admin · sandbox budget actions
CADENCE: daily anomalies · weekly movers/untagged · monthly finance review · quarterly commitments ; KPIs: forecast accuracy, tag coverage, utilization/coverage, waste %, unit cost
TESTED: cost_report.py on synthetic Cost Explorer JSON ($43.84 total, 42.6% EC2, forecast $131.53, spike day 8) ; budget/notification/anomaly JSON validated
```

---

## 🫡 PART 4 STATUS

You can explain and configure the cost-monitoring stack: Cost Explorer analysis, Budgets with actual/forecast alerts and actions, billing alarms, anomaly detection, tagging and allocation, CUR + Athena, dashboards, Infracost, multi-account billing and the governance cadence (with tested JSON and report script).

**STOP here.** Next up:

> **PART 5 — Governance and Compliance Auditing (multi-account strategy, guardrails, Config, audit evidence, frameworks) 📜**
