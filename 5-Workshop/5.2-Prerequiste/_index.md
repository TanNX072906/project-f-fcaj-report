---
title: "Prerequisites"
weight: 2
chapter: false
pre: "<b>5.2. </b>"
---

Before provisioning resources, have an IAM user for the lab and access to your GitHub fork. Keep the AWS account ID, deployment regions, database access details, and resource names available throughout the workshop.

## Step 1. Attach permissions to the IAM user
Ask the lab administrator to create and attach the following workshop policies in IAM. Review the actions and resource scope for your assigned lab before creating them. Sign in as the IAM user and confirm the policies appear under **IAM → Users → Permissions**.

### 1.1 Service permissions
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

### 1.2 Pass only the ECS roles
Replace the account and role placeholders with your lab values. Create the policy in **IAM → Policies → Create policy → JSON**.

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

### 1.3 Attach the policies
Under **IAM → Users → your user → Permissions → Add permissions → Attach policies directly**, select the service permissions and the ECS PassRole policy. Review the selection and finish.

## Step 2. Check the account and select a Region
Match the account ID in the AWS console to your lab account. Use Singapore (`ap-southeast-1`) for VPC, ECS, RDS, S3, Cognito, SES, SSM, and CloudWatch. Configure CloudFront and its WAF web ACL in the global scope. Use Sydney (`ap-southeast-2`) when working with Bedrock.

## Step 3. Set a monthly cost budget
In **Billing and Cost Management → Budgets → Create budget**, choose the **Monthly cost budget** template. Enter an amount for the lab and the alert recipient. Verify the budget and recipient after saving.

## Step 4. Prepare the database client and fork
Install DBeaver or pgAdmin 4 to run the SQL files against PostgreSQL. Fork [Project F](https://github.com/kazetani-SE/Project-F) into your GitHub account and confirm that you can edit repository settings and enable workflows. Tag resources consistently and prepare a test account and synthetic data for the demo.

## Step 5. Review lab readiness
Verify account access and permissions, available Regions and quotas, the budget alert, the database administration path, and access to the GitHub fork.

## Step 6. Configure GitHub OIDC
In IAM, configure the provider `https://token.actions.githubusercontent.com` with audience `sts.amazonaws.com`. Create a deploy role trusted by the workshop fork and authorized branch. In **Settings → Secrets and variables → Actions**, save the role ARN as `AWS_ROLE_ARN`. After provisioning, set `S3_FRONTEND_BUCKET`, `CLOUDFRONT_DISTRIBUTION_ID`, `ECR_BACKEND_REPOSITORY`, `ECS_CLUSTER`, `ECS_SERVICE`, `ECS_TASK_DEFINITION_FAMILY`, and `ECS_CONTAINER_NAME` from the lab. Register the first task-definition revision before running the backend workflow.

<!-- Screenshot: Iam create policy json (/images/5-Workshop/5.2-Prerequiste/03-iam-create-policy-json.png) -->

<!-- Screenshot: Iam review and create policy (/images/5-Workshop/5.2-Prerequiste/04-iam-review-and-create-policy.png) -->

<!-- Screenshot: Iam attach policy to user (/images/5-Workshop/5.2-Prerequiste/05-iam-attach-policy-to-user.png) -->

<!-- Screenshot: Select singapore region (/images/5-Workshop/5.2-Prerequiste/06-select-singapore-region.png) -->

<!-- Screenshot: Billing_and_cost_image (/images/5-Workshop/5.2-Prerequiste/02-Billing_and_Cost_image.png) -->

<!-- Screenshot: Budget setup (/images/5-Workshop/5.2-Prerequiste/03-budget-setup.png) -->

<!-- Screenshot: Create aws budget (/images/5-Workshop/5.2-Prerequiste/02-create-aws-budget.png) -->

<!-- Screenshot: Clone project repo (/images/5-Workshop/5.2-Prerequiste/01-clone-project-repo.png) -->

<!-- Screenshot: Github actions secrets variables (/images/5-Workshop/5.2-Prerequiste/07-github-actions-secrets-variables.png) -->
