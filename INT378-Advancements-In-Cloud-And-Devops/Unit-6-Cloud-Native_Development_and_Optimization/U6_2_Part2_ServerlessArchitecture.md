# 🔥 UNIT VI — PART 2: SERVERLESS ARCHITECTURE (AWS LAMBDA AND FRIENDS)

> **Covered in this document:** what serverless really means (FaaS + BaaS, "no servers to manage", scale-to-zero, pay-per-use) → **AWS Lambda from scratch** (function, handler, event, context, execution environment, **INIT/INVOKE/SHUTDOWN lifecycle**, cold vs warm starts) → **invocation models** (synchronous, asynchronous, poll-based event source mappings) → **event sources** (API Gateway, S3, SQS, SNS, EventBridge, DynamoDB Streams, Kinesis, schedules) → **limits and configuration** (memory/CPU, timeout, /tmp, packages, layers, versions, aliases, env vars, VPC, architectures) → **concurrency and scaling** (reserved, provisioned) → **error handling** (retries, DLQ, destinations, partial batch response, idempotency) → **IAM execution roles** → **API Gateway** (REST vs HTTP API vs function URLs, payload v2, auth, throttling, CORS) → **Step Functions** (orchestration, Standard vs Express, saga) → **serverless application patterns** → **three tested handlers** (HTTP API, DynamoDB tasks API, S3 + SQS) → **observability** (CloudWatch Logs, metrics, alarms, X-Ray) → **IaC and tooling** (SAM template, CLI, Serverless Framework, Terraform/CDK) → **performance and cold-start tuning** (memory, arm64, SnapStart, provisioned concurrency) → **pricing** with the **billing formula and tested cost examples**, Lambda vs EC2/containers break-even → **security** → Azure Functions and Google Cloud Functions comparison → pros/cons and decision table → anti-patterns → viva → master sheet.

---

Absolutely mate. 😤🔥 Part 1 introduced cloud-native and serverless as an architecture style. Part 2 goes deep into **serverless**, the core of **Practical 10**.

---

# 1️⃣ WHAT IS SERVERLESS? ⭐⭐⭐

> **Serverless computing** is a cloud execution model where the **provider runs and scales the servers**, and you deploy **code (functions) or use managed services** and pay **only for actual usage**. There are still servers, but you **don't provision, patch or scale them**.

```
Taxi analogy 🚕: IaaS = rent a car (you drive, refuel, maintain) ; PaaS = hire a car with a driver by the day ;
                 SERVERLESS = book a ride per trip, pay per kilometre, driver and car are somebody else's problem.
```

## 1.1 The four defining traits

| Trait | Meaning |
|---|---|
| **No server management** | No OS patching, capacity planning or instance sizing |
| **Automatic scaling** | From 0 to thousands of concurrent executions (and back to 0) |
| **Pay per use** | Billed per request and per millisecond of execution (not for idle time) |
| **Event-driven** | Code runs in response to events (HTTP request, file upload, message, schedule) |

## 1.2 FaaS vs BaaS ⭐

| | **FaaS** (Function as a Service) | **BaaS** (Backend as a Service / managed services) |
|---|---|---|
| What you write | Functions (business logic) | Mostly configuration; use ready services |
| Examples | **AWS Lambda**, Azure Functions, Google Cloud Functions/Cloud Run functions | DynamoDB, S3, Cognito, API Gateway, SQS/SNS, EventBridge, Firebase |
| Serverless app | = FaaS **glue** + BaaS **building blocks** | |

A serverless application is typically: **API Gateway → Lambda → DynamoDB/S3**, with events (SQS/SNS/EventBridge) connecting parts.

## 1.2b Serverless vs containers vs VMs (Unit I recap) ⭐

| | VM (EC2) | Containers (ECS/EKS/Fargate) | Serverless functions (Lambda) |
|---|---|---|---|
| You manage | OS, runtime, scaling, patching | Images, orchestration (Fargate hides servers) | Code + configuration |
| Scale unit | Instance | Container/pod | Function execution |
| Scale to zero | No (you pay while running) | Rarely (K8s with KEDA; Fargate tasks stop) | **Yes** |
| Startup | Minutes | Seconds | Milliseconds-seconds (cold start) |
| Max run time | Unlimited | Unlimited | **15 minutes per invocation** (Lambda) |
| Billing | Per second/hour of capacity | Per vCPU/GB-time | Per request + GB-seconds |
| Best for | Legacy, steady heavy load, full control | Microservices, long-running services | Spiky/event-driven, glue, APIs, automation |

---

# 2️⃣ AWS LAMBDA FROM SCRATCH ⭐⭐⭐

## 2.1 Core concepts

| Concept | Meaning |
|---|---|
| **Function** | Your code + configuration (runtime, memory, timeout, role, env vars) |
| **Runtime** | Language environment: Python, Node.js, Java, .NET, Ruby, Go/Rust via custom runtime or OS-only runtimes, or a **container image** (check the currently supported runtime versions) |
| **Handler** | The entry point Lambda calls, e.g. `file.function` → `hello_handler.lambda_handler` |
| **Event** | JSON input describing what triggered the function |
| **Context** | Runtime info object: request ID, function name, memory limit, remaining time |
| **Execution environment** | An isolated micro-VM (Firecracker) holding your code and runtime; reused for later invocations |
| **Execution role** | IAM role the function assumes (least privilege: Unit V) |
| **Trigger / event source** | Service that invokes the function |

## 2.2 The simplest function (Python)

```python
def lambda_handler(event, context):
    name = (event.get("queryStringParameters") or {}).get("name", "world")
    return {"statusCode": 200, "body": f"Hello, {name}!"}
```

## 2.3 Execution lifecycle: INIT, INVOKE, SHUTDOWN ⭐⭐⭐

