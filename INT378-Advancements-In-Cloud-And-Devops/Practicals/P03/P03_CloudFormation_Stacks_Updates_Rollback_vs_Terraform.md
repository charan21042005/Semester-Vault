# 🧪 PRACTICAL 3 — AWS CLOUDFORMATION: DESIGN AND DEPLOY TEMPLATES · UPDATE STACKS · VALIDATE CHANGES (CHANGE SETS) · ROLLBACK · COMPARE CLOUDFORMATION VS TERRAFORM

> **Syllabus line:** *Design and deploy AWS CloudFormation templates to provision cloud resources. Update stack configurations after modifying templates, validate stack changes, perform rollback if required, and compare Infrastructure as Code implementation using AWS CloudFormation and Terraform.*
>
> **Course:** INT378 · **Unit:** II (Infrastructure as Code) · **Difficulty:** Intermediate · **Time:** 2-3 hours · **Cost:** a few cents (t3.micro + S3 for an hour or two); **delete the stack at the end**

---

## 📌 HOW TO USE THIS MANUAL

```
1. Section 0-1: goal, safety, concepts (IaC, template, stack, change set, rollback, drift).
2. PART A prepare → PART B read and understand the TEMPLATE (line by line) → PART C deploy version 1 (console + CLI) → PART D update (change sets, no-interruption /
   some-interruption / replacement) → PART E rollback (automatic failure demo + manual rollback) → PART F drift detection → PART G protection features →
   PART H CloudFormation vs Terraform (same infrastructure in both) → PART I verify, troubleshoot, clean up, report.
3. Every template and script is shown IN FULL with a line-by-line explanation. Do the experiments in order; each one builds on the last.
```

**What was tested for this manual ✅:** all three CloudFormation templates pass **`cfn-lint`** (the official CloudFormation linter); the four Terraform files parse as valid HCL; all scripts pass Bash syntax checks. **Not tested ⚠️ (needs a real AWS account):** creating/updating/rolling back real stacks, the console screens, and `terraform apply`. The **expected outputs** shown for those steps describe normal CloudFormation behavior; your console may differ in wording or timing. If anything surprises you, read the **Events** tab: it always tells you exactly why.

---

# 0️⃣ OVERVIEW

## 0.1 What you will build and change

```
VERSION 1  (01-base.yaml)            →   VERSION 2 (02-update.yaml)                       →   VERSION 3 (03-bad-update.yaml, BROKEN ON PURPOSE)
 VPC + subnet + IGW + route table         + Elastic IP (stable public IP)                       + a second EC2 instance with a NON-EXISTENT AMI
 Security group (HTTP 80)                 + S3 bucket VERSIONING                                 → CloudFormation fails → AUTOMATIC ROLLBACK to version 2
 EC2 (Ubuntu + Nginx page)                + tag Version=v2, instance size t3.small (parameter)
 S3 bucket (private, encrypted)           (update uses a CHANGE SET to preview first)
```

```
                 ┌──────────────┐   create-stack     ┌────────────────────────── STACK "int378-p3" ───────────────────────────┐
 template.yaml ─▶│ CloudFormation│ ───────────────▶  │ VPC ─ Subnet ─ RouteTable ─ IGW      SecurityGroup      EC2 (Nginx)     S3 bucket │
 (your code)     │   service     │ ◀── events/status │  (every resource has a LOGICAL id in the template and a PHYSICAL id in AWS)         │
                 └──────────────┘                    └──────────────────────────────────────────────────────────────────────────┘
```

## 0.2 Learning outcomes

You can: write a CloudFormation template with parameters, resources, intrinsic functions and outputs; deploy it from the console and CLI; update a stack safely with **change sets** and explain **No interruption / Some interruptions / Replacement**; trigger and read a **rollback**; detect **drift**; protect critical resources (stack policy, termination protection, DeletionPolicy); and **compare CloudFormation with Terraform** using the same architecture.

## 0.3 Cost and safety

```
• Costs while the stack exists: t3.micro/t3.small instance, 8 GB EBS, a public IPv4 address (the Elastic IP added in v2 is also billed hourly), the S3 bucket (empty = ~$0).
• No NAT Gateway is used (it would cost ≈ $33/month). Delete the stack when finished (Part I) → everything the stack created is removed.
• Use a sandbox account/region. Stack names are unique per region.
```

## 0.4 Prerequisites

| Need | Detail |
|---|---|
| AWS account + admin/IAM user with EC2, VPC, S3, CloudFormation permissions | Not root |
| AWS CLI v2 configured | `aws sts get-caller-identity` works |
| Code folder `P03_code.zip` | Contains `cloudformation/`, `terraform-equivalent/`, `scripts/` |
| A unique S3 bucket name | e.g. `int378-p3-yourname-4821` (lowercase, 3-63 chars, globally unique) |
| (Optional) Terraform ≥ 1.6 or OpenTofu | Only for Part H deployment |

---

# 1️⃣ CONCEPTS

## 1.1 Infrastructure as Code (IaC) in one paragraph

IaC means describing infrastructure in **text files** that you store in Git, review, test and deploy automatically, instead of clicking in a console. Benefits: **repeatable** (same result every time), **versioned** (who changed what and when), **reviewable** (pull requests), **fast** (create/destroy whole environments), and **documented** (the template *is* the documentation).

## 1.2 CloudFormation vocabulary ⭐

| Term | Meaning | In this lab |
|---|---|---|
| **Template** | A YAML/JSON file describing resources | `01-base.yaml` |
| **Stack** | One deployed instance of a template; all its resources are created, updated and deleted **together** | `int378-p3` |
| **Resource** | One AWS object in the template (`AWS::EC2::Instance`) | VPC, subnet, EC2, bucket... |
| **Logical ID** | The name inside the template (`WebServer`) | |
| **Physical ID** | The real AWS ID created (`i-0abc...`) | |
| **Parameters** | Values you supply at deploy time (instance size, bucket name) | `InstanceType`, `ArtifactBucketName` |
| **Outputs** | Values the stack exports (URL, IDs) | `WebsiteUrl` |
| **Intrinsic functions** | Built-in functions: `!Ref`, `!Sub`, `!GetAtt`, `!Select`, `!GetAZs`, `Fn::Base64` | used throughout |
| **Pseudo parameters** | AWS-provided values: `AWS::StackName`, `AWS::Region`, `AWS::AccountId` | in user data |
| **Change set** | A **preview** of what an update would do (Add / Modify / Remove, and whether replacement happens) | Part D |
| **Rollback** | If creation/update fails, CloudFormation **automatically reverts** to the last good state | Part E |
| **Drift** | Real resources changed outside CloudFormation (manual console edits) | Part F |
| **Stack policy** | JSON that blocks updates to chosen resources | Part G |
| **DeletionPolicy / UpdateReplacePolicy** | What happens to a resource (and its data) when it's deleted or replaced: `Delete`, `Retain`, `Snapshot` | Part G |

## 1.3 Stack status lifecycle ⭐ (read the Events tab with these in mind)

```
CREATE:   CREATE_IN_PROGRESS → CREATE_COMPLETE                          (success)
          CREATE_IN_PROGRESS → CREATE_FAILED → ROLLBACK_IN_PROGRESS → ROLLBACK_COMPLETE      (failure: everything removed; the stack can ONLY be deleted now)
UPDATE:   UPDATE_IN_PROGRESS → UPDATE_COMPLETE_CLEANUP_IN_PROGRESS → UPDATE_COMPLETE         (success)
          UPDATE_IN_PROGRESS → UPDATE_FAILED → UPDATE_ROLLBACK_IN_PROGRESS → UPDATE_ROLLBACK_COMPLETE   (failure: back to the previous good state; you CAN update again)
          UPDATE_ROLLBACK_FAILED   (rollback itself failed: fix the cause, then continue-update-rollback)
DELETE:   DELETE_IN_PROGRESS → DELETE_COMPLETE      (DELETE_FAILED if something blocks, e.g. a non-empty S3 bucket)
```

## 1.4 How updates affect resources: the three behaviors ⭐⭐⭐

| Behavior | Meaning | Examples |
|---|---|---|
| **No interruption** | Changed in place; the resource keeps running | EC2 **tags**, S3 **versioning**, security group rules |
| **Some interruptions** | Changed in place but the resource may be **stopped/restarted** (brief downtime; public IP may change) | EC2 **InstanceType**, EC2 **UserData** |
| **Replacement** | CloudFormation creates a **new** resource, switches over, then deletes the **old** one (new physical ID; **data is not copied!**) | S3 **BucketName**, EC2 **ImageId**, **SubnetId**, SG **GroupDescription** |

The docs for each resource property state "Update requires: No interruption / Some interruptions / Replacement". **Always preview with a change set** before updating anything important.

---

# 🅰️ PART A — PREPARE

