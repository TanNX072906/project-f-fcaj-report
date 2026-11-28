---
title: "Deploy Project F"
weight: 4
chapter: false
pre: "<b>5.4. </b>"
---

After the VPC and RDS are ready, deploy these components in order.

1. [S3 for the frontend and application files]({{< relref "/5-Workshop/5.4-Deploy-Project-F/5.4.1-Storage/_index.md" >}}). Create the frontend and file buckets, then configure CORS and lifecycle rules.
2. [Cognito, SES, Bedrock, SSM, and IAM roles]({{< relref "/5-Workshop/5.4-Deploy-Project-F/5.4.2-Auth-and-Integrations/_index.md" >}}). Set up identity, email, AI access, secure parameters, and the two ECS roles.
3. [ECR, CloudWatch Logs, ALB, and ECS]({{< relref "/5-Workshop/5.4-Deploy-Project-F/5.4.3-ECS-and-ALB/_index.md" >}}). Create the repository and log group, register the task definition, and deploy the service with scaling.
4. [CloudFront, WAF, and GitHub Actions]({{< relref "/5-Workshop/5.4-Deploy-Project-F/5.4.4-CloudFront-and-CICD/_index.md" >}}). Route the frontend and API through one HTTPS hostname and run the deploy workflow.
