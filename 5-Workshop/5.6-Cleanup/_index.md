---
title: "Cleanup"
weight: 6
chapter: false
pre: "<b>5.6. </b>"
---

After capturing your demo evidence, remove workshop resources in reverse dependency order. Confirm account, Region, and resource names. Retain any snapshots or audit evidence you still need.

1. **CloudFront and WAF.** Disassociate the web ACL, disable the distribution, and wait for the change to deploy before deleting it. Delete the workshop OAC, SPA function, and global web ACL.
2. **ECS and ECR.** Remove scaling configuration, stop and delete the workshop ECS service, and wait for its tasks to stop. Delete the cluster, deregister and delete the lab task-definition revisions, then remove the ECR repository and images.
3. **ALB and target group.** Delete `project-f-alb`, wait for its listeners and dependencies to detach, and delete `project-f-backend-ecs`.
4. **RDS.** Retain a final snapshot when needed. Turn off deletion protection if enabled, delete the DB instance, then remove the lab DB subnet group and any unneeded snapshots.
5. **CloudTrail and S3.** Stop and remove the workshop trail. Back up any required objects. Empty and remove the frontend, file, and audit buckets, including previous versions and delete markers where versioning is enabled.
6. **Cognito, SES, and SSM.** Delete the lab user pool, SES identities created for the workshop, and lab parameters.
7. **Monitoring and IAM.** Delete the workshop CloudWatch alarms, log group, SNS subscription and topic. Remove workshop-specific policies and roles after their dependent resources are gone.
8. **Network and final check.** Delete the S3 gateway endpoint and remaining lab security groups, subnets, routes, internet gateway, and VPC. Check for leftover ENIs, public IP addresses, snapshots, and ongoing charges in Billing.

<!-- Screenshot: Cleanup cloudfront and waf (/images/5-Workshop/5.6-Cleanup/01-cleanup-cloudfront-and-waf.png) -->

<!-- Screenshot: Cleanup ecs and ecr (/images/5-Workshop/5.6-Cleanup/02-cleanup-ecs-and-ecr.png) -->

<!-- Screenshot: Cleanup alb and target group (/images/5-Workshop/5.6-Cleanup/03-cleanup-alb-and-target-group.png) -->

<!-- Screenshot: Cleanup rds database (/images/5-Workshop/5.6-Cleanup/04-cleanup-rds-database.png) -->

<!-- Screenshot: Cleanup empty and delete s3 buckets (/images/5-Workshop/5.6-Cleanup/05-cleanup-empty-and-delete-s3-buckets.png) -->

<!-- Screenshot: Cleanup cognito ses ssm (/images/5-Workshop/5.6-Cleanup/06-cleanup-cognito-ses-ssm.png) -->

<!-- Screenshot: Cleanup cloudwatch sns iam (/images/5-Workshop/5.6-Cleanup/07-cleanup-cloudwatch-sns-iam.png) -->

<!-- Screenshot: Cleanup vpc and tag editor verify (/images/5-Workshop/5.6-Cleanup/08-cleanup-vpc-and-tag-editor-verify.png) -->
