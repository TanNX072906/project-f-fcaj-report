---
title: "Kiểm chứng, giám sát và demo"
weight: 5
chapter: false
pre: "<b>5.5. </b>"
---

Sau khi workflow GitHub Actions ở mục `5.4.4` báo dấu tích xanh thành công, chúng ta sẽ kiểm tra trạng thái sức khỏe của hệ thống trên AWS Console, trải nghiệm kịch bản nghiệp vụ thực tế của **Project F** trên trình duyệt, và thiết lập hệ thống cảnh báo vận hành (**CloudWatch Alarms + Amazon SNS + AWS CloudTrail**).

---

## Bước 1: Kiểm tra trạng thái Healthy của ECS Fargate và ALB Target Group

1. Trên **AWS Management Console** (Region **`ap-southeast-1`**), bạn mở dịch vụ **`ECS` → `Clusters` → `project-f-cluster` → `project-f-backend-service`**:
   - Tại tab **`Tasks`**, xác nhận có `1` task đang ở trạng thái **`Running`** và cột **Health status** hiển thị **`Healthy`**.
2. Mở dịch vụ **`EC2` → `Target Groups` → `project-f-backend-ecs`**:
   - Tại tab **`Targets`**, xác nhận IP của container Fargate ở cổng `8080` đang hiển thị trạng thái màu xanh **`Healthy`**.
3. Mở trình duyệt web và truy cập các đường dẫn qua tên miền HTTPS của CloudFront (`https://<cloudfront-domain-cua-ban>`):
   - **`https://<cloudfront-domain-cua-ban>/`**: Giao diện trang đăng nhập **Project F** hiển thị.
   - **`https://<cloudfront-domain-cua-ban>/api/v3/api-docs`** (hoặc `/api/swagger-ui/index.html`): Trả về tài liệu đặc tả OpenAPI của Backend Spring Boot.
   - *(Kiểm chứng bảo mật Security Group)*: Nếu bạn thử mở trực tiếp `http://<alb-dns-name>/api/v3/api-docs` trên trình duyệt, kết nối sẽ bị chặn (**Timed out**) vì `alb-sg` chỉ nhận lưu lượng đi qua CloudFront.

<!-- Screenshot: Kiểm tra Target Group Healthy và giao diện Project F trên CloudFront HTTPS (/images/5-Workshop/5.5-Validation-and-Demo/01-verify-alb-healthy-and-cloudfront-ui.png) -->
*(Hình 5.5.1: Xác nhận Target trong `project-f-backend-ecs` ở trạng thái `Healthy` và mở giao diện Project F qua tên miền HTTPS của CloudFront)*

---

## Bước 2: Kịch bản Demo 5 tính năng cốt lõi trên giao diện Web

Bạn mở trang web `https://<cloudfront-domain-cua-ban>` và thực hiện lần lượt 5 bước demo dưới đây:

| STT | Thao tác thực hiện trên giao diện | Kết quả mong đợi & Minh chứng kỹ thuật |
|---|---|---|
| **1** | **Cấp tài khoản thành viên (Cognito + SES)**: Đăng nhập tài khoản quản trị mẫu → vào mục **Thành viên** → bấm **Thêm thành viên** (hoặc chọn 1 thành viên) và bấm nút **`Cấp tài khoản & gửi email`**. | Backend tự động tạo user trên **Amazon Cognito User Pool**, gửi email chứa mật khẩu tạm thời qua **Amazon SES** về hộp thư Gmail của bạn và liên kết `auth_user_id` trong bảng `club_members` trên RDS. |
| **2** | **Đăng nhập và kiểm tra phân quyền**: Đăng xuất và đăng nhập lại bằng email + mật khẩu vừa nhận trong hộp thư Gmail. | API `POST /api/v1/auth/login` xác thực qua Cognito, trả về JWT Token và mở trang **Chuỗi sự kiện / Sự kiện của CLB**. |
| **3** | **Upload hóa đơn / tài liệu trực tiếp lên S3 qua Pre-signed URL**: Mở 1 sự kiện → vào tab **Tài liệu** (hoặc **Chi tiêu & Hóa đơn**) → chọn 1 file PDF dưới 5MB để tải lên (mở sẵn `F12 → Network`). | Trong tab `Network`, bạn thấy 3 bước tách biệt: `(1)` Gọi API lấy Pre-signed URL → `(2)` Trình duyệt `PUT` thẳng file nhị phân lên `project-f-fcode-<ten-ban>.s3.ap-southeast-1.amazonaws.com` (`200 OK`) → `(3)` Backend lưu metadata vào RDS. |
| **4** | **Kiểm tra SPA Deep-Link Routing (`project-f-spa-rewrite`)**: Đang ở trang chi tiết một sự kiện hoặc danh sách thành viên, bạn bấm phím **`F5` (Reload)** trình duyệt. | Hàm CloudFront Function `project-f-spa-rewrite` tự động trả về `index.html` giúp trang web tải lại mượt mà không bị lỗi `403/404`, trong khi các request `/api/*` vẫn giữ nguyên mã HTTP chuẩn. |
| **5** | **Tổng hợp báo cáo khảo sát sau sự kiện bằng AI (Amazon Bedrock)**: Mở tab **Khảo sát & Phản hồi** của một sự kiện đã có dữ liệu khảo sát → bấm nút **`Tổng hợp báo cáo AI`**. | Backend gọi `AiModelRouter` sang **Amazon Bedrock (`ap-southeast-2`)** để sinh báo cáo phân tích điểm mạnh, hạn chế và đề xuất cải tiến, sau đó lưu Snapshot vào bảng `event_feedback_ai_reports` trên RDS. |

