---
title: "Cleanup"
weight: 6
chapter: false
pre: "<b>5.6. </b>"
---

After you have completed the practice and collected all the photos/videos in chapter `5.5`, perform the **Clean-up** process following the **8 steps in reverse order of dependencies** below on **AWS Management Console**.

> **Why must we delete Steps 1 to 8 in the correct order?**
> On AWS, network and security resources have strict dependencies (for example, WAF cannot be deleted while CloudFront is attached; Target Group cannot be deleted while ALB is attached; Security Group or VPC cannot be deleted when ECS Fargate, ALB, RDS and VPC Endpoint are still holding the ENI network card). Doing the following in the correct order will help you clear it in one go without any blocking errors!

---

## Step 1: Disable and delete the CloudFront distribution, CloudFront Function, OAC and AWS WAF (edge layer)

###  1.1. Uninstall WAF, disable (`Disable`) and delete (`Delete`) CloudFront Distribution
1. Open service **`CloudFront`** → in the left menu select **`Distributions`** → click on **ID** of your Distribution.

![Select CloudFront Distribution in the Distributions list](/images/5-Workshop/5.6-Cleanup/01a-cleanup-cf-select-distribution.png)

2. Switch to the **`Security`** tab (located right next to the *General* tab) → in the **Security - Web Application Firewall (WAF)** section, press the **`Enable/Disable protections`** button.

![Open the Security tab and click Enable/Disable protections](/images/5-Workshop/5.6-Cleanup/01b-cleanup-cf-security-tab.png)

3. Select **`Disable AWS WAF protection`** → press **`Save changes`** to unlink WAF from CloudFront.

![Select Disable AWS WAF protection and click Save changes](/images/5-Workshop/5.6-Cleanup/01c-cleanup-cf-disable-waf.png)

4. Return to the **`Distributions`** list, select your Distribution → click the **`Disable`** button in the upper right corner → click **`Disable`** in the confirmation dialog box.

![Select CloudFront Distribution and click Disable](/images/5-Workshop/5.6-Cleanup/01-cleanup-cloudfront-disable.png)

5. Wait about 2–3 minutes until column **Status** changes to **`Disabled`** and column *Last modified* displays the completion time → re-select that Distribution → press button **`Delete`** → press **`Delete`** to confirm.

### 1.2. Delete CloudFront Origin Access Control (OAC) and CloudFront Function
1. In the left menu of **CloudFront**, scroll down to group **Security** → select **`Origin access`** → click on ID of OAC in bucket S3 Frontend → click button **`Delete`** in the upper right corner → confirm **`Delete`**.

![Select OAC in the Origin access section](/images/5-Workshop/5.6-Cleanup/02a-cleanup-oac-list.png)

![Click the Delete button to delete OAC ](/images/5-Workshop/5.6-Cleanup/02b-cleanup-oac-delete.png)

2. In the left menu of **CloudFront**, select **`Functions`** → check **`project-f-spa-rewrite`** → press the **`Delete`** button → confirm **`Delete`**.

![Select CloudFront Function project-f-spa-rewrite and press Delete](/images/5-Workshop/5.6-Cleanup/02c-cleanup-cf-function-list.png)

![Confirm Delete function project-f-spa-rewrite ](/images/5-Workshop/5.6-Cleanup/02d-cleanup-cf-function-confirm.png)

###  1.3. Delete AWS WAF Protection pack / Web ACL (`project-f-waf`)
1. Open service **`WAF & Shield`** → in the left menu select **`Protection packs (web ACLs)`**.
2. Select **`project-f-waf`** → press **`Actions` → `Delete protection pack (web ACL)`**.

![Select project-f-waf and click Actions -> Delete protection pack (web ACL)](/images/5-Workshop/5.6-Cleanup/03a-cleanup-waf-actions-delete.png)

3. Type `delete` in the confirmation box → press **`Delete`**. *(This step is very important because AWS WAF charges a fixed monthly fee if forgotten!).*

![Type delete to confirm deletion of project-f-waf ](/images/5-Workshop/5.6-Cleanup/03b-cleanup-waf-confirm-delete.png)

---

## Step 2: Delete ECS Fargate Service, ECS Cluster, Task Definitions and Amazon ECR (Container Layer)

###  2.1. Delete ECS Fargate Service (`project-f-backend-service`) and ECS Cluster (`project-f-cluster`)
1. Make sure the upper right corner of AWS Console is selecting Region **`Asia Pacific (Singapore) ap-southeast-1`**.
2. Open service **`ECS`** → in the left menu select **`Clusters`** → click on **`project-f-cluster`**.

![Select cluster project-f-cluster in Amazon ECS ](/images/5-Workshop/5.6-Cleanup/04a-cleanup-ecs-cluster-list.png)

