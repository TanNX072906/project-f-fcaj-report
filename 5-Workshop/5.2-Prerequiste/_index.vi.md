---
title: "Chuẩn bị"
weight: 2
chapter: false
pre: "<b>5.2. </b>"
---

Trong phần này, chúng ta sẽ bắt đầu từ điều kiện tiên quyết quan trọng nhất là **thiết lập quyền (Permissions & Policies) cho tài khoản IAM User (Dev)**, sau đó chọn đúng Region trên AWS Console, cài đặt cảnh báo chi phí (AWS Budgets), tải mã nguồn về máy và chuẩn bị biến cho GitHub Actions.

---

## Bước 1: Thiết lập quyền (Permissions & Policies) cho tài khoản IAM User (Dev)

Trước khi có thể tạo ngân sách cảnh báo hay khởi tạo bất kỳ dịch vụ AWS nào, tài khoản **IAM User (Dev)** mà bạn dùng để thực hành cần được cấp đủ quyền thao tác trên các nhóm dịch vụ của **Project F**:

| Nhóm dịch vụ | Chúng ta dùng để làm gì? |
|---|---|
| **Mạng & Database (`VPC`, `RDS`)** | Tạo mạng ảo VPC, chia Public/Private Subnet, gắn S3 Gateway Endpoint và khởi tạo cơ sở dữ liệu PostgreSQL trên Amazon RDS. |
| **Container & Load Balancer (`ECR`, `ECS`, `ALB`)** | Đẩy Docker image lên ECR, chạy ứng dụng Spring Boot trên ECS Fargate (kèm Auto Scaling) và chia tải qua ALB. |
| **Lưu trữ & CDN (`S3`, `CloudFront`, `WAF`)** | Lưu web tĩnh React và file hóa đơn/tài liệu trên S3, phân phối qua CloudFront HTTPS và chặn request xấu bằng AWS WAF. |
| **Đăng nhập, Email & Bí mật (`Cognito`, `SES`, `SSM`)** | Quản lý tài khoản đăng nhập bằng Cognito, gửi email mật khẩu qua SES và cất giữ các biến nhạy cảm (`DB_PASSWORD`, API key) trong SSM Parameter Store. |
| **Giám sát, Chi phí & AI (`CloudWatch`, `SNS`, `Budgets`, `Bedrock`)** | Xem log container trên CloudWatch, nhận email cảnh báo qua SNS, kiểm soát ngân sách với Budgets và gọi mô hình AI trên Bedrock. |

### 1.1. IAM permissions

Gắn IAM permission policy sau vào tài khoản AWS user của bạn để triển khai và dọn dẹp tài nguyên trong workshop này:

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

[Tra cứu thêm tại AWS Service Authorization Reference](https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html)

### 1.2. Tạo Policy `iam:PassRole` cho ECS Task

Khi đăng ký ECS Task Definition ở chương sau, tài khoản Dev của bạn bắt buộc phải có quyền `iam:PassRole` để chuyển giao 2 role (`Execution Role` và `Task Role`) cho dịch vụ ECS. Chúng ta cùng tạo policy này theo từng bước trên giao diện:

1. Trên thanh tìm kiếm AWS Console, bạn gõ **`IAM`** và mở dịch vụ **Identity and Access Management**.
2. Ở menu bên trái, bạn bấm vào **`Policies`** (dưới nhóm *Access management*), sau đó bấm nút **`Create policy`** ở góc trên bên phải.
3. Tại màn hình **Specify permissions**, bạn bấm chuyển sang nút **`JSON`** ở góc phải của khung Policy editor.
4. Xóa nội dung mặc định và dán đoạn JSON dưới đây vào ô soạn thảo (nhớ thay `<ACCOUNT_ID>`, `<TASK_EXECUTION_ROLE>` và `<TASK_ROLE>` bằng Account ID 12 số và tên 2 role của bạn, ví dụ `ecsTaskExecutionRole` và `project-f-ecs-task-role`), rồi bấm nút **`Next`**:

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

![Dán nội dung JSON của Policy iam:PassRole vào trình soạn thảo](/images/5-Workshop/5.2-Prerequiste/03-iam-create-policy-json.png)
*(Hình 5.2.1: Chuyển sang chế độ `JSON` trong màn hình `Create policy`, dán cấu hình `iam:PassRole` và bấm `Next`)*

