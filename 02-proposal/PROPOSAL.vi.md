---
title: "Bản đề xuất"
date: 2026-11-27
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Project F — Nền tảng Quản lý Sự kiện, Ngân sách & AI Đa Mùa cho Câu lạc bộ
## Giải pháp Đám mây AWS Cloud-Native kết hợp Serverless Container, CDN Bảo mật và Generative AI

### 1. Tóm tắt điều hành
**Project F** được thiết kế dành cho các Câu lạc bộ (CLB) sinh viên và tổ chức học thuật tại trường đại học (triển khai thực tế cho mô hình CLB quy mô 50 - 200 thành viên, vận hành 10 – 20 mùa sự kiện mỗi năm) nhằm số hóa toàn diện vòng đời tổ chức sự kiện qua nhiều nhiệm kỳ. Nền tảng quản lý xuyên suốt từ hồ sơ nhân sự, lập dự toán — duyệt chi minh bạch kèm chứng từ gốc, quản lý phiên bản tài liệu và ấn phẩm truyền thông, cho đến tổng hợp tri thức hậu sự kiện (Post-Mortem, FAQ, Feedback) bằng Trí tuệ Nhân tạo  (**Generative AI**). Hệ thống khai thác hệ sinh thái **AWS Cloud-Native** gồm **AWS WAF**, **Amazon CloudFront**, **Amazon S3**, **Amazon ECS Fargate**, **Amazon RDS for PostgreSQL**, **Amazon Cognito**, **Amazon SES** và **Amazon Bedrock**, mang lại khả năng co giãn linh hoạt, bảo mật Zero-Trust và tối ưu chi phí vận hành vượt trội.

### 2. Tuyên bố vấn đề
*Vấn đề hiện tại*  
Hoạt động tổ chức sự kiện tại các CLB sinh viên hiện nay phụ thuộc vào các bảng tính Excel, Google Drive cá nhân và nhóm chat rời rạc. Mỗi khi chuyển giao nhiệm kỳ Ban Chủ nhiệm mới, dữ liệu kế hoạch, kịch bản xử lý sự cố và phản hồi của người tham dự bị thất lạc. Quá trình đối soát dự trù — thực chi thiếu liên kết trực tiếp với ảnh chụp hóa đơn gốc; đồng thời hàng trăm phiếu khảo sát tự luận sau mỗi sự kiện tốn hàng giờ tổng hợp thủ công.

*Giải pháp*  
**Project F** xây dựng một nền tảng hợp nhất trên AWS: giao diện **React** lưu trữ riêng tư trên **Amazon S3** qua **Origin Access Control (OAC)** và phân phối toàn cầu bởi **Amazon CloudFront** kèm lớp tưởng lửa **AWS WAF**. Tầng xử lý nghiệp vụ **Spring Boot 3 (Java 21)** đóng gói container trên **Amazon ECR** và vận hành phi máy chủ trên **Amazon ECS Fargate** được điều phối truy cập bằng **Application Load Balancer (ALB)** với cơ chế **Application Auto Scaling qua 2 AZ**. Dữ liệu định danh và tài chính lưu trên **Amazon RDS for PostgreSQL 18** đặt trong Private Subnet, trong khi toàn bộ tệp hóa đơn/ấn phẩm lớn được trình duyệt tải thẳng lên **Amazon S3** qua **Pre-signed URL**. Hệ thống xác thực người dùng bằng **Amazon Cognito**, gửi thông báo qua **Amazon SES**, và ứng dụng **Amazon Bedrock (`ap-southeast-2` Sydney)** để tự động phân tích báo cáo khảo sát sự kiện, gợi ý FAQ, hỗ trợ phân tích sự cố và vận hành Chatbot RAG tra cứu đa mùa.

