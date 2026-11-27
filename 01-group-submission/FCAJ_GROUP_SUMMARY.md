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
  1. **Thành viên 1 (Leader — Core Platform & AWS Networking/Compute/CI-CD)**: Quản lý Nhân sự & Sự kiện đa mùa; thiết kế VPC, Security Groups, ALB, ECS Fargate Auto Scaling, ECR, Cognito & GitHub Actions IAM OIDC.
  2. **Thành viên 2 (Finance Analytics & AWS Database/Observability)**: Quản lý Dự toán, Duyệt chi, Benchmark giá & SQL Views; vận hành RDS PostgreSQL 18, SSM Parameter Store, CloudWatch Logs/Alarms, SNS & CloudTrail.
  3. **Thành viên 3 (Media/Knowledge AI & AWS Edge/Storage/GenAI)**: Quản lý Tài liệu phân nhánh phiên bản, Ấn phẩm & Kho tri thức Post-Mortem/FAQ/Feedback; triển khai S3 Pre-signed URLs, S3 Lifecycle, CloudFront + OAC + Function, AWS WAF & Amazon Bedrock (Sydney).

### 2. Tóm Tắt Bài Toán & Giải Pháp Đám Mây
Các Câu lạc bộ sinh viên thường tổ chức 10–20 sự kiện mỗi năm nhưng quản lý phân mảnh qua bảng tính rời rạc, dẫn đến thất thoát chứng từ chi tiêu, nghẽn cổ chai khi tải ấn phẩm dung lượng lớn và mất mát kinh nghiệm tổ chức khi chuyển giao nhiệm kỳ. **Project F** giải quyết triệt để bài toán này bằng kiến trúc đám mây AWS bảo mật, co giãn tự động và tối ưu chi phí:
- **Tầng Edge & Frontend**: React 19 SPA lưu trữ riêng tư trên **Amazon S3 (`project-f-fcode-web`)** qua **OAC**, phân phối bởi **Amazon CloudFront** kèm **CloudFront Function** và lớp phòng thủ **AWS WAF (`project-f-waf`)**.
- **Tầng Compute & API**: Spring Boot 3.3.4 (Java 21) đóng gói trên **Amazon ECR**, vận hành trên **Amazon ECS Fargate** sau **Application Load Balancer** với **Application Auto Scaling (`Min=1, Max=2` qua 2 AZ)** và chuỗi khóa Security Groups 3 lớp (`CloudFront Prefix List -> ALB -> Fargate -> RDS`).
- **Tầng Dữ liệu & Lưu trữ Tệp**: **Amazon RDS for PostgreSQL 18** đặt trong Private Subnet (KMS Encrypted) kết hợp luồng tải tệp trực tiếp lên **Amazon S3 (`project-f-fcode`)** bằng **Pre-signed URL** qua **S3 Gateway VPC Endpoint** và chính sách lưu trữ lạnh **S3 Lifecycle**.
- **Tầng Xác thực, Thông báo & AI**: **Amazon Cognito** (JWT RBAC), **Amazon SES v2** (Production), và **Amazon Bedrock (`ap-southeast-2` Sydney)** định tuyến thông minh giữa Claude 3 Haiku và Claude 3.5 Sonnet v2 kèm cơ chế tự động chuyển đổi dự phòng sang **Google Gemini API**.
- **Tầng Vận hành & CI/CD**: Triển khai tự động không khóa tĩnh qua **GitHub Actions + AWS IAM OIDC**, quản lý bí mật bằng **SSM Parameter Store**, giám sát/cảnh báo qua **CloudWatch + SNS** và kiểm toán bằng **AWS CloudTrail**.

### 3. Tổng Kết Chi Phí Vận Hành (Cost Summary)
- **AWS Pricing Calculator Link**: https://calculator.aws/#/estimate?id=5f31132131ca3ccb257bf37bbab7d31781dd96cf (**\$64.26 / tháng** On-Demand cơ sở; **\$771.12 / 12 tháng**).
- **Trong thời gian AWS Free Tier / Credits**: **~\$0.00 – \$25.80 / tháng** (được kiểm soát tự động qua **AWS Budgets**).
- **On-Demand thực tế đầy đủ**: **~\$64.26 / tháng** cơ sở (+ ~\$1.75 Pay-per-use Bedrock/SES/ECR), tiết kiệm >\$36/tháng nhờ loại bỏ NAT Gateway bằng kiến trúc Zero-Trust Public Subnet + S3 Gateway Endpoint và dùng SSM Standard thay cho Secrets Manager.