5. Tại màn hình **Review and create**:
   - **Policy name**: Điền `ProjectF-EcsPassRole-Policy`
   - **Description**: Điền `Allow passing Task Execution Role and Task Role to Amazon ECS`
   - Kéo xuống cuối trang và bấm nút **`Create policy`**.

![Đặt tên Policy và bấm Create policy](/images/5-Workshop/5.2-Prerequiste/04-iam-review-and-create-policy.png)
*(Hình 5.2.2: Điền ô `Policy name` là `ProjectF-EcsPassRole-Policy` và bấm `Create policy`)*

### 1.3. Gắn Policy trực tiếp vào IAM User của bạn

1. Ở menu bên trái của trang **IAM**, bạn chọn **`Users`** và bấm vào tên **IAM User (Dev)** mà bạn đang sử dụng.
2. Tại tab **`Permissions`**, bạn bấm nút **`Add permissions`** → chọn **`Add permissions`** từ menu thả xuống.
3. Ở mục **Permissions options**, chọn ô **`Attach policies directly`**.
4. Tại ô tìm kiếm **Filter policies**, bạn gõ `ProjectF-EcsPassRole-Policy`, tích vào ô vuông bên cạnh tên policy (cùng các policy dịch vụ ở mục 1.1), bấm **`Next`** rồi bấm **`Add permissions`**.

![Gắn Policy trực tiếp vào IAM User](/images/5-Workshop/5.2-Prerequiste/05-iam-attach-policy-to-user.png)
*(Hình 5.2.3: Chọn `Attach policies directly`, tích chọn `ProjectF-EcsPassRole-Policy` và bấm `Next` → `Add permissions`)*

[Tài liệu tham khảo AWS IAM – PassRole](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)

---

## Bước 2: Kiểm tra tài khoản và chọn Region trên AWS Console

Sau khi tài khoản IAM User của bạn đã có đầy đủ quyền hạn, bạn hãy kiểm tra nhanh thông tin đăng nhập và nút chọn Region ở góc trên bên phải màn hình **AWS Management Console**:

1. **Kiểm tra tài khoản đăng nhập**: Bấm vào tên tài khoản ở góc trên cùng bên phải để đối chiếu **Account ID (12 chữ số)** và tên **IAM User** bạn vừa cấp quyền ở Bước 1.
2. **Chọn đúng Region trên thanh điều hướng (góc trên bên phải)**:
   - Chọn **`Asia Pacific (Singapore) ap-southeast-1`**: Dùng cho hầu hết các bước tạo hạ tầng (VPC, ECS, RDS, S3, Cognito, SES, SSM, CloudWatch).
   - Chọn **`Global`**: Tự động hiển thị khi bạn cấu hình CloudFront hoặc tạo Web ACL cho CloudFront trên AWS WAF.
   - Chọn **`Asia Pacific (Sydney) ap-southeast-2`**: Chỉ chuyển sang Region này khi chúng ta cấu hình và kiểm tra mô hình AI trên **Amazon Bedrock**.

![Kiểm tra thông tin IAM User và chọn Region Asia Pacific (Singapore) ap-southeast-1 trên AWS Console](/images/5-Workshop/5.2-Prerequiste/06-select-singapore-region.png)
*(Hình 5.2.4: Kiểm tra đúng IAM User / Account ID và chọn Region `Asia Pacific (Singapore) ap-southeast-1` ở góc trên bên phải AWS Console)*

---

## Bước 3: Thiết lập cảnh báo ngân sách (AWS Budgets)

Tiếp theo, chúng ta sẽ tạo một ngân sách cảnh báo để kiểm soát chi phí trong suốt quá trình thực hành:

1. Trên thanh tìm kiếm ở góc trên cùng của **AWS Management Console**, bạn gõ **`Billing and Cost Management`** và bấm chọn dịch vụ.
![Mở dịch vụ Billing and Cost Management](/images/5-Workshop/5.2-Prerequiste/02-Billing_and_Cost_image.png)
2. Ở thanh menu bên trái, bạn chọn mục **`Budgets`** (dưới nhóm *Budgets and Planning*), sau đó bấm nút màu cam **`Create budget`** ở góc phải.
3. Tại mục **Budget setup**:
   - Chọn ô **`Use a template (simplified)`**.
   - Dưới mục **Templates**, chọn **`Monthly cost budget`**.
