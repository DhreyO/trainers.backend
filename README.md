# Trainers Store: 3-tier AWS web app

A small e-commerce store (browse trainers, view details, cart, checkout) built to practise the AWS Solutions Architect Associate skills: **secure networking, a private database, CDN delivery, least-privilege IAM and cost control**.

> Backend: this repo (Node.js + Express). Frontend: React + Vite (`trainers-frontend`).
> In-depth notes, interview Q&A and a quiz: [`LESSONS.md`](LESSONS.md)

This README is also the project's **technical design document** (standard 10). It gives the context, requirements, architecture and decisions, and links to a focused document for each standard.

## Design documents

| Document | What it covers | Standard |
|---|---|---|
| [Standards map](docs/standards-map.md) | The 12 standards, their status and evidence | all |
| [Shared-responsibility matrix](docs/shared-responsibility.md) | What AWS secures vs what I secure, per service | 1 |
| [Architecture diagram](docs/architecture.png) | Services, network boundaries and connections | 2, 10 |
| [Data-flow diagram](docs/data-flow.md) | Data classes, flows, encryption, who can read what | 6 |
| [Threat model (STRIDE)](docs/threat-model.md) | Threats per trust boundary and the security requirements they lead to | 8 |
| [Risk register](docs/risk-register.md) | 8 scored risks with controls and planned treatment | 9 |
| [Operational resilience](docs/resilience.md) | RTO/RPO, the RDS restore test plan, restore runbook | 11 |
| [Learning notes and build guide](LESSONS.md) | How each part works, step-by-step build, debugging method | 10 |

---

## Context and scope