```
 COLD START (new execution environment)                       WARM START (reused environment)
 ┌───────────────────────────────────────────────┐            ┌───────────────────────────┐
 │ INIT: download code → start runtime → run     │            │ INVOKE: run handler only  │
 │       code OUTSIDE the handler (imports, SDK  │            │ (globals/connections from │
 │       clients, config) ← happens ONCE         │            │  INIT are still available)│
 ├───────────────────────────────────────────────┤            └───────────────────────────┘
 │ INVOKE: run the handler with the event        │
 ├───────────────────────────────────────────────┤  after idle time → SHUTDOWN (environment destroyed)
 └───────────────────────────────────────────────┘
```

| Term | Meaning |
|---|---|
| **Cold start** | Extra latency when a new environment must be created and INIT code runs (tens of ms to seconds, depending on runtime, package size, VPC, init work) |
| **Warm start** | Environment reused; only the handler runs |
| **Global scope trick** | Create SDK clients/DB connections **outside** the handler so warm invocations reuse them (see `tasks_handler.py`) |
| **`/tmp`** | Ephemeral scratch disk (512 MB default, configurable up to 10 GB); may be reused between warm invocations but **never rely on it** |
| **Statelessness** | Any invocation may run in a brand-new environment: keep durable state in DynamoDB/S3/etc. (12-factor VI) |
| **Billing note** | Since **1 Aug 2025** Lambda bills the **INIT phase** duration for managed runtimes with ZIP packaging, the same way as invocation duration (check current pricing/docs): optimizing init code now directly saves money |

## 2.4 Tested handler: HTTP API response (`hello_handler.py`)

```python
import json, os, time

START = time.time()                      # runs ONCE per execution environment (INIT)

def lambda_handler(event, context):
    method = event.get("requestContext", {}).get("http", {}).get("method", "GET")
    path = event.get("rawPath", "/")
    name = (event.get("queryStringParameters") or {}).get("name", "world")
    print(json.dumps({"event": "request", "method": method, "path": path, "request_id": context.aws_request_id}))   # → CloudWatch Logs
    body = {"message": f"Hello, {name}!", "stage": os.environ.get("STAGE", "dev"),
            "function": context.function_name, "memory_mb": context.memory_limit_in_mb,
            "env_age_seconds": round(time.time() - START, 3), "remaining_ms": context.get_remaining_time_in_millis()}
    return {"statusCode": 200, "headers": {"Content-Type": "application/json"}, "body": json.dumps(body)}
```

Local test result (tested with a fake context): `hello -> {"message": "Hello, India!", "stage": "test", "function": "demo-fn", "memory_mb": 128, "env_age_seconds": 0.0, "remaining_ms": 2900}`. On a **warm** invocation `env_age_seconds` grows, proving environment reuse.

---

# 3️⃣ INVOCATION MODELS AND EVENT SOURCES ⭐⭐⭐

## 3.1 Three invocation types

| Type | How | Examples | Retries/behavior |
|---|---|---|---|
| **Synchronous** | Caller waits for the result | API Gateway, Function URL, ALB, SDK `RequestResponse`, Cognito triggers | Caller handles errors/retries |
| **Asynchronous** | Lambda queues the event and returns 202 immediately | **S3**, **SNS**, **EventBridge**, SDK `Event` | Lambda retries failures **up to 2 more times**; then **DLQ/destination** |
| **Poll-based (event source mapping)** | Lambda **polls** the source and invokes you with batches | **SQS**, **Kinesis**, **DynamoDB Streams**, Kafka/MSK, MQ | Retries per source semantics; batch size, windows, partial failures |

## 3.2 Event source table

| Source | Pattern | Typical use |
|---|---|---|
| **API Gateway / Function URL / ALB** | Sync HTTP | REST/HTTP APIs, webhooks |
| **S3** | Async object events (`ObjectCreated`) | Thumbnails, ETL, virus scan, CSV import |
| **SQS** | Poll queue | Buffered work, decoupling, rate smoothing |
| **SNS** | Async pub/sub | Fan-out notifications |
| **EventBridge (rules/Scheduler)** | Async events + cron/rate | Scheduled jobs, SaaS/AWS event reactions |
| **DynamoDB Streams / Kinesis** | Poll stream | Change data capture, real-time analytics |
| **Cognito, CloudFormation custom resources, IoT, Alexa, CloudWatch Logs/Alarms** | Various | Auth hooks, IaC extensions, automation |

Events are JSON documents; the shape differs per source (HTTP API payload v2 shown above; S3 events contain `Records[].s3.bucket/object`; SQS `Records[].body`).

## 3.3 Tested handlers for S3 and SQS (`s3_sqs_handlers.py`)

```python
def s3_handler(event, context):
    """Triggered by S3 ObjectCreated: counts lines of each new text object."""
    results = []
    for rec in event["Records"]:
        bucket = rec["s3"]["bucket"]["name"]
        key = urllib.parse.unquote_plus(rec["s3"]["object"]["key"])      # S3 URL-encodes keys ('my file.txt' → 'my+file.txt')
        body = s3.get_object(Bucket=bucket, Key=key)["Body"].read().decode("utf-8")
        results.append({"key": key, "lines": len(body.splitlines())})
    return results

def sqs_handler(event, context):
    """SQS batch with PARTIAL BATCH RESPONSE: only failed messages return to the queue."""
    failures = []
    for rec in event["Records"]:
        try:
            order = json.loads(rec["body"])
            if order["amount"] <= 0:
                raise ValueError("bad amount")
        except Exception:
            failures.append({"itemIdentifier": rec["messageId"]})
    return {"batchItemFailures": failures}
```

Tested result: `s3 -> [{'key': 'reports/my file.txt', 'lines': 3}] | sqs partial failures -> {'batchItemFailures': [{'itemIdentifier': 'm2'}, {'itemIdentifier': 'm3'}]}`: the one good message is acknowledged; the two bad ones are retried (and eventually go to the DLQ). Enable **ReportBatchItemFailures** on the event source mapping.

## 3.4 Tested DynamoDB tasks API (`tasks_handler.py`) 🧪

A tiny REST-style backend: `POST /tasks`, `GET /tasks`, `GET /tasks/{id}` using DynamoDB (`TABLE_NAME` from the environment: 12-factor III/IV).

