# Shared Responsibility Matrix: Trainers Store (AWS)

**Standard 1: Cloud and shared-responsibility fundamentals**

In the cloud, security is split. **AWS is responsible for security *of* the cloud** (data centres, hardware, the hypervisor, the global network, the managed service software). **I am responsible for security *in* the cloud**: how I configure each service, who can access it, and my data and code.

How the split falls depends on the service model:

| Model | What it means | My service here | How much I manage |
|---|---|---|---|
| **IaaS** (Infrastructure) | AWS gives me a virtual machine; everything on it is mine | **EC2** | Most: OS, patches, Nginx, Node, app, firewall rules |
| **PaaS** (Platform) | AWS runs the platform; I configure and use it | **RDS**, **S3**, **CloudFront**, **SSM Parameter Store** | Less: settings, access, data |
| **SaaS** (Software) | A finished service I only use and configure access to | **AWS Budgets**, **EventBridge Scheduler** | Least: configuration and who can change it |

---

## Who is responsible for what

**AWS** = AWS · **Me** = me · **Shared** = both play a part

| Layer | EC2 (IaaS) | RDS MySQL (PaaS) | S3 buckets (PaaS) | CloudFront (PaaS) | Parameter Store |
|---|---|---|---|---|---|
| Physical data centre, hardware, network | AWS | AWS | AWS | AWS | AWS |
| Hypervisor / host OS | AWS | AWS | AWS | AWS | AWS |
| Guest operating system and patching | **Me** (Amazon Linux, `dnf update`) | AWS (I pick the maintenance window and engine version) | AWS | AWS | AWS |
| Runtime and middleware (Node, Nginx, MySQL engine) | **Me** (Node version, Nginx config, pm2) | Shared: AWS patches; I choose the version (e.g. 8.0 → 8.4) | AWS | AWS | AWS |
| Application code | **Me** (`server.js`, SQL injection protection, rate limiting, admin key) | n/a | n/a | n/a | n/a |
| Network access rules | **Me** (security group: port 80 from the CloudFront prefix list only) | **Me** (3306 from the EC2 security group only, `Public access = No`) | **Me** (Block Public Access on the site bucket, OAC policy) | **Me** (behaviours, HTTPS redirect, origins) | **Me** (IAM policy) |
| Identity and access (IAM) | **Me** (instance role, Session Manager instead of SSH) | **Me** (DB users, master password) | **Me** (bucket policies) | **Me** (who can edit the distribution) | **Me** (the EC2 role can read only two parameters) |
| Encryption in transit | **Me** (HTTP from CloudFront today; see gaps) | **Me** (TLS from the app to RDS; see gaps) | AWS provides HTTPS; I choose to require it | **Me** (redirect HTTP → HTTPS for viewers) | AWS (HTTPS API) |
| Encryption at rest | **Me** (EBS root volume: not encrypted ⚠) | **Me** (RDS encryption: enabled ✅) | Shared: AWS encrypts by default (SSE-S3) | n/a | Shared: AWS KMS; I choose SecureString |
| Backups and recovery | **Me** (no AMI/EBS snapshots yet) | Shared: AWS runs automated backups; I set retention (7 days) and test restores | Shared: AWS durability; I decide on versioning | n/a | AWS |
| Logging and monitoring | **Me** (pm2 logs today; CloudWatch planned) | **Me** (choose which logs to enable) | **Me** (access logs off) | **Me** (standard logs off) | **Me** (CloudTrail records reads) |
| My data (products, orders) | **Me** | **Me** | **Me** | **Me** | **Me** |

**The rule of thumb:** the further right in the model (IaaS → SaaS), the less I manage. But **access control, configuration and my data are always mine**, whatever the service.

---

## What this matrix showed me (gaps I own)

| # | Gap | Why it matters | Planned fix | Standard |
|---|---|---|---|---|
| 1 | CloudFront → EC2 uses **HTTP** | Traffic between AWS edge and my server is unencrypted | ACM certificate on an ALB (or Nginx TLS) and HTTPS-only origin | 6 |
| 2 | App → RDS connection does not enforce **TLS** | DB traffic inside the VPC is not encrypted | Enable `ssl` in the mysql2 pool with the RDS CA bundle, set `require_secure_transport` | 6 |
| 3 | **Images bucket is public** | Anyone can list or hot-link files if misconfigured | Serve images through CloudFront + OAC, block public access | 2, 6 |
| 4 | **EC2 OS patching is manual** | Unpatched OS = known vulnerabilities | SSM Patch Manager with a weekly patch baseline | 11 |
| 5 | **No EC2 backups** (AMI/EBS snapshots) | Rebuilding the server is slow and manual | Terraform to rebuild + AWS Backup plan | 11, 12 |
| 6 | **Logs only on the instance** (pm2) | Lost if the instance is replaced; no alerts | CloudWatch Logs agent, alarms, CloudTrail trail | 7 |
| 7 | **Encryption at rest**: RDS enabled; **EC2 root EBS volume not encrypted** | Can only be set when the DB or volume is created | EBS encryption by default for new volumes; encrypted volumes in the Terraform rebuild | 6 |
| 8 | `CORS_ORIGIN` defaults to `*` | Any website could call the API from a browser | Set to the CloudFront domain (same-origin now, so CORS can be tightened) | 8 |

---

## Third-party dependencies

The app depends on services and code I don't control. Each is a risk I accept and manage:

| Dependency | What I rely on it for | How I manage the risk |
|---|---|---|
| AWS (eu-west-2) | All infrastructure | Single region accepted for a demo; production = Multi-AZ, backups |
| npm packages (express, mysql2, aws-sdk, …) | Application code | `package-lock.json`, `npm audit` (0 vulnerabilities as of Nov 2026); Dependabot planned |
| Amazon Linux / Nginx / Node.js | Server software | Manual patching today; Patch Manager planned |
| GitHub | Source code and change history | Pull requests, no secrets in the repository |

---

## How I'd explain it in an interview (≈30 seconds)

> "AWS secures the infrastructure; I secure what I put on it and how I configure it. EC2 is IaaS, so I own the OS, patching and the app. RDS and S3 are PaaS: AWS patches them, but network access, IAM, encryption settings and backup retention are still my decisions. Writing this matrix showed me gaps: HTTP between CloudFront and EC2, no TLS to the database and a public images bucket. Those are now on my risk register with planned fixes."
