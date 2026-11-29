---
title: "Cleanup"
weight: 6
chapter: false
pre: "<b>5.6. </b>"
---

After you have completed the practice and collected all the photos/videos in chapter `5.5`, perform the **Clean-up** process following the **8 steps in reverse order of dependencies** below on **AWS Management Console**.

> **Why must we delete Steps 1 to 8 in the correct order?**
> On AWS, network and security resources have strict dependencies (for example, WAF cannot be deleted while attached to CloudFront; Target Group cannot be deleted while ALB is attached; Security Group or VPC cannot be deleted when ECS Fargate, ALB, RDS and VPC Endpoint are still holding Network Card ENI). Doing the following in the correct order will help you clear it in one go without any blocking errors!

---

## Step 1: Disable and delete the CloudFront distribution, CloudFront Function, OAC and AWS WAF (edge layer)

1. **Uninstall WAF and disable CloudFront Distribution**:
   - Open service **`CloudFront` → `Distributions`** → click on your Distribution.
   - At tab **`General`**, in section **Settings**, click **`Edit`** → scroll down to section **Web Application Firewall (WAF)** and select **`Do not enable security protections`** → click **`Save changes`**.
   - Go back to the **`Distributions`** list, select your Distribution → click the **`Disable`** button in the upper corner → confirm **`Disable`**.
   - Wait about 2–3 minutes until column **Status** displays **`Disabled`** and there is an update time in the column *Last modified*, re-select that Distribution and press the **`Delete`** button.
2. **Remove CloudFront Origin Access Control (OAC) and CloudFront Function**:
   - In the left menu of **CloudFront**, select **`Origin access`** (under *Security*) → check OAC of bucket `project-f-fcode-web-<ten-ban>` → click **`Delete`**.
   - In the left menu of **CloudFront**, select **`Functions`** → select **`project-f-spa-rewrite`** → press **`Delete`**.
3. **Remove AWS WAF Web ACL (`project-f-waf`)**:
   - Open service **`WAF & Shield` → `Web ACLs`** → move the cell Region of the table to **`Global (CloudFront)`**.
   - Select **`project-f-waf`** → press the **`Delete`** button → type `delete` to confirm. *(This step is very important because AWS WAF charges a fixed monthly fee if forgotten!).*

![Disable and delete CloudFront Distribution and AWS WAF Web ACL ](/images/5-Workshop/5.6-Cleanup/01-cleanup-cloudfront-and-waf.png)
*(Figure 5.6.1: Remove WAF, click `Disable` then `Delete` CloudFront Distribution, then delete `project-f-waf` in scope `Global (CloudFront)`)*

---

## Step 2: Delete ECS Fargate Service, ECS Cluster, Task Definitions and Amazon ECR (Container Layer)

1. **Delete ECS Service and Cluster**:
   - Open service **`ECS`** (Region **`ap-southeast-1`**) → select **`Clusters`** → click on **`project-f-cluster`**.
   - At the **`Services`** tab, select **`project-f-backend-service`** → click the **`Delete`** button → check the **`Force delete service`** box and type `delete` → click **`Delete`** *(when deleting the Service, AWS will automatically remove the accompanying Application Auto Scaling policy)*.
   - Wait about 1 minute for the tasks to stop completely (`0 Running tasks`), click the **`Delete cluster`** button in the upper right corner of the `project-f-cluster` page → type `delete project-f-cluster` to delete the Cluster.
2. **Deregister ECS Task Definitions**:
   - In the left menu of **ECS**, select **`Task definitions`** → click **`project-f-backend-task`**.
   - Select all revisions → press **`Actions` → `Deregister`** → after switching to *Inactive* state, select again and press **`Actions` → `Delete`**.
3. **Delete the Amazon ECR image repository (`project-f-backend`)**:
   - Open service **`ECR` → `Private registry` → `Repositories`**.
   - Select **`project-f-backend`** → press the **`Delete`** button → type `delete` to delete both the repository and all Docker images inside.

![Delete ECS Service, ECS Cluster and ECR Repository project-f-backend ](/images/5-Workshop/5.6-Cleanup/02-cleanup-ecs-and-ecr.png)
*(Figure 5.6.2: Check `Force delete service` to delete `project-f-backend-service`, delete `project-f-cluster` and delete repository `project-f-backend` on ECR)*

---

## Step 3: Delete Application Load Balancer (`project-f-alb`) and Target Group (`project-f-backend-ecs`)