```python
_table = None
def table():
    global _table                         # created once per execution environment; reused when warm
    if _table is None:
        _table = boto3.resource("dynamodb").Table(os.environ.get("TABLE_NAME", "tasks"))
    return _table

def lambda_handler(event, context):
    http = event.get("requestContext", {}).get("http", {})
    method, path = http.get("method"), event.get("rawPath", "/")
    try:
        if method == "POST" and path == "/tasks":
            data = json.loads(event.get("body") or "{}")
            title = str(data.get("title", "")).strip()
            if not title or len(title) > 100:                        # input validation
                return resp(400, {"error": "title is required (max 100 chars)"})
            item = {"id": str(uuid.uuid4()), "title": title, "done": False}
            table().put_item(Item=item)
            return resp(201, item)
        if method == "GET" and path == "/tasks":
            return resp(200, table().scan(Limit=50).get("Items", []))
        if method == "GET" and path.startswith("/tasks/"):
            item = table().get_item(Key={"id": path.split("/")[-1]}).get("Item")
            return resp(200, item) if item else resp(404, {"error": "not found"})
        return resp(404, {"error": "route not found"})
    except Exception as exc:                                         # don't leak internals
        print(json.dumps({"event": "error", "error": str(exc)}))
        return resp(500, {"error": "internal error"})
```

Tested with a local AWS mock (`moto`): `tasks -> 400 on bad input, 201 created, list=1, get=200, missing=404`, plus `ALL LAMBDA TESTS PASSED`. (`scan` is fine for a demo; production queries use keys/indexes.)

---

# 4️⃣ CONFIGURATION, LIMITS AND PACKAGING ⭐⭐

## 4.1 Key settings

| Setting | Detail |
|---|---|
| **Memory** | 128 MB to 10,240 MB; **CPU is allocated proportionally to memory** (more memory = more CPU = often faster) |
| **Timeout** | 1 second to **900 seconds (15 min)**; default 3 s |
| **Architecture** | `x86_64` or **`arm64` (Graviton)**: usually cheaper per GB-second and often faster (test compatibility) |
| **Environment variables** | Key/value config (4 KB total); encrypted at rest with KMS; don't store secrets in plain env vars: use Secrets Manager/Parameter Store (Unit V) |
| **Execution role** | IAM role (least privilege) |
| **Ephemeral storage (`/tmp`)** | 512 MB default up to 10 GB |
| **Package** | ZIP up to 50 MB uploaded directly (250 MB unzipped including layers) or **container image up to 10 GB** (from ECR) |
| **Layers** | Shared libraries/dependencies (up to 5 layers per function) |
| **VPC attachment** | Access private resources (RDS, ElastiCache); needs subnets/security groups; use VPC endpoints for AWS services; adds ENI complexity |
| **Tags** | Cost allocation (Part 4) |
| **Concurrency controls** | Reserved / provisioned (Section 5) |
| **Dead-letter queue / destinations** | Capture failed async events |
| **Function URL** | Built-in HTTPS endpoint for a function (auth NONE or AWS_IAM) |

(Limits are soft/hard values that change over time. Always confirm on the **Lambda quotas** documentation page before designing around them.)

## 4.2 Versions and aliases ⭐ (12-factor V: build/release/run)

```
$LATEST          mutable working copy
Version 1, 2, 3  IMMUTABLE snapshots of code + config (publish-version)
Alias "prod" → points to a version (can split traffic: 90% v5, 10% v6 = canary release, linked to Unit III deployment strategies)
Rollback = point the alias back to the previous version
```

```bash
aws lambda publish-version --function-name demo-fn
aws lambda create-alias --function-name demo-fn --name prod --function-version 3
aws lambda update-alias --function-name demo-fn --name prod --function-version 4 --routing-config AdditionalVersionWeights={"3"=0.1}   # 10% to v3
```

---

# 5️⃣ CONCURRENCY AND SCALING ⭐⭐

```
CONCURRENCY = number of executions running AT THE SAME TIME  ≈ requests per second × average duration (seconds)
Example: 100 req/s × 0.2 s = 20 concurrent executions
```

| Concept | Meaning |
|---|---|
| **Account concurrency limit** | Default **1,000 concurrent executions per region** (soft limit, can be raised) |
| **Scaling behavior** | Lambda creates new execution environments as concurrent demand grows (with a per-function scale-up rate; check current docs) |
| **Reserved concurrency** | Guarantees AND caps a function's concurrency: protects downstream systems (e.g., limit to 10 so you don't overwhelm a database) and prevents one function from starving others |
| **Provisioned concurrency** | Keeps N environments **pre-initialized** (no cold starts); **extra cost** even when idle; can autoscale on schedules |
| **Throttling** | Beyond limits Lambda returns `429 TooManyRequests` (sync) or retries/queues (async/poll-based) |
| **Event source scaling** | SQS: scales with queue depth (batch size, max concurrency settings); Kinesis/DynamoDB streams: one batch per shard in order (parallelization factor) |

---

# 6️⃣ ERROR HANDLING, RETRIES AND IDEMPOTENCY ⭐⭐⭐

| Invocation type | On failure |
|---|---|
| **Sync** | Error returned to the caller (HTTP 5xx via API Gateway); the caller decides on retries |
| **Async** | Lambda retries (**2 retries** by default, configurable max event age/retries) → then **DLQ (SQS/SNS)** or **on-failure destination** (SQS/SNS/EventBridge/Lambda) |
| **SQS** | Message returns to the queue after the visibility timeout; after `maxReceiveCount` it goes to the **queue's DLQ**; use **partial batch responses** |
| **Streams** | Retries the batch until success/expiry; configure bisect-on-error, max retry attempts, on-failure destination |

```
BEST PRACTICES: handlers must be IDEMPOTENT (events can be delivered at least once and retried) ; use idempotency keys/conditional writes (DynamoDB ConditionExpression) ;
set timeouts shorter than the caller's ; return clear errors ; use DLQs/destinations and ALARM on them ; validate input ; make downstream calls with timeouts/retries (Part 1 patterns)
```

