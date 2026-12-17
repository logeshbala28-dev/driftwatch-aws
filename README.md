# DriftWatch AWS

**Detect, auto-fix and visualize risky configuration drift in AWS — built with AWS-native services, Grafana and Prometheus.**

> Status: ✅ Complete — built and tested 15–17 December 2026

![DriftWatch dashboard](screenshots/01-grafana-dashboard.png)

---

## The problem

Configuration drift happens when a live setting is changed outside the approved process and nobody notices until something breaks or leaks:

- SSH (port 22) opened to the whole internet "for 5 minutes" and never closed
- An S3 bucket made public to share one file
- Logging turned off during troubleshooting, leaving no record when an incident happens

The November 2026 outage wave (including the FAA ground stop) showed the same pattern at scale: a setting that should not have been enabled, and hours spent finding it. DriftWatch applies that lesson to an AWS account: **catch risky changes in minutes, fix the common ones automatically, alert a human only when automation fails, and keep a record of who changed what.**

## Results (measured, from CloudWatch Logs)

| Test | Drift caused | Detected | Back to compliant | Total |
|---|---|---|---|---|
| SSH opened to `0.0.0.0/0` | 01:10 | 01:13:08 | 01:15:26 | ~5.5 min |
| S3 bucket made public | 01:45 | 01:46:07 | 01:49:18 | ~4 min |
| Auto-fix disabled (failure test) | 11:50 | 11:50:53 | — | Grafana alert fired after 10 min (12:10:20) |
| Prometheus target stopped | 12:42 | 12:42:25 | — | Grafana alert fired in ~2 min |

- The SSH remediation runbook itself ran in **7 seconds**.
- Dashboard over the test period: **4 drift events detected, 4 fixed, 0 open**.
- Times are CST, 16–17 December 2026. Full timeline: [`docs/postmortems/`](docs/postmortems/).

## Architecture

```mermaid
flowchart LR
    A[Risky change<br/>e.g. SSH open to 0.0.0.0/0] --> B[CloudTrail<br/>who / what / when]
    A --> C[AWS Config<br/>records settings]
    C --> D{Config rule<br/>NON_COMPLIANT?}
    D -->|yes| E[SSM runbook<br/>auto-fix]
    E --> C
    D --> F[EventBridge]
    F -->|NON_COMPLIANT| G[SNS email]
    F -->|all changes| H[CloudWatch Logs]
    H --> I[Grafana dashboard<br/>+ alert if not fixed in 10 min]
    J[Prometheus + node-exporter] --> I
```

| Stage | Service | Name in this project |
|---|---|---|
| Record | CloudTrail, AWS Config | `driftwatch-trail`, Config recorder |
| Detect | AWS Config managed rules | `restricted-ssh`, `s3-bucket-public-read-prohibited`, `cloudtrail-enabled` |
| Fix | Systems Manager Automation | `AWS-DisableIncomingSSHOnPort22`, `AWS-DisableS3BucketPublicReadWrite` |
| Alert | EventBridge → SNS | `driftwatch-noncompliant-to-sns` → `driftwatch-alerts` |
| Store | EventBridge → CloudWatch Logs | `driftwatch-compliance-to-logs` → `/aws/events/driftwatch` |
| Show | Grafana (Docker) | `DriftWatch` dashboard + 2 alert rules |
| Self-monitor | Prometheus + node-exporter (Docker) | `Prometheus target down` alert |

Details: [`docs/architecture.md`](docs/architecture.md)

## Drift rules

| Rule | Catches | Response |
|---|---|---|
| `restricted-ssh` | Security group allows SSH from `0.0.0.0/0` | Auto-fix: remove the rule |
| `s3-bucket-public-read-prohibited` | Bucket readable by the public | Auto-fix: enable Block Public Access (ignore public ACLs and policies) |
| `cloudtrail-enabled` | CloudTrail turned off | Alert only — a human should ask why logging stopped |

Details: [`config-rules/rules.md`](config-rules/rules.md)

## Screenshots

| Drift detected | Auto-fixed by AWS Config | Security group after fix |
|---|---|---|
| ![](screenshots/04-ssh-drift-detected.png) | ![](screenshots/05-auto-remediation-by-config.png) | ![](screenshots/06-ssh-rule-removed.png) |

