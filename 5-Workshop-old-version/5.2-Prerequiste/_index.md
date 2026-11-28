---
title: "Prerequisites"
weight: 2
chapter: false
pre: "<b>5.2. </b>"
---

1. Use an AWS account authorized to create lab resources in Singapore, configure CloudFront and WAF, and call Bedrock in Sydney if you plan to demo AI. Configure an AWS Budget and email notifications first.
2. Install Git, AWS CLI v2, Docker, Java 21, Maven, Node.js 24, and `psql`. The sample commands use Bash. Confirm the active account with `aws sts get-caller-identity`.
3. Get the source and record the commit for your demo. Prepare a small PDF, one test event, and two test members with different permissions. Use synthetic data.
4. Choose unique names for buckets, log groups, the ECS service, and SSM parameters. Tag resources `Project=ProjectF-Workshop` to identify them during cleanup.
5. To use the provided workflow, obtain GitHub Actions and OIDC role configuration access. Keep DB passwords, SMTP credentials, and AI keys in SSM SecureString. Vite build variables appear in the public bundle.

```bash
git clone https://github.com/kazetani-SE/Project-F.git
cd Project-F
git rev-parse --short HEAD
aws sts get-caller-identity
```

[Project F repository](https://github.com/kazetani-SE/Project-F)

## IAM user and required permission policies

Before starting, you need an **IAM user in the workshop AWS account** with permission policies attached to **create, configure, inspect, and clean up** Project F resources. The lab administrator prepares policies covering the operations below and scopes permissions to resource ARNs wherever supported.

| Policy scope | Operations the IAM user needs |
|---|---|
| Network and database | Manage the VPC, subnets, route tables, internet gateway, S3 gateway endpoint, security groups, RDS DB subnet group, DB instance, and snapshots. |
| Containers | Manage the ECR repository, ECS cluster, task definitions, services, Application Auto Scaling policies, ALB, listeners, and target groups. Pass the two required ECS roles using the example below. |
| Storage and delivery | Manage S3 buckets and objects, CORS, lifecycle, bucket policies, CloudFront distributions, OAC, Functions, invalidations, and WAFv2 web ACLs. |
| Identity and configuration | Manage the Cognito user pool, app client, test users, and lab SSM parameters. Include SES permissions for sender verification and appropriate KMS permissions when using a customer-managed key. |
| Operations | Inspect quotas, configure AWS Budgets, and manage log groups, CloudWatch alarms, and SNS topics. Include CloudTrail permissions for the audit exercise and inference profile lookup for the optional Bedrock exercise. |

**Example policy for registering an ECS task definition.** Replace the values in angle brackets with the account ID and the names or paths of the two lab roles. This JSON grants the role-passing portion of the required permissions.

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

In **IAM → Policies → Create policy → JSON**, the administrator creates the example policy. Then open **IAM → Users → select the IAM user → Permissions → Add permissions → Attach policies directly**, select this policy together with the service policies listed above, and confirm. Review the attached policies on the **Permissions** tab. Use IAM Policy Simulator to check `iam:PassRole` against the two actual role ARNs.

[AWS IAM – PassRole](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)

## IAM actions by workshop step

Each JSON array is the value of an IAM statement's `Action` field. Split policies by service according to the assigned exercise. Scope resource-level operations to lab ARNs and separate list operations that require `Resource: "*"`. Use the conditional statement above for `iam:PassRole`.

CloudShell permissions apply when using the console terminal. Reserve `cloudwatch:SetAlarmState` for alarm testing. Include `wafv2:AssociateWebACL` and `wafv2:DisassociateWebACL` when attaching or removing a web ACL through a CloudFront distribution update. For Budgets console access, add `billing:GetBillingData` when viewing cost data and `budgets:CreateBudgetAction` only when configuring automated budget actions.

### Core deployment and cleanup

**VPC, subnet, route, endpoint, security group**

```json
[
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
  "ec2:DeleteTags"
]
```

**RDS PostgreSQL**

```json
[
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
  "rds:RemoveTagsFromResource"
]
```

**ECR**

```json
[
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
  "ecr:UntagResource"
]
```

**ECS Fargate**

```json
[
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
  "ecs:UntagResource"
]
```

**ECS Auto Scaling**

```json
[
  "application-autoscaling:RegisterScalableTarget",
  "application-autoscaling:DescribeScalableTargets",
  "application-autoscaling:DeregisterScalableTarget",
  "application-autoscaling:PutScalingPolicy",
  "application-autoscaling:DescribeScalingPolicies",
  "application-autoscaling:DeleteScalingPolicy",
  "application-autoscaling:DescribeScalingActivities"
]
```

**ALB**

```json
[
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
  "elasticloadbalancing:RemoveTags"
]
```

**S3**

```json
[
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
  "s3:AbortMultipartUpload"
]
```

**CloudFront**

```json
[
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
  "cloudfront:UntagResource"
]
```

**WAF**

```json
[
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
  "wafv2:UntagResource"
]
```

**Cognito**

```json
[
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
  "cognito-idp:UntagResource"
]
```

**SSM Parameter Store**

```json
[
  "ssm:DescribeParameters",
  "ssm:PutParameter",
  "ssm:DeleteParameter",
  "ssm:DeleteParameters",
  "ssm:AddTagsToResource",
  "ssm:RemoveTagsFromResource",
  "ssm:ListTagsForResource"
]
```

**CloudWatch Logs**

```json
[
  "logs:DescribeLogGroups",
  "logs:CreateLogGroup",
  "logs:PutRetentionPolicy",
  "logs:DescribeLogStreams",
  "logs:GetLogEvents",
  "logs:FilterLogEvents",
  "logs:DeleteLogGroup",
  "logs:TagResource",
  "logs:UntagResource"
]
```

**CloudWatch**

```json
[
  "cloudwatch:ListMetrics",
  "cloudwatch:GetMetricData",
  "cloudwatch:GetMetricStatistics",
  "cloudwatch:DescribeAlarms",
  "cloudwatch:DescribeAlarmHistory",
  "cloudwatch:PutMetricAlarm",
  "cloudwatch:DeleteAlarms",
  "cloudwatch:SetAlarmState"
]
```

**SNS**

```json
[
  "sns:ListTopics",
  "sns:CreateTopic",
  "sns:GetTopicAttributes",
  "sns:SetTopicAttributes",
  "sns:Subscribe",
  "sns:ListSubscriptionsByTopic",
  "sns:Unsubscribe",
  "sns:DeleteTopic",
  "sns:TagResource",
  "sns:UntagResource"
]
```

**AWS Budgets**

```json
[
  "budgets:ViewBudget",
  "budgets:ModifyBudget"
]
```

**Service Quotas**

```json
[
  "servicequotas:ListServices",
  "servicequotas:ListServiceQuotas",
  "servicequotas:GetServiceQuota"
]
```

**CloudShell**

```json
[
  "cloudshell:CreateEnvironment",
  "cloudshell:DescribeEnvironments",
  "cloudshell:GetEnvironmentStatus",
  "cloudshell:StartEnvironment",
  "cloudshell:CreateSession",
  "cloudshell:PutCredentials",
  "cloudshell:StopEnvironment"
]
```

**IAM**

```json
[
  "iam:GetRole",
  "iam:ListRoles",
  "iam:ListAttachedRolePolicies",
  "iam:ListRolePolicies",
  "iam:PassRole"
]
```

### Conditional exercises and administrator setup

**SES**

```json
[
  "ses:GetAccount",
  "ses:ListEmailIdentities",
  "ses:CreateEmailIdentity",
  "ses:GetEmailIdentity",
  "ses:DeleteEmailIdentity",
  "ses:SendEmail"
]
```

**Bedrock**

```json
[
  "bedrock:ListInferenceProfiles",
  "bedrock:GetInferenceProfile",
  "bedrock:ListFoundationModels",
  "bedrock:GetFoundationModel"
]
```

**CloudTrail**

```json
[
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
  "cloudtrail:RemoveTags"
]
```

**ACM**

```json
[
  "acm:ListCertificates",
  "acm:DescribeCertificate",
  "acm:RequestCertificate",
  "acm:DeleteCertificate"
]
```

**KMS**

```json
[
  "kms:ListAliases",
  "kms:DescribeKey",
  "kms:Encrypt",
  "kms:Decrypt",
  "kms:GenerateDataKey",
  "kms:CreateGrant"
]
```

**GitHub OIDC**

```json
[
  "iam:ListOpenIDConnectProviders",
  "iam:GetOpenIDConnectProvider",
  "iam:CreateOpenIDConnectProvider",
  "iam:DeleteOpenIDConnectProvider"
]
```

**IAM roles**

```json
[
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
]
```

An administrator handles the GitHub OIDC and IAM role groups if the lab roles do not already exist. Restrict service-linked role creation by service name, role management by lab role ARN, and KMS operations by key. For SES SMTP, use credentials provisioned by the administrator. The ECS execution role needs `ssm:GetParameters` for startup secret injection. The application's task role needs `bedrock:InvokeModel` for inference. Check dependent actions and supported ARN types before creating policies.

[AWS Service Authorization Reference](https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html)

## Check the account and Regions

1. Sign in to the AWS Console with the IAM user that has the policies attached. Open AWS CloudShell from that session to run the identity and Region checks below.
2. Select **Singapore** for VPC, ECS, RDS, S3, Cognito, and SES. For CloudFront protection, select the **Global (CloudFront)** WAF scope. AWS CLI uses `us-east-1` for WAF scope `CLOUDFRONT`. Select **Sydney** when checking Bedrock for the AI demo.
3. Run these read-only checks. Match the account and ARN to the console session, select two available AZs for the network plan, and record a PostgreSQL 18 version available for the intended instance class. If the final query is empty, revisit the engine, version, and instance class in RDS before finalizing costs.

```bash
export AWS_REGION=ap-southeast-1
aws sts get-caller-identity --query '{Account:Account,Principal:Arn}'
aws ec2 describe-availability-zones --region "$AWS_REGION" --filters Name=state,Values=available --query 'AvailabilityZones[].ZoneName'
aws rds describe-orderable-db-instance-options --engine postgres --db-instance-class db.t4g.micro --region "$AWS_REGION" --query "OrderableDBInstanceOptions[?starts_with(EngineVersion, '18.')].EngineVersion" --output text
```

## Review permissions and capacity

| Where to look | Prepare | Readiness check |
|---|---|---|
| IAM → Roles | Identify the deployment role, ECS task execution role, and ECS task role. The deployment role needs `iam:PassRole` for both ECS roles. The execution role pulls ECR images, writes logs, and reads parameters referenced by the task. | Record role ARNs or identify the lab administrator who can create them. For a customer-managed KMS key, grant the execution role permission to decrypt the relevant parameters. |
| Service Quotas → Amazon ECS, Elastic Load Balancing, Amazon VPC | Compare current usage with Singapore quotas for Fargate On-Demand vCPUs, ALBs, VPCs, and gateways. Check available subnet addresses for task ENIs. | Capacity accommodates an ALB across two AZs and overlapping old and new tasks during rolling deployment. |
| Billing → Budgets | Choose a lab-specific threshold, add a recipient, and assign an owner to review alerts. The estimate in section 5.1 covers a full month. | Verify the account and recipient. Budget alerts have a reporting delay and do not automatically stop resources. |
| VPC and RDS | Compare existing CIDRs with the proposed network. Arrange private administration access and a tested Cognito-compatible database baseline as described in section 5.3.2. | Identify the host for `psql`, the migration owner, and the baseline to use. |
| SES → Account dashboard, Verified identities | Check sandbox status in Singapore. Prepare a verified sender and, in the sandbox, a verified recipient. | Two test mailboxes are available for provisioning or recovery. |
| Bedrock in Sydney, for the AI demo | Match task configuration to an inference profile available to the account. Check model invocation permissions and organization Region restrictions for cross-region inference. | Record the profile ID and prepare to demonstrate the core application independently if model access is pending. |

## Prepare the pipeline configuration

Under GitHub **Settings → Secrets and variables → Actions**, prepare the `AWS_ROLE_ARN` OIDC secret. Record planned lab resource names. Once provisioned, set `S3_FRONTEND_BUCKET`, `CLOUDFRONT_DISTRIBUTION_ID`, `ECR_BACKEND_REPOSITORY`, `ECS_CLUSTER`, `ECS_SERVICE`, `ECS_TASK_DEFINITION_FAMILY`, and `ECS_CONTAINER_NAME` to match the deployed resources. Check that the role trust policy matches the authorized repository and branch. The workflow fetches an existing task definition, so register its first revision before the first backend deployment through Actions.
