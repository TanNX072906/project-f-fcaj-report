---
title: "Dọn dẹp tài nguyên"
weight: 6
chapter: false
pre: "<b>5.6. </b>"
---

Sau khi bạn đã hoàn tất thực hành và thu thập đầy đủ ảnh chụp/video minh chứng ở chương `5.5`, hãy thực hiện quy trình **dọn dẹp triệt để 100% tài nguyên (Clean-up)** theo đúng **8 bước thứ tự phụ thuộc ngược** dưới đây trên **AWS Management Console**.

> **Tại sao phải xóa đúng thứ tự từ Bước 1 đến Bước 8?**
> Trên AWS, các tài nguyên mạng và bảo mật có ràng buộc phụ thuộc chặt chẽ (ví dụ: không thể xóa WAF khi còn gắn vào CloudFront; không thể xóa Target Group khi còn gắn với ALB; không thể xóa Security Group hay VPC khi ECS Fargate, ALB, RDS và VPC Endpoint vẫn đang giữ Card mạng ENI). Làm đúng thứ tự dưới đây giúp bạn xóa sạch một lần mà không gặp bất kỳ lỗi chặn nào!

---

## Bước 1: Gỡ và xóa CloudFront Distribution, CloudFront Function, OAC và AWS WAF (Lớp biên)

1. **Gỡ WAF và vô hiệu hóa CloudFront Distribution**:
   - Mở dịch vụ **`CloudFront` → `Distributions`** → bấm vào Distribution của bạn.
   - Tại tab **`General`**, ở mục **Settings**, bấm **`Edit`** → kéo xuống mục **Web Application Firewall (WAF)** và chọn **`Do not enable security protections`** → bấm **`Save changes`**.
   - Quay lại danh sách **`Distributions`**, tích chọn Distribution của bạn → bấm nút **`Disable`** ở góc trên → xác nhận **`Disable`**.
   - Chờ khoảng 2–3 phút cho đến khi cột **Status** hiển thị **`Disabled`** và có thời gian cập nhật ở cột *Last modified*, bạn tích chọn lại Distribution đó và bấm nút **`Delete`**.
2. **Xóa CloudFront Origin Access Control (OAC) và CloudFront Function**:
   - Ở menu bên trái của **CloudFront**, chọn **`Origin access`** (dưới mục *Security*) → tích chọn OAC của bucket `project-f-fcode-web-<ten-ban>` → bấm **`Delete`**.
   - Ở menu bên trái của **CloudFront**, chọn **`Functions`** → chọn **`project-f-spa-rewrite`** → bấm **`Delete`**.
3. **Xóa AWS WAF Web ACL (`project-f-waf`)**:
   - Mở dịch vụ **`WAF & Shield` → `Web ACLs`** → chuyển ô Region của bảng sang **`Global (CloudFront)`**.
   - Tích chọn **`project-f-waf`** → bấm nút **`Delete`** → gõ `delete` để xác nhận. *(Bước này rất quan trọng vì AWS WAF tính phí cố định theo tháng nếu để quên!).*

<!-- Screenshot: Vô hiệu hóa và xóa CloudFront Distribution cùng AWS WAF Web ACL (/images/5-Workshop/5.6-Cleanup/01-cleanup-cloudfront-and-waf.png) -->
*(Hình 5.6.1: Gỡ WAF, bấm `Disable` rồi `Delete` CloudFront Distribution, sau đó xóa `project-f-waf` ở scope `Global (CloudFront)`)*

---

## Bước 2: Xóa ECS Fargate Service, ECS Cluster, Task Definitions và Amazon ECR (Lớp Container)

1. **Xóa ECS Service và Cluster**:
   - Mở dịch vụ **`ECS`** (Region **`ap-southeast-1`**) → chọn **`Clusters`** → bấm vào **`project-f-cluster`**.
   - Tại tab **`Services`**, tích chọn **`project-f-backend-service`** → bấm nút **`Delete`** → tích chọn ô **`Force delete service`** và gõ `delete` → bấm **`Delete`** *(khi xóa Service, AWS sẽ tự động gỡ luôn chính sách Application Auto Scaling đi kèm)*.
   - Chờ khoảng 1 phút cho các task dừng hẳn (`0 Running tasks`), bạn bấm nút **`Delete cluster`** ở góc trên bên phải của trang `project-f-cluster` → gõ `delete project-f-cluster` để xóa Cluster.
