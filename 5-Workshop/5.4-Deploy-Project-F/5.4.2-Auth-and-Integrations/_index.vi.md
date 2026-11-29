---
title: "Cognito, SES, Bedrock, SSM và IAM Roles"
weight: 2
chapter: false
pre: "<b>5.4.2. </b>"
---

Trước khi khởi chạy container Backend trên ECS Fargate ở mục `5.4.3`, chúng ta cần chuẩn bị đầy đủ các dịch vụ phụ trợ mà Backend sẽ gọi tới: **Amazon Cognito** (đăng nhập & quản lý tài khoản), **Amazon SES** (gửi email mật khẩu), **Amazon Bedrock** (tổng hợp báo cáo AI), **SSM Parameter Store** (lưu mật khẩu Database & API key) và **2 IAM Roles** cho ECS Task.

---

## Bước 1: Tạo Amazon Cognito User Pool và App Client

**Project F** sử dụng mô hình xác thực qua Backend (`AdminInitiateAuth` và `AdminCreateUser`), nên chúng ta sẽ cấu hình User Pool cho phép đăng nhập bằng Email và bật luồng xác thực mật khẩu cho App Client:

1. Trên thanh tìm kiếm **AWS Management Console** (Region **`Asia Pacific (Singapore) ap-southeast-1`**), bạn gõ **`Cognito`** và mở dịch vụ **Amazon Cognito**.
![Tìm cognito](../../../images/5-Workshop/5.4-deploy/4.2.1.1-search.png)
2. Tại trang **User pools**, bấm nút màu cam **`Create user pool`**:
   - **Application type**: Chọn **`Single-page application (SPA)`** (hoặc **`Traditional web application`** without client secret).
   - **Name your application**: Điền `project-f-web-client`.
   - **Options for sign-in identifiers**: Tích chọn **`Email`**.
   - **Required attributes for sign-up**: Chọn **`email`**.
   - Bấm nút **`Create user directory`** (hoặc đi qua các bước wizard với thiết lập **No MFA**, **Self-registration: Disabled / Only allow administrators to create users**, và đặt tên User Pool là `project-f-user-pool`).
   ![Tạo cognito](../../../images/5-Workshop/5.4-deploy/4.2.1.2-create.png)
   ![Tạo cognito](../../../images/5-Workshop/5.4-deploy/4.2.2.1-cognito.png)
   ![Tạo cognito](../../../images/5-Workshop/5.4-deploy/4.2.2.2-cognito.png)
    ![Tạo cognito](../../../images/5-Workshop/5.4-deploy/4.2.2.3-cognito.png)
3. Sau khi User Pool được tạo xong:
   - Tại trang **Overview** của User Pool, bạn copy lại **`User pool ID`** (ví dụ: `ap-southeast-1_xxxxxxxxx`).
   - Ở menu bên trái, bạn chọn **`App clients`** → bấm vào **`project-f-web-client`**:
     - Copy lại **`Client ID`** (ví dụ: `4ro67foj128drth6bnl3tjb8o3`).
     - Kiểm tra mục **Client secret**: Đảm bảo App Client **không bật Client Secret** (nếu giao diện tạo nhanh tự sinh Client Secret, bạn bấm **`Create app client`** tạo một Public client không tích *Generate a client secret*).
     - Tại tab **App client information**, bấm **`Edit`**: Trong mục **Authentication flows**, tích chọn đủ 3 dòng:
       - **`ALLOW_USER_PASSWORD_AUTH`** (`Choice-based sign-in` / password auth)
       - **`ALLOW_ADMIN_USER_PASSWORD_AUTH`** (`Sign in with server-side administrative credentials`)
       - **`ALLOW_REFRESH_TOKEN_AUTH`**
     - Bấm **`Save changes`**.

![Tạo pull](../../../images/5-Workshop/5.4-deploy/4.2.3.1-cognito.png)
![Tạo pull](../../../images/5-Workshop/5.4-deploy/4.2.3.2-cognito.png)
![Tạo pull](../../../images/5-Workshop/5.4-deploy/4.2.3.3-cognito.png)
![Tạo pull](../../../images/5-Workshop/5.4-deploy/4.2.3.4-cognito.png)

