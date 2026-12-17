# 🧪 UNIT VI — PART 7: PRACTICAL LAB GUIDE (PRACTICAL 10: LAMBDA + API GATEWAY + CLOUDWATCH, PRACTICAL 11: COST EXPLORER + BUDGETS + OPTIMIZATION)

> **Covered in this document:** lab rules, costs and what was **tested** → **PRACTICAL 10 (serverless)**: Step 1 create and test a Lambda function in the console → Step 2 the same with the CLI → Step 3 expose it with **API Gateway (HTTP API)** → Step 4 deploy the **Tasks API with SAM** (DynamoDB backend) and test it locally with unit tests → Step 5 **monitor with CloudWatch** (logs, REPORT line, Logs Insights, metrics, cold starts, alarms) → Step 6 **analyze execution metrics: the memory/duration/cost experiment** → Step 7 optional extras (S3 trigger, SQS + DLQ, versions/aliases canary, X-Ray, arm64) → Step 8 cost of the lab and cleanup → troubleshooting → evidence checklist → **PRACTICAL 11 (cost optimization)**: Step 1 enable and explore **Cost Explorer** → Step 2 extract and analyze cost data with the tested reporter → Step 3 **cost allocation tags** → Step 4 **AWS Budgets** with alerts (console + CLI) → Step 5 billing alarm and **anomaly detection** → Step 6 **identify underutilized resources** (Compute Optimizer, CloudWatch, tested idle-EC2 and waste finders, log retention, idle load balancers) → Step 7 **implement optimizations** (scheduler, S3 lifecycle, cleanup) → Step 8 **recommendation report with savings math** → cleanup → troubleshooting → evidence → report templates → practical viva → quick checklists.

---

Absolutely mate. 😤🔥 This is the final lab manual of INT378. Your syllabus lines:

> **P10:** *Develop and deploy a serverless application using AWS Lambda, integrate it with API Gateway (optional), test function execution, monitor logs using CloudWatch, and analyze execution metrics.*
>
> **P11:** *Analyze AWS Cost Explorer and billing reports, implement cloud cost optimization strategies, configure AWS Budgets with alerts, identify underutilized resources, and recommend cost-saving measures based on usage analysis.*

---

# 0️⃣ RULES, COSTS AND WHAT WAS TESTED

```
• Use a learning/sandbox AWS account. Lambda has an always-free monthly allowance (1M requests + 400,000 GB-seconds); this lab uses a tiny fraction.
• API Gateway HTTP APIs, DynamoDB on-demand and CloudWatch Logs cost cents at lab scale, but CLEAN UP at the end (Section A.12).
• Check the Billing → Free Tier page: accounts created from July 2025 use the credit-based free/paid plan model (Part 3); older accounts have the previous 12-month model.
• Create the Budget FIRST (Practical 11, Step 4) if you are worried about charges: do Practical 11's budget step before Practical 10.
• Never commit AWS keys; use roles/SSO profiles (Unit V). Replace ACCOUNT_ID and email placeholders.
```

**Tested before delivery ✅:** all Lambda handlers (hello, DynamoDB tasks API, S3 + SQS handlers, EC2 scheduler, CPU function) with a local AWS mock (`moto`); the SAM template (`cfn-lint`); the Lambda cost calculator; the cost-report script; budget/notification/anomaly JSON (valid); the waste finder and **idle-EC2 finder**; the compliance auditor; the Config/network templates; the 12-factor app and resilience demos.
**Not tested here ⚠️:** commands against a real AWS account (console steps, `sam deploy`, API Gateway creation, Cost Explorer, Budgets, Compute Optimizer, CloudWatch alarms) because no AWS account was available. Follow the steps and use the troubleshooting tables if something differs.

**Lab bundle `U6_lab_files.zip`:** `lambda/` (handlers, `template.yaml`, `events/`, `tune_memory.sh`), `finops/` (waste/idle finders, calculators), `cost/` (budget JSON, `cost_report.py`, sample data), `governance/` (auditor, Config/network templates, SCP/tag policy), `twelve_factor/` (12-factor app, resilience demo).

---

# 🅰️ PRACTICAL 10: SERVERLESS APPLICATION WITH LAMBDA, API GATEWAY AND CLOUDWATCH

## A.1 What you will build

```
 Client ──HTTPS──▶ API Gateway (HTTP API) ──▶ Lambda "hello-api"      (Steps 1-3)
 Client ──HTTPS──▶ API Gateway (HTTP API) ──▶ Lambda "tasks-api" ──▶ DynamoDB table  (Step 4, SAM)
                                   │                  │
                          access/metrics         CloudWatch Logs (/aws/lambda/<fn>) · metrics (AWS/Lambda) · alarms · Logs Insights   (Steps 5-6)
```

## A.2 Step 1: create and test a function in the console ⭐

```
Console → Lambda → Create function → "Author from scratch"
   Function name: hello-api      Runtime: Python 3.12 (or the newest Python runtime offered)      Architecture: arm64
   Permissions: "Create a new role with basic Lambda permissions" (→ AWSLambdaBasicExecutionRole: logs only)
→ Create function
→ Code tab: replace lambda_function.py with the code below; Handler setting must be  lambda_function.lambda_handler   → Deploy
```

```python
import json
import os
import time

START = time.time()                      # runs once per execution environment (INIT)


def lambda_handler(event, context):
    method = event.get("requestContext", {}).get("http", {}).get("method", "GET")
    path = event.get("rawPath", "/")
    name = (event.get("queryStringParameters") or {}).get("name", "world")
    print(json.dumps({"event": "request", "method": method, "path": path, "request_id": context.aws_request_id}))
    body = {"message": f"Hello, {name}!", "stage": os.environ.get("STAGE", "dev"), "function": context.function_name,
            "memory_mb": context.memory_limit_in_mb, "env_age_seconds": round(time.time() - START, 3),
            "remaining_ms": context.get_remaining_time_in_millis()}
    return {"statusCode": 200, "headers": {"Content-Type": "application/json"}, "body": json.dumps(body)}
```

**Test tab → Create new test event** `get-hello` using this JSON (also in `events/get-hello.json`):

