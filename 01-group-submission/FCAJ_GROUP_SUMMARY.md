# Project F — AWS FCAJ Group Project Summary (Bản Tổng Hợp Nộp Nhóm)

> **Tài liệu nộp trên cổng FCAJ Submission dành cho Trưởng nhóm / Đại diện nhóm**  
> **Kèm theo file sơ đồ kiến trúc:** `project-f-architecture.xml`

---

## 🇻🇳 PHẦN TIẾNG VIỆT

### 1. Thông Tin Chung Của Nhóm (Team Overview)
- **Tên đề tài**: **Project F — Hệ Thống Quản Lý Tổ Chức Sự Kiện, Ngân Sách & Kho Tri Thức Đa Mùa Cho Câu Lạc Bộ Trên Nền Tảng AWS**
- **Kiến trúc chủ đạo**: Cloud-Native Containerized Web Application + Serverless Edge CDN + Multi-Tier Generative AI
- **Link Sản phẩm Thực tế (Live Production)**: https://d1tfb39o1ucbfq.cloudfront.net
- **Kho mã nguồn (GitHub Repository)**: https://github.com/kazetani-SE/Project-F
- **Thành viên thực hiện (3 thành viên — Dual-Axis Ownership)**:
  1. **Nguyễn Xuân Tân**
  2. **Nguyễn Huy Phong**
  3. **Nguyễn Trọng Hiếu**

### 2. Tóm Tắt Bài Toán & Giải Pháp Đám Mây
Các Câu lạc bộ sinh viên thường tổ chức 10–20 sự kiện mỗi năm nhưng quản lý phân mảnh qua bảng tính rời rạc, dẫn đến thất thoát chứng từ chi tiêu, nghẽn cổ chai khi tải ấn phẩm dung lượng lớn và mất mát kinh nghiệm tổ chức khi chuyển giao nhiệm kỳ. **Project F** giải quyết triệt để bài toán này bằng kiến trúc đám mây AWS bảo mật, co giãn tự động và tối ưu chi phí:
- **Tầng Edge & Frontend**: React SPA lưu trữ riêng tư trên **Amazon S3 (`project-f-fcode-web`)** qua **OAC**, phân phối bởi **Amazon CloudFront** kèm **CloudFront Function** và lớp phòng thủ **AWS WAF (`project-f-waf`)**.
- **Tầng Compute & API**: Spring Boot (Java 21) đóng gói trên **Amazon ECR**, vận hành trên **Amazon ECS Fargate** sau **Application Load Balancer** với **Application Auto Scaling (`Min=1, Max=2` qua 2 AZ)** và chuỗi khóa Security Groups 3 lớp (`CloudFront Prefix List -> ALB -> Fargate -> RDS`).
- **Tầng Dữ liệu & Lưu trữ Tệp**: **Amazon RDS for PostgreSQL 18** đặt trong Private Subnet (KMS Encrypted), kết hợp luồng tải tệp trực tiếp từ Client người dùng lên **Amazon S3 (`project-f-fcode`)** bằng **Pre-signed URL**  và chính sách lưu trữ lạnh **S3 Lifecycle**.
- **Tầng Xác thực, Thông báo & AI**: **Amazon Cognito** (JWT), **Amazon SES** (Production), và **Amazon Bedrock (`ap-southeast-2` Sydney)** định tuyến thông minh giữa Claude 3 Haiku và Claude 3.5 Sonnet v2 kèm cơ chế tự động chuyển đổi dự phòng sang **Google Gemini API**.
- **Tầng Vận hành & CI/CD**: Triển khai tự động không khóa tĩnh qua **GitHub Actions + AWS IAM OIDC**, quản lý bí mật bằng **SSM Parameter Store**, giám sát/cảnh báo qua **CloudWatch + SNS** và kiểm toán bằng **AWS CloudTrail**.

