# 🧪 PRACTICAL 1 — LAUNCH AN EC2 INSTANCE, CONFIGURE VPC NETWORKING AND SECURITY GROUPS, CONNECT VIA SSH/RDP, INSTALL A WEB SERVER (APACHE/NGINX), DEPLOY A WEB APPLICATION AND VERIFY IT ON THE PUBLIC IP

> **Syllabus line:** *Launch an EC2 instance, configure VPC networking and security groups, connect remotely using SSH/RDP, install and configure a web server (Apache/Nginx), deploy a simple web application, and verify accessibility using the public IP address.*
>
> **Course:** INT378 · **Unit:** I (Advanced Cloud Infrastructure and Services) · **Difficulty:** Beginner · **Time:** 90-120 minutes · **Cost:** near zero (see Section 0.3)

---

## 📌 HOW TO USE THIS MANUAL

```
1. Read Section 0 (what you will build, cost, prerequisites) and Section 1 (concepts, only what you need).
2. Do PART A (account safety) → PART B (console method, step by step) → PART C (Apache alternative) → PART D (Windows + RDP, optional) →
   PART E (automate everything with scripts) → PART F (verify, troubleshoot, clean up).
3. Every code file is shown IN FULL with a LINE-BY-LINE explanation, so you know what you are typing and why.
4. Take the screenshots listed in the "Evidence checklist" as you go. Write your report with the template at the end.
5. ALWAYS finish with the CLEANUP section so you are not charged.
```

**What was tested for this manual ✅:** the Nginx configuration, the Flask/Gunicorn app and the static page were run together on Ubuntu with Nginx 1.24 (the version Ubuntu 24.04 ships); every URL listed in Section B.11 was fetched and returned the shown results; the three AWS CLI scripts (`01_create_vpc.sh`, `02_launch_ec2.sh`, `99_cleanup.sh`) were run end to end against a local AWS emulator and created/deleted all resources correctly. **Not tested ⚠️:** the AWS console screens (they change often), the Apache and Windows/IIS parts, and real-instance timing. Console screen names may look slightly different on your account.

---

# 0️⃣ OVERVIEW

## 0.1 What you will build

```
                      INTERNET
                         │
                  ┌──────▼───────┐
                  │ Internet     │  (IGW: the door between your VPC and the internet)
                  │ Gateway      │
                  └──────┬───────┘
┌────────────────────────▼──────────────────────────────────────────────┐
│  VPC  10.0.0.0/16   (your private virtual network, Region ap-south-1)   │
│   ┌──────────────────────────────────────────────────────────────┐    │
│   │ Public Subnet 10.0.1.0/24 (AZ ap-south-1a)                    │    │
│   │   Route table: 10.0.0.0/16 → local ; 0.0.0.0/0 → IGW           │    │
│   │   ┌────────────────────────────────────────────────────────┐  │    │
│   │   │ EC2 instance (Ubuntu 24.04, t3.micro) + public IPv4      │  │    │
│   │   │  Security Group: SSH 22 from MY IP only, HTTP 80 from all │  │    │
│   │   │  Nginx :80 ── static page "/"                             │  │    │
│   │   │      └── reverse proxy "/app/" ──▶ Gunicorn :5000 ──▶ Flask│  │    │
│   │   └────────────────────────────────────────────────────────┘  │    │
│   └──────────────────────────────────────────────────────────────┘    │
└───────────────────────────────────────────────────────────────────────┘
You (laptop) ──SSH :22──▶ instance          Anyone ──HTTP :80──▶ http://<PUBLIC_IP>/
```

## 0.2 Learning outcomes

After this practical you can: (1) create a VPC with a public subnet, internet gateway and route table; (2) write security-group rules that follow least privilege; (3) launch and connect to a Linux (and optionally Windows) EC2 instance; (4) install and configure Nginx (or Apache); (5) deploy a Python web app behind a reverse proxy as a systemd service; (6) verify and troubleshoot public access; (7) automate the same steps with the AWS CLI and user data; (8) clean up all resources.

## 0.3 Cost and free-tier notes 💰

```
• AWS accounts created on/after 15 July 2025 get a Free Plan (about $200 of credits, usable for 6 months) or a Paid Plan; older accounts have the 12-month free tier
  (750 hours/month of t2/t3.micro). Check Billing → Free Tier in YOUR account. Terms change: always read the current page.
• Things that can cost money even for a "tiny" lab: the instance running (t3.micro ≈ a few cents/hour outside free usage), the 8 GB EBS volume, a PUBLIC IPv4 address
  (≈ $0.005/hour each), a NAT Gateway (NOT used here), Elastic IPs left unattached, and data transfer out.
• STOP vs TERMINATE: Stop = pay for the EBS volume only, public IP changes when you start again. Terminate = instance and (by default) its volume are deleted.
• Create a "Zero spend" Budget first (Part A.3). Clean up at the end (Part F).
```

## 0.4 Prerequisites

| Need | Details |
|---|---|
| AWS account | With MFA on the root user; an IAM admin user/SSO for daily work (Unit V Part 3) |
| Browser | AWS Management Console |
| SSH client | **Windows 10/11:** PowerShell/Command Prompt has `ssh` built in (or PuTTY). **macOS/Linux:** Terminal |
| Optional | AWS CLI v2 (`aws --version`) for Part E; `curl` |
| Text editor | VS Code/Notepad++/nano |
| Your public IP | Search "what is my IP" or `curl https://checkip.amazonaws.com` |

---

# 1️⃣ CONCEPTS YOU NEED (SHORT AND SIMPLE)

| Term | Plain-English meaning | In this lab |
|---|---|---|
| **Region** | A geographic area with several data centers | `ap-south-1` (Mumbai) |
| **Availability Zone (AZ)** | One data center group inside a region | `ap-south-1a` |
| **VPC** | Your own private network inside AWS | `10.0.0.0/16` (65,536 addresses) |
| **CIDR** | Notation for an IP range: `10.0.1.0/24` = 256 addresses (251 usable in AWS) | Subnet range |
| **Subnet** | A slice of the VPC in ONE AZ. "Public" means its route table sends internet traffic to an IGW | `10.0.1.0/24` |
| **Internet Gateway (IGW)** | The door that connects a VPC to the internet | Attached to the VPC |
| **Route table** | Rules saying where traffic goes. `0.0.0.0/0 → IGW` makes a subnet public | Associated with the subnet |
| **Security Group (SG)** | A **stateful firewall** on the instance; only **allow** rules; everything not allowed is denied | SSH from my IP, HTTP from anywhere |
| **Stateful** | If a request is allowed in, the reply is allowed out automatically | |
| **Key pair** | Public key stored in AWS + private key (`.pem`) you keep; used for SSH instead of a password | `int378-p1-key.pem` |
| **AMI** | A template image of the OS | Ubuntu Server 24.04 LTS |
| **Instance type** | CPU/RAM size | `t3.micro` (2 vCPU, 1 GiB RAM) |
| **EBS volume** | The instance's virtual hard disk | 8 GiB gp3 |
| **Public IPv4** | Address reachable from the internet (changes after stop/start unless you use an Elastic IP) | Shown in the console |
| **User data** | A script AWS runs once at first boot | Optional automation |
| **IMDSv2** | Secure way for software on the instance to read its own metadata (needs a token) | Required (more secure) |
| **SSH** | Encrypted remote terminal (port 22) for Linux | Connect to Ubuntu |
| **RDP** | Remote Desktop (port 3389) for Windows | Optional Part D |
| **Nginx / Apache** | Web servers that answer HTTP requests (port 80) | Nginx (main), Apache (alternative) |
| **Reverse proxy** | A web server that forwards some URLs to another app | Nginx → Gunicorn |
| **Gunicorn** | A production-grade Python server that runs Flask | `127.0.0.1:5000` |
| **systemd** | Linux service manager: starts apps at boot and restarts them if they crash | `webapp.service` |

**Why Nginx in front of Gunicorn?** Nginx is excellent at serving static files, TLS and handling many connections; Gunicorn runs your Python code. Together they are the standard, secure, production-style setup. Port 5000 is bound to `127.0.0.1` so **only Nginx can reach the app**, never the internet.

---

# 🅰️ PART A — ACCOUNT SAFETY (10 MINUTES)

## A.1 Sign in and choose a region

1. Sign in to the AWS Console. Top-right region selector → choose **Asia Pacific (Mumbai) ap-south-1** (any region works; stay in ONE region for the whole lab).
2. Remember: resources are **regional**. If you cannot see your instance later, check you are in the same region.

## A.2 Secure your login (Unit V link)

