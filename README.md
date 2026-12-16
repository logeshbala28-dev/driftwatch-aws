# DriftWatch AWS

**Detect, auto-fix and visualize risky configuration drift in AWS — built with AWS-native services and Grafana.**

> Status: 🚧 In progress — Session 1 of 6 (account setup)

---

## The problem

Configuration drift happens when settings in a live system change outside the approved process — and nobody notices until something breaks or leaks.

Typical examples:

- SSH (port 22) opened to the whole internet "for 5 minutes" and never closed
- An S3 bucket made public to share a single file
- Logging turned off during troubleshooting, leaving no record when an incident happens

Recent large outages (for example, the November 2026 FAA ground stop) involved settings that were enabled when they shouldn't have been, and took hours to trace. DriftWatch applies the same lesson to a cloud account: **catch risky changes fast, fix the common ones automatically, and keep a record of who changed what.**

## What DriftWatch does

| Without DriftWatch | With DriftWatch |
|---|---|
| Drift found days later, or after a breach | Detected within minutes |
| Someone fixes it manually | Common issues fixed automatically |
| "Who changed this?" is unknown | CloudTrail shows who, what and when |
| No visibility | Grafana dashboard of drift trends |
| Hard to prove compliance | Audit trail of every change and fix |

## Architecture

```
Risky change (e.g. SSH opened to 0.0.0.0/0)
        │
        ▼
CloudTrail + AWS Config ── record who changed what
        │
        ▼
AWS Config rule ── flags resource as NON_COMPLIANT
        │
        ▼
SSM remediation runbook ── reverts the change automatically
        │
        ▼
EventBridge ── routes compliance-change events
        │
        ├──► SNS ── email alert
        │
        └──► CloudWatch Logs ──► Grafana (Docker) ── dashboard + alerts
```

Full diagram and explanation: [`docs/architecture.md`](docs/architecture.md)

## Drift rules

| Rule (AWS-managed) | What it catches | Auto-fix |
|---|---|---|
| `restricted-ssh` | Security group allows SSH from `0.0.0.0/0` | Remove the open SSH rule |
| `s3-bucket-public-read-prohibited` | S3 bucket readable by the public | Block public access |
| `cloudtrail-enabled` | CloudTrail turned off | Alert (manual review) |

Details, reasoning and remediation for each rule: [`config-rules/rules.md`](config-rules/rules.md)

## Tech stack

| Tool | Role |
|---|---|
| AWS CloudTrail | Audit log of every API change |
| AWS Config | Records resource settings and evaluates drift rules |
| AWS Systems Manager (SSM) | Auto-remediation runbooks |
| Amazon EventBridge | Routes compliance events |
| Amazon SNS | Email alerts |
| Amazon CloudWatch Logs | Stores drift events for the dashboard |
| Grafana OSS (Docker) | Dashboard and alerting |
| Git + GitHub | Version control and documentation |

## Dashboard

_Screenshot coming in Session 4._

Planned panels:

- Drift events over time
- Rules that break most often
- Auto-fixed vs. still open
- Who made the change (from CloudTrail)
- Time from drift to fix

## Results

_To be filled in after testing (Session 3). Only measured values._

| Test scenario | Detected after | Fixed after | Alert received |
|---|---|---|---|
| SSH opened to 0.0.0.0/0 | — | — | — |
| S3 bucket made public | — | — | — |
| CloudTrail stopped | — | — | — |

## Postmortems

Write-ups of simulated incidents: [`docs/postmortems/`](docs/postmortems/)

## How to run it

1. Follow the console setup guide: [`docs/setup-guide.md`](docs/setup-guide.md)
2. Start Grafana locally:
   ```bash
   cd grafana
   docker compose up -d
   ```
3. Open `http://localhost:3000` and import `grafana/dashboards/driftwatch.json`

## Cost and security

- Runs in a single region: `us-east-2` (Ohio)
- A $10 AWS Budget alert is configured
- No EC2 instances, load balancers or NAT Gateways
- AWS Config records only security groups, S3 buckets and IAM users
- Grafana uses a read-only IAM user (`CloudWatchReadOnlyAccess`)
- No AWS keys or secrets are stored in this repository

## Limitations and trade-offs

- Auto-remediation can undo a legitimate change; in a real company, critical resources would need an approval step or an exception list.
- AWS Config evaluates after a change happens — it detects drift, it does not prevent it. Prevention would need IAM policies or Service Control Policies.
- This is a single-account lab. At company scale, AWS Security Hub, AWS Control Tower or a CSPM platform would aggregate findings across many accounts.

## Roadmap

- [x] Plan and architecture
- [X] Session 1 — Account setup (MFA, IAM admin, budget, CloudTrail, AWS Config)
- [ ] Session 2 — Config rules + auto-remediation + SNS alerts
- [ ] Session 3 — Break it on purpose and measure
- [ ] Session 4 — Grafana in Docker + dashboard
- [ ] Session 5 — Grafana alerts + dashboard export
- [ ] Session 6 — Postmortem, screenshots, final write-up

## Author

**Logesh Balakrishnan** — MS Information Technology (Cybersecurity), Governors State University
[LinkedIn](https://www.linkedin.com/in/logesh-balakrishnan)
