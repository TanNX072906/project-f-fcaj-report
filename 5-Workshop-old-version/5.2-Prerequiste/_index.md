---
title: "Prerequisites"
weight: 2
chapter: false
pre: "<b>5.2. </b>"
---

In this part, we will start from the most important prerequisite which is **setting permissions (Permissions & Policies) for the IAM User (Dev) account**, then selecting the correct Region on the AWS Console, setting up cost alerts (AWS Budgets), downloading the source code to the device and preparing variables for GitHub Actions.

---

## Step 1: Set permissions (Permissions & Policies) for IAM User (Dev) account

Before you can create an alert budget or initiate any AWS services, the **IAM User (Dev)** account you use for practice needs to be granted full permissions to operate on the **Project F** service groups:

| Service group | What do we use it for? |
|---|---|
| **Network & Database (`VPC`, `RDS`)** | Create virtual network VPC, divide Public/Private Subnet, attach S3 Gateway Endpoint and initialize database PostgreSQL on Amazon RDS. |
| **Container & Load Balancer (`ECR`, `ECS`, `ALB`)** | Push the Docker image to ECR, run the Spring Boot application on ECS Fargate (with Auto Scaling) and share the load via ALB. |
| **Storage & CDN (`S3`, `CloudFront`, `WAF`)** | Save React static website and invoice/document files on S3, distribute via CloudFront HTTPS and block bad requests using AWS WAF. |
| **Login, Email & Secret (`Cognito`, `SES`, `SSM`)** | Manage login accounts with Cognito, email passwords via SES and store sensitive variables (`DB_PASSWORD`, API keys) in SSM Parameter Store. |
| **Monitoring, Costs & AI (`CloudWatch`, `SNS`, `Budgets`, `Bedrock`)** | View container logs on CloudWatch, receive email alerts on SNS, control budgets with Budgets and call models AI on Bedrock. |

### 1.1. IAM permissions

