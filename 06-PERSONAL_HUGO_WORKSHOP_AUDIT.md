# Báo Cáo Kiểm Toán Trang Báo Cáo Hugo Cá Nhân (`../workshop`) Theo Chuẩn AWS FCAJ

- **Đường dẫn kiểm tra**: `C:\Users\Nguyen Xuan Tan\FPTU\S6\AWS\workshop` (Hugo `hugo-theme-learn`)
- **Đối chiếu với**: Quy chuẩn chính thức `hcm-rules.awsfcaj.com` & Hạ tầng thực tế của **Project F**
- **Ngày kiểm tra**: `2026-11-27`

---

## 1. Tổng Quan Trạng Thái Hiện Tại Của Kho `../workshop`

Qua kiểm tra `git status` và đọc trực tiếp toàn bộ cây thư mục `content/` (song ngữ `_index.md` & `_index.vi.md`), hiện tại trang Hugo cá nhân của bạn mới chỉ cập nhật phần **`1-Worklog`**, trong khi **6/7 phần còn lại vẫn đang là dữ liệu mẫu gốc của template FCAJ** (còn nguyên khung cảnh báo màu vàng `{{% notice warning %}} vui lòng không sao chép nguyên văn kể cả warning này`).

| Mục trên Hugo (`../workshop`) | Trạng thái hiện tại | Đánh giá so với Luật FCAJ | Mức độ rủi ro nếu nộp nguyên trạng |
| :--- | :--- | :---: | :--- |
| **`config.toml` & Git Remote** | `baseURL = "https://workshop-sample.awsfcaj.com/"`, `author = "thienlh@thienlu.com"`, `origin` vẫn trỏ về repo mẫu `thienluhoan/fcj-workshop-template.git`. | ❌ Chưa đổi sang repo/domain cá nhân | **Cao** — Không push/deploy được lên GitHub Pages cá nhân để lấy link nộp FCAJ Portal. |
| **Trang chủ (`content/_index.*.md`)** | Vẫn đang để tên mẫu `Nguyễn Văn A`, `ĐH Sư phạm Kỹ thuật TP.HCM`, SĐT `0989888999`, thời gian `2025` và còn dính `{{% notice warning %}}` ở bản `.md` tiếng Anh. | ❌ Dữ liệu mẫu | **Nghiêm trọng** — Sai thông tin định danh sinh viên. |
| **`1-Worklog` (`Week 1 → Week 12`)** | **Đã viết cả 12 tuần** (cả `.vi.md` & `.md`, từ `14/09/2026 → 04/12/2026`). Tuy nhiên **Tuần 10–12 đang lệch so với Project F thực tế**. | ⚠️ Đạt 75% (Cần khớp lại nội dung dự án) | **Trung bình** — Xem phân tích chi tiết ở **Mục 2.1**. |
| **`2-Proposal` (`_index.*.md`)** | 100% bài mẫu *`IoT Weather Platform for Lab Research`* + còn nguyên `{{% notice warning %}}`. | ❌ Chưa thay nội dung Project F | **Khóa điểm** — Khác hoàn toàn đề tài nhóm. *(Đã có sẵn nội dung thay thế tại `02-proposal/`)*. |
| **`3-BlogsPosted` (`3.1 → 3.3`)** | 100% bài mẫu *`Session Policies trong Amazon EKS Pod Identity`* kèm chữ `...Hình ảnh... ...Link...`. | ❌ Chưa thay 03 bài Blogs của nhóm | **Mất điều kiện mộc thực tập** — Phải thay bằng 3 bài Blogs trong `04-blogs/` và dán link bài đăng FB AWS Study Group. |
| **`4-EventParticipated`** | Đang là dữ liệu mẫu năm 2025 **VÀ mới chỉ có 2 thư mục (`4.1-Event1`, `4.2-Event2`)** — thiếu hẳn **`4.3-Event3`**! | ❌ **Vi phạm quy định tối thiểu 3 Events** | **Rớt điều kiện bắt buộc** — FCAJ bắt buộc **tối thiểu 03 sự kiện** kèm ảnh check-in rõ mặt. |
| **`5-Workshop` (`5.1 → 5.6`)** | 100% bài lab mẫu *`AWS PrivateLink Hybrid S3 On-premises`*, **không có mục Cost Estimation**, **không có Live Demo Project F**. | ❌ Chưa thay bằng Workshop Project F | **0 điểm Trình bày + 0 điểm Demo** theo luật khóa điểm FCAJ. *(Đã soạn sẵn bản chuẩn tại `03-workshop/`)*. |
| **`6-Self-evaluation`** | Còn nguyên chữ `[Tên công ty/tổ chức]`, warning mẫu, dòng *Kỷ luật* đang tích `Trung bình ✅`, và dùng 12 tiêu chí mẫu cũ thay vì nhận xét cụ thể. | ❌ Dữ liệu mẫu | **Cao** — Dính lỗi copy nguyên văn template mẫu + tự đánh giá *Kỷ luật = Trung bình*. |
| **`7-Feedback`** | Còn nguyên warning mẫu và danh sách câu hỏi bỏ trống ở cuối trang. | ❌ Chưa điền câu trả lời cá nhân | **Trung bình** — Lộ dấu vết chưa hoàn thiện báo cáo. |

---

## 2. Các Điểm Lệch Tinh Vi Cần Lưu Ý Trong `1-Worklog` Của Bạn