```bash
aws sts get-caller-identity                       # confirm account/identity
export AWS_REGION=ap-south-1                      # PowerShell: $env:AWS_REGION="ap-south-1"
unzip P03_code.zip && cd code
pip install cfn-lint                              # optional: the linter used to check the templates
cfn-lint cloudformation/01-base.yaml              # prints nothing when the template is valid
```

Pick your **globally unique bucket name** and keep it handy (for example `int378-p3-yourname-4821`).

---

# 🅱️ PART B — THE TEMPLATE (VERSION 1), EXPLAINED LINE BY LINE

Open `cloudformation/01-base.yaml`. The file has four main sections: **Parameters**, **Resources**, **Outputs** (plus the header). It is shown in six pieces with explanations.

## B.1 Header and parameters

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: >
  INT378 Practical 3 - version 1: a VPC with a public subnet, a security group, one EC2 web server (Nginx) and one S3 bucket.

Parameters:
  ProjectName:
    Type: String
    Default: int378-p3
    Description: Prefix used in resource names and tags
  InstanceType:
    Type: String
    Default: t3.micro
    AllowedValues: [t3.micro, t3.small]
    Description: EC2 instance size
  LatestAmiId:
    Type: AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>
    Default: /aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id
    Description: Latest Ubuntu 24.04 AMI (resolved from a public SSM parameter)
  AllowedHttpCidr:
    Type: String
    Default: 0.0.0.0/0
    AllowedPattern: '^(\d{1,3}\.){3}\d{1,3}/\d{1,2}$'
    ConstraintDescription: must be a CIDR such as 203.0.113.10/32
    Description: Who may open the website (HTTP)
  ArtifactBucketName:
    Type: String
    Description: Globally unique S3 bucket name (lowercase letters, digits, hyphens), e.g. int378-p3-yourname-4821
    AllowedPattern: '^[a-z0-9][a-z0-9-]{2,61}[a-z0-9]$'
```

| Line | Explanation |
|---|---|
| `AWSTemplateFormatVersion: "2010-09-09"` | The only valid format version (always write it) |
| `Description` | Shown in the console; `>` is YAML "folded text" |
| `Parameters:` | Inputs asked at deploy time, so one template serves many environments |
| `ProjectName` (`Type: String`, `Default`) | Name prefix used for tags/names |
| `InstanceType` with `AllowedValues` | A **validated list**: only `t3.micro` or `t3.small` accepted (prevents expensive mistakes) |
| `LatestAmiId` with type `AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>` | A **special type**: you pass an SSM parameter *name* and CloudFormation fetches the current value (the newest Ubuntu AMI ID **for the region you deploy to**). No hard-coded AMI IDs (they differ per region and become outdated) |
| `AllowedHttpCidr` with `AllowedPattern` regex | Must look like `a.b.c.d/nn`; `ConstraintDescription` is the error message if it doesn't |
| `ArtifactBucketName` with `AllowedPattern` | Enforces S3 naming rules: lowercase letters, digits, hyphens, 4-63 characters |

## B.2 Networking resources

```yaml
Resources:
  VPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: 10.20.0.0/16
      EnableDnsSupport: true
      EnableDnsHostnames: true
      Tags:
        - { Key: Name, Value: !Sub "${ProjectName}-vpc" }
        - { Key: Project, Value: !Ref ProjectName }

  InternetGateway:
    Type: AWS::EC2::InternetGateway
    Properties:
      Tags: [ { Key: Name, Value: !Sub "${ProjectName}-igw" } ]

  GatewayAttachment:
    Type: AWS::EC2::VPCGatewayAttachment
    Properties:
      VpcId: !Ref VPC
      InternetGatewayId: !Ref InternetGateway

  PublicSubnet:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      CidrBlock: 10.20.1.0/24
      AvailabilityZone: !Select [0, !GetAZs ""]
      MapPublicIpOnLaunch: true
      Tags: [ { Key: Name, Value: !Sub "${ProjectName}-public-subnet" } ]

  PublicRouteTable:
    Type: AWS::EC2::RouteTable
    Properties:
      VpcId: !Ref VPC
      Tags: [ { Key: Name, Value: !Sub "${ProjectName}-public-rt" } ]

  PublicRoute:
    Type: AWS::EC2::Route
    DependsOn: GatewayAttachment
    Properties:
      RouteTableId: !Ref PublicRouteTable
      DestinationCidrBlock: 0.0.0.0/0
      GatewayId: !Ref InternetGateway

  SubnetRouteAssociation:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref PublicSubnet
      RouteTableId: !Ref PublicRouteTable
```

| Line | Explanation |
|---|---|
| `Resources:` | The core section: every key is a **logical ID** you choose (`VPC`, `PublicSubnet`...) |
| `Type: AWS::EC2::VPC` | The resource type (`service::group::name`) |
| `Properties:` | Settings for that resource (the CloudFormation reference documents each property) |
| `CidrBlock: 10.20.0.0/16` | The VPC's private address range (we use 10.20.x.x to avoid clashing with Practical 1's 10.0.x.x) |
| `EnableDnsSupport/Hostnames: true` | DNS inside the VPC and public DNS names for instances |
| `Tags: - { Key: Name, Value: !Sub "${ProjectName}-vpc" }` | **`!Sub`** substitutes `${ProjectName}` with the parameter value (e.g. `int378-p3-vpc`). `!Ref ProjectName` returns the parameter value itself |
| `GatewayAttachment` | An IGW does nothing until **attached** to the VPC |
| `!Ref VPC` | **`!Ref` on a resource returns its main ID** (here the VPC ID) and also creates an implicit dependency, so CloudFormation creates the VPC first |
| `AvailabilityZone: !Select [0, !GetAZs ""]` | `!GetAZs ""` = list of AZs in the current region; `!Select [0, ...]` picks the first. Keeps the template region-independent |
| `MapPublicIpOnLaunch: true` | Instances in this subnet get a public IP |
| `PublicRoute` + `DestinationCidrBlock: 0.0.0.0/0` + `GatewayId: !Ref InternetGateway` | The route that makes the subnet public |
| `DependsOn: GatewayAttachment` | **Explicit dependency**: a route to an IGW can only be created after the IGW is attached (CloudFormation cannot infer this one) |
| `SubnetRouteAssociation` | Links the route table to the subnet |

## B.3 Security group and the web server

```yaml
  WebSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Allow HTTP to the web server
      VpcId: !Ref VPC
      SecurityGroupIngress:
        - { IpProtocol: tcp, FromPort: 80, ToPort: 80, CidrIp: !Ref AllowedHttpCidr, Description: HTTP }
      Tags: [ { Key: Name, Value: !Sub "${ProjectName}-web-sg" } ]

  WebServer:
    Type: AWS::EC2::Instance
    DependsOn: PublicRoute
    Properties:
      ImageId: !Ref LatestAmiId
      InstanceType: !Ref InstanceType
      SubnetId: !Ref PublicSubnet
      SecurityGroupIds: [ !Ref WebSecurityGroup ]
      MetadataOptions:
        HttpTokens: required
        HttpEndpoint: enabled
      UserData:
        Fn::Base64: !Sub |
          #!/bin/bash
          set -eux
          apt-get update -y
          DEBIAN_FRONTEND=noninteractive apt-get install -y nginx
          cat > /var/www/html/index.html <<'HTML'
          <h1>Hello from CloudFormation!</h1>
          <p>Stack: ${AWS::StackName} | Region: ${AWS::Region} | Template version: 1</p>
          HTML
          systemctl enable --now nginx
      Tags:
        - { Key: Name, Value: !Sub "${ProjectName}-web" }
        - { Key: Project, Value: !Ref ProjectName }
        - { Key: Version, Value: v1 }
```

| Line | Explanation |
|---|---|
| `GroupDescription` | Required text. **Changing it later forces replacement** of the security group (a nice replacement demo) |
| `SecurityGroupIngress` list | Inbound rules; here only HTTP 80 from the parameter CIDR (no SSH: nothing to log in with; use Session Manager if you must) |
| `ImageId: !Ref LatestAmiId` | The AMI resolved from SSM |
| `InstanceType: !Ref InstanceType` | From the parameter (you will change it in the update) |
| `SecurityGroupIds: [ !Ref WebSecurityGroup ]` | `!Ref` on a security group returns its **ID** |
| `MetadataOptions: HttpTokens: required` | IMDSv2 only (security best practice) |
| `UserData: Fn::Base64: !Sub \|` | Script run at first boot. EC2 needs user data **Base64-encoded**; `!Sub` fills `${AWS::StackName}` and `${AWS::Region}` (pseudo parameters). The `\|` keeps line breaks |
| `<<'HTML' ... HTML` | Shell here-document writing the page; note the quotes prevent the shell from expanding things, but CloudFormation has already substituted `${AWS::...}` before the script runs |
| `Tags ... Version: v1` | We will change this to `v2` in the update (a **No interruption** change) |
| `DependsOn: PublicRoute` | Don't boot the instance until the subnet has internet access (apt needs it) |

## B.4 S3 bucket and outputs

```yaml
  ArtifactBucket:
    Type: AWS::S3::Bucket
    DeletionPolicy: Delete
    Properties:
      BucketName: !Ref ArtifactBucketName
      PublicAccessBlockConfiguration:
        BlockPublicAcls: true
        BlockPublicPolicy: true
        IgnorePublicAcls: true
        RestrictPublicBuckets: true
      BucketEncryption:
        ServerSideEncryptionConfiguration:
          - ServerSideEncryptionByDefault: { SSEAlgorithm: AES256 }
      Tags: [ { Key: Project, Value: !Ref ProjectName } ]