Attach the following IAM permission policy to your AWS user account to deploy and clean up resources in this workshop:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "ec2:DescribeAvailabilityZones",
                "ec2:DescribeVpcs",
                "ec2:DescribeVpcAttribute",
                "ec2:CreateVpc",
                "ec2:ModifyVpcAttribute",
                "ec2:DeleteVpc",
                "ec2:DescribeSubnets",
                "ec2:CreateSubnet",
                "ec2:ModifySubnetAttribute",
                "ec2:DeleteSubnet",
                "ec2:DescribeInternetGateways",
                "ec2:CreateInternetGateway",
                "ec2:AttachInternetGateway",
                "ec2:DetachInternetGateway",
                "ec2:DeleteInternetGateway",
                "ec2:DescribeRouteTables",
                "ec2:CreateRouteTable",
                "ec2:AssociateRouteTable",
                "ec2:DisassociateRouteTable",
                "ec2:CreateRoute",
                "ec2:DeleteRoute",
                "ec2:DeleteRouteTable",
                "ec2:DescribeVpcEndpointServices",
                "ec2:DescribeVpcEndpoints",
                "ec2:CreateVpcEndpoint",
                "ec2:ModifyVpcEndpoint",
                "ec2:DeleteVpcEndpoints",
                "ec2:DescribeManagedPrefixLists",
                "ec2:DescribePrefixLists",
                "ec2:DescribeSecurityGroups",
                "ec2:DescribeSecurityGroupRules",
                "ec2:CreateSecurityGroup",
                "ec2:AuthorizeSecurityGroupIngress",
                "ec2:AuthorizeSecurityGroupEgress",
                "ec2:RevokeSecurityGroupIngress",
                "ec2:RevokeSecurityGroupEgress",
                "ec2:DeleteSecurityGroup",
                "ec2:DescribeNetworkInterfaces",
                "ec2:DescribeAddresses",
                "ec2:CreateTags",
                "ec2:DeleteTags",
                "rds:DescribeDBEngineVersions",
                "rds:DescribeOrderableDBInstanceOptions",
                "rds:DescribeDBSubnetGroups",
                "rds:CreateDBSubnetGroup",
                "rds:ModifyDBSubnetGroup",
                "rds:DeleteDBSubnetGroup",
                "rds:DescribeDBInstances",
                "rds:CreateDBInstance",
                "rds:ModifyDBInstance",
                "rds:DeleteDBInstance",
                "rds:DescribeDBSnapshots",
                "rds:CreateDBSnapshot",
                "rds:DeleteDBSnapshot",
                "rds:ListTagsForResource",
                "rds:AddTagsToResource",
                "rds:RemoveTagsFromResource",
                "ecr:GetAuthorizationToken",
                "ecr:CreateRepository",
                "ecr:DescribeRepositories",
                "ecr:DeleteRepository",
                "ecr:ListImages",
                "ecr:DescribeImages",
                "ecr:BatchCheckLayerAvailability",
                "ecr:GetDownloadUrlForLayer",
                "ecr:BatchGetImage",
                "ecr:InitiateLayerUpload",
                "ecr:UploadLayerPart",
                "ecr:CompleteLayerUpload",
                "ecr:PutImage",
                "ecr:BatchDeleteImage",
                "ecr:GetLifecyclePolicy",
                "ecr:PutLifecyclePolicy",
                "ecr:DeleteLifecyclePolicy",
                "ecr:ListTagsForResource",
                "ecr:TagResource",
                "ecr:UntagResource",
                "ecs:CreateCluster",
                "ecs:DescribeClusters",
                "ecs:ListClusters",
                "ecs:DeleteCluster",
                "ecs:RegisterTaskDefinition",
                "ecs:DescribeTaskDefinition",
                "ecs:ListTaskDefinitions",
                "ecs:ListTaskDefinitionFamilies",
                "ecs:DeregisterTaskDefinition",
                "ecs:DeleteTaskDefinitions",
                "ecs:CreateService",
                "ecs:DescribeServices",
                "ecs:ListServices",
                "ecs:UpdateService",
                "ecs:DeleteService",
                "ecs:ListTasks",
                "ecs:DescribeTasks",
                "ecs:ListTagsForResource",
                "ecs:TagResource",
                "ecs:UntagResource",
                "application-autoscaling:RegisterScalableTarget",
                "application-autoscaling:DescribeScalableTargets",
                "application-autoscaling:DeregisterScalableTarget",
                "application-autoscaling:PutScalingPolicy",
                "application-autoscaling:DescribeScalingPolicies",
                "application-autoscaling:DeleteScalingPolicy",
                "application-autoscaling:DescribeScalingActivities",
                "elasticloadbalancing:CreateLoadBalancer",
                "elasticloadbalancing:DescribeLoadBalancers",
                "elasticloadbalancing:DescribeLoadBalancerAttributes",
                "elasticloadbalancing:ModifyLoadBalancerAttributes",
                "elasticloadbalancing:DeleteLoadBalancer",
                "elasticloadbalancing:CreateTargetGroup",
                "elasticloadbalancing:DescribeTargetGroups",
                "elasticloadbalancing:DescribeTargetGroupAttributes",
                "elasticloadbalancing:ModifyTargetGroup",
                "elasticloadbalancing:ModifyTargetGroupAttributes",
                "elasticloadbalancing:DeleteTargetGroup",
                "elasticloadbalancing:DescribeTargetHealth",
                "elasticloadbalancing:CreateListener",
                "elasticloadbalancing:DescribeListeners",
                "elasticloadbalancing:ModifyListener",
                "elasticloadbalancing:DeleteListener",
                "elasticloadbalancing:CreateRule",
                "elasticloadbalancing:DescribeRules",
                "elasticloadbalancing:ModifyRule",
                "elasticloadbalancing:DeleteRule",
                "elasticloadbalancing:AddTags",
                "elasticloadbalancing:DescribeTags",
                "elasticloadbalancing:RemoveTags",
                "s3:ListAllMyBuckets",
                "s3:CreateBucket",
                "s3:GetBucketLocation",
                "s3:ListBucket",
                "s3:DeleteBucket",
                "s3:GetBucketPublicAccessBlock",
                "s3:PutBucketPublicAccessBlock",
                "s3:GetBucketOwnershipControls",
                "s3:PutBucketOwnershipControls",
                "s3:GetBucketPolicy",
                "s3:PutBucketPolicy",
                "s3:DeleteBucketPolicy",
                "s3:GetBucketCORS",
                "s3:PutBucketCORS",
                "s3:GetLifecycleConfiguration",
                "s3:PutLifecycleConfiguration",
                "s3:GetBucketVersioning",
                "s3:PutBucketVersioning",
                "s3:GetEncryptionConfiguration",
                "s3:PutEncryptionConfiguration",
                "s3:GetBucketTagging",
                "s3:PutBucketTagging",
                "s3:GetObject",
                "s3:PutObject",
                "s3:DeleteObject",
                "s3:ListBucketVersions",
                "s3:GetObjectVersion",
                "s3:DeleteObjectVersion",
                "s3:ListBucketMultipartUploads",
                "s3:ListMultipartUploadParts",
                "s3:AbortMultipartUpload",
                "cloudfront:ListDistributions",
                "cloudfront:CreateDistribution",
                "cloudfront:GetDistribution",
                "cloudfront:GetDistributionConfig",
                "cloudfront:UpdateDistribution",
                "cloudfront:DeleteDistribution",
                "cloudfront:ListOriginAccessControls",
                "cloudfront:CreateOriginAccessControl",
                "cloudfront:GetOriginAccessControl",
                "cloudfront:GetOriginAccessControlConfig",
                "cloudfront:UpdateOriginAccessControl",
                "cloudfront:DeleteOriginAccessControl",
                "cloudfront:ListFunctions",
                "cloudfront:CreateFunction",
                "cloudfront:DescribeFunction",
                "cloudfront:GetFunction",
                "cloudfront:UpdateFunction",
                "cloudfront:PublishFunction",
                "cloudfront:DeleteFunction",
                "cloudfront:CreateInvalidation",
                "cloudfront:GetInvalidation",
                "cloudfront:ListInvalidations",
                "cloudfront:ListCachePolicies",
                "cloudfront:ListOriginRequestPolicies",
                "cloudfront:ListTagsForResource",
                "cloudfront:TagResource",
                "cloudfront:UntagResource",
                "wafv2:ListWebACLs",
                "wafv2:CreateWebACL",
                "wafv2:GetWebACL",
                "wafv2:UpdateWebACL",
                "wafv2:DeleteWebACL",
                "wafv2:ListAvailableManagedRuleGroups",
                "wafv2:DescribeManagedRuleGroup",
                "wafv2:GetSampledRequests",
                "wafv2:ListTagsForResource",
                "wafv2:TagResource",
                "wafv2:UntagResource",
                "cognito-idp:ListUserPools",
                "cognito-idp:CreateUserPool",
                "cognito-idp:DescribeUserPool",
                "cognito-idp:UpdateUserPool",
                "cognito-idp:DeleteUserPool",
                "cognito-idp:ListUserPoolClients",
                "cognito-idp:CreateUserPoolClient",
                "cognito-idp:DescribeUserPoolClient",
                "cognito-idp:UpdateUserPoolClient",
                "cognito-idp:DeleteUserPoolClient",
                "cognito-idp:ListUsers",
                "cognito-idp:AdminCreateUser",
                "cognito-idp:AdminGetUser",
                "cognito-idp:AdminUpdateUserAttributes",
                "cognito-idp:AdminSetUserPassword",
                "cognito-idp:AdminDeleteUser",
                "cognito-idp:ListTagsForResource",
                "cognito-idp:TagResource",
                "cognito-idp:UntagResource",
                "ssm:DescribeParameters",
                "ssm:PutParameter",
                "ssm:DeleteParameter",
                "ssm:DeleteParameters",
                "ssm:AddTagsToResource",
                "ssm:RemoveTagsFromResource",
                "ssm:ListTagsForResource",
                "logs:DescribeLogGroups",
                "logs:CreateLogGroup",
                "logs:PutRetentionPolicy",
                "logs:DescribeLogStreams",
                "logs:GetLogEvents",
                "logs:FilterLogEvents",
                "logs:DeleteLogGroup",
                "logs:TagResource",
                "logs:UntagResource",
                "cloudwatch:ListMetrics",
                "cloudwatch:GetMetricData",
                "cloudwatch:GetMetricStatistics",
                "cloudwatch:DescribeAlarms",
                "cloudwatch:DescribeAlarmHistory",
                "cloudwatch:PutMetricAlarm",
                "cloudwatch:DeleteAlarms",
                "cloudwatch:SetAlarmState",
                "sns:ListTopics",
                "sns:CreateTopic",
                "sns:GetTopicAttributes",
                "sns:SetTopicAttributes",
                "sns:Subscribe",
                "sns:ListSubscriptionsByTopic",
                "sns:Unsubscribe",
                "sns:DeleteTopic",
                "sns:TagResource",
                "sns:UntagResource",
                "budgets:ViewBudget",
                "budgets:ModifyBudget",
                "servicequotas:ListServices",
                "servicequotas:ListServiceQuotas",
                "servicequotas:GetServiceQuota",
                "ses:GetAccount",
                "ses:ListEmailIdentities",
                "ses:CreateEmailIdentity",
                "ses:GetEmailIdentity",
                "ses:DeleteEmailIdentity",
                "ses:SendEmail",
                "bedrock:ListInferenceProfiles",
                "bedrock:GetInferenceProfile",
                "bedrock:ListFoundationModels",
                "bedrock:GetFoundationModel",
                "cloudtrail:CreateTrail",
                "cloudtrail:DescribeTrails",
                "cloudtrail:GetTrailStatus",
                "cloudtrail:UpdateTrail",
                "cloudtrail:PutEventSelectors",
                "cloudtrail:GetEventSelectors",
                "cloudtrail:StartLogging",
                "cloudtrail:StopLogging",
                "cloudtrail:LookupEvents",
                "cloudtrail:DeleteTrail",
                "cloudtrail:AddTags",
                "cloudtrail:RemoveTags",
                "acm:ListCertificates",
                "acm:DescribeCertificate",
                "acm:RequestCertificate",
                "acm:DeleteCertificate",
                "kms:ListAliases",
                "kms:DescribeKey",
                "kms:Encrypt",
                "kms:Decrypt",
                "kms:GenerateDataKey",
                "kms:CreateGrant",
                "iam:GetRole",
                "iam:ListRoles",
                "iam:ListAttachedRolePolicies",
                "iam:ListRolePolicies",
                "iam:PassRole",
                "iam:ListOpenIDConnectProviders",
                "iam:GetOpenIDConnectProvider",
                "iam:CreateOpenIDConnectProvider",
                "iam:DeleteOpenIDConnectProvider",
                "iam:CreateRole",
                "iam:UpdateAssumeRolePolicy",
                "iam:TagRole",
                "iam:UntagRole",
                "iam:AttachRolePolicy",
                "iam:DetachRolePolicy",
                "iam:PutRolePolicy",
                "iam:DeleteRolePolicy",
                "iam:DeleteRole",
                "iam:CreateServiceLinkedRole"
            ],
            "Resource": "*"
        }
    ]
}
```

[Look up more at AWS Service Authorization Reference ](https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html)

###  1.2. Create Policy `iam:PassRole` for ECS Task

When registering for ECS Task Definition in the next chapter, your Dev account must have `iam:PassRole` rights to transfer 2 roles (`Execution Role` and `Task Role`) to the ECS service. Let's create this policy step by step on the interface:

1. On the AWS Console search bar, type **`IAM`** and open the **Identity and Access Management** service.
2. In the left menu, click **`Policies`** (under the *Access management* group), then click the **`Create policy`** button in the upper right corner.
3. At screen **Specify permissions**, click to switch to the **`JSON`** button in the right corner of the Policy editor frame.
4. Delete the default content and paste the JSON below into the edit box (remember to replace `<ACCOUNT_ID>`, `<TASK_EXECUTION_ROLE>` and `<TASK_ROLE>` with the 12-digit Account ID and the names of your 2 roles, for example `ecsTaskExecutionRole` and `project-f-ecs-task-role`), then press the **`Next`** button:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PassWorkshopRolesToEcsTasks",
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": [
        "arn:aws:iam::<ACCOUNT_ID>:role/<TASK_EXECUTION_ROLE>",
        "arn:aws:iam::<ACCOUNT_ID>:role/<TASK_ROLE>"
      ],
      "Condition": {
        "StringEquals": {
          "iam:PassedToService": "ecs-tasks.amazonaws.com"
        }
      }
    }
  ]
}
```