3. At the **`Services`** tab, select **`project-f-backend-service`** → press the **`Delete service`** button.

![Select project-f-backend-service and click Delete service](/images/5-Workshop/5.6-Cleanup/04b-cleanup-ecs-service-delete.png)

4. Check box **`Force delete`** → type `delete` → press **`Delete`**. *(When deleting the Service, AWS automatically removes the accompanying Application Auto Scaling policy `project-f-ecs-cpu-target-70`).*

![Check Force delete, type delete and click Delete service](/images/5-Workshop/5.6-Cleanup/04c-cleanup-ecs-service-force-delete.png)

5. Wait about 1 minute for the tasks to stop completely (`0 running`) → press the **`Actions` → `Delete cluster`** button in the upper right corner of the `project-f-cluster` page → type `delete project-f-cluster` → press **`Delete`**.

![Click Actions -> Delete cluster on page project-f-cluster](/images/5-Workshop/5.6-Cleanup/04d-cleanup-ecs-cluster-actions.png)

![Type delete project-f-cluster to confirm deleting the Cluster](/images/5-Workshop/5.6-Cleanup/04e-cleanup-ecs-cluster-confirm.png)

###  2.2. Deactivate (`Deregister`) and delete ECS Task Definitions
1. In the left menu of **ECS**, select **`Task definitions`** → click **`project-f-backend-task`**.

![Select Task definition project-f-backend-task ](/images/5-Workshop/5.6-Cleanup/05a-cleanup-ecs-taskdef-list.png)

2. Select all revisions → click **`Actions` → `Deregister`** → click **`Deregister`** in the confirmation dialog box (after switching to *Inactive*, you can select again and click **`Actions` → `Delete`**).

![Select all revisions and click Actions -> Deregister](/images/5-Workshop/5.6-Cleanup/05b-cleanup-ecs-taskdef-actions.png)

![Confirm Deregister all Task definition revisions](/images/5-Workshop/5.6-Cleanup/05c-cleanup-ecs-taskdef-deregister.jpg)

###  2.3. Delete Amazon ECR Repository (`project-f-backend`)
1. Open the **`ECR`** service → in the left menu under the *Private registry* group, select **`Repositories`**.
2. Select **`project-f-backend`** → click the **`Delete`** button in the upper right corner → type `delete` → click **`Delete`** (delete the repository with all Docker images inside).

![Select repository project-f-backend on ECR and click Delete](/images/5-Workshop/5.6-Cleanup/06-cleanup-ecr-delete.png)

![Type delete to confirm deletion of ECR repository project-f-backend](/images/5-Workshop/5.6-Cleanup/06b-cleanup-ecr-confirm-delete.png)

---

## Step 3: Delete the Application Load Balancer (`project-f-alb`) and target group (`project-f-backend-ecs`)

###  3.1. Delete Application Load Balancer
1. Open service **`EC2`** (Region **`ap-southeast-1`**) → in the left menu, scroll down to group **Load Balancing** → select **`Load Balancers`**.
2. Select **`project-f-alb`** → press **`Actions` → `Delete load balancer`**.

![Select Actions -> Delete load balancer for project-f-alb ](/images/5-Workshop/5.6-Cleanup/07a-cleanup-alb-actions-delete.png)

3. In the confirmation dialog, type `confirm` → click **`Delete`**.

![Type confirm to confirm deletion of Application Load Balancer project-f-alb ](/images/5-Workshop/5.6-Cleanup/07b-cleanup-alb-confirm.png)

###  3.2. Delete Target Group
1. In the left menu of **EC2** (group *Load Balancing*), select **`Target Groups`**.
2. Select **`project-f-backend-ecs`** → press **`Actions` → `Delete`**.

![Select Actions -> Delete for Target Group project-f-backend-ecs ](/images/5-Workshop/5.6-Cleanup/08a-cleanup-tg-actions-delete.png)

3. In the confirmation dialog box, click **`Delete`** (or **`Yes, delete`**).

![Confirm deletion of Target Group project-f-backend-ecs ](/images/5-Workshop/5.6-Cleanup/08b-cleanup-tg-confirm.png)

---

## Step 4: Delete Amazon RDS PostgreSQL Instance, DB Subnet Group and Snapshots (Database Layer)

### 4.1. Delete RDS Instance (`project-f-database-1`)
1. Open service **`Aurora and RDS`** (Region **`ap-southeast-1`**) → in the left menu select **`Databases`**.
2. *(If you have Deletion protection enabled)*: Check **`project-f-database-1`** → click **`Modify`** → scroll down to the bottom of the page and uncheck **`Enable deletion protection`** → click **`Continue`** → select **`Apply immediately`** → click **`Modify DB instance`**.
3. Select **`project-f-database-1`** → press **`Actions` → `Delete`**.

