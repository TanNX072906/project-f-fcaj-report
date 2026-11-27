# Khung Báo Cáo Thực Tập Cá Nhân AWS FCAJ (Individual Report Template)

> **CẢNH BÁO QUY ĐỊNH FCAJ**: Các phần trong file này (**Thông tin sinh viên**, **Worklog 12 tuần**, **Events Participated**, **Self-evaluation**, **Sharing & Feedback**) **BẮT BUỘC từng thành viên tự biên tập theo góc nhìn và đóng góp riêng của mình**, tuyệt đối không nộp giống hệt nhau giữa 3 thành viên.  
> *(Các phần **Proposal**, **Workshop** và **03 Blogs** lấy từ thư mục `02-proposal/`, `03-workshop/` và `04-blogs/`).*

---

## 1. Thông Tin Sinh Viên (Student Information)

- **Họ và tên**: `<Điền họ tên — VD: Nguyễn Xuân Tân>`
- **Số điện thoại**: `<Điền SĐT>`
- **Email**: `<Điền Email sinh viên / cá nhân>`
- **Trường**: Đại học FPT (FPT University — Phân hiệu TP.HCM)
- **Chuyên ngành**: Kỹ thuật Phần mềm (Software Engineering)
- **Công ty thực tập**: Amazon Web Services Vietnam — First Cloud AI Journey (FCAJ)
- **Vị trí thực tập**: Cloud & Full-Stack Engineering Intern
- **Thời gian thực tập**: `<DD/MM/2026> – <DD/MM/2026>` *(Đảm bảo tối thiểu ≥ 3 tháng nếu xin mộc thực tập)*

---

## 2. Nhật Ký Công Việc 12 Tuần (Worklog: Week 1 → Week 12)

> **Hướng dẫn cá nhân hóa**: Giữ đúng vai trò của bạn trong nhóm (**Thành viên 1**: Core App + VPC/ALB/ECS/Cognito/OIDC; **Thành viên 2**: Finance + RDS/SSM/CloudWatch/SNS/CloudTrail; **Thành viên 3**: Media/Knowledge + S3 Pre-signed/CloudFront/WAF/Bedrock) và bổ sung chi tiết nhật ký từng ngày (Thứ 2 → Thứ 6) kèm link tài liệu AWS đã đọc.