![Paste the JSON content of Policy iam: PassRole into the editor](/images/5-Workshop/5.2-Prerequiste/03-iam-create-policy-json.png)
*(Figure 5.2.1: Switch to `JSON` mode in `Create policy` screen, paste `iam:PassRole` configuration and press `Next`)*

5. At screen **Review and create**:
   -  **Policy name**: Enter `ProjectF-EcsPassRole-Policy`
   -  **Description**: Enter `Allow passing Task Execution Role and Task Role to Amazon ECS`
   - Scroll down to the bottom of the page and press the **`Create policy`** button.

![Name the Policy and click Create policy](/images/5-Workshop/5.2-Prerequiste/04-iam-review-and-create-policy.png)
*(Figure 5.2.2: Enter cell `Policy name` as `ProjectF-EcsPassRole-Policy` and press `Create policy`)*

### 1.3. Attach Policy directly to your IAM User

1. On the left menu of the **IAM** page, select **`Users`** and click on the **IAM User (Dev)** name you are using.
2. At the **`Permissions`** tab, click the **`Add permissions`** button → select **`Add permissions`** from the drop-down menu.
3. In section **Permissions options**, select box **`Attach policies directly`**.
4. In the search box **Filter policies**, type `ProjectF-EcsPassRole-Policy`, check the box next to the policy name (with service policies in section 1.1), click **`Next`** and then click **`Add permissions`**.