```json
{ "version": "2.0", "routeKey": "GET /hello", "rawPath": "/hello", "rawQueryString": "name=India",
  "queryStringParameters": { "name": "India" },
  "requestContext": { "http": { "method": "GET", "path": "/hello" } }, "isBase64Encoded": false }
```

Click **Test** twice and compare:

| Observation | Where | Expected |
|---|---|---|
| Response `statusCode 200` and JSON body | Execution results | `"message": "Hello, India!"` |
| **Duration / Billed duration / Memory size / Max memory used** | Execution results → Log output (REPORT line) | A few ms; memory 128 MB |
| **Init Duration** | 1st run only (cold start) | e.g., 100-400 ms; absent on the 2nd (warm) run |
| `env_age_seconds` | Response body | ~0 on first call, **larger on the second** (environment reused) |

Also set an **environment variable** `STAGE=lab` (Configuration → Environment variables) and re-test to see 12-factor III in action. Try changing **memory** to 256 MB and the **timeout** to 5 s (Configuration → General configuration).

📸 Screenshots: function code, test result (both runs), REPORT lines, configuration page.

## A.3 Step 2: the same with the AWS CLI (optional but great practice)

```bash
cd lambda/                                  # from U6_lab_files.zip
cat > trust.json <<'EOF'
{ "Version": "2012-10-17", "Statement": [ { "Effect": "Allow", "Principal": { "Service": "lambda.amazonaws.com" }, "Action": "sts:AssumeRole" } ] }
EOF
aws iam create-role --role-name lambda-basic-lab --assume-role-policy-document file://trust.json
aws iam attach-role-policy --role-name lambda-basic-lab --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
sleep 10                                    # let the role propagate
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
zip hello.zip hello_handler.py
aws lambda create-function --function-name hello-cli --runtime python3.12 --architectures arm64 --handler hello_handler.lambda_handler \
     --zip-file fileb://hello.zip --role arn:aws:iam::$ACCOUNT_ID:role/lambda-basic-lab --timeout 10 --memory-size 128
aws lambda invoke --function-name hello-cli --payload file://events/get-hello.json --cli-binary-format raw-in-base64-out out.json && cat out.json
aws lambda invoke --function-name hello-cli --payload file://events/get-hello.json --cli-binary-format raw-in-base64-out --log-type Tail \
     --query LogResult --output text out.json | base64 -d          # prints START/END/REPORT lines
aws logs tail /aws/lambda/hello-cli --since 10m
```

## A.4 Step 3: expose the function with API Gateway (HTTP API) ⭐ (optional in syllabus)

**Console way:** Lambda function page → **Add trigger → API Gateway → Create a new API → HTTP API** → Security: **Open** (lab only) → Add. Copy the **API endpoint** from the trigger details, then open `<endpoint>/hello-api?name=India` in a browser or run curl.

**CLI way (quick create):**

```bash
REGION=ap-south-1
FN_ARN=$(aws lambda get-function --function-name hello-cli --query Configuration.FunctionArn --output text)
API_ID=$(aws apigatewayv2 create-api --name hello-http --protocol-type HTTP --target $FN_ARN --query ApiId --output text)    # quick create: integration + $default route + auto-deployed $default stage
aws lambda add-permission --function-name hello-cli --statement-id apigw-invoke --action lambda:InvokeFunction \
     --principal apigateway.amazonaws.com --source-arn "arn:aws:execute-api:$REGION:$ACCOUNT_ID:$API_ID/*/*"          # resource-based policy: who may invoke
ENDPOINT=$(aws apigatewayv2 get-api --api-id $API_ID --query ApiEndpoint --output text)
curl -s "$ENDPOINT/hello?name=India" | python3 -m json.tool
```

Explain in the report: **proxy integration** passes the HTTP request as the **event** (payload v2.0) and returns the Lambda response as the HTTP response; the **resource-based policy** lets API Gateway call the function while the **execution role** governs what the function can do (Part 2 §7). The "Open" route has **no authentication**: for real APIs add a JWT/IAM authorizer, throttling and WAF (Part 2 §8, Unit V).

📸 Screenshots: API Gateway routes/integration, curl output, access in browser.

## A.5 Step 4: deploy the Tasks API with SAM (DynamoDB + HTTP API) ⭐⭐

### 4a) Run the unit tests locally first (no AWS needed)

```bash
cd lambda/
pip install boto3 moto cryptography
python3 test_lambdas.py
# → hello -> {...}  |  tasks -> 400 on bad input, 201 created, list=1, get=200, missing=404  |  s3 + sqs partial-failure test  |  ALL LAMBDA TESTS PASSED
```

### 4b) Deploy

The bundle's `template.yaml` (validated with `cfn-lint`) defines **an HTTP API, two functions, a DynamoDB table, a 14-day log retention group and an error alarm**:

```bash
pip install aws-sam-cli                 # or follow AWS docs; requires Docker only for 'sam local'
sam build
sam deploy --guided                     # stack name: tasks-api ; region: ap-south-1 ; accept defaults ; allow IAM role creation ; save config
# Outputs → ApiUrl
API=https://xxxx.execute-api.ap-south-1.amazonaws.com
```

### 4c) Test the API

```bash
curl -s -X POST $API/tasks -H "Content-Type: application/json" -d '{"title":"Finish Practical 10"}' | python3 -m json.tool      # 201 + id
curl -s -X POST $API/tasks -H "Content-Type: application/json" -d '{"title":""}'                                              # 400 validation error
curl -s $API/tasks | python3 -m json.tool                                                                                      # list
curl -s $API/tasks/<id-from-first-call>                                                                                        # get one
curl -s $API/unknown                                                                                                           # 404 (HTTP API default) 
aws dynamodb scan --table-name <TasksTable-name-from-stack> --max-items 5                                                      # see the stored items
sam local invoke TasksFunction -e events/post-task.json                                                                        # optional: run locally (Docker)
```

Explain: **12-factor** (config `TABLE_NAME` from environment, logs to stdout, stateless), **least privilege** (SAM `DynamoDBCrudPolicy` scoped to the one table), **input validation** (400 on bad title), **IaC** (everything in one template, reproducible, deletable).

📸 Screenshots: curl outputs, DynamoDB items, CloudFormation stack resources, the IAM role policy.