Lambda Powertools (Python/Java/TypeScript/.NET) provides logging, tracing, metrics, **idempotency** and batch-processing utilities.

---

# 7️⃣ IAM FOR LAMBDA (UNIT V LINK) 🔐

Two different permissions:

```
EXECUTION ROLE (what the function CAN DO)  → trust policy: lambda.amazonaws.com ; permissions: logs + only the resources it needs
RESOURCE-BASED POLICY (who can INVOKE it)  → e.g., allow API Gateway/S3/EventBridge to invoke (added automatically by the console/SAM)
```

Least-privilege execution role for the tasks API:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Sid": "Logs", "Effect": "Allow",
      "Action": ["logs:CreateLogGroup", "logs:CreateLogStream", "logs:PutLogEvents"],
      "Resource": "arn:aws:logs:ap-south-1:ACCOUNT_ID:log-group:/aws/lambda/tasks-api:*" },
    { "Sid": "TasksTableOnly", "Effect": "Allow",
      "Action": ["dynamodb:PutItem", "dynamodb:GetItem", "dynamodb:Scan"],
      "Resource": "arn:aws:dynamodb:ap-south-1:ACCOUNT_ID:table/tasks" }
  ]
}
```

(Managed policy `AWSLambdaBasicExecutionRole` gives log permissions only. Never use `AdministratorAccess` for a function.)

---

# 8️⃣ API GATEWAY ⭐⭐⭐

> **Amazon API Gateway** is a managed service to create, publish, secure and monitor **APIs** in front of Lambda (or other backends).

| Option | Notes |
|---|---|
| **HTTP API** | Cheaper, faster, simpler; JWT/OIDC authorizers, CORS, Lambda proxy (payload v2.0), good default for most Lambda backends |
| **REST API** | Richer features: request/response transformation, usage plans + API keys, caching, WAF integration, private APIs, request validation; higher price |
| **WebSocket API** | Two-way real-time apps (chat, dashboards) |
| **Lambda Function URL** | Built-in HTTPS endpoint on the function (simple, no API Gateway features) |
| **ALB** | Alternative HTTP front end for Lambda |

Key features: **routes/stages**, **authorization** (IAM/SigV4, Cognito or JWT authorizers, Lambda authorizers, API keys for metering only: not authentication), **throttling** (rate/burst limits per route/stage), **CORS**, **caching** (REST), **custom domains + ACM certificates**, **access logs** to CloudWatch, **WAF** protection, **mTLS**, **canary stages**.

Lambda proxy integration: API Gateway passes the **whole request as the event**; your function returns `{statusCode, headers, body}`. Payload **v2.0** (HTTP API): `event["requestContext"]["http"]["method"]`, `event["rawPath"]`, `event["queryStringParameters"]`, `event["body"]`, `event["isBase64Encoded"]`. **v1.0** (REST API): `event["httpMethod"]`, `event["path"]`.

Request flow:

```
Client ──HTTPS──▶ API Gateway (auth, throttle, validate) ──▶ Lambda (execution role) ──▶ DynamoDB/S3/other ──▶ response JSON ──▶ client
                                         │                          │
                                  access logs/metrics        CloudWatch Logs/metrics/X-Ray
```

---

# 9️⃣ STEP FUNCTIONS: ORCHESTRATING SERVERLESS WORKFLOWS ⭐⭐

> **AWS Step Functions** coordinates multiple services into **state machines** (visual workflows) with retries, branching, parallelism, waiting and error handling, defined in **Amazon States Language (ASL, JSON)**.

| | Standard | Express |
|---|---|---|
| Duration | Up to 1 year | Up to 5 minutes |
| Execution semantics | Exactly-once | At-least-once |
| Pricing | Per **state transition** | Per executions + duration |
| Best for | Long-running, auditable business workflows (orders, approvals) | High-volume short event processing |

ASL example: order workflow with retry and compensation (saga):

```json
{
  "Comment": "Order saga",
  "StartAt": "ReserveStock",
  "States": {
    "ReserveStock": { "Type": "Task", "Resource": "arn:aws:states:::lambda:invoke",
      "Parameters": { "FunctionName": "reserve-stock", "Payload.$": "$" },
      "Retry": [ { "ErrorEquals": ["States.TaskFailed"], "IntervalSeconds": 2, "MaxAttempts": 3, "BackoffRate": 2.0 } ],
      "Next": "ChargePayment" },
    "ChargePayment": { "Type": "Task", "Resource": "arn:aws:states:::lambda:invoke",
      "Parameters": { "FunctionName": "charge-payment", "Payload.$": "$" },
      "Catch": [ { "ErrorEquals": ["States.ALL"], "Next": "ReleaseStock" } ],
      "Next": "Done" },
    "ReleaseStock": { "Type": "Task", "Resource": "arn:aws:states:::lambda:invoke",
      "Parameters": { "FunctionName": "release-stock", "Payload.$": "$" }, "Next": "Failed" },
    "Done":   { "Type": "Succeed" },
    "Failed": { "Type": "Fail", "Error": "PaymentFailed" }
  }
}
```

Rule of thumb: **don't chain Lambdas by calling each other synchronously**; use **Step Functions** (orchestration) or **events/queues** (choreography). (AWS also offers newer ways to write durable multi-step Lambda workflows: check current announcements.)

---

# 🔟 SERVERLESS APPLICATION PATTERNS ⭐⭐

| Pattern | Flow | Example |
|---|---|---|
| **REST/GraphQL backend** | API Gateway → Lambda → DynamoDB/Aurora Serverless | Tasks API (tested), mobile backends |
| **File processing** | S3 event → Lambda → S3/DynamoDB | Image thumbnails, CSV validation, video metadata |
| **Queue-based worker (load leveling)** | API → SQS → Lambda (reserved concurrency) | Order processing without overloading the DB |
| **Fan-out** | SNS topic → many SQS queues/Lambdas | Order placed → email + inventory + analytics |
| **Scheduled jobs (cron)** | EventBridge Scheduler → Lambda | Nightly cleanup, report generation, **cost-saving schedulers** (stop dev instances at night: Part 3) |
| **Stream processing** | Kinesis/DynamoDB Streams → Lambda | Real-time analytics, change data capture |
| **Event-driven automation** | CloudTrail/Config/GuardDuty event → EventBridge → Lambda | Auto-remediate public S3 buckets (Unit V + Part 5) |
| **ChatOps/webhooks** | Slack/GitHub webhook → API Gateway → Lambda | Notifications, deploy triggers |
| **Orchestrated workflow / saga** | Step Functions + Lambdas | Order → payment → shipping with compensation |
| **Backend for AI/data pipelines** | S3 → Lambda → Bedrock/SageMaker/Glue | Document processing |

---

# 1️⃣1️⃣ OBSERVABILITY: LOGS, METRICS, TRACES (UNIT IV LINK) ⭐⭐⭐ (PRACTICAL 10)

## 11.1 CloudWatch Logs

```
Each function automatically writes to the log group  /aws/lambda/<function-name>  (one log stream per execution environment).
Anything you print() or log to stdout/stderr appears there (12-factor XI). Platform lines you'll see per invocation:
  START RequestId: ...  Version: $LATEST
  END RequestId: ...
  REPORT RequestId: ...  Duration: 3.21 ms  Billed Duration: 4 ms  Memory Size: 128 MB  Max Memory Used: 38 MB  Init Duration: 112.4 ms   ← Init Duration appears only on COLD starts
