---
title: "Cleanup"
weight: 6
chapter: false
pre: "<b>5.6. </b>"
---

Clean up only resources dedicated to the lab. Confirm the account, Regions, and tags before deletion. Export the evidence and decide which snapshots and data are needed for the presentation.

1. Disassociate the Web ACL, disable CloudFront, wait for **Deployed**, and then delete the lab distribution, OAC, and Web ACL.
2. Remove ECS scaling policies, set desired tasks to zero, and delete the service. Wait for tasks to stop before removing the lab cluster, ALB, target group, and ECR repository.
3. Delete RDS after retaining any needed backup and addressing deletion protection. Record snapshots to keep, since snapshots and backups may continue to incur charges.
4. Stop the lab CloudTrail before emptying the audit bucket. Clean up the frontend, file, and audit buckets after exporting data as needed. Check older versions and delete markers for versioned buckets.
5. Remove the dedicated Cognito pool, SSM parameters, alarms, SNS topic, log group, and IAM roles. Remove the SES identity only if it was created for the lab and has no remaining dependents.
6. Remove the S3 gateway endpoint, security groups, dependent routes, subnets, Internet Gateway, and VPC. Check attached ENIs if deletion is blocked.
7. Review remaining resources and Billing for public IPv4 addresses, snapshots, images, and retained logs. Keep the AWS Budget until billing data has caught up.
