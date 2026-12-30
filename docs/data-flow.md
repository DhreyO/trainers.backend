# Data-Flow Diagram: Trainers Store (AWS)

**Standard 6: Data protection**

The [architecture diagram](architecture.png) shows *what is connected*. This one shows *what data moves where, how it is protected, and who can read it*.

---

## 1. Data classification

| Class | Meaning | Data in this app | Where it lives |
|---|---|---|---|
| **Public** | Safe for anyone to see | Product names, prices, sizes, images, the React site | S3 (site + images), RDS `products` table |
| **Internal** | Business data, not for the public | Orders (items, totals, timestamps), stock levels, app logs | RDS `orders` / `products` tables, EC2 (pm2 logs) |
| **Secret** | Grants access if leaked | DB password, `ADMIN_KEY` | SSM Parameter Store (DB password), EC2 `.env` (admin key) |

**No personal data:** checkout is simulated. No names, addresses, emails or card details are collected, so UK GDPR / PCI DSS do not apply today. If real customers were added, this would change: data would become **Confidential**, and would trigger a data-protection impact assessment and payment-provider integration (never store card data).

**Data location:** all data stays in **eu-west-2 (London)**. CloudFront caches only the public site at edge locations worldwide; API responses are not cached (`CachingDisabled`).

---

## 2. Diagram

```mermaid
flowchart LR
    U([Shopper browser])
    A([Admin])

    subgraph EDGE[AWS edge]
        CF[CloudFront]
    end

    subgraph REG[AWS eu-west-2 London]
        SITE[(S3 site bucket<br/>PUBLIC data<br/>private bucket · OAC<br/>SSE-S3 at rest)]
        IMG[(S3 images bucket<br/>PUBLIC data<br/>public bucket<br/>SSE-S3 at rest)]
        subgraph VPC[VPC]
            EC2[EC2: Nginx → Node API<br/>INTERNAL logs on disk<br/>SECRET admin key in .env]
            RDS[(RDS MySQL<br/>PUBLIC products<br/>INTERNAL orders<br/>encrypted at rest ✅)]
        end
        SSM[(Parameter Store<br/>SECRET DB password<br/>KMS-encrypted)]
    end

    U -- "1 · HTTPS (TLS)" --> CF
    CF -- "2 · OAC-signed HTTPS" --> SITE
    U -- "3 · HTTPS, direct" --> IMG
    CF -- "4 · HTTP ⚠ unencrypted" --> EC2
    EC2 -- "5 · MySQL 3306 ⚠ TLS not enforced" --> RDS
    EC2 -- "6 · HTTPS + IAM role" --> SSM
    A -- "7 · Session Manager (TLS, IAM)" --> EC2
```

---

## 3. Flows

| # | From → To | Data | Class | In transit | Control on who can use it |
|---|---|---|---|---|---|
| 1 | Shopper → CloudFront | Page requests, cart, checkout | Public / Internal | ✅ HTTPS (HTTP redirected) | Open to the internet (it's a shop) |
| 2 | CloudFront → site bucket | React build files | Public | ✅ HTTPS, signed by OAC | Bucket readable **only** by this distribution |
| 3 | Shopper → images bucket | Product images | Public | ✅ HTTPS | ⚠ Public bucket: anyone can fetch |
| 4 | CloudFront → EC2 | API requests and responses (orders) | Internal | ⚠ **HTTP** | Security group: CloudFront prefix list only |
| 5 | EC2 → RDS | Products, orders, stock | Public / Internal | ⚠ **TLS not enforced** | RDS SG: 3306 from EC2 SG only; not publicly accessible |
| 6 | EC2 → Parameter Store | DB password | **Secret** | ✅ HTTPS | IAM role: `GetParameter` on one parameter + `kms:Decrypt` via SSM only |
| 7 | Admin → EC2 | Shell commands | Internal | ✅ TLS (Session Manager) | IAM permissions; no SSH port open |

---

## 4. Data at rest

| Store | Data | Encryption at rest | Who can read it |
|---|---|---|---|
| S3 site bucket | Public | ✅ SSE-S3 (AWS default since 2023) | CloudFront (OAC) only |
| S3 images bucket | Public | ✅ SSE-S3 | Anyone (public) |
| RDS MySQL | Public + Internal | ✅ Enabled (confirmed Dec 2026) | The app's DB user; master user |
| RDS automated backups / snapshots | Public + Internal | ✅ Encrypted, same as the DB | AWS account users with RDS permissions |
| Parameter Store | Secret | ✅ KMS (`aws/ssm` key) | EC2 role (one parameter); account admins |
| EC2 disk (EBS) | Internal logs, `.env` with admin key | ⚠ **Not encrypted** (root volume, confirmed Dec 2026) | Anyone with Session Manager access |

---

## 5. Who can download data?

| Data | Can be downloaded by | Risk of unauthorised exfiltration | Control |
|---|---|---|---|
| Product catalogue | Anyone, via `GET /products` | None: public by design | Rate limit (300 req / 15 min / IP) |
| Orders | No API endpoint lists orders | Low | Only via DB access (EC2 + DB credentials) |
| DB password | EC2 instance role | Low | Least-privilege IAM; CloudTrail records each `GetParameter` |
| Full database | Account users who can snapshot or share RDS | Medium: not yet monitored | Planned: CloudTrail alarm on `ModifyDBSnapshotAttribute` / `CopyDBSnapshot` |

---

## 6. Improvements (feed into the risk register)

1. **Flow 4 → HTTPS:** HTTPS-only origin with a certificate (ALB + ACM, or Nginx TLS).
2. **Flow 5 → TLS:** `ssl: { ca: <RDS CA bundle> }` in the mysql2 pool, and `require_secure_transport=ON` in the RDS parameter group.
3. **Flow 3 → private:** move images behind CloudFront + OAC, block public access.
4. **`ADMIN_KEY` → Parameter Store**, like the DB password, so no secret sits on disk.
5. **Encrypt EBS** (RDS is already encrypted; the EC2 root volume is not): turn on EBS encryption by default for the region, and build the replacement server with encrypted volumes in Terraform.
6. **CloudTrail alarms** for snapshot sharing and unusual `GetParameter` calls (standard 7).

---

## How I'd explain it in an interview (≈30 seconds)

> "I classified the data first: public catalogue, internal orders, and secrets. There's no personal data because checkout is simulated, and everything stays in London. The browser only talks HTTPS to CloudFront, and the DB password never touches disk: the server fetches it from Parameter Store with a least-privilege role. Drawing the flows showed two unencrypted hops, CloudFront to EC2 and EC2 to RDS. Both are inside AWS and locked down by security groups, but they're my next fixes."