- **Purpose:** a working shop (browse, product details, cart, checkout) that shows secure, cost-aware AWS design end to end. It is a portfolio project, not a business.
- **Users:** shoppers (anonymous, through the browser) and one admin/operator (me).
- **Data:** a public product catalogue and internal order records. **No personal or payment data**: checkout is simulated ([data classification](docs/data-flow.md#1-data-classification)).
- **Region:** everything runs in **eu-west-2 (London)**; only CloudFront edge caches sit elsewhere, and only for the public site.
- **Out of scope:** real payments, user accounts, multi-region.

## Requirements

**Functional:** list products, show one product, add products (admin only), place an order that checks and lowers stock atomically, report health (app + DB).

| Non-functional | Target | Met by |
|---|---|---|
| Security | One public HTTPS entry; no public DB; no secrets in code or on disk | CloudFront, SG rules, Parameter Store ([threat model](docs/threat-model.md)) |
| Cost | Under the £10/month budget; ~$3–5 at a few hours' use a week | Stop when idle, nightly 23:00 stop, Budgets alert |
| Availability | Demo use only: up when I start it; single AZ accepted | `aws-start.sh`, `/health`, pm2 auto-restart |
| Recovery | RTO ≤ 20 min from stopped, ≤ 45 min from snapshot; RPO ≤ 5 min while running | [Resilience](docs/resilience.md) (snapshot-restore time is a target until the first timed restore) |
| Correctness | No overselling under concurrent orders | DB transaction with row locks |
| Operability | Start, stop and deploy with one command each; no SSH | `scripts/`, Session Manager |

---

## Architecture

![Trainers Store AWS architecture](docs/architecture.png)

```
                        HTTPS (CloudFront default certificate)
  User ──────────────► CloudFront ─┬─ /*                      ──► S3 site bucket (private, OAC)
                                   │                                 React build: index.html + assets
                                   └─ /products*  /orders*  /health ──► EC2  (HTTP :80)
                                                                         │ Nginx :80  (only public port, CloudFront-only)
                                                                         │  └► Node/Express 127.0.0.1:3000 (pm2)
                                                                         │ IAM role ──► SSM Parameter Store (DB password, admin key)
                                                                         ▼
                                                              RDS MySQL (private, 3306 from EC2 SG only)

  Product images: <img> loads straight from the S3 images bucket (dhrey-store-v3)
```

| Layer | Service | Notes |
|---|---|---|
| CDN / entry point | **CloudFront** | One HTTPS domain for site + API, so no CORS and no IP in the frontend |
| Static site | **S3** (private) | Read only by CloudFront via **Origin Access Control** |
| Images | **S3** | Image URLs stored in RDS |
| App | **EC2** + Nginx + Node/Express + pm2 | Node bound to localhost; Nginx reverse proxy |
| Data | **RDS MySQL** (`db.t4g.micro`, Single-AZ) | Not publicly accessible |
| Secrets | **SSM Parameter Store** (SecureString) | Read at startup via the EC2 **IAM role** |
| Admin access | **SSM Session Manager** | No SSH port open |
| Cost guardrails | **AWS Budgets**, **EventBridge Scheduler** | Alert + nightly stop |

---

## Design decisions

### Security (defence in depth)
- **Single public entry:** EC2 port 80 accepts traffic only from CloudFront's managed prefix list `com.amazonaws.global.cloudfront.origin-facing`. Nothing else is open, not even SSH (Session Manager instead).
- **Two independent locks on the app port:** no security group rule for 3000 **and** Node listens on `127.0.0.1` only.
- **Private database:** RDS `Public access = No`; port 3306 allowed only from the EC2 security group (SG referencing, not IPs).
- **Private site bucket:** no public bucket policy; CloudFront reads it via OAC.
- **No secrets in code or git:** DB password and admin key in Parameter Store, fetched with the instance role (`ssm:GetParameter` on those two parameters + `kms:Decrypt` via SSM).
- **App level:** parameterised SQL (no injection), admin key on `POST /products`, rate limiting (300 req / 15 min / IP), 100 KB body limit, `x-powered-by` off.
- **Correct checkout:** a transaction with `SELECT … FOR UPDATE` row locks, so no overselling under concurrent orders.

### Cost (~$3–5/month when used a few hours a week)
- Cost Explorer showed RDS was **already right-sized**; the cost came from **running 24/7**. So the fix is uptime, not instance size.
- **Stop when idle** (`scripts/aws-stop.sh`) plus an **EventBridge Scheduler** nightly stop. This also catches RDS's **automatic restart after 7 days** stopped.
- **No Elastic IP:** an EIP is billed while the instance is stopped; the auto-assigned IPv4 is released (free) when stopped. The changing address is handled by `scripts/aws-start.sh`, which re-points the CloudFront origin.
- Breaks longer than a week: **snapshot → delete → restore** with the same identifier (same endpoint).
- CloudFront and Parameter Store standard parameters fit in the free tier; **Budgets** alert as a safety net.

### Data protection
Data is classified as public (catalogue), internal (orders, logs) or secret (DB password, admin key). Viewers use HTTPS only and both secrets are fetched over HTTPS with the instance role. Two internal hops are not yet encrypted (CloudFront → EC2, EC2 → RDS). Details: [data-flow diagram](docs/data-flow.md).

### Threats and risks
A STRIDE pass over each trust boundary is in the [threat model](docs/threat-model.md). The open items are scored in the [risk register](docs/risk-register.md); the medium ones are a weak audit trail (R5), thin backups and a hand-built single EC2 (R7), and account compromise (R8).

### Resilience and operations
RDS automated backups (7-day retention, latest manual snapshot `trainers-db-s1` on 19 Dec 2026) give point-in-time restore while running. For breaks over 7 days the plan is to snapshot, delete and restore with the same identifier, so the endpoint doesn't change; a timed restore test is still to be done. Recovery targets and the step-by-step restore are in [operational resilience](docs/resilience.md).

### Trade-offs / what I'd do for production
| Now (demo) | Production |
|---|---|
| Single EC2 | ALB + Auto Scaling group across 2 AZs |
| RDS Single-AZ | Multi-AZ, automated backups 7+ days |
| CloudFront → EC2 over HTTP | HTTPS to origin (ACM certificate on ALB) |
| Parameter Store | Secrets Manager with automatic rotation |
| Manual console setup | Infrastructure as Code (CloudFormation / Terraform) |
| Manual deploys | CI/CD (GitHub Actions → S3 + EC2/CodeDeploy) |
| Basic logs | CloudWatch Logs + alarms, AWS WAF on CloudFront |

---

## API

| Method | Path | Description |
|---|---|---|
| GET | `/health` | App + DB check → `{"status":"ok","db":"ok"}` |
| GET | `/products` | List trainers |
| GET | `/products/:id` | One trainer |
| POST | `/products` | Add a trainer; header `x-admin-key` required |
| POST | `/orders` | Checkout: `{"items":[{"id":1,"quantity":2}]}`; checks and decrements stock atomically |

---

## Running it

### Backend on EC2
```bash
git clone <this repo> && cd trainers.backend
npm install
cp .env.example .env && nano .env      # RDS endpoint, user, DB_PASSWORD_PARAM, ADMIN_KEY_PARAM, HOST=127.0.0.1
pm2 start server.js --name trainers && pm2 save && pm2 startup
sudo dnf install -y nginx
sudo cp deploy/nginx-trainers.conf /etc/nginx/conf.d/trainers.conf
sudo sed -i 's/ default_server//' /etc/nginx/nginx.conf
sudo nginx -t && sudo systemctl enable --now nginx
curl localhost/health
```

### Daily use (from your Mac)
```bash
cp scripts/aws.env.example scripts/aws.env && nano scripts/aws.env   # once
./scripts/aws-start.sh          # RDS → EC2 → re-point CloudFront → health check → prints site URL
./scripts/deploy-frontend.sh    # build React app → S3 → invalidate CloudFront
./scripts/aws-stop.sh           # EC2 → RDS
```
Requires AWS CLI v2 (sign in with `aws login`) and `jq` (built into recent macOS).

---

## One-time AWS setup

### 1. Site bucket (private)
S3 → Create bucket `dhrey-trainers-site` (eu-west-2) → keep **Block all public access ON**. No static website hosting needed.

### 2. CloudFront distribution
**Create distribution:**
- **Origin 1 (site):** choose the `dhrey-trainers-site` bucket → Origin access: **Origin access control settings** → create an OAC → after creating, **copy the bucket policy** CloudFront offers and paste it into the bucket's Permissions.
- **Default root object:** `index.html`
- **Viewer protocol policy:** Redirect HTTP to HTTPS
- **WAF:** optional (paid). "Do not enable" is fine for this demo.

**Add Origin 2 (API):** Origins → Create origin
- Origin domain: EC2 **Public IPv4 DNS** (e.g. `ec2-18-130-1-2.eu-west-2.compute.amazonaws.com`)
- Protocol: **HTTP only**, port 80
- **Origin ID/name: `ec2-api`** (the start script looks for this name)

**Add 3 behaviours** (Behaviors → Create behavior), each with origin `ec2-api`:

| Path pattern | Allowed methods | Cache policy | Origin request policy |
|---|---|---|---|
| `/products*` | GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE | **CachingDisabled** | **AllViewerExceptHostHeader** |
| `/orders*` | same | **CachingDisabled** | **AllViewerExceptHostHeader** |
| `/health` | GET, HEAD | **CachingDisabled** | **AllViewerExceptHostHeader** |

Caching is disabled so stock and checkout are always live.

### 3. Lock EC2 to CloudFront
EC2 security group → inbound:
- Remove `HTTP 80 from 0.0.0.0/0`
- Add `HTTP 80`, source = **prefix list `com.amazonaws.global.cloudfront.origin-facing`**
- Remove `SSH 22` once Session Manager works (step 5)

The CloudFront prefix list counts as many entries against the security group rule quota. If AWS says the limit is exceeded, put the rule in its own new security group attached to the instance.

### 4. IAM role for EC2
IAM → Roles → Create role → AWS service **EC2** → attach **AmazonSSMManagedInstanceCore** (Session Manager) → plus an inline policy:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "ssm:GetParameter",
      "Resource": [
        "arn:aws:ssm:eu-west-2:<ACCOUNT_ID>:parameter/trainersdb1/dev/db-password",
        "arn:aws:ssm:eu-west-2:<ACCOUNT_ID>:parameter/trainersdb1/dev/admin-key"
      ] },
    { "Effect": "Allow", "Action": "kms:Decrypt",
      "Resource": "*",
      "Condition": { "StringEquals": { "kms:ViaService": "ssm.eu-west-2.amazonaws.com" } } }
  ]
}
```
EC2 → instance → Actions → Security → **Modify IAM role** → select it.

### 5. Session Manager instead of SSH
With the role attached (and the SSM agent, pre-installed on Amazon Linux): EC2 → instance → **Connect → Session Manager**. Once it works, delete the SSH rule.

### 6. Secrets in Parameter Store
**DB password:** Systems Manager → Parameter Store → Create: name `/trainersdb1/dev/db-password`, type **SecureString**, value = DB password.
On EC2, in `.env`: remove `DB_PASSWORD`, add `DB_PASSWORD_PARAM=/trainersdb1/dev/db-password` and `AWS_REGION=eu-west-2` → `pm2 restart trainers --update-env`. The log shows *"DB password loaded from Parameter Store"*.

**Admin key:** create it from your Mac with a random value that is never shown on screen or saved to a file:
```bash
aws ssm put-parameter --region eu-west-2 --type SecureString \
  --name /trainersdb1/dev/admin-key --value "$(openssl rand -hex 24)"
```
On EC2, in `.env`: add `ADMIN_KEY_PARAM=/trainersdb1/dev/admin-key` → `pm2 restart trainers`. When the log shows *"Admin key loaded from Parameter Store"*, remove the `ADMIN_KEY` line. If the key can't be read, the shop still runs but `POST /products` returns 401.

### 7. Cost guardrails
- **Budgets:** monthly cost budget $10, alert at 80%.
- **EventBridge Scheduler:** daily 23:00 → target *RDS StopDBInstance* `{"DbInstanceIdentifier":"trainers-db1"}` (and *EC2 StopInstances*).
