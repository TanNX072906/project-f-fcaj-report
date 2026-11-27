# Báo Cáo Đánh Giá Hệ Thống Project F Theo Tiêu Chuẩn AWS FCAJ (`hcm-rules.awsfcaj.com`)

- **Dự án đánh giá**: **Project F — Hệ Thống Quản Lý Tổ Chức Sự Kiện Câu Lạc Bộ Đa Mùa**
- **AWS Account thực tế**: `499388132896` (`ap-southeast-1` Singapore, `ap-southeast-2` Sydney, `us-east-1` Global)
- **Live Production Demo**: `https://d1tfb39o1ucbfq.cloudfront.net`
- **Ngày đánh giá**: `2026-11-27`

---

## 1. Bảng Điểm Chấm Đối Chiếu Toàn Diện (FCAJ Compliance Scorecard)

| Nhóm tiêu chí FCAJ | Yêu cầu chi tiết từ `hcm-rules.awsfcaj.com` | Trạng thái Project F hiện tại | Mức độ đáp ứng | Minh chứng kỹ thuật / Hồ sơ đối ứng |
| :--- | :--- | :--- | :---: | :--- |
| **1. Use-case & Độ phủ AWS Services** | Bài toán thực tế trên AWS, sử dụng **tối thiểu 3 dịch vụ AWS**, bám sát hệ sinh thái Cloud hiện đại. | Quản lý sự kiện, tài chính, ấn phẩm & tri thức AI đa mùa cho CLB sinh viên; tích hợp thực chiến **15 dịch vụ AWS**. | ✅ **Đạt xuất sắc (15/3 dịch vụ)** | VPC, S3 Gateway Endpoint, WAF, CloudFront (+ CF Functions), S3 (OAC + Pre-signed URL + Lifecycle), ALB, ECS Fargate (+ Auto Scaling), ECR, RDS PostgreSQL 18, Cognito, SES v2, Bedrock Sydney, IAM (+ OIDC), SSM Parameter Store, CloudWatch + SNS + CloudTrail, Budgets. |
| **2. Sơ đồ Kiến trúc (Architecture Diagram)** | Vẽ bằng công cụ chuyên nghiệp (Draw.io), dùng AWS Icons chuẩn mới nhất, rõ luồng dữ liệu, **không dùng ảnh GenAI tạo 100%**, có file `.xml` nộp nhóm. | Bản vẽ Draw.io thủ công của nhóm đã được chuẩn hóa 100% với hạ tầng thực tế, có đánh số luồng Runtime (`1→10`) và CI/CD (`1→4`), xuất sẵn `.xml`. | ✅ **Đạt 100%** | `01-group-submission/project-f-architecture.xml` & `docs/aws/project-f-architecture.drawio`. |
| **3. Security Pillar (Tiêu chí trọng tâm)** | - IAM Role/Policy **Least Privilege**.<br>- Hạn chế tối đa public tài nguyên (Private Subnet, VPC Endpoint, SG chặt).<br>- **Cấm tuyệt đối hard-code credentials**. | - `alb-sg` chỉ nhận Prefix List CloudFront (`pl-31a34658`); `projectf-ecs-sg` chỉ nhận `8080` từ `alb-sg`; `rds-sg` chỉ nhận `5432` từ `projectf-ecs-sg`.<br>- RDS nằm trong Private Subnet (`PubliclyAccessible=false`).<br>- S3 khóa Public Access + OAC + S3 Gateway Endpoint.<br>- Secrets nằm trong SSM `SecureString`; CI/CD dùng **GitHub OIDC** không khóa tĩnh. | ✅ **Đạt 100%** | Đã kiểm chứng thực tế trên AWS CLI; xóa bỏ hoàn toàn các secret tĩnh dư thừa và đóng mọi cổng `0.0.0.0/0` trên Fargate/RDS. |
| **4. Reliability & Operational Excellence** | Thiết kế chịu lỗi, Auto Scaling, giám sát tập trung qua Logs, Metrics, Alarms tự động. | - ECS Fargate **Auto Scaling (`Min=1, Max=2`)** trải trên 2 AZ (`1a`, `1b`) khi CPU > 70% / Mem > 80%, kèm Circuit Breaker tự rollback.<br>- AI **Multi-Provider Fallback** (`Bedrock Sydney -> Gemini -> LocalHeuristic`).<br>- CloudWatch Logs + 3 Alarms nối tới **SNS Email (`project-f-ops-alerts`)** + Multi-region **CloudTrail**. | ✅ **Đạt 100%** | `project-f-ecs-cpu-target-70`, `project-f-alb-5xx-errors`, `project-f-audit-trail`. |
| **5. Cost Estimation, Optimization & Clean-up** *(Cảnh báo khóa điểm 0đ)* | **BẮT BUỘC**: Có bảng dự toán AWS Pricing Calculator, chiến lược tối ưu chi phí và hướng dẫn **Clean-up** triệt để *(Thiếu COST = 0đ Trình bày)*. | Đã lập bảng dự toán chi tiết từng dịch vụ theo đúng cấu hình thực tế (`0.25 vCPU / 1GB`, Single-AZ RDS, Auto Scaling, WAF, Bedrock Tier Routing), 6 chiến lược FinOps và quy trình Clean-up 9 bước bằng AWS CLI/Console. | ✅ **Đạt 100% (Đã phòng tránh bẫy 0đ)** | `02-proposal/PROPOSAL.*.md`, `03-workshop/WORKSHOP.*.md` (Mục Clean-up) & `docs/aws/AWS_COST_ESTIMATION.md`. |
| **6. Triển khai End-to-End & Live Demo** *(Cảnh báo khóa điểm 0đ)* | Hướng dẫn từng bước tái lập được (Reproducible) + **Sản phẩm chạy thực tế** *(Không có Demo = 0đ Demo)*. | Hệ thống đang chạy Production thực tế (`200 OK` cả SPA lẫn `/api/v3/api-docs`), kèm hướng dẫn triển khai 8 giai đoạn có đủ lệnh CLI & kiểm thử. | ✅ **Đạt 100% (Live Production)** | Link chạy thật: `https://d1tfb39o1ucbfq.cloudfront.net` + `03-workshop/WORKSHOP.*.md`. |
| **7. Song ngữ Bắt buộc (`vi` / `en`)** | Báo cáo cuối khóa **phải có cả Tiếng Việt và Tiếng Anh** cho toàn bộ nội dung chính. | Trước khi rà soát: Tài liệu trong repo chỉ có Tiếng Việt.<br>**Sau khi bổ sung**: Đã tạo đầy đủ cặp file `.vi.md` và `.en.md` cho Proposal, Workshop, 3 Blogs và Individual Template. | ✅ **Đã khắc phục hoàn chỉnh** | Toàn bộ thư mục `docs/fcaj-report/02-*` đến `05-*`. |
| **8. Hồ sơ Phi kỹ thuật & Cá nhân (Mộc thực tập)** | - Worklog `Week 1 → Week 12` (kèm Daily log & References).<br>- 03 Blogs đăng AWS Study Group.<br>- ≥ 03 Events kèm **ảnh check-in rõ mặt**.<br>- Self-evaluation (8 tiêu chí) & Feedback.<br>- Thực tập ≥ 3 tháng & ≥ 10 buổi lên văn phòng (nếu lấy mộc). | Nội dung 03 Blogs và khung Worklog 12 tuần (chia theo 3 thành viên) đã được biên soạn sẵn trong `04-blogs/` và `05-individual-template/`. Các minh chứng con người (ảnh mặt check-in, đăng bài FB, chấm công văn phòng) cần từng thành viên điền. | ⚠️ **Cần thành viên hoàn tất phần cá nhân** | Xem danh sách việc cần làm ở **Mục 3** bên dưới. |

