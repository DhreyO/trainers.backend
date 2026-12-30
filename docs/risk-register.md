# Risk Register: Trainers Store (AWS)

**Standard 9: Risk and control assessment**

Each risk comes from the [shared-responsibility gaps](shared-responsibility.md#what-this-matrix-showed-me-gaps-i-own), the [data-flow review](data-flow.md#6-improvements-feed-into-the-risk-register) or the [threat model](threat-model.md). Owner of every row: me (single-person project).

**Scoring:** Likelihood (L) and Impact (I) from 1 (low) to 3 (high); **Rating = L × I** (1–2 low, 3–4 medium, 6–9 high). Impact is judged for a demo shop with no personal data; real customers would raise most impacts.
Scores reviewed and agreed by the owner on 20 Dec 2026.

| ID | Risk | L | I | Rating | Controls in place | Treatment and planned action | Standard | Status |
|---|---|---|---|---|---|---|---|---|
| R1 | **CloudFront → EC2 over HTTP**, and the prefix list admits *any* CloudFront distribution, so traffic to EC2 could be read or the origin called through someone else's distribution | 1 | 2 | 2 Low | SG: port 80 from CloudFront prefix list only; Node on `127.0.0.1` | **Reduce:** secret custom origin header checked by Nginx; HTTPS-only origin (ACM on an ALB, or Nginx TLS) | 2, 6, 8 | Open |
| R2 | **App → RDS without enforced TLS**: DB traffic inside the VPC is unencrypted | 1 | 2 | 2 Low | RDS not public; 3306 from EC2 SG only | **Reduce:** `ssl: { ca: <RDS CA bundle> }` in the mysql2 pool; `require_secure_transport=ON` in the parameter group | 6 | Open |
| R3 | **Images bucket is public**: listing, hot-linking, or an accidental upload of non-public files becomes public at once | 2 | 1 | 2 Low | Contains only public catalogue images | **Reduce:** serve images via CloudFront + OAC, turn on Block Public Access | 2, 6 | Open |
| R4 | **EC2 root EBS volume is not encrypted** (confirmed Dec 2026): it holds app logs and the `.env` (no secrets since 30 Dec 2026) | 1 | 2 | 2 Low | RDS and its snapshots encrypted at rest; no DB password or admin key on disk; IAM limits who can snapshot or attach volumes | **Reduce:** turn on EBS encryption by default in eu-west-2 so new volumes are encrypted; rebuild the server with encrypted volumes in Terraform (R7) | 6 | Open |
| R5 | **Weak audit trail**: app logs only on the instance (pm2), no CloudTrail trail or alarms; a snapshot share or secret read would go unnoticed | 2 | 2 | 4 Medium | CloudTrail event history (90 days, default) | **Reduce:** CloudTrail trail to S3, CloudWatch Logs agent, alarms on `ModifyDBSnapshotAttribute` / `CopyDBSnapshot` and unusual `GetParameter` | 7 | Open |
| R6 | **App-level secret and API hardening**: `CORS_ORIGIN` defaults to `*`; `POST /products` accepts a product with no name or price. Fixed 30 Dec 2026: the admin key sat in `.env` on disk and was compared with `!==` (not constant-time) | 1 | 2 | 2 Low | Admin key required to add products, replaced with a new one held in Parameter Store and compared with `crypto.timingSafeEqual`; rate limit; same-origin in production | **Reduce:** set `CORS_ORIGIN` to the CloudFront domain; validate the `POST /products` body | 5, 8 | Open (admin key fixed 30 Dec 2026) |
| R7 | **Untested restore and a hand-built server**: the RDS restore has never been run; EC2 is manually patched with no backups, so a lost instance means a slow manual rebuild | 2 | 2 | 4 Medium | RDS: 7-day automated backups, window 21:00–21:30 UTC (both set 19 Dec 2026), fresh manual snapshot `trainers-db-s1` (19 Dec 2026); pm2 auto-restart; `/health`; README rebuild steps | **Reduce:** run and time a restore test from `trainers-db-s1`; delete the stale June 2026 snapshot; SSM Patch Manager; AWS Backup / AMI; rebuild with Terraform | 11, 12 | Open (RDS backup settings fixed 19 Dec 2026) |
| R8 | **Account or operator compromise**: stolen console or CLI credentials could delete the DB, share snapshots or run up a bill | 1 | 3 | 3 Medium | MFA on the root user and on my own IAM user; day-to-day work uses my IAM user, never root; `aws login` temporary credentials (no access keys on disk); no SSH; Budgets £10 alert; nightly stop. Other IAM users are practice accounts, not real people | **Reduce:** MFA on each practice IAM user (planned exercise); least-privilege review of their policies, deleting any unused users or access keys | 4 | Open |

## Accepted risks (not tracked as open)

- **Single AZ, single instance, no WAF:** availability and DDoS resilience are accepted for a demo that runs a few hours a week. Production design: ALB + Auto Scaling across 2 AZs, RDS Multi-AZ, AWS WAF (see the [README trade-offs](../README.md#trade-offs--what-id-do-for-production)).
