---
title: "Deploy Project F"
weight: 4
chapter: false
pre: "<b>5.4. </b>"
---

Once the VPC network layer and the RDS PostgreSQL database are ready in chapter `5.3`, we'll deploy **Project F**'s application services in the correct order of dependencies from the inside out so you're never missing parameters in the middle:

1. **[5.4.1. Initialize Amazon S3 for Web interface and attachments]({{< relref "/5-Workshop/5.4-Deploy-Project-F/5.4.1-Storage/_index.md" >}})**:
   - Create 2 private buckets (`project-f-fcode-web` for React interface SPA and `project-f-fcode` for invoices, documents, event publications).
   - Setting up **CORS** configuration allows the browser to upload directly through **Pre-signed URL** and **S3 Lifecycle** rules optimize storage costs according to event seasons.
2. **[5.4.2. Setting up Cognito, SES, Bedrock, SSM Parameter Store and IAM Roles]({{< relref "/5-Workshop/5.4-Deploy-Project-F/5.4.2-Auth-and-Integrations/_index.md" >}})**:
   - Create **Cognito User Pool** & **App Client** for Backend login flow.
   - Verify the email address sending notifications on **Amazon SES** and check **Amazon Bedrock** (at Sydney `ap-southeast-2`).
   - Save passwords `DB_PASSWORD` and `GEMINI_API_KEY` into **SSM Parameter Store** (`SecureString`).
   - Create 2 IAM Roles for the container: **`ecsTaskExecutionRole`** and **`project-f-ecs-task-role`**.
3. **[5.4.3. Initialize ECR, CloudWatch Logs, ALB and ECS Fargate Service]({{< relref "/5-Workshop/5.4-Deploy-Project-F/5.4.3-ECS-and-ALB/_index.md" >}})**:
   - Create Docker image repositories **Amazon ECR** (`project-f-backend`) and **CloudWatch Log Group** (`/ecs/project-f-backend`).
   - Create **Application Load Balancer (`project-f-alb`)** and **Target Group (`project-f-backend-ecs`)**.
   - Register **ECS Task Definition** (connect all RDS, S3, Cognito, SES, Bedrock, SSM information created in previous steps) and launch **ECS Fargate Service** with **Auto Scaling (1–2 tasks)**.
4. **[5.4.4. Configure CloudFront (OAC + Functions), AWS WAF, and enable GitHub Actions CI/CD]({{< relref "/5-Workshop/5.4-Deploy-Project-F/5.4.4-CloudFront-and-CICD/_index.md" >}})**:
   - Create **AWS WAF Web ACL** to protect the boundary layer.
   - Create **CloudFront Distribution** to route the same HTTPS domain name to both S3 Frontend (`Default (*)` via OAC + CloudFront Function `project-f-spa-rewrite`) and ALB Backend (`/api/*`).
   - Activate the **GitHub Actions** workflow on your Fork to automatically build & deploy the entire Frontend and Backend to AWS.