## A.6 Step 5: monitor with CloudWatch ⭐⭐⭐ (CORE OF THE PRACTICAL)

### 5a) Generate traffic

```bash
for i in $(seq 1 100); do curl -s -o /dev/null "$API/tasks" & done; wait                          # 100 parallel requests → concurrency + some cold starts
for i in $(seq 1 50); do curl -s -o /dev/null -X POST $API/tasks -H "Content-Type: application/json" -d "{\"title\":\"task $i\"}"; done
```

### 5b) Read the logs

```bash
aws logs tail /aws/lambda/tasks-api --since 15m --follow                                  # live tail
aws logs filter-log-events --log-group-name /aws/lambda/tasks-api --filter-pattern "REPORT" --max-items 5
```

Console: **CloudWatch → Log groups → /aws/lambda/tasks-api → Log streams** (one stream per execution environment: count them: that is your concurrency footprint).

### 5c) Logs Insights queries (CloudWatch → Logs Insights → select the log group)

```sql
-- invocations and duration statistics (5-minute bins)
filter @type = "REPORT"
| stats count() as invocations, avg(@duration) as avgMs, pct(@duration, 95) as p95Ms, max(@duration) as maxMs, avg(@maxMemoryUsed/1000000) as avgMemMB by bin(5m)

-- cold starts and their cost
filter @type = "REPORT" and ispresent(@initDuration)
| stats count() as coldStarts, avg(@initDuration) as avgInitMs, max(@initDuration) as maxInitMs by bin(5m)

-- billed GB-seconds (what you pay for)
filter @type = "REPORT"
| stats sum(@billedDuration/1000 * @memorySize/1000000/1024) as gbSeconds, count() as invocations

-- application errors from structured logs
filter @message like /"event": "error"/ | fields @timestamp, @message | sort @timestamp desc | limit 20
```

### 5d) Metrics (CloudWatch → Metrics → All metrics → Lambda → By Function Name)

Graph for `tasks-api`: **Invocations**, **Duration** (Average, p95, p99, Maximum), **Errors**, **Throttles**, **ConcurrentExecutions**. For API Gateway (namespace `AWS/ApiGateway`): **Count, 4xx, 5xx, Latency, IntegrationLatency**. For DynamoDB: **ConsumedWriteCapacityUnits**.

Record in a table:

| Metric | Value observed | Meaning |
|---|---|---|
| Invocations (5 min) | | Traffic |
| Avg / p95 / max duration | | Latency (note cold-start outliers) |
| Max memory used vs configured (256 MB) | | Over/under-provisioned? |
| Cold starts (Init Duration count) | | ≈ number of new environments |
| Errors / Throttles | | Reliability |
| ConcurrentExecutions (max) | | Peak parallelism |

### 5e) Cause and detect a real error; use the alarm ⭐

Invoke a deliberately broken event to produce a Lambda **error** (an unhandled exception), e.g., with the hello function using a payload that makes `context` use fail, or temporarily add `raise Exception("boom")` to `hello-cli`:

```bash
aws lambda invoke --function-name hello-cli --payload '{"force":"error"}' --cli-binary-format raw-in-base64-out out.json   # after adding a raise statement for the lab
aws cloudwatch describe-alarms --alarm-names tasks-api-errors --query "MetricAlarms[].[AlarmName,StateValue]" --output table   # alarm from the SAM template
aws cloudwatch set-alarm-state --alarm-name tasks-api-errors --state-value ALARM --state-reason "lab test"                   # force it to see state change/notification path
```

(Note: handled errors that return HTTP 4xx/5xx from your own code, like the 400 validation response, are **successful Lambda invocations**; the **Errors** metric counts unhandled exceptions/timeouts.) Add an SNS email action to the alarm to receive the notification, and set **log retention** to avoid infinite log storage (`aws logs put-retention-policy --log-group-name /aws/lambda/hello-cli --retention-in-days 14`).

📸 Screenshots: log streams, REPORT lines, Insights results, metric graphs, alarm state.

## A.7 Step 6: analyze execution metrics: the memory/duration/cost experiment ⭐⭐⭐

**Goal:** prove that **more memory = more CPU = often shorter duration**, and find the cheapest configuration.

### 6a) Deploy a CPU-bound function (counts primes; included as `cpu_handler.py`, tested locally: `{"n": 200000, "primes": 17984, ...}`)

```bash
zip cpu.zip cpu_handler.py
aws lambda create-function --function-name cpu-demo --runtime python3.12 --architectures x86_64 --handler cpu_handler.lambda_handler \
     --zip-file fileb://cpu.zip --role arn:aws:iam::$ACCOUNT_ID:role/lambda-basic-lab --timeout 60 --memory-size 128
./tune_memory.sh cpu-demo               # tests 128, 256, 512, 1024, 2048 MB × 3 runs; prints billed duration per run
```

### 6b) Record and compute (use warm runs 2-3; ignore the cold first run)

Cost per invocation = `billed_ms / 1000 × (memory_MB / 1024) × 0.0000166667` (x86 list price; verify current price). Fill in your measured numbers; the table shows the **method** with *illustrative* durations (yours will differ):

| Memory | Billed duration (ms) (measure) | GB-seconds per run | Cost per 1M invocations |
|---:|---:|---:|---:|
| 128 MB | *e.g., 4,000* | 0.5000 | **$8.33** |
| 256 MB | *e.g., 2,000* | 0.5000 | **$8.33** |
| 512 MB | *e.g., 1,000* | 0.5000 | **$8.33** |
| 1,024 MB | *e.g., 520* | 0.5200 | **$8.67** |
| 2,048 MB | *e.g., 480* | 0.9600 | **$16.00** |

How to read it: while duration falls **proportionally** to the extra memory, GB-seconds (cost) stay the same but **latency improves 8×**: more memory is **free speed**. Once the function can't use more CPU (a single-threaded function stops improving beyond about **1,769 MB ≈ 1 full vCPU**), extra memory only adds cost. **Pick the point where duration stops dropping** (here ~1,024 MB or lower). Automate with **AWS Lambda Power Tuning** (open source Step Functions tool) or **Compute Optimizer for Lambda** (`aws compute-optimizer get-lambda-function-recommendations`).