```

```bash
aws logs tail /aws/lambda/demo-fn --follow                                         # live logs
aws logs tail /aws/lambda/demo-fn --since 1h --filter-pattern "ERROR"
aws logs filter-log-events --log-group-name /aws/lambda/demo-fn --filter-pattern '{ $.event = "error" }'      # JSON log filter
aws logs put-retention-policy --log-group-name /aws/lambda/demo-fn --retention-in-days 14                    # cost control: logs never expire by default!
```

**CloudWatch Logs Insights** query examples:

```sql
fields @timestamp, @message | filter @message like /ERROR/ | sort @timestamp desc | limit 20
filter @type = "REPORT" | stats avg(@duration), max(@duration), pct(@duration, 95), avg(@maxMemoryUsed/1000000) as usedMB by bin(5m)
filter @type = "REPORT" and ispresent(@initDuration) | stats count() as coldStarts, avg(@initDuration) by bin(1h)
```

## 11.2 Metrics (namespace `AWS/Lambda`) ⭐

| Metric | Meaning | Alarm idea |
|---|---|---|
| **Invocations** | Number of invocations | Traffic baseline |
| **Errors** | Invocations that failed (exceptions/timeouts) | Errors > 0 for 5 min |
| **Duration** | Execution time (ms): avg/max/p95/p99 | p95 near timeout |
| **Throttles** | Invocations rejected for concurrency limits | > 0 |
| **ConcurrentExecutions** | Concurrency in use | Near account/reserved limit |
| **ProvisionedConcurrencyUtilization** | Use of provisioned environments | Under/over-provisioned |
| **IteratorAge** (streams) | Age of last record processed | Consumer lagging |
| **DeadLetterErrors**, **AsyncEventsDropped** | Failed async delivery | > 0 |

Custom metrics: **Embedded Metric Format (EMF)**: print a specially formatted JSON log line and CloudWatch creates metrics from it (no API call latency/cost).

## 11.3 Alarm example and tracing

```bash
aws cloudwatch put-metric-alarm --alarm-name demo-fn-errors --namespace AWS/Lambda --metric-name Errors \
  --dimensions Name=FunctionName,Value=demo-fn --statistic Sum --period 300 --evaluation-periods 1 \
  --threshold 1 --comparison-operator GreaterThanOrEqualToThreshold --treat-missing-data notBreaching \
  --alarm-actions arn:aws:sns:ap-south-1:ACCOUNT_ID:ops-alerts
```

**AWS X-Ray / OpenTelemetry (ADOT layer):** enable active tracing (`--tracing-config Mode=Active`) to see API Gateway → Lambda → DynamoDB latency breakdown. **Lambda Insights** (CloudWatch extension) adds CPU/memory/network metrics. Link to Unit IV: ship Lambda metrics/logs to Grafana via the CloudWatch data source.

---

# 1️⃣2️⃣ INFRASTRUCTURE AS CODE AND TOOLING ⭐⭐ (UNIT II LINK)

## 12.1 AWS SAM (Serverless Application Model): CloudFormation shorthand

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Transform: AWS::Serverless-2016-10-31
Description: Tasks API (HTTP API + Lambda + DynamoDB)

Globals:
  Function:
    Runtime: python3.12            # use a currently supported runtime
    Timeout: 10
    MemorySize: 256
    Architectures: [arm64]

Resources:
  TasksTable:
    Type: AWS::Serverless::SimpleTable        # DynamoDB table, on-demand billing
    Properties:
      PrimaryKey: { Name: id, Type: String }

  TasksFunction:
    Type: AWS::Serverless::Function
    Properties:
      Handler: tasks_handler.lambda_handler
      CodeUri: .
      Environment:
        Variables:
          TABLE_NAME: !Ref TasksTable
      Policies:
        - DynamoDBCrudPolicy: { TableName: !Ref TasksTable }      # SAM policy template (scoped to this table)
      Events:
        CreateTask: { Type: HttpApi, Properties: { Path: /tasks,      Method: POST } }
        ListTasks:  { Type: HttpApi, Properties: { Path: /tasks,      Method: GET } }
        GetTask:    { Type: HttpApi, Properties: { Path: /tasks/{id}, Method: GET } }

Outputs:
  ApiUrl:
    Value: !Sub "https://${ServerlessHttpApi}.execute-api.${AWS::Region}.amazonaws.com"
```

