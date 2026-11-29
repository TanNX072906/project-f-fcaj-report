---
title: "Dọn dẹp tài nguyên"
weight: 6
chapter: false
pre: "<b>5.6. </b>"
---

Sau khi bạn đã hoàn tất thực hành và thu thập đầy đủ ảnh chụp/video minh chứng ở chương `5.5`, hãy thực hiện quy trình **dọn dẹp triệt để 100% tài nguyên (Clean-up)** theo đúng **8 bước thứ tự phụ thuộc ngược** dưới đây trên **AWS Management Console**.

> **Tại sao phải xóa đúng thứ tự từ Bước 1 đến Bước 8?**
> Trên AWS, các tài nguyên mạng và bảo mật có ràng buộc phụ thuộc chặt chẽ (ví dụ: không thể xóa WAF khi còn gắn vào CloudFront; không thể xóa Target Group khi còn gắn với ALB; không thể xóa Security Group hay VPC khi ECS Fargate, ALB, RDS và VPC Endpoint vẫn đang giữ card mạng ENI). Làm đúng thứ tự dưới đây giúp bạn xóa sạch một lần mà không gặp bất kỳ lỗi chặn nào!

---

## Bước 1: Gỡ và xóa CloudFront Distribution, CloudFront Function, OAC và AWS WAF (Lớp biên)

### 1.1. Gỡ WAF, vô hiệu hóa (`Disable`) và xóa (`Delete`) CloudFront Distribution
1. Mở dịch vụ **`CloudFront`** → ở menu bên trái chọn **`Distributions`** → bấm vào **ID** của Distribution của bạn.

![Chọn CloudFront Distribution trong danh sách Distributions](/images/5-Workshop/5.6-Cleanup/01a-cleanup-cf-select-distribution.png)

2. Chuyển sang tab **`Security`** (nằm ngay cạnh tab *General*) → tại mục **Security - Web Application Firewall (WAF)**, bấm nút **`Enable/Disable protections`**.

![Mở tab Security và bấm Enable/Disable protections](/images/5-Workshop/5.6-Cleanup/01b-cleanup-cf-security-tab.png)

3. Chọn **`Disable AWS WAF protection`** → bấm **`Save changes`** để gỡ liên kết WAF khỏi CloudFront.

![Chọn Disable AWS WAF protection và bấm Save changes](/images/5-Workshop/5.6-Cleanup/01c-cleanup-cf-disable-waf.png)

4. Quay lại danh sách **`Distributions`**, tích chọn Distribution của bạn → bấm nút **`Disable`** ở góc trên bên phải → bấm **`Disable`** trong hộp thoại xác nhận.

![Chọn CloudFront Distribution và bấm Disable](/images/5-Workshop/5.6-Cleanup/01-cleanup-cloudfront-disable.png)

5. Chờ khoảng 2–3 phút cho đến khi cột **Status** chuyển sang **`Disabled`** và cột *Last modified* hiển thị thời gian hoàn tất → tích chọn lại Distribution đó → bấm nút **`Delete`** → bấm **`Delete`** để xác nhận.

### 1.2. Xóa CloudFront Origin Access Control (OAC) và CloudFront Function
1. Ở menu bên trái của **CloudFront**, kéo xuống nhóm **Security** → chọn **`Origin access`** → bấm vào ID của OAC thuộc bucket S3 Frontend → bấm nút **`Delete`** ở góc trên bên phải → xác nhận **`Delete`**.

![Chọn OAC trong mục Origin access](/images/5-Workshop/5.6-Cleanup/02a-cleanup-oac-list.png)

![Bấm nút Delete để xóa OAC](/images/5-Workshop/5.6-Cleanup/02b-cleanup-oac-delete.png)

2. Ở menu bên trái của **CloudFront**, chọn **`Functions`** → tích chọn **`project-f-spa-rewrite`** → bấm nút **`Delete`** → xác nhận **`Delete`**.

![Chọn CloudFront Function project-f-spa-rewrite và bấm Delete](/images/5-Workshop/5.6-Cleanup/02c-cleanup-cf-function-list.png)

![Xác nhận Delete function project-f-spa-rewrite](/images/5-Workshop/5.6-Cleanup/02d-cleanup-cf-function-confirm.png)

### 1.3. Xóa AWS WAF Protection pack / Web ACL (`project-f-waf`)
1. Mở dịch vụ **`WAF & Shield`** → ở menu bên trái chọn **`Protection packs (web ACLs)`**.
2. Tích chọn **`project-f-waf`** → bấm **`Actions` → `Delete protection pack (web ACL)`**.