| Tuần | Công việc đã thực hiện (Tasks Performed) | Kết quả đạt được (Outcomes) | Tài liệu tham khảo (AWS References) |
| :---: | :--- | :--- | :--- |
| **Week 1** | Tìm hiểu chương trình FCAJ, thiết lập AWS Account, MFA, IAM User, AWS Budgets & học nền tảng AWS Cloud Practitioner. | Tài khoản bảo mật MFA, đặt ngưỡng cảnh báo ngân sách `ProjectF-Monthly-Cap` (\$5–\$10). | [AWS IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html), [AWS Budgets Docs](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) |
| **Week 2** | Phân tích bài toán quản lý sự kiện CLB (**Project F**), thiết kế ERD PostgreSQL và phác thảo kiến trúc đám mây trên Draw.io. | Hoàn thiện `SYSTEM_SPECIFICATION.md`, phân chia 3 Vertical Slices & 3 AWS Pillars. | [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) |
| **Week 3** | Thực hành sâu về mạng đám mây: Thiết kế `projectf-vpc` (`10.0.0.0/16`), chia 2 Public & 2 Private Subnets trên `1a` và `1b`, gắn Internet Gateway & Route Tables. | Mạng VPC đa AZ hoạt động, cô lập hoàn toàn tầng cơ sở dữ liệu khỏi Internet. | [Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) |
| **Week 4** | Khởi tạo **Amazon RDS PostgreSQL 18** (`db.t4g.micro`), cấu hình KMS Encryption, nạp lược đồ bảng/ENUM/JSONB/SQL Views và dựng khung Spring Boot 3 + React 19. | Backend kết nối thành công RDS qua TLS (`sslmode=require`), hoàn thành Phase 0 Foundation. | [Amazon RDS for PostgreSQL](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_PostgreSQL.html) |
| **Week 5** | Tích hợp **Amazon Cognito** (JWT Resource Server) cho xác thực/phân quyền RBAC và xây dựng dịch vụ **S3 Pre-signed URL** (`S3Presigner`) kèm CORS. | Đăng nhập JWT hoạt động; tải tệp trực tiếp từ trình duyệt lên `project-f-fcode` không tốn băng thông server. | [Amazon Cognito Developer Guide](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-identity-pools.html), [S3 Pre-signed URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) |
| **Week 6** | Phát triển tính năng chuyên sâu theo phân hệ cá nhân (*TV1: Members/Events | TV2: Budget/Expense/Benchmarks | TV3: Documents/Media*). | Hoàn thiện REST API và giao diện React cho phân hệ phụ trách, kiểm thử tích hợp với RDS & S3. | [AWS SDK for Java 2.x](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/home.html) |
| **Week 7** | Tích hợp **Amazon SES v2** thoát khỏi Sandbox (xác thực domain `sealfpthackathon.io.vn`) và phát triển phân hệ Nhật ký sự cố / FAQ / Khảo sát `JSONB`. | Gửi email giao dịch thực tế thành công (`50,000 mail/ngày`), hoàn thiện luồng dữ liệu khảo sát sự kiện. | [Amazon SES v2 Developer Guide](https://docs.aws.amazon.com/ses/latest/dg/Welcome.html) |
| **Week 8** | Nghiên cứu và tích hợp **Amazon Bedrock (`ap-southeast-2` Sydney)**: Xây dựng `AiModelRouter` (`Haiku` vs `Sonnet v2`), Snapshot Cache và fallback sang Gemini API. | 4 tính năng AI (Báo cáo Feedback, Gợi ý FAQ, 5-Whys Copilot, Chatbot RAG) vận hành ổn định, tiết kiệm >85% chi phí token. | [Amazon Bedrock User Guide](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html), [Cross-Region Inference](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles-support.html) |
| **Week 9** | Đóng gói Docker cho Backend lên **Amazon ECR**, triển khai **Application Load Balancer** và **Amazon ECS Fargate** kèm **SSM Parameter Store** `SecureString`. | Container Spring Boot chạy serverless trên Fargate, nạp biến mật khẩu an toàn từ SSM lúc khởi chạy. | [Amazon ECS on AWS Fargate](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html), [SSM Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html) |
| **Week 10** | Triển khai Frontend lên **S3 + CloudFront (OAC + CloudFront Function)**, gắn **AWS WAF (`project-f-waf`)** và tự động hóa CI/CD bằng **GitHub Actions IAM OIDC**. | Hệ thống live tại `https://d1tfb39o1ucbfq.cloudfront.net`; đẩy code lên `main` tự động deploy không cần Access Key tĩnh. | [CloudFront OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html), [AWS WAF Docs](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html), [GitHub OIDC with AWS](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services) |
| **Week 11** | Thiết lập **ECS Auto Scaling** (`Min=1, Max=2` qua 2 AZ), khóa chặt 3 lớp Security Groups (`pl-31a34658`), gắn **S3 Gateway VPC Endpoint**, bật **CloudWatch Alarms + SNS + CloudTrail**. | Kiến trúc đạt chuẩn bảo mật Zero-Bypass, tự động mở rộng khi tải cao và gửi email cảnh báo lỗi 5XX/CPU cao. | [ECS Service Auto Scaling](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-auto-scaling.html), [Amazon CloudWatch Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html) |
| **Week 12** | Kiểm toán chi phí FinOps (dọn EIP/EC2 dư thừa, bật S3 & ECR Lifecycle), kiểm thử tải E2E, viết 03 bài Blogs cộng đồng và hoàn thiện báo cáo song ngữ VI/EN. | Giảm chi phí cố định dư thừa, hoàn thành 100% sản phẩm Live Demo, sơ đồ Draw.io `.xml` và hồ sơ bảo vệ FCAJ. | [AWS Pricing Calculator](https://calculator.aws/), [S3 Lifecycle Management](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html) |

*(Gợi ý: Dưới mỗi tuần trên trang Hugo cá nhân, bạn tách thành 5 dòng ngắn `Monday → Friday` ghi rõ các task nhỏ đã code/cấu hình trong tuần đó).*

---

## 3. Các Sự Kiện Đã Tham Gia (Events Participated — Tối Thiểu 03 Sự Kiện)

> **BẮT BUỘC**: Đính kèm **hình ảnh check-in rõ mặt của chính bạn** tại từng sự kiện (không dùng chung ảnh của bạn khác).

### Event 1: `<Tên sự kiện 1 — VD: AWS First Cloud AI Journey Kick-off / Cloud Day / GenAI Builders Workshop>`
- **Thời gian**: `<DD/MM/2026, HH:MM – HH:MM>`
- **Địa điểm**: `<VD: Văn phòng AWS Việt Nam, Tầng 36 Bitexco Financial Tower, Quận 1, TP.HCM>`
- **Vai trò tham gia**: Người tham dự (Attendee)
- **Nội dung chính tiếp thu**: `<Tóm tắt 3–4 ý chính từ diễn giả về kiến trúc AWS / Security / GenAI>`
- **Hình ảnh check-in rõ mặt**: `![Check-in Event 1](./images/event-1-checkin.jpg)`
- **Bài học rút ra & Áp dụng vào Project F**: `<VD: Áp dụng mô hình phân tầng model Haiku/Sonnet trên Amazon Bedrock để giảm chi phí token cho Project F>`

### Event 2: `<Tên sự kiện 2>`
- **Thời gian**: `<DD/MM/2026>`
- **Địa điểm**: `<Địa điểm>`
- **Vai trò tham gia**: Người tham dự (Attendee)
- **Nội dung chính tiếp thu**: `<Tóm tắt nội dung>`
- **Hình ảnh check-in rõ mặt**: `![Check-in Event 2](./images/event-2-checkin.jpg)`
- **Bài học rút ra & Áp dụng vào Project F**: `<Liên hệ thực tế với phần việc của bạn>`

### Event 3: `<Tên sự kiện 3>`
- **Thời gian**: `<DD/MM/2026>`
- **Địa điểm**: `<Địa điểm>`
- **Vai trò tham gia**: Người tham dự (Attendee)
- **Nội dung chính tiếp thu**: `<Tóm tắt nội dung>`
- **Hình ảnh check-in rõ mặt**: `![Check-in Event 3](./images/event-3-checkin.jpg)`
- **Bài học rút ra & Áp dụng vào Project F**: `<Liên hệ thực tế với phần việc của bạn>`

---

## 4. Tự Đánh Giá Bản Thân (Self-Evaluation)

| STT | Tiêu chí đánh giá | Mức xếp loại (`Tốt` / `Khá` / `Trung bình`) | Nhận xét & Minh chứng cụ thể của cá nhân |
| :-: | :--- | :---: | :--- |
| 1 | **Kiến thức chuyên môn** | `Tốt` | `<Cá nhân hóa: Nắm vững cách thiết kế và vận hành thực tế VPC, ECS Fargate, RDS, S3 Pre-signed URL, CloudFront/WAF và Bedrock theo chuẩn Well-Architected>` |
| 2 | **Khả năng tự học & nghiên cứu** | `Tốt` | `<Cá nhân hóa: Chủ động đọc AWS Documentation để xử lý các bài toán mới như Cross-Region Inference Profile tại Sydney hay OIDC với GitHub Actions>` |
| 3 | **Tính chủ động trong công việc** | `Tốt` | `<Cá nhân hóa: Chủ động đề xuất kiểm toán chi phí FinOps, phát hiện và thu hồi các EIP/tài nguyên dư thừa trước khi vượt ngân sách>` |
| 4 | **Kỷ luật & tuân thủ quy định** | `Tốt` | `<Cá nhân hóa: Duy trì đều đặn Worklog hàng tuần, lên văn phòng đúng lịch đăng ký, tuân thủ nghiêm quy tắc không hard-code khóa bảo mật>` |
| 5 | **Kỹ năng giao tiếp** | `Khá / Tốt` | `<Cá nhân hóa: Trình bày rõ ràng thiết kế API và sơ đồ hạ tầng trong các buổi họp nhóm và review cùng mentor>` |
| 6 | **Làm việc nhóm (Teamwork)** | `Tốt` | `<Cá nhân hóa: Phối hợp nhịp nhàng theo mô hình Dual-Axis Ownership, thống nhất hợp đồng API và dùng chung module S3/Auth không xung đột Git>` |
| 7 | **Năng lực giải quyết vấn đề** | `Tốt` | `<Cá nhân hóa: Nêu 1 lỗi khó chính bạn đã gỡ thành công trong quá trình làm Project F>` |
| 8 | **Đóng góp cho Workshop** | `Tốt` | `<Cá nhân hóa: Hoàn thành trọn vẹn Vertical Slice phụ trách, triển khai trụ cột hạ tầng AWS được giao và biên soạn tài liệu hướng dẫn song ngữ>` |

---

## 5. Chia Sẻ & Đóng Góp Ý Kiến (Sharing and Feedback)

1. **Cảm nhận về chương trình thực tập AWS FCAJ**:
   `<Viết 4–6 câu chân thực bằng lời văn cá nhân về môi trường học tập thực chiến tại AWS Việt Nam, sự hỗ trợ từ các anh chị Mentor/Admin và bước chuyển từ sinh viên chỉ biết code local sang tự tay vận hành hệ thống Production trên Cloud>`.
2. **Mức độ hài lòng**: `<VD: Rất hài lòng (9.5/10)>`.
3. **Những điểm chương trình có thể cải thiện thêm**:
   `<VD: Có thể tổ chức thêm các buổi live architecture clinic ngắn giữa kỳ để các nhóm review sớm phần bảo mật Security Group và tối ưu chi phí Free Tier>`.
4. **Bạn có giới thiệu chương trình FCAJ cho bạn bè khóa sau không? Vì sao?**:
   `Có chắc chắn. <Giải thích ngắn gọn lý do: được va chạm trực tiếp với 15+ dịch vụ AWS thực tế, rèn tư duy bảo mật & chi phí chuẩn doanh nghiệp thay vì chỉ học lý thuyết>`.
