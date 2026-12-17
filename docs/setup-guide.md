# Setup guide

Console steps used to build DriftWatch. Region: `us-east-2` throughout. Tag project resources `Project = DriftWatch`.

## 1. Account baseline

1. Root user: confirm MFA (account name → Security credentials).
2. Create an IAM user for daily work (console access, `AdministratorAccess`, MFA). Stop using root.
3. As root: Account → *IAM user and role access to Billing information* → Activate.
4. Billing → Budgets → monthly cost budget, $10, email alerts.

## 2. CloudTrail

CloudTrail → Trails → Create trail:

- Name `driftwatch-trail`, new S3 bucket
- SSE-KMS **off** (default SSE-S3 is free), log file validation **on**
- Management events, Read + Write; no data or Insights events
- Result: multi-region trail, logging

## 3. AWS Config

AWS Config → Get started (not 1-click):

- Recording strategy: specific resource types, continuous
  - `AWS::EC2::SecurityGroup`, `AWS::S3::Bucket`, `AWS::IAM::User`, `AWS::CloudTrail::Trail`
- Service-linked role; new delivery S3 bucket; no SNS topic
- Skip rules on the setup wizard

## 4. SNS

SNS → Topics → Create topic (Standard) `driftwatch-alerts` → Email subscription → confirm from the inbox.

## 5. Remediation role

1. IAM → Policies → Create policy (JSON) → `driftwatch-remediation-policy` (see [`config-rules/rules.md`](../config-rules/rules.md)).
2. IAM → Roles → Create role → AWS service → Systems Manager → attach the policy → `driftwatch-remediation-role`. Copy the ARN.

## 6. Config rules and remediation

1. AWS Config → Rules → Add rule → AWS managed: `restricted-ssh`, `s3-bucket-public-read-prohibited`, `cloudtrail-enabled`.
2. For the first two: tick the rule → Actions → Manage remediation:
   - Automatic remediation, 5 retries / 60 s
   - Action `AWS-DisableIncomingSSHOnPort22` (resource ID parameter `SecurityGroupIds`) or `AWS-DisableS3BucketPublicReadWrite` (`S3BucketName`)
   - AutomationAssumeRole: paste the role ARN cleanly (no spaces)
3. **Check every rule's remediation settings after any change.** An invalid parameter fails silently as "Action execution failed".

## 7. EventBridge

1. Rule `driftwatch-noncompliant-to-sns`, default bus, pattern [`eventbridge/drift-event-pattern.json`](../eventbridge/drift-event-pattern.json), target SNS `driftwatch-alerts`.
2. Rule `driftwatch-compliance-to-logs`, same pattern without the `newEvaluationResult` filter, target new log group `/aws/events/driftwatch`.
3. CloudWatch → Log groups → `/aws/events/driftwatch` → retention 1 month.

## 8. Grafana and Prometheus (local)

1. Install Docker Desktop.
2. IAM user `grafana-readonly`: no console access, `CloudWatchReadOnlyAccess`, one access key (application running outside AWS). Never commit the key.
3. `cd grafana && docker compose up -d`
4. Grafana (`localhost:3000`): data source CloudWatch (access & secret key, region `us-east-2`) → Save & test. Data source Prometheus (`http://prometheus:9090`).
5. Import `grafana/dashboards/driftwatch.json`; import dashboard ID `1860` for host metrics.
6. Alert rules (folder `DriftWatch`, evaluation every 1 m):
   - *DriftWatch - drift not fixed in 10 min*: open-drift query, **time range 1 day**, IS ABOVE 0, pending 10 m, no data → Normal, error → Error
   - *Prometheus target down*: `up == 0`, IS ABOVE -1, pending 1 m

## 9. Test

| Test | How | Expect |
|---|---|---|
| SSH drift | Test SG, add SSH from `0.0.0.0/0` | Email ~1–3 min, auto-fixed ~5 min |
| S3 drift | Empty test bucket, Block Public Access off, public-read bucket policy | Email ~1 min, auto-fixed ~4 min |
| Auto-fix failure | Switch `restricted-ssh` to manual, open SSH | Grafana alert fires after 10 min; switch back to automatic afterwards |
| Target down | `docker stop node-exporter` | Alert fires in ~2 min; `docker start node-exporter` |

## 10. After testing

- Turn on account-level S3 Block Public Access
- Delete or keep the empty test bucket and test security group
- `docker compose stop` when not using the dashboard