```bash
sam build                          # package dependencies
sam local invoke TasksFunction -e events/post.json     # run locally in a Lambda-like container (needs Docker)
sam local start-api                # local API Gateway emulation
sam deploy --guided                # creates the CloudFormation stack (first time)
sam logs -n TasksFunction --stack-name tasks-api --tail
sam delete                         # clean up the stack
```

## 12.2 Other tools

| Tool | Notes |
|---|---|
| **AWS CDK** | Infrastructure in Python/TypeScript (`aws_lambda`, `aws_apigatewayv2`) |
| **Terraform** (`aws_lambda_function`, `aws_apigatewayv2_*`) | Multi-cloud IaC (Unit II) |
| **Serverless Framework / SST** | Popular multi-provider frameworks |
| **AWS CLI** | Quick create/update (used in Practical 10) |
| **Lambda Powertools, Chalice, FastAPI + Mangum** | Developer productivity |
| **LocalStack/moto** | Local emulation for tests (moto used for the tested handlers) |

CLI deployment basics (no framework):

```bash
zip function.zip hello_handler.py
aws iam create-role --role-name lambda-basic --assume-role-policy-document file://trust.json
aws iam attach-role-policy --role-name lambda-basic --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
aws lambda create-function --function-name demo-fn --runtime python3.12 --handler hello_handler.lambda_handler \
     --zip-file fileb://function.zip --role arn:aws:iam::ACCOUNT_ID:role/lambda-basic --timeout 10 --memory-size 128
aws lambda invoke --function-name demo-fn --payload '{"rawPath":"/hello","queryStringParameters":{"name":"India"}}' --cli-binary-format raw-in-base64-out out.json && cat out.json
aws lambda update-function-code --function-name demo-fn --zip-file fileb://function.zip
```

---

# 1️⃣3️⃣ PERFORMANCE AND COLD-START TUNING ⭐⭐

| Technique | Effect |
|---|---|
| **Right-size memory** (power tuning) | More memory = more CPU; the cheapest configuration is often **not** the smallest (a function at 1,024 MB that runs 4× faster can cost less than at 256 MB). Tool: **AWS Lambda Power Tuning** (open source) or Compute Optimizer for Lambda |
| **arm64 (Graviton)** | Often ~20% lower price per GB-second and good performance |
| **Smaller packages, lazy imports** | Faster INIT; use layers sparingly; avoid heavy frameworks in tiny functions |
| **Initialize outside the handler** | Reuse SDK clients/connections across warm invocations |
| **SnapStart** | Snapshots the initialized environment to cut cold starts (originally Java; extended to other runtimes: check current support and pricing) |
| **Provisioned concurrency** | Eliminates cold starts for latency-critical paths (paid idle capacity) |
| **Avoid VPC attachment unless needed** | VPC networking is much improved but still adds setup considerations |
| **Async/batching** | Process SQS in batches; use partial batch responses |
| **Connection management** | Use RDS Proxy for relational DBs to avoid connection storms |
| **Keep functions single-purpose and short** | Easier scaling and debugging; avoid waiting (pay for idle waiting!) |

---

# 1️⃣4️⃣ PRICING AND COST (LINKS TO PARTS 3-4) 💰⭐⭐⭐

## 14.1 Lambda billing formula (list prices; check the current pricing page)

```
COST = (requests × $0.20 per 1M)  +  (GB-seconds × $0.0000166667)         [x86; arm64 is cheaper per GB-second]
GB-seconds = invocations × duration(seconds) × memory(GB)
FREE TIER (always free, per month, per account): 1,000,000 requests + 400,000 GB-seconds
Duration is billed per millisecond (since Dec 2020), and since Aug 2025 includes INIT time for managed runtimes with ZIP packaging.
Extra charges: provisioned concurrency, ephemeral storage above 512 MB, data transfer, plus the services around it (API Gateway, DynamoDB, CloudWatch Logs).
```

## 14.2 Worked examples (tested calculator `lambda_cost.py`) 🧮

| Scenario | GB-seconds | Request cost | Compute cost | **Monthly total** |
|---|---|---|---|---|
| 300,000 req, 200 ms, 512 MB | 30,000 | $0 (within free tier) | $0 | **$0.00** |
| 3,000,000 req, 200 ms, 512 MB | 300,000 (within 400k free) | (3M−1M)×$0.20/M = $0.40 | $0 | **$0.40** |
| 50,000,000 req, 200 ms, 512 MB | 5,000,000 | $9.80 | (5.0M−0.4M)×rate = $76.67 | **$86.47** |
| 50,000,000 req, **100 ms, 256 MB** (optimized) | 1,250,000 | $9.80 | $14.17 | **$23.97** |

Lessons: serverless can be **almost free at low volume**; at high steady volume cost grows linearly; **optimizing duration and memory cuts the bill** (last row is ~72% cheaper than row 3).

```python
def lambda_cost(requests, avg_ms, memory_mb, free_tier=True):
    gbs = requests * (avg_ms / 1000) * (memory_mb / 1024)
    billable_req = max(0, requests - (1_000_000 if free_tier else 0))
    billable_gbs = max(0, gbs - (400_000 if free_tier else 0))
    return billable_req / 1e6 * 0.20 + billable_gbs * 0.0000166667
```

## 14.3 Lambda vs always-on compute: break-even thinking ⚖️

```
Always-on VM/container cost is roughly FIXED (e.g., a small instance ≈ a few tens of USD per month, whatever the traffic).
Lambda cost grows with usage. So there is a break-even request volume (depends on duration/memory):
  Low or spiky traffic, idle most of the time      → LAMBDA is cheaper (scale to zero, free tier)
  Very high, steady, predictable traffic           → containers/VMs with Savings Plans/Reserved capacity can be cheaper
Always compare TOTAL cost: Lambda + API Gateway + DynamoDB + logs  vs  compute + load balancer + DB + operations time.
```

API Gateway pricing is separate (HTTP APIs cost roughly a few times less per million requests than REST APIs; check the current price list). **CloudWatch Logs ingestion and storage** can exceed Lambda compute cost for chatty functions: log less, set retention.

---