Outputs:
  VpcId:
    Description: VPC id
    Value: !Ref VPC
  InstanceId:
    Description: EC2 instance id
    Value: !Ref WebServer
  WebsiteUrl:
    Description: Open this URL in a browser (wait 2-3 minutes after creation)
    Value: !Sub "http://${WebServer.PublicIp}/"
  BucketName:
    Description: S3 bucket created by the stack
    Value: !Ref ArtifactBucket
```

| Line | Explanation |
|---|---|
| `DeletionPolicy: Delete` | What happens when the stack is deleted (default for most resources; use `Retain` to keep data, `Snapshot` for volumes/databases) |
| `BucketName: !Ref ArtifactBucketName` | Naming the bucket explicitly lets you see **replacement** when it changes (production templates often let CloudFormation generate names) |
| `PublicAccessBlockConfiguration` (4 flags) | Blocks all public access (Unit V best practice) |
| `BucketEncryption ... AES256` | Default encryption at rest |
| `Outputs:` | Values shown after creation. `!Ref WebServer` = instance ID; **`!GetAtt`/`${WebServer.PublicIp}`** reads an **attribute** of a resource (its public IP) |
| `!Sub "http://${WebServer.PublicIp}/"` | Builds the URL; `${Logical.Attribute}` inside `!Sub` is shorthand for `!GetAtt` |

## B.5 Key intrinsic functions: cheat sheet ⭐

| Function | Use | Example |
|---|---|---|
| `!Ref` | Parameter value, or the main ID of a resource | `!Ref VPC` |
| `!GetAtt` | An attribute of a resource | `!GetAtt WebServer.PublicIp` |
| `!Sub` | String with `${...}` substitutions | `!Sub "${ProjectName}-vpc"` |
| `!Select`, `!GetAZs`, `!Split`, `!Join` | List/string helpers | `!Select [0, !GetAZs ""]` |
| `Fn::Base64` | Encode user data | `Fn::Base64: !Sub \|` |
| `!If`, `!Equals`, `Conditions` | Conditional resources/values | create something only in `prod` |
| `!FindInMap`, `Mappings` | Lookup tables | AMI per region (older style) |
| `!ImportValue` / `Export` | Share outputs between stacks | cross-stack references |

## B.6 Validate before you deploy ✅

```bash
cfn-lint cloudformation/01-base.yaml                                         # static checks (best practice, errors in properties)
aws cloudformation validate-template --template-body file://cloudformation/01-base.yaml    # syntax + parameters list (online check)
```

`validate-template` only checks **syntax**; it cannot know if a bucket name is taken or an AMI exists. That's what **change sets** and the stack's own **rollback** are for.

---

# 🅲 PART C — DEPLOY VERSION 1

## C.1 Console method

1. **CloudFormation → Stacks → Create stack → With new resources (standard).**
2. **Prerequisite - Prepare template:** *Choose an existing template*. **Specify template:** *Upload a template file* → **Choose file** `01-base.yaml` → **Next**.
3. **Specify stack details:** Stack name `int378-p3`. Fill **Parameters**: leave `ProjectName`, `InstanceType=t3.micro`, `LatestAmiId` (default SSM path), `AllowedHttpCidr` (`0.0.0.0/0` is fine for a public demo page), and set **ArtifactBucketName** to your unique name. → **Next**.
4. **Configure stack options:**
   - **Tags:** `Project=int378-p3`, `Owner=<you>` (propagate to all resources).
   - **Permissions:** leave empty (uses your permissions).
   - **Stack failure options:** keep **"Roll back all stack resources"** (default).
   - Termination protection: *Deactivated* for now (you will try it in Part G).
   → **Next**.
5. **Review** → **Submit.**
6. Watch the **Events** tab refresh: each resource goes `CREATE_IN_PROGRESS → CREATE_COMPLETE`. Order follows dependencies (VPC → IGW → subnet → ... → EC2). Wait for the stack status **CREATE_COMPLETE** (2-4 minutes).
7. Inspect the tabs: **Resources** (logical → physical IDs), **Outputs** (`WebsiteUrl`), **Parameters**, **Template**, **Stack info**.

📸 **Screenshot 1:** Events tab with CREATE_COMPLETE; **Screenshot 2:** Resources tab; **Screenshot 3:** Outputs.

## C.2 CLI method (`scripts/01_deploy.sh`)

```bash
ARTIFACT_BUCKET=int378-p3-yourname-4821 ./scripts/01_deploy.sh
```

```bash
#!/usr/bin/env bash
# Practical 3 - validate the template, create the stack, wait, print the outputs.
# Usage: ARTIFACT_BUCKET=int378-p3-yourname-4821 ./01_deploy.sh        (bucket name must be globally unique, lowercase)
set -euo pipefail
HERE="$(cd "$(dirname "$0")" && pwd)"
export AWS_DEFAULT_REGION="${AWS_REGION:-ap-south-1}"
STACK="${STACK:-int378-p3}"
TEMPLATE="${TEMPLATE:-$HERE/../cloudformation/01-base.yaml}"
BUCKET="${ARTIFACT_BUCKET:-int378-p3-$(whoami | tr '[:upper:]_' '[:lower:]-' | cut -c1-12)-$RANDOM}"
AMI_PARAM_VALUE="${AMI_PARAM_VALUE:-/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id}"

echo ">> 1/4 Validating template (syntax only): $TEMPLATE"
aws cloudformation validate-template --template-body "file://$TEMPLATE" --query 'Parameters[].ParameterKey' --output text

echo ">> 2/4 Creating stack $STACK (bucket $BUCKET)"
aws cloudformation create-stack --stack-name "$STACK" --template-body "file://$TEMPLATE" \
  --parameters ParameterKey=ProjectName,ParameterValue=int378-p3 \
               ParameterKey=InstanceType,ParameterValue=t3.micro \
               ParameterKey=LatestAmiId,ParameterValue="$AMI_PARAM_VALUE" \
               ParameterKey=AllowedHttpCidr,ParameterValue=0.0.0.0/0 \
               ParameterKey=ArtifactBucketName,ParameterValue="$BUCKET" \
  --tags Key=Project,Value=int378-p3 Key=Owner,Value=student \
  --on-failure ROLLBACK >/dev/null

echo ">> 3/4 Waiting for CREATE_COMPLETE (usually 2-4 minutes)"
aws cloudformation wait stack-create-complete --stack-name "$STACK"

echo ">> 4/4 Stack status and outputs"
aws cloudformation describe-stacks --stack-name "$STACK" --query 'Stacks[0].StackStatus' --output text
aws cloudformation describe-stacks --stack-name "$STACK" --query 'Stacks[0].Outputs[].[OutputKey,OutputValue]' --output table
echo "$BUCKET" > "$HERE/.p3-bucket"
```

| Line | Explanation |
|---|---|
| `STACK`, `TEMPLATE`, `BUCKET`, `AMI_PARAM_VALUE` | Defaults you can override with environment variables; `BUCKET` falls back to `int378-p3-<username>-<random>` (lowercased) |
| `aws cloudformation validate-template --query 'Parameters[].ParameterKey'` | Syntax check; prints the parameter names it found |
| `create-stack --template-body file://...` | Sends the template (up to 51,200 bytes inline; larger templates go via S3 `--template-url`) |
| `--parameters ParameterKey=...,ParameterValue=...` | Supplies each parameter |
| `--tags` | Tags applied to the stack and propagated to its resources |
| `--on-failure ROLLBACK` | If creation fails, roll everything back (other values: `DO_NOTHING` to keep failed resources for debugging, `DELETE`) |
| `aws cloudformation wait stack-create-complete` | Polls until success (or exits with an error if creation fails/rolls back) |
| `describe-stacks --query 'Stacks[0].Outputs[]...'` | Prints the outputs table |
| `echo "$BUCKET" > .p3-bucket` | Remembers the bucket name |

Another one-command alternative: `aws cloudformation deploy --template-file cloudformation/01-base.yaml --stack-name int378-p3 --parameter-overrides ArtifactBucketName=<name> --tags Project=int378-p3` (**create or update**, using a change set automatically).