---

## 2. Phân Tích Điểm Mạnh Đổi Mới Sáng Tạo (Điểm Cộng Lớn Khi Bảo Vệ FCAJ)

So với một bài Lab CRUD cơ bản trên EC2, **Project F** sở hữu **6 điểm nhấn kiến trúc chuyên sâu** rất dễ ghi điểm cao ở tiêu chí *Personal Contribution & Innovation*:

1. **Kiến trúc Unified Origin trên CloudFront + CloudFront Function (`viewer-request`)**:
   - Phục vụ cả React 19 SPA (`/*` từ S3 OAC) và Spring Boot REST API (`/api/*` về ALB) dưới duy nhất một HTTPS domain `d1tfb39o1ucbfq.cloudfront.net`, kết hợp Prefix List `pl-31a34658` trên `alb-sg` để **khóa cứng mọi nỗ lực truy cập thẳng vào ALB/Fargate bỏ qua WAF**.
2. **WAF Rule Override Thực Chiến Cho Ứng Dụng Doanh Nghiệp**:
   - Không chỉ bật AWS Managed Rules mặc định mà tinh chỉnh `RuleActionOverrides` (`SizeRestrictions_BODY -> Count`) kết hợp Rate Limiting `2,000 req/5m` để bảo vệ API mà không chặn nhầm luồng upload dữ liệu JSON khảo sát sự kiện lớn.