# 1️⃣5️⃣ SERVERLESS SECURITY (UNIT V LINK) 🔐

```
✔ Least-privilege execution role per function (no wildcards) ; resource-based policies scoped to the exact invoker (source ARN/account)
✔ Secrets from Secrets Manager/Parameter Store (cache them), not plain env vars or code ; encrypt env vars with a KMS CMK if needed
✔ Validate and sanitize ALL event input (every event source is untrusted input: HTTP bodies, S3 object names, SQS messages) → injection prevention
✔ Dependency scanning (SCA, Unit V) for function packages/layers ; pin versions ; scan container-image functions
✔ API protection: authorizers (Cognito/JWT/IAM), throttling, WAF, request validation, CORS locked down
✔ Don't expose internals in errors ; structured logs without PII/secrets ; CloudTrail data events for sensitive S3/Lambda
✔ Limit blast radius: one function = one job ; reserved concurrency caps ; DLQs ; separate accounts/environments
✔ VPC endpoints/private networking for sensitive data paths ; avoid public S3/DynamoDB access
✔ Supply-chain: signed code (Lambda code signing with AWS Signer), reviewed IaC
```

---

# 1️⃣6️⃣ AZURE AND GCP EQUIVALENTS ☁️

| Capability | AWS | Azure | Google Cloud |
|---|---|---|---|
| Functions | **Lambda** | **Azure Functions** (Consumption/Flex Consumption/Premium plans) | **Cloud Run functions** (formerly Cloud Functions), **Cloud Run** (containers, scale to zero) |
| HTTP front end | API Gateway / Function URL | API Management / built-in HTTP trigger | API Gateway / Cloud Endpoints / Cloud Run URL |
| Orchestration | **Step Functions** | **Durable Functions**, Logic Apps | Workflows |
| Events/messaging | EventBridge, SNS, SQS | Event Grid, Service Bus, Event Hubs | Eventarc, Pub/Sub |
| Serverless DB | DynamoDB, Aurora Serverless | Cosmos DB serverless | Firestore, Spanner (managed), BigQuery |
| Serverless containers | **Fargate**, App Runner | **Container Apps** | **Cloud Run** |
| Observability | CloudWatch, X-Ray | Application Insights, Azure Monitor | Cloud Logging/Monitoring/Trace |

---

# 1️⃣7️⃣ PROS, CONS AND WHEN TO USE ⚖️

| Benefits | Drawbacks |
|---|---|
| No server management; faster time to market | **Cold starts** and latency variability |
| Automatic scaling to demand (and to zero) | **Execution limits** (15 min, payload size, memory) |
| Pay-per-use: cheap for spiky/low traffic | Cost can **exceed** containers at very high steady load |
| Built-in HA across AZs | **Vendor lock-in** (event formats, managed services) |
| Fine-grained, event-driven design | Harder **local testing/debugging**; distributed tracing needed |
| Smaller ops/security surface (no OS) | Many small pieces → **complexity of orchestration/IaC** |
| Fits 12-factor and microservices | Connection limits to relational DBs (use proxies/pooling) |

## 17.1 Decision table 🎯

| Situation | Choose |
|---|---|
| Spiky, event-driven, short tasks (< 15 min), unpredictable traffic | **Lambda** |
| Scheduled automation/glue code (cost control, remediation) | **Lambda + EventBridge Scheduler** |
| Long-running services, websockets at scale, custom runtimes, steady heavy traffic | **Containers** (ECS/EKS/Fargate) |
| Need full OS control/legacy software/GPU | **EC2** |
| Containerized app but want scale-to-zero and no cluster | **Fargate/App Runner/Cloud Run/Container Apps** |
| Multi-step business workflow with retries/compensation | **Step Functions** |
| Very low-latency requirement with strict p99 | Provisioned concurrency or containers |

---

# 1️⃣8️⃣ ANTI-PATTERNS 🚨

| Anti-pattern | Why bad | Better |
|---|---|---|
| "Lambda monolith" (one giant function doing everything) | Slow cold start, hard to secure/scale | Single-purpose functions |
| Lambda calling Lambda synchronously | Double billing, cascading latency | Step Functions or queues/events |
| Long polling/sleeping inside functions | Paying for idle time | Event-driven, Step Functions wait states |
| Creating DB connections per invocation | Connection exhaustion | Init outside handler; RDS Proxy; DynamoDB |
| Storing state in `/tmp` or globals | Lost between environments | External state |
| No DLQ/alarms on async/SQS | Silent data loss | DLQ + alarms |
| Admin-wide execution roles | Huge blast radius | Per-function least privilege |
| Unbounded concurrency into a fragile database | Outage | Reserved concurrency, queue buffering |
| Infinite log retention and verbose logging | Surprise CloudWatch bill | Retention, sampling, structured essentials |
| Ignoring idempotency | Duplicate side effects | Idempotency keys/conditional writes |

---

# 1️⃣9️⃣ EXAM ANSWER TEMPLATE ✍️

**Q. Explain serverless architecture and AWS Lambda. Discuss its benefits, limitations and use cases.**

```
1. Intro: serverless = provider-managed servers, automatic scaling, event-driven, pay per use ; FaaS + BaaS.
2. Lambda model: function, handler, event, context ; lifecycle (INIT/INVOKE, cold vs warm) with diagram.
3. Invocation types (sync/async/poll) and event sources (API Gateway, S3, SQS, SNS, EventBridge, streams).
4. Configuration/limits (memory/CPU, 15-min timeout, /tmp, layers, versions/aliases, concurrency).
5. Typical architecture diagram: Client → API Gateway → Lambda → DynamoDB/S3 ; observability (CloudWatch logs/metrics, X-Ray).
6. Pricing formula (requests + GB-seconds, free tier) with a worked example.
7. Benefits vs limitations table; security basics; comparison with containers/VMs (table).
8. Use cases/patterns (API backend, file processing, scheduled jobs, stream processing, saga) ; conclusion.
```

---

# 2️⃣0️⃣ VIVA QUESTIONS (PART 2) 🎯