## C.3 Verify version 1 ✅

```bash
aws cloudformation describe-stacks --stack-name int378-p3 --query 'Stacks[0].Outputs' --output table
curl -s http://<PublicIp-from-WebsiteUrl>/                     # wait 2-3 minutes after CREATE_COMPLETE (user data installs Nginx)
# expected: <h1>Hello from CloudFormation!</h1><p>Stack: int378-p3 | Region: ap-south-1 | Template version: 1</p>
aws cloudformation list-stack-resources --stack-name int378-p3 --query 'StackResourceSummaries[].[LogicalResourceId,ResourceType,PhysicalResourceId,ResourceStatus]' --output table
aws ec2 describe-instances --filters Name=tag:Version,Values=v1 --query 'Reservations[].Instances[].[InstanceId,InstanceType,PublicIpAddress]' --output text
```

📸 **Screenshot 4:** the website in the browser ("Hello from CloudFormation ... Template version: 1"). **Note down** the instance ID, instance type and public IP (you will compare after the update).

---

# 🅳 PART D — UPDATE THE STACK SAFELY WITH CHANGE SETS ⭐⭐⭐

> **Golden rule:** never update a stack blindly. Create a **change set**, read what it would do, and only then **execute** it.

## D.1 What changes in version 2 (`02-update.yaml`)

Compare the files (`diff` or any compare tool). Version 2 contains exactly these changes:

| # | Change in the template | CloudFormation behavior |
|---|---|---|
| 1 | `Version` tag `v1 → v2` on the instance | **No interruption** |
| 2 | UserData text `Template version: 1 → 2` | **Some interruptions** (instance stop/start; user data does **not** re-run, so the web page text does not change) |
| 3 | S3 `VersioningConfiguration: Status: Enabled` | **No interruption** |
| 4 | **New** resource `WebElasticIp` (`AWS::EC2::EIP`) attached to the instance | **Add** |
| 5 | Output `WebsiteUrl` now uses the Elastic IP; new output `StablePublicIp` | Output change |
| 6 | **Parameter** `InstanceType` changed to `t3.small` (at update time) | **Some interruptions** |

The new resource block (everything else is unchanged):

```yaml
  WebElasticIp:
    Type: AWS::EC2::EIP
    DependsOn: GatewayAttachment
    Properties:
      Domain: vpc
      InstanceId: !Ref WebServer
      Tags: [ { Key: Name, Value: !Sub "${ProjectName}-eip" } ]
```

| Line | Explanation |
|---|---|
| `Type: AWS::EC2::EIP` | An Elastic IP: a **static public IPv4** that stays with you even if the instance stops/starts |
| `Domain: vpc` | Allocate it for use in a VPC |
| `InstanceId: !Ref WebServer` | Attach to the web server |
| `DependsOn: GatewayAttachment` | The IGW must be attached before an EIP can be associated |

## D.2 Create a change set (console)

1. **CloudFormation → Stacks → `int378-p3` → Update stack → Create a change set** (or "Make a direct update" - **do not** choose that).
2. **Replace existing template → Upload a template file → `02-update.yaml`** → Next.
3. **Parameters:** set **InstanceType = `t3.small`**; keep everything else (including the same `ArtifactBucketName`) → Next → Next → on the review page note **"Preview change set"** → name it `cs-v2` → **Create change set.**
4. The change-set page opens. Read the **Changes** table.

**Expected change set (typical):**

| Action | Logical ID | Resource type | Replacement |
|---|---|---|---|
| **Add** | `WebElasticIp` | `AWS::EC2::EIP` | - |
| **Modify** | `WebServer` | `AWS::EC2::Instance` | **False** (and the *Details* list shows the changed properties: `InstanceType` and `UserData` (**Some interruptions**) and `Tags` (**No interruption**)) |
| **Modify** | `ArtifactBucket` | `AWS::S3::Bucket` | **False** (VersioningConfiguration: **No interruption**) |

📸 **Screenshot 5:** the change set table with Action and Replacement columns.

> ✅ **How to read it:** *Replacement = False* means no resource gets destroyed. If you ever see **Replacement = True** on a resource holding data (database, bucket, volume), **stop and think** before executing.

## D.3 Create the same change set from the CLI (`scripts/02_changeset.sh`)

```bash
./scripts/02_changeset.sh cloudformation/02-update.yaml cs-v2 preview InstanceType=t3.small
```

```bash
#!/usr/bin/env bash
# Practical 3 - preview an update with a CHANGE SET, then optionally execute it.
# Usage: ./02_changeset.sh <template-file> <change-set-name> [execute] [Key=Value ...parameter overrides]
#   ./02_changeset.sh ../cloudformation/02-update.yaml cs-v2 preview InstanceType=t3.small
#   ./02_changeset.sh ../cloudformation/02-update.yaml cs-v2 execute InstanceType=t3.small
set -euo pipefail
export AWS_DEFAULT_REGION="${AWS_REGION:-ap-south-1}"
STACK="${STACK:-int378-p3}"
TEMPLATE="${1:?template file}"; CSNAME="${2:?change set name}"; MODE="${3:-preview}"; shift 3 || true

# Build the parameter list: every parameter keeps its previous value unless overridden on the command line
PARAMS=()
for KEY in ProjectName InstanceType LatestAmiId AllowedHttpCidr ArtifactBucketName; do
  VALUE=""
  for OVERRIDE in "$@"; do [ "${OVERRIDE%%=*}" = "$KEY" ] && VALUE="${OVERRIDE#*=}"; done
  if [ -n "$VALUE" ]; then PARAMS+=("ParameterKey=$KEY,ParameterValue=$VALUE"); else PARAMS+=("ParameterKey=$KEY,UsePreviousValue=true"); fi
done

echo ">> Creating change set $CSNAME for stack $STACK from $TEMPLATE"
aws cloudformation create-change-set --stack-name "$STACK" --change-set-name "$CSNAME" --change-set-type UPDATE \
  --template-body "file://$TEMPLATE" --parameters "${PARAMS[@]}" >/dev/null
aws cloudformation wait change-set-create-complete --stack-name "$STACK" --change-set-name "$CSNAME" 2>/dev/null || true

STATUS=$(aws cloudformation describe-change-set --stack-name "$STACK" --change-set-name "$CSNAME" --query Status --output text)
if [ "$STATUS" = "FAILED" ]; then
  aws cloudformation describe-change-set --stack-name "$STACK" --change-set-name "$CSNAME" --query StatusReason --output text
  aws cloudformation delete-change-set --stack-name "$STACK" --change-set-name "$CSNAME"
  echo ">> Nothing to change (or the change set failed)."; exit 0
fi

echo ">> PREVIEW of what CloudFormation WOULD do (nothing has changed yet):"
aws cloudformation describe-change-set --stack-name "$STACK" --change-set-name "$CSNAME" \
  --query 'Changes[].ResourceChange.[Action,LogicalResourceId,ResourceType,Replacement]' --output table

if [ "$MODE" = "execute" ]; then
  echo ">> Executing change set"
  aws cloudformation execute-change-set --stack-name "$STACK" --change-set-name "$CSNAME"
  aws cloudformation wait stack-update-complete --stack-name "$STACK"
  aws cloudformation describe-stacks --stack-name "$STACK" --query 'Stacks[0].StackStatus' --output text
else
  echo ">> Preview only. To apply: re-run with 'execute', or: aws cloudformation execute-change-set --stack-name $STACK --change-set-name $CSNAME"
  echo ">> To discard:               aws cloudformation delete-change-set --stack-name $STACK --change-set-name $CSNAME"
fi
```

| Line | Explanation |
|---|---|
| `TEMPLATE="${1:?...}" CSNAME=... MODE=... shift 3` | Positional arguments: template, change set name, `preview`/`execute`; `shift 3` leaves the remaining arguments as parameter overrides |
| `for KEY in ... UsePreviousValue=true` | For an **update**, every parameter must be provided: either a new value or `UsePreviousValue=true` (keep what the stack has now) |
| `create-change-set --change-set-type UPDATE` | Computes the diff between the **current stack** and the **new template/parameters** without changing anything |
| `wait change-set-create-complete` | Wait until the preview is ready (`|| true` because the wait command errors on a "no changes" failure) |
| `Status` check `FAILED` | A change set fails with *"The submitted information didn't contain changes"* when nothing differs; the script cleans up |
| `describe-change-set --query 'Changes[].ResourceChange.[Action,LogicalResourceId,ResourceType,Replacement]'` | Prints the preview table |
| `execute-change-set` + `wait stack-update-complete` | Applies it and waits |

Inspect details of one change (which property causes the interruption):