<!-- Screenshot: Minh chứng luồng Upload S3 Pre-signed URL và cấp tài khoản Cognito + SES trên giao diện Project F (/images/5-Workshop/5.5-Validation-and-Demo/02-demo-presigned-upload-and-cognito-ses.png) -->
*(Hình 5.5.2: Minh chứng tab Network khi trình duyệt `PUT` file trực tiếp lên Amazon S3 qua Pre-signed URL và email cấp tài khoản gửi từ Amazon SES)*

---

## Bước 3: Thiết lập Giám sát và Cảnh báo tự động (SNS + CloudWatch Alarms + CloudTrail)

Để nhận thông báo email ngay lập tức khi hệ thống có lỗi `5xx` hoặc quá tải CPU, cũng như lưu vết kiểm toán bảo mật, bạn thực hiện trên AWS Console:

### 3.1. Tạo Amazon SNS Topic để nhận Email cảnh báo

1. Trên thanh tìm kiếm **AWS Console** (Region **`ap-southeast-1`**), bạn gõ **`SNS`** và mở **Simple Notification Service**.
2. Ở menu bên trái, chọn **`Topics`** → bấm **`Create topic`**:
   - **Type**: Chọn **`Standard`**.
   - **Name**: Điền `project-f-ops-alerts` → bấm **`Create topic`**.
3. Ngay trong trang chi tiết của topic `project-f-ops-alerts`, bạn bấm nút **`Create subscription`**:
   - **Protocol**: Chọn **`Email`**.
   - **Endpoint**: Nhập địa chỉ email cá nhân của bạn → bấm **`Create subscription`**.
4. Mở hộp thư email của bạn và bấm vào link **`Confirm subscription`** để trạng thái chuyển sang **`Confirmed`**.

### 3.2. Tạo CloudWatch Alarm cảnh báo lỗi ALB 5xx và CPU cao

1. Mở dịch vụ **`CloudWatch`** → ở menu bên trái chọn **`Alarms` → `All alarms`** → bấm nút **`Create alarm`**.
2. Bấm **`Select metric`** → chọn **`ApplicationELB` → `Per AppELB Metrics`** → tích chọn chỉ số **`HTTPCode_ELB_5XX_Count`** của `project-f-alb` → bấm **`Select metric`**:
   - **Statistic**: Chọn **`Sum`**, **Period**: Chọn **`5 minutes`**.
   - **Conditions**: Chọn **`Static`**, **`Greater/Equal` (`>=`)**, và điền ngưỡng **`5`** → bấm **`Next`**.
3. Tại mục **Notification**:
   - Chọn **`In alarm`** → chọn **`Select an existing SNS topic`** → chọn **`project-f-ops-alerts`** → bấm **`Next`**.
4. Đặt **Alarm name** là `project-f-alb-5xx-errors` → bấm **`Next`** → **`Create alarm`**.

<!-- Screenshot: Tạo CloudWatch Alarm project-f-alb-5xx-errors kết nối với SNS Topic nhận email cảnh báo (/images/5-Workshop/5.5-Validation-and-Demo/03-cloudwatch-alarm-and-sns.png) -->
*(Hình 5.5.3: Thiết lập CloudWatch Alarm `project-f-alb-5xx-errors` gửi cảnh báo qua SNS Topic `project-f-ops-alerts`)*

### 3.3. Bật AWS CloudTrail ghi nhật ký kiểm toán tài khoản (Tùy chọn)

1. Mở dịch vụ **`CloudTrail`** trên AWS Console → chọn **`Trails`** ở menu bên trái → bấm **`Create trail`**.
2. Tại bước **Choose trail attributes**:
   - **Trail name**: Điền `project-f-audit-trail`
   - **Storage location**: Chọn **`Create new S3 bucket`** (ví dụ: `project-f-cloudtrail-<ten-ban>`).
   - Bỏ tích *Log file SSE-KMS encryption* (dùng mã hóa SSE-S3 mặc định để không tốn phí KMS key) → bấm **`Next`**.
3. Giữ tích **`Management events`** → bấm **`Next`** → **`Create trail`**.
