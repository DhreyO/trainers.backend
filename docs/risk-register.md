# Risk Register: Trainers Store (AWS)

**Standard 9: Risk and control assessment**

Each risk comes from the [shared-responsibility gaps](shared-responsibility.md#what-this-matrix-showed-me-gaps-i-own), the [data-flow review](data-flow.md#6-improvements-feed-into-the-risk-register) or the [threat model](threat-model.md). Owner of every row: me (single-person project).

**Scoring:** Likelihood (L) and Impact (I) from 1 (low) to 3 (high); **Rating = L × I** (1–2 low, 3–4 medium, 6–9 high). Impact is judged for a demo shop with no personal data; real customers would raise most impacts.
> TODO (owner to confirm): the L and I scores are a first proposal written from the repo, not agreed scores.

| ID | Risk | L | I | Rating | Controls in place | Treatment and planned action | Standard | Status |
|---|---|---|---|---|---|---|---|---|
| R1 | **CloudFront → EC2 over HTTP**, and the prefix list admits *any* CloudFront distribution, so traffic to EC2 could be read or the origin called through someone else's distribution | 1 | 2 | 2 Low | SG: port 80 from CloudFront prefix list only; Node on `127.0.0.1` | **Reduce:** secret custom origin header checked by Nginx; HTTPS-only origin (ACM on an ALB, or Nginx TLS) | 2, 6, 8 | Open |
| R2 | **App → RDS without enforced TLS**: DB traffic inside the VPC is unencrypted | 1 | 2 | 2 Low | RDS not public; 3306 from EC2 SG only | **Reduce:** `ssl: { ca: <RDS CA bundle> }` in the mysql2 pool; `require_secure_transport=ON` in the parameter group | 6 | Open |
| R3 | **Images bucket is public**: listing, hot-linking, or an accidental upload of non-public files becomes public at once | 2 | 1 | 2 Low | Contains only public catalogue images | **Reduce:** serve images via CloudFront + OAC, turn on Block Public Access | 2, 6 | Open |
| R4 | **Encryption at rest not verified** for RDS (and its snapshots) and the EC2 EBS volume | 2 | 2 | 4 Medium | Snapshots stay in the account; IAM limits access | **Reduce:** check RDS → Configuration → Encryption and EC2 → Volumes; if off, restore from an encrypted snapshot copy. TODO (owner to confirm): current setting | 6 | Open |
| R5 | **Weak audit trail**: app logs only on the instance (pm2), no CloudTrail trail or alarms; a snapshot share or secret read would go unnoticed | 2 | 2 | 4 Medium | CloudTrail event history (90 days, default) | **Reduce:** CloudTrail trail to S3, CloudWatch Logs agent, alarms on `ModifyDBSnapshotAttribute` / `CopyDBSnapshot` and unusual `GetParameter` | 7 | Open |
| R6 | **App-level secret and API hardening**: `ADMIN_KEY` sits in `.env` on disk and is compared with `!==` (not constant-time); `CORS_ORIGIN` defaults to `*` | 1 | 2 | 2 Low | Admin key required for writes; rate limit; same-origin in production | **Reduce:** move `ADMIN_KEY` to Parameter Store; `crypto.timingSafeEqual`; set `CORS_ORIGIN` to the CloudFront domain | 5, 8 | Open |
| R7 | **Single, hand-built EC2 with manual patching and no backups**: an unpatched OS, or a lost instance means a slow manual rebuild | 2 | 2 | 4 Medium | pm2 auto-restart and boot start; `/health` check; README rebuild steps | **Reduce:** SSM Patch Manager weekly baseline; AWS Backup / AMI; rebuild with Terraform | 11, 12 | Open |
| R8 | **Account or operator compromise**: stolen console or CLI credentials could delete the DB, share snapshots or run up a bill | 1 | 3 | 3 Medium | MFA on the root user; `aws login` temporary credentials (no access keys on disk); no SSH; Budgets £10 alert; nightly stop | **Reduce:** check IAM users / IAM Identity Center sign-ins and turn on MFA for each; no root use day to day. TODO (owner to confirm): MFA on non-root sign-ins | 4 | Open |

## Accepted risks (not tracked as open)

- **Single AZ, single instance, no WAF:** availability and DDoS resilience are accepted for a demo that runs a few hours a week. Production design: ALB + Auto Scaling across 2 AZs, RDS Multi-AZ, AWS WAF (see the [README trade-offs](../README.md#trade-offs--what-id-do-for-production)).
- **Untested restore:** the snapshot-restore time is a target until the first timed test ([resilience](resilience.md#2-restore-test-plan-and-record)); tracked under standard 11.
- **Short backup history:** 1-day automated backup retention means point-in-time restore reaches back only one day (see [resilience](resilience.md)).