![Select Actions -> Delete for RDS instance project-f-database-1 ](/images/5-Workshop/5.6-Cleanup/09a-cleanup-rds-actions-delete.png)

4. In the **Delete project-f-database-1** dialog box:
   - **Uncheck** `Create final snapshot` *(avoid incurring post-lab snapshot storage fees)*.
   - **Unchecked** `Retain automated backups`.
   - Check the confirmation box `I acknowledge that upon instance deletion...`
   - Type `delete me` → press **`Delete`**.

![Uncheck snapshot/backup, confirm and type delete me to delete the RDS instance](/images/5-Workshop/5.6-Cleanup/09b-cleanup-rds-delete-modal.png)

###  4.2. Delete DB Subnet Group and Manual Snapshots
1. Wait about 5 minutes until `project-f-database-1` completely disappears from the **Databases** list.
2. In the left menu of **RDS**, select **`Subnet groups`** → select **`projectf-rds-subnet-group`** → click **`Delete`** → confirm **`Delete`**.

![Select DB Subnet Group projectf-rds-subnet-group and click Delete](/images/5-Workshop/5.6-Cleanup/10a-cleanup-rds-subnet-group-delete.png)

![Confirm deletion of DB Subnet Group projectf-rds-subnet-group ](/images/5-Workshop/5.6-Cleanup/10b-cleanup-rds-subnet-group-confirm.png)

3. In the left menu, select **`Snapshots`** → if there are any manual snapshots of the lab, select and click **`Actions` → `Delete snapshot`**.

![Delete remaining RDS Manual Snapshots from the lab](/images/5-Workshop/5.6-Cleanup/10c-cleanup-rds-snapshots-delete.png)

---

## Step 5: Stop AWS CloudTrail and empty (`Empty`) + delete all S3 Buckets (Storage Layer)

###  5.1. Delete CloudTrail Trail (if created in chapter `5.5`)
1. Open service **`CloudTrail`** → in the left menu select **`Trails`**.
2. Click on **`project-f-audit-trail`** → click the **`Delete`** button in the upper right corner → confirm **`Delete`**. *(Must delete Trail first so CloudTrail stops writing new log files to S3).*

![Delete CloudTrail trail project-f-audit-trail ](/images/5-Workshop/5.6-Cleanup/11-cleanup-cloudtrail-delete.png)

###  5.2. Empty (`Empty`) and delete (`Delete`) each S3 Bucket
1. Open service **`Amazon S3`** → select **`General purpose buckets`**.
2. Repeat the following for each bucket of the lab (`project-f-fcode-web-<ten-ban>`, `project-f-fcode-<ten-ban>`, and `project-f-cloudtrail-<ten-ban>` if applicable):
   - Select the circle in the bucket line → press the **`Empty`** button (1) in the upper corner.
   - Type `permanently delete` → press **`Empty`** → wait for completion then press **`Exit`**.
   - Keep the bucket you just emptied selected ticked → press the **`Delete`** button (2) → type the bucket name correctly → press **`Delete bucket`**.

![Order Empty (1) then Delete (2) for each S3 bucket of the lab](/images/5-Workshop/5.6-Cleanup/12-cleanup-s3-empty-delete.png)

---

## Step 6: Delete Cognito User Pool, SES Identities and SSM Parameters (identity and configuration)

###  6.1. Delete Amazon Cognito User Pool
1. Open service **`Cognito`** (Region **`ap-southeast-1`**) → select **`User pools`** → check or click **`project-f-user-pool`**.
2. *(If Deletion protection is enabled)*: At tab **`Overview`**, click **`Deactivate deletion protection`**.
3. Press button **`Delete`** (or **`Delete user pool`**) → type User Pool name → press **`Delete`**.

![Delete Amazon Cognito User Pool project-f-user-pool ](/images/5-Workshop/5.6-Cleanup/13-cleanup-cognito-delete.png)

###  6.2. Delete Amazon SES Verified Identities
1. Open service **`Amazon SES`** → select **`Identities`** (or **`Verified identities`**).
2. Select the email addresses you have verified for the lab → click **`Delete`** → confirm **`Delete`**.

![Delete verified email addresses in Amazon SES ](/images/5-Workshop/5.6-Cleanup/14-cleanup-ses-delete.jpg)

###  6.3. Delete parameters on SSM Parameter Store
1. Open service **`Systems Manager`** → in the left menu, scroll down to **`Parameter Store`**.
2. Select `/project-f/prod/DB_PASSWORD` and `/project-f/prod/GEMINI_API_KEY` → press **`Delete`** → confirm **`Delete parameters`**.

![Delete sensitive parameters in SSM Parameter Store](/images/5-Workshop/5.6-Cleanup/15-cleanup-ssm-delete.png)

---