### 6c) Extra analysis

```
• arm64 vs x86_64: redeploy with --architectures arm64 and compare billed duration and price (arm64 is billed at a lower per-GB-second rate)
• Cold vs warm: run `aws lambda update-function-configuration --function-name cpu-demo --description "$(date)"` (forces a new environment) then invoke: compare Init Duration
• Concurrency: run 50 parallel invocations (xargs -P 50) and watch ConcurrentExecutions rise; set reserved concurrency = 5 and observe Throttles
• Estimate monthly cost of the real Tasks API using Part 2's calculator (requests × duration × memory) and compare with a tiny always-on VM
```

📸 Screenshots: tuning output, your filled table, graphs of Duration vs memory, the Insights cost query.

## A.8 Step 7: optional extras (extra marks) ⭐

| Extra | Steps |
|---|---|
| **S3 trigger** | Create a bucket, deploy `s3_sqs_handlers.s3_handler`, add an S3 `ObjectCreated` trigger (prefix `reports/`), upload a text file, check the log shows the line count (tested handler). **Never** write output back to the same prefix that triggers it (infinite loop and runaway bill!) |
| **SQS + DLQ** | Create queue + DLQ (`maxReceiveCount=3`), deploy `sqs_handler`, enable **ReportBatchItemFailures**, send good/bad messages; bad ones land in the DLQ; alarm on DLQ depth |
| **Versions/aliases canary** | `publish-version`, alias `prod` → v1; change code, publish v2; weighted alias 90/10; roll back by repointing |
| **X-Ray tracing** | `aws lambda update-function-configuration --function-name tasks-api --tracing-config Mode=Active`; view the service map (API → Lambda → DynamoDB) |
| **Scheduled function** | EventBridge Scheduler rule → `scheduler_handler` (stop dev instances at night) (Practical 11 Step 7) |
| **Powertools / structured logging** | Add AWS Lambda Powertools logger/idempotency utilities |
| **Provisioned concurrency** | Configure 1 on an alias, compare cold starts and see the extra cost (then remove) |
| **Security review** | Review the role (no wildcards), add an API authorizer (JWT/IAM), enable throttling on the stage, WAF (Unit V) |

## A.9 Cost of this lab and cleanup 🧹

Typical usage (a few hundred invocations) stays within the **always-free Lambda allowance**; API Gateway HTTP API costs about a dollar per **million** requests (check price); DynamoDB on-demand is tiny; CloudWatch Logs minimal. Clean up everything:

```bash
sam delete --stack-name tasks-api                                    # removes API, functions, table, alarm, log group created by the stack
aws lambda delete-function --function-name hello-cli ; aws lambda delete-function --function-name cpu-demo
aws apigatewayv2 delete-api --api-id $API_ID
aws logs delete-log-group --log-group-name /aws/lambda/hello-cli ; aws logs delete-log-group --log-group-name /aws/lambda/cpu-demo
aws iam detach-role-policy --role-name lambda-basic-lab --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
aws iam delete-role --role-name lambda-basic-lab
rm -f hello.zip cpu.zip out.json trust.json
# also: delete the S3 test bucket/queues/alarms/SNS topics you created ; check Billing → Bills next day
```

## A.10 Troubleshooting (Practical 10) 🛠️

| Symptom | Cause | Fix |
|---|---|---|
| `Runtime.HandlerNotFound` / `Unable to import module` | Handler string doesn't match file/function (`file.function`) | Console handler = `lambda_function.lambda_handler` or `hello_handler.lambda_handler` |
| `AccessDeniedException ... iam:PassRole` | Your user can't pass the role to Lambda | Add `iam:PassRole` for that role (least privilege) |
| Role not assumable right after creation | IAM propagation | Wait 10-30 s and retry |
| Function times out (Task timed out after 3.00 seconds) | Default timeout 3 s / slow work | Increase timeout; optimize; check downstream calls |
| API returns `{"message":"Internal Server Error"}` | Lambda response not in proxy format, exception, or missing JSON `body` string | Return `{"statusCode":..., "body": "<string>"}`; check logs |
| `{"message":"Forbidden"}` from API Gateway | Missing **invoke permission** or route auth | `add-permission` for apigateway principal; check route/authorizer |
| `{"message":"Not Found"}` | Route doesn't exist (e.g., `/hello` vs `$default`) | Check route keys; with quick-create use the URL as configured |
| DynamoDB `AccessDeniedException` | Role lacks table permissions | Policy for `PutItem/GetItem/Scan` on the table ARN |
| `ResourceNotFoundException` for table | Wrong `TABLE_NAME` env | Use the stack's table name via `!Ref` |
| No logs in CloudWatch | Role lacks logs permissions / wrong region | Attach AWSLambdaBasicExecutionRole; check region |
| High latency on first request | Cold start | Expected; measure with Init Duration; mitigate (Part 2 §13) |
| `sam deploy` fails: bucket/IAM capability | Needs `CAPABILITY_IAM`/managed bucket | Use `--guided`, accept IAM role creation |
| `sam local` errors | Docker not running | Start Docker |
| Unexpected costs | Logs without retention, S3 trigger loop, provisioned concurrency left on | Retention, avoid loops, remove provisioned concurrency, Budgets |

## A.11 Evidence checklist: Practical 10 📸

```
☐ Function code + configuration (runtime, memory, timeout, role, env var)       ☐ Test event results: cold vs warm run, REPORT line (Duration, Billed, Max memory, Init Duration)
☐ CLI create/invoke output (optional)                                           ☐ API Gateway (HTTP API) route/integration + curl/browser output
☐ SAM stack (Tasks API) outputs + curl results (201, 400, list, get) + DynamoDB items ☐ Unit test run (ALL LAMBDA TESTS PASSED)
☐ CloudWatch Logs (streams, tail) + Logs Insights queries and results           ☐ Metrics graphs (Invocations, Duration p95, Errors, Throttles, ConcurrentExecutions)
☐ Alarm created and state change                                                ☐ Memory-tuning table (billed ms, GB-s, cost/1M) + conclusion
☐ Cost estimate of the lab (calculator)                                         ☐ Cleanup completed
```

---

