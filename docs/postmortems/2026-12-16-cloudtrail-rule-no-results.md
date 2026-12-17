# Postmortem: cloudtrail-enabled rule showed no results

**Date:** 16 December 2026 · **Status:** resolved

## Summary

The `cloudtrail-enabled` rule showed "–" (no compliance result) for about 12 hours although its last evaluation was "Successful" and a multi-region trail was logging. Root cause: the AWS Config recorder did not include `AWS::CloudTrail::Trail`, so the rule's result was not stored. Adding the resource type fixed it.

## Timeline (CST / UTC)

| Time | Event |
|---|---|
| 23:52 (15 Dec) / 05:52 UTC | Rule created |
| 00:21 / 06:21 UTC | First evaluation: successful, "No results available" |
| ~01:17 | Console "Re-evaluate" clicked; no new run recorded |
| 11:58 | CloudShell: `describe-config-rule-evaluation-status` → last success 06:21 UTC; `get-compliance-details-by-config-rule` → `EvaluationResults: []` |
| 12:05 / 18:00 UTC | `start-config-rules-evaluation` → new successful run, still zero results of any type (COMPLIANT, NON_COMPLIANT, NOT_APPLICABLE) |
| ~12:10 | `AWS::CloudTrail::Trail` added to the recorder |
| 12:20:46 | Rule → COMPLIANT |

## Root cause

The recorder had been narrowed to three resource types to reduce cost. The rule checks CloudTrail trails, which were not recorded, so its evaluation had no recorded resource to attach a result to.

## Lessons

- When narrowing the Config recorder, include every resource type the rules evaluate.
- "Evaluation successful" does not mean "result stored". The AWS CLI shows what the console hides.
- `get-compliance-details-by-config-rule` accepts at most three compliance types per call, and not INSUFFICIENT_DATA.

## Commands used

```bash
aws configservice describe-config-rule-evaluation-status --config-rule-names cloudtrail-enabled
aws configservice start-config-rules-evaluation --config-rule-names cloudtrail-enabled
aws configservice get-compliance-details-by-config-rule --config-rule-name cloudtrail-enabled --compliance-types NOT_APPLICABLE COMPLIANT NON_COMPLIANT
```
