# Threat Model (STRIDE): Trainers Store (AWS)

**Standard 8: Secure-by-Design delivery**

**Scope:** the live stack in eu-west-2: CloudFront, the S3 site and images buckets, EC2 (Nginx → Node/Express), RDS MySQL, Parameter Store, Session Manager, EventBridge Scheduler and Budgets. **Out of scope:** the AWS account root user and the Mac used for operations (see R8 in the [risk register](risk-register.md)).
**Method:** walk the [data-flow diagram](data-flow.md) and ask the six STRIDE questions of each trust boundary. Risk IDs (R1–R8) point to the [risk register](risk-register.md).

**Trust boundaries:** ① internet → CloudFront · ② CloudFront → EC2 (HTTP :80) · ③ EC2 → RDS (3306) · ④ EC2 → Parameter Store (IAM) · ⑤ admin → AWS console / Session Manager · ⑥ browser → public images bucket.

| STRIDE | Threat in this app | Where | Controls in place | Gap / next step |
|---|---|---|---|---|
| **S**poofing | Someone bypasses CloudFront and calls EC2 directly | ② | EC2 SG allows port 80 **only** from the CloudFront origin-facing prefix list; Node bound to `127.0.0.1` | Any CloudFront distribution (not just mine) is in that prefix list. Add a secret origin header checked by Nginx (R1) |
| **S**poofing | Attacker guesses or steals the admin key and adds products | ① | `x-admin-key` required on `POST /products`; rate limit 300 req / 15 min / IP | Key is read from Parameter Store and compared in constant time. One shared key, so no record of who used it |
| **T**ampering | API traffic read or changed between CloudFront and EC2 | ② | Inside AWS network; SG restriction | Origin protocol is **HTTP**: move to HTTPS-only origin (R1) |
| **T**ampering | DB traffic read or changed between EC2 and RDS | ③ | RDS not public; 3306 from EC2 SG only | TLS not enforced: enable `ssl` in mysql2 + `require_secure_transport` (R2) |
| **T**ampering | SQL injection via product id or order items | ① | Parameterised queries everywhere; `parseInt` on ids; 100 KB body limit | None known |
| **T**ampering | Two orders race for the last pair (oversell) | ③ | Transaction with `SELECT … FOR UPDATE` | None known |
| **R**epudiation | No record of who changed infrastructure or read the secret | ④ ⑤ | CloudTrail event history (90 days, default) records `GetParameter` and console changes | No trail to S3, no alarms; app logs only on the instance (R5) |
| **I**nformation disclosure | DB password or admin key leaks from code or disk | ④ | SecureString in Parameter Store, read at startup by a role allowed these two parameters + `kms:Decrypt` via SSM only; `.env` git-ignored | None known. An old app copy and the shell history held the DB password until 30 Dec 2026: removed, and the password changed (R6) |
| **I**nformation disclosure | Images bucket listed or files hot-linked | ⑥ | Images are public catalogue data by design | Bucket is public: serve through CloudFront + OAC (R3) |
| **I**nformation disclosure | Snapshot or data at rest readable by the wrong party | ③ ⑤ | RDS (and its snapshots) encrypted at rest; snapshots stay in the account; IAM limits who can share them | EC2 root EBS volume is not encrypted (R4) |
| **D**enial of service | Request flood exhausts the single EC2 or the DB pool | ① | CloudFront (AWS Shield Standard), rate limiting, pool of 10 connections | No WAF, single instance, no autoscaling: accepted for a demo |
| **D**enial of service | Runaway bill (denial of wallet) | ⑤ | Budgets £10/month alert; nightly 23:00 stop of EC2 + RDS | Alert only, no automatic action beyond the nightly stop |
| **E**levation of privilege | Compromised app process uses the instance role to do more | ④ | Role allows only `ssm:GetParameter` on two parameters, `kms:Decrypt` via SSM, plus `AmazonSSMManagedInstanceCore` | OS patching is manual (R7) |
| **E**levation of privilege | Stolen operator credentials take over the account | ⑤ | MFA on root and on my own IAM user, which I use day to day (root is not used); `aws login` (temporary credentials, no access keys on disk); no SSH port | Other IAM users are practice accounts without MFA yet: MFA and a least-privilege review are planned (R8) |

## Security requirements that come out of this

1. Every hop that carries internal data uses TLS (R1, R2).
2. No secret is stored on disk or in git; secrets come from Parameter Store at runtime (R6).
3. EC2 accepts traffic only from **this** distribution, not from CloudFront in general (R1).
4. Every human and machine identity has only the permissions it needs; human sign-in uses MFA (R8).
5. Security-relevant actions leave a record outside the instance, with an alarm on snapshot sharing (R5).
6. Data at rest is encrypted (R4).
7. Dependencies have no known high or critical vulnerabilities at merge time (`npm audit`).

## How I'd explain it in an interview (≈30 seconds)

> "I drew the trust boundaries on the data-flow diagram and ran STRIDE across each one. The design already handles the big ones: one public entry point, a private database, parameterised SQL, row locks for checkout and a least-privilege role for the secret. The model surfaced three things I'd fix first: HTTP between CloudFront and EC2, no TLS to RDS, and the fact that the prefix list lets *any* CloudFront distribution reach my server. Each of those is a row in my risk register."