# 🅱️ PRACTICAL 11: COST EXPLORER, BUDGETS AND OPTIMIZATION

## B.1 What you will do

```
INFORM (Cost Explorer, tags, reports) → ALERT (Budgets, billing alarm, anomaly detection) → FIND WASTE (Compute Optimizer, CloudWatch, finders) →
ACT (schedule, lifecycle, cleanup, right-size plan) → RECOMMEND (savings table with numbers) → VERIFY (next billing cycle)
```

| Syllabus requirement | Steps |
|---|---|
| Analyze Cost Explorer and billing reports | B.2, B.3, B.4 |
| Implement cost optimization strategies | B.7, B.8 |
| Configure AWS Budgets with alerts | B.5 (+B.6 extras) |
| Identify underutilized resources | B.7 |
| Recommend cost-saving measures from usage analysis | B.9 |

**Prerequisites:** IAM permission for billing/cost tools (or the account admin), at least a little usage in the account (after Practical 1/10 and earlier units you will have EC2/S3/Lambda usage). A brand-new account may show little data for ~24 hours: use `cost/ce_sample.json` (synthetic Cost Explorer output) to practice the analysis script.

## B.2 Step 1: enable and explore Cost Explorer ⭐

```
Billing and Cost Management → Cost Explorer → Launch Cost Explorer (data appears within ~24 h)
Explore with the recipe from Part 4 §4.3 and TAKE SCREENSHOTS of each:
  1. Monthly, last 6 months, Group by: Service            → top services; what grew?
  2. Daily, current month, Group by: Usage type (top service) → spikes (NAT, data transfer, BoxUsage)
  3. Filter: exclude Charge types "Tax", "Support", "Credit", "Refund" → engineering-driven spend
  4. Group by: Region                                       → unexpected regions? (forgotten resources/compromise)
  5. Group by: Tag (after Step B.4) or Linked account       → ownership
  6. Forecast (next month) and compare with your budget
  7. Reports → RI/Savings Plans utilization/coverage (will be empty if you have none; note it) ; Rightsizing recommendations page (EC2)
Save one report ("Lab monthly by service") and download the CSV.
```

Also open **Billing → Bills** (month by service/region) and **Billing → Free Tier** (usage vs free allowance: find any service near its limit).

## B.3 Step 2: extract and analyze with the CLI and the tested reporter

```bash
cd cost/                                                            # from U6_lab_files.zip
# month-to-date by service (adjust dates; End is exclusive; each API call costs about $0.01)
aws ce get-cost-and-usage --time-period Start=2026-12-01,End=2026-12-18 --granularity DAILY --metrics UnblendedCost \
    --group-by Type=DIMENSION,Key=SERVICE --output json > ce.json
python3 cost_report.py ce.json                   # ranked table, share %, naive forecast, spike day   (practice first with: python3 cost_report.py ce_sample.json)
aws ce get-cost-forecast --time-period Start=2026-12-18,End=2027-01-01 --metric UNBLENDED_COST --granularity MONTHLY
aws ce get-dimension-values --dimension SERVICE --time-period Start=2026-12-01,End=2026-12-18 --query "DimensionValues[].Value" --output text
```

Sample reporter output (tested on synthetic data):

```
Total so far: $43.84 over 10 day(s)  |  naive month-end forecast: $131.53
Service                            Cost (USD)   Share
Amazon Elastic Compute Cloud - C        18.67   42.6%
Amazon Relational Database Servi         7.87   18.0%
EC2 - Other                              6.57   15.0%
...
Highest-spend day: 2026-11-08 ($5.36)  <- investigate spikes
```

Answer in your report: **top 3 cost drivers**, the **fastest-growing service**, the **spike day and likely cause** (check which usage type changed), the **forecast vs budget**, and **what share is untagged**.

## B.4 Step 3: cost allocation tags 🏷️

```bash
# tag your lab resources (Owner, Environment, Project)
aws ec2 create-tags --resources i-0123456789abcdef0 vol-0123456789abcdef0 --tags Key=Owner,Value=yourname Key=Environment,Value=dev Key=Project,Value=int378
# activate the tag keys for cost reporting (can take up to ~24 h to appear; applies to usage AFTER activation)
aws ce update-cost-allocation-tags-status --cost-allocation-tags-status TagKey=Owner,Status=Active TagKey=Environment,Status=Active TagKey=Project,Status=Active
aws ce list-cost-allocation-tags --status Active
```

Next day: Cost Explorer → **Group by Tag → Environment**; note the share shown as "No tag key".

## B.5 Step 4: configure AWS Budgets with alerts ⭐⭐⭐

### Console (recommended first): Billing and Cost Management → **Budgets → Create budget**

```
1. Template "Zero spend budget" (alerts as soon as you incur any charge beyond free usage) → your email → Create budget
2. Create another: "Monthly cost budget" → name monthly-lab-budget → amount $10 (or your comfort level) → alert thresholds:
     50% actual · 80% actual · 100% FORECASTED  → recipients: your email (or an SNS topic)
3. (Optional) Usage budget: service Amazon EC2 → "Running hours" 750/month, or Lambda requests
4. (Optional, advanced) Budget ACTION at 100%: apply an IAM policy that denies launching new EC2 instances (sandbox accounts only)
```

