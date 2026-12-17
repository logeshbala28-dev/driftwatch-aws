# Architecture

DriftWatch has five stages. Every drift event passes through them in order.

```mermaid
flowchart TB
    subgraph AWS["AWS account (us-east-2)"]
        CT[CloudTrail<br/>driftwatch-trail]
        CFG[AWS Config recorder<br/>SG, S3, IAM user, CloudTrail trail]
        R1[restricted-ssh]
        R2[s3-bucket-public-read-prohibited]
        R3[cloudtrail-enabled]
        SSM[SSM Automation<br/>driftwatch-remediation-role]
        EB[EventBridge default bus]
        SNS[SNS driftwatch-alerts]
        CWL[CloudWatch Logs<br/>/aws/events/driftwatch]
    end
    subgraph MAC["Docker on Mac"]
        GF[Grafana<br/>DriftWatch dashboard + alerts]
        PR[Prometheus]
        NE[node-exporter]
    end
    CFG --> R1 & R2 & R3
    R1 -->|NON_COMPLIANT| SSM
    R2 -->|NON_COMPLIANT| SSM
    SSM -->|fix| CFG
    R1 & R2 & R3 --> EB
    EB -->|NON_COMPLIANT only| SNS --> EMAIL[Email]
    EB -->|all changes| CWL
    CWL -->|read-only IAM user| GF
    NE --> PR --> GF
```

## Stages

1. **Record.** CloudTrail logs every API call (who, what, when, from where). AWS Config saves each recorded resource's settings and a new version on every change. CloudTrail answers "who did it"; Config answers "is it allowed".
2. **Detect.** AWS-managed Config rules mark resources COMPLIANT or NON_COMPLIANT. `restricted-ssh` reacts to changes; `s3-bucket-public-read-prohibited` reacts to changes and re-checks every 24 h; `cloudtrail-enabled` is periodic (24 h).
3. **Fix.** Automatic remediation starts an AWS-owned SSM runbook with `driftwatch-remediation-role` (least privilege). The resource returns to COMPLIANT.
4. **Alert.** EventBridge sends NON_COMPLIANT events to SNS (email) and all compliance changes to CloudWatch Logs (1-month retention).
5. **Show.** Grafana reads the log group with Logs Insights queries. Prometheus scrapes node-exporter, Grafana and itself every 15 s.

## Alerting design

| Alert | Source | Fires when | Pending |
|---|---|---|---|
| SNS email | AWS | Any rule turns NON_COMPLIANT | None |
| DriftWatch - drift not fixed in 10 min | Grafana (CloudWatch Logs) | A resource's latest status is still NON_COMPLIANT | 10 min |
| Prometheus target down | Grafana (Prometheus) | `up == 0` for any target | 1 min |

Auto-fix normally closes drift in about 5 minutes, so the 10-minute alert stays quiet. It fires only when automation fails — alerting on what needs a human, not on everything.

The "open drift" query looks back 24 hours because Config emits an event only when status *changes*; a 10-minute window would lose the event while the drift is still open.

```
stats latest(detail.newEvaluationResult.complianceType) as status by detail.resourceId
| filter status = "NON_COMPLIANT"
| stats count(*) as open_drift
```