4. **Tạo tài khoản Admin đầu tiên trên Cognito (khớp với `AD000001` trong `seed.sql`)**:
   - Ở menu bên trái của User Pool, bạn chọn **`Users`** → bấm nút **`Create user`**.
   - **Invitation message**: Chọn **`Don't send an invitation`**.
   - **Email address**: Nhập **chính xác địa chỉ email** mà bạn vừa cập nhật cho tài khoản `AD000001` ở mục `5.3.2`, và tích chọn **`Mark email address as verified`**.
   - **Temporary password**: Chọn **`Set a password`** và điền **`Admin@12345`** → bấm **`Create user`**.
   *(Khi đăng nhập lần đầu trên giao diện Web bằng email này và mật khẩu `Admin@12345`, hệ thống sẽ tự động liên kết `auth_user_id` với vai trò `PRESIDENT` trong `club_members`).*

![Chọn Users và bấm Create user trong Amazon Cognito](../../../images/5-Workshop/5.4-deploy/4.2.3.5-cognito-users.png)
![Điền thông tin tạo tài khoản Admin trên Amazon Cognito](../../../images/5-Workshop/5.4-deploy/4.2.3.6-cognito-create-user.png)
![Tài khoản Admin đã được tạo thành công trên Amazon Cognito](../../../images/5-Workshop/5.4-deploy/4.2.3.7-cognito-user-created.png)
*(Hình 5.4.4b: Tạo tài khoản Admin đầu tiên trên `Amazon Cognito → Users → Create user` với `Email verified: Yes` và trạng thái `Enabled`)*

---

## Bước 2: Xác minh địa chỉ Email gửi thông báo trên Amazon SES

Khi Chủ nhiệm CLB bấm nút **"Cấp tài khoản & gửi email"** trên giao diện Web, Backend sẽ dùng **AWS SDK for Java (`SesV2Client`)** để gửi mật khẩu tạm thời tới hộp thư của thành viên. Vì tài khoản AWS mặc định ở chế độ **SES Sandbox**, bạn hãy xác minh địa chỉ email gửi đi và địa chỉ email nhận thử nghiệm:

1. Trên thanh tìm kiếm **AWS Console** (Region **`ap-southeast-1`**), bạn gõ **`SES`** và mở **Amazon Simple Email Service**.
2. Ở menu bên trái, bạn chọn **`Identities`** (dưới nhóm *Configuration*) → bấm nút **`Create identity`**.
3. Tại mục **Identity details**:
   - Chọn **`Email address`**.
   - **Email address**: Nhập địa chỉ email thứ nhất của bạn (dùng làm email gửi đi `AWS_SES_FROM_EMAIL`, ví dụ: `your-sender-email@gmail.com`).
   - Bấm **`Create identity`**.
4. Mở hộp thư Gmail vừa nhập, bấm vào đường link xác nhận từ Amazon Web Services để trạng thái trên Console chuyển sang màu xanh **`Verified`**.
5. *(Nếu tài khoản SES của bạn đang ở chế độ Sandbox)*: Bạn bấm **`Create identity`** thêm một lần nữa để xác minh địa chỉ email thứ hai (dùng làm email của thành viên nhận mật khẩu khi demo).

![Xác minh địa chỉ Email gửi và nhận trên Amazon SES Verified identities](../../../images/5-Workshop/5.4-deploy/4.2.4.1-ses.png)
![Xác minh địa chỉ Email gửi và nhận trên Amazon SES Verified identities](../../../images/5-Workshop/5.4-deploy/4.2.4.2-ses.png)
![Xác minh địa chỉ Email gửi và nhận trên Amazon SES Verified identities](../../../images/5-Workshop/5.4-deploy/4.2.4.3-ses.png)
![Xác minh địa chỉ Email gửi và nhận trên Amazon SES Verified identities](../../../images/5-Workshop/5.4-deploy/4.2.4.4-ses.png)
![Xác minh địa chỉ Email gửi và nhận trên Amazon SES Verified identities](../../../images/5-Workshop/5.4-deploy/4.2.4.5-ses.png)
*(Hình 5.4.5: Xác minh địa chỉ email trên `Amazon SES → Verified identities` cho đến khi hiển thị trạng thái `Verified`)*