*Lợi ích và hoàn vốn đầu tư (ROI)*  
Giải pháp chuẩn hóa quy trình làm việc cho 4 Ban chuyên môn (`HR`, `PLAN`, `MEDIA`, `ACADEMIC`), rút ngắn **thời gian lập dự toán mùa mới** nhờ cơ chế kế thừa dữ liệu tự động từ mùa trước (`SQL Views`) và giảm **thời gian đọc hiểu khảo sát hậu sự kiện** nhờ AI tổng hợp báo cáo. Chi phí hạ tầng trên AWS Pricing Calculator cho toàn bộ 11 hạng mục tính phí đạt **77.74 USD/tháng** (889.08 USD/12 tháng) theo giá On-Demand tiêu chuẩn, giảm **xuống chỉ còn 37.11 USD/tháng** khi áp dụng chính sách **AWS Free Tier** (và **0.00 USD/tháng** chi phí thực trả trong giai đoạn triển khai đầu nhờ gói 200 USD AWS Promotional Credit). Không phát sinh bất kỳ chi phí mua sắm phần cứng vật lý hay bản quyền phần mềm bên thứ ba.

### 3. Kiến trúc giải pháp
Để giải quyết triệt để tình trạng dữ liệu phân tán qua các nhiệm kỳ, tắc nghẽn xử lý tệp hóa đơn/ấn phẩm dung lượng lớn và khối lượng tổng hợp khảo sát thủ công nặng nề trong ngân sách tối thiểu của một CLB sinh viên, **Project F** áp dụng kiến trúc **AWS Cloud-Native** tách biệt rõ 4 lớp chức năng: phân phối giao diện tại biên (**CloudFront + S3**), tách tải tệp nặng trực tiếp về kho lưu trữ (**S3 Pre-signed URL**), xử lý nghiệp vụ co giãn theo mùa cao điểm (**ECS Fargate Auto Scaling + Amazon RDS**), và tổng hợp thông tin tự động theo lượt gọi (**Amazon Bedrock** xuyên vùng tại Sydney). Toàn bộ hệ thống vận hành trên 2 Availability Zones (`ap-southeast-1a`, `ap-southeast-1b`) tại Region Singapore (`ap-southeast-1`) và được tự động hóa phát hành qua **GitHub Actions + AWS IAM OIDC**:

![Project F AWS Cloud Architecture](../images/2-proposal/project-f-architecture.png)

