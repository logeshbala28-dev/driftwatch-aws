# Config rules

All rules are AWS-managed. Remediation runbooks are AWS-owned ("Owned by Amazon") and run with `driftwatch-remediation-role`.

## restricted-ssh

- **Checks:** no security group allows inbound TCP 22 from `0.0.0.0/0` (identifier `INCOMING_SSH_DISABLED`)
- **Trigger:** configuration change
- **Why it matters:** SSH open to the internet is scanned by bots within minutes and is a common breach path. Use Systems Manager Session Manager instead of open SSH.
- **Remediation:** automatic, `AWS-DisableIncomingSSHOnPort22`, 5 retries / 60 s
  - Resource ID parameter: `SecurityGroupIds`
  - AutomationAssumeRole: `arn:aws:iam::<ACCOUNT_ID>:role/driftwatch-remediation-role`
- **What the runbook does:** step 1 removes port 22 rules open to `0.0.0.0/0` or `::/0`; step 2 does the same for prefix lists. Idempotent.
- **Measured:** detected ~3 min after the change, compliant again ~5.5 min after the change.

## s3-bucket-public-read-prohibited

- **Checks:** no bucket allows public read through Block Public Access settings, bucket policy or ACL
- **Trigger:** configuration change + every 24 h
- **Why it matters:** public buckets are one of the most common sources of cloud data leaks.
- **Remediation:** automatic, `AWS-DisableS3BucketPublicReadWrite`, 5 retries / 60 s
  - Resource ID parameter: `S3BucketName`
- **What the runbook does:** enables *IgnorePublicAcls* and *RestrictPublicBuckets*. The public policy text remains but has no effect.
- **Measured:** detected ~1 min after the change, compliant again ~4 min after the change.

## cloudtrail-enabled

- **Checks:** a CloudTrail trail is enabled (identifier `CLOUD_TRAIL_ENABLED`)
- **Trigger:** periodic, 24 h
- **Why it matters:** turning off logging is a classic step to hide activity.
- **Remediation:** none on purpose — a human should investigate why logging stopped.
- **Requirement found during the build:** the Config recorder must include `AWS::CloudTrail::Trail`, or the rule evaluates successfully but stores no results.

## Remediation role policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "FixOpenSSH",
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeSecurityGroups",
        "ec2:RevokeSecurityGroupIngress",
        "ec2:GetManagedPrefixListEntries"
      ],
      "Resource": "*"
    },
    {
      "Sid": "FixPublicS3",
      "Effect": "Allow",
      "Action": [
        "s3:GetBucketPublicAccessBlock",
        "s3:PutBucketPublicAccessBlock"
      ],
      "Resource": "*"
    }
  ]
}
```

The role trusts `ssm.amazonaws.com`. It can only close access (revoke rules, enable Block Public Access), never open it.