![Attach Policy directly to IAM User](/images/5-Workshop/5.2-Prerequiste/05-iam-attach-policy-to-user.png)
*(Figure 5.2.3: Select `Attach policies directly`, select `ProjectF-EcsPassRole-Policy` and press `Next` → `Add permissions`)*

[References AWS IAM – PassRole ](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)

---

## Step 2: Check your account and select Region on AWS Console

After your IAM User account has full permissions, quickly check your login information and the Region button in the upper right corner of the **AWS Management Console** screen:

1. **Check your login account**: Click on the account name in the top right corner to compare **Account ID (12 digits)** and the name **IAM User** you just granted permission in Step 1.
2. **Select the correct Region on the navigation bar (upper right corner)**:
   - Select **`Asia Pacific (Singapore) ap-southeast-1`**: Used for most infrastructure creation steps (VPC, ECS, RDS, S3, Cognito, SES, SSM, CloudWatch).
   - Select **`Global`**: Displays automatically when you configure CloudFront or create Web ACL for CloudFront on AWS WAF.
   - Select **`Asia Pacific (Sydney) ap-southeast-2`**: Only switch to this Region when we configure and test the AI model on **Amazon Bedrock**.

![Check IAM User information and select Region Asia Pacific (Singapore) ap-southeast-1 on AWS Console](/images/5-Workshop/5.2-Prerequiste/06-select-singapore-region.png)
*(Figure 5.2.4: Check correct IAM User / Account ID and select Region `Asia Pacific (Singapore) ap-southeast-1` in the upper right corner of AWS Console)*