1. Open service **`EC2`** (Region **`ap-southeast-1`**) → in the left menu, scroll down to **Load Balancing → `Load Balancers`**.
2. Select **`project-f-alb`** → press **`Actions` → `Delete load balancer`** → type `confirm` → press **`Delete`**.
3. Next, in the left menu select **`Target Groups`**:
   - Select **`project-f-backend-ecs`** → press **`Actions` → `Delete`** → press **`Yes, delete`**.

![Delete Application Load Balancer and Target Group on EC2 Console](/images/5-Workshop/5.6-Cleanup/03-cleanup-alb-and-target-group.png)
*(Figure 5.6.3: Delete `project-f-alb` first, then delete Target Group `project-f-backend-ecs`)*

---

## Step 4: Delete Amazon RDS PostgreSQL Instance, DB Subnet Group and Snapshots (Database Layer)

1. Open service **`Aurora and RDS` → `Databases`** (Region **`ap-southeast-1`**).
2. *(If you enabled Deletion protection when creating)*: Check **`project-f-database-1`** → click **`Modify`** → scroll down to the bottom of the page and uncheck **`Enable deletion protection`** → click **`Continue`** → select **`Apply immediately`** → click **`Modify DB instance`**.
3. Select **`project-f-database-1`** again → press **`Actions` → `Delete`**:
   - **Uncheck** box `Create final snapshot` *(to avoid incurring snapshot storage fees after finishing the lab)*.
   - **Uncheck** box `Retain automated backups`.
   - Check the confirmation box `I acknowledge that upon instance deletion, automated backups, including system snapshots and point-in-time recovery, will no longer be available.`
   - Type `delete me` in the confirmation box → press **`Delete`**.
4. Wait about 5 minutes until `project-f-database-1` disappears from the **Databases** list:
   - In the left menu of **RDS**, select **`Subnet groups`** → check **`projectf-rds-subnet-group`** → press **`Delete`**.
   - Check also the **`Snapshots`** item in the left menu: If there are any manual snapshots created during testing, select and click **`Actions` → `Delete snapshot`**.

![Delete Amazon RDS PostgreSQL Instance uncheck Final Snapshot and Automated Backups](/images/5-Workshop/5.6-Cleanup/04-cleanup-rds-database.png)
*(Figure 5.6.4: Delete `project-f-database-1` with option to uncreate Final Snapshot and delete `projectf-rds-subnet-group` as well)*

---

## Step 5: Stop AWS CloudTrail and empty (Empty) + delete all S3 Buckets (Storage Layer)

1. **Delete CloudTrail Trail (if you created it in section `5.5`)**:
   - Open service **`CloudTrail` → `Trails`** → click on **`project-f-audit-trail`** → click the **`Delete`** button in the upper right corner *(must delete Trail first, then CloudTrail will stop writing new files to bucket S3)*.
2. **Empty (`Empty`) and delete (`Delete`) the S3 Buckets of the lab**:
   - Open service **`Amazon S3` → `General purpose buckets`**.
   - For each bucket of the lab (`project-f-fcode-web-<ten-ban>`, `project-f-fcode-<ten-ban>`, and `project-f-cloudtrail-<ten-ban>` if available):
     1. Select the circle in that bucket line → press the **`Empty`** button.
     2. Type `permanently delete` in the confirmation box → click **`Empty`** to delete all files and versions inside.
     3. Press **`Exit`** to return to the bucket list → keep the check box selected to empty the bucket → press **`Delete`** button → type the correct bucket name to completely delete the bucket.