Bạn đã đầu tư viết rất đều đặn `1-Worklog` từ Tuần 1 đến Tuần 12 (Tuần 1 ghi nhận rất chân thực trải nghiệm kiếm \$100 + \$100 AWS Free Credit và tạo AWS Budgets!). Tuy nhiên, khi hội đồng chấm đối chiếu giữa **Worklog** và **Project F**, sẽ thấy **3 điểm vênh** ở các tuần cuối:

1. **Lệch công nghệ ở Tuần 10 & Tuần 11**:
   - Worklog Tuần 10–11 hiện đang ghi bạn code **Python (`Boto3`)**, dựng **Amazon OpenSearch Serverless** làm Vector DB và giao diện **Streamlit**.
   - Trong khi sản phẩm thực tế của nhóm (**Project F**) viết bằng **Java 21 + Spring Boot 3 (`AWS SDK for Java v2`) + React 19**, gọi **Amazon Bedrock tại Sydney (`ap-southeast-2`)** qua `AiModelRouter` (`Haiku` / `Sonnet v2`) kết hợp lưu đệm trên **Amazon RDS PostgreSQL 18** và dự phòng **Google Gemini API**.
2. **Lệch tài nguyên dọn dẹp ở Tuần 12**:
   - Worklog Tuần 12 (Thứ 4 `02/12/2026`) ghi xóa *"ASG, NAT Gateway, EFS, Bedrock custom models, OpenSearch Collections"* — đây là các dịch vụ Project F không hề dùng (Project F dùng **ECS Fargate Auto Scaling, ALB, CloudFront, WAF, S3, RDS, Cognito, SES, CloudTrail, SNS**).
3. **Cột `Nguồn tài liệu (References)` ở các tuần sau chưa có URL**:
   - Tuần 1 bạn chèn link đầy đủ (`https://000001.awsfcaj.com/...`), nhưng Tuần 10–12 chỉ ghi tên chữ suông (`AWS GenAI Learning Center`, `Boto3 Bedrock Runtime Docs`). Nên gắn kèm URL chính thức từ `https://docs.aws.amazon.com/...` để đúng yêu cầu *"trích dẫn tài liệu theo quy định"*.

---

## 3. Ánh Xạ Trực Tiếp Từ Bộ Tài Liệu Đã Tạo (`docs/fcaj-report/`) Sang Kho Hugo `../workshop`

Để bạn tiết kiệm tối đa thời gian, toàn bộ các file mình vừa tạo trong `Project-F/docs/fcaj-report/` khớp **1-1** với cấu trúc Hugo của bạn:

| Nguồn đã soạn sẵn trong `Project-F/docs/fcaj-report/` | Đích tương ứng trong `../workshop/content/` | Ghi chú khi đưa sang Hugo |
| :--- | :--- | :--- |
| `02-proposal/PROPOSAL.vi.md`<br>`02-proposal/PROPOSAL.en.md` | `2-Proposal/_index.vi.md`<br>`2-Proposal/_index.md` | Giữ nguyên YAML frontmatter của Hugo (`title`, `weight: 2`, `pre: "<b>2. </b>"`), xóa hẳn khối `{{% notice warning %}}`, nhúng ảnh xuất từ `project-f-architecture.drawio`. |
| `04-blogs/BLOG_01_*.vi.md` & `.en.md`<br>`04-blogs/BLOG_02_*.vi.md` & `.en.md`<br>`04-blogs/BLOG_03_*.vi.md` & `.en.md` | `3-BlogsPosted/3.1-Blog1/_index.*.md`<br>`3-BlogsPosted/3.2-Blog2/_index.*.md`<br>`3-BlogsPosted/3.3-Blog3/_index.*.md` | Đăng 3 bài lên FB Group [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj), chụp ảnh bài đăng + dán link FB vào từng trang. |
| `03-workshop/WORKSHOP.vi.md`<br>`03-workshop/WORKSHOP.en.md` | `5-Workshop/_index.*.md` và chia các chương con:<br>- `5.1-Workshop-overview/` (Tổng quan + Kiến trúc + **Bảng Cost**)<br>- `5.2-Prerequiste/` (Điều kiện tiên quyết)<br>- `5.3-VPC-and-RDS/` (Mạng VPC, S3 Endpoint, SGs, RDS, SSM)<br>- `5.4-S3-Cognito-SES-Bedrock/` (Storage, Auth, Email, AI Sydney)<br>- `5.5-ECS-ALB-CloudFront-WAF/` (Container, Auto Scaling, Edge, OIDC)<br>- `5.6-Monitoring-and-Validation/` (CloudWatch, SNS, CloudTrail, Test & Live Demo)<br>- `5.7-Cleanup/` (8 bước Clean-up triệt để) | Xóa sạch các thư mục con `5.4-S3-onprem` của bài lab mẫu cũ để menu trái của Hugo hiển thị đúng các bước triển khai của **Project F**. |
| `05-individual-template/INDIVIDUAL_REPORT_TEMPLATE.*.md` | - `content/_index.*.md` (Thông tin SV)<br>- `4-EventParticipated/4.3-Event3/_index.*.md` *(Tạo thêm thư mục Event 3!)*<br>- `6-Self-evaluation/_index.*.md`<br>- `7-Feedback/_index.*.md` | Điền thông tin thật của bạn (`Nguyễn Xuân Tân`, `Đại học FPT`), thêm ảnh avatar & 3 ảnh check-in sự kiện rõ mặt vào `../workshop/static/images/`. |