```bash
aws cloudformation describe-change-set --stack-name int378-p3 --change-set-name cs-v2 \
  --query 'Changes[?ResourceChange.LogicalResourceId==`WebServer`].ResourceChange.Details[].[Target.Attribute,Target.Name,Target.RequiresRecreation]' --output table
# RequiresRecreation: Never = no replacement ; Conditionally/Always = may/will replace
```

## D.4 Execute the change set and observe the update ⭐

Console: change-set page → **Execute change set** (keep *Roll back on failure*) → watch **Events**. CLI: `./scripts/02_changeset.sh cloudformation/02-update.yaml cs-v2b execute InstanceType=t3.small` (a new change-set name is needed if you already created `cs-v2`; or use `aws cloudformation execute-change-set --stack-name int378-p3 --change-set-name cs-v2`).

**What you will see in the Events (order may vary):**

```
UPDATE_IN_PROGRESS  (stack)
UPDATE_IN_PROGRESS  WebServer            ← instance is stopped, resized, started (the "Some interruptions" part: about 1-2 minutes of downtime)
UPDATE_COMPLETE     WebServer
UPDATE_IN_PROGRESS  ArtifactBucket       ← versioning enabled in place
CREATE_IN_PROGRESS  WebElasticIp  →  CREATE_COMPLETE    ← the new Elastic IP is created and associated
UPDATE_COMPLETE_CLEANUP_IN_PROGRESS → UPDATE_COMPLETE (stack)
```

## D.5 Verify version 2 ✅

```bash
aws cloudformation describe-stacks --stack-name int378-p3 --query 'Stacks[0].[StackStatus,Parameters[?ParameterKey==`InstanceType`].ParameterValue]' --output text
aws cloudformation describe-stacks --stack-name int378-p3 --query 'Stacks[0].Outputs[].[OutputKey,OutputValue]' --output table     # WebsiteUrl now uses the Elastic IP
aws ec2 describe-instances --filters Name=tag:Version,Values=v2 --query 'Reservations[].Instances[].[InstanceId,InstanceType,PublicIpAddress]' --output text
aws s3api get-bucket-versioning --bucket <your-bucket>        # {"Status": "Enabled"}
curl -s http://<StablePublicIp>/                              # the page still works (text still says version 1: user data did not re-run, as explained)
```

**Compare with your notes from C.3:** same **instance ID** (updated in place, not replaced) · instance type `t3.micro → t3.small` · **public IP changed once** (stop/start), and now it is a **static Elastic IP** · tag `Version=v2` · bucket versioning enabled.

📸 **Screenshots 6-7:** Events during the update; the updated Parameters/Outputs and the EC2 console showing `t3.small` and tag `Version=v2`.

