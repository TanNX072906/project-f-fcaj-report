---
title: "Triển khai Project F"
weight: 4
chapter: false
pre: "<b>5.4. </b>"
---

Sau khi lớp mạng VPC và cơ sở dữ liệu RDS PostgreSQL đã sẵn sàng ở chương `5.3`, chúng ta sẽ triển khai các dịch vụ ứng dụng của **Project F** theo đúng thứ tự phụ thuộc từ trong ra ngoài để bạn không bao giờ bị thiếu tham số giữa chừng:

1. **[5.4.1. Khởi tạo Amazon S3 cho giao diện Web và tệp đính kèm]({{< relref "/5-Workshop/5.4-Deploy-Project-F/5.4.1-Storage/_index.md" >}})**:
   - Tạo 2 bucket riêng tư (`project-f-fcode-web` cho giao diện React SPA và `project-f-fcode` cho hóa đơn, tài liệu, ấn phẩm sự kiện).
   - Thiết lập cấu hình **CORS** cho phép trình duyệt upload trực tiếp qua **Pre-signed URL** và quy tắc **S3 Lifecycle** tối ưu chi phí lưu trữ theo mùa sự kiện.
2. **[5.4.2. Thiết lập Cognito, SES, Bedrock, SSM Parameter Store và IAM Roles]({{< relref "/5-Workshop/5.4-Deploy-Project-F/5.4.2-Auth-and-Integrations/_index.md" >}})**:
   - Tạo **Cognito User Pool** & **App Client** cho luồng đăng nhập qua Backend.
   - Xác minh địa chỉ email gửi thông báo trên **Amazon SES** và kiểm tra **Amazon Bedrock** (tại Sydney `ap-southeast-2`).
   - Lưu mật khẩu `DB_PASSWORD` và `GEMINI_API_KEY` vào **SSM Parameter Store** (`SecureString`).
   - Khởi tạo 2 IAM Roles cho container: **`ecsTaskExecutionRole`** và **`project-f-ecs-task-role`**.
3. **[5.4.3. Khởi tạo ECR, CloudWatch Logs, ALB và ECS Fargate Service]({{< relref "/5-Workshop/5.4-Deploy-Project-F/5.4.3-ECS-and-ALB/_index.md" >}})**:
   - Tạo kho chứa Docker image **Amazon ECR** (`project-f-backend`) và **CloudWatch Log Group** (`/ecs/project-f-backend`).
   - Tạo **Application Load Balancer (`project-f-alb`)** và **Target Group (`project-f-backend-ecs`)**.
   - Đăng ký **ECS Task Definition** (kết nối toàn bộ thông tin RDS, S3, Cognito, SES, Bedrock, SSM đã tạo ở các bước trước) và khởi chạy **ECS Fargate Service** kèm **Auto Scaling (1–2 tasks)**.
4. **[5.4.4. Cấu hình CloudFront (OAC + Function), AWS WAF và kích hoạt GitHub Actions CI/CD]({{< relref "/5-Workshop/5.4-Deploy-Project-F/5.4.4-CloudFront-and-CICD/_index.md" >}})**:
   - Tạo **AWS WAF Web ACL** bảo vệ lớp biên.
   - Tạo **CloudFront Distribution** định tuyến chung một tên miền HTTPS cho cả S3 Frontend (`Default (*)` qua OAC + CloudFront Function `project-f-spa-rewrite`) và ALB Backend (`/api/*`).
   - Kích hoạt workflow **GitHub Actions** trên bản Fork của bạn để tự động build & deploy toàn bộ Frontend và Backend lên AWS.