| Root cause found in CloudTrail | Compliance timeline | Alert firing |
|---|---|---|
| ![](screenshots/07-cloudtrail-root-cause.png) | ![](screenshots/08-compliance-timeline.png) | ![](screenshots/09-alert-firing.png) |

| All rules compliant | Prometheus targets | Host metrics (dashboard 1860) |
|---|---|---|
| ![](screenshots/03-config-rules-compliant.png) | ![](screenshots/10-prometheus-targets.png) | ![](screenshots/11-node-exporter-dashboard.png) |

## Troubleshooting stories

1. **Auto-fix failed on the first test.** CloudTrail showed `StartAutomationExecution` failing with `InvalidAutomationExecutionParametersException`. A manual SSM run with the same role succeeded in 7 seconds, proving the role and runbook were fine. Root cause: invalid remediation parameters; re-entering them fixed it.
2. **A Config rule evaluated "successfully" but showed no results.** AWS CLI in CloudShell confirmed zero stored evaluations. Root cause: the recorder did not include `AWS::CloudTrail::Trail`. Adding it fixed the rule.
3. **A permission the tests never used.** Reading the runbook code showed it calls `ec2:GetManagedPrefixListEntries`; added before it could break a real fix.
4. **Monitoring bugs found while testing alerts.** A panel with no log group showed a misleading "0", and a 10-minute alert window could never fire because Config logs only state *changes*. Both fixed and documented.

Postmortems: [`docs/postmortems/`](docs/postmortems/)

## How to run it

1. Build the AWS side: [`docs/setup-guide.md`](docs/setup-guide.md)
2. Start the local monitoring stack:
   ```bash
   cd grafana
   docker compose up -d
   ```
3. Grafana: `http://localhost:3000` · Prometheus: `http://localhost:9090`
4. In Grafana, add a CloudWatch data source (read-only IAM user, region `us-east-2`) and a Prometheus data source (`http://prometheus:9090`).
5. Import `grafana/dashboards/driftwatch.json` and choose your CloudWatch data source. Replace `<ACCOUNT_ID>` in the log group ARNs with your account ID.

## Cost and security

- Single region (`us-east-2`); $10 AWS Budget alert; month-to-date spend stayed around $0.02
- No EC2 instances, load balancers or NAT Gateways
- Config records only 4 resource types (security groups, S3 buckets, IAM users, CloudTrail trails)
- Remediation role is least-privilege: it can only remove inbound rules and enable Block Public Access
- Grafana uses a separate read-only IAM user (`CloudWatchReadOnlyAccess`)
- No keys or secrets in this repo (`.gitignore` blocks key files, `.env`, CSVs); account ID replaced with `<ACCOUNT_ID>`

## Limitations and trade-offs

- **Detects, does not prevent.** Config acts after a change. Prevention needs IAM/SCP guardrails or account-level S3 Block Public Access.
- **Auto-fix can undo legitimate changes.** In a real company, critical resources need exceptions or an approval step.
- **AWS control plane only.** Changes inside servers (files, services) are not seen.
- **Single account and region.** At scale, AWS Security Hub, Control Tower or a CSPM platform would aggregate findings.
- **Grafana cannot alert on itself being down** ("who watches the watcher"). Prometheus or an external check should watch Grafana in production.
- **Grafana email is not configured** (no SMTP); alert emails come from AWS SNS.
- **node-exporter on macOS** reports Docker Desktop's Linux VM, not macOS itself; root filesystem metrics are unavailable.

## Roadmap

- [x] Account setup, rules, auto-remediation, alerts
- [x] Drift tests with measured results
- [x] Grafana dashboard + "drift not fixed" alert
- [x] Prometheus + node-exporter + "target down" alert
- [ ] Custom SSM runbook (e.g. full S3 cleanup or RDP 3389)
- [ ] Same pattern on Azure (Azure Policy)
- [ ] DriftWatch for Kubernetes (Argo CD + Kyverno)

## Author

**Logesh Balakrishnan** — MS Information Technology (Cybersecurity), Governors State University
[LinkedIn](https://www.linkedin.com/in/logesh-balakrishnan)