![Chọn project-f-waf và bấm Actions -> Delete protection pack (web ACL)](/images/5-Workshop/5.6-Cleanup/03a-cleanup-waf-actions-delete.png)

3. Gõ `delete` vào ô xác nhận → bấm **`Delete`**. *(Bước này rất quan trọng vì AWS WAF tính phí cố định theo tháng nếu để quên!).*

![Gõ delete để xác nhận xóa project-f-waf](/images/5-Workshop/5.6-Cleanup/03b-cleanup-waf-confirm-delete.png)

---

## Bước 2: Xóa ECS Fargate Service, ECS Cluster, Task Definitions và Amazon ECR (Lớp Container)

### 2.1. Xóa ECS Fargate Service (`project-f-backend-service`) và ECS Cluster (`project-f-cluster`)
1. Đảm bảo góc trên bên phải AWS Console đang chọn Region **`Asia Pacific (Singapore) ap-southeast-1`**.
2. Mở dịch vụ **`ECS`** → ở menu bên trái chọn **`Clusters`** → bấm vào **`project-f-cluster`**.

![Chọn cluster project-f-cluster trong Amazon ECS](/images/5-Workshop/5.6-Cleanup/04a-cleanup-ecs-cluster-list.png)

3. Tại tab **`Services`**, tích chọn **`project-f-backend-service`** → bấm nút **`Delete service`**.

![Tích chọn project-f-backend-service và bấm Delete service](/images/5-Workshop/5.6-Cleanup/04b-cleanup-ecs-service-delete.png)

4. Tích chọn ô **`Force delete`** → gõ `delete` → bấm **`Delete`**. *(Khi xóa Service, AWS tự động gỡ luôn chính sách Application Auto Scaling `project-f-ecs-cpu-target-70` đi kèm).*

![Tích Force delete, gõ delete và bấm Delete service](/images/5-Workshop/5.6-Cleanup/04c-cleanup-ecs-service-force-delete.png)

5. Chờ khoảng 1 phút cho các task dừng hẳn (`0 running`) → bấm nút **`Actions` → `Delete cluster`** ở góc trên bên phải trang `project-f-cluster` → gõ `delete project-f-cluster` → bấm **`Delete`**.

![Bấm Actions -> Delete cluster trên trang project-f-cluster](/images/5-Workshop/5.6-Cleanup/04d-cleanup-ecs-cluster-actions.png)

![Gõ delete project-f-cluster để xác nhận xóa Cluster](/images/5-Workshop/5.6-Cleanup/04e-cleanup-ecs-cluster-confirm.png)

### 2.2. Hủy kích hoạt (`Deregister`) và xóa ECS Task Definitions
1. Ở menu bên trái của **ECS**, chọn **`Task definitions`** → bấm vào **`project-f-backend-task`**.

![Chọn Task definition project-f-backend-task](/images/5-Workshop/5.6-Cleanup/05a-cleanup-ecs-taskdef-list.png)

2. Tích chọn toàn bộ các revision → bấm **`Actions` → `Deregister`** → bấm **`Deregister`** trong hộp thoại xác nhận (sau khi chuyển sang *Inactive*, bạn có thể chọn lại và bấm **`Actions` → `Delete`**).

![Chọn toàn bộ revisions và bấm Actions -> Deregister](/images/5-Workshop/5.6-Cleanup/05b-cleanup-ecs-taskdef-actions.png)

![Xác nhận Deregister toàn bộ Task definition revisions](/images/5-Workshop/5.6-Cleanup/05c-cleanup-ecs-taskdef-deregister.jpg)

### 2.3. Xóa Amazon ECR Repository (`project-f-backend`)
1. Mở dịch vụ **`ECR`** → ở menu bên trái dưới nhóm *Private registry*, chọn **`Repositories`**.
2. Tích chọn **`project-f-backend`** → bấm nút **`Delete`** ở góc trên bên phải → gõ `delete` → bấm **`Delete`** (xóa repository cùng toàn bộ Docker images bên trong).

![Tích chọn repository project-f-backend trên ECR và bấm Delete](/images/5-Workshop/5.6-Cleanup/06-cleanup-ecr-delete.png)

![Gõ delete để xác nhận xóa ECR repository project-f-backend](/images/5-Workshop/5.6-Cleanup/06b-cleanup-ecr-confirm-delete.png)

---

## Bước 3: Xóa Application Load Balancer (`project-f-alb`) và Target Group (`project-f-backend-ecs`)

