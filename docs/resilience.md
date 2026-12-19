# Operational Resilience: Trainers Store (AWS)

**Standard 11: Operational resilience**

> The snapshot → delete → restore process is the plan for breaks longer than 7 days ([README](../README.md#cost-35month-when-used-a-few-hours-a-week), [LESSONS](../LESSONS.md#lesson-6-cost-thinking-finops)). **A restore has not been confirmed as done**, so section 2 is a test plan with blank results, to be filled in after the first timed restore.

## 1. Recovery objectives

| | Target | How it's met | Basis |
|---|---|---|---|
| **RTO** from a normal stop | ≤ 20 min | `scripts/aws-start.sh`: RDS start (5–10 min) → EC2 → re-point CloudFront (a few min) → `/health` | Script timings in the repo |
| **RTO** from a deleted DB (snapshot restore) | ≤ 45 min | Runbook below | Target only: not yet measured (section 2) |
| **RPO** while running | ≤ 5 min | RDS automated backups allow point-in-time restore within the retention window, now **7 days** (raised from 1 day on 19 Dec 2026) | AWS documented behaviour; retention confirmed in the console |
| **RPO** across a long break | 0 | The final snapshot is taken after the app is stopped, so nothing changes after it | |

Single AZ is accepted: an AZ outage means a restore into another AZ, within the snapshot-restore RTO.

## 2. Restore test: plan and record

**Why:** a stopped RDS instance starts again on its own after 7 days and bills until it's stopped again. For a long break, a snapshot costs only storage: the DB is snapshotted, deleted, and later restored **with the same identifier** (`trainers-db1`). The same identifier gives the same endpoint, so `.env` on EC2 and the app need no change. Until it has been done once and timed, the snapshot-restore RTO above is a target, not a measured result.

**What exists today (from the RDS console, 19 Dec 2026):**

| Item | Value |
|---|---|
| Current recovery point | Manual snapshot **`trainers-db-s1`**, created **19 Dec 2026, 12:11 UTC**, not a copy (source region N/A) |
| Instance it was taken from | `trainers-db1`, created 9 July 2026, 19:41 (UTC+1) |
| Encryption | Enabled |
| Automated backup retention | **7 days** (raised from 1 day on 19 Dec 2026) |
| Backup window | **21:00–21:30 UTC** (moved from 22:45–23:15, which ran into the 23:00 nightly stop) |
| Old snapshot | 12 June 2026, 15:48 (UTC+1), from an earlier instance created that day. **Stale:** predates the July instance, the `orders` table and the nightly stops. Planned for deletion; do not restore from it |

So there is now a current recovery point, but **no restore from it has been done yet**. RDS takes no automated backup while stopped, so automated backups only happen on days the DB is running at 21:00 UTC; take a manual snapshot before any change or long break.

**Status of the restore test:** not yet done. Run the [runbook](#3-runbook-restore-the-database-from-a-snapshot) once, then fill in:

| Item | Result |
|---|---|
| Snapshot used | (not yet run): `trainers-db-s1`, or a fresher one from runbook step 2 |
| Date of restore | (not yet run) |
| Instance settings after restore | Expected: `db.t4g.micro`, Single-AZ, 20 GB gp3, Public access **No**, RDS security group only |
| Time from "Restore" to `Available` | (not yet run) |
| Time to `/health` = `{"status":"ok","db":"ok"}` through CloudFront | (not yet run) |
| Data check | Expected: same product count as before, earlier orders present |
| Issues hit | (not yet run) |

**What a passing test proves:** the database can be rebuilt from a backup in a known time, with the data intact and the network locks (private, SG-only) back in place, at near-zero idle cost.

**Watch for:** a restore does **not** reuse the old instance's settings automatically. The restore can pick the VPC's *default* security group unless you choose one, so the security group and Public access must be checked by hand every time.

## 3. Runbook: restore the database from a snapshot

**Use when:** returning from a long break, or the DB is lost or corrupted. **Needs:** AWS console or CLI with RDS rights, region eu-west-2.

1. **Note the data, then stop traffic:** while the site is up, note how many trainers `GET /products` returns and their stock. Then stop EC2 (EC2 → Stop, or `aws ec2 stop-instances`) so nothing writes. Leave RDS running for step 2.
2. **Take a fresh manual snapshot** (skip only if the DB is already gone):
   ```bash
   aws rds create-db-snapshot --db-instance-identifier trainers-db1 \
     --db-snapshot-identifier trainers-db1-manual-$(date +%Y%m%d-%H%M)
   aws rds wait db-snapshot-available --db-snapshot-identifier trainers-db1-manual-<...>
   ```
3. **If the old instance still exists** (corruption case): rename it (`trainers-db1-old`) so the identifier is free. Do not delete it until step 7 passes.
4. **Restore:** RDS → Snapshots → pick the snapshot from step 2 (if the DB was already gone, the newest snapshot; never the stale June 2026 one) → **Restore**. Or:
   ```bash
   aws rds restore-db-instance-from-db-snapshot \
     --db-instance-identifier trainers-db1 \
     --db-snapshot-identifier <SNAPSHOT-NAME> \
     --db-instance-class db.t4g.micro --no-multi-az --no-publicly-accessible \
     --vpc-security-group-ids <RDS-SG-ID> --db-subnet-group-name <SUBNET-GROUP>
   aws rds wait db-instance-available --db-instance-identifier trainers-db1
   ```
   For a point-in-time restore instead, use `restore-db-instance-to-point-in-time` with the same options.
5. **Check the settings:** Public access = **No**; security group = the RDS SG only; backup retention 7 days; backup window 21:00–21:30 UTC; encryption enabled.
6. **Start the app:** `./scripts/aws-start.sh`. The endpoint is unchanged, so no `.env` edit.
7. **Verify:** `https://<id>.cloudfront.net/health` returns `{"status":"ok","db":"ok"}`; trainers and stock match step 1; one test order succeeds and lowers stock.
8. **Clean up and record:** delete `trainers-db1-old` (if any) and stale manual snapshots such as the June 2026 one; write the date and timings in section 2.

**If it fails:** `/health` returns `db: <error>` → check the RDS SG allows 3306 from the EC2 SG, then the DB user and password (Parameter Store `/trainersdb1/dev/db-password`). 502 from CloudFront → Node isn't running: Session Manager → `pm2 status`, `pm2 logs trainers`.

**Taking the snapshot before a long break:**
```bash
./scripts/aws-stop.sh   # stop writes first
aws rds delete-db-instance --db-instance-identifier trainers-db1 \
  --final-db-snapshot-identifier trainers-db1-final-$(date +%Y%m%d)
```
The 23:00 schedules will fail harmlessly while the DB is gone; `aws-start.sh` will stop at the RDS step until it's restored.
