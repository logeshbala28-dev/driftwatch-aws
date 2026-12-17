# Postmortem: automatic remediation failed on first tests

**Date:** 16 December 2026 · **Severity:** lab test (no real exposure) · **Status:** resolved

## Summary

During the first SSH and S3 drift tests, AWS Config detected the drift and sent the alert email, but automatic remediation did not run. The resources stayed NON_COMPLIANT until fixed manually. Root cause was an invalid value in the Config remediation parameters. After re-entering the parameters, both tests were fixed automatically in about 4–6 minutes.

## Impact

- Test security group `driftwatch-test-sg` had SSH open to `0.0.0.0/0` for ~27 minutes (no instance attached, so nothing was reachable).
- Test bucket `driftwatch-test-public-2802` was publicly readable for ~10 minutes (empty bucket).

## Timeline (CST)

| Time | Event |
|---|---|
| 00:37 | SSH opened on `driftwatch-test-sg` (Test 1, round 1) |
| 00:40:09 | `restricted-ssh` → NON_COMPLIANT; email received |
| 00:40:43 | Config called `StartAutomationExecution` → `InvalidAutomationExecutionParametersException` |
| ~00:45 | Resource showed "Action execution failed"; nothing in SSM Automation |
| 01:01:31 | Manual SSM run of `AWS-DisableIncomingSSHOnPort22` with the same role → success in 7 s |
| 01:04:03 | `restricted-ssh` → COMPLIANT |
| — | Remediation parameters re-entered for `restricted-ssh` |
| 01:10 | SSH opened again (round 2) |
| 01:13:08 | NON_COMPLIANT |
| 01:14:01–01:14:08 | Remediation started by `AWSServiceRoleForConfig` → success |
| 01:15:26 | COMPLIANT |
| 01:28 | Bucket made public (Test 2, round 1) — same failure; S3 remediation not re-checked |
| 01:29:51 | NON_COMPLIANT |
| 01:36 | Manual remediation runs (6 clicks, idempotent) |
| 01:38:20 | COMPLIANT |
| — | S3 remediation parameters re-entered |
| 01:45 | Bucket made public again (round 2) |
| 01:46:07 | NON_COMPLIANT |
| ~01:47 | Remediation started by `AWSServiceRoleForConfig` → success |
| 01:49:18 | COMPLIANT |

## Root cause

SSM rejected the automation request because a parameter value supplied by the Config remediation configuration did not match the runbook's allowed pattern. The most likely value was the `AutomationAssumeRole` ARN (the runbook requires `^arn:aws[a-z0-9-]*:iam::\d{12}:role/...`). Re-entering the role ARN and confirming the resource ID parameter (`SecurityGroupIds`, `S3BucketName`) resolved it.

## How it was found

1. Config showed "Action execution failed" but no detail.
2. SSM Automation had no executions → the request never started.
3. CloudTrail Event history → `StartAutomationExecution` by `AwsConfigRemediation` → `InvalidAutomationExecutionParametersException`.
4. A manual run with the same runbook and role succeeded → role, trust and permissions were fine; the problem was the Config-side parameters.

## What went well

- Detection and email alerts worked on every test.
- CloudTrail made the root cause visible within minutes.
- The runbook is idempotent, so repeated manual clicks caused no harm.

## What went wrong

- After finding the SSH root cause, the same setting on the S3 rule was not checked before Test 2, so the same failure repeated.

## Action items

| Action | Status |
|---|---|
| Re-enter remediation parameters on both rules | Done |
| Add a pre-test checklist: verify every rule's remediation settings | Done (setup guide) |
| Add Grafana alert for drift not fixed within 10 minutes | Done, tested 17 Dec |
| Add `ec2:GetManagedPrefixListEntries` to the remediation role | Done |
