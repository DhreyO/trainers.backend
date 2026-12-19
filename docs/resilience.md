# Operational Resilience: Trainers Store (AWS)

**Standard 11: Operational resilience**

> The repo records the snapshot → delete → restore process as the plan for breaks longer than 7 days ([README](../README.md#cost-35month-when-used-a-few-hours-a-week), [LESSONS](../LESSONS.md#lesson-6-cost-thinking-finops)), but not the details of the run itself. Every value marked **TODO** below is for the owner to fill in from the console or their notes.

## 1. Recovery objectives

| | Target | How it's met | Basis |
|---|---|---|---|
| **RTO** from a normal stop | ≤ 20 min | `scripts/aws-start.sh`: RDS start (5–10 min) → EC2 → re-point CloudFront (a few min) → `/health` | Script timings in the repo |
| **RTO** from a deleted DB (snapshot restore) | ≤ 45 min | Runbook below | TODO (owner to confirm): measured time from the restore |
| **RPO** while running | ≤ 5 min | RDS automated backups allow point-in-time restore within the retention window (1 day) | AWS documented behaviour; retention from `NEXT_STEPS.md` |
| **RPO** across a long break | 0 | The final snapshot is taken after the app is stopped, so nothing changes after it | |

Single AZ is accepted: an AZ outage means a restore into another AZ, within the snapshot-restore RTO.

## 2. Write-up: the RDS snapshot and restore

**Why:** a stopped RDS instance starts again on its own after 7 days and bills until it's stopped again. For a long break, a snapshot costs only storage, so the DB was snapshotted, deleted, and later restored **with the same identifier** (`trainers-db1`). The same identifier gives the same endpoint, so `.env` on EC2 and the app need no change.

| Item | Value |
|---|---|
| Date of snapshot / of restore | TODO (owner to confirm) |
| Snapshot name | TODO (owner to confirm), e.g. `trainers-db1-final-<date>` |
| Instance settings restored | `db.t4g.micro`, Single-AZ, 20 GB gp3, Public access **No**, RDS security group (3306 from EC2 SG only). TODO (owner to confirm): that these were chosen on restore |
| Time from "Restore" to `Available` | TODO (owner to confirm) |
| Time to `/health` = `{"status":"ok","db":"ok"}` through CloudFront | TODO (owner to confirm) |
| Data check | TODO (owner to confirm): product count matched (8 seeded trainers) and earlier orders were present |
| Issues hit | TODO (owner to confirm) |

**What it proves:** the database can be rebuilt from a backup in a known time, with the data intact and the network locks (private, SG-only) back in place. It also shows the cost trade-off works: near-zero idle cost for a few minutes' restore.

**Lessons to check against:** a restore does **not** reuse the old instance's settings automatically. The restore can pick the VPC's *default* security group unless you choose one, so the security group and Public access must be checked by hand every time.

## 3. Runbook: restore the database from a snapshot

**Use when:** returning from a long break, or the DB is lost or corrupted. **Needs:** AWS console or CLI with RDS rights, region eu-west-2.

1. **Stop traffic:** `./scripts/aws-stop.sh` (or confirm EC2 is stopped) so nothing writes during the restore.
2. **If the old instance still exists** (corruption case): rename it (`trainers-db1-old`) so the identifier is free. Do not delete it until step 7 passes.
3. **Restore:** RDS → Snapshots → pick the latest → **Restore**. Or:
   ```bash
   aws rds restore-db-instance-from-db-snapshot \
     --db-instance-identifier trainers-db1 \
     --db-snapshot-identifier <SNAPSHOT-NAME> \
     --db-instance-class db.t4g.micro --no-multi-az --no-publicly-accessible \
     --vpc-security-group-ids <RDS-SG-ID> --db-subnet-group-name <SUBNET-GROUP>
   aws rds wait db-instance-available --db-instance-identifier trainers-db1
   ```
   For a point-in-time restore instead, use `restore-db-instance-to-point-in-time` with the same options.
4. **Check the settings:** Public access = **No**; security group = the RDS SG only; backup retention 1 day; encryption as before.
5. **Start the app:** `./scripts/aws-start.sh`. The endpoint is unchanged, so no `.env` edit.
6. **Verify:** `https://<id>.cloudfront.net/health` returns `{"status":"ok","db":"ok"}`; the site lists the trainers; one test order succeeds and lowers stock.
7. **Clean up and record:** delete `trainers-db1-old` (if any) and old manual snapshots you no longer need; write the date and timings in section 2.

**If it fails:** `/health` returns `db: <error>` → check the RDS SG allows 3306 from the EC2 SG, then the DB user and password (Parameter Store `/trainersdb1/dev/db-password`). 502 from CloudFront → Node isn't running: Session Manager → `pm2 status`, `pm2 logs trainers`.

**Taking the snapshot before a long break:**
```bash
./scripts/aws-stop.sh   # stop writes first
aws rds delete-db-instance --db-instance-identifier trainers-db1 \
  --final-db-snapshot-identifier trainers-db1-final-$(date +%Y%m%d)
```
The 23:00 schedules will fail harmlessly while the DB is gone; `aws-start.sh` will stop at the RDS step until it's restored.