> **Lưu ý về Production Access:** Để gửi email tới mọi địa chỉ mà không bị giới hạn bởi chế độ Sandbox, bạn cần xác minh tên miền gửi thư và điền **Website URL** thật khi gửi yêu cầu cho AWS. Bước này sẽ được thực hiện ở **mục `5.4.4` (Bước 5)** ngay sau khi bạn cấu hình xong CloudFront và đã có link host truy cập được.

---

## Bước 3: Kiểm tra mô hình AI trên Amazon Bedrock (Region Sydney `ap-southeast-2`)

**Project F** gọi mô hình Claude trên **Amazon Bedrock** tại Region **Sydney (`ap-southeast-2`)** thông qua Cross-Region Inference Profile (`apac.anthropic.claude-3-haiku-20240307-v1:0`) và tự động chuyển dự phòng (Fallback) sang **Gemini API** hoặc **Heuristic Engine** nếu tài khoản chưa mở quyền Bedrock:

1. Ở góc trên bên phải AWS Console, bạn chuyển Region sang **`Asia Pacific (Sydney) ap-southeast-2`**.
2. Gõ **`Bedrock`** trên thanh tìm kiếm và mở **Amazon Bedrock**.
3. Ở menu bên trái, mở mục **`Cross-region inference` → `Inference profiles`** để kiểm tra mã Inference Profile ID:
   - **Tầng nhanh (`FAST`)**: `apac.anthropic.claude-3-haiku-20240307-v1:0`
   - **Tầng sâu (`DEEP`)**: `apac.anthropic.claude-3-5-sonnet-20241022-v2:0`
4. Sau khi kiểm tra xong, bạn **chuyển Region ở góc trên bên phải quay trở lại `Asia Pacific (Singapore) ap-southeast-1`** để làm các bước tiếp theo.

![Kiểm tra APAC Inference Profile của Claude trên Amazon Bedrock tại Region Sydney](../../../images/5-Workshop/5.4-deploy/4.2.5.1-bedrock.png)
![Kiểm tra APAC Inference Profile của Claude trên Amazon Bedrock tại Region Sydney](../../../images/5-Workshop/5.4-deploy/4.2.5.2-bedrock.png)
![Kiểm tra APAC Inference Profile của Claude trên Amazon Bedrock tại Region Sydney](../../../images/5-Workshop/5.4-deploy/4.2.5.3-bedrock.png)
*(Hình 5.4.6: Kiểm tra Inference Profile `apac.anthropic.claude-3-haiku-20240307-v1:0` tại Region Sydney `ap-southeast-2`)*

---

## Bước 4: Lưu thông tin bí mật vào AWS Systems Manager (SSM) Parameter Store

Để không bao giờ phải viết lộ mật khẩu Database vào file cấu hình ECS, chúng ta sẽ cất mật khẩu ở dạng mã hóa `SecureString` trên **SSM Parameter Store** (tầng Standard hoàn toàn miễn phí):

1. Đảm bảo bạn đang ở Region **`Asia Pacific (Singapore) ap-southeast-1`**. Gõ **`Parameter Store`** trên thanh tìm kiếm AWS Console và mở dịch vụ **Systems Manager → Parameter Store**.
2. Bấm nút màu cam **`Create parameter`**:
   - **Name**: Điền `/project-f/prod/DB_PASSWORD`
   - **Tier**: Chọn **`Standard`** (Miễn phí).
   - **Type**: Chọn **`SecureString`**.
   - **KMS key source**: Giữ mặc định **`My current account`** (`alias/aws/ssm`).
   - **Value**: Nhập chính xác mật khẩu Master Password của RDS PostgreSQL mà bạn đã đặt ở mục `5.3.2`.
   - Bấm **`Create parameter`**.