2. **Hủy kích hoạt (Deregister) ECS Task Definitions**:
   - Ở menu bên trái của **ECS**, chọn **`Task definitions`** → bấm vào **`project-f-backend-task`**.
   - Tích chọn tất cả các revision → bấm **`Actions` → `Deregister`** → sau khi chuyển sang trạng thái *Inactive*, chọn lại và bấm **`Actions` → `Delete`**.
3. **Xóa kho chứa image Amazon ECR (`project-f-backend`)**:
   - Mở dịch vụ **`ECR` → `Private registry` → `Repositories`**.
   - Tích chọn **`project-f-backend`** → bấm nút **`Delete`** → gõ `delete` để xóa cả repository lẫn toàn bộ Docker images bên trong.

<!-- Screenshot: Xóa ECS Service, ECS Cluster và ECR Repository project-f-backend (/images/5-Workshop/5.6-Cleanup/02-cleanup-ecs-and-ecr.png) -->
*(Hình 5.6.2: Tích `Force delete service` để xóa `project-f-backend-service`, xóa `project-f-cluster` và xóa repository `project-f-backend` trên ECR)*

---

## Bước 3: Xóa Application Load Balancer (`project-f-alb`) và Target Group (`project-f-backend-ecs`)

1. Mở dịch vụ **`EC2`** (Region **`ap-southeast-1`**) → ở menu bên trái kéo xuống mục **Load Balancing → `Load Balancers`**.
2. Tích chọn **`project-f-alb`** → bấm **`Actions` → `Delete load balancer`** → gõ `confirm` → bấm **`Delete`**.
3. Tiếp theo, ở menu bên trái chọn **`Target Groups`**:
   - Tích chọn **`project-f-backend-ecs`** → bấm **`Actions` → `Delete`** → bấm **`Yes, delete`**.

<!-- Screenshot: Xóa Application Load Balancer và Target Group trên EC2 Console (/images/5-Workshop/5.6-Cleanup/03-cleanup-alb-and-target-group.png) -->
*(Hình 5.6.3: Xóa `project-f-alb` trước, sau đó xóa Target Group `project-f-backend-ecs`)*

---

## Bước 4: Xóa Amazon RDS PostgreSQL Instance, DB Subnet Group và Snapshots (Lớp Cơ sở dữ liệu)

1. Mở dịch vụ **`Aurora and RDS` → `Databases`** (Region **`ap-southeast-1`**).
2. *(Nếu lúc tạo bạn có bật Deletion protection)*: Tích chọn **`project-f-database-1`** → bấm **`Modify`** → kéo xuống cuối trang bỏ tích **`Enable deletion protection`** → bấm **`Continue`** → chọn **`Apply immediately`** → bấm **`Modify DB instance`**.
3. Chọn lại **`project-f-database-1`** → bấm **`Actions` → `Delete`**:
   - **Bỏ tích** ô `Create final snapshot` *(để không phát sinh phí lưu trữ snapshot sau khi kết thúc bài lab)*.
   - **Bỏ tích** ô `Retain automated backups`.
   - Tích chọn ô xác nhận `I acknowledge that upon instance deletion, automated backups, including system snapshots and point-in-time recovery, will no longer be available.`
   - Gõ `delete me` vào ô xác nhận → bấm **`Delete`**.
4. Chờ khoảng 5 phút cho đến khi `project-f-database-1` biến mất khỏi danh sách **Databases**:
   - Ở menu bên trái của **RDS**, chọn **`Subnet groups`** → tích chọn **`projectf-rds-subnet-group`** → bấm **`Delete`**.
   - Kiểm tra thêm mục **`Snapshots`** ở menu bên trái: Nếu có bất kỳ manual snapshot nào đã tạo trong lúc thử nghiệm, hãy tích chọn và bấm **`Actions` → `Delete snapshot`**.

<!-- Screenshot: Xóa Amazon RDS PostgreSQL Instance bỏ chọn Final Snapshot và Automated Backups (/images/5-Workshop/5.6-Cleanup/04-cleanup-rds-database.png) -->
*(Hình 5.6.4: Xóa `project-f-database-1` với tùy chọn bỏ tạo Final Snapshot và xóa luôn `projectf-rds-subnet-group`)*