### CLI (tested JSON files in `cost/`)

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
sed -i 's/you@example.com/YOUR_EMAIL/' notifications.json
aws budgets create-budget --account-id $ACCOUNT_ID --budget file://budget.json --notifications-with-subscribers file://notifications.json
aws budgets describe-budgets --account-id $ACCOUNT_ID --query "Budgets[].[BudgetName,BudgetLimit.Amount,CalculatedSpend.ActualSpend.Amount,CalculatedSpend.ForecastedSpend.Amount]" --output table
aws budgets describe-notifications-for-budget --account-id $ACCOUNT_ID --budget-name monthly-lab-budget
```

**Prove the alert path:** temporarily create a tiny budget (e.g., limit **$0.01**, alert at 1% actual) and wait for the email (budget data refreshes several times a day), or set an SNS topic and check the delivery; then delete or restore realistic thresholds. Check your **spam folder** and confirm SNS subscriptions.

📸 Screenshots: budget list with thresholds, an alert email, the budget detail page (actual vs forecast).

## B.6 Step 5: billing alarm and anomaly detection (extras for full marks)

```bash
# CloudWatch billing alarm (us-east-1 only; enable "Receive CloudWatch billing alerts" first)
aws sns create-topic --name billing-alerts --region us-east-1
aws sns subscribe --topic-arn arn:aws:sns:us-east-1:$ACCOUNT_ID:billing-alerts --protocol email --notification-endpoint YOUR_EMAIL --region us-east-1
aws cloudwatch put-metric-alarm --region us-east-1 --alarm-name estimated-charges-over-10-usd --namespace AWS/Billing --metric-name EstimatedCharges \
    --dimensions Name=Currency,Value=USD --statistic Maximum --period 21600 --evaluation-periods 1 --threshold 10 \
    --comparison-operator GreaterThanThreshold --alarm-actions arn:aws:sns:us-east-1:$ACCOUNT_ID:billing-alerts
# Cost Anomaly Detection
aws ce create-anomaly-monitor --anomaly-monitor file://anomaly-monitor.json          # note the MonitorArn
aws ce create-anomaly-subscription --anomaly-subscription '{"SubscriptionName":"daily-anomalies","Frequency":"DAILY","MonitorArnList":["<MonitorArn>"],"Subscribers":[{"Type":"EMAIL","Address":"YOUR_EMAIL"}],"ThresholdExpression":{"Dimensions":{"Key":"ANOMALY_TOTAL_IMPACT_ABSOLUTE","MatchOptions":["GREATER_THAN_OR_EQUAL"],"Values":["10"]}}}'
```

## B.7 Step 6: identify underutilized resources ⭐⭐⭐ (SYLLABUS ITEM)

### 6a) Compute Optimizer and Trusted Advisor

```bash
aws compute-optimizer update-enrollment-status --status Active                                    # opt in (data takes up to ~12-24 h; needs ≥30 h of metrics)
aws compute-optimizer get-ec2-instance-recommendations --query "instanceRecommendations[].[instanceArn,finding,recommendationOptions[0].instanceType]" --output table
aws compute-optimizer get-ebs-volume-recommendations --query "volumeRecommendations[].[volumeArn,finding]" --output table
aws compute-optimizer get-lambda-function-recommendations --query "lambdaFunctionRecommendations[].[functionArn,finding]" --output table
```

Console: **Compute Optimizer** (findings: *Over-provisioned / Optimized / Under-provisioned*), **Trusted Advisor → Cost optimization** (low-utilization instances, idle load balancers, unassociated EIPs: some checks need a Business support plan), **Cost Explorer → Rightsizing recommendations**, **Billing → Cost Optimization Hub**.

### 6b) CloudWatch evidence by hand (14-day CPU)

```bash
aws cloudwatch get-metric-statistics --namespace AWS/EC2 --metric-name CPUUtilization --dimensions Name=InstanceId,Value=i-0123456789abcdef0 \
   --start-time $(date -u -d '14 days ago' +%FT%TZ) --end-time $(date -u +%FT%TZ) --period 86400 --statistics Average Maximum --output table
