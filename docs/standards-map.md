# Enterprise Cloud Standards: Evidence Map

How the Trainers Store project maps to 12 enterprise cloud engineering standards. Each row links to the evidence. The project is being improved step by step; status shows where it stands.

✅ evidence in place · 🟡 partly in place · ⬜ planned

| # | Standard | Status | Evidence |
|---|---|---|---|
| 1 | Cloud and shared responsibility | ✅ | [Shared-responsibility matrix](shared-responsibility.md), with gaps carried into the [risk register](risk-register.md) |
| 2 | Networking and private connectivity | 🟡 | [Architecture diagram](architecture.png), [security groups](../LESSONS.md#lesson-5-networking-and-security-defence-in-depth). Planned: subnets/CIDR on the diagram, Terraform |
| 3 | Environment and failure-domain isolation | ⬜ | Planned: dev and prod from the same Terraform, allowed/denied flows table |
| 4 | Identity and least privilege | 🟡 | Least-privilege EC2 and scheduler roles, Session Manager ([README](../README.md#4-iam-role-for-ec2)). Planned: user/operator/admin role matrix + test |
| 5 | Secrets and secure configuration | ✅ | DB password from Parameter Store at runtime, [`.env.example`](../.env.example), no secrets in git |
| 6 | Data protection | 🟡 | [Data-flow diagram](data-flow.md), [architecture diagram](architecture.png). Planned: TLS to origin and to RDS, private images bucket (risks R1–R4) |
| 7 | Logging, monitoring and auditability | ⬜ | Planned: CloudWatch dashboard, alarms, CloudTrail |
| 8 | Secure-by-Design delivery | ✅ | [Threat model (STRIDE) and security requirements](threat-model.md) |
| 9 | Risk and control assessment | ✅ | [Risk register](risk-register.md): 8 scored risks with controls and treatment |
| 10 | Architecture documentation | ✅ | [README](../README.md) as the design document: context, requirements, architecture, decisions, trade-offs, links to every document |
| 11 | Operational resilience | 🟡 | [RTO/RPO, snapshot/restore write-up and restore runbook](resilience.md), `/health` check. Open: record the measured restore time (TODO in that document) |
| 12 | Controlled change and evidence | 🟡 | Git history, pull requests, deploy scripts. Planned: Terraform, GitHub Actions with security scan, rollback steps |
