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

### IAM permissions

Gắn IAM permission policy sau (ví dụ đặt tên là `ProjectF-Workshop-Dev-Policy`) vào tài khoản AWS user của bạn để triển khai và dọn dẹp tài nguyên trong workshop này:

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

[Tra cứu thêm tại AWS Service Authorization Reference](https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html)

---

## Bước 2: Thiết lập cảnh báo ngân sách (AWS Budgets)

Tiếp theo, chúng ta sẽ tạo một ngân sách cảnh báo để kiểm soát chi phí trong suốt quá trình thực hành:

1. Trên thanh tìm kiếm ở góc trên cùng của **AWS Management Console**, bạn gõ **`budgets`** và bấm chọn **`Budgets`** (hoặc dịch vụ **Billing and Cost Management**).

![Tìm kiếm Budgets trên thanh tìm kiếm AWS Console](/images/5-Workshop/5.2-Prerequiste/01-budget-search.jpg)

2. Tại trang **Budgets**, bạn bấm nút **`Create budget`** ở góc trên bên phải.

![Bấm nút Create budget](/images/5-Workshop/5.2-Prerequiste/02-budget-create-btn.png)

3. Tại mục **Budget setup**:
   - Chọn ô **`Use a template (simplified)`**.
   - Dưới mục **Templates**, chọn **`Monthly cost budget`**.

![Chọn mẫu Monthly cost budget](/images/5-Workshop/5.2-Prerequiste/03-budget-setup.jpg)

4. Tại mục **Monthly cost budget - Template**, bạn điền lần lượt các ô:
   - **Budget name**: Điền `ProjectF-Monthly-Cap`
   - **Enter your budgeted amount ($)**: Điền `77.00` (hoặc hạn mức ngân sách tháng bạn mong muốn, khớp với ngưỡng dự toán On-Demand `~$74.09/tháng`).
   - **Email recipients**: Điền địa chỉ email của bạn (ví dụ: `event.fcode.sys@gmail.com`) để nhận cảnh báo tự động khi chi phí thực tế chạm mốc 85%, 100% hoặc dự báo vượt 100%.

![Điền thông tin chi tiết cho ngân sách ProjectF-Monthly-Cap](/images/5-Workshop/5.2-Prerequiste/04-budget-details.png)

5. Kéo xuống cuối trang và bấm nút **`Create budget`** ở góc dưới bên phải để hoàn tất. Sau khi tạo xong, hệ thống hiển thị thông báo xanh **`Your budget ProjectF-Monthly-Cap has been created successfully`** với trạng thái **`Healthy / OK`**.

![Khởi tạo ngân sách cảnh báo ProjectF-Monthly-Cap thành công](/images/5-Workshop/5.2-Prerequiste/05-budget-created.png)

---

## Bước 3: Chuẩn bị công cụ kết nối Database và Fork kho mã nguồn

Vì chúng ta sử dụng luồng **GitHub Actions CI/CD ngay trên bản Fork GitHub của bạn**, toàn bộ quá trình biên dịch `Java 21`, `Node.js 24`, đóng gói `Docker image`, đẩy lên `Amazon ECR`, cập nhật `ECS Fargate` và đồng bộ `S3 + CloudFront` đều được máy chủ đám mây của GitHub tự động thực hiện 100%. Nhờ vậy, bạn **không bắt buộc** phải cài đặt Docker, Java, Node.js hay AWS CLI lên máy tính cá nhân!

### 3.1. Công cụ duy nhất bạn cần trên máy cá nhân

Để thực hiện trọn vẹn bài lab, trên máy tính của bạn chỉ cần chuẩn bị:

