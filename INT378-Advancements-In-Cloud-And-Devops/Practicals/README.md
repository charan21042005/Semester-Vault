<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0052D4,100:4364F7&height=250&section=header&text=INT378:%20Lab%20Practicals&fontSize=55&fontAlignY=35&desc=Hands-On%20Cloud%20Infrastructure%2C%20DevOps%20and%20FinOps%20Labs&descAlignY=55&descAlign=50&fontColor=ffffff" width="100%" />

  <br>
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=600&size=22&pause=1000&color=4364F7&center=true&vCenter=true&width=650&lines=AWS+EC2+%26+VPC+Networking;Terraform+%26+CloudFormation+IaC;Jenkins+CI%2FCD+%26+DevSecOps;Prometheus%2C+Grafana+%26+Serverless" alt="Typing SVG" />
</div>

<div align="center">
  <img src="https://img.shields.io/badge/Course-INT378-0052D4?style=for-the-badge&logo=amazonaws&logoColor=white" alt="Course" />
  <img src="https://img.shields.io/badge/Lab_Manuals-Hands--On-4364F7?style=for-the-badge&logo=linux&logoColor=white" alt="Type" />
  <img src="https://img.shields.io/badge/Status-Active-6FB1FC?style=for-the-badge&logo=statuspage&logoColor=white" alt="Status" />
</div>

<br>

## 🎯 Practicals Vault Overview

This directory contains dedicated, end-to-end **lab manuals, automation scripts, verification checklists, and viva preparation** for the **INT378: Advancements in Cloud and DevOps** practical curriculum.

> [!TIP]
> **How to Use These Labs:** Each practical includes architecture diagrams, console and CLI/script workflows, line-by-line code explanations, troubleshooting tables, report templates, and mandatory **resource cleanup steps** so you avoid unexpected cloud billing.

<br>
<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0052D4,50:4364F7,100:6FB1FC&height=2" width="100%"/>
<br>

## 🧪 Practical Labs Directory

<details open>
<summary><b>☁️ Practical 1 (P01): EC2 Instance, VPC Networking, Security Groups & Web Server</b></summary>
<br>

* **Objective:** Launch an EC2 instance, configure VPC networking (`10.0.0.0/16`) and security groups, connect remotely via SSH/RDP, configure Apache/Nginx with a Flask/Gunicorn reverse proxy, and verify accessibility via Public IPv4.
* **Linked Unit:** Unit I — Advanced Cloud Infrastructure and Services.
* **Included Scripts (`P01_code.zip`):** VPC creation, EC2 launch, application config, and full cleanup scripts.

<br>

**📖 Practical 1 Study Materials & Artifacts:**
| Type | File Name | Action |
| :---: | :--- | :---: |
| 🌟 **MD** | **P01: EC2, VPC Networking, Security Groups & Web Server Manual (Recommended)** | [Read Manual](./P01/P01_EC2_VPC_SecurityGroup_WebServer.md) |
| 📦 **ZIP** | **P01 Lab Scripts, App Code & Config Archive** | [Download ZIP](./P01/P01_code.zip) |

</details>

<details open>
<summary><b>🔐 Practical 2 (P02): IAM Users, Groups, Roles, Custom Policies, MFA & RBAC</b></summary>
<br>

* **Objective:** Create IAM users, groups (`Developers`, `Auditors`, `AllUsers`), roles (`S3ReportsReaderRole`), and custom least-privilege policies (`S3ReadReports`, `Ec2DevStartStop`, `EnforceMFA`), configure MFA enforcement, test STS role assumption, and verify RBAC permissions.
* **Linked Unit:** Unit V — DevSecOps and Cloud Security.
* **Included Workflows:** Step-by-step AWS Console guide, CLI scripts (`01_setup_iam.sh`, `02_assume_role_with_mfa.sh`, `99_cleanup_iam.sh`), and an offline policy simulator.

<br>

**📖 Practical 2 Study Materials & Artifacts:**
| Type | File Name | Action |
| :---: | :--- | :---: |
| 🌟 **MD** | **P02: IAM Users, Groups, Roles, MFA & RBAC Manual (Recommended)** | [Read Manual](./P02/P02_IAM_Users_Groups_Roles_MFA_RBAC.md) |
| 📦 **ZIP** | **P02 IAM Policies, CLI Scripts & Policy Simulator Archive** | [Download ZIP](./P02/P02_code.zip) |

</details>

<details open>
<summary><b>🏗️ Practical 3 (P03): AWS CloudFormation Stacks, Change Sets, Rollback & vs. Terraform</b></summary>
<br>

* **Objective:** Design and deploy AWS CloudFormation templates (`01-base.yaml`), validate and execute stack updates via Change Sets (`02-update.yaml`), trigger and observe automatic rollback (`03-bad-update.yaml`), run drift detection, and compare equivalent CloudFormation vs. Terraform IaC implementations.
* **Linked Unit:** Unit II — Infrastructure as Code (IaC).
* **Included Workflows:** Console + AWS CLI stack deployment, Change Sets preview, drift detection, and side-by-side HCL templates.

<br>

**📖 Practical 3 Study Materials & Artifacts:**
| Type | File Name | Action |
| :---: | :--- | :---: |
| 🌟 **MD** | **P03: CloudFormation Stacks, Updates, Rollback & vs. Terraform Manual (Recommended)** | [Read Manual](./P03/P03_CloudFormation_Stacks_Updates_Rollback_vs_Terraform.md) |
| 📦 **ZIP** | **P03 CloudFormation YAML Templates & Terraform HCL Archive** | [Download ZIP](./P03/P03_code.zip) |

</details>

<details>
<summary><b>🚀 Upcoming Practicals (P04 – P11)</b></summary>
<br>

| Practical | Focus Area | Status |
| :---: | :--- | :---: |
| **P04 – P11** | Docker, Terraform, Jenkins CI/CD, DevSecOps, Prometheus, Grafana, AWS Lambda, and Cost Optimization | *In Progress* |

</details>

<br>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0052D4,100:4364F7&height=120&section=footer" width="100%" />
</div>