*(Bản vẽ kiến trúc gốc chuẩn AWS Icons: [project-f-architecture.xml](/attachments/project-f-architecture.xml) | Sản phẩm chạy thực tế: [https://d1tfb39o1ucbfq.cloudfront.net](https://d1tfb39o1ucbfq.cloudfront.net))*

*Dịch vụ AWS sử dụng*  
- *AWS WAF*: Bảo vệ lớp biên trước CloudFront (Rate-based rule 2,000 req/5 phút/IP + 4 bộ AWS Managed Rule Groups chống SQLi, XSS, Botnet).  
- *Amazon CloudFront & CloudFront Functions*: Phân phối thống nhất cả giao diện SPA (`/*`) và REST API (`/api/*`) dưới một tên miền HTTPS duy nhất; sử dụng hàm biên `project-f-spa-rewrite` cho điều hướng React Router mà không dùng Custom Error Page đè lên mã lỗi JSON `403`/`404` của API.  
- *Amazon S3*: Gồm 2 bucket khóa kín Public Access — `project-f-fcode-web` (chứa bản build SPA truy cập qua CloudFront OAC) và `project-f-fcode` (lưu trữ hóa đơn, tài liệu, ấn phẩm qua Pre-signed URL kèm S3 Lifecycle chuyển sang Standard-IA / Glacier).  
- *Amazon VPC & S3 Gateway Endpoint*: Mạng ảo `projectf-vpc` (`10.0.0.0/16`) chia tách 2 Public Subnets và 1 Private Subnets cùng `projectf-vpce-s3` định tuyến lưu lượng S3 nội bộ miễn phí, loại bỏ chi phí NAT Gateway.  
- *Application Load Balancer (ALB)*: Cân bằng tải lớp 7 (`project-f-alb`) điều phối tới Target Group `project-f-backend-ecs` (`HTTP:8080`, Health Check `/api/swagger-ui/index.html`), khóa Security Group chỉ nhận kết nối từ Prefix List của CloudFront (`pl-31a34658`).  
- *Amazon ECS trên AWS Fargate & Application Auto Scaling*: Vận hành container Spring Boot / Java 21 (`0.25 vCPU`, `1 GB RAM`), khóa Security Group chỉ nhận cổng `8080` từ ALB, tự động mở rộng từ 1 lên 2 tasks qua 2 AZ khi CPU > 70% hoặc RAM > 80%.  
- *Amazon ECR*: Lưu trữ Docker image riêng tư (`project-f-backend`, multi-stage `eclipse-temurin:21-jre-alpine`) kèm Lifecycle Policy tự dọn bản build cũ.  
- *Amazon RDS for PostgreSQL 18*: Cơ sở dữ liệu quan hệ quản lý (`db.t4g.micro`, KMS Encrypted) cô lập tuyệt đối trong Private Subnet, chỉ mở cổng `5432` cho Security Group của ECS Fargate.  
- *Amazon Cognito (User Pool)*: Quản lý định danh, xác thực JWT (RS256 qua JWKS) và cấp phát tài khoản thành viên CLB theo mô hình **Backend-driven Auth** (Frontend không lưu khóa Cognito).  
- *Amazon SES*: Gửi email giao dịch (cấp tài khoản mới, đặt lại mật khẩu) qua AWS SDK (`SesV2Client`) xác thực tên miền riêng `@sealfpthackathon.io.vn` (Production Access), không cần mật khẩu SMTP tĩnh.  
- *Amazon Bedrock*: Cung cấp mô hình suy luận AI (tầng nhanh & tầng phân tích sâu qua Cross-Region Inference Profile tại Sydney) cho Chatbot tri thức đa mùa, quét hóa đơn thu chi, tổng hợp báo cáo khảo sát, gợi ý FAQ và phân tích sự cố.  
- *AWS IAM, SSM Parameter Store, CloudWatch, SNS, CloudTrail & AWS Budgets*: Tách biệt `ecsTaskExecutionRole` (kéo image ECR, tiêm `SecureString` từ SSM, ghi log) và `project-f-ecs-task-role` (gọi S3, Cognito, SES, Bedrock không dùng khóa tĩnh); giám sát log/metric, cảnh báo qua SNS, kiểm toán CloudTrail và kiểm soát ngân sách với AWS Budgets.  

*Thiết kế thành phần*  
- *Tầng giao diện & CDN biên*: Ứng dụng React 19 + TypeScript + Vite gọi RESTful JSON qua `/api/v1/*` trên cùng domain HTTPS của CloudFront, triệt tiêu lỗi Mixed Content và giữ nguyên chuẩn phản hồi lỗi từ Backend.  
- *Tầng Xác thực & Cấp phát tài khoản (Backend-driven Auth)*: Mọi thao tác đăng nhập, làm mới phiên và đặt lại mật khẩu OTP đi qua `/api/v1/auth/*` trên Spring Boot tới Amazon Cognito; khi Ban Chủ nhiệm thêm mới hoặc import Excel thành viên, Backend tự động tạo user trên Cognito, gửi email HTML/Text qua Amazon SES và chỉ liên kết `auth_user_id` vào bảng `club_members` sau khi gửi email thành công.  
- *Tầng xử lý tệp phân tán*: Module `S3Presigner` cấp quyền tải lên/tải xuống trực tiếp với S3 trong 10 phút (giới hạn $\le 15\text{ MB}$ cho hóa đơn, $\le 50\text{ MB}$ cho tài liệu), giải phóng 100% băng thông tệp nặng khỏi ALB và Fargate container.  
- *Tầng nghiệp vụ & Cơ sở dữ liệu*: Tổ chức theo kiến trúc *Package-by-Feature (Vertical Slice)* trên Spring Boot 3.3.4, khai thác kiểu dữ liệu nâng cao của PostgreSQL (`UUID`, `ENUM`, `JSONB`), Read-only SQL Views cho đối soát ngân sách thời gian thực và hàm bảo mật `projectf_private.*` cho liên kết tài khoản.  
- *Tầng Trí tuệ Nhân tạo (`AiModelRouter` & `LlmGateway`)*: Tự động phân loại độ phức tạp yêu cầu để chọn model tiết kiệm chi phí, lưu đệm báo cáo bằng kỹ thuật *Snapshot Watermark* trên PostgreSQL và tự động chuyển mạch dự phòng (*Multi-Provider Fallback*) sang **Google Gemini API** và bộ phân tích nội bộ `LocalHeuristicAiEngine` nếu Bedrock gián đoạn.  

### 4. Triển khai kỹ thuật
*Các giai đoạn triển khai*  
Dự án được thực hiện bởi nhóm 3 thành viên theo mô hình sở hữu kép (*Dual-Axis Ownership*: mỗi thành viên phụ trách 1 Vertical Slice ứng dụng và 1 Trụ cột hạ tầng AWS) qua 4 giai đoạn:  
1. *Phân tích nghiệp vụ, chuẩn hóa CSDL & Thiết kế kiến trúc*: Xây dựng đặc tả hệ thống, lược đồ PostgreSQL, thiết kế mạng VPC đa AZ trên Draw.io và lập dự toán chi phí bằng AWS Pricing Calculator (Tuần 3 – 4).  
2. *Khởi tạo hạ tầng nền tảng & Dịch vụ dùng chung*: Thiết lập VPC, Subnets, S3 Gateway Endpoint, RDS Private Subnet, Cognito JWT, SES và module S3 Pre-signed URL (Tuần 5 – 6).  
3. *Phát triển 3 phân hệ Full-Stack & Tích hợp GenAI*: Hoàn thiện quản lý Sự kiện/Nhân sự, Ngân sách/Duyệt chi, Tài liệu/Kho tri thức và bộ định tuyến AI trên Amazon Bedrock Sydney (Tuần 7 – 8).  
4. *Container hóa, Bảo mật biên, Tự động hóa CI/CD & Tối ưu FinOps*: Triển khai ECR, ALB, ECS Fargate Auto Scaling, CloudFront OAC + WAF, GitHub Actions OIDC, CloudWatch Alarms + SNS, CloudTrail và kiểm toán tối ưu chi phí (Tuần 9 – 11).  

*Yêu cầu kỹ thuật*  
- *Phát triển ứng dụng*: Java 21, Spring Boot 3.3.4, Spring Security OAuth2 Resource Server, AWS SDK for Java (`s3`, `cognitoidentityprovider`, `ses`, `bedrockruntime`), React, TypeScript, Vite.  
- *Vận hành đám mây & DevSecOps*: Docker (`linux`), GitHub Actions OIDC (`AssumeRoleWithWebIdentity`), AWS CLI, chuỗi khóa Security Groups 3 lớp (`pl-31a34658 -> alb-sg -> projectf-ecs-sg -> rds-sg`) và không lưu trữ bất kỳ khóa bí mật tĩnh nào trong mã nguồn.  

### 5. Lộ trình & Mốc triển khai
- *Tuần 3 – 4 (Khởi tạo & Thiết kế)*: Hoàn thành đặc tả kỹ thuật, lược đồ ERD, bản vẽ kiến trúc AWS và bảng dự toán ngân sách.  
- *Tuần 4 – 6 (Hạ tầng cốt lõi)*: Vận hành mạng VPC đa AZ, RDS PostgreSQL 18, đăng nhập Amazon Cognito và luồng upload S3 Pre-signed URL.  
- *Tuần 7 – 8 (Nghiệp vụ & AI)*: Ra mắt đầy đủ 3 Vertical Slices, gửi mail qua Amazon SES v2 và tích hợp 4 tính năng AI trên Amazon Bedrock.  
- *Tuần 9 – 10 (Production & CI/CD)*: Đưa hệ thống lên ECS Fargate + CloudFront + AWS WAF và tự động hóa pipeline GitHub Actions OIDC.  
- *Tuần 11 (Giám sát, FinOps & Nghiệm thu)*: Kích hoạt Auto Scaling đa AZ, cảnh báo CloudWatch + SNS, kiểm vết CloudTrail, kiểm thử tải và hoàn thiện bộ báo cáo/workshop song ngữ.  

### 6. Ước tính ngân sách
Có thể xem chi tiết bảng dự toán công khai trên [AWS Pricing Calculator](https://calculator.aws/#/estimate?id=75880d1b64a6228dfacdbb4d2aae89d31dc4f24f)  
Hoặc tải [tệp dữ liệu ước tính ngân sách (JSON)](/attachments/aws-pricing-calculator-estimate.json).

*Chi phí hạ tầng (Theo AWS Pricing Calculator tại `ap-southeast-1` & `ap-southeast-2` kèm Khấu trừ AWS Free Tier)*  
- *AWS Fargate*: **13.27 USD/tháng** (Linux/x86, 1 task cơ sở `0.25 vCPU`, `1 GB RAM`, 730 giờ/tháng, 20 GB ephemeral storage miễn phí).  
- *Application Load Balancer*: 18.63 USD/tháng On-Demand → **0.00 USD/tháng trong 12 tháng đầu** (miễn phí 750 giờ ALB + 15 LCUs theo AWS Free Tier).  
- *Amazon RDS for PostgreSQL*: 21.01 USD/tháng On-Demand (`db.t4g.micro` Single-AZ, 20 GB `gp2` SSD) → **0.00 USD/tháng trong 12 tháng đầu** (miễn phí 750 giờ `db.t4g.micro` + 20 GB SSD + 20 GB Backup).  
- *Amazon S3 Standard*: 0.57 USD/tháng On-Demand (20 GB lưu trữ, 10,000 PUT/POST/LIST, 50,000 GET) → **0.43 USD/tháng trong 12 tháng đầu** (miễn phí 5 GB đầu + 2,000 PUT + 20,000 GET).  
- *Truyền dữ liệu (Data Transfer)*: 0.60 USD/tháng On-Demand (5 GB vào, 5 GB ra Internet) → **0.00 USD/tháng** (miễn phí vĩnh viễn 100 GB/tháng Data Transfer Out).  
- *Amazon CloudFront*: **0.06 USD/tháng** (1 GB POST/PUT JSON về Origin; 20 GB truyền ra Internet & 200,000 HTTPS requests được miễn phí vĩnh viễn trong gói Always Free 1 TB & 10M requests).  
- *AWS WAF (`project-f-waf`)*: **10.12 USD/tháng** (1 Web ACL, 1 Custom Rate-limit Rule, 4 AWS Managed Rule Groups, 0.2 triệu requests).  
- *Amazon Simple Email Service (SES)*: 0.20 USD/tháng On-Demand (2,000 outbound emails/tháng) → **0.00 USD/tháng trong 12 tháng đầu** (miễn phí 3,000 emails/tháng).  
- *Amazon Bedrock — Anthropic Claude Haiku 4.5 (`ap-southeast-2` Sydney)*: **2.28 USD/tháng** (On-Demand Standard, ~1,825 lượt gọi AI/tháng với trung bình 400 input tokens & 150 output tokens/request).  
- *Amazon Elastic Container Registry (ECR)*: 0.05 USD/tháng On-Demand (0.5 GB private repo, 0 GB data transfer) → **0.00 USD/tháng** (miễn phí 500 MB đầu tiên).  
- *Public IPv4 Address (Amazon VPC)*: **7.30 USD/tháng** (2 địa chỉ Public IPv4 hoạt động 730 giờ/tháng × 0.005 USD/giờ).  
- *Các dịch vụ Always Free (0.00 USD/tháng)*: Amazon Cognito (`< 10,000 MAU`), S3 Gateway VPC Endpoint (`projectf-vpce-s3`), SSM Parameter Store Standard, CloudWatch (`< 5 GB` logs lưu 7 ngày & 3 Alarms), Amazon SNS (`< 1,000` email notifications), AWS CloudTrail (1 Management Trail) và AWS IAM OIDC.  

*Tổng cộng*:  
- **Theo đơn giá On-Demand tiêu chuẩn (11 dịch vụ trên Pricing Calculator)**: **77.74 USD/tháng** (**932.88 USD/12 tháng**).  
- **Sau khi áp dụng chính sách AWS Free Tier (khấu trừ -40.63 USD/tháng)**: **37.11 USD/tháng** *(và **0.00 USD/tháng** tiền mặt thực trả trong kỳ dự án nhờ khấu trừ vào quỹ 200 USD AWS Promotional Credit)*.  

*Chiến lược tối ưu chi phí (Cost Optimization)*  
- *Tận dụng tối đa AWS Free Tier*: Triệt tiêu 40.63 USD/tháng tiền RDS, ALB, CDN, Auth và bộ công cụ giám sát.  
- *Kiến trúc Serverless trả tiền theo lượt sử dụng*: Dùng ECS Fargate Auto Scaling (`Min = 1, Max = 2`), S3 + CloudFront thay cho web server riêng, và phân tầng model Bedrock (`Haiku` vs. `Sonnet v2`) kèm Snapshot Cache trên PostgreSQL (giảm >85% lượng token gọi lặp).  
- *Thiết lập vòng đời dữ liệu (Lifecycle Policies)*: Bật S3 Lifecycle tự động chuyển tài liệu mùa cũ sang `Standard-IA` (sau 30 ngày) và `Glacier` (sau 90 ngày); đặt ECR Lifecycle 1 ngày và CloudWatch Logs retention 7 ngày.  
- *Lựa chọn Compute Tier phù hợp & Tối ưu mạng*: Offload tệp nặng qua S3 Pre-signed URL để chạy mượt trên `0.25 vCPU / 1 GB RAM`, dùng chip Graviton `db.t4g.micro`, và thay thế NAT Gateway (32.85 USD/tháng) bằng Security Group khóa Prefix List CloudFront kết hợp S3 Gateway Endpoint miễn phí.  

### 7. Đánh giá rủi ro
*Ma trận rủi ro*  
- *Đột biến chi phí do spam request hoặc tài nguyên dư thừa*: Ảnh hưởng cao, xác suất trung bình.  
- *Gián đoạn dịch vụ AI vùng hoặc chạm giới hạn tốc độ Bedrock*: Ảnh hưởng trung bình, xác suất trung bình.  
- *Tấn công mạng đi vòng qua CDN/WAF hoặc lộ khóa cấu hình*: Ảnh hưởng cao, xác suất thấp.  
- *Lỗi bản phát hành container mới gây gián đoạn API*: Ảnh hưởng cao, xác suất thấp.  

*Chiến lược giảm thiểu*  
- *Kiểm soát chi phí*: Chặn sớm bằng WAF Rate-based Rule (2,000 req/5m/IP), áp dụng S3/ECR/Logs Lifecycle tự động và cài đặt cảnh báo ngân sách **AWS Budgets (`ProjectF-Monthly-Cap`)**.  
- *Độ tin cậy AI*: Tích hợp cơ chế retry và tự động chuyển mạch dự phòng (*Multi-Provider Fallback*) từ Amazon Bedrock sang Google Gemini API và bộ phân tích nội bộ `LocalHeuristicAiEngine`.  
- *Bảo mật chiều sâu*: Khóa `alb-sg` chỉ nhận Prefix List của CloudFront, đóng toàn bộ truy cập Internet trực tiếp vào Fargate & RDS Private Subnet, dùng IAM OIDC và SSM `SecureString`.  

*Kế hoạch dự phòng*  
- Kích hoạt tự động **ECS Deployment Circuit Breaker kèm Auto-Rollback** để quay về bản container ổn định trước đó nếu Health Check `/api/v3/api-docs` thất bại.  
- Duy trì bản sao lưu tự động trên Amazon RDS

### 8. Kết quả kỳ vọng
*Cải tiến kỹ thuật*: Thay thế hoàn toàn quy trình quản lý rời rạc bằng hệ thống Cloud-Native chuẩn mực, chịu tải linh hoạt đa AZ, tải tệp lớn trực tiếp lên S3 tốc độ cao và tự động hóa tổng hợp thông tin bằng Generative AI.  
*Giá trị dài hạn*: Hình thành kho dữ liệu tài chính và kinh nghiệm tổ chức tích lũy xuyên suốt nhiều thế hệ sinh viên CLB, đồng thời cung cấp kiến trúc tham chiếu mẫu mực trên AWS có thể nhân rộng cho mạng lưới các CLB và tổ chức học thuật khác.