```

### 6c) Tested finders (read-only) 🧪

```bash
cd finops/
python3 find_idle_ec2.py ap-south-1        # running instances with 14-day average CPU < 10% and peak < 40%  → "downsize or stop"
python3 waste_finder.py                    # unattached EBS volumes, unassociated Elastic IPs, snapshots older than 90 days
```

Tested result for the idle finder on a mock account: `i-89f5... m5.large avg 5.0% peak 5.0% -> downsize or stop` (the busy instance at 70% was not flagged); waste finder: `{'unattached_volumes': 1, 'unassociated_eips': 1, 'old_snapshots': 0}`.

### 6d) More waste checks (CLI one-liners)

```bash
aws ec2 describe-volumes --filters Name=status,Values=available --query "Volumes[].[VolumeId,Size,VolumeType,CreateTime]" --output table                 # unattached EBS
aws ec2 describe-addresses --query "Addresses[?AssociationId==null].[PublicIp,AllocationId]" --output table                                            # idle Elastic IPs ($3.65/month each)
aws ec2 describe-instances --filters Name=instance-state-name,Values=stopped --query "Reservations[].Instances[].[InstanceId,InstanceType,Tags]" --output table   # stopped (EBS still billed)
aws ec2 describe-nat-gateways --filter Name=state,Values=available --query "NatGateways[].[NatGatewayId,VpcId,CreateTime]" --output table               # ~$33/month each + data
aws elbv2 describe-load-balancers --query "LoadBalancers[].[LoadBalancerName,LoadBalancerArn]" --output table                                         # then check RequestCount in CloudWatch for idle ones
aws logs describe-log-groups --query "logGroups[?retentionInDays==null].[logGroupName,storedBytes]" --output table                                    # log groups that never expire
aws s3api list-buckets --query "Buckets[].Name" --output text                                                                                          # then check lifecycle: aws s3api get-bucket-lifecycle-configuration --bucket NAME
aws rds describe-db-instances --query "DBInstances[].[DBInstanceIdentifier,DBInstanceClass,DBInstanceStatus,MultiAZ]" --output table                    # idle/oversized databases
```

Record each finding with **resource ID, evidence (CPU %, status, age), owner, monthly cost estimate, and proposed action**.

## B.8 Step 7: implement safe optimizations 🔧

| # | Action | Command/steps |
|---|---|---|
| 1 | **Delete unattached EBS volumes / release idle EIPs / delete old snapshots** | Snapshot first if unsure: `aws ec2 create-snapshot --volume-id vol-... ; aws ec2 delete-volume --volume-id vol-...` ; `aws ec2 release-address --allocation-id eipalloc-...` |
| 2 | **Stop (or terminate) idle dev instances** | `aws ec2 stop-instances --instance-ids i-...` (EBS still billed; terminate if truly unused) |
| 3 | **Schedule non-prod** | Deploy `scheduler_handler.py` (Part 3, tested): tag instances `Schedule=office-hours`; EventBridge Scheduler stop at 20:00 and start at 09:00 IST (command in Part 3 §6.1) |
| 4 | **Set log retention** | Test first: `aws logs describe-log-groups --query "logGroups[?retentionInDays==null].logGroupName" --output text` then loop `aws logs put-retention-policy --log-group-name NAME --retention-in-days 30` |
| 5 | **S3 lifecycle** | Save the lifecycle JSON from Part 3 §5.6 as `lifecycle.json`; `aws s3api put-bucket-lifecycle-configuration --bucket my-bucket --lifecycle-configuration file://lifecycle.json` |
| 6 | **gp2 → gp3** | `aws ec2 modify-volume --volume-id vol-... --volume-type gp3` (online, no downtime) |
| 7 | **Right-size** (plan, don't rush) | Document the target type from Compute Optimizer; schedule a change window; test; keep rollback |
| 8 | **Lambda memory/arch** | Apply the best memory from Practical 10 Step 6; consider arm64 |
| 9 | **VPC endpoint for S3** | `aws ec2 create-vpc-endpoint --vpc-id vpc-... --service-name com.amazonaws.ap-south-1.s3 --route-table-ids rtb-...` (free gateway endpoint; cuts NAT processing charges) |
| 10 | **Commitments (analysis only in the lab!)** | Console → Savings Plans → **Recommendations**: record the suggested hourly commitment and estimated savings. **Do NOT purchase in a lab account** |

⚠️ Always verify before deleting (owners, tags, snapshots), act in **non-production first**, and keep a record of changes (evidence + rollback).

## B.9 Step 8: the cost-saving recommendation report ✍️ (MAIN DELIVERABLE)

**Template (fill with your findings; the numbers show the method):**

| # | Finding (evidence) | Recommendation | Monthly cost now | Monthly cost after | **Saving** | Risk | Effort | Owner |
|---|---|---|---:|---:|---:|---|---|---|
| 1 | 2 unattached 50 GB gp2 volumes (6 weeks old) | Snapshot → delete | $10.00 | $1.00 (snapshots) | **$9.00** | Low | Low | |
| 2 | 1 idle Elastic IP | Release | $3.65 | $0 | **$3.65** | Low | Low | |
| 3 | `m5.large` dev instance, 14-day avg CPU 5%, peak 12% | Downsize to `t3.medium` or stop outside work hours | $70.08 | $21.90 (3x less + schedule 220h) | **$48.18** | Medium | Medium | |
| 4 | 3 dev instances running 24×7 | Schedule 220 h/month | $146.00 (3×730×$0.0667) | $44.00 | **$102.00 (≈70%)** | Low | Low | |
| 5 | 200 GB logs in S3 Standard, rarely read | Lifecycle to IA/Glacier IR | $4.60 | $1.60 | **$3.00** | Low | Low | |
| 6 | CloudWatch log groups with no retention | 30-day retention | measured | measured | **estimate** | Low | Low | |
| 7 | Steady 4 instances 24×7 | Compute Savings Plan on baseline (analysis only) | $292.00 | $204.40 (illustrative 30%) | **$87.60** | Commit risk | Low | |
| **Total** | | | | | **sum of the Saving column** | | | |

Add: (a) **priority order** (quick wins first, commitments last), (b) **assumptions** and where prices were verified (AWS Pricing Calculator), (c) **how you will verify savings** (Cost Explorer comparison after a full billing cycle; budget trend), (d) **governance follow-ups** (tags policy, budgets per team, anomaly detection, monthly review, scheduler as standard), (e) **non-cost trade-offs** (reliability/security/performance impacts).

Worked arithmetic helpers: schedule saving = `(1 − 220/730) = 69.9%`; EBS gp2 ≈ $0.10/GB-month (verify), snapshot ≈ $0.05/GB-month; Elastic IP ≈ $0.005/hour ≈ $3.65/month; NAT ≈ $32.85/month + $0.045/GB; use `finops/cost_models.py` and `finops/lambda_cost.py` (tested) for calculations.

## B.10 Cleanup (Practical 11) 🧹

```bash
aws budgets delete-budget --account-id $ACCOUNT_ID --budget-name monthly-lab-budget          # keep the zero-spend budget if you like it: it is a free safety net
aws ce delete-anomaly-subscription --subscription-arn <arn> ; aws ce delete-anomaly-monitor --monitor-arn <arn>
aws cloudwatch delete-alarms --region us-east-1 --alarm-names estimated-charges-over-10-usd ; aws sns delete-topic --region us-east-1 --topic-arn arn:aws:sns:us-east-1:$ACCOUNT_ID:billing-alerts
aws scheduler delete-schedule --name stop-dev-evening                                         # if created
# revert any experimental change you didn't intend to keep; terminate lab instances/NAT gateways/EIPs; delete test buckets; verify tomorrow in Cost Explorer/Bills
```

## B.11 Troubleshooting (Practical 11) 🛠️

| Symptom | Cause | Fix |
|---|---|---|
| Cost Explorer shows no data / "not enabled" | First launch (up to ~24 h) or no usage | Wait; use sample data; check the correct (payer) account |
| `AccessDeniedException` for `ce:` or budgets | IAM lacks billing permissions; "IAM access to billing" not activated | Admin enables IAM access to Billing; grant `ce:*`, `budgets:*` (least privilege) |
| Tags missing in Cost Explorer | Not activated, or activated recently (applies going forward) | Activate cost allocation tags; wait ~24 h; ensure consistent keys |
| Budget alert never arrives | Email unconfirmed/spam, wrong threshold type, data lag | Check SNS/email confirmation; thresholds; budget data refreshes a few times daily |
| `DuplicateRecordException` creating a budget | Name already exists | Use a new name or delete the old |
| Cost Explorer API costs showed up | Each API request ≈ $0.01 | Cache outputs; avoid loops; use CUR/Athena for big analysis |
| Compute Optimizer shows no recommendations | Not opted in or <30 h of metrics, instance type unsupported | Opt in, wait, check supported resources |
| Billing alarm metric missing | Billing alerts not enabled or wrong region | Enable in Billing preferences; use us-east-1 |
| Forecast unavailable | Insufficient history | Use run-rate from `cost_report.py` |
| Numbers differ between tools | Different cost types (unblended vs amortized), tax/credits, date/time zones | Use the same metric/filters (Part 4 §3.2) |
| Scheduler didn't stop instances | Missing tag/permission/timezone | Check tag `Schedule=office-hours`, Lambda role, schedule expression |

## B.12 Evidence checklist: Practical 11 📸

```
☐ Cost Explorer: monthly by service, daily by usage type, by region, by tag, forecast (screenshots)          ☐ CSV/CLI export + cost_report.py output with your interpretation
☐ Free Tier dashboard view                                                                                    ☐ Tags applied and activated (+ later tag-based view)
☐ Budgets: zero-spend + monthly with actual/forecast alerts (console/CLI) + alert email/notification proof     ☐ Billing alarm and anomaly monitor/subscription (extras)
☐ Compute Optimizer / Trusted Advisor / rightsizing findings                                                   ☐ finder outputs (idle EC2, waste) + CLI evidence of utilization
☐ Optimizations implemented (before/after commands/screens)                                                    ☐ Recommendation report with savings math, risks, owners, verification plan
☐ Cleanup completed
```

---

# 📝 REPORT TEMPLATES

```
PRACTICAL 10 REPORT: Aim (syllabus line) · Requirements (AWS account, CLI/SAM, Python) · Theory (serverless, FaaS/BaaS, Lambda lifecycle, invocation types, API Gateway, CloudWatch, pricing)
   Architecture diagram · Procedure (steps 1-6 with commands/screens) · Code (handlers + template) · Test results (cold/warm, API responses) ·
   Monitoring (logs, Insights queries, metrics table, alarm) · Memory-tuning analysis (table + conclusion) · Cost estimate · Result · Precautions (least privilege, cleanup, no loops) · Viva

PRACTICAL 11 REPORT: Aim · Requirements · Theory (billing models, FinOps, Cost Explorer, Budgets, tags, optimization levers) · Procedure (Steps 1-8) ·
   Findings (top drivers, spikes, tag coverage, forecast vs budget) · Budget configuration + alert proof · Underutilized resources table ·
   Optimizations performed · Recommendation table with savings (before/after math) · Verification plan · Governance follow-ups · Result · Precautions · Viva
```

---

# 🎯 PRACTICAL VIVA QUESTIONS

**Q1. What is the Lambda handler and what are event and context?** The handler is the entry-point function; event is the JSON trigger payload; context gives runtime metadata like request ID and remaining time.

**Q2. How did you see cold starts in your lab?** The first invocation's REPORT line showed an Init Duration and `env_age_seconds` near zero; warm invocations had no Init Duration and a larger environment age.

**Q3. How is a Lambda invocation billed?** Requests plus GB-seconds (billed duration × memory), with a free allowance; since 2025 INIT time is included for managed ZIP runtimes.

**Q4. Why did higher memory reduce duration in your experiment?** CPU is allocated in proportion to memory, so CPU-bound code runs faster; cost per run stays similar until the function can't use more CPU.

**Q5. How does API Gateway integrate with Lambda?** Through a proxy integration: the HTTP request becomes the event, the Lambda response becomes the HTTP response, and a resource-based permission allows API Gateway to invoke the function.

**Q6. How do you monitor Lambda?** CloudWatch Logs (per-invocation REPORT lines, structured logs), Logs Insights queries, metrics (Invocations, Duration, Errors, Throttles, ConcurrentExecutions), alarms and X-Ray tracing.

**Q7. What counts as a Lambda "Error" metric?** Unhandled exceptions and timeouts; HTTP 4xx/5xx responses produced by handled code are successful invocations.

**Q8. Why define the function and API with SAM/IaC?** Reproducibility, version control, least-privilege policies, easy cleanup and consistency (Unit II).

**Q9. How do you analyze costs in Cost Explorer?** Group by service, usage type, region, account or tag; use daily granularity for spikes; filter out tax/credits; check forecasts and RI/Savings Plans reports.

**Q10. How did you configure AWS Budgets?** A monthly cost budget with 50/80% actual and 100% forecasted alerts to email/SNS, plus a zero-spend budget, created via console and CLI JSON.

**Q11. How did you find underutilized resources?** Compute Optimizer and rightsizing recommendations, CloudWatch CPU history (average below 10%, peak below 40%), and scripts for unattached volumes, idle Elastic IPs, old snapshots and log groups without retention.

**Q12. Which optimizations gave the largest savings?** Scheduling non-production (~70%), rightsizing (up to ~75% for oversized instances), deleting waste and storage lifecycle; commitments come after usage is optimized.

**Q13. Why not buy Savings Plans in the lab?** They are 1-3 year commitments; analysis shows recommendations without financial risk, and you should optimize usage first.

**Q14. How will you verify savings?** Compare Cost Explorer for the same services before/after over a full billing cycle, track unit cost and budget trend, and keep alerts for regressions.

**Q15. What governance did you add to keep costs down?** Mandatory tags with activation, budgets and anomaly alerts per account/team, scheduler automation, retention and lifecycle policies, monthly review.

---

# ✅ QUICK CHECKLISTS

**Practical 10:** budget first → create function (console) → test cold/warm → CLI create/invoke → API Gateway HTTP API + curl → SAM deploy Tasks API (unit tests first) → generate load → CloudWatch logs + Insights + metrics + alarm → memory tuning table → optional S3/SQS/alias/X-Ray → cost estimate → cleanup.

**Practical 11:** enable Cost Explorer → analyze (service, usage type, region, tag) → CLI export + reporter → tags applied/activated → budgets (zero-spend + monthly, actual + forecast) + proof → billing alarm + anomaly detection → Compute Optimizer/CloudWatch/finders for idle resources → implement safe optimizations → recommendation report with savings math → cleanup.

---

## 🫡 PART 7 STATUS

Both Unit VI practicals are fully scripted: a Lambda/API Gateway/DynamoDB serverless app with CloudWatch monitoring and a memory-vs-cost experiment, and a full cost-analysis and optimization workflow with Budgets, anomaly detection, idle-resource finders and a savings recommendation report (handlers, templates, JSON and scripts tested locally).

**STOP here.** Last file:

> **🏆 GRAND CONSOLIDATION: Unit VI full revision, tables, calculators, 30 viva Qs, traps, master sheet**