## Step 7: Delete CloudWatch Alarms, Log Groups, SNS Topic and IAM Roles / Policies

###  7.1. Delete CloudWatch Alarms and Log Group
1. Open service **`CloudWatch`** (Region **`ap-southeast-1`**):
   - Select **`Alarms` → `All alarms`** → check `project-f-alb-5xx-errors` (and other lab alarms) → press **`Actions` → `Delete`**.

![Select Actions -> Delete to delete CloudWatch Alarms of the lab](/images/5-Workshop/5.6-Cleanup/16a-cleanup-cloudwatch-alarms-delete.jpg)

   - Select **`Logs` → `Log Management`** (or **`Log groups`**) → check `/ecs/project-f-backend` → press **`Actions` → `Delete log group(s)`**.

![Select Actions -> Delete log group(s) for /ecs/project-f-backend ](/images/5-Workshop/5.6-Cleanup/16b-cleanup-cloudwatch-log-groups-delete.png)

###  7.2. Delete Amazon SNS Topic and Subscriptions
1. Open service **`SNS`** → select **`Topics`** → check `project-f-ops-alerts` → press **`Delete`** → type `delete me` → press **`Delete`**.

![Select SNS Topic project-f-ops-alerts and click Delete](/images/5-Workshop/5.6-Cleanup/17-cleanup-sns-topic-delete.png)

2. Select **`Subscriptions`** in the left menu → check the remaining lab subscriptions (if any) → click **`Delete`**.

###  7.3. Delete the lab's IAM Roles, Policies and OIDC Providers
1. Open service **`IAM`**:
   - Select **`Roles`**: Find and select **`project-f-ecs-task-role`**, **`project-f-github-actions-role`** (or `ProjectF-GitHubActions-DeployRole`) and **`ecsTaskExecutionRole`** *(if only used for lab exercises)* → press **`Delete`**.

![Select the IAM Roles of the lab and click Delete](/images/5-Workshop/5.6-Cleanup/18a-cleanup-iam-roles-delete.jpg)

   - Select **`Policies`**: Filter by `Customer managed` → remove and delete **`ProjectF-Workshop-Dev-Policy`** (after you have finished cleaning up Step 8, or use the Admin account to delete).
   - Select **`Identity providers`**: If you do not use GitHub OIDC for any other project on this account, select **`token.actions.githubusercontent.com`** → click **`Delete`**.

![Select OIDC Identity provider token.actions.githubusercontent.com and click Delete](/images/5-Workshop/5.6-Cleanup/18b-cleanup-iam-oidc-delete.png)

---

## Step 8: Delete S3 Gateway Endpoint, Security Groups, VPC and verify cleanup

### 8.1. Delete S3 Gateway VPC Endpoint and chain 3 Security Groups
1. Open service **`VPC`** (Region **`ap-southeast-1`**):
   - Select **`Endpoints`** in the left menu → check **`projectf-vpce-s3`** → press **`Actions` → `Delete VPC endpoints`** → type `delete` → press **`Delete`**.

![Select Actions -> Delete VPC endpoints for projectf-vpce-s3 ](/images/5-Workshop/5.6-Cleanup/19a-cleanup-vpc-endpoint-delete.jpg)

   - Select **`Security groups`** in the left menu → check the 3 Security Groups of the lab (**`rds-sg`**, **`projectf-ecs-sg`**, **`alb-sg`**) → click **`Actions` → `Delete security groups`** *(or delete one by one from the inside out if there is a cross reference)*.

![Select 3 Security Groups of the lab and click Actions -> Delete security groups](/images/5-Workshop/5.6-Cleanup/19b-cleanup-vpc-sg-delete.jpg)

###  8.2. Delete `projectf-vpc` package (including Subnets, Route Tables and Internet Gateway)
1. In the left menu of **VPC**, select **`Your VPCs`** → check **`projectf-vpc`** → press **`Actions` → `Delete VPC`**.

![Select Actions -> Delete VPC for projectf-vpc ](/images/5-Workshop/5.6-Cleanup/20-cleanup-vpc-delete.jpg)

2. Check the list of 4 Subnets, Route Tables and Internet Gateway (`projectf-igw`) included → type `delete` → press **`Delete`**.

###  8.3. Final check (Zero-Cost Checklist)
- Go to **`EC2` → `Elastic IPs`**: Make sure the list is empty (**0 Elastic IPs**).
- Open **`Resource Groups & Tag Editor` → `Tag Editor`**: Select `Regions = All regions`, `Resource types = All supported resource types` → click **`Search resources`** to make sure there are no more resources with the tag `Project = ProjectF-Workshop`.
- Keep **AWS Budget (`ProjectF-Monthly-Cap`)** for a few more days to track the final invoice for `$0.00`, then you can delete it in **`Billing and Cost Management` → `Budgets`**.