![Thiết lập budget](/images/5-Workshop/5.2-Prerequiste/03-budget-setup.png)
4. Tại mục **Details**, bạn điền lần lượt các ô:
   - **Budget name**: Điền `ProjectF-Monthly-Cap`
   - **Enter your budgeted amount ($)**: Điền `10.00` (hoặc hạn mức ngân sách bạn mong muốn, ví dụ `5.00`).
   - **Email recipients**: Điền địa chỉ email cá nhân của bạn (ví dụ: `your-email@gmail.com`) để nhận cảnh báo khi chi phí chạm mốc 85%, 100% hoặc dự báo vượt ngưỡng.
5. Bấm nút **`Create budget`** ở góc dưới bên phải để hoàn tất.

![Tạo ngân sách cảnh báo chi phí trên AWS Budgets](/images/5-Workshop/5.2-Prerequiste/02-create-aws-budget.png)
*(Hình 5.2.5: Chọn mẫu `Monthly cost budget`, điền tên `ProjectF-Monthly-Cap`, số tiền ngân sách, email nhận thông báo và bấm `Create budget`)*

---

## Bước 4: Chuẩn bị công cụ kết nối Database và Fork kho mã nguồn

Vì chúng ta sử dụng luồng **GitHub Actions CI/CD ngay trên bản Fork GitHub của bạn**, toàn bộ quá trình biên dịch `Java 21`, `Node.js 24`, đóng gói `Docker image`, đẩy lên `Amazon ECR`, cập nhật `ECS Fargate` và đồng bộ `S3 + CloudFront` đều được máy chủ đám mây của GitHub tự động thực hiện 100%. Nhờ vậy, bạn **không bắt buộc** phải cài đặt Docker, Java, Node.js hay AWS CLI lên máy tính cá nhân!

### 4.1. Công cụ duy nhất bạn cần trên máy cá nhân

Để thực hiện trọn vẹn bài lab, trên máy tính của bạn chỉ cần chuẩn bị:

| Công cụ | Bắt buộc? | Mục đích sử dụng trong Workshop | Link tải chính thức |
|---|---|---|---|
| **PostgreSQL Client (`DBeaver` hoặc `pgAdmin 4`)** | **Bắt buộc** | Kết nối tới Amazon RDS PostgreSQL (ở chương `5.3.2`) để chạy file SQL khởi tạo schema và dữ liệu mẫu (seed) trong thư mục `./database/*`. | [dbeaver.io/download](https://dbeaver.io/download/) / [pgadmin.org](https://www.pgadmin.org/download/) |
| **Git, Docker, Java 21, Node.js** | *Tùy chọn (Không bắt buộc)* | Chỉ cần cài nếu bạn muốn chạy thử hoặc chỉnh sửa mã nguồn dưới máy `localhost` của mình. | [git-scm.com](https://git-scm.com/downloads) · [adoptium.net](https://adoptium.net/temurin/releases/?version=21) · [nodejs.org](https://nodejs.org/en/download) |

### 4.2. Fork kho mã nguồn Project F về tài khoản GitHub của bạn

Vì bạn không nằm trong danh sách cộng tác viên (Contributors) của repository gốc `kazetani-SE/Project-F`, bạn sẽ không thể chỉnh sửa mục **Settings → Secrets and variables** hay cấu hình **GitHub OIDC** trỏ về repo gốc. Bạn chỉ cần thao tác trực tiếp trên trình duyệt theo 3 bước sau:

1. Mở trình duyệt và truy cập kho mã nguồn gốc: [https://github.com/kazetani-SE/Project-F](https://github.com/kazetani-SE/Project-F).
2. Ở góc trên bên phải màn hình GitHub, bạn bấm vào nút **`Fork`** → giữ nguyên tên repository là `Project-F` và bấm nút màu xanh **`Create fork`**.
3. Sau khi GitHub tạo xong bản Fork tại địa chỉ `https://github.com/<github-username-cua-ban>/Project-F`:
   - Bạn bấm vào tab **`Actions`** trên thanh menu của bản Fork.
   - Bấm nút màu xanh **`I understand my workflows, go ahead and enable them`** để kích hoạt workflow `.github/workflows/deploy.yaml` trên bản Fork của bạn.

![Fork và tải mã nguồn Project F về máy](/images/5-Workshop/5.2-Prerequiste/01-clone-project-repo.png)
*(Hình 5.2.6: Bấm `Fork` trên GitHub để tạo bản sao về tài khoản cá nhân và bật tab `Actions`)*

[Kho mã nguồn Project F gốc](https://github.com/kazetani-SE/Project-F)

### 4.3. Quy ước gắn thẻ (Tag) và dữ liệu thử nghiệm

1. **Quy ước gắn thẻ (Tag)**: Khi tạo các tài nguyên trên AWS Console ở những chương sau, bạn hãy điền tag:
   - **Key**: `Project`
   - **Value**: `ProjectF-Workshop`
   *(Nhờ tag này, lúc kết thúc bài lab chúng ta có thể lọc và xóa sạch tài nguyên chỉ trong vài phút).*
2. **Dữ liệu thử nghiệm**: Chuẩn bị sẵn 1 file PDF nhỏ (dưới 5MB) và 2 địa chỉ email cá nhân để lát nữa chúng ta thử tính năng tải hóa đơn lên S3 và gửi mail cấp tài khoản qua SES.

---

## Bước 5: Điểm qua Checklist sẵn sàng trước khi dựng hạ tầng

Bạn hãy lướt qua bảng này một lượt để chắc chắn chúng ta không bị vướng giữa chừng:

| Nơi kiểm tra | Việc bạn cần làm | Khi nào là đạt? |
|---|---|---|
| **IAM → Roles** | Kiểm tra hoặc chuẩn bị 3 role: **Deploy Role** (cho GitHub OIDC trên bản Fork của bạn), **ECS Execution Role** (kéo image, đọc SSM, ghi log) và **ECS Task Role** (gọi S3, Cognito, SES, Bedrock). | Bạn đã lưu lại ARN của các role để điền vào file cấu hình ở bước sau. |
| **Service Quotas** | Xem hạn mức Fargate vCPU, ALB và VPC tại Singapore. | Tài khoản còn đủ hạn mức để tạo 1 ALB và chạy 2 Fargate tasks song song lúc cập nhật phiên bản. |
| **Billing → Budgets** | Kiểm tra lại Budget `ProjectF-Monthly-Cap` vừa tạo ở Bước 3. | Budget hiển thị trạng thái **OK** kèm địa chỉ email nhận thông báo. |
| **VPC & RDS** | Chuẩn bị sẵn công cụ kết nối PostgreSQL (`psql` / DBeaver) và 2 file SQL khởi tạo + seed trong thư mục `./database/*` (chương 5.3.2). | Bạn có thể kết nối từ máy cá nhân để nạp schema và dữ liệu mẫu ngay sau khi RDS khởi tạo xong. |
| **Amazon SES** | Vào **Amazon SES → Verified identities** tại Singapore, bấm **`Create identity`** để xác minh địa chỉ email gửi đi và 1–2 email nhận (nếu còn ở chế độ Sandbox). | Trạng thái email hiển thị **Verified** màu xanh lá để sẵn sàng nhận mail mật khẩu. |
| **Amazon Bedrock** *(Sydney)* | Chuyển sang Region Sydney (`ap-southeast-2`), mở **Model catalog** kiểm tra Inference Profile của Claude Haiku. | Bạn copy được Inference Profile ID (nếu tài khoản chưa mở kịp AI, bạn vẫn thực hành trọn vẹn được toàn bộ phần web và nghiệp vụ). |

---

## Bước 6: Liên kết GitHub OIDC với bản Fork và cấu hình Secrets & Variables

Nhờ đã **Fork** repo về tài khoản cá nhân ở Bước 4.2, bạn có toàn quyền liên kết tài khoản AWS của bạn với bản Fork `<github-username-cua-ban>/Project-F` thông qua chuẩn **GitHub OIDC** (không cần lưu khóa tĩnh lâu dài):

### 6.1. Tạo GitHub OIDC Provider và IAM Deploy Role trên AWS Console

1. Trên **AWS Management Console**, bạn mở dịch vụ **`IAM`** → ở menu bên trái chọn **`Identity providers`** → bấm nút **`Add provider`**.
2. Tại màn hình **Configure provider**:
   - **Provider type**: Chọn **`OpenID Connect`**.
   - **Provider URL**: Điền `https://token.actions.githubusercontent.com`
   - **Audience**: Điền `sts.amazonaws.com`
   - Bấm nút **`Add provider`**.
3. Tiếp theo, ở menu bên trái của **IAM**, bạn chọn **`Roles`** → bấm nút **`Create role`**:
   - **Trusted entity type**: Chọn **`Web identity`**.
   - **Identity provider**: Chọn `token.actions.githubusercontent.com`.
   - **Audience**: Chọn `sts.amazonaws.com`.
   - **GitHub organization**: Điền **`<github-username-cua-ban>`** *(chính là tên tài khoản GitHub cá nhân đang chứa bản Fork của bạn, tuyệt đối không điền `kazetani-SE`)*.
   - **GitHub repository**: Điền `Project-F`.
   - **GitHub branch**: Điền `main` (hoặc để trống để cho phép mọi nhánh trên bản Fork của bạn) → bấm **`Next`**.
4. Tại bước **Add permissions**: Bạn gắn quyền đẩy image lên ECR, cập nhật ECS Service, đồng bộ S3 và xóa cache CloudFront (hoặc gắn policy Dev bạn đã tạo ở Bước 1) → bấm **`Next`**.
5. Đặt tên **Role name** là `ProjectF-GitHubActions-DeployRole` → bấm **`Create role`**, sau đó mở role vừa tạo và copy lại chuỗi **ARN** (có dạng `arn:aws:iam::<ACCOUNT_ID>:role/ProjectF-GitHubActions-DeployRole`).

### 6.2. Khai báo Secrets và Variables trên bản Fork GitHub của bạn

Bây giờ bạn mở trang GitHub bản Fork của bạn (`https://github.com/<github-username-cua-ban>/Project-F`) và làm theo các bước sau:

1. Trên thanh menu của repository bản Fork, bạn bấm vào tab **`Settings`** → ở cột menu bên trái, mở rộng mục **`Secrets and variables`** → chọn **`Actions`**.
2. Tại tab **`Secrets`**:
   - Bấm nút màu xanh **`New repository secret`**.
   - **Name**: Điền `AWS_ROLE_ARN`
   - **Secret**: Dán ARN của role `ProjectF-GitHubActions-DeployRole` bạn vừa copy ở mục 6.1 vào → bấm **`Add secret`**.
   *(Mẹo nhỏ: File `.github/workflows/deploy.yaml` cũng hỗ trợ sẵn chế độ Access Key dự phòng. Nếu bạn không muốn tạo OIDC Role, bạn có thể bỏ trống `AWS_ROLE_ARN` và tạo 2 secrets là `AWS_ACCESS_KEY_ID` và `AWS_SECRET_ACCESS_KEY` của IAM User Dev).*
3. Chuyển sang tab **`Variables`** (nằm ngay cạnh tab *Secrets*):
   - Bấm nút **`New repository variable`** để tạo sẵn các biến cấu hình dưới đây (sau khi tạo xong tài nguyên ở chương 5.3 và 5.4, bạn chỉ cần điền tên thực tế vào ô **Value**):
     - `S3_FRONTEND_BUCKET`: Tên bucket S3 chứa giao diện web (ví dụ: `project-f-fcode-web`).
     - `CLOUDFRONT_DISTRIBUTION_ID`: Mã Distribution ID của CloudFront (ví dụ: `E2LJYITZ24MT4R`).
     - `ECR_BACKEND_REPOSITORY`: Tên repo ECR (ví dụ: `project-f-backend`).
     - `ECS_CLUSTER`: Tên ECS Cluster (ví dụ: `project-f-cluster`).
     - `ECS_SERVICE`: Tên ECS Service (ví dụ: `project-f-backend-service`).
     - `ECS_TASK_DEFINITION_FAMILY`: Tên Task Definition (ví dụ: `project-f-backend-task`).
     - `ECS_CONTAINER_NAME`: Điền `backend`.

![Cấu hình Secrets và Variables cho GitHub Actions trên bản Fork](/images/5-Workshop/5.2-Prerequiste/07-github-actions-secrets-variables.png)
*(Hình 5.2.7: Vào `Settings → Secrets and variables → Actions` trên bản Fork GitHub của bạn để thêm secret `AWS_ROLE_ARN` và 7 biến `Variables` của dự án)*

*(Lưu ý nhỏ: Workflow CI/CD của chúng ta sẽ tải bản Task Definition đang có trên ECS về để gắn image mới, nên bạn chỉ cần đăng ký revision đầu tiên của Task Definition ở chương 5.4.3 là những lần sau GitHub Actions trên bản Fork của bạn sẽ tự động cập nhật!).*