- Root user: enable **MFA** (Account name → Security credentials → Assign MFA).
- Prefer working as an **IAM user/Identity Center user with MFA** instead of root.

## A.3 Create a Zero-Spend Budget (safety net)

Console → **Billing and Cost Management → Budgets → Create budget → "Zero spend budget" template → enter your email → Create.** You are alerted as soon as you incur any charge.

---

# 🅱️ PART B — CONSOLE METHOD (STEP BY STEP)

## B.1 Create the VPC (the "VPC and more" wizard)

Console → **VPC → Your VPCs → Create VPC → "VPC and more"**. Fill:

| Field | Value | Why |
|---|---|---|
| Name tag auto-generation | `int378-p1` | Names everything `int378-p1-...` |
| IPv4 CIDR block | `10.0.0.0/16` | Private range for your network |
| IPv6 CIDR | No IPv6 CIDR block | Keep it simple |
| Tenancy | Default | Shared hardware (cheapest) |
| Number of Availability Zones | **1** | One AZ is enough for a lab |
| Number of public subnets | **1** | The web server lives here |
| Number of private subnets | **0** | Not needed |
| NAT gateways | **None** | NAT costs ≈ $33/month: avoid! |
| VPC endpoints | **None** | Not needed |
| DNS options | ☑ Enable DNS hostnames ☑ Enable DNS resolution | Gives instances public DNS names |

Click **Create VPC** and wait for the workflow to finish. The wizard created: **VPC, subnet, Internet Gateway (attached), route table with `0.0.0.0/0 → IGW`, and the association.**

📸 **Screenshot 1:** the VPC "Resource map" showing VPC → subnet → route table → internet gateway.

### Understand what was created (verify it!)

1. **VPC → Subnets**: click `int378-p1-subnet-public1-...` → note CIDR `10.0.0.0/20` (the wizard chooses its own size) and AZ. Open **Actions → Edit subnet settings** and make sure **"Enable auto-assign public IPv4 address"** is ticked (needed for a public IP).
2. **VPC → Route tables**: select the public route table → **Routes** tab → you should see:

| Destination | Target |
|---|---|
| `10.0.0.0/16` | `local` |
| `0.0.0.0/0` | `igw-xxxxxxxx` |

The second line is what makes the subnet **public**. Without it the instance cannot talk to the internet.

3. **VPC → Internet gateways**: state = **Attached** to your VPC.

> **Manual alternative (to learn each piece):** Create VPC (VPC only) → Create subnet → Create internet gateway → Attach to VPC → Create route table → Add route `0.0.0.0/0 → IGW` → Subnet associations → Associate your subnet → Enable auto-assign public IPv4 on the subnet. Part E automates exactly this with a script.

## B.2 Create the Security Group

Console → **EC2 → Network & Security → Security Groups → Create security group**.

| Field | Value |
|---|---|
| Name | `int378-p1-web-sg` |
| Description | `Practical 1 web server` |
| VPC | `int378-p1-vpc` (the one you created) |

**Inbound rules → Add rule:**

| Type | Protocol | Port | Source | Meaning |
|---|---|---|---|---|
| SSH | TCP | 22 | **My IP** (the console fills `x.x.x.x/32`) | Only YOU can log in |
| HTTP | TCP | 80 | Anywhere-IPv4 `0.0.0.0/0` | Everyone can view the website |

**Outbound rules:** keep the default (All traffic → `0.0.0.0/0`) so the server can download packages.

Click **Create security group**.

> 🔐 **Never open SSH (22) to `0.0.0.0/0`.** Bots scan the internet and attack open SSH within minutes. If your home IP changes, edit the rule (Security group → Edit inbound rules → Source → My IP).

📸 **Screenshot 2:** the inbound rules table.

## B.3 Create a key pair

Console → **EC2 → Network & Security → Key Pairs → Create key pair**.

| Field | Value |
|---|---|
| Name | `int378-p1-key` |
| Key pair type | RSA |
| Private key file format | `.pem` (OpenSSH: Linux/macOS/Windows PowerShell) or `.ppk` (PuTTY) |

The file downloads **once**. Store it safely (for example `~/.ssh/int378-p1-key.pem`). **If you lose it you cannot log in** (you would launch a new instance).

**Protect the file (required, or SSH refuses to use it):**

```bash
# macOS / Linux
mkdir -p ~/.ssh && mv ~/Downloads/int378-p1-key.pem ~/.ssh/
chmod 400 ~/.ssh/int378-p1-key.pem        # owner can read, nobody else can do anything
```

```powershell
# Windows PowerShell
icacls "$env:USERPROFILE\.ssh\int378-p1-key.pem" /inheritance:r /grant:r "$($env:USERNAME):R"
```

## B.4 Launch the EC2 instance

Console → **EC2 → Instances → Launch instances**. Go through the sections:

| Section | Field | Value | Explanation |
|---|---|---|---|
| **Name and tags** | Name | `int378-p1-web` | Label shown in the console. Add tags: `Project=int378-p1`, `Owner=<your name>` (cost allocation, Unit VI) |
| **AMI** | Quick Start | **Ubuntu** → *Ubuntu Server 24.04 LTS (HVM), SSD Volume Type*, 64-bit (x86), tagged **Free tier eligible** | The operating system |
| **Instance type** | | **t3.micro** (or `t2.micro` if shown as free-tier eligible in your region) | 2 vCPU, 1 GiB RAM: enough for the lab |
| **Key pair** | | `int378-p1-key` | How you log in |
| **Network settings** | Click **Edit** | VPC = `int378-p1-vpc`; Subnet = your public subnet; **Auto-assign public IP = Enable** | Puts the instance in YOUR VPC with an internet address |
| | Firewall | **Select existing security group** → `int378-p1-web-sg` | Uses the rules from B.2 |
| **Configure storage** | | `1 × 8 GiB gp3` (root) | Default disk (free tier allows up to 30 GB) |
| **Advanced details** | Metadata version | **V2 only (token required)** | IMDSv2: blocks a common credential-theft attack (Unit V) |
| | User data | *(leave empty for the manual path; paste `user-data.sh` for the automatic path in Part E)* | |

Check the **Summary** panel on the right, then **Launch instance**. Click the instance ID to open it.

**Wait for:** Instance state = **Running** and **Status checks = 2/2 checks passed** (about 1-2 minutes).

**Note the values** (Details tab): **Instance ID**, **Public IPv4 address**, **Public IPv4 DNS**, **Private IPv4 address**.

📸 **Screenshot 3:** instance details (state running, public IP, subnet, security group).

## B.5 Connect with SSH (Linux/macOS/Windows)

### Method 1: your terminal (recommended)

```bash
ssh -i ~/.ssh/int378-p1-key.pem ubuntu@<PUBLIC_IP>
```

Explanation of the command:

| Part | Meaning |
|---|---|
| `ssh` | Secure shell client |
| `-i ~/.ssh/int378-p1-key.pem` | **i**dentity file = your private key |
| `ubuntu` | Default login user of Ubuntu AMIs (Amazon Linux uses `ec2-user`; Debian `admin`; Windows `Administrator`) |
| `@<PUBLIC_IP>` | The instance's public address |