**Q1. What is serverless computing?** A model where the provider manages servers and scaling; you deploy functions/use managed services and pay per execution, with event-driven triggers.

**Q2. FaaS vs BaaS?** FaaS runs your functions (Lambda); BaaS provides ready backend services (DynamoDB, S3, Cognito, SQS).

**Q3. What are handler, event and context?** Handler is the entry-point function; event is the JSON trigger payload; context provides runtime info such as request ID and remaining time.

**Q4. Explain cold start vs warm start.** A cold start creates a new execution environment and runs INIT code before the handler; a warm start reuses an existing environment so only the handler runs.

**Q5. How do you reduce cold-start impact?** Smaller packages and lighter init, initialize clients outside the handler, right-size memory, arm64, SnapStart where supported, provisioned concurrency for critical paths.

**Q6. Invocation types of Lambda?** Synchronous (API Gateway), asynchronous (S3, SNS, EventBridge; automatic retries and DLQ/destinations), poll-based event source mappings (SQS, Kinesis, DynamoDB Streams).

**Q7. Key Lambda limits?** Memory 128 MB-10 GB (CPU proportional), timeout up to 15 minutes, `/tmp` up to 10 GB, 6 MB synchronous payload, deployment package limits (50 MB zip direct, 250 MB unzipped, container images up to 10 GB); default regional concurrency 1,000 (soft).

**Q8. Reserved vs provisioned concurrency?** Reserved guarantees and caps concurrency for a function; provisioned pre-initializes environments to avoid cold starts at extra cost.

**Q9. How does Lambda pricing work?** Per request plus GB-seconds of duration (memory × time), with a permanent free tier of 1M requests and 400,000 GB-seconds per month; INIT time is billed for managed ZIP runtimes since August 2025.

**Q10. What is API Gateway used for with Lambda?** To expose Lambda as HTTP APIs with authentication, throttling, CORS, caching and monitoring using proxy integration.

**Q11. REST API vs HTTP API vs Function URL?** REST: most features, higher cost; HTTP API: cheaper/simpler with JWT auth; Function URL: built-in simple endpoint without gateway features.

**Q12. How are errors handled in async and SQS-triggered Lambdas?** Async: two automatic retries then DLQ/destination; SQS: messages return after visibility timeout and go to the queue DLQ; use partial batch responses and idempotent handlers.

**Q13. What are Lambda versions and aliases?** Immutable function snapshots and named pointers (e.g., `prod`) that can shift traffic weights for canary releases and rollbacks.

**Q14. When would you not use Lambda?** Long-running (>15 min) or constantly high steady workloads, strict low-latency without provisioned concurrency, heavy local state, or when you need full runtime/OS control.

**Q15. How do you monitor Lambda?** CloudWatch Logs (REPORT lines, Insights queries), metrics (Invocations, Errors, Duration, Throttles, ConcurrentExecutions), alarms, and X-Ray/OpenTelemetry tracing.

---

# 🧠 PART 2 MASTER SHEET

```
SERVERLESS: no server mgmt · auto scale (to zero) · pay per use · event-driven ; FaaS (Lambda) + BaaS (DynamoDB, S3, Cognito, API Gateway, SQS/SNS/EventBridge)
LAMBDA: function · runtime · handler · event · context · execution role ; lifecycle INIT → INVOKE → SHUTDOWN ; cold (INIT runs) vs warm (reuse) ; init clients OUTSIDE handler ; stateless, /tmp ephemeral
INVOCATION: sync (API GW) · async (S3/SNS/EventBridge: 2 retries + DLQ/destinations) · poll (SQS/Kinesis/DDB streams: batches, partial batch response)
LIMITS (verify): memory 128 MB–10 GB (CPU ∝ memory) · timeout 15 min · /tmp ≤ 10 GB · sync payload 6 MB · zip 50 MB direct/250 MB unzipped · image ≤ 10 GB · default concurrency 1,000/region (soft)
CONTROL: versions (immutable) + aliases (traffic shifting) · layers · env vars (not secrets) · reserved concurrency (cap+guarantee) · provisioned concurrency (no cold starts, extra cost)
ERRORS: idempotent handlers · DLQ/destinations + alarms · SQS maxReceiveCount DLQ · ReportBatchItemFailures · Step Functions for orchestration/saga (Standard vs Express)
API GATEWAY: HTTP API (cheap, JWT) · REST API (features) · WebSocket · Function URL ; proxy integration payload v2 ; authorizers, throttling, CORS, WAF
OBSERVABILITY: /aws/lambda/<fn> logs · REPORT line (Duration, Billed, Max Memory, Init Duration) · metrics Invocations/Errors/Duration/Throttles/ConcurrentExecutions · alarms · X-Ray/OTel · Insights queries · set log retention
IaC: SAM (Transform AWS::Serverless-2016-10-31; sam build/local/deploy) · CDK · Terraform · CLI zip + create-function
COST: requests $0.20/M + GB-s $0.0000166667 (x86; arm64 cheaper) ; free 1M req + 400k GB-s ; INIT billed (Aug 2025) ; examples: 3M req → $0.40 ; 50M req, 200ms, 512MB → $86.47 ; optimized 100ms, 256MB → $23.97
SECURITY: least-privilege role per function · secrets manager · validate all event input · SCA on packages · WAF/authorizers · code signing
CHOOSE: spiky/event-driven → Lambda ; long-running/steady heavy → containers ; full control → EC2 ; workflows → Step Functions
TESTED: hello (HTTP API), DynamoDB tasks API (400/201/list/get/404), S3 line counter, SQS partial batch, cost calculator
```

---

## 🫡 PART 2 STATUS

You can explain serverless and Lambda internals (lifecycle, invocation types, limits, concurrency), build API/event/queue-driven functions (tested), apply error handling, IAM, observability, IaC (SAM), tune performance, estimate cost, and choose between Lambda, containers and VMs.

**STOP here.** Next up:

> **PART 3 — Cloud Cost Optimization Strategies + Billing Models 💰**