---

## Step 3: Set up budget alerts (AWS Budgets)

Next, we'll create an alert budget to control costs throughout the practice:

1. On the search bar in the top corner of **AWS Management Console**, type **`Billing and Cost Management`** and click select service.
![Open the Billing and Cost Management service](/images/5-Workshop/5.2-Prerequiste/02-Billing_and_Cost_image.png)
2. In the left menu bar, select item **`Budgets`** (under the *Budgets and Planning* group), then click the orange button **`Create budget`** in the right corner.
3. In section **Budget setup**:
   - Select cell **`Use a template (simplified)`**.
   - Under **Templates**, select **`Monthly cost budget`**.
![Set budget](/images/5-Workshop/5.2-Prerequiste/03-budget-setup.png)
4. In section **Details**, fill in the following boxes one by one:
   -  **Budget name**: Enter `ProjectF-Monthly-Cap`
   -  **Enter your budgeted amount ($)**: Enter `10.00` (or your desired budget limit, for example `5.00`).
   -  **Email recipients**: Enter your personal email address (e.g. `your-email@gmail.com`) to receive alerts when costs hit 85%, 100% or are forecast to exceed the threshold.
5. Click the **`Create budget`** button in the lower right corner to complete.

![Create an expense alert budget on AWS Budgets](/images/5-Workshop/5.2-Prerequiste/02-create-aws-budget.png)
*(Figure 5.2.5: Select form `Monthly cost budget`, fill in name `ProjectF-Monthly-Cap`, budget amount, notification email and press `Create budget`)*

---

## Step 4: Prepare tools to connect the Database and Fork the source code repository

Since we use the **GitHub Actions CI/CD flow right on your GitHub Fork**, the entire process of compiling `Java 21`, `Node.js 24`, packaging `Docker image`, pushing to `Amazon ECR`, updating `ECS Fargate` and syncing `S3 + CloudFront` is 100% automated by GitHub's cloud server. Thanks to that, you are **not required** to install Docker, Java, Node.js or AWS CLI on your personal computer!

###  4.1. The only tool you need on your personal device

