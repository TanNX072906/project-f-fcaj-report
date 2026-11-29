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

### IAM permissions

Attach the following IAM permission policy (for example, name it `ProjectF-Workshop-Dev-Policy`) to your AWS user account to deploy and clean up resources in this workshop:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "acm:*",
                "application-autoscaling:*",
                "bedrock:*",
                "budgets:*",
                "cloudfront:*",
                "cloudtrail:*",
                "cloudwatch:*",
                "cognito-idp:*",
                "ec2:AllocateAddress",
                "ec2:AssociateAddress",
                "ec2:AssociateRouteTable",
                "ec2:AttachInternetGateway",
                "ec2:AuthorizeSecurityGroupEgress",
                "ec2:AuthorizeSecurityGroupIngress",
                "ec2:CreateInternetGateway",
                "ec2:CreateRoute",
                "ec2:CreateRouteTable",
                "ec2:CreateSecurityGroup",
                "ec2:CreateSubnet",
                "ec2:CreateTags",
                "ec2:CreateVpc",
                "ec2:CreateVpcEndpoint",
                "ec2:DeleteInternetGateway",
                "ec2:DeleteRoute",
                "ec2:DeleteRouteTable",
                "ec2:DeleteSecurityGroup",
                "ec2:DeleteSubnet",
                "ec2:DeleteTags",
                "ec2:DeleteVpc",
                "ec2:DeleteVpcEndpoints",
                "ec2:Describe*",
                "ec2:DetachInternetGateway",
                "ec2:DisassociateAddress",
                "ec2:DisassociateRouteTable",
                "ec2:ModifySubnetAttribute",
                "ec2:ModifyVpcAttribute",
                "ec2:ModifyVpcEndpoint",
                "ec2:ReleaseAddress",
                "ec2:RevokeSecurityGroupEgress",
                "ec2:RevokeSecurityGroupIngress",
                "ecr:*",
                "ecs:*",
                "elasticloadbalancing:*",
                "iam:AttachRolePolicy",
                "iam:CreateOpenIDConnectProvider",
                "iam:CreateRole",
                "iam:CreateServiceLinkedRole",
                "iam:DeleteOpenIDConnectProvider",
                "iam:DeleteRole",
                "iam:DeleteRolePolicy",
                "iam:DetachRolePolicy",
                "iam:GetOpenIDConnectProvider",
                "iam:GetRole",
                "iam:GetRolePolicy",
                "iam:ListAttachedRolePolicies",
                "iam:ListOpenIDConnectProviders",
                "iam:ListRolePolicies",
                "iam:ListRoles",
                "iam:PassRole",
                "iam:PutRolePolicy",
                "iam:TagOpenIDConnectProvider",
                "iam:TagRole",
                "iam:UntagRole",
                "iam:UpdateAssumeRolePolicy",
                "kms:CreateGrant",
                "kms:Decrypt",
                "kms:DescribeKey",
                "kms:Encrypt",
                "kms:GenerateDataKey",
                "kms:ListAliases",
                "logs:*",
                "rds:*",
                "s3:*",
                "servicequotas:*",
                "ses:*",
                "sns:*",
                "ssm:*",
                "tag:GetResources",
                "tag:GetTagKeys",
                "tag:GetTagValues",
                "tag:TagResources",
                "tag:UntagResources",
                "wafv2:*"
            ],
            "Resource": "*"
        }
    ]
}
```

[Look up more at AWS Service Authorization Reference ](https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html)

---

## Step 2: Set up budget alerts (AWS Budgets)

Next, we'll create an alert budget to control costs throughout the practice:

1. On the search bar in the top corner of **AWS Management Console**, type **`budgets`** and click **`Budgets`** (or service **Billing and Cost Management**).

![Search for Budgets on the AWS Console search bar](/images/5-Workshop/5.2-Prerequiste/01-budget-search.jpg)

2. On page **Budgets**, click the **`Create budget`** button in the upper right corner.

![Click the Create budget button](/images/5-Workshop/5.2-Prerequiste/02-budget-create-btn.png)

3. In section **Budget setup**:
   - Select cell **`Use a template (simplified)`**.
   - Under **Templates**, select **`Monthly cost budget`**.

![Select the Monthly cost budget template](/images/5-Workshop/5.2-Prerequiste/03-budget-setup.jpg)

4. In section **Monthly cost budget - Template**, fill in the following boxes one by one:
   -  **Budget name**: Enter `ProjectF-Monthly-Cap`
   -  **Enter your budgeted amount ($)**: Enter `77.00` (or your desired monthly budget limit, matching the estimate threshold On-Demand `~$74.09/tháng`).
   -  **Email recipients**: Enter your email address (e.g. `event.fcode.sys@gmail.com`) to receive automatic alerts when actual costs reach 85%, 100%, or forecast exceeds 100%.

![Fill in the details for budget ProjectF-Monthly-Cap ](/images/5-Workshop/5.2-Prerequiste/04-budget-details.png)

5. Scroll down to the bottom of the page and click the **`Create budget`** button in the lower right corner to complete. After creation, the system displays the green message **`Your budget ProjectF-Monthly-Cap has been created successfully`** with status **`Healthy / OK`**.

![Initialization of alarm budget ProjectF-Monthly-Cap successfully](/images/5-Workshop/5.2-Prerequiste/05-budget-created.png)

---

## Step 3: Prepare tools to connect the Database and Fork the source code repository

Since we use the **GitHub Actions CI/CD flow right on your GitHub Fork**, the entire process of compiling `Java 21`, `Node.js 24`, packaging `Docker image`, pushing to `Amazon ECR`, updating `ECS Fargate` and syncing `S3 + CloudFront` is 100% automated by GitHub's cloud server. Thanks to that, you are **not required** to install Docker, Java, Node.js or AWS CLI on your personal computer!

###  3.1. The only tool you need on your personal device

To complete the lab, on your computer you only need to prepare:

| Tools | Required? | Intended use in Workshop | Official download link |
|---|---|---|---|
| **PostgreSQL Client (`DBeaver` or `pgAdmin 4`)** | **Required** | Connect to Amazon RDS PostgreSQL (in chapter `5.3.2`) to run the SQL file to initialize the schema and sample data (seed) in the `./database/*` folder. | [dbeaver.io/download](https://dbeaver.io/download/) / [pgadmin.org](https://www.pgadmin.org/download/) |
| **Git, Docker, Java 21, Node.js** | *Optional (Optional)* | Just install it if you want to test or edit the source code under your `localhost` machine. | [git-scm.com](https://git-scm.com/downloads) · [adoptium.net](https://adoptium.net/temurin/releases/?version=21) · [nodejs.org](https://nodejs.org/en/download) |

###  3.2. Fork the Project F source code repository to your GitHub account

Because you are not on the list of contributors to the original `kazetani-SE/Project-F` repository, you will not be able to edit the **Settings → Secrets and variables** entry or configure **GitHub OIDC** to point to the original repository. You just need to operate directly on the browser by following these steps:

1. Open the browser, go to the original source code repository [ https://github.com/kazetani-SE/Project-F](https://github.com/kazetani-SE/Project-F) and click the **`Fork`** button in the upper right corner of the screen.

![Click the Fork button on the original Project F source code repository page](/images/5-Workshop/5.2-Prerequiste/06-github-fork-btn.jpg)

2. At screen **Create a new fork**, keep the repository name `Project-F` and press the blue button **`Create fork`** in the lower right corner.

![Click Create fork to create a copy of your personal GitHub account](/images/5-Workshop/5.2-Prerequiste/07-github-create-fork.png)

3. After GitHub has created the Fork at address `https://github.com/<github-username-cua-ban>/Project-F`, click on the **`Actions`** tab on the menu bar.

![Select the Actions tab on the newly created Fork](/images/5-Workshop/5.2-Prerequiste/08-github-fork-actions-tab.jpg)

4. Click the blue **`I understand my workflows, go ahead and enable them`** button to enable the GitHub Actions feature on your Fork.

![Click the button to enable GitHub Actions workflows on the Fork version](/images/5-Workshop/5.2-Prerequiste/09-github-enable-workflows.png)

5. When the screen shows **`Actions Enabled`** with workflow **`Deploy to AWS (S3/CloudFront & ECS Fargate)`** in the left column, your Fork is ready for automatic CI/CD flow.

![The Deploy to AWS workflow interface has been enabled on the Fork version](/images/5-Workshop/5.2-Prerequiste/10-github-actions-enabled.png)

[Original Project F source code repository ](https://github.com/kazetani-SE/Project-F)

###  3.3. Tagging conventions (Tag) and test data

1. **Tagging convention (Tag)**: When creating resources on the AWS Console in the following chapters, please fill in the tag:
   - **Key**: `Project`
   - **Value**: `ProjectF-Workshop`
   *(Thanks to this tag, at the end of the lab we can filter and delete resources in just a few minutes).*
2. **Test data**: Prepare a small PDF file (under 5MB) and 2 personal email addresses so that we can later try the feature of uploading invoices to S3 and sending account-level emails via SES.

---

## Step 4: Go through the Checklist before building the infrastructure

Let's go through this table once to make sure we don't get stuck in the middle:

| Place of inspection | What you need to do | When is it achieved? |
|---|---|---|
| **IAM → Roles** | Check or prepare 3 roles: **Deploy Role** (for GitHub OIDC on your Fork), **ECS Execution Role** (pull image, read SSM, write log) and **ECS Task Role** (call S3, Cognito, SES, Bedrock). | You have saved the ARN of the roles to fill in the configuration file in the next step. |
| **Service Quotas** | View Fargate vCPU, ALB and VPC limits in Singapore. | The account still has enough limit to create 1 ALB and run 2 Fargate tasks in parallel when updating the version. |
| **Billing → Budgets** | Check the Budget `ProjectF-Monthly-Cap` you just created in Step 2. | Budget displays the status **OK** with the email address to receive notifications. |
| **VPC & RDS** | Prepare the PostgreSQL connection tool (`psql` / DBeaver) and 2 SQL initialization files + seed in the `./database/*` folder (chapter 5.3.2). | You can connect from your personal computer to load schema and sample data immediately after RDS has finished initializing. |
| **Amazon SES** | Go to **Amazon SES → Verified identities** in Singapore, press **`Create identity`** to verify the sending email address and 1–2 received emails (if still in Sandbox mode). | The email status displays **Verified** in green to be ready to receive password emails. |
| **Amazon Bedrock** *(Sydney)* | Switch to Region Sydney (`ap-southeast-2`), open **Model catalog** to check Claude Haiku's Inference Profile. | You can copy Inference Profile ID (if your account has not yet opened AI, you can still fully perform all web and business sections). |

---

## Step 5: Link GitHub OIDC with the Fork version and configure Secrets & Variables

Thanks to repoing **Fork** to your personal account in Step 3.2, you have full rights to link your AWS account with the `<github-username-cua-ban>/Project-F` Fork version via the **GitHub OIDC** standard (no need to save long-term static keys):

###  5.1. Create GitHub OIDC Provider and IAM Deploy Role on AWS Console

1. On the search bar **AWS Management Console**, type **`IAM`** and click open service **IAM**.

![Search and open the IAM service on the AWS Console](/images/5-Workshop/5.2-Prerequiste/11-iam-search.jpg)

2. In the left menu (under the *Access Management* group), select **`Identity providers`** → press the **`Add provider`** button in the upper right corner.

![Select Identity providers and click the Add provider button](/images/5-Workshop/5.2-Prerequiste/12-iam-identity-providers-add.png)

3. At screen **Add Identity provider**, in section **Provider details**:
   -  **Provider type**: Select **`OpenID Connect`**.
   -  **Provider URL**: Enter `https://token.actions.githubusercontent.com`
   -  **Audience**: Enter `sts.amazonaws.com`

![Fill in OpenID Connect Provider URL and Audience information for GitHub Actions](/images/5-Workshop/5.2-Prerequiste/13-iam-oidc-provider-details.png)

4. Scroll down to **Trusted identity propagation - *optional***:
   - **Do not check** the `Configure trusted identity propagation` box *(this item is only for enterprise SSO systems such as Okta, Microsoft Entra ID...)*.
   - Press the **`Add provider`** button in the lower right corner.

![Uncheck Configure trusted identity propagation and click the Add provider button](/images/5-Workshop/5.2-Prerequiste/14-iam-oidc-add-provider-btn.png)

5. After successful creation, the screen displays the green message **`token.actions.githubusercontent.com added`**.

![Initialization of Identity Provider token.actions.githubusercontent.com was successful](/images/5-Workshop/5.2-Prerequiste/15-iam-oidc-provider-added.png)

6. Next, in the left menu of **IAM**, select **`Roles`** → press the **`Create role`** button in the upper right corner (or press the **`Assign role`** button right on the green notification bar).

![Select Roles in the left menu and click the Create role button](/images/5-Workshop/5.2-Prerequiste/16-iam-roles-create-btn.jpg)

7. At screen **Select trusted entity**:
   -  **Trusted entity type**: Select **`Web identity`**.
   - Under section **Web identity**:
     -  **Identity provider**: Select `token.actions.githubusercontent.com`.
     -  **Audience**: Select `sts.amazonaws.com`.

![Select Trusted entity type as Web identity with provider token.actions.githubusercontent.com ](/images/5-Workshop/5.2-Prerequiste/17-iam-role-web-identity.jpg)

8. Scroll down in the same **Web identity** box, fill in your Fork source code repository information:
   -  **GitHub organization**: Fill in **`<github-username-cua-ban>`** *(which is the personal GitHub account name containing your Fork version, absolutely do not fill in `kazetani-SE`)*.
   - ** GitHub repository - *optional***: Enter `Project-F`.
   - ** GitHub branch - *optional***: Fill in `main` (or leave it blank to allow all branches on your Fork) → press the ** `Next` ** button.

![Enter GitHub organization as your username, repository as Project-F, branch as main and click Next](/images/5-Workshop/5.2-Prerequiste/18-iam-role-github-repo-details.png)

9. At screen **Add permissions**:
   - In the **Permissions policies** search box, type `ProjectF-Workshop-Dev-Policy`.
   - Check the box next to **`ProjectF-Workshop-Dev-Policy`** → press the **`Next`** button in the lower right corner.

![Find and select policy ProjectF-Workshop-Dev-Policy and click Next](/images/5-Workshop/5.2-Prerequiste/19-iam-role-add-permissions.png)

10. At screen **Name, review, and create**:
    -  **Role name**: Enter `ProjectF-GitHubActions-DeployRole`
    - Scroll down to the bottom of the page and press the **`Create role`** button.

![Name the Role ProjectF-GitHubActions-DeployRole and click Create role](/images/5-Workshop/5.2-Prerequiste/20-iam-role-name-review.png)

11. After the system reports **`Role ProjectF-GitHubActions-DeployRole created`**, click the **`View role`** button (or click the name `ProjectF-GitHubActions-DeployRole` in the list) and copy the string **ARN** of the Role (in the form `arn:aws:iam::<ACCOUNT_ID>:role/ProjectF-GitHubActions-DeployRole`).

![Successfully create Role ProjectF-GitHubActions-DeployRole and click to copy ARN ](/images/5-Workshop/5.2-Prerequiste/21-iam-role-created.png)

12. **Update Trust Policy according to `Immutable subject claim` of Fork GitHub version** *(Required for new Forks on GitHub)*:
    - On page GitHub **your Fork version**, go to **`Settings` → `Actions` → `OIDC`** and click the copy button in box **`Default subject claim prefix`** (formatted `repo:<username>@<owner_id>/Project-F@<repo_id>`).

![Copy Default subject claim prefix in Settings -> Actions -> OIDC on Fork GitHub ](/images/5-Workshop/5.2-Prerequiste/21a-github-oidc-subject-claim.png)

    - Return to the details page of Role **`ProjectF-GitHubActions-DeployRole`** on AWS IAM → select tab **`Trust relationships`** → click **`Edit trust policy`**.
    - Edit the entry `Condition` to **`StringLike`** and paste the copied string with `:*` at the end (remember to keep `Federated` ARN and `aud: sts.amazonaws.com` intact), then press **`Update policy`**:

```json
"Condition": {
    "StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
    },
    "StringLike": {
        "token.actions.githubusercontent.com:sub": "<DEFAULT_SUBJECT_CLAIM_PREFIX>:*"
    }
}
```

![Open ProjectF-GitHubActions-DeployRole's Trust relationships tab and click Edit trust policy](/images/5-Workshop/5.2-Prerequiste/21b-iam-role-trust-relationships.png)

![Update Condition to StringLike with Default subject claim prefix and click Update policy](/images/5-Workshop/5.2-Prerequiste/21c-iam-role-edit-trust-policy.png)

### 5.2. Declare Secrets and Variables on your GitHub Fork

Now open your Fork GitHub page (`https://github.com/<github-username-cua-ban>/Project-F`) and follow these steps:

1. On the menu bar of the Fork version repository, click on the **`Settings`** tab.

![Select the Settings tab on the GitHub Fork page](/images/5-Workshop/5.2-Prerequiste/22-github-settings-tab.png)

2. In the left menu column, expand **`Secrets and variables`** → select **`Actions`**, then on the **`Secrets`** tab click the green button **`New repository secret`**.

![Select Secrets and variables -> Actions and click New repository secret](/images/5-Workshop/5.2-Prerequiste/23-github-secrets-and-variables-actions.png)

3. At screen **New secret**:
   -  **Name**: Enter `AWS_ROLE_ARN`
   -  **Secret**: Paste ARN of the role `ProjectF-GitHubActions-DeployRole` (`arn:aws:iam::<ACCOUNT_ID>:role/ProjectF-GitHubActions-DeployRole`) you just copied in section 5.1 → press **`Add secret`**.

![Enter Name as AWS_ROLE_ARN, paste ARN of Deploy Role and click Add secret](/images/5-Workshop/5.2-Prerequiste/24-github-new-secret-aws-role-arn.png)

4. Once added, `AWS_ROLE_ARN` will appear in the **Repository secrets** list.

![Confirm secret AWS_ROLE_ARN has been saved in Repository secrets](/images/5-Workshop/5.2-Prerequiste/25-github-secret-aws-role-arn-added.png)

*(Small note: Our Workflow CI/CD will download the existing Task Definition on ECS to attach the new image, so you only need to register the first revision of the Task Definition in chapter 5.4.3 and the next GitHub Actions on your Fork version will automatically update!).*
