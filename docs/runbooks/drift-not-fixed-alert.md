# Runbook: "DriftWatch - drift not fixed in 10 min" is firing

**Meaning:** a resource has been NON_COMPLIANT for 10+ minutes. Automatic remediation did not fix it, or the rule has no auto-fix.

## 1. Find what is broken (2 min)

- Grafana → DriftWatch → *Recent compliance changes*: latest NON_COMPLIANT row (rule + resource)
- Or AWS Config → Rules → rule → Resources in scope (filter Noncompliant)

## 2. Check whether auto-fix ran (3 min)

- Resource status in Config:
  - **Action execution failed** → go to step 3
  - **No remediation status** → check the rule is set to *Automatic remediation*
- Systems Manager → Automation → Executions: look for a run by `AWSServiceRoleForConfig` at the drift time

## 3. Find the error (5 min)

- Failed SSM execution → open the failed step → error message
- No SSM execution → CloudTrail Event history → `StartAutomationExecution` → `errorCode` / `errorMessage`
  - `InvalidAutomationExecutionParametersException` → re-enter remediation parameters (role ARN, resource ID parameter)
  - `AccessDenied` → check `driftwatch-remediation-role` permissions and its trust (`ssm.amazonaws.com`)

## 4. Fix now

- Config → rule → Resources in scope → tick resource → **Remediate**, or run the runbook manually in Systems Manager with the same role.
- Confirm: resource COMPLIANT, Grafana *Open drift* back to 0, alert back to Normal.

## 5. Find who made the change

CloudTrail Event history → filter by resource name → the API call (e.g. `AuthorizeSecurityGroupIngress`, `PutBucketPolicy`) shows user, time and source IP. Talk to them before closing.

## 6. Afterwards

Write a short postmortem in `docs/postmortems/` if automation failed.