To complete the lab, on your computer you only need to prepare:

| Tools | Required? | Intended use in Workshop | Official download link |
|---|---|---|---|
| **PostgreSQL Client (`DBeaver` or `pgAdmin 4`)** | **Required** | Connect to Amazon RDS PostgreSQL (in chapter `5.3.2`) to run the SQL file to initialize the schema and sample data (seed) in the `./database/*` folder. | [dbeaver.io/download](https://dbeaver.io/download/) / [pgadmin.org](https://www.pgadmin.org/download/) |
| **Git, Docker, Java 21, Node.js** | *Optional (Optional)* | Just install it if you want to test or edit the source code under your `localhost` machine. | [git-scm.com](https://git-scm.com/downloads) · [adoptium.net](https://adoptium.net/temurin/releases/?version=21) · [nodejs.org](https://nodejs.org/en/download) |

###  4.2. Fork the Project F source code repository to your GitHub account

Because you are not on the list of contributors to the original `kazetani-SE/Project-F` repository, you will not be able to edit the **Settings → Secrets and variables** entry or configure **GitHub OIDC** to point to the original repository. You just need to operate directly on the browser in the following 3 steps:

1. Open a browser and access the original source code repository: [ https://github.com/kazetani-SE/Project-F](https://github.com/kazetani-SE/Project-F).
2. In the upper right corner of screen GitHub, click the **`Fork`** button → keep the repository name `Project-F` and click the green button **`Create fork`**.
3. After GitHub has created the Fork at address `https://github.com/<github-username-cua-ban>/Project-F`:
   - Click on the **`Actions`** tab on the menu bar of the Fork version.
   - Click the green button **`I understand my workflows, go ahead and enable them`** to activate the `.github/workflows/deploy.yaml` workflow on your Fork.

![Fork and download Project F source code to your device](/images/5-Workshop/5.2-Prerequiste/01-clone-project-repo.png)
*(Figure 5.2.6: Press `Fork` on GitHub to create a copy to your personal account and turn on the `Actions` tab)*

[Original Project F source code repository ](https://github.com/kazetani-SE/Project-F)

###  4.3. Tagging conventions (Tag) and test data

1. **Tagging convention (Tag)**: When creating resources on the AWS Console in the following chapters, please fill in the tag:
   - **Key**: `Project`
   - **Value**: `ProjectF-Workshop`
   *(Thanks to this tag, at the end of the lab we can filter and delete resources in just a few minutes).*
2. **Test data**: Prepare a small PDF file (under 5MB) and 2 personal email addresses so that we can later try the feature of uploading invoices to S3 and sending account-level emails via SES.

---

## Step 5: Go through the Checklist before building the infrastructure

Let's go through this table once to make sure we don't get stuck in the middle:

| Place of inspection | What you need to do | When is it achieved? |
|---|---|---|
| **IAM → Roles** | Check or prepare 3 roles: **Deploy Role** (for GitHub OIDC on your Fork), **ECS Execution Role** (pull image, read SSM, write log) and **ECS Task Role** (call S3, Cognito, SES, Bedrock). | You have saved the ARN of the roles to fill in the configuration file in the next step. |
| **Service Quotas** | View Fargate vCPU, ALB and VPC limits in Singapore. | The account still has enough limit to create 1 ALB and run 2 Fargate tasks in parallel when updating the version. |
| **Billing → Budgets** | Check the Budget `ProjectF-Monthly-Cap` just created in Step 3. | Budget displays the status **OK** with the email address to receive notifications. |
| **VPC & RDS** | Prepare the PostgreSQL connection tool (`psql` / DBeaver) and 2 SQL initialization files + seed in the `./database/*` folder (chapter 5.3.2). | You can connect from your personal computer to load schema and sample data immediately after RDS has finished initializing. |
| **Amazon SES** | Go to **Amazon SES → Verified identities** in Singapore, press **`Create identity`** to verify the sending email address and 1–2 received emails (if still in Sandbox mode). | The email status displays **Verified** in green to be ready to receive password emails. |
| **Amazon Bedrock** *(Sydney)* | Switch to Region Sydney (`ap-southeast-2`), open **Model catalog** to check Claude Haiku's Inference Profile. | You can copy Inference Profile ID (if your account has not yet opened AI, you can still fully perform all web and business sections). |

---

## Step 6: Link GitHub OIDC with the Fork version and configure Secrets & Variables

Thanks to repoing **Fork** to your personal account in Step 4.2, you have full rights to link your AWS account with the `<github-username-cua-ban>/Project-F` Fork version via the **GitHub OIDC** standard (no need to save long-term static keys):

###  6.1. Create GitHub OIDC Provider and IAM Deploy Role on AWS Console

1. On **AWS Management Console**, open service **`IAM`** → in the left menu select **`Identity providers`** → press the **`Add provider`** button.
2. At screen **Configure provider**:
   -  **Provider type**: Select **`OpenID Connect`**.
   -  **Provider URL**: Enter `https://token.actions.githubusercontent.com`
   -  **Audience**: Enter `sts.amazonaws.com`
   - Press the **`Add provider`** button.
3. Next, in the left menu of **IAM**, select **`Roles`** → press the **`Create role`** button:
   -  **Trusted entity type**: Select **`Web identity`**.
   -  **Identity provider**: Select `token.actions.githubusercontent.com`.
   -  **Audience**: Select `sts.amazonaws.com`.
   -  **GitHub organization**: Fill in **`<github-username-cua-ban>`** *(which is the personal GitHub account name containing your Fork version, absolutely do not fill in `kazetani-SE`)*.
   -  **GitHub repository**: Enter `Project-F`.
   -  **GitHub branch**: Fill in `main` (or leave it blank to allow every branch on your Fork) → press **`Next`**.
4. At step **Add permissions**: You assign permission to push images to ECR, update ECS Service, synchronize S3 and delete cache CloudFront (or attach the Dev policy you created in Step 1) → click **`Next`**.
5. Name **Role name** `ProjectF-GitHubActions-DeployRole` → click **`Create role`**, then open the role you just created and copy the string **ARN** (in the form `arn:aws:iam::<ACCOUNT_ID>:role/ProjectF-GitHubActions-DeployRole`).

### 6.2. Declare Secrets and Variables on your GitHub Fork

Now open your Fork GitHub page (`https://github.com/<github-username-cua-ban>/Project-F`) and follow these steps:

1. On the menu bar of the Fork version repository, click on the **`Settings`** tab → in the left menu column, expand the **`Secrets and variables`** section → select **`Actions`**.
2. At tab **`Secrets`**:
   - Press the blue button **`New repository secret`**.
   -  **Name**: Enter `AWS_ROLE_ARN`
   -  **Secret**: Paste ARN of role `ProjectF-GitHubActions-DeployRole` you just copied in section 6.1 → click **`Add secret`**.
   *(Pro tip: File `.github/workflows/deploy.yaml` also supports backup Access Key mode. If you do not want to create a OIDC Role, you can leave `AWS_ROLE_ARN` blank and create 2 secrets, `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`, of IAM User Dev).*
3. Switch to tab **`Variables`** (located right next to the *Secrets* tab):
   - Click the **`New repository variable`** button to create the following configuration variables (after creating the resources in chapters 5.3 and 5.4, you just need to enter the actual name in box **Value**):
     -  `S3_FRONTEND_BUCKET`: S3 bucket name containing the web interface (e.g. `project-f-fcode-web`).
     -  `CLOUDFRONT_DISTRIBUTION_ID`: Distribution code ID of CloudFront (e.g. `E2LJYITZ24MT4R`).
     -  `ECR_BACKEND_REPOSITORY`: ECR repo name (e.g. `project-f-backend`).
     -  `ECS_CLUSTER`: ECS Cluster name (e.g. `project-f-cluster`).
     -  `ECS_SERVICE`: Name of ECS Service (e.g. `project-f-backend-service`).
     -  `ECS_TASK_DEFINITION_FAMILY`: Task Definition name (eg: `project-f-backend-task`).
     -  `ECS_CONTAINER_NAME`: Enter `backend`.

![Configure Secrets and Variables for GitHub Actions on Fork version](/images/5-Workshop/5.2-Prerequiste/07-github-actions-secrets-variables.png)
*(Figure 5.2.7: Go to `Settings → Secrets and variables → Actions` on your Fork GitHub to add secret `AWS_ROLE_ARN` and 7 variables `Variables` of the project)*

*(Small note: Our Workflow CI/CD will download the existing Task Definition on ECS to attach the new image, so you only need to register the first revision of the Task Definition in chapter 5.4.3 and the next GitHub Actions on your Fork version will automatically update!).*