### 3.1. Xóa Application Load Balancer
1. Mở dịch vụ **`EC2`** (Region **`ap-southeast-1`**) → ở menu bên trái kéo xuống nhóm **Load Balancing** → chọn **`Load Balancers`**.
2. Tích chọn **`project-f-alb`** → bấm **`Actions` → `Delete load balancer`**.

![Chọn Actions -> Delete load balancer cho project-f-alb](/images/5-Workshop/5.6-Cleanup/07a-cleanup-alb-actions-delete.png)

3. Trong hộp thoại xác nhận, gõ `confirm` → bấm **`Delete`**.

![Gõ confirm để xác nhận xóa Application Load Balancer project-f-alb](/images/5-Workshop/5.6-Cleanup/07b-cleanup-alb-confirm.png)

### 3.2. Xóa Target Group
1. Ở menu bên trái của **EC2** (nhóm *Load Balancing*), chọn **`Target Groups`**.
2. Tích chọn **`project-f-backend-ecs`** → bấm **`Actions` → `Delete`**.

![Chọn Actions -> Delete cho Target Group project-f-backend-ecs](/images/5-Workshop/5.6-Cleanup/08a-cleanup-tg-actions-delete.png)

3. Trong hộp thoại xác nhận, bấm **`Delete`** (hoặc **`Yes, delete`**).

![Xác nhận xóa Target Group project-f-backend-ecs](/images/5-Workshop/5.6-Cleanup/08b-cleanup-tg-confirm.png)

---

## Bước 4: Xóa Amazon RDS PostgreSQL Instance, DB Subnet Group và Snapshots (Lớp Cơ sở dữ liệu)

### 4.1. Xóa RDS Instance (`project-f-database-1`)
1. Mở dịch vụ **`Aurora and RDS`** (Region **`ap-southeast-1`**) → ở menu bên trái chọn **`Databases`**.
2. *(Nếu bạn có bật Deletion protection)*: Tích chọn **`project-f-database-1`** → bấm **`Modify`** → kéo xuống cuối trang bỏ tích **`Enable deletion protection`** → bấm **`Continue`** → chọn **`Apply immediately`** → bấm **`Modify DB instance`**.
3. Tích chọn **`project-f-database-1`** → bấm **`Actions` → `Delete`**.

![Chọn Actions -> Delete cho RDS instance project-f-database-1](/images/5-Workshop/5.6-Cleanup/09a-cleanup-rds-actions-delete.png)

4. Trong hộp thoại **Delete project-f-database-1**:
   - **Bỏ tích** `Create final snapshot` *(tránh phát sinh phí lưu trữ snapshot sau lab)*.
   - **Bỏ tích** `Retain automated backups`.
   - Tích chọn ô xác nhận `I acknowledge that upon instance deletion...`
   - Gõ `delete me` → bấm **`Delete`**.

![Bỏ tích snapshot/backup, tích xác nhận và gõ delete me để xóa RDS instance](/images/5-Workshop/5.6-Cleanup/09b-cleanup-rds-delete-modal.png)

### 4.2. Xóa DB Subnet Group và Manual Snapshots
1. Chờ khoảng 5 phút cho đến khi `project-f-database-1` biến mất hoàn toàn khỏi danh sách **Databases**.
2. Ở menu bên trái của **RDS**, chọn **`Subnet groups`** → tích chọn **`projectf-rds-subnet-group`** → bấm **`Delete`** → xác nhận **`Delete`**.

![Chọn DB Subnet Group projectf-rds-subnet-group và bấm Delete](/images/5-Workshop/5.6-Cleanup/10a-cleanup-rds-subnet-group-delete.png)

![Xác nhận xóa DB Subnet Group projectf-rds-subnet-group](/images/5-Workshop/5.6-Cleanup/10b-cleanup-rds-subnet-group-confirm.png)

3. Ở menu bên trái chọn **`Snapshots`** → nếu có bất kỳ snapshot thủ công nào của bài lab, tích chọn và bấm **`Actions` → `Delete snapshot`**.

![Xóa các RDS Manual Snapshots còn sót lại của bài lab](/images/5-Workshop/5.6-Cleanup/10c-cleanup-rds-snapshots-delete.png)

---

## Bước 5: Dừng AWS CloudTrail và làm rỗng (`Empty`) + xóa toàn bộ S3 Buckets (Lớp Lưu trữ)