3. *(Tùy chọn)* Nếu bạn có Gemini API Key dự phòng cho AI, bạn bấm **`Create parameter`** thêm một lần nữa:
   - **Name**: `/project-f/prod/GEMINI_API_KEY`
   - **Type**: **`SecureString`**
   - **Value**: Điền Gemini API Key của bạn (hoặc điền chuỗi `placeholder-key` nếu chỉ dùng Bedrock/Heuristic) → bấm **`Create parameter`**.

![Tạo tham số SecureString trên SSM Parameter Store](../../../images/5-Workshop/5.4-deploy/4.2.6.1-param.png)
![Tạo tham số SecureString trên SSM Parameter Store](../../../images/5-Workshop/5.4-deploy/4.2.6.2-param.png)
![Tạo tham số SecureString trên SSM Parameter Store](../../../images/5-Workshop/5.4-deploy/4.2.6.3-param.png)
![Tạo tham số SecureString trên SSM Parameter Store](../../../images/5-Workshop/5.4-deploy/4.2.6.4-param.png)
*(Hình 5.4.7: Tạo tham số `/project-f/prod/DB_PASSWORD` và `/project-f/prod/GEMINI_API_KEY` với kiểu `SecureString` trên SSM Parameter Store)*

---

## Bước 5: Tạo 2 IAM Roles cho ECS Fargate (`Execution Role` và `Task Role`)

Container chạy trên ECS Fargate cần 2 IAM Roles tách biệt rõ nhiệm vụ:
- **`ecsTaskExecutionRole`**: Dành cho **hạ tầng ECS agent** kéo image từ ECR, ghi log ra CloudWatch và giải mã tham số `SecureString` từ SSM Parameter Store lúc khởi động container.
- **`project-f-ecs-task-role`**: Dành cho **code Spring Boot** bên trong container gọi sang S3 (ký Pre-signed URL), Cognito (tạo user/đăng nhập), SES (gửi email) và Bedrock (gọi AI).

### 5.1. Tạo hoặc cập nhật `ecsTaskExecutionRole`

1. Mở dịch vụ **`IAM`** → chọn **`Roles`** ở menu bên trái → bấm **`Create role`**:
   - **Trusted entity type**: Chọn **`AWS service`**.
   - **Service or use case**: Chọn **`Elastic Container Service`** → tích chọn **`Elastic Container Service Task`** → bấm **`Next`**.
2. Tại bước **Add permissions**:
   - Tìm và tích chọn **`AmazonECSTaskExecutionRolePolicy`** → bấm **`Next`**.