### 3. Tổng Kết Chi Phí Vận Hành (Cost Summary)
- **AWS Pricing Calculator Link**: https://calculator.aws/#/estimate?id=b6a208ca352a8b02801e4ce27856c27ab144462f (**\$77.74 / tháng** On-Demand cơ sở; **\$932.88 / 12 tháng**).
- **Trong thời gian AWS Free Tier / Credits**: **~\$0.00 – \$25.80 / tháng** (được kiểm soát tự động qua **AWS Budgets**).
- **On-Demand thực tế đầy đủ**: **~\$77.74 / tháng** cơ sở (+ ~\$1.75 Pay-per-use Bedrock/SES/ECR), tiết kiệm >\$36/tháng nhờ loại bỏ NAT Gateway bằng kiến trúc Zero-Trust Public Subnet + S3 Gateway Endpoint và dùng SSM Standard thay cho Secrets Manager.

---

## 🇬🇧 ENGLISH VERSION

### 1. Team & Project Overview
- **Project Title**: **Project F — An AWS Platform for Multi-Season Club Event Management, Budgeting, and Knowledge Sharing**
- **Architecture Pattern**: Cloud-Native Containerized Web Application + Serverless Edge CDN + Multi-Tier Generative AI
- **Live Production URL**: https://d1tfb39o1ucbfq.cloudfront.net
- **Source Repository**: https://github.com/kazetani-SE/Project-F
- **Team Members (3 Members with Dual-Axis Ownership)**:
  1. **Nguyễn Xuân Tân**
  2. **Nguyễn Huy Phong**
  3. **Nguyễn Trọng Hiếu**

### 2. Problem Statement & AWS Cloud Solution
Student clubs typically organize 10–20 events per year. They often rely on separate spreadsheets, which can lead to lost expense receipts, bottlenecks when uploading large media files, and the loss of practical knowledge during leadership handovers. **Project F** addresses these problems with a secure AWS architecture that scales automatically and controls costs.
- **Edge & Frontend**: A React SPA is hosted in the private **Amazon S3 bucket (`project-f-fcode-web`)**. **Amazon CloudFront** serves the app using **Origin Access Control (OAC)**, a **CloudFront Function**, and **AWS WAF (`project-f-waf`)**.
- **Compute & API**: Spring Boot (Java 21) container images are stored in **Amazon ECR** and run on **Amazon ECS Fargate** behind an **Application Load Balancer**. **Application Auto Scaling** runs 1–2 tasks across two Availability Zones. Three tiers of security groups restrict traffic along the path `CloudFront Prefix List -> ALB -> Fargate -> RDS`.
- **Data & File Storage**: **Amazon RDS for PostgreSQL 18** runs in a private subnet with KMS encryption. Clients upload files directly to **Amazon S3 (`project-f-fcode`)** using presigned URLs. **S3 Lifecycle** transitions files to lower-cost storage.
- **Authentication, Notifications & AI**: **Amazon Cognito** provides JWT authentication, and **Amazon SES** sends production email. **Amazon Bedrock (`ap-southeast-2`, Sydney)** routes requests between Claude 3 Haiku and Claude 3.5 Sonnet v2, with automatic fallback to the **Google Gemini API**.
- **Operations & CI/CD**: **GitHub Actions + AWS IAM OIDC** automate deployments without static AWS keys. **SSM Parameter Store** manages secrets, **CloudWatch + SNS** handle monitoring and alerts, and **AWS CloudTrail** provides auditing.

### 3. Operating Cost Summary
- **Baseline On-Demand Estimate**: **\$77.74 per month** or **\$932.88 over 12 months**. [AWS Pricing Calculator](https://calculator.aws/#/estimate?id=b6a208ca352a8b02801e4ce27856c27ab144462f)
- **With AWS Free Tier or Credits**: **Approximately \$0.00–\$25.80 per month**, with automated monitoring through **AWS Budgets**.
- **Full On-Demand Cost**: **Approximately \$77.74 per month** at baseline, plus about \$1.75 in usage-based Bedrock, SES, and ECR charges. The architecture saves over \$36 per month by using tightly restricted public subnets and an S3 gateway endpoint in place of a NAT Gateway, and Standard SSM parameters in place of Secrets Manager.