### 5.1. Xóa CloudTrail Trail (nếu đã tạo ở chương `5.5`)
1. Mở dịch vụ **`CloudTrail`** → ở menu bên trái chọn **`Trails`**.
2. Bấm vào **`project-f-audit-trail`** → bấm nút **`Delete`** ở góc trên bên phải → xác nhận **`Delete`**. *(Phải xóa Trail trước để CloudTrail ngừng ghi file log mới vào S3).*

![Xóa CloudTrail trail project-f-audit-trail](/images/5-Workshop/5.6-Cleanup/11-cleanup-cloudtrail-delete.png)

### 5.2. Làm rỗng (`Empty`) và xóa (`Delete`) từng S3 Bucket
1. Mở dịch vụ **`Amazon S3`** → chọn **`General purpose buckets`**.
2. Lặp lại thao tác sau cho từng bucket của bài lab (`project-f-fcode-web-<ten-ban>`, `project-f-fcode-<ten-ban>`, và `project-f-cloudtrail-<ten-ban>` nếu có):
   - Tích chọn tròn ở dòng bucket → bấm nút **`Empty`** (1) ở góc trên.
   - Gõ `permanently delete` → bấm **`Empty`** → chờ hoàn tất rồi bấm **`Exit`**.
   - Giữ tích chọn bucket vừa làm rỗng → bấm nút **`Delete`** (2) → gõ chính xác tên bucket → bấm **`Delete bucket`**.

![Thứ tự Empty (1) rồi Delete (2) cho từng S3 bucket của bài lab](/images/5-Workshop/5.6-Cleanup/12-cleanup-s3-empty-delete.png)

---

## Bước 6: Xóa Cognito User Pool, SES Identities và SSM Parameters (Lớp Định danh & Cấu hình)

### 6.1. Xóa Amazon Cognito User Pool
1. Mở dịch vụ **`Cognito`** (Region **`ap-southeast-1`**) → chọn **`User pools`** → tích chọn hoặc bấm vào **`project-f-user-pool`**.
2. *(Nếu đang bật Deletion protection)*: Tại tab **`Overview`**, bấm **`Deactivate deletion protection`**.
3. Bấm nút **`Delete`** (hoặc **`Delete user pool`**) → gõ tên User Pool → bấm **`Delete`**.

![Xóa Amazon Cognito User Pool project-f-user-pool](/images/5-Workshop/5.6-Cleanup/13-cleanup-cognito-delete.png)

### 6.2. Xóa Amazon SES Verified Identities
1. Mở dịch vụ **`Amazon SES`** → chọn **`Identities`** (hoặc **`Verified identities`**).
2. Tích chọn các địa chỉ email bạn đã xác minh cho bài lab → bấm **`Delete`** → xác nhận **`Delete`**.

![Xóa các địa chỉ email đã xác minh trong Amazon SES](/images/5-Workshop/5.6-Cleanup/14-cleanup-ses-delete.jpg)

### 6.3. Xóa tham số trên SSM Parameter Store
1. Mở dịch vụ **`Systems Manager`** → ở menu bên trái kéo xuống mục **`Parameter Store`**.
2. Tích chọn `/project-f/prod/DB_PASSWORD` và `/project-f/prod/GEMINI_API_KEY` → bấm **`Delete`** → xác nhận **`Delete parameters`**.

![Xóa các tham số nhạy cảm trong SSM Parameter Store](/images/5-Workshop/5.6-Cleanup/15-cleanup-ssm-delete.png)

---

## Bước 7: Xóa CloudWatch Alarms, Log Groups, SNS Topic và IAM Roles / Policies

### 7.1. Xóa CloudWatch Alarms và Log Group
1. Mở dịch vụ **`CloudWatch`** (Region **`ap-southeast-1`**):
   - Chọn **`Alarms` → `All alarms`** → tích chọn `project-f-alb-5xx-errors` (và các alarm khác của lab) → bấm **`Actions` → `Delete`**.

![Chọn Actions -> Delete để xóa CloudWatch Alarms của bài lab](/images/5-Workshop/5.6-Cleanup/16a-cleanup-cloudwatch-alarms-delete.jpg)

   - Chọn **`Logs` → `Log Management`** (hoặc **`Log groups`**) → tích chọn `/ecs/project-f-backend` → bấm **`Actions` → `Delete log group(s)`**.

![Chọn Actions -> Delete log group(s) cho /ecs/project-f-backend](/images/5-Workshop/5.6-Cleanup/16b-cleanup-cloudwatch-log-groups-delete.png)