> **Concept check:** why did the instance ID stay the same? Because none of the changed properties **requires replacement**. Which properties would have replaced it? `ImageId`, `SubnetId`, `KeyName`... (see the resource's documentation: "Update requires: Replacement").

## D.6 A replacement example (look, don't execute blindly!) ⭐⭐

Create another change set **changing only the bucket-name parameter** (use the CLI so nothing is applied):

```bash
./scripts/02_changeset.sh cloudformation/02-update.yaml cs-replace preview ArtifactBucketName=int378-p3-yourname-9999
```

Expected preview:

| Action | Logical ID | Replacement |
|---|---|---|
| **Modify** | `ArtifactBucket` | **True** |

**What would happen if you executed it:** CloudFormation **creates a new bucket first**, updates references, then **deletes the old bucket** (an old bucket with objects cannot be deleted → update would fail on cleanup, or data would be lost). **Data is never copied automatically.** This is exactly why you read the change set. To protect data: use `UpdateReplacePolicy: Retain/Snapshot` and avoid explicit names on stateful resources. **Discard** the change set:

```bash
aws cloudformation delete-change-set --stack-name int378-p3 --change-set-name cs-replace
```

📸 **Screenshot 8:** the change set with **Replacement = True** (before discarding it).

## D.7 Update behaviors cheat table ⭐

| Resource property (examples) | Update requires |
|---|---|
| EC2 `Tags` | No interruption |
| EC2 `InstanceType`, `UserData`, `KeyName`? (`KeyName` = replacement), `SecurityGroupIds` (VPC) | Some interruptions / Replacement / No interruption (check docs) |
| EC2 `ImageId`, `SubnetId` | **Replacement** |
| S3 `BucketName` | **Replacement** |
| S3 `VersioningConfiguration` | No interruption |
| Security group `GroupDescription`, `VpcId` | **Replacement** |
| RDS `DBInstanceClass` | Some interruptions; `Engine`/`DBInstanceIdentifier` often Replacement |

(Always verify in the **AWS resource and property types reference**; the change set shows the truth for your exact change.)

---

# 🅴 PART E — ROLLBACK ⭐⭐⭐

## E.1 Automatic rollback: break the stack on purpose

Version 3 (`03-bad-update.yaml`) is version 2 **plus** this block:

```yaml
  RollbackDemoInstance:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: ami-0123456789abcdef0          # this AMI id does not exist -> EC2 refuses -> CloudFormation rolls the whole update back
      InstanceType: t3.micro
      SubnetId: !Ref PublicSubnet
      Tags: [ { Key: Name, Value: rollback-demo } ]
```

`cfn-lint` and `validate-template` accept it (syntax is fine); only AWS knows the AMI doesn't exist, at **execution** time.

**Steps:**

1. Create a change set from `03-bad-update.yaml` (parameters unchanged, `InstanceType=t3.small` as it is now):
   `./scripts/02_changeset.sh cloudformation/03-bad-update.yaml cs-bad preview InstanceType=t3.small`
   → preview shows **Add `RollbackDemoInstance`**. (A change set **cannot** predict this failure: it only shows intended changes.)
2. Execute it: `aws cloudformation execute-change-set --stack-name int378-p3 --change-set-name cs-bad`
3. Watch **Events** (console) or run `./scripts/03_show_failures.sh`.

**Expected event sequence:**

```
UPDATE_IN_PROGRESS               (stack)
CREATE_IN_PROGRESS               RollbackDemoInstance
CREATE_FAILED                    RollbackDemoInstance   ← Status reason: "The image id '[ami-0123456789abcdef0]' does not exist (Service: Ec2, Status Code: 400, ...)"
UPDATE_ROLLBACK_IN_PROGRESS      (stack)   ← "The following resource(s) failed to create: [RollbackDemoInstance]. Rollback requested by user."
DELETE_COMPLETE / UPDATE_COMPLETE for the other resources being restored
UPDATE_ROLLBACK_COMPLETE_CLEANUP_IN_PROGRESS
UPDATE_ROLLBACK_COMPLETE         (stack)   ← back to version 2, still running
```

**Verify the stack is safe and unchanged:**

```bash
aws cloudformation describe-stacks --stack-name int378-p3 --query 'Stacks[0].StackStatus' --output text      # UPDATE_ROLLBACK_COMPLETE
aws cloudformation list-stack-resources --stack-name int378-p3 --query "StackResourceSummaries[?LogicalResourceId=='RollbackDemoInstance']"   # [] : the broken resource is gone
curl -s http://<StablePublicIp>/                                                                             # the website still works
```

The failure details are in the **Events** tab: look for the row with **CREATE_FAILED** and read **Status reason**.

`scripts/03_show_failures.sh` prints them:

```bash
#!/usr/bin/env bash
# Practical 3 - after a failed create/update, show WHICH resource failed and WHY (the "events" timeline).
set -euo pipefail
export AWS_DEFAULT_REGION="${AWS_REGION:-ap-south-1}"
STACK="${STACK:-int378-p3}"
echo ">> Current stack status:"
aws cloudformation describe-stacks --stack-name "$STACK" --query 'Stacks[0].[StackStatus,StackStatusReason]' --output text
echo ">> Failed events (newest first):"
aws cloudformation describe-stack-events --stack-name "$STACK" \
  --query "StackEvents[?contains(ResourceStatus,'FAILED')].[Timestamp,LogicalResourceId,ResourceStatus,ResourceStatusReason]" --output table
echo ">> Last 15 events:"
aws cloudformation describe-stack-events --stack-name "$STACK" --max-items 15 \
  --query 'StackEvents[].[Timestamp,LogicalResourceId,ResourceStatus]' --output table
```

| Line | Explanation |
|---|---|
| `describe-stacks --query 'Stacks[0].[StackStatus,StackStatusReason]'` | Overall state and reason text |
| `describe-stack-events --query "StackEvents[?contains(ResourceStatus,'FAILED')]..."` | JMESPath filter: only events whose status contains `FAILED`, showing time, resource, status and the **reason** |
| `--max-items 15` | Only the 15 newest events (events are newest first) |

📸 **Screenshots 9-10:** the CREATE_FAILED event with its reason; the final `UPDATE_ROLLBACK_COMPLETE`.

## E.2 Other rollback situations and tools ⭐

| Situation | What to do |
|---|---|
| **Create fails** (`ROLLBACK_COMPLETE`) | CloudFormation deleted everything it created. The stack object remains and **can only be deleted** (`delete-stack`). Fix the template, create again. For debugging use `--on-failure DO_NOTHING` / console "Preserve successfully provisioned resources" to keep failed resources for inspection (clean up manually afterwards) |
| **Update fails** (`UPDATE_ROLLBACK_COMPLETE`) | Previous state restored; the stack can be updated again |
| **Rollback itself fails** (`UPDATE_ROLLBACK_FAILED`) | Typically a resource was changed manually or a dependency blocks restoration. Fix the cause, then `aws cloudformation continue-update-rollback --stack-name X` (optionally `--resources-to-skip LogicalId`) |
| **You want to undo a SUCCESSFUL update** | There is no "undo" button: **update again with the previous template/parameters** (a manual rollback). Keep templates in Git so every version is recoverable |
| **Automatic rollback on alarms** | In *Rollback configuration* add CloudWatch alarms (**rollback triggers**): if an alarm fires during the update (and monitoring time, up to 180 min) CloudFormation rolls back |
| **Cancel an update in progress** | `aws cloudformation cancel-update-stack --stack-name X` (rolls back) |

## E.3 Manual rollback exercise (undo the instance resize)

Pretend `t3.small` was a bad decision. Roll the parameter back:

```bash
./scripts/02_changeset.sh cloudformation/02-update.yaml cs-back preview InstanceType=t3.micro
aws cloudformation execute-change-set --stack-name int378-p3 --change-set-name cs-back
aws cloudformation wait stack-update-complete --stack-name int378-p3
aws ec2 describe-instances --filters Name=tag:Version,Values=v2 --query 'Reservations[].Instances[].InstanceType' --output text   # t3.micro
```

(The Elastic IP and the bucket versioning stay, because they are part of template v2. Note S3 **versioning cannot be fully disabled**, only suspended: another reason to preview changes.)

---

# 🅵 PART F — DRIFT DETECTION ⭐

> **Drift** = a resource's real configuration differs from the template (someone changed it manually). CloudFormation can detect it; it **cannot** automatically undo it.

## F.1 Create drift on purpose

1. EC2 console → **Security Groups** → the one named `int378-p3-web-sg` → **Edit inbound rules → Add rule**: Custom TCP, port **8080**, source `0.0.0.0/0` → Save. (This is a manual change the template doesn't know about.)
2. Optionally also change an instance tag value manually.

## F.2 Detect drift

Console: Stack → **Stack actions → Detect drift** → wait → **View drift results** → resource `WebSecurityGroup` is **MODIFIED**; click **View drift details** to see **Expected vs Actual** (the extra 8080 rule). CLI: `./scripts/04_drift.sh`:

```bash
#!/usr/bin/env bash
# Practical 3 - drift detection: compare the REAL resources with what the template says.
# Make a manual change first (e.g. add an inbound rule to the security group in the console), then run this.
set -euo pipefail
export AWS_DEFAULT_REGION="${AWS_REGION:-ap-south-1}"
STACK="${STACK:-int378-p3}"
ID=$(aws cloudformation detect-stack-drift --stack-name "$STACK" --query StackDriftDetectionId --output text)
echo ">> Drift detection started: $ID"
for i in $(seq 1 30); do
  S=$(aws cloudformation describe-stack-drift-detection-status --stack-drift-detection-id "$ID" --query DetectionStatus --output text)
  [ "$S" = "DETECTION_COMPLETE" ] && break; sleep 5
done
aws cloudformation describe-stack-drift-detection-status --stack-drift-detection-id "$ID" --query '[StackDriftStatus,DriftedStackResourceCount]' --output text
echo ">> Resources with drift:"
aws cloudformation describe-stack-resource-drifts --stack-name "$STACK" --stack-resource-drift-status-filters MODIFIED DELETED \
  --query 'StackResourceDrifts[].[LogicalResourceId,StackResourceDriftStatus]' --output table
echo ">> Property differences for a resource:  aws cloudformation describe-stack-resource-drifts --stack-name $STACK --query 'StackResourceDrifts[?StackResourceDriftStatus==\`MODIFIED\`].PropertyDifferences'"
```

| Line | Explanation |
|---|---|
| `detect-stack-drift` | Starts an asynchronous drift check and returns an ID |
| `for ... describe-stack-drift-detection-status` | Polls every 5 s (max 150 s) until `DETECTION_COMPLETE` |
| `[StackDriftStatus,DriftedStackResourceCount]` | `DRIFTED` / `IN_SYNC` and how many resources differ |
| `describe-stack-resource-drifts --stack-resource-drift-status-filters MODIFIED DELETED` | Lists only changed or missing resources |

Expected: `DRIFTED 1` and `WebSecurityGroup MODIFIED`. **Fix drift** by (a) removing the manual change, or (b) updating the template to include it, or (c) a stack update that re-applies the template (this overwrites the manual change for the properties it manages). **Policy:** make changes through the template only.

📸 **Screenshot 11:** the drift result with expected vs actual.

---

# 🅶 PART G — PROTECTION FEATURES

## G.1 Termination protection

```bash
aws cloudformation update-termination-protection --stack-name int378-p3 --enable-termination-protection
aws cloudformation delete-stack --stack-name int378-p3          # fails: "cannot be deleted while TerminationProtection is enabled"
aws cloudformation update-termination-protection --stack-name int378-p3 --no-enable-termination-protection   # switch off again before cleanup
```

## G.2 Stack policy (block dangerous updates)

`stack-policy.json`:

```json
{
  "Statement": [
    { "Effect": "Allow", "Action": "Update:*", "Principal": "*", "Resource": "*" },
    { "Effect": "Deny",  "Action": ["Update:Replace", "Update:Delete"], "Principal": "*", "Resource": "LogicalResourceId/WebServer" }
  ]
}
```

```bash
aws cloudformation set-stack-policy --stack-name int378-p3 --stack-policy-body file://stack-policy.json
```

| Part | Explanation |
|---|---|
| First statement | Allows updates in general |
| Second statement | **Denies** replacing or deleting `WebServer` (an update that would replace the instance now fails) |
| `Resource: LogicalResourceId/WebServer` | Targets one logical resource |

(To override once: `update-stack ... --stack-policy-during-update-body file://allow-all.json`.)

## G.3 DeletionPolicy and UpdateReplacePolicy

```yaml
  ArtifactBucket:
    Type: AWS::S3::Bucket
    DeletionPolicy: Retain          # keep the bucket if the stack is deleted
    UpdateReplacePolicy: Retain     # keep the OLD bucket if an update replaces it
```

Values: `Delete` (default for most), `Retain` (keep resource), `Snapshot` (take a snapshot of volumes/DBs/ElastiCache before deleting). Use for **stateful** resources.

---

# 🅷 PART H — CLOUDFORMATION VS TERRAFORM: THE SAME INFRASTRUCTURE IN BOTH ⭐⭐⭐

## H.1 The Terraform version (folder `terraform-equivalent/`)

Four files: `versions.tf`, `variables.tf`, `main.tf`, `outputs.tf` (syntax-checked). The key part is `main.tf`:

```hcl
data "aws_ssm_parameter" "ubuntu_ami" {
  name = "/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id"
}

data "aws_availability_zones" "available" {
  state = "available"
}

resource "aws_vpc" "main" {
  cidr_block           = "10.30.0.0/16"
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = {
    Name    = "${var.project_name}-vpc"
    Project = var.project_name
  }
}

resource "aws_internet_gateway" "igw" {
  vpc_id = aws_vpc.main.id
  tags   = { Name = "${var.project_name}-igw" }
}

resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.30.1.0/24"
  availability_zone       = data.aws_availability_zones.available.names[0]
  map_public_ip_on_launch = true
  tags                    = { Name = "${var.project_name}-public-subnet" }
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.igw.id
  }

  tags = { Name = "${var.project_name}-public-rt" }
}

resource "aws_route_table_association" "public" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public.id
}

resource "aws_security_group" "web" {
  name        = "${var.project_name}-web-sg"
  description = "Allow HTTP to the web server"
  vpc_id      = aws_vpc.main.id

  ingress {
    description = "HTTP"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = [var.allowed_http_cidr]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = { Name = "${var.project_name}-web-sg" }
}

resource "aws_instance" "web" {
  ami                    = data.aws_ssm_parameter.ubuntu_ami.value
  instance_type          = var.instance_type
  subnet_id              = aws_subnet.public.id
  vpc_security_group_ids = [aws_security_group.web.id]

  metadata_options {
    http_tokens   = "required"
    http_endpoint = "enabled"
  }

  user_data = <<-EOT
    #!/bin/bash
    set -eux
    apt-get update -y
    DEBIAN_FRONTEND=noninteractive apt-get install -y nginx
    echo "<h1>Hello from Terraform!</h1><p>Project: ${var.project_name} | Region: ${var.region}</p>" > /var/www/html/index.html
    systemctl enable --now nginx
  EOT

  depends_on = [aws_route_table_association.public]

  tags = {
    Name    = "${var.project_name}-web"
    Project = var.project_name
    Version = "v1"
  }
}

resource "aws_s3_bucket" "artifacts" {
  bucket = var.artifact_bucket_name
  tags   = { Project = var.project_name }
}

resource "aws_s3_bucket_public_access_block" "artifacts" {
  bucket                  = aws_s3_bucket.artifacts.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_server_side_encryption_configuration" "artifacts" {
  bucket = aws_s3_bucket.artifacts.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}
```

`variables.tf` defines `region`, `project_name`, `instance_type` (with a `validation` block like `AllowedValues`), `allowed_http_cidr`, and `artifact_bucket_name` (no default: you must provide it). `outputs.tf` prints `vpc_id`, `instance_id`, `website_url`, `bucket_name`.

## H.2 Side-by-side mapping ⭐

| Idea | CloudFormation (`01-base.yaml`) | Terraform (`main.tf`) |
|---|---|---|
| Inputs | `Parameters:` (+ `AllowedValues`, `AllowedPattern`) | `variable` blocks (+ `validation`) |
| Look up latest AMI | Parameter type `AWS::SSM::Parameter::Value<...>` | `data "aws_ssm_parameter"` |
| A resource | `Type: AWS::EC2::VPC` under `Resources:` | `resource "aws_vpc" "main" { ... }` |
| Reference another resource's ID | `!Ref VPC` | `aws_vpc.main.id` |
| Read an attribute | `!GetAtt WebServer.PublicIp` / `${WebServer.PublicIp}` | `aws_instance.web.public_ip` |
| String interpolation | `!Sub "${ProjectName}-vpc"` | `"${var.project_name}-vpc"` |
| Explicit dependency | `DependsOn:` | `depends_on = [...]` |
| Implicit dependency | Via `!Ref` / `!GetAtt` | Via attribute references |
| Region-independent AZ | `!Select [0, !GetAZs ""]` | `data.aws_availability_zones...names[0]` |
| Outputs | `Outputs:` | `output` blocks |
| Tags | `Tags: - {Key, Value}` list | `tags = { Key = "Value" }` map |
| S3 bucket settings | Inline properties on `AWS::S3::Bucket` | Separate resources (`aws_s3_bucket_public_access_block`, `..._encryption_configuration`) in AWS provider v4+ |
| Deletion/replace protection | `DeletionPolicy`, `UpdateReplacePolicy`, stack policy | `lifecycle { prevent_destroy = true }` |

## H.3 Workflow mapping (commands) ⭐

| Task | CloudFormation | Terraform |
|---|---|---|
| Check syntax | `cfn-lint`, `aws cloudformation validate-template` | `terraform fmt -check`, `terraform validate` |
| Initialize | (none) | `terraform init` (downloads providers) |
| Preview changes | **Change set** (`create-change-set`) | `terraform plan` |
| Apply | `create-stack` / `execute-change-set` / `deploy` | `terraform apply` |
| Where is state? | **Managed by AWS** inside the stack (you never see a state file) | **Your state file** (`terraform.tfstate`; use a remote backend, S3 + locking: Practical 5) |
| Failure handling | **Automatic rollback** to the last good state | **No automatic rollback:** already-created resources remain; fix and re-apply (or destroy) |
| Detect drift | `detect-stack-drift` | `terraform plan` (refreshes state) / `terraform plan -refresh-only` |
| Destroy | `delete-stack` | `terraform destroy` |
| Import existing resource | Resource import in change sets / IaC generator | `terraform import` / `import` blocks |

Terraform quick run (needs Terraform or OpenTofu and AWS credentials; costs the same as the CloudFormation stack):

```bash
cd terraform-equivalent
terraform init                                         # download the AWS provider
terraform fmt -check && terraform validate             # format + validate
terraform plan  -var 'artifact_bucket_name=int378-p3-tf-yourname-4821'    # preview (like a change set)
terraform apply -var 'artifact_bucket_name=int378-p3-tf-yourname-4821'    # type yes
terraform output website_url                           # open it in the browser
# update: change instance_type in a variable and run plan again → "~ aws_instance.web will be updated in-place"
terraform destroy -var 'artifact_bucket_name=int378-p3-tf-yourname-4821'  # clean up
```

(Practical 5 teaches Terraform properly with state and backends. Not run in this manual's test environment.)

## H.4 Comparison table ⭐⭐⭐ (exam answer)

| Aspect | AWS CloudFormation | Terraform |
|---|---|---|
| Vendor / scope | AWS-only (first-party) | Multi-cloud + SaaS (thousands of providers); HashiCorp (IBM); OpenTofu is the open-source fork |
| Language | YAML/JSON (declarative, limited logic: conditions, mappings, loops via `Fn::ForEach`/macros) | HCL (declarative with expressions, `for_each`, `count`, functions, modules) |
| State | AWS stores it (stack) | You manage it (local/remote backend) |
| Preview | Change sets | `terraform plan` (easier to read, always available) |
| Rollback | **Automatic** on failure | Manual (re-apply/destroy) |
| New AWS features | Often day-one (first-party) | Provider updates (usually fast, sometimes delayed) |
| Drift detection | Built-in | `plan`/refresh-only, third-party tools |
| Modularity | Nested stacks, modules (registry), StackSets for multi-account/region | Modules (registry), workspaces |
| Learning curve | Verbose YAML but integrated in AWS console | Cleaner HCL; must learn state/backends |
| Cost | Free (pay for resources) | Free CLI; paid HCP Terraform/Enterprise; OpenTofu free |
| Best when | AWS-only, want managed state/rollback, org already standardized | Multi-cloud/hybrid, reusable modules, rich ecosystem |
| Related options | AWS CDK (code → CloudFormation), SAM, Pulumi, Crossplane | OpenTofu, Terragrunt, CDKTF (archived Dec 2025) |

## H.5 Your own comparison exercise ✍️

| Observation | CloudFormation | Terraform |
|---|---|---|
| Lines of code (count) | | |
| Time to create (minutes) | | |
| How did you preview an update? | | |
| What happened when something failed? | | |
| Where did you look for error messages? | | |
| Where is the "state"? | | |
| Which was easier for you, and why? | | |

---

# 🅸 PART I — VERIFY, TROUBLESHOOT, CLEAN UP, REPORT

## I.1 Verification checklist (syllabus mapping)

| # | Requirement | Proof | ✔ |
|---|---|---|---|
| 1 | Design a CloudFormation template | `01-base.yaml` explained (parameters, resources, outputs) | ☐ |
| 2 | Deploy it | CREATE_COMPLETE + website reachable | ☐ |
| 3 | Update stack after modifying the template | `02-update.yaml` executed: same instance, new size/tag/EIP/versioning | ☐ |
| 4 | Validate stack changes | Change set preview (Add/Modify, Replacement True/False) + `cfn-lint` + `validate-template` | ☐ |
| 5 | Perform rollback if required | `03-bad-update.yaml` → UPDATE_ROLLBACK_COMPLETE + manual rollback (parameter) | ☐ |
| 6 | Compare IaC with Terraform | Section H tables + (optionally) Terraform run + exercise H.5 | ☐ |

## I.2 Troubleshooting table 🛠️

| Symptom / error | Cause | Fix |
|---|---|---|
| `Template format error: YAML not well-formed` | Indentation/colon/quote mistake (tabs!) | Run `cfn-lint`; use 2 spaces; quote strings with `{}` or `:`, e.g. `Path: "/tasks/{id}"` |
| `Parameters: [X] must have values` | Missing parameter | Provide it or add a `Default` |
| `Parameter validation failed ... does not match AllowedPattern` | Bucket name has uppercase/underscore, CIDR malformed | Follow the pattern shown in the error |
| `CREATE_FAILED ... Bucket name already exists` (`AlreadyExists`) | S3 names are **global** | Choose a more unique name |
| `Parameter ... of type AWS::SSM::Parameter::Value<...> not found` | Wrong SSM path or region lacks the parameter | Use the exact Canonical path; deploy in a supported region |
| `ROLLBACK_COMPLETE` stack won't update | Failed creation leaves an empty stack | `delete-stack`, fix, create again |
| `No updates are to be performed` / change set status FAILED "didn't contain changes" | Template and parameters identical | Make a real change |
| `Requires capabilities : [CAPABILITY_IAM]` | Template creates IAM resources | Add `--capabilities CAPABILITY_IAM` (or `CAPABILITY_NAMED_IAM`) |
| `InvalidAMIID.NotFound` / `image id does not exist` | AMI from another region or invalid ID | Use the SSM parameter type (region-aware) |
| `Unsupported instance type / not eligible` | Type not available in region/AZ | Choose another type (`t3.micro`/`t2.micro`) |
| `DELETE_FAILED: The bucket you tried to delete is not empty` | Objects/versions inside | Empty it (`aws s3 rm ... --recursive`; for versioned buckets delete versions too) then delete the stack again |
| `DELETE_FAILED ... DependencyViolation` (SG/subnet/VPC) | A manually created resource (e.g., extra ENI, instance) uses it | Delete the dependent resource, retry delete |
| `UPDATE_ROLLBACK_FAILED` | Rollback blocked (manual changes/permissions) | Fix cause; `continue-update-rollback` |
| `Stack ... does not exist` | Wrong region/name | Set `AWS_REGION`; `aws cloudformation list-stacks` |
| `AccessDenied` / `UnauthorizedOperation` | Missing IAM permission | Grant the specific actions (CloudFormation uses YOUR permissions unless a service role is set) |
| Website not loading | User data still running; SG/CIDR; wrong IP after update | Wait 3 minutes; check `AllowedHttpCidr`; use the EIP; `curl` from the instance via Session Manager; read `/var/log/cloud-init-output.log` |
| Change set shows **Replacement True** unexpectedly | A replacement-only property changed (e.g., `GroupDescription`, `SubnetId`, `ImageId`, resource name) | Reconsider; keep old value or accept replacement knowingly |

## I.3 Cleanup 🧹 (MANDATORY)

```bash
# if termination protection is on: aws cloudformation update-termination-protection --stack-name int378-p3 --no-enable-termination-protection
./scripts/99_delete.sh
```

```bash
#!/usr/bin/env bash
# Practical 3 - delete the stack (CloudFormation deletes every resource it created, in the right order).
set -euo pipefail
export AWS_DEFAULT_REGION="${AWS_REGION:-ap-south-1}"
STACK="${STACK:-int378-p3}"
HERE="$(cd "$(dirname "$0")" && pwd)"
BUCKET=$(aws cloudformation describe-stacks --stack-name "$STACK" --query "Stacks[0].Outputs[?OutputKey=='BucketName'].OutputValue" --output text 2>/dev/null || true)
if [ -n "$BUCKET" ] && [ "$BUCKET" != "None" ]; then
  echo ">> Emptying bucket $BUCKET first (CloudFormation cannot delete a non-empty bucket)"
  aws s3 rm "s3://$BUCKET" --recursive >/dev/null 2>&1 || true
fi
echo ">> Deleting stack $STACK"
aws cloudformation delete-stack --stack-name "$STACK"
aws cloudformation wait stack-delete-complete --stack-name "$STACK"
rm -f "$HERE/.p3-bucket"
echo ">> Stack deleted. Check EC2 > Elastic IPs and S3 for leftovers."
```

| Line | Explanation |
|---|---|
| `describe-stacks --query "...Outputs[?OutputKey=='BucketName'].OutputValue"` | Reads the bucket name from the outputs |
| `aws s3 rm ... --recursive` | A bucket must be **empty** for CloudFormation to delete it (versioned buckets may also need old versions removed) |
| `delete-stack` + `wait stack-delete-complete` | Deletes all stack resources in reverse dependency order and waits |

Also: delete any change sets you left, and if you ran Terraform: `terraform destroy`. **Verify:** CloudFormation shows no `int378-p3` stack; EC2 has no running instance or unattached Elastic IP; the bucket is gone; tomorrow's billing shows no new charges.

## I.4 Evidence checklist 📸

```
☐ 1 Stack create events (CREATE_COMPLETE)   ☐ 2 Resources tab   ☐ 3 Outputs tab   ☐ 4 Website v1 in browser
☐ 5 Change set preview (Add/Modify, Replacement False)         ☐ 6 Update events (instance stop/start, EIP created)    ☐ 7 After-update proof (same instance ID, t3.small, tag v2, Elastic IP, bucket versioning)
☐ 8 Replacement=True change set (discarded)                    ☐ 9 CREATE_FAILED event with reason  ☐ 10 UPDATE_ROLLBACK_COMPLETE + website still working
☐ 11 Drift detection result (expected vs actual)               ☐ 12 Terraform comparison (tables + optional plan/apply output)   ☐ 13 Cleanup proof
```

## I.5 Report template ✍️

```
Title: Practical 3 - Infrastructure as Code with AWS CloudFormation (and comparison with Terraform)
Aim: (syllabus line)      Requirements: AWS account, AWS CLI, cfn-lint, (Terraform), code bundle
Theory: IaC, CloudFormation concepts (template, stack, parameters, intrinsic functions, outputs, change sets, rollback, drift, policies), update behaviors
Architecture diagram: Section 0.1       Procedure: Parts C-G with commands and screenshots
Template explanation: Section B (line-by-line summary)
Observations: change set tables, update/rollback event logs, drift result
Comparison: tables H.2-H.4 and exercise H.5       Result/Conclusion: IaC gives repeatable, reviewable, safe changes; change sets prevent surprises; rollback protects stacks
Precautions: unique bucket names, review replacements, cleanup
```

## I.6 Viva questions 🎯

**Q1. What is a CloudFormation stack?** A deployed instance of a template: all its resources are created, updated and deleted together as one unit.

**Q2. Parameters vs Outputs vs Resources?** Inputs supplied at deploy time; values the stack exposes after deployment; the AWS objects to create.

**Q3. Difference between `!Ref`, `!GetAtt` and `!Sub`?** `!Ref` returns a parameter value or a resource's main ID; `!GetAtt` reads a resource attribute (e.g. PublicIp); `!Sub` substitutes variables into a string.

**Q4. What is a change set and why use it?** A preview of the exact Add/Modify/Remove actions and whether replacement occurs, so you can review risk before executing an update.

**Q5. Explain "No interruption", "Some interruptions" and "Replacement".** In-place change without downtime; in-place with possible stop/restart; create-new-then-delete-old with a new physical ID (data not copied).

**Q6. How does CloudFormation roll back?** On failure it automatically reverts to the last good state (`ROLLBACK_COMPLETE` after failed creation, `UPDATE_ROLLBACK_COMPLETE` after failed update); you can also redeploy an older template manually or use rollback triggers.

**Q7. A stack is in `ROLLBACK_COMPLETE`. What can you do?** Only delete it, fix the template and create again.

**Q8. What is drift detection?** Comparing real resources with the template to find manual changes; it reports but doesn't automatically fix them.

**Q9. How do you protect a database or bucket from accidental deletion/replacement?** `DeletionPolicy`/`UpdateReplacePolicy` (`Retain`/`Snapshot`), stack policy, termination protection, and reviewing change sets.

**Q10. Why use the SSM parameter type for the AMI?** It always resolves the newest AMI for the deployment region, avoiding hard-coded, region-specific and outdated AMI IDs.

**Q11. CloudFormation vs Terraform: state and rollback?** CloudFormation stores state in AWS and rolls back automatically; Terraform keeps a state file you manage and has no automatic rollback.

**Q12. When would you choose Terraform over CloudFormation?** Multi-cloud/hybrid environments, richer language features and modules, a large provider ecosystem, or when teams already use it.

**Q13. What does `DependsOn` do and when is it needed?** It forces creation order when CloudFormation can't infer a dependency (e.g., a route to an Internet Gateway after the gateway attachment).

**Q14. What is the difference between `validate-template` and a change set?** Validation checks syntax only; a change set compares against the live stack and shows the intended changes (but still can't foresee runtime errors such as nonexistent AMIs).

**Q15. How would you automate this in CI/CD?** Lint (`cfn-lint`) and policy-check (cfn-guard/Checkov) in the pipeline, create a change set for review, execute on approval, and tag stacks (Units III, V).

---

## ✅ QUICK COMMAND CHEAT SHEET

```bash
cfn-lint template.yaml ; aws cloudformation validate-template --template-body file://template.yaml
aws cloudformation create-stack --stack-name S --template-body file://t.yaml --parameters ParameterKey=K,ParameterValue=V --capabilities CAPABILITY_NAMED_IAM
aws cloudformation deploy --template-file t.yaml --stack-name S --parameter-overrides K=V          # create-or-update with an automatic change set
aws cloudformation create-change-set --stack-name S --change-set-name C --change-set-type UPDATE --template-body file://t.yaml --parameters ...
aws cloudformation describe-change-set --stack-name S --change-set-name C ; aws cloudformation execute-change-set ... ; aws cloudformation delete-change-set ...
aws cloudformation describe-stack-events --stack-name S ; aws cloudformation describe-stacks --stack-name S
aws cloudformation detect-stack-drift --stack-name S ; aws cloudformation continue-update-rollback --stack-name S ; aws cloudformation delete-stack --stack-name S
```

**🫡 PRACTICAL 3 COMPLETE.** Next manual: **Practical 4: Docker (build, run, expose ports, push to Docker Hub, pull on another system, lifecycle operations).**