| Công cụ | Bắt buộc? | Mục đích sử dụng trong Workshop | Link tải chính thức |
|---|---|---|---|
| **PostgreSQL Client (`DBeaver` hoặc `pgAdmin 4`)** | **Bắt buộc** | Kết nối tới Amazon RDS PostgreSQL (ở chương `5.3.2`) để chạy file SQL khởi tạo schema và dữ liệu mẫu (seed) trong thư mục `./database/*`. | [dbeaver.io/download](https://dbeaver.io/download/) / [pgadmin.org](https://www.pgadmin.org/download/) |
| **Git, Docker, Java 21, Node.js** | *Tùy chọn (Không bắt buộc)* | Chỉ cần cài nếu bạn muốn chạy thử hoặc chỉnh sửa mã nguồn dưới máy `localhost` của mình. | [git-scm.com](https://git-scm.com/downloads) · [adoptium.net](https://adoptium.net/temurin/releases/?version=21) · [nodejs.org](https://nodejs.org/en/download) |

### 3.2. Fork kho mã nguồn Project F về tài khoản GitHub của bạn

Vì bạn không nằm trong danh sách cộng tác viên (Contributors) của repository gốc `kazetani-SE/Project-F`, bạn sẽ không thể chỉnh sửa mục **Settings → Secrets and variables** hay cấu hình **GitHub OIDC** trỏ về repo gốc. Bạn chỉ cần thao tác trực tiếp trên trình duyệt theo các bước sau:

1. Mở trình duyệt, truy cập kho mã nguồn gốc [https://github.com/kazetani-SE/Project-F](https://github.com/kazetani-SE/Project-F) và bấm vào nút **`Fork`** ở góc trên bên phải màn hình.

![Bấm nút Fork trên trang kho mã nguồn Project F gốc](/images/5-Workshop/5.2-Prerequiste/06-github-fork-btn.jpg)

2. Tại màn hình **Create a new fork**, bạn giữ nguyên tên repository là `Project-F` và bấm nút màu xanh **`Create fork`** ở góc dưới bên phải.

![Bấm Create fork để tạo bản sao về tài khoản GitHub cá nhân](/images/5-Workshop/5.2-Prerequiste/07-github-create-fork.png)

3. Sau khi GitHub tạo xong bản Fork tại địa chỉ `https://github.com/<github-username-cua-ban>/Project-F`, bạn bấm vào tab **`Actions`** trên thanh menu.

![Chọn tab Actions trên bản Fork vừa tạo](/images/5-Workshop/5.2-Prerequiste/08-github-fork-actions-tab.jpg)

4. Bấm vào nút màu xanh **`I understand my workflows, go ahead and enable them`** để bật tính năng GitHub Actions trên bản Fork của bạn.

![Bấm nút bật GitHub Actions workflows trên bản Fork](/images/5-Workshop/5.2-Prerequiste/09-github-enable-workflows.png)

5. Khi màn hình hiển thị **`Actions Enabled`** cùng workflow **`Deploy to AWS (S3/CloudFront & ECS Fargate)`** ở cột bên trái là bản Fork của bạn đã sẵn sàng cho luồng CI/CD tự động.

![Giao diện workflow Deploy to AWS đã được kích hoạt trên bản Fork](/images/5-Workshop/5.2-Prerequiste/10-github-actions-enabled.png)

[Kho mã nguồn Project F gốc](https://github.com/kazetani-SE/Project-F)

### 3.3. Quy ước gắn thẻ (Tag) và dữ liệu thử nghiệm

1. **Quy ước gắn thẻ (Tag)**: Khi tạo các tài nguyên trên AWS Console ở những chương sau, bạn hãy điền tag:
   - **Key**: `Project`
   - **Value**: `ProjectF-Workshop`
   *(Nhờ tag này, lúc kết thúc bài lab chúng ta có thể lọc và xóa sạch tài nguyên chỉ trong vài phút).*
2. **Dữ liệu thử nghiệm**: Chuẩn bị sẵn 1 file PDF nhỏ (dưới 5MB) và 2 địa chỉ email cá nhân để lát nữa chúng ta thử tính năng tải hóa đơn lên S3 và gửi mail cấp tài khoản qua SES.

---

## Bước 4: Điểm qua Checklist sẵn sàng trước khi dựng hạ tầng

Bạn hãy lướt qua bảng này một lượt để chắc chắn chúng ta không bị vướng giữa chừng:

| Nơi kiểm tra | Việc bạn cần làm | Khi nào là đạt? |
|---|---|---|
| **IAM → Roles** | Kiểm tra hoặc chuẩn bị 3 role: **Deploy Role** (cho GitHub OIDC trên bản Fork của bạn), **ECS Execution Role** (kéo image, đọc SSM, ghi log) và **ECS Task Role** (gọi S3, Cognito, SES, Bedrock). | Bạn đã lưu lại ARN của các role để điền vào file cấu hình ở bước sau. |
| **Service Quotas** | Xem hạn mức Fargate vCPU, ALB và VPC tại Singapore. | Tài khoản còn đủ hạn mức để tạo 1 ALB và chạy 2 Fargate tasks song song lúc cập nhật phiên bản. |
| **Billing → Budgets** | Kiểm tra lại Budget `ProjectF-Monthly-Cap` vừa tạo ở Bước 2. | Budget hiển thị trạng thái **OK** kèm địa chỉ email nhận thông báo. |
| **VPC & RDS** | Chuẩn bị sẵn công cụ kết nối PostgreSQL (`psql` / DBeaver) và 2 file SQL khởi tạo + seed trong thư mục `./database/*` (chương 5.3.2). | Bạn có thể kết nối từ máy cá nhân để nạp schema và dữ liệu mẫu ngay sau khi RDS khởi tạo xong. |
| **Amazon SES** | Vào **Amazon SES → Verified identities** tại Singapore, bấm **`Create identity`** để xác minh địa chỉ email gửi đi và 1–2 email nhận (nếu còn ở chế độ Sandbox). | Trạng thái email hiển thị **Verified** màu xanh lá để sẵn sàng nhận mail mật khẩu. |
| **Amazon Bedrock** *(Sydney)* | Chuyển sang Region Sydney (`ap-southeast-2`), mở **Model catalog** kiểm tra Inference Profile của Claude Haiku. | Bạn copy được Inference Profile ID (nếu tài khoản chưa mở kịp AI, bạn vẫn thực hành trọn vẹn được toàn bộ phần web và nghiệp vụ). |

---

## Bước 5: Liên kết GitHub OIDC với bản Fork và cấu hình Secrets & Variables

Nhờ đã **Fork** repo về tài khoản cá nhân ở Bước 3.2, bạn có toàn quyền liên kết tài khoản AWS của bạn với bản Fork `<github-username-cua-ban>/Project-F` thông qua chuẩn **GitHub OIDC** (không cần lưu khóa tĩnh lâu dài):

### 5.1. Tạo GitHub OIDC Provider và IAM Deploy Role trên AWS Console

1. Trên thanh tìm kiếm **AWS Management Console**, bạn gõ **`IAM`** và bấm mở dịch vụ **IAM**.

![Tìm kiếm và mở dịch vụ IAM trên AWS Console](/images/5-Workshop/5.2-Prerequiste/11-iam-search.jpg)

2. Ở menu bên trái (dưới nhóm *Access Management*), bạn chọn **`Identity providers`** → bấm nút **`Add provider`** ở góc trên bên phải.

![Chọn Identity providers và bấm nút Add provider](/images/5-Workshop/5.2-Prerequiste/12-iam-identity-providers-add.png)

3. Tại màn hình **Add Identity provider**, trong mục **Provider details**:
   - **Provider type**: Chọn **`OpenID Connect`**.
   - **Provider URL**: Điền `https://token.actions.githubusercontent.com`
   - **Audience**: Điền `sts.amazonaws.com`

![Điền thông tin OpenID Connect Provider URL và Audience cho GitHub Actions](/images/5-Workshop/5.2-Prerequiste/13-iam-oidc-provider-details.png)

4. Kéo xuống mục **Trusted identity propagation - *optional***:
   - **Không tích** ô `Configure trusted identity propagation` *(mục này chỉ dành cho các hệ thống SSO doanh nghiệp như Okta, Microsoft Entra ID...)*.
   - Bấm nút **`Add provider`** ở góc dưới bên phải.

![Bỏ tích Configure trusted identity propagation và bấm nút Add provider](/images/5-Workshop/5.2-Prerequiste/14-iam-oidc-add-provider-btn.png)

5. Sau khi tạo thành công, màn hình hiển thị thông báo xanh **`token.actions.githubusercontent.com added`**.

![Khởi tạo Identity Provider token.actions.githubusercontent.com thành công](/images/5-Workshop/5.2-Prerequiste/15-iam-oidc-provider-added.png)

6. Tiếp theo, ở menu bên trái của **IAM**, bạn chọn **`Roles`** → bấm nút **`Create role`** ở góc trên bên phải (hoặc bấm nút **`Assign role`** ngay trên thanh thông báo xanh).

![Chọn Roles ở menu bên trái và bấm nút Create role](/images/5-Workshop/5.2-Prerequiste/16-iam-roles-create-btn.jpg)

7. Tại màn hình **Select trusted entity**:
   - **Trusted entity type**: Chọn **`Web identity`**.
   - Dưới mục **Web identity**:
     - **Identity provider**: Chọn `token.actions.githubusercontent.com`.
     - **Audience**: Chọn `sts.amazonaws.com`.

![Chọn Trusted entity type là Web identity với provider token.actions.githubusercontent.com](/images/5-Workshop/5.2-Prerequiste/17-iam-role-web-identity.jpg)

8. Kéo xuống bên dưới trong cùng khung **Web identity**, bạn điền thông tin kho mã nguồn bản Fork của bạn:
   - **GitHub organization**: Điền **`<github-username-cua-ban>`** *(chính là tên tài khoản GitHub cá nhân đang chứa bản Fork của bạn, tuyệt đối không điền `kazetani-SE`)*.
   - **GitHub repository - *optional***: Điền `Project-F`.
   - **GitHub branch - *optional***: Điền `main` (hoặc để trống để cho phép mọi nhánh trên bản Fork của bạn) → bấm nút **`Next`**.

![Điền GitHub organization là username của bạn, repository là Project-F, branch là main và bấm Next](/images/5-Workshop/5.2-Prerequiste/18-iam-role-github-repo-details.png)

9. Tại màn hình **Add permissions**:
   - Trong ô tìm kiếm **Permissions policies**, bạn gõ `ProjectF-Workshop-Dev-Policy`.
   - Tích chọn vào ô vuông bên cạnh **`ProjectF-Workshop-Dev-Policy`** → bấm nút **`Next`** ở góc dưới bên phải.

![Tìm và tích chọn policy ProjectF-Workshop-Dev-Policy rồi bấm Next](/images/5-Workshop/5.2-Prerequiste/19-iam-role-add-permissions.png)

10. Tại màn hình **Name, review, and create**:
    - **Role name**: Điền `ProjectF-GitHubActions-DeployRole`
    - Kéo xuống cuối trang và bấm nút **`Create role`**.

![Đặt tên Role là ProjectF-GitHubActions-DeployRole và bấm Create role](/images/5-Workshop/5.2-Prerequiste/20-iam-role-name-review.png)

11. Sau khi hệ thống báo **`Role ProjectF-GitHubActions-DeployRole created`**, bạn bấm vào nút **`View role`** (hoặc bấm vào tên `ProjectF-GitHubActions-DeployRole` trong danh sách) và copy lại chuỗi **ARN** của Role (có dạng `arn:aws:iam::<ACCOUNT_ID>:role/ProjectF-GitHubActions-DeployRole`).

![Tạo thành công Role ProjectF-GitHubActions-DeployRole và bấm vào để copy ARN](/images/5-Workshop/5.2-Prerequiste/21-iam-role-created.png)

12. **Cập nhật Trust Policy theo `Immutable subject claim` của bản Fork GitHub** *(Bắt buộc với các bản Fork mới trên GitHub)*:
    - Trên trang GitHub **bản Fork của bạn**, vào **`Settings` → `Actions` → `OIDC`** và bấm nút copy ở ô **`Default subject claim prefix`** (có dạng `repo:<username>@<owner_id>/Project-F@<repo_id>`).

![Copy Default subject claim prefix trong Settings -> Actions -> OIDC trên bản Fork GitHub](/images/5-Workshop/5.2-Prerequiste/21a-github-oidc-subject-claim.png)

    - Quay lại trang chi tiết Role **`ProjectF-GitHubActions-DeployRole`** trên AWS IAM → chọn tab **`Trust relationships`** → bấm **`Edit trust policy`**.
    - Sửa mục `Condition` sang **`StringLike`** và dán chuỗi vừa copy kèm `:*` ở cuối (nhớ giữ nguyên `Federated` ARN và `aud: sts.amazonaws.com`), rồi bấm **`Update policy`**:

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

![Mở tab Trust relationships của ProjectF-GitHubActions-DeployRole và bấm Edit trust policy](/images/5-Workshop/5.2-Prerequiste/21b-iam-role-trust-relationships.png)

![Cập nhật Condition sang StringLike với Default subject claim prefix và bấm Update policy](/images/5-Workshop/5.2-Prerequiste/21c-iam-role-edit-trust-policy.png)

### 5.2. Khai báo Secrets và Variables trên bản Fork GitHub của bạn

Bây giờ bạn mở trang GitHub bản Fork của bạn (`https://github.com/<github-username-cua-ban>/Project-F`) và làm theo các bước sau:

1. Trên thanh menu của repository bản Fork, bạn bấm vào tab **`Settings`**.

![Chọn tab Settings trên trang GitHub bản Fork](/images/5-Workshop/5.2-Prerequiste/22-github-settings-tab.png)

2. Ở cột menu bên trái, bạn mở rộng mục **`Secrets and variables`** → chọn **`Actions`**, sau đó tại tab **`Secrets`** bấm nút màu xanh **`New repository secret`**.

![Chọn Secrets and variables -> Actions và bấm New repository secret](/images/5-Workshop/5.2-Prerequiste/23-github-secrets-and-variables-actions.png)

3. Tại màn hình **New secret**:
   - **Name**: Điền `AWS_ROLE_ARN`
   - **Secret**: Dán ARN của role `ProjectF-GitHubActions-DeployRole` (`arn:aws:iam::<ACCOUNT_ID>:role/ProjectF-GitHubActions-DeployRole`) bạn vừa copy ở mục 5.1 vào → bấm **`Add secret`**.

![Điền Name là AWS_ROLE_ARN, dán ARN của Deploy Role và bấm Add secret](/images/5-Workshop/5.2-Prerequiste/24-github-new-secret-aws-role-arn.png)

4. Sau khi thêm xong, `AWS_ROLE_ARN` sẽ hiển thị trong danh sách **Repository secrets**.

![Xác nhận secret AWS_ROLE_ARN đã được lưu trong Repository secrets](/images/5-Workshop/5.2-Prerequiste/25-github-secret-aws-role-arn-added.png)

*(Lưu ý nhỏ: Workflow CI/CD của chúng ta sẽ tải bản Task Definition đang có trên ECS về để gắn image mới, nên bạn chỉ cần đăng ký revision đầu tiên của Task Definition ở chương 5.4.3 là những lần sau GitHub Actions trên bản Fork của bạn sẽ tự động cập nhật!).*