3. **Chiến Lược Co Giãn Đa AZ Tối Ưu Ngân Sách Sinh Viên (FinOps Auto Scaling)**:
   - Kết hợp `Public Subnet Fargate + Zero-Trust SG + S3 Gateway VPC Endpoint` (tiết kiệm \$32.85/tháng tiền NAT Gateway) với `Application Auto Scaling (Min=1, Max=2)` tự động bung thêm container sang AZ thứ 2 khi cao điểm sự kiện.
4. **Định Tuyến Đa Tầng AI (`AiModelRouter`) Xuyên Vùng Tới Sydney (`ap-southeast-2`) & Multi-Provider Fallback**:
   - Phân loại độ phức tạp câu hỏi để định tuyến giữa `Claude 3 Haiku` (`FAST`) và `Claude 3.5 Sonnet v2` (`DEEP`) kèm **Snapshot Watermark Caching** trên PostgreSQL, đồng thời tự động chuyển mạch sang **Google Gemini API** nếu Bedrock gặp sự cố.
5. **Offload 100% Băng Thông Tệp Lớn Qua S3 Pre-signed URLs + S3 Lifecycle**:
   - Giúp Fargate container chỉ cần `0.25 vCPU / 1 GB RAM` vẫn xử lý mượt các tệp ấn phẩm thiết kế 50MB và hóa đơn 15MB, tự động chuyển lạnh sang `Standard-IA` (30 ngày) và `Glacier` (90 ngày).
6. **CI/CD Phi Khóa Tĩnh (Keyless GitHub Actions + AWS IAM OIDC)**:
   - Sử dụng `AssumeRoleWithWebIdentity` kết hợp ECS Deployment Circuit Breaker tự động rollback nếu container mới không vượt qua Health Check `/api/v3/api-docs`.

---

## 3. Các Rủi Ro Mất Điểm Cần Nhóm Thực Hiện Thủ Công Trước Ngày Nộp

> [!CAUTION]
> **4 Rủi Ro "Khóa Điểm / Mất Mộc" Chỉ Con Người Mới Thực Hiện Được:**
> 1. **Quay ngay 01 Video Demo Thực Tế (5–10 phút) dự phòng**: Dù link `https://d1tfb39o1ucbfq.cloudfront.net` đang sống 100%, nếu AWS Promotional Credits hết hạn đúng ngày chấm bài mà chưa có video quay lại luồng chạy thực tế + CloudWatch Logs + S3 Pre-signed Upload, nhóm có nguy cơ dính quy tắc *"Không có demo sản phẩm = 0 điểm mục Demo"*.
> 2. **Xác nhận Email SNS & Chụp Screenshot AWS Console**: Mở hộp thư `event.fcode.sys@gmail.com` bấm **Confirm subscription** cho topic `project-f-ops-alerts`. Sau đó chụp màn hình thực tế trên AWS Console (VPC Resource Map, ECS Running Task, RDS Private Config, WAF Metrics, CloudWatch Alarms, AWS Pricing Calculator) chèn vào site Hugo/báo cáo của nhóm.
> 3. **Đăng đủ 03 bài Blogs lên Facebook AWS Study Group**: Sử dụng nội dung trong `04-blogs/` để đăng lên group [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj), lấy 3 đường link bài đăng thực tế chèn vào báo cáo của cả 3 thành viên.
> 4. **Cá nhân hóa tuyệt đối 4 mục cá nhân (`05-individual-template/`)**:
>    - Mỗi thành viên tự viết **Daily/Weekly Worklog (Week 1 → Week 12)** theo phân hệ mình làm (không copy giống nhau).
>    - Mỗi thành viên đính kèm đủ **≥ 3 sự kiện (Events)** có **ảnh check-in rõ mặt hợp lệ**.
>    - Mỗi thành viên tự đánh giá **Self-evaluation** và viết **Sharing & Feedback** bằng giọng văn riêng.
>    - Kiểm tra đủ **≥ 3 tháng thực tập** và **≥ 10 buổi lên văn phòng** nếu đăng ký nhận mộc thực tập.

---

## 4. Rà Soát Nhỏ Cần Dọn Trong Tài Liệu Cũ Của Repo

Trong file hướng dẫn cũ [AWS_CICD_SETUP_GUIDE.md](file:///c:/Users/Nguyen%20Xuan%20Tan/FPTU/S6/AWS/Project-F/docs/aws/AWS_CICD_SETUP_GUIDE.md#L16) vẫn còn 2 dòng hướng dẫn cũ nhắc tới `SUPABASE_SERVICE_ROLE_KEY` và `VITE_SUPABASE_URL` (từ giai đoạn đầu trước khi nhóm loại bỏ hoàn toàn Supabase và chuyển sang OIDC). Toàn bộ tài liệu mới trong `docs/fcaj-report/` đã chuẩn hóa 100% theo kiến trúc **RDS PostgreSQL + Cognito + IAM OIDC** không còn bóng dáng Supabase.