---

## 🇬🇧 ENGLISH VERSION

### 1. Team & Project Overview
- **Project Title**: **Project F — Cloud-Native Multi-Season Club Event, Finance & AI Knowledge Management Platform on AWS**
- **Architecture Pattern**: Containerized Micro-Modular Web Application + Serverless Edge Delivery + Multi-Tier Generative AI
- **Live Production URL**: https://d1tfb39o1ucbfq.cloudfront.net
- **Source Repository**: https://github.com/kazetani-SE/Project-F
- **Team Structure (3 Full-Stack & Cloud Pillar Owners)**:
  1. **Member 1 (Team Lead — Core App & AWS Networking/Compute/CI-CD)**: Club Membership & Multi-Season Events; VPC, Security Groups, ALB, ECS Fargate Auto Scaling, ECR, Cognito, and GitHub Actions OIDC.
  2. **Member 2 (Finance Analytics & AWS Database/Observability)**: Budget Planning, Expense Approval, Price Benchmarks & Read-only SQL Views; RDS PostgreSQL 18, SSM Parameter Store, CloudWatch Alarms, SNS, and CloudTrail.
  3. **Member 3 (Media/Knowledge AI & AWS Edge/Storage/GenAI)**: Versioned Documents, Media Assets & Post-Mortem/FAQ/Feedback Knowledge Base; S3 Pre-signed URLs, S3 Lifecycle, CloudFront + OAC + Function, AWS WAF, and Amazon Bedrock (Sydney).

### 2. Problem Statement & AWS Cloud Solution
University clubs run dozens of recurring events annually using fragmented spreadsheets and chat drives, causing lost financial receipts, server bottlenecks during large media uploads, and institutional amnesia across leadership handovers. **Project F** delivers an end-to-end AWS architecture built around the **AWS Well-Architected Framework**:
- **Edge & Presentation**: React 19 SPA hosted privately in **Amazon S3** via **Origin Access Control (OAC)**, served globally through **Amazon CloudFront** with **CloudFront Functions** and protected by **AWS WAF** (rate limiting + AWS Managed Rule Groups).
- **Application Compute**: Spring Boot 3.3.4 (Java 21) container images stored in **Amazon ECR** and orchestrated on **Amazon ECS Fargate** behind an **Application Load Balancer**, scaling dynamically across 2 Availability Zones (`Min=1, Max=2`) under strict 3-tier Security Group chaining (`CloudFront Prefix List -> ALB -> Fargate -> RDS`).
- **Data & Offloaded Object Storage**: Encrypted **Amazon RDS for PostgreSQL 18** isolated in Private Subnets, paired with **Amazon S3 Pre-signed PUT/GET URLs** routed internally via an **S3 Gateway VPC Endpoint** and tiered with **S3 Lifecycle Policies** (`Standard -> Standard-IA -> Glacier`).
- **Identity, Messaging & GenAI**: **Amazon Cognito** OAuth2/JWT authentication, **Amazon SES v2** transactional email, and **Amazon Bedrock (`ap-southeast-2` Sydney)** with complexity-based routing (`Claude 3 Haiku` vs. `Claude 3.5 Sonnet v2`), PostgreSQL watermark caching, and automatic failover to **Google Gemini API**.
- **Keyless DevSecOps & Governance**: **GitHub Actions + AWS IAM OIDC** deployments with ECS Circuit Breaker rollback, **SSM Parameter Store** `SecureString` injection, **CloudWatch + SNS** operational alerts, and **AWS CloudTrail** multi-region auditing.

### 3. Cost Efficiency Summary
- **AWS Pricing Calculator Estimate**: https://calculator.aws/#/estimate?id=5f31132131ca3ccb257bf37bbab7d31781dd96cf (**\$64.26 / month** baseline On-Demand; **\$771.12 / 12 months**).
- **With AWS Free Tier / Promotional Credits**: **~\$0.00 – \$25.80 / month** (monitored via **AWS Budgets** & **Cost Explorer**).
- **Post-Free-Tier On-Demand (FinOps Baseline)**: **~\$64.26 / month** (+ ~\$1.75 usage-based Bedrock/SES/ECR), saving over \$36/month by replacing NAT Gateways with Prefix-Locked Security Groups + S3 Gateway Endpoints and using Standard SSM Parameters instead of Secrets Manager.