3. Đặt **Role name** là `ecsTaskExecutionRole` → bấm **`Create role`**. *(Nếu tài khoản của bạn đã có sẵn role tên là `ecsTaskExecutionRole`, bạn chỉ cần bấm vào role đó để làm bước 4 ngay dưới đây)*.
4. Mở role **`ecsTaskExecutionRole`**, tại tab **`Permissions`**, bấm **`Add permissions` → `Create inline policy`**:
   - Chuyển sang tab **`JSON`** và dán đoạn policy cho phép đọc tham số SSM `/project-f/prod/*` dưới đây (nhớ thay `<ACCOUNT_ID>` bằng Account ID 12 số của bạn):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadProjectFSsmParameters",
      "Effect": "Allow",
      "Action": [
        "ssm:GetParameters",
        "ssm:GetParameter",
        "kms:Decrypt"
      ],
      "Resource": [
        "arn:aws:ssm:ap-southeast-1:<ACCOUNT_ID>:parameter/project-f/prod/*",
        "arn:aws:kms:ap-southeast-1:<ACCOUNT_ID>:key/*"
      ]
    }
  ]
}
```
   - Bấm **`Next`** → đặt tên **Policy name** là `ProjectF-SSM-ReadSecrets` → bấm **`Create policy`**.

### 5.2. Tạo `project-f-ecs-task-role` cho ứng dụng Spring Boot

1. Quay lại **IAM → Roles** → bấm **`Create role`**:
   - **Trusted entity type**: Chọn **`AWS service`**.
   - **Service or use case**: Chọn **`Elastic Container Service`** → chọn **`Elastic Container Service Task`** → bấm **`Next`**.
2. Tại bước **Add permissions**, bạn bấm **`Next`** để bỏ qua managed policy, đặt **Role name** là `project-f-ecs-task-role` và bấm **`Create role`**.
3. Mở role **`project-f-ecs-task-role`** vừa tạo → bấm **`Add permissions` → `Create inline policy`** → chuyển sang tab **`JSON`** và dán policy dưới đây (thay `<ACCOUNT_ID>` và tên bucket `<TEN_BUCKET_S3_MEDIA_CUA_BAN>` cho khớp với mục `5.4.1`):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowS3PresignedAndObjectAccess",
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject",
        "s3:DeleteObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::<TEN_BUCKET_S3_MEDIA_CUA_BAN>",
        "arn:aws:s3:::<TEN_BUCKET_S3_MEDIA_CUA_BAN>/*"
      ]
    },
    {
      "Sid": "AllowCognitoAuthAndProvisioning",
      "Effect": "Allow",
      "Action": [
        "cognito-idp:AdminInitiateAuth",
        "cognito-idp:InitiateAuth",
        "cognito-idp:AdminCreateUser",
        "cognito-idp:AdminGetUser",
        "cognito-idp:AdminSetUserPassword",
        "cognito-idp:AdminUpdateUserAttributes",
        "cognito-idp:ListUsers",
        "cognito-idp:ForgotPassword",
        "cognito-idp:ConfirmForgotPassword"
      ],
      "Resource": "arn:aws:cognito-idp:ap-southeast-1:<ACCOUNT_ID>:userpool/*"
    },
    {
      "Sid": "AllowSesSendEmail",
      "Effect": "Allow",
      "Action": [
        "ses:SendEmail",
        "ses:SendRawEmail"
      ],
      "Resource": "*"
    },
    {
      "Sid": "AllowBedrockCrossRegionInference",
      "Effect": "Allow",
      "Action": [
        "bedrock:InvokeModel",
        "bedrock:InvokeModelWithResponseStream"
      ],
      "Resource": [
        "arn:aws:bedrock:*::foundation-model/*",
        "arn:aws:bedrock:*:<ACCOUNT_ID>:inference-profile/*"
      ]
    }
  ]
}
```
4. Bấm **`Next`** → đặt **Policy name** là `ProjectF-Backend-Runtime-Policy` → bấm **`Create policy`**.

![Tạo project-f-ecs-task-role cấp quyền S3, Cognito, SES và Bedrock cho Backend](../../../images/5-Workshop/5.4-deploy/4.2.7.1-iam.png)
![Tạo project-f-ecs-task-role cấp quyền S3, Cognito, SES và Bedrock cho Backend](../../../images/5-Workshop/5.4-deploy/4.2.7.2-iam.png)
![Tạo project-f-ecs-task-role cấp quyền S3, Cognito, SES và Bedrock cho Backend](../../../images/5-Workshop/5.4-deploy/4.2.7.3-iam.png)
![Tạo project-f-ecs-task-role cấp quyền S3, Cognito, SES và Bedrock cho Backend](../../../images/5-Workshop/5.4-deploy/4.2.7.4-iam.png)
![Tạo project-f-ecs-task-role cấp quyền S3, Cognito, SES và Bedrock cho Backend](../../../images/5-Workshop/5.4-deploy/4.2.7.5-iam.png)
![Tạo project-f-ecs-task-role cấp quyền S3, Cognito, SES và Bedrock cho Backend](../../../images/5-Workshop/5.4-deploy/4.2.7.6-iam.png)
![Tạo project-f-ecs-task-role cấp quyền S3, Cognito, SES và Bedrock cho Backend](../../../images/5-Workshop/5.4-deploy/4.2.7.7-iam.png)
![Tạo project-f-ecs-task-role cấp quyền S3, Cognito, SES và Bedrock cho Backend](../../../images/5-Workshop/5.4-deploy/4.2.7.8-iam.png)
*(Hình 5.4.8: Gắn inline policy `ProjectF-Backend-Runtime-Policy` vào `project-f-ecs-task-role`)*