### 7.2. Xóa Amazon SNS Topic và Subscriptions
1. Mở dịch vụ **`SNS`** → chọn **`Topics`** → tích chọn `project-f-ops-alerts` → bấm **`Delete`** → gõ `delete me` → bấm **`Delete`**.

![Chọn SNS Topic project-f-ops-alerts và bấm Delete](/images/5-Workshop/5.6-Cleanup/17-cleanup-sns-topic-delete.png)

2. Chọn **`Subscriptions`** ở menu bên trái → tích chọn các subscription còn lại của lab (nếu có) → bấm **`Delete`**.

### 7.3. Xóa IAM Roles, Policies và OIDC Provider của bài lab
1. Mở dịch vụ **`IAM`**:
   - Chọn **`Roles`**: Tìm và tích chọn **`project-f-ecs-task-role`**, **`project-f-github-actions-role`** (hoặc `ProjectF-GitHubActions-DeployRole`) và **`ecsTaskExecutionRole`** *(nếu chỉ dùng cho bài lab)* → bấm **`Delete`**.

![Tích chọn các IAM Roles của bài lab và bấm Delete](/images/5-Workshop/5.6-Cleanup/18a-cleanup-iam-roles-delete.jpg)

   - Chọn **`Policies`**: Lọc theo `Customer managed` → gỡ và xóa **`ProjectF-Workshop-Dev-Policy`** (sau khi bạn đã dọn xong hết Bước 8, hoặc dùng tài khoản Admin để xóa).
   - Chọn **`Identity providers`**: Nếu không dùng GitHub OIDC cho dự án nào khác trên tài khoản này, tích chọn **`token.actions.githubusercontent.com`** → bấm **`Delete`**.

![Chọn OIDC Identity provider token.actions.githubusercontent.com và bấm Delete](/images/5-Workshop/5.6-Cleanup/18b-cleanup-iam-oidc-delete.png)

---

## Bước 8: Xóa S3 Gateway Endpoint, Security Groups, VPC và đối soát cuối cùng

### 8.1. Xóa S3 Gateway VPC Endpoint và chuỗi 3 Security Groups
1. Mở dịch vụ **`VPC`** (Region **`ap-southeast-1`**):
   - Chọn **`Endpoints`** ở menu bên trái → tích chọn **`projectf-vpce-s3`** → bấm **`Actions` → `Delete VPC endpoints`** → gõ `delete` → bấm **`Delete`**.

![Chọn Actions -> Delete VPC endpoints cho projectf-vpce-s3](/images/5-Workshop/5.6-Cleanup/19a-cleanup-vpc-endpoint-delete.jpg)

   - Chọn **`Security groups`** ở menu bên trái → tích chọn 3 Security Groups của bài lab (**`rds-sg`**, **`projectf-ecs-sg`**, **`alb-sg`**) → bấm **`Actions` → `Delete security groups`** *(hoặc xóa lần lượt từ trong ra ngoài nếu có tham chiếu chéo)*.

![Tích chọn 3 Security Groups của bài lab và bấm Actions -> Delete security groups](/images/5-Workshop/5.6-Cleanup/19b-cleanup-vpc-sg-delete.jpg)

### 8.2. Xóa trọn gói `projectf-vpc` (kèm Subnets, Route Tables và Internet Gateway)
1. Ở menu bên trái của **VPC**, chọn **`Your VPCs`** → tích chọn **`projectf-vpc`** → bấm **`Actions` → `Delete VPC`**.

![Chọn Actions -> Delete VPC cho projectf-vpc](/images/5-Workshop/5.6-Cleanup/20-cleanup-vpc-delete.jpg)

2. Kiểm tra danh sách 4 Subnets, Route Tables và Internet Gateway (`projectf-igw`) đi kèm → gõ `delete` → bấm **`Delete`**.

### 8.3. Đối soát cuối cùng (Zero-Cost Checklist)
- Vào **`EC2` → `Elastic IPs`**: Đảm bảo danh sách trống (**0 Elastic IPs**).
- Mở **`Resource Groups & Tag Editor` → `Tag Editor`**: Chọn `Regions = All regions`, `Resource types = All supported resource types` → bấm **`Search resources`** để chắc chắn không còn tài nguyên nào có tag `Project = ProjectF-Workshop`.
- Giữ lại **AWS Budget (`ProjectF-Monthly-Cap`)** thêm vài ngày để theo dõi hóa đơn chốt về `$0.00`, sau đó có thể xóa trong **`Billing and Cost Management` → `Budgets`**.