![Empty and completely delete the S3 Buckets of the lab](/images/5-Workshop/5.6-Cleanup/05-cleanup-empty-and-delete-s3-buckets.png)
*(Figure 5.6.5: Click `Empty` to delete all objects first, then click `Delete` to delete the project's S3 Buckets)*

---

## Step 6: Delete Cognito User Pool, SES Identities and SSM Parameters (identity and configuration)

1. **Delete Amazon Cognito User Pool**:
   - Open service **`Cognito` → `User pools`** (Region **`ap-southeast-1`**) → click on **`project-f-user-pool`**.
   - *(If Deletion protection is enabled)*: At tab **`Overview`**, click **`Deactivate deletion protection`**.
   - Click the **`Delete user pool`** button in the upper right corner → type User Pool name to delete.
2. **Remove Amazon SES Verified Identities**:
   - Open the **`Amazon SES` → `Verified identities`** service → check the email addresses you added for the lab → click **`Delete`**.
3. **Delete parameters on SSM Parameter Store**:
   - Open service **`Systems Manager` → `Parameter Store`**.
   - Select `/project-f/prod/DB_PASSWORD` and `/project-f/prod/GEMINI_API_KEY` → press button **`Delete`** → confirm **`Delete parameters`**.

![Delete Cognito User Pool, SES Identities, and parameters on the SSM Parameter Store](/images/5-Workshop/5.6-Cleanup/06-cleanup-cognito-ses-ssm.png)
*(Figure 5.6.6: Clean up Cognito User Pool, SES Verified Identities and parameters in SSM Parameter Store)*

---

## Step 7: Delete CloudWatch Alarms, Log Groups, SNS Topic and IAM Roles / Policies

1. **Delete CloudWatch Alarms & Log Groups**:
   - Open service **`CloudWatch`** (Region **`ap-southeast-1`**):
     - Select **`Alarms` → `All alarms`** → check `project-f-alb-5xx-errors` (and the lab alarms) → press **`Actions` → `Delete`**.
     - Select **`Logs` → `Log groups`** → check `/ecs/project-f-backend` → press **`Actions` → `Delete log group(s)`**.
2. **Delete Amazon SNS Topics and Subscriptions**:
   - Open service **`SNS`** → select **`Topics`** → check `project-f-ops-alerts` → press **`Delete`**.
   - Select **`Subscriptions`** in the left menu → if there are any subscriptions to the lab, select and click **`Delete`**.
3. **Delete IAM Roles, Custom Policies and OIDC Provider from the lab**:
   - Open service **`IAM`**:
     - Select **`Roles`** → find and delete `project-f-ecs-task-role`, `ProjectF-GitHubActions-DeployRole` (and inline policy `ProjectF-SSM-ReadSecrets` in `ecsTaskExecutionRole`).
     - Select **`Policies`** → filter by `Customer managed` → remove and delete `ProjectF-EcsPassRole-Policy`.
     - Select **`Identity providers`** → If you do not use GitHub OIDC for any other project on this account, select `token.actions.githubusercontent.com` and click **`Delete`**.

![Delete CloudWatch Alarms, Log Group, SNS Topic and IAM Roles of the lab](/images/5-Workshop/5.6-Cleanup/07-cleanup-cloudwatch-sns-iam.png)
*(Figure 5.6.7: Delete CloudWatch Alarm, Log Group `/ecs/project-f-backend`, SNS Topic `project-f-ops-alerts` and created IAM Roles)*

---

## Step 8: Delete S3 Gateway Endpoint, Security Groups, VPC and final check

After ALB, ECS and RDS have been completely deleted in Steps 2, 3, 4 (no longer keeping any ENI network cards in VPC), you can delete the entire network layer in just 2 steps:

1. **Delete S3 Gateway VPC Endpoint and 3 Security Groups**:
   - Open service **`VPC`** (Region **`ap-southeast-1`**):
     - In the left menu, select **`Endpoints`** → check S3 Gateway Endpoint of `projectf-vpc` → click **`Actions` → `Delete VPC endpoints`**.
     - In the left menu, select **`Security groups`** → delete in order: **`rds-sg`** → **`projectf-ecs-sg`** → **`alb-sg`** *(delete from the inner layer to the outer layer because `rds-sg` refers to `projectf-ecs-sg`, and `projectf-ecs-sg` refers to `alb-sg`)* → click **`Actions` → `Delete security groups`**.
2. **Delete entire `projectf-vpc` (including Subnets, Route Tables and Internet Gateway)**:
   - In the left menu of **VPC**, select **`Your VPCs`** → check **`projectf-vpc`** → press **`Actions` → `Delete VPC`**.
   - The AWS Console interface will automatically list 4 Subnets, Route Tables and Internet Gateway belonging to `projectf-vpc` will be deleted at the same time → type `delete` in the confirmation box and click **`Delete`**.
3. **Zero-Cost Verification**:
   - Go to **`EC2` → `Elastic IPs`** to make sure the list is empty (**0 Elastic IPs**).
   - Open service **`Resource Groups & Tag Editor` → `Tag Editor`**: Select `Regions = All regions`, `Resource types = All supported resource types` → click **`Search resources`** to check the entire account and there are no resources with the tag `Project = ProjectF-Workshop` left out.
   - *(Safety tip)*: Please **retain the AWS Budget (`ProjectF-Monthly-Cap`)** created in chapter `5.2` for a few more days until the monthly cost sheet is finalized in `$0.00`, or you can delete this Budget in **`Billing and Cost Management` → `Budgets`**.

![Delete S3 Gateway Endpoint, 3 Security Groups and completely delete projectf-vpc package ](/images/5-Workshop/5.6-Cleanup/08-cleanup-vpc-and-tag-editor-verify.png)
*(Figure 5.6.8: Delete S3 Gateway Endpoint, delete `rds-sg → projectf-ecs-sg → alb-sg` and delete `projectf-vpc` package on VPC Console)*