The first time you see `The authenticity of host ... can't be established. Are you sure you want to continue connecting (yes/no)?` → type `yes` (it stores the server's fingerprint). You should now see a prompt like:

```
ubuntu@ip-10-0-3-45:~$
```

### Method 2: PuTTY (Windows alternative)

1. Download PuTTY and PuTTYgen. If you have a `.pem`, open **PuTTYgen → Load → Save private key** (creates `.ppk`) or download the key as `.ppk` in B.3.
2. PuTTY → Host Name `ubuntu@<PUBLIC_IP>`, Port 22 → **Connection → SSH → Auth → Credentials → Private key file** = your `.ppk` → Open.

### Method 3: EC2 Instance Connect (browser, no key file)

Console → select instance → **Connect → EC2 Instance Connect → Connect.** (Needs SSH from AWS's IP ranges allowed in the security group; fine for a quick check.)

### Method 4: Session Manager (no open port 22 at all, best practice)

Needs an IAM instance profile with `AmazonSSMManagedInstanceCore` and the SSM agent (preinstalled on Ubuntu AMIs). Mentioned for awareness (Unit V Part 6).

### Quick health checks after login

```bash
whoami                 # ubuntu
hostname               # ip-10-0-3-45
cat /etc/os-release | head -3        # Ubuntu 24.04 LTS
uname -r               # kernel version
df -h /                # disk usage of the root volume (~8 GB)
free -h                # memory (~1 GB)
curl -s ifconfig.me ; echo           # your instance's public IP as seen from the internet (matches the console)
```

📸 **Screenshot 4:** successful SSH login and the commands above.

## B.6 Install Nginx

```bash
sudo apt update                # refresh the package index (list of available packages)
sudo apt install -y nginx      # install Nginx; -y answers "yes" automatically
sudo systemctl status nginx --no-pager     # should show: active (running)
nginx -v                       # nginx version: nginx/1.24.0 (Ubuntu)
```

| Command | Explanation |
|---|---|
| `sudo` | Run as administrator (root). Needed to install software |
| `apt update` | Downloads the latest package lists. Always do this first |
| `apt install -y nginx` | Installs the Nginx package, creates the `nginx`/`www-data` setup and a systemd service |
| `systemctl status nginx` | Shows whether the service runs; Ubuntu starts and enables it automatically |

**Test locally and from the internet:**

```bash
curl -I http://localhost                  # on the instance: expect HTTP/1.1 200 OK and Server: nginx/1.24.0 (Ubuntu)
```

Now open **`http://<PUBLIC_IP>/`** in your **laptop browser**: you should see **"Welcome to nginx!"**.

📸 **Screenshot 5:** "Welcome to nginx!" in the browser with the public IP in the address bar.

> If the page does not load: wait 30 s; check the instance has a **public IP**; check the SG has **port 80 from 0.0.0.0/0**; check the URL is `http://` (not `https://`); see the troubleshooting table in Part F.

## B.7 Deploy the static website

Create the files on the instance (copy-paste the whole block). `index.html` explained after the block.

```bash
sudo tee /var/www/html/index.html > /dev/null <<'EOF'
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>INT378 Practical 1 - My First Cloud Web Server</title>
  <style>
    body { font-family: Arial, sans-serif; max-width: 760px; margin: 40px auto; padding: 0 16px; line-height: 1.5; }
    h1 { color: #1f6feb; }
    code { background: #f2f2f2; padding: 2px 6px; border-radius: 4px; }
    .box { border: 1px solid #ddd; border-radius: 8px; padding: 12px 16px; margin: 16px 0; }
  </style>
</head>
<body>
  <h1>It works! 🎉</h1>
  <p>This page is served by <strong>Nginx</strong> running on my <strong>AWS EC2</strong> instance.</p>
  <div class="box">
    <p>Static page: <code>/var/www/html/index.html</code></p>
    <p>Dynamic page (Flask via Gunicorn behind Nginx): <a href="/app/">/app/</a></p>
    <p>Health check: <a href="/app/health">/app/health</a> &nbsp; JSON info: <a href="/app/api/info">/app/api/info</a></p>
  </div>
  <p>Course: INT378 &mdash; Practical 1 (EC2, VPC, Security Group, SSH, Web Server)</p>
</body>
</html>
EOF
```

**Explanation of the command:** `sudo tee /var/www/html/index.html` writes standard input to that file as root (`> /dev/null` hides tee's echo). `<<'EOF' ... EOF` is a "here-document": everything between the markers is the file content (the quotes around `'EOF'` stop the shell from changing `$` or backticks). `/var/www/html` is Nginx's default **document root**.

**`index.html` explained:**

| Part | Meaning |
|---|---|
| `<!DOCTYPE html>` | Declares an HTML5 page |
| `<meta charset="UTF-8">` | Supports all characters/emoji |
| `<meta name="viewport" ...>` | Makes the page mobile friendly |
| `<title>` | Text on the browser tab |
| `<style>` block | CSS: font, width, colors, a bordered box |
| `<h1>`, `<p>`, `<a href="/app/">` | Heading, paragraph, link to the Flask app (served on `/app/`) |

Refresh the browser: you see your own page.

## B.8 Deploy the Python (Flask) web application

### Step 1: install Python tools and create the app folder

```bash
sudo apt install -y python3-venv python3-pip       # venv = isolated Python environments
sudo mkdir -p /opt/webapp                          # application folder (/opt = optional software)
sudo chown ubuntu:ubuntu /opt/webapp               # let your user write there during setup
cd /opt/webapp
python3 -m venv venv                               # creates /opt/webapp/venv (private Python + packages)
```

### Step 2: the application code (`app.py`)

```bash
cat > /opt/webapp/app.py <<'EOF'
"""Practical 1 web application: a tiny Flask app that shows details about the EC2 instance serving it."""
import datetime
import platform
import socket
import urllib.request

from flask import Flask, jsonify

app = Flask(__name__)


def imds(path):
    """Read one value from the EC2 Instance Metadata Service using IMDSv2 (token-based). Returns 'not-on-ec2' elsewhere."""
    try:
        token_request = urllib.request.Request(
            "http://169.254.169.254/latest/api/token",
            method="PUT",
            headers={"X-aws-ec2-metadata-token-ttl-seconds": "60"},
        )
        token = urllib.request.urlopen(token_request, timeout=0.5).read().decode()
        data_request = urllib.request.Request(
            "http://169.254.169.254/latest/meta-data/" + path,
            headers={"X-aws-ec2-metadata-token": token},
        )
        return urllib.request.urlopen(data_request, timeout=0.5).read().decode()
    except Exception:
        return "not-on-ec2"


def info():
    return {
        "hostname": socket.gethostname(),
        "instance_id": imds("instance-id"),
        "instance_type": imds("instance-type"),
        "availability_zone": imds("placement/availability-zone"),
        "python": platform.python_version(),
        "server_time_utc": datetime.datetime.now(datetime.timezone.utc).isoformat(timespec="seconds"),
    }


@app.route("/")
def home():
    rows = "".join(f"<tr><td><b>{k}</b></td><td>{v}</td></tr>" for k, v in info().items())
    return (
        "<h1>Hello from Flask on EC2 &#128640;</h1>"
        "<p>Served by Gunicorn, proxied by Nginx.</p>"
        f"<table border='1' cellpadding='6'>{rows}</table>"
        "<p><a href='health'>health</a> | <a href='api/info'>api/info</a> | <a href='../'>back to static page</a></p>"
    )


@app.route("/health")
def health():
    return jsonify(status="ok")


@app.route("/api/info")
def api_info():
    return jsonify(info())


if __name__ == "__main__":
    app.run(host="127.0.0.1", port=5000)
EOF
printf 'flask==3.1.3\ngunicorn==23.0.0\n' > /opt/webapp/requirements.txt
```

**`app.py` explained line by line**

| Lines | Code | Explanation |
|---|---|---|
| 1 | `"""Practical 1 ..."""` | Docstring: documents the file |
| 2-6 | `import datetime, platform, socket, urllib.request` | Standard-library modules: time, Python version, hostname, and a simple HTTP client (no extra install) |
| 8 | `from flask import Flask, jsonify` | Flask = the web framework; `jsonify` builds JSON responses |
| 10 | `app = Flask(__name__)` | Creates the web application object; Gunicorn will run `app:app` (file `app.py`, variable `app`) |
| 13-31 | `def imds(path)` | Reads **instance metadata** from AWS's special address `169.254.169.254` (only reachable from inside the instance) |
| 15-19 | token request with `method="PUT"` and header `X-aws-ec2-metadata-token-ttl-seconds: 60` | **IMDSv2** step 1: ask for a short-lived session token |
| 20 | `urlopen(..., timeout=0.5)` | Never wait more than half a second if you are not on EC2 |
| 21-24 | data request with header `X-aws-ec2-metadata-token` | IMDSv2 step 2: use the token to read the value (e.g. `instance-id`) |
| 26-27 | `except Exception: return "not-on-ec2"` | Safe fallback so the app also runs on your laptop |
| 30-37 | `def info()` | Collects hostname, instance ID/type/AZ, Python version and current UTC time into a dictionary |
| 40-47 | `@app.route("/") def home()` | URL `/` returns an HTML page with a table built from `info()` |
| 49-51 | `@app.route("/health")` | Health check endpoint returning `{"status":"ok"}` (used by load balancers/monitoring, Unit IV) |
| 54-56 | `@app.route("/api/info")` | Same data as JSON for programs |
| 59-60 | `app.run(host="127.0.0.1", port=5000)` | Only for running directly with `python app.py`; **binds to localhost** so the internet cannot reach it. In production Gunicorn runs the app instead |

`requirements.txt` pins exact versions (reproducible builds, Unit V supply-chain practice).

### Step 3: install the dependencies

```bash
source /opt/webapp/venv/bin/activate           # use the private Python (prompt shows (venv))
pip install -r /opt/webapp/requirements.txt    # installs Flask and Gunicorn into the venv
python /opt/webapp/app.py &                    # quick test run in the background (Ctrl+C not needed: we kill it next)
sleep 2; curl -s http://127.0.0.1:5000/health  # expect {"status":"ok"}
kill %1                                        # stop the test process
deactivate                                     # leave the venv
```

### Step 4: run the app as a service (systemd)

```bash
sudo chown -R www-data:www-data /opt/webapp    # the service will run as the unprivileged web user www-data
sudo tee /etc/systemd/system/webapp.service > /dev/null <<'EOF'
[Unit]
Description=Practical 1 Flask web app (Gunicorn)
After=network.target

[Service]
User=www-data
Group=www-data
WorkingDirectory=/opt/webapp
ExecStart=/opt/webapp/venv/bin/gunicorn --workers 2 --bind 127.0.0.1:5000 app:app
Restart=on-failure
RestartSec=3
# basic hardening
NoNewPrivileges=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload                   # make systemd read the new file
sudo systemctl enable --now webapp             # enable = start at boot ; --now = start immediately
sudo systemctl status webapp --no-pager        # active (running)
curl -s http://127.0.0.1:5000/health           # {"status":"ok"}
```

**`webapp.service` explained**

| Line | Meaning |
|---|---|
| `[Unit]` section | Describes the service |
| `Description=` | Text shown by `systemctl status` |
| `After=network.target` | Start after networking is up |
| `[Service]` section | How to run it |
| `User=www-data`, `Group=www-data` | Run as an **unprivileged** user (if the app is hacked it cannot do much: Unit V least privilege) |
| `WorkingDirectory=/opt/webapp` | Current folder for the process (so `app:app` is found) |
| `ExecStart=.../gunicorn --workers 2 --bind 127.0.0.1:5000 app:app` | The command: use the venv's Gunicorn, **2 worker processes**, listen on **localhost port 5000**, load object `app` from module `app` |
| `Restart=on-failure`, `RestartSec=3` | If it crashes, systemd restarts it after 3 seconds (12-factor "disposability", Unit VI) |
| `NoNewPrivileges=true`, `PrivateTmp=true` | Security hardening: cannot gain privileges; private `/tmp` |
| `[Install]` / `WantedBy=multi-user.target` | Start at normal boot (what `enable` hooks into) |

### Step 5: configure Nginx as a reverse proxy

```bash
sudo tee /etc/nginx/sites-available/webapp > /dev/null <<'EOF'
# /etc/nginx/sites-available/webapp   (enabled by a symlink in /etc/nginx/sites-enabled/)
server {
    listen 80 default_server;
    server_name _;

    # 1) STATIC SITE: files from /var/www/html
    root /var/www/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    # 2) DYNAMIC APP: everything under /app/ is forwarded to Gunicorn listening on 127.0.0.1:5000
    location /app/ {
        proxy_pass http://127.0.0.1:5000/;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 5s;
        proxy_read_timeout    30s;
    }

    access_log /var/log/nginx/webapp_access.log;
    error_log  /var/log/nginx/webapp_error.log;
}
EOF
sudo ln -sf /etc/nginx/sites-available/webapp /etc/nginx/sites-enabled/webapp    # enable our site
sudo rm -f /etc/nginx/sites-enabled/default                                       # disable the default welcome site
sudo nginx -t                                                                     # test the configuration syntax
sudo systemctl reload nginx                                                       # apply without dropping connections
```

Expected `nginx -t` output:

```
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

**`nginx-webapp.conf` explained line by line**

| Directive | Meaning |
|---|---|
| `server { ... }` | One virtual website |
| `listen 80 default_server;` | Accept HTTP on port 80 and answer requests that don't match another site (Ubuntu's default config also listens on IPv6; we keep only IPv4 to stay simple and avoid errors on hosts without IPv6) |
| `server_name _;` | Catch-all name (we access by IP) |
| `root /var/www/html;` | Folder where static files live |
| `index index.html;` | File served for `/` |
| `location / { try_files $uri $uri/ =404; }` | For any URL: try the file, then the folder, else return **404** |
| `location /app/ { ... }` | URLs starting with `/app/` are handled differently: |
| `proxy_pass http://127.0.0.1:5000/;` | Forward the request to Gunicorn. The **trailing slash** matters: `/app/health` becomes `/health` for Flask |
| `proxy_set_header Host $host;` | Pass the original host name to the app |
| `proxy_set_header X-Real-IP $remote_addr;` | Tell the app the real client IP |
| `X-Forwarded-For`, `X-Forwarded-Proto` | Standard proxy headers (client chain, http/https) |
| `proxy_connect_timeout 5s; proxy_read_timeout 30s;` | Don't wait forever for a hung app (resilience) |
| `access_log`, `error_log` | Where requests and errors are recorded (you will read these in troubleshooting) |

## B.9 What happens when a visitor opens `http://<PUBLIC_IP>/app/health`? (trace it!)

```
1. Browser → internet → your instance's public IP (the IGW translates it to the private IP 10.0.x.x)
2. Route table (subnet) allows the path ; Security Group checks: TCP 80 from anywhere → ALLOWED
3. Nginx (listening on :80) matches  location /app/  → rewrites the path to /health → forwards to 127.0.0.1:5000
4. Gunicorn worker runs Flask route /health → returns {"status":"ok"}
5. Nginx returns the response to the browser, and writes a line in /var/log/nginx/webapp_access.log
```

## B.10 Verify on the instance (inside)

```bash
sudo ss -tlnp | grep -E ':80|:5000'       # listening sockets: nginx on 0.0.0.0:80, gunicorn on 127.0.0.1:5000
curl -s http://127.0.0.1:5000/health ; echo   # app directly: {"status":"ok"}
curl -s http://localhost/app/health ; echo    # through nginx: {"status":"ok"}
curl -sI http://localhost/ | head -3          # HTTP/1.1 200 OK ... Server: nginx/1.24.0 (Ubuntu)
sudo tail -n 5 /var/log/nginx/webapp_access.log
sudo journalctl -u webapp -n 10 --no-pager    # gunicorn/flask logs via systemd
```

## B.11 Verify from outside (accessibility on the public IP) ✅

Run from **your laptop** (not the instance) and also from your **phone using mobile data** (proves the internet can reach it):

| URL | Expected result |
|---|---|
| `http://<PUBLIC_IP>/` | Your static "It works! 🎉" page |
| `http://<PUBLIC_IP>/app/` | HTML page "Hello from Flask on EC2 🚀" with a table: hostname, **real instance ID**, instance type, AZ, Python version, time |
| `http://<PUBLIC_IP>/app/health` | `{"status":"ok"}` |
| `http://<PUBLIC_IP>/app/api/info` | JSON with the same instance details |
| `http://<PUBLIC_IP>/nope` | `404 Not Found` (served by Nginx) |

```bash
# from your laptop terminal
curl -I http://<PUBLIC_IP>/             # HTTP/1.1 200 OK ; Server: nginx/1.24.0 (Ubuntu)
curl http://<PUBLIC_IP>/app/api/info    # {"availability_zone":"ap-south-1a","hostname":"ip-10-0-...","instance_id":"i-0abc...",...}
curl -m 5 http://<PUBLIC_IP>:5000/      # should FAIL/time out: port 5000 is not exposed (good!)
nc -zv <PUBLIC_IP> 22                   # succeeds only from YOUR IP (SG rule); from another network it times out
```

On a normal (non-EC2) machine the same app prints `"instance_id": "not-on-ec2"`: that proves the values you see on EC2 come from AWS itself.

📸 **Screenshots 6-8:** static page, `/app/` page with instance ID, curl outputs from your laptop.

## B.12 Break it on purpose (to learn troubleshooting) 🛠️

Do these one at a time and restore after each. Write what you observe.

| Experiment | Command/steps | What you will see | Why |
|---|---|---|---|
| 1. Remove HTTP rule | SG → Edit inbound rules → delete port 80 | Browser **times out** (no response) | SG drops traffic silently |
| 2. Stop Nginx | `sudo systemctl stop nginx` | Browser: **connection refused** (instant) | Nothing listening on 80 |
| 3. Stop the app | `sudo systemctl stop webapp` | `/` still works, `/app/health` returns **502 Bad Gateway**; `webapp_error.log` shows `connect() failed (111: Connection refused)` | Nginx is alive but its upstream is down |
| 4. Crash recovery | `sudo pkill -f gunicorn` then wait 4 s and `curl localhost/app/health` | Works again | systemd `Restart=on-failure` restarted it |
| 5. Wrong route table | Remove `0.0.0.0/0 → IGW` route | Even SSH stops working | Subnet no longer public |
| 6. Typo in nginx config | add a random word in the file, run `sudo nginx -t` | `unknown directive` error with the line number; **do not reload** until fixed | Always test config first |

```
Quick diagnosis ladder (use it in exams and in real life):
  Can't reach?  →  1) instance running + has public IP?   2) subnet route table has IGW route?   3) security group allows the port from your IP?
                   4) service listening? (ss -tlnp)        5) host firewall? (sudo ufw status → should be inactive on EC2 Ubuntu)   6) correct URL/port/http-vs-https?
```

---

# 🅲 PART C — APACHE ALTERNATIVE (SYLLABUS SAYS "APACHE/NGINX")

> Do this **instead of** Nginx (both cannot listen on port 80 at once). Easiest: stop and disable Nginx first, or use a second fresh instance.

```bash
sudo systemctl disable --now nginx            # free port 80
sudo apt update && sudo apt install -y apache2
sudo systemctl status apache2 --no-pager      # active (running)
apache2 -v                                    # Server version: Apache/2.4.xx (Ubuntu)
```

Open `http://<PUBLIC_IP>/`: you see the **"Apache2 Ubuntu Default Page"**. The document root is `/var/www/html` (same as Nginx). Put the same `index.html` there:

```bash
sudo cp /var/www/html/index.html /tmp/index.html.bak 2>/dev/null || true
# re-create the same index.html with the here-document from Section B.7
```

**Reverse proxy to the Flask app (needs two Apache modules):**

```bash
sudo a2enmod proxy proxy_http                 # enable mod_proxy and mod_proxy_http
sudo tee /etc/apache2/sites-available/webapp.conf > /dev/null <<'EOF'
<VirtualHost *:80>
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/html

    ProxyPreserveHost On
    ProxyPass        /app/ http://127.0.0.1:5000/
    ProxyPassReverse /app/ http://127.0.0.1:5000/

    ErrorLog  ${APACHE_LOG_DIR}/webapp_error.log
    CustomLog ${APACHE_LOG_DIR}/webapp_access.log combined
</VirtualHost>
EOF
sudo a2dissite 000-default                    # disable the default site
sudo a2ensite webapp                          # enable ours
sudo apache2ctl configtest                    # Syntax OK
sudo systemctl reload apache2
```

| Apache item | Meaning (compare with Nginx) |
|---|---|
| `<VirtualHost *:80>` | Like Nginx `server { listen 80; }` |
| `DocumentRoot /var/www/html` | Like `root` |
| `ProxyPass /app/ http://127.0.0.1:5000/` | Like `proxy_pass` inside `location /app/` |
| `ProxyPassReverse` | Rewrites redirect headers coming back from the app |
| `a2enmod / a2ensite / a2dissite` | Debian/Ubuntu helper commands to enable modules/sites (like symlinks in `sites-enabled`) |
| `${APACHE_LOG_DIR}` | `/var/log/apache2` |

Verify exactly like Section B.11 (the same URLs work). **Apache vs Nginx:** Apache is process/thread-based with `.htaccess` flexibility and many modules; Nginx is event-driven, very light and fast for static content and proxying. (Not tested in this manual: verify on your instance.)

---

# 🅳 PART D — WINDOWS INSTANCE AND RDP (OPTIONAL BUT IN SYLLABUS)

> Windows instances cost more and may not be covered by the free plan: do this **only if your instructor requires RDP**, keep it short and **terminate afterwards**.

1. **Security group** `int378-p1-win-sg`: inbound **RDP TCP 3389 from My IP**, **HTTP 80 from anywhere**.
2. **Launch:** AMI **Microsoft Windows Server 2022 Base**, type **t3.medium** (or the smallest allowed), same VPC/subnet with auto-assign public IP, same key pair (used to decrypt the Administrator password).
3. **Get the password** (wait ~4 minutes after launch): Console → instance → **Connect → RDP client → Get password → upload your `.pem` → Decrypt password.** CLI alternative:

```bash
aws ec2 get-password-data --instance-id i-0abc... --priv-launch-key ~/.ssh/int378-p1-key.pem --query PasswordData --output text
```

4. **Connect with RDP:** Windows → *Remote Desktop Connection* (`mstsc`) → Computer = public IP → username `Administrator` → password from step 3. macOS: *Microsoft Remote Desktop*. Linux: Remmina/`xfreerdp /v:<IP> /u:Administrator`.
5. **Install IIS (Microsoft's web server) in PowerShell (Run as Administrator):**

```powershell
Install-WindowsFeature -Name Web-Server -IncludeManagementTools     # installs IIS
Set-Content -Path "C:\inetpub\wwwroot\index.html" -Value "<h1>Hello from IIS on EC2 (Windows)</h1>"
Get-Service W3SVC                                                   # Running
```

6. **Verify:** browser `http://<WINDOWS_PUBLIC_IP>/`. Terminate this instance when done. (Not tested here.)

| Compare | Linux (SSH) | Windows (RDP) |
|---|---|---|
| Port | 22 | 3389 |
| Login | Private key | Administrator password (decrypted with key) |
| Interface | Terminal | Desktop |
| Web server | Nginx/Apache | IIS |
| Cost | Lower | Higher (licence included) |

---

# 🅴 PART E — AUTOMATE EVERYTHING (AWS CLI SCRIPTS + USER DATA)

Everything you did by clicking can be scripted (Infrastructure as Code mindset, Unit II). Install AWS CLI v2, run `aws configure` (or use SSO) with a user that has EC2/VPC permissions, and pick your region. **Scripts live in the lab folder `scripts/`.** (Tested end-to-end against a local AWS emulator.)

## E.1 `01_create_vpc.sh` (VPC, subnet, IGW, route table)

```bash
#!/usr/bin/env bash
# Practical 1 - Step A: build a small custom VPC (public subnet + internet gateway + route table).
# Usage: ./01_create_vpc.sh            (uses the region from AWS_REGION or ap-south-1)
set -euo pipefail

export AWS_DEFAULT_REGION="${AWS_REGION:-ap-south-1}"
TAG="${PROJECT_TAG:-int378-p1}"
VPC_CIDR="10.0.0.0/16"
SUBNET_CIDR="10.0.1.0/24"
STATE_FILE="$(dirname "$0")/.p1-state.env"

echo ">> Creating VPC $VPC_CIDR in $AWS_DEFAULT_REGION"
VPC_ID=$(aws ec2 create-vpc --cidr-block "$VPC_CIDR" \
  --tag-specifications "ResourceType=vpc,Tags=[{Key=Name,Value=$TAG-vpc},{Key=Project,Value=$TAG}]" \
  --query 'Vpc.VpcId' --output text)
aws ec2 modify-vpc-attribute --vpc-id "$VPC_ID" --enable-dns-support
aws ec2 modify-vpc-attribute --vpc-id "$VPC_ID" --enable-dns-hostnames

echo ">> Creating public subnet $SUBNET_CIDR"
SUBNET_ID=$(aws ec2 create-subnet --vpc-id "$VPC_ID" --cidr-block "$SUBNET_CIDR" \
  --availability-zone "${AWS_DEFAULT_REGION}a" \
  --tag-specifications "ResourceType=subnet,Tags=[{Key=Name,Value=$TAG-public-subnet},{Key=Project,Value=$TAG}]" \
  --query 'Subnet.SubnetId' --output text)
aws ec2 modify-subnet-attribute --subnet-id "$SUBNET_ID" --map-public-ip-on-launch

echo ">> Creating and attaching Internet Gateway"
IGW_ID=$(aws ec2 create-internet-gateway \
  --tag-specifications "ResourceType=internet-gateway,Tags=[{Key=Name,Value=$TAG-igw},{Key=Project,Value=$TAG}]" \
  --query 'InternetGateway.InternetGatewayId' --output text)
aws ec2 attach-internet-gateway --internet-gateway-id "$IGW_ID" --vpc-id "$VPC_ID"

echo ">> Creating route table with default route to the Internet Gateway"
RT_ID=$(aws ec2 create-route-table --vpc-id "$VPC_ID" \
  --tag-specifications "ResourceType=route-table,Tags=[{Key=Name,Value=$TAG-public-rt},{Key=Project,Value=$TAG}]" \
  --query 'RouteTable.RouteTableId' --output text)
aws ec2 create-route --route-table-id "$RT_ID" --destination-cidr-block 0.0.0.0/0 --gateway-id "$IGW_ID" >/dev/null
aws ec2 associate-route-table --route-table-id "$RT_ID" --subnet-id "$SUBNET_ID" >/dev/null

cat > "$STATE_FILE" <<STATE
AWS_DEFAULT_REGION=$AWS_DEFAULT_REGION
TAG=$TAG
VPC_ID=$VPC_ID
SUBNET_ID=$SUBNET_ID
IGW_ID=$IGW_ID
RT_ID=$RT_ID
STATE
echo ">> Done. Saved IDs to $STATE_FILE"
cat "$STATE_FILE"
```

**Line-by-line explanation**

| Line(s) | Explanation |
|---|---|
| `#!/usr/bin/env bash` | Run with Bash |
| `set -euo pipefail` | **Safety switches:** `-e` stop on the first error, `-u` error on undefined variables, `-o pipefail` fail if any command in a pipe fails. Prevents half-created infrastructure going unnoticed |
| `export AWS_DEFAULT_REGION="${AWS_REGION:-ap-south-1}"` | Use `AWS_REGION` if set, else Mumbai; all `aws` commands inherit it |
| `TAG`, `VPC_CIDR`, `SUBNET_CIDR` | Configuration variables (change in one place) |
| `STATE_FILE=...` | A small file remembering the IDs so the other scripts can use them (like Terraform state, but tiny) |
| `aws ec2 create-vpc --cidr-block ... --tag-specifications ... --query 'Vpc.VpcId' --output text` | Creates the VPC **and tags it at creation**; `--query` extracts only the ID using JMESPath; `--output text` prints it plain so `$(...)` captures it into `VPC_ID` |
| `modify-vpc-attribute --enable-dns-support/--enable-dns-hostnames` | Enables DNS resolution and public DNS names for instances |
| `create-subnet ... --availability-zone "${AWS_DEFAULT_REGION}a"` | One subnet in the first AZ (e.g. `ap-south-1a`) |
| `modify-subnet-attribute --map-public-ip-on-launch` | Instances launched here automatically get a public IPv4 |
| `create-internet-gateway` + `attach-internet-gateway` | Creates the IGW and connects it to the VPC (an IGW does nothing until attached AND routed) |
| `create-route-table` | A new route table (the VPC also has a hidden "main" one) |
| `create-route ... --destination-cidr-block 0.0.0.0/0 --gateway-id "$IGW_ID"` | **The line that makes the subnet public:** all non-local traffic goes to the IGW |
| `associate-route-table` | Links the route table to the subnet |
| `cat > "$STATE_FILE" <<STATE ... STATE` | Writes the variables to disk for later steps |

## E.2 `02_launch_ec2.sh` (security group, key pair, instance)

```bash
#!/usr/bin/env bash
# Practical 1 - Step B: security group + key pair + EC2 instance (Ubuntu 24.04) in the VPC from step A.
# Usage: ./02_launch_ec2.sh            (manual web-server install over SSH)
#        USE_USER_DATA=yes ./02_launch_ec2.sh   (automatic install with user-data.sh)
set -euo pipefail

STATE_FILE="$(dirname "$0")/.p1-state.env"
[ -f "$STATE_FILE" ] || { echo "Run 01_create_vpc.sh first"; exit 1; }
# shellcheck disable=SC1090
source "$STATE_FILE"
export AWS_DEFAULT_REGION

INSTANCE_TYPE="${INSTANCE_TYPE:-t3.micro}"
KEY_NAME="${KEY_NAME:-$TAG-key}"
KEY_FILE="${KEY_FILE:-$HOME/.ssh/$KEY_NAME.pem}"
MY_IP="${MY_IP:-$(curl -s https://checkip.amazonaws.com | tr -d '[:space:]')}"
USE_USER_DATA="${USE_USER_DATA:-no}"

echo ">> Your public IP is $MY_IP (SSH will be allowed only from it)"

echo ">> Creating security group"
SG_ID=$(aws ec2 create-security-group --group-name "$TAG-web-sg" --description "Practical 1 web server" \
  --vpc-id "$VPC_ID" --query 'GroupId' --output text)
aws ec2 authorize-security-group-ingress --group-id "$SG_ID" --protocol tcp --port 22 --cidr "$MY_IP/32" >/dev/null
aws ec2 authorize-security-group-ingress --group-id "$SG_ID" --protocol tcp --port 80 --cidr 0.0.0.0/0 >/dev/null

echo ">> Creating key pair $KEY_NAME -> $KEY_FILE"
mkdir -p "$(dirname "$KEY_FILE")"
aws ec2 create-key-pair --key-name "$KEY_NAME" --key-type rsa --query 'KeyMaterial' --output text > "$KEY_FILE"
chmod 400 "$KEY_FILE"

echo ">> Finding the latest Ubuntu 24.04 AMI (public SSM parameter published by Canonical)"
AMI_ID="${AMI_ID:-$(aws ssm get-parameter \
  --name /aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id \
  --query 'Parameter.Value' --output text)}"
echo "   AMI: $AMI_ID"

USER_DATA_ARG=()
if [ "$USE_USER_DATA" = "yes" ]; then
  USER_DATA_ARG=(--user-data "file://$(dirname "$0")/../user-data.sh")
fi

echo ">> Launching instance ($INSTANCE_TYPE)"
INSTANCE_ID=$(aws ec2 run-instances --image-id "$AMI_ID" --instance-type "$INSTANCE_TYPE" \
  --key-name "$KEY_NAME" --security-group-ids "$SG_ID" --subnet-id "$SUBNET_ID" \
  --metadata-options "HttpTokens=required,HttpEndpoint=enabled" \
  --block-device-mappings 'DeviceName=/dev/sda1,Ebs={VolumeSize=8,VolumeType=gp3,DeleteOnTermination=true}' \
  --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value=$TAG-web},{Key=Project,Value=$TAG},{Key=Owner,Value=student}]" \
  "${USER_DATA_ARG[@]}" \
  --query 'Instances[0].InstanceId' --output text)

echo ">> Waiting until the instance is running"
aws ec2 wait instance-running --instance-ids "$INSTANCE_ID"
PUBLIC_IP=$(aws ec2 describe-instances --instance-ids "$INSTANCE_ID" --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)

{
  echo "SG_ID=$SG_ID"
  echo "KEY_NAME=$KEY_NAME"
  echo "KEY_FILE=$KEY_FILE"
  echo "INSTANCE_ID=$INSTANCE_ID"
  echo "PUBLIC_IP=$PUBLIC_IP"
} >> "$STATE_FILE"

echo
echo "=============================================================="
echo " Instance:   $INSTANCE_ID"
echo " Public IP:  $PUBLIC_IP"
echo " SSH:        ssh -i $KEY_FILE ubuntu@$PUBLIC_IP"
echo " Browser:    http://$PUBLIC_IP/   (after the web server is installed)"
echo "=============================================================="
```

**Line-by-line explanation**

| Line(s) | Explanation |
|---|---|
| `source "$STATE_FILE"` | Loads `VPC_ID`, `SUBNET_ID`... written by script 1 |
| `${INSTANCE_TYPE:-t3.micro}` etc. | **Defaults that you can override**: `INSTANCE_TYPE=t2.micro ./02_launch_ec2.sh` |
| `MY_IP=$(curl -s https://checkip.amazonaws.com ...)` | Discovers your public IP so SSH can be limited to you (least privilege) |
| `create-security-group` | Makes the firewall in your VPC and captures `GroupId` |
| `authorize-security-group-ingress ... --port 22 --cidr "$MY_IP/32"` | Allows SSH only from your single address (`/32` = exactly one IP) |
| `... --port 80 --cidr 0.0.0.0/0` | Allows HTTP from the whole internet |
| `create-key-pair ... --query 'KeyMaterial' --output text > "$KEY_FILE"` | Creates the key pair; AWS returns the private key **once**, we save it to a file |
| `chmod 400` | Owner read-only: SSH refuses keys that others can read |
| `aws ssm get-parameter --name /aws/service/canonical/ubuntu/...` | Asks AWS Systems Manager for the **latest official Ubuntu 24.04 AMI ID** in your region (AMI IDs differ per region, so never hard-code them) |
| `${AMI_ID:-$( ... )}` | If you already set `AMI_ID`, use it; otherwise look it up |
| `USER_DATA_ARG=()` array and the `if` | Optionally adds `--user-data file://.../user-data.sh` (an **array** keeps arguments safe) |
| `run-instances ...` | Launches the instance: image, type, key, SG, subnet |
| `--metadata-options "HttpTokens=required,HttpEndpoint=enabled"` | **IMDSv2 only** (token required) |
| `--block-device-mappings ...VolumeSize=8,VolumeType=gp3,DeleteOnTermination=true` | 8 GiB gp3 root disk deleted with the instance |
| `--tag-specifications ...` | Tags applied at creation (cost tracking) |
| `aws ec2 wait instance-running` | Blocks until the state is `running` |
| `describe-instances --query ...PublicIpAddress` | Reads the public IP |
| `{ echo ... } >> "$STATE_FILE"` | Appends the new IDs to the state file for cleanup |

Run order: `./scripts/01_create_vpc.sh` → `./scripts/02_launch_ec2.sh` → SSH in and follow Sections B.6-B.8 (or use user data below).

## E.3 `user-data.sh` (fully automatic web server install)

Use it with `USE_USER_DATA=yes ./scripts/02_launch_ec2.sh`, or paste it into **Advanced details → User data** in the console. It runs **once, as root, at first boot** and installs Nginx and a small Flask app. Wait ~2-3 minutes after the instance shows running, then open `http://<PUBLIC_IP>/`.

```bash
#!/bin/bash
# EC2 "User data" bootstrap script (runs once as root at first boot via cloud-init). Practical 1 - automated install.
set -euxo pipefail
export DEBIAN_FRONTEND=noninteractive

apt-get update -y
apt-get install -y nginx python3-venv python3-pip

# --- static site ---
cat > /var/www/html/index.html <<'HTML'
<h1>It works! (installed by user-data)</h1><p><a href="/app/">Open the Flask app</a></p>
HTML

# --- Flask app ---
mkdir -p /opt/webapp
cat > /opt/webapp/app.py <<'PY'
import socket
from flask import Flask, jsonify
app = Flask(__name__)

@app.route("/")
def home():
    return f"<h1>Hello from Flask on {socket.gethostname()}</h1>"

@app.route("/health")
def health():
    return jsonify(status="ok")
PY
python3 -m venv /opt/webapp/venv
/opt/webapp/venv/bin/pip install flask==3.1.3 gunicorn==23.0.0
chown -R www-data:www-data /opt/webapp

# --- systemd service for Gunicorn ---
cat > /etc/systemd/system/webapp.service <<'UNIT'
[Unit]
Description=Practical 1 Flask web app (Gunicorn)
After=network.target
[Service]
User=www-data
Group=www-data
WorkingDirectory=/opt/webapp
ExecStart=/opt/webapp/venv/bin/gunicorn --workers 2 --bind 127.0.0.1:5000 app:app
Restart=on-failure
[Install]
WantedBy=multi-user.target
UNIT

# --- Nginx reverse proxy ---
cat > /etc/nginx/sites-available/webapp <<'NGINX'
server {
    listen 80 default_server;
    server_name _;
    root /var/www/html;
    index index.html;
    location / { try_files $uri $uri/ =404; }
    location /app/ {
        proxy_pass http://127.0.0.1:5000/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
NGINX
ln -sf /etc/nginx/sites-available/webapp /etc/nginx/sites-enabled/webapp
rm -f /etc/nginx/sites-enabled/default

systemctl daemon-reload
systemctl enable --now webapp
nginx -t
systemctl enable nginx
systemctl restart nginx
echo "user-data finished at $(date)" > /var/log/user-data-done.txt
```

**Explanation:** `set -euxo pipefail` adds `-x` (print each command to the log so you can debug). `DEBIAN_FRONTEND=noninteractive` stops apt from asking questions (no human is present at boot). The rest repeats Sections B.6-B.8 non-interactively; each `cat > file <<'TAG' ... TAG` writes a file. The last line leaves a "done" marker file. **Debug user data:** `sudo cat /var/log/cloud-init-output.log` and `cloud-init status`. Note that user data runs **only on the first boot** and is visible to anyone who can read instance metadata: **never put secrets in it** (Unit V).

## E.4 `99_cleanup.sh` (delete everything in the right order)

```bash
#!/usr/bin/env bash
# Practical 1 - cleanup: delete everything created by 01_create_vpc.sh and 02_launch_ec2.sh (order matters!).
set -uo pipefail
STATE_FILE="$(dirname "$0")/.p1-state.env"
[ -f "$STATE_FILE" ] || { echo "Nothing to clean (no state file)"; exit 0; }
# shellcheck disable=SC1090
source "$STATE_FILE"
export AWS_DEFAULT_REGION

if [ -n "${INSTANCE_ID:-}" ]; then
  echo ">> Terminating instance $INSTANCE_ID"
  aws ec2 terminate-instances --instance-ids "$INSTANCE_ID" >/dev/null
  aws ec2 wait instance-terminated --instance-ids "$INSTANCE_ID"
fi
[ -n "${KEY_NAME:-}" ] && { echo ">> Deleting key pair"; aws ec2 delete-key-pair --key-name "$KEY_NAME"; rm -f "${KEY_FILE:-}"; }
[ -n "${SG_ID:-}" ]    && { echo ">> Deleting security group"; aws ec2 delete-security-group --group-id "$SG_ID"; }
if [ -n "${RT_ID:-}" ]; then
  echo ">> Removing route table"
  for ASSOC in $(aws ec2 describe-route-tables --route-table-ids "$RT_ID" --query 'RouteTables[0].Associations[?Main==`false`].RouteTableAssociationId' --output text); do
    aws ec2 disassociate-route-table --association-id "$ASSOC"
  done
  aws ec2 delete-route-table --route-table-id "$RT_ID"
fi
if [ -n "${IGW_ID:-}" ]; then
  echo ">> Detaching and deleting internet gateway"
  aws ec2 detach-internet-gateway --internet-gateway-id "$IGW_ID" --vpc-id "$VPC_ID"
  aws ec2 delete-internet-gateway --internet-gateway-id "$IGW_ID"
fi
[ -n "${SUBNET_ID:-}" ] && { echo ">> Deleting subnet"; aws ec2 delete-subnet --subnet-id "$SUBNET_ID"; }
[ -n "${VPC_ID:-}" ]    && { echo ">> Deleting VPC"; aws ec2 delete-vpc --vpc-id "$VPC_ID"; }
rm -f "$STATE_FILE"
echo ">> Cleanup finished. Also check: Elastic IPs (none created here), EBS volumes, and the EC2 console for leftovers."
```

**Why the order matters:** AWS refuses to delete a thing that something still depends on. Dependencies: instance → (SG, subnet, volume); route table association → subnet; IGW attachment → VPC; subnet and IGW → VPC. So delete **instance → key pair → security group → route table association/route table → detach/delete IGW → subnet → VPC**. `set -uo pipefail` (no `-e`) lets the script continue past a harmless failure so it removes as much as possible.

---

# 🅵 PART F — VERIFY, TROUBLESHOOT, CLEAN UP, REPORT

## F.1 Final verification checklist (matrix)

| # | Requirement from the syllabus | How you proved it | ✔ |
|---|---|---|---|
| 1 | Launch an EC2 instance | Instance `running`, 2/2 status checks | ☐ |
| 2 | Configure VPC networking | VPC resource map: subnet, IGW, route `0.0.0.0/0 → IGW` | ☐ |
| 3 | Configure security groups | SG with SSH from My IP + HTTP from anywhere | ☐ |
| 4 | Connect via SSH (and/or RDP) | Terminal prompt `ubuntu@ip-...` (and RDP desktop if done) | ☐ |
| 5 | Install a web server | `systemctl status nginx` active; "Welcome to nginx" | ☐ |
| 6 | Deploy a simple web application | Static page + Flask app on `/app/` as a systemd service | ☐ |
| 7 | Verify accessibility via the public IP | Browser/phone/curl results from Section B.11 | ☐ |

## F.2 Troubleshooting table 🛠️

| Symptom | Likely cause | Fix |
|---|---|---|
| `Permissions 0644 for 'key.pem' are too open` | Key file readable by others | `chmod 400 key.pem` (Windows: `icacls` command in B.3) |
| `Permission denied (publickey)` | Wrong user name, wrong key, or key not the one chosen at launch | Use `ubuntu@` for Ubuntu; check key pair name on the instance |
| SSH `Connection timed out` | SG doesn't allow your **current** IP; no public IP; no IGW route; wrong subnet | Edit SG source → My IP; verify public IP and route table |
| SSH `Connection refused` | SSH service down (rare) / wrong port | Use Instance Connect/Session Manager; reboot |
| Browser timeout on `http://IP` | SG missing port 80, no public IP, no IGW route, or using `https://` | Check SG, route table, URL scheme |
| "This site can't be reached - connection refused" | Nginx not running | `sudo systemctl start nginx`; `sudo nginx -t` |
| "Welcome to nginx" still shows | Default site still enabled | `sudo rm /etc/nginx/sites-enabled/default && sudo systemctl reload nginx` |
| `502 Bad Gateway` on `/app/` | Gunicorn/Flask not running or wrong port | `sudo systemctl status webapp`; `journalctl -u webapp`; `curl 127.0.0.1:5000/health` |
| `404 Not Found` on `/app/health` | `proxy_pass` missing the trailing slash or wrong location block | Match the config exactly (`proxy_pass http://127.0.0.1:5000/;`) |
| `nginx: [emerg] unknown directive` | Typo in config | Fix at the reported line; `nginx -t` before reload |
| `bind() to 0.0.0.0:80 failed (Address already in use)` | Apache and Nginx both started | Disable one (`systemctl disable --now apache2`) |
| `pip: command not found` / `No module named flask` | venv not activated / dependencies not installed | `source /opt/webapp/venv/bin/activate && pip install -r requirements.txt` |
| `status=203/EXEC` in `systemctl status webapp` | Wrong `ExecStart` path or file not executable | Check `/opt/webapp/venv/bin/gunicorn` exists; `chown -R www-data` |
| Instance has no public IP | Auto-assign disabled on subnet/instance | Enable at launch or allocate an Elastic IP |
| Public IP changed after stop/start | Public IPs are not static | Use an **Elastic IP** (then release it when done!) |
| User data didn't run | Script error or not first boot | `sudo cat /var/log/cloud-init-output.log` ; `cloud-init status --long` |
| `UnauthorizedOperation` in CLI | IAM user lacks EC2 permissions | Attach suitable least-privilege policy (Unit V) |
| `InvalidAMIID.NotFound` | AMI ID from another region | Look up the AMI in your region (SSM parameter) |
| `VPCIdNotSpecified`/`InvalidSubnet` | Default VPC absent / wrong IDs | Use the VPC and subnet IDs from the state file |

**Useful diagnostic commands (on the instance):**

```bash
sudo systemctl status nginx webapp --no-pager       # both active?
sudo ss -tlnp                                       # who listens on which port
sudo journalctl -u webapp -n 30 --no-pager          # app logs
sudo tail -n 20 /var/log/nginx/webapp_error.log     # proxy errors
sudo tail -n 20 /var/log/nginx/webapp_access.log    # who visited
sudo nginx -t                                       # config syntax
curl -v http://127.0.0.1/app/health                 # verbose local test
sudo ufw status                                     # firewall on the host (Ubuntu EC2: inactive by default)
```

## F.3 Security review of what you built (Unit V link) 🔐

| Good practice used | Why |
|---|---|
| SSH only from your `/32` | Reduces brute-force exposure |
| Key pair (no passwords) | Stronger authentication |
| IMDSv2 required | Blocks simple SSRF credential theft |
| App bound to `127.0.0.1`, only Nginx public | Smaller attack surface |
| App runs as `www-data` with `NoNewPrivileges` | Least privilege |
| Pinned dependency versions | Supply-chain hygiene |
| Tags (`Project`, `Owner`) | Governance and cost allocation (Unit VI) |
| **Still missing (discuss in your report):** HTTPS/TLS (Let's Encrypt/ACM + ALB), SSH via Session Manager, OS auto-updates, WAF, backups, monitoring (Unit IV) | Next steps |

## F.4 Cleanup 🧹 (MANDATORY)

**Console:** EC2 → select instance → **Instance state → Terminate** → wait for `terminated`. Then delete: **Key pair**, **Security group** (after the instance is gone), **VPC** (VPC → Your VPCs → Actions → *Delete VPC* removes its subnet/IGW/route tables). Also check **Elastic IPs** (release any) and **Volumes** (delete anything `available`).
**CLI:** `./scripts/99_cleanup.sh`.
**Verify tomorrow:** Billing → Bills / Free Tier page shows no running charges; your Zero-spend budget did not alert.

## F.5 Evidence checklist 📸

```
☐ 1 VPC resource map (VPC, subnet, route table, IGW)      ☐ 2 Security group inbound rules (22 from My IP, 80 from anywhere)
☐ 3 Instance details (running, public IP, 2/2 checks)      ☐ 4 SSH session with hostname/OS/disk/memory commands
☐ 5 "Welcome to nginx" via public IP                       ☐ 6 Your static page via public IP
☐ 7 /app/ Flask page showing the real instance ID          ☐ 8 curl -I and /app/api/info output from your laptop
☐ 9 Troubleshooting experiment notes (SG rule removed, 502 error, restart)   ☐ 10 (Optional) Apache or Windows/RDP/IIS proof   ☐ 11 Cleanup proof
```

## F.6 Report template ✍️

```
Title: Practical 1 - EC2, VPC, Security Groups and Web Server Deployment
Aim: (copy the syllabus line)
Requirements: AWS account, browser, SSH client, (AWS CLI)
Theory: Region/AZ, VPC, subnet, IGW, route table, security group, key pair, AMI, EC2, SSH/RDP, Nginx/Apache, reverse proxy, systemd
Architecture diagram: (draw Section 0.1)
Procedure: Steps B.1 - B.11 with commands and screenshots (explain WHY for each)
Code files: index.html, app.py, requirements.txt, webapp.service, nginx-webapp.conf, (user-data.sh, scripts) with short explanations
Observations: results table from B.11; troubleshooting experiments from B.12
Result: web server reachable at http://<PUBLIC_IP>/ ; application reachable at /app/
Conclusion and precautions: least-privilege SG, protect key, IMDSv2, cleanup, cost control
```

## F.7 Viva questions 🎯

**Q1. What is a VPC and why do we need an internet gateway and route table?** A VPC is your private network in AWS; the IGW connects it to the internet and the route table entry `0.0.0.0/0 → IGW` makes a subnet public.

**Q2. Security group vs NACL?** SGs are stateful instance-level allow-only firewalls; NACLs are stateless subnet-level rules with allow and deny.

**Q3. Why allow SSH only from "My IP"?** Least privilege: it prevents internet-wide brute-force attempts.

**Q4. Why does the instance need a public IP?** To be reachable from the internet; with the IGW it provides one-to-one NAT between public and private addresses.

**Q5. What is a key pair and why chmod 400?** Public key on the instance, private key file with you for SSH authentication; SSH rejects private keys readable by others.

**Q6. Difference between stop, reboot and terminate?** Stop shuts down (EBS kept, public IP changes), reboot restarts (same host/IP), terminate deletes the instance (and volume by default).

**Q7. What does user data do?** A script run once at first boot (cloud-init) for automatic configuration; it runs as root and must not contain secrets.

**Q8. Why use Nginx as a reverse proxy to Gunicorn?** Nginx handles connections/static files/TLS efficiently and forwards dynamic requests to the app server which stays unexposed on localhost.

**Q9. What does `systemctl enable --now` do?** Enables the service at boot and starts it immediately.

**Q10. What does a 502 error mean?** The proxy (Nginx) is running but the upstream app (Gunicorn) is down or unreachable.

**Q11. SSH vs RDP?** SSH (port 22, key-based terminal, Linux) vs RDP (port 3389, remote desktop, Windows).

**Q12. What is IMDSv2?** Token-based instance metadata access that mitigates SSRF-based credential theft.

**Q13. How do you make the public IP permanent?** Allocate and associate an Elastic IP (remember to release it; unused/idle public IPv4 costs money).

**Q14. How would you improve this deployment for production?** HTTPS, load balancer + Auto Scaling in multiple AZs, private subnets for apps, Session Manager instead of SSH, monitoring/alerts, backups, IaC (CloudFormation/Terraform).

**Q15. Which command shows which process listens on port 80?** `sudo ss -tlnp | grep :80` (or `netstat -tlnp`).

---

## ✅ QUICK COMMAND CHEAT SHEET

```bash
# connect
ssh -i ~/.ssh/int378-p1-key.pem ubuntu@<PUBLIC_IP>
# web server
sudo apt update && sudo apt install -y nginx ; sudo systemctl status|start|stop|reload|restart nginx ; sudo nginx -t
# app service
sudo systemctl enable --now webapp ; sudo journalctl -u webapp -f
# test
curl -I http://<PUBLIC_IP>/ ; curl http://<PUBLIC_IP>/app/api/info
# automation
./scripts/01_create_vpc.sh && ./scripts/02_launch_ec2.sh ; ./scripts/99_cleanup.sh
```

**🫡 PRACTICAL 1 COMPLETE.** Next manual: **Practical 2: IAM users, groups, roles, custom policies, MFA, role assumption and RBAC.**