---

## Bước 5: Dừng AWS CloudTrail và làm rỗng (Empty) + xóa toàn bộ S3 Buckets (Lớp Lưu trữ)

1. **Xóa CloudTrail Trail (nếu bạn đã tạo ở mục `5.5`)**:
   - Mở dịch vụ **`CloudTrail` → `Trails`** → bấm vào **`project-f-audit-trail`** → bấm nút **`Delete`** ở góc trên bên phải *(bắt buộc phải xóa Trail trước thì CloudTrail mới ngừng ghi file mới vào bucket S3)*.
2. **Làm rỗng (`Empty`) và xóa (`Delete`) các S3 Buckets của bài lab**:
   - Mở dịch vụ **`Amazon S3` → `General purpose buckets`**.
   - Với từng bucket của bài lab (`project-f-fcode-web-<ten-ban>`, `project-f-fcode-<ten-ban>`, và `project-f-cloudtrail-<ten-ban>` nếu có):
     1. Tích chọn tròn vào dòng bucket đó → bấm nút **`Empty`**.
     2. Gõ `permanently delete` vào ô xác nhận → bấm **`Empty`** để xóa sạch toàn bộ file và các phiên bản bên trong.
     3. Bấm **`Exit`** quay lại danh sách bucket → giữ tích chọn bucket vừa làm rỗng → bấm nút **`Delete`** → gõ đúng tên bucket để xóa hẳn bucket.

<!-- Screenshot: Làm rỗng (Empty) và xóa hoàn toàn các S3 Buckets của bài lab (/images/5-Workshop/5.6-Cleanup/05-cleanup-empty-and-delete-s3-buckets.png) -->
*(Hình 5.6.5: Bấm `Empty` để xóa sạch toàn bộ objects trước, sau đó bấm `Delete` để xóa các S3 Buckets của dự án)*

---

## Bước 6: Xóa Cognito User Pool, SES Identities và SSM Parameters (Lớp Định danh & Cấu hình)

1. **Xóa Amazon Cognito User Pool**:
   - Mở dịch vụ **`Cognito` → `User pools`** (Region **`ap-southeast-1`**) → bấm vào **`project-f-user-pool`**.
   - *(Nếu đang bật Deletion protection)*: Tại tab **`Overview`**, bấm **`Deactivate deletion protection`**.
   - Bấm nút **`Delete user pool`** ở góc trên bên phải → gõ tên User Pool để xóa.
2. **Xóa Amazon SES Verified Identities**:
   - Mở dịch vụ **`Amazon SES` → `Verified identities`** → tích chọn các địa chỉ email bạn đã thêm cho bài lab → bấm **`Delete`**.
3. **Xóa các tham số trên SSM Parameter Store**:
   - Mở dịch vụ **`Systems Manager` → `Parameter Store`**.
   - Tích chọn `/project-f/prod/DB_PASSWORD` và `/project-f/prod/GEMINI_API_KEY` → bấm nút **`Delete`** → xác nhận **`Delete parameters`**.

<!-- Screenshot: Xóa Cognito User Pool, SES Identities và các tham số trên SSM Parameter Store (/images/5-Workshop/5.6-Cleanup/06-cleanup-cognito-ses-ssm.png) -->
*(Hình 5.6.6: Dọn dẹp Cognito User Pool, SES Verified Identities và các tham số trong SSM Parameter Store)*

---

## Bước 7: Xóa CloudWatch Alarms, Log Groups, SNS Topic và IAM Roles / Policies

1. **Xóa CloudWatch Alarms & Log Groups**:
   - Mở dịch vụ **`CloudWatch`** (Region **`ap-southeast-1`**):
     - Chọn **`Alarms` → `All alarms`** → tích chọn `project-f-alb-5xx-errors` (và các alarm của lab) → bấm **`Actions` → `Delete`**.
     - Chọn **`Logs` → `Log groups`** → tích chọn `/ecs/project-f-backend` → bấm **`Actions` → `Delete log group(s)`**.
2. **Xóa Amazon SNS Topic và Subscriptions**:
   - Mở dịch vụ **`SNS`** → chọn **`Topics`** → tích chọn `project-f-ops-alerts` → bấm **`Delete`**.
   - Chọn **`Subscriptions`** ở menu bên trái → nếu còn subscription nào của lab, tích chọn và bấm **`Delete`**.
