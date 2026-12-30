# Day 23: IAM Home Alone

**Cybersecurity concepts learned:** Cloud security, IAM, Role assumption, S3, Lambda

> **Sources:** *Room content* comes from a public walkthrough. *Extra context* is added study material. *My experience* is from my own notes.

## 1. Lab Overview
**Room content.** AWS privilege escalation through a chain of role assumptions, storage access and a Lambda function.

## 2. Learning Objectives
Read IAM permissions, follow role chains and recognise exposed secrets.

## 3. Concepts and Technical Definitions
**IAM.** AWS service controlling identities and permissions.

**User, role, policy.** A user is a long-term identity; a role is assumed for temporary credentials; a policy states allowed or denied actions.

**AssumeRole.** STS operation that returns temporary credentials for a role, subject to permissions and the role's trust policy.

**S3.** Object storage organised in buckets.

**Lambda.** Runs code without you managing servers.

## 4. Tools and Technologies
**AWS web console** and **AWS CLI** both manage resources. The room shows both.

## 5. Commands and Syntax
```bash
aws sts get-caller-identity
aws iam list-roles
aws sts assume-role --role-arn ROLE_ARN --role-session-name lab
aws s3 ls s3://BUCKET
aws lambda invoke --function-name NAME --cli-binary-format raw-in-base64-out --payload '{"key":"value"}' out.json
```
They show the current identity, list roles, request temporary credentials, list objects and run a function. `--role-arn` names the role and `--payload` supplies input. After assume-role, the returned credentials must be configured before later commands use them. Capitalised values and the payload are placeholders.

## 6. Practical Methodology
1. Review users, roles and policies.
2. Assume the permitted role.
3. Read its accessible bucket.
4. Assume the next role named there.
5. Invoke the function with the recovered input.

## 7. Important Technical Points
**Extra context** (may go beyond the room).

Restrict trust policies and permissions, keep secrets in a secrets manager and monitor AssumeRole events in CloudTrail. Never publish access keys.

## 8. Findings and Observations
**Room content.** Permitted role changes and a stored password combined to unlock the simulated controls.

**My experience.** This was one of my toughest rooms. Cloud security was harder than I expected.

## 9. Challenges and Troubleshooting
**My experience.** Cloud terminology, how cloud infrastructure works and its security implications.

**Extra context (common fixes).** AccessDenied: confirm the active identity and both permission and trust policies. Expired token: assume the role again.

## 10. Key Takeaways
**My takeaway.** Cloud security depends heavily on identity, permissions and secure configuration.

## 11. Important Keywords
- **ARN:** AWS resource identifier.
- **Trust policy:** who may assume a role.
- **Temporary credentials:** expiring keys and session token.

## 12. Further Learning
CloudTrail, IAM Access Analyzer and Secrets Manager.