3. **Xóa IAM Roles, Custom Policies và OIDC Provider của bài lab**:
   - Mở dịch vụ **`IAM`**:
     - Chọn **`Roles`** → tìm và xóa `project-f-ecs-task-role`, `ProjectF-GitHubActions-DeployRole` (và inline policy `ProjectF-SSM-ReadSecrets` trong `ecsTaskExecutionRole`).
     - Chọn **`Policies`** → lọc theo `Customer managed` → gỡ và xóa `ProjectF-Workshop-Dev-Policy`.
     - Chọn **`Identity providers`** → nếu bạn không dùng GitHub OIDC cho dự án nào khác trên tài khoản này, tích chọn `token.actions.githubusercontent.com` và bấm **`Delete`**.

<!-- Screenshot: Xóa CloudWatch Alarms, Log Group, SNS Topic và các IAM Roles của bài lab (/images/5-Workshop/5.6-Cleanup/07-cleanup-cloudwatch-sns-iam.png) -->
*(Hình 5.6.7: Xóa CloudWatch Alarm, Log Group `/ecs/project-f-backend`, SNS Topic `project-f-ops-alerts` và các IAM Roles đã tạo)*

---

## Bước 8: Xóa S3 Gateway Endpoint, Security Groups, VPC và kiểm tra cuối cùng

Sau khi ALB, ECS và RDS đã được xóa hoàn toàn ở Bước 2, 3, 4 (không còn giữ card mạng ENI nào trong VPC), bạn xóa gọn toàn bộ lớp mạng chỉ trong 2 bước:

1. **Xóa S3 Gateway VPC Endpoint và 3 Security Groups**:
   - Mở dịch vụ **`VPC`** (Region **`ap-southeast-1`**):
     - Ở menu bên trái, chọn **`Endpoints`** → tích chọn S3 Gateway Endpoint của `projectf-vpc` → bấm **`Actions` → `Delete VPC endpoints`**.
     - Ở menu bên trái, chọn **`Security groups`** → xóa theo thứ tự: **`rds-sg`** → **`projectf-ecs-sg`** → **`alb-sg`** *(xóa từ tầng trong ra tầng ngoài vì `rds-sg` tham chiếu tới `projectf-ecs-sg`, và `projectf-ecs-sg` tham chiếu tới `alb-sg`)* → bấm **`Actions` → `Delete security groups`**.
2. **Xóa toàn bộ `projectf-vpc` (kèm Subnets, Route Tables và Internet Gateway)**:
   - Ở menu bên trái của **VPC**, chọn **`Your VPCs`** → tích chọn **`projectf-vpc`** → bấm **`Actions` → `Delete VPC`**.
   - Giao diện AWS Console sẽ liệt kê tự động 4 Subnets, các Route Tables và Internet Gateway thuộc `projectf-vpc` sẽ được xóa cùng lúc → bạn gõ `delete` vào ô xác nhận và bấm **`Delete`**.
3. **Kiểm tra đối soát cuối cùng (Zero-Cost Verification)**:
   - Vào **`EC2` → `Elastic IPs`** để chắc chắn danh sách trống (**0 Elastic IPs**).
   - Mở dịch vụ **`Resource Groups & Tag Editor` → `Tag Editor`**: Chọn `Regions = All regions`, `Resource types = All supported resource types` → bấm **`Search resources`** để kiểm tra toàn tài khoản không còn tài nguyên nào có tag `Project = ProjectF-Workshop` bị bỏ sót.
   - *(Mẹo an toàn)*: Bạn hãy **giữ lại AWS Budget (`ProjectF-Monthly-Cap`)** đã tạo ở chương `5.2` thêm vài ngày cho đến khi bảng chi phí tháng chốt về `$0.00`, hoặc có thể xóa Budget này trong **`Billing and Cost Management` → `Budgets`**.

<!-- Screenshot: Xóa S3 Gateway Endpoint, 3 Security Groups và xóa trọn gói projectf-vpc (/images/5-Workshop/5.6-Cleanup/08-cleanup-vpc-and-tag-editor-verify.png) -->
*(Hình 5.6.8: Xóa S3 Gateway Endpoint, xóa `rds-sg → projectf-ecs-sg → alb-sg` và xóa trọn gói `projectf-vpc` trên VPC Console)*
