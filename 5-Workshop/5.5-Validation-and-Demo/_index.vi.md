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
   - Tại tab **`Tasks`**, kiểm tra task ở trạng thái **`Running`**. Nếu có container health check, kiểm tra thêm cột **Health status**. Ảnh dưới đây chụp tab `Services`, cho thấy service `Active`, launch type `Fargate` và `1/1 Tasks running`; sức khỏe target được đối chiếu riêng ở ALB.
2. Mở dịch vụ **`EC2` → `Target Groups` → `project-f-backend-ecs`**:
   - Tại tab **`Targets`**, xác nhận IP của container Fargate ở cổng `8080` đang hiển thị trạng thái màu xanh **`Healthy`**.
3. Mở trình duyệt web và truy cập các đường dẫn qua tên miền HTTPS của CloudFront (`https://<cloudfront-domain-cua-ban>`):
   - **`https://<cloudfront-domain-cua-ban>/`**: Giao diện trang đăng nhập **Project F** hiển thị.
   - **`https://<cloudfront-domain-cua-ban>/api/v3/api-docs`** (hoặc `/api/swagger-ui/index.html`): Trả về tài liệu đặc tả OpenAPI của Backend Spring Boot.
   - *(Kiểm chứng bảo mật Security Group)*: Nếu bạn thử mở trực tiếp `http://<alb-dns-name>/api/v3/api-docs` trên trình duyệt, kết nối sẽ bị chặn (**Timed out**) vì `alb-sg` chỉ nhận lưu lượng đi qua CloudFront.

![ECS cluster có service Active chạy trên Fargate với 1/1 task Running](../../images/5-Workshop/5.5-Validation-and-Demo/01-ecs-running.png)

*(Hình 5.5.1a: Cluster `project-f-cluster` có một service Active và một task Running. Ảnh không hiển thị container Health status.)*

![ALB Target Group có một IP target Healthy ở cổng 8080](../../images/5-Workshop/5.5-Validation-and-Demo/02-target-healthy.png)

*(Hình 5.5.1b: Target Group `project-f-backend-ecs` dùng target type IP, HTTP:8080, có 1 target Healthy và 0 target Unhealthy.)*

![Trang đăng nhập Project F qua tên miền CloudFront](../../images/5-Workshop/5.5-Validation-and-Demo/03-cloudfront-login.png)

*(Hình 5.5.1c: Trang `/login` tải qua tên miền HTTPS CloudFront. Email đã được che.)*

![Danh sách sự kiện Project F sau khi đăng nhập](../../images/5-Workshop/5.5-Validation-and-Demo/04-events-admin.png)

*(Hình 5.5.1d: Giao diện danh sách sự kiện sau đăng nhập bằng tài khoản có nhãn Phó chủ nhiệm CLB.)*

---

## Bước 2: Kịch bản Demo 5 tính năng cốt lõi trên giao diện Web

Bạn mở trang web `https://<cloudfront-domain-cua-ban>` và thực hiện lần lượt 5 bước demo dưới đây:

| STT | Thao tác thực hiện trên giao diện | Kết quả mong đợi & Minh chứng kỹ thuật |
|---|---|---|
| **1** | **Cấp tài khoản thành viên (Cognito + SES)**: Đăng nhập tài khoản quản trị → **Thành viên → Thêm thành viên** → nhập thông tin → bấm **`Lưu thành viên`** theo giao diện thực tế. | Kiểm tra email cấp tài khoản đã nhận. Để đối chiếu đầy đủ Cognito và RDS, kiểm tra thêm user tương ứng trên User Pool và liên kết `auth_user_id` trong bảng `club_members`; ảnh email riêng lẻ chưa chứng minh hai thao tác này. |
| **2** | **Đăng nhập và kiểm tra phân quyền**: Đăng xuất và đăng nhập lại bằng email + mật khẩu vừa nhận trong hộp thư Gmail. | API `POST /api/v1/auth/login` xác thực qua Cognito, trả về JWT Token và mở trang **Chuỗi sự kiện / Sự kiện của CLB**. |
| **3** | **Upload tài liệu trực tiếp lên S3 qua Pre-signed URL**: Mở sự kiện → **Tài liệu & Ấn phẩm → Tài liệu kế hoạch → Tải lên tài liệu mới** → chọn file demo nhỏ hơn 5MB và bấm **Lưu tài liệu** (mở sẵn `F12 → Network`). | Đối chiếu request xin URL → upload file → tạo metadata. Ảnh Network bên dưới cho thấy `presigned-upload` trả 200, request file trả 200 và `documents` trả 201; cần mở Method và host của request file để chứng minh đầy đủ `PUT` trực tiếp đến S3. |
| **4** | **Kiểm tra SPA Deep-Link Routing (`project-f-spa-rewrite`)**: Đang ở trang chi tiết một sự kiện hoặc danh sách thành viên, bạn bấm phím **`F5` (Reload)** trình duyệt. | Hàm CloudFront Function `project-f-spa-rewrite` tự động trả về `index.html` giúp trang web tải lại mượt mà không bị lỗi `403/404`, trong khi các request `/api/*` vẫn giữ nguyên mã HTTP chuẩn. |
| **5** | **Tổng hợp báo cáo khảo sát sau sự kiện bằng AI (Amazon Bedrock)**: Mở **Kho tri thức → Khảo sát & Feedback** của sự kiện có dữ liệu khảo sát → tạo báo cáo, hoặc **Phân tích lại / Cập nhật báo cáo** nếu đã có bản lưu. | Đối chiếu kết quả và thời điểm cập nhật báo cáo; kiểm tra log của backend để xác minh lời gọi Bedrock (`ap-southeast-2`) và kiểm tra snapshot trên RDS khi cần. Ảnh FAQ bên dưới chưa phải minh chứng báo cáo khảo sát AI. |

### 2.1. Thêm thành viên và nhận email cấp tài khoản

![Biểu mẫu thêm thành viên với nút Lưu thành viên](../../images/5-Workshop/5.5-Validation-and-Demo/05-member-form.png)

*(Hình 5.5.2a: Biểu mẫu thực tế dùng nút `Lưu thành viên`; MSSV, email và số điện thoại đã được che.)*

![Email thông tin tài khoản Project F đã che thông tin đăng nhập](../../images/5-Workshop/5.5-Validation-and-Demo/06-account-email.png)

*(Hình 5.5.2b: Email thông báo tài khoản đã được khởi tạo. Email đăng nhập và mật khẩu đã được che kín.)*

### 2.2. Đăng nhập bằng tài khoản được cấp

![Trang đăng nhập tài khoản thành viên đã che email](../../images/5-Workshop/5.5-Validation-and-Demo/07-member-login.png)

![Trang sự kiện sau đăng nhập với nhãn Thành viên CLB](../../images/5-Workshop/5.5-Validation-and-Demo/08-member-events.png)

*(Hình 5.5.2c–d: Màn hình đăng nhập và kết quả sau đăng nhập với nhãn Thành viên CLB. Nhãn giao diện chưa thay thế kiểm thử phân quyền API.)*

### 2.3. Upload tài liệu và đối chiếu request

![Danh sách ba tài liệu trước khi upload file demo](../../images/5-Workshop/5.5-Validation-and-Demo/09-documents-before.png)

*(Hình 5.5.2e: Mùa Hackathon 2026 có 3 tài liệu kế hoạch trước thao tác demo.)*

![Chọn tài liệu demo trong biểu mẫu upload và mở Network](../../images/5-Workshop/5.5-Validation-and-Demo/10-upload-form.png)

*(Hình 5.5.2f: Đã chọn file demo 15KB, tiêu đề `Kế hoạch hackathon 2026`, phiên bản `1.3`; Network đang ghi nhận request trước khi bấm Lưu tài liệu. Giao diện hiển thị giới hạn 50MB; file demo nhỏ hơn 5MB theo kịch bản.)*

![Các request upload và tạo tài liệu trả về thành công](../../images/5-Workshop/5.5-Validation-and-Demo/11-upload-network.png)

*(Hình 5.5.2g: `presigned-upload` trả 200, preflight và request file trả 200, request `documents` tạo mới trả 201 và request tải danh sách trả 200. Ảnh chưa hiển thị cột Method hoặc host S3.)*

![Danh sách bốn tài liệu sau upload với bản v1.3 mới](../../images/5-Workshop/5.5-Validation-and-Demo/12-documents-after.png)

*(Hình 5.5.2h: Tổng tài liệu tăng lên 4; tài liệu `Kế hoạch hackathon 2026` phiên bản `v1.3` xuất hiện với trạng thái Chờ duyệt.)*

![Request POST xin URL upload trả về 200 qua CloudFront](../../images/5-Workshop/5.5-Validation-and-Demo/23-presigned-api-headers.png)

*(Hình 5.5.2j: Request đang chọn là `/api/v1/storage/presigned-upload`, Method POST, Status 200 OK, đi qua tên miền CloudFront. Đây là API xin URL, không phải request PUT file tới S3. Ảnh ghi nhận một lần upload bổ sung, khi tổng tài liệu đã tăng lên 5, khác lần demo 3 → 4 tài liệu ở trên.)*

![Trình duyệt PUT file trực tiếp tới Amazon S3 và nhận 200 OK](../../images/5-Workshop/5.5-Validation-and-Demo/24-s3-put-success.png)

*(Hình 5.5.2j-2: Request file có host `project-f-fcode.s3.ap-southeast-1.amazonaws.com`, Method PUT và Status 200 OK, xác nhận upload trực tiếp từ trình duyệt tới S3. Toàn bộ phần URL xuống dòng chứa tham số ký sẵn, token và chữ ký đã được che; host S3, method và status vẫn hiển thị.)*

### 2.4. Kho tri thức

![Kho tri thức Hackathon 2026 có hai câu hỏi FAQ](../../images/5-Workshop/5.5-Validation-and-Demo/13-knowledge-faq.png)

*(Hình 5.5.2i: Tab FAQ có 2 câu hỏi; tab Khảo sát & Feedback của mùa 2026 đang có 0 phản hồi. Đây là minh họa kho tri thức, chưa phải kết quả gọi AI.)*

### 2.5. Tải lại deep link qua CloudFront

![Deep link tài liệu tải thành công với document và API trả về 200](../../images/5-Workshop/5.5-Validation-and-Demo/20-deep-link-reload.png)

*(Hình 5.5.2k: Thanh địa chỉ giữ đường dẫn `/events/00000000-0000-4000-c000-000000000002/documents`. Network ghi nhận request `documents` loại document trả 200 và các request XHR tải tài liệu, ấn phẩm, sự kiện, vai trò đều trả 200; giao diện vẫn hiển thị 4 tài liệu. Ảnh ghi nhận kết quả tải lại đường dẫn sâu, không hiển thị trực tiếp code hoặc association của CloudFront Function.)*

### 2.6. Báo cáo khảo sát AI và dữ liệu đầu vào

Chuyển sang mùa **F-Code Hackathon 2025: Code for Green**, chọn **Kho tri thức → Khảo sát & Feedback** để xem báo cáo và dữ liệu khảo sát.

![Báo cáo phân tích AI đã lưu cho Hackathon 2025](../../images/5-Workshop/5.5-Validation-and-Demo/21-ai-report-snapshot.png)

*(Hình 5.5.2l: Báo cáo đã lưu có thời điểm cập nhật 17:37:13 ngày 28/11/2026, gồm tóm tắt, điểm mạnh, hạn chế và khuyến nghị theo ban. Cảnh báo màu vàng cho biết có phản hồi mới từ lần phân tích trước; ảnh này chưa chứng minh một lần gọi Bedrock mới. Các tỷ lệ sắc thái 85%/10%/5% là nội dung báo cáo đang hiển thị, không phải tỷ lệ đếm trực tiếp người trả lời trong bộ 2 phiếu.)*

![Thống kê hai phản hồi khảo sát có điểm trung bình 4,5 trên 5](../../images/5-Workshop/5.5-Validation-and-Demo/22-feedback-data.png)

*(Hình 5.5.2m: Dữ liệu mẫu có 2 phản hồi từ 2 đợt import: người tham dự 5/5 và BTC 4/5, trung bình 4,5/5. Ảnh thể hiện nguồn khảo sát và phản hồi chi tiết để đối chiếu với báo cáo.)*

Ảnh POST ở hình 5.5.2j và ảnh PUT ở hình 5.5.2j-2 phân biệt hai bước: backend cấp URL ký sẵn, sau đó trình duyệt gửi file trực tiếp đến S3. Ảnh Network tổng quan ở hình 5.5.2g bổ sung kết quả tạo metadata `documents` trả 201.

---

## Bước 3: Thiết lập Giám sát và Cảnh báo tự động (SNS + CloudWatch Alarms + CloudTrail)

Để cấu hình thông báo khi số lỗi `5xx` do ALB phát sinh đạt ngưỡng và lưu vết kiểm toán, bạn thực hiện trên AWS Console. Bộ ảnh dưới đây ghi nhận cấu hình tại thời điểm chụp, chưa phải thử nghiệm gửi cảnh báo đầu cuối.

### 3.1. Tạo Amazon SNS Topic để nhận Email cảnh báo

1. Trên thanh tìm kiếm **AWS Console** (Region **`ap-southeast-1`**), bạn gõ **`SNS`** và mở **Simple Notification Service**.
2. Ở menu bên trái, chọn **`Topics`** → bấm **`Create topic`**:
   - **Type**: Chọn **`Standard`**.
   - **Name**: Điền `project-f-ops-alerts` → bấm **`Create topic`**.
3. Ngay trong trang chi tiết của topic `project-f-ops-alerts`, bạn bấm nút **`Create subscription`**:
   - **Protocol**: Chọn **`Email`**.
   - **Endpoint**: Nhập địa chỉ email cá nhân của bạn → bấm **`Create subscription`**.
4. Mở hộp thư email của bạn và bấm vào link **`Confirm subscription`** để trạng thái chuyển sang **`Confirmed`**.

![SNS Standard topic có email subscription Confirmed](../../images/5-Workshop/5.5-Validation-and-Demo/14-sns-confirmed.png)

*(Hình 5.5.3a: Topic `project-f-ops-alerts` có type Standard và một subscription EMAIL ở trạng thái Confirmed. Email, subscription ID và định danh tài khoản đã được che.)*

### 3.2. Tạo CloudWatch Alarm cảnh báo lỗi ALB 5xx

1. Mở dịch vụ **`CloudWatch`** → ở menu bên trái chọn **`Alarms` → `All alarms`** → bấm nút **`Create alarm`**.
2. Bấm **`Select metric`** → chọn **`ApplicationELB` → `Per AppELB Metrics`** → tích chọn chỉ số **`HTTPCode_ELB_5XX_Count`** của `project-f-alb` → bấm **`Select metric`**:
   - **Statistic**: Chọn **`Sum`**, **Period**: Chọn **`5 minutes`**.
   - **Conditions**: Chọn **`Static`**, **`Greater/Equal` (`>=`)**, và điền ngưỡng **`5`** → bấm **`Next`**.
3. Tại mục **Notification**:
   - Chọn **`In alarm`** → chọn **`Select an existing SNS topic`** → chọn **`project-f-ops-alerts`** → bấm **`Next`**.
4. Đặt **Alarm name** là `project-f-alb-5xx-errors` → bấm **`Next`** → **`Create alarm`**.

![Tổng quan alarm ALB 5xx đang ở trạng thái OK](../../images/5-Workshop/5.5-Validation-and-Demo/15-alarm-overview.png)

*(Hình 5.5.3b: Alarm đang chọn là `project-f-alb-5xx-errors`, trạng thái OK. Một alarm TargetTracking khác ở cột trái đang In alarm; đây không phải trạng thái của alarm ALB 5xx đang xem. Vùng đồ thị chưa thể hiện điểm dữ liệu metric.)*

![Chi tiết metric, ngưỡng và chu kỳ của alarm ALB 5xx](../../images/5-Workshop/5.5-Validation-and-Demo/16-alarm-details.png)

*(Hình 5.5.3c: Namespace `AWS/ApplicationELB`, metric `HTTPCode_ELB_5XX_Count`, statistic Sum, period 5 minutes, ngưỡng ≥5 với 1/1 datapoint; Actions enabled. Missing data được xử lý là good/not breaching, nên trạng thái OK không tự chứng minh đã có request hoặc giá trị metric bằng 0.)*

![Alarm có action gửi thông báo tới SNS khi chuyển sang In alarm](../../images/5-Workshop/5.5-Validation-and-Demo/17-alarm-sns-action.png)

*(Hình 5.5.3d: Tab Actions cấu hình Notification gửi tới `project-f-ops-alerts` khi alarm chuyển sang In alarm. Ảnh xác nhận cấu hình action, chưa xác nhận email cảnh báo thực tế đã được gửi hoặc nhận.)*

### 3.3. Bật AWS CloudTrail ghi nhật ký kiểm toán tài khoản (Tùy chọn)

1. Mở dịch vụ **`CloudTrail`** trên AWS Console → chọn **`Trails`** ở menu bên trái → bấm **`Create trail`**.
2. Tại bước **Choose trail attributes**:
   - **Trail name**: Điền `project-f-audit-trail`
   - **Storage location**: Chọn **`Create new S3 bucket`** (ví dụ: `project-f-cloudtrail-<ten-ban>`).
   - Bỏ tích *Log file SSE-KMS encryption* (dùng mã hóa SSE-S3 mặc định để không tốn phí KMS key) → bấm **`Next`**.
3. Giữ tích **`Management events`** → bấm **`Next`** → **`Create trail`**.

![CloudTrail project-f-audit-trail đang Logging và đã giao log](../../images/5-Workshop/5.5-Validation-and-Demo/18-cloudtrail-logging.png)

*(Hình 5.5.3e: Trail `project-f-audit-trail` đang Logging, Multi-region trail = Yes và có thời điểm Last log file delivered. Log file validation và Recursive logging đang Enabled; SNS notification delivery đang Disabled.)*

![Thiết lập CloudTrail dùng bucket S3 hiện có](../../images/5-Workshop/5.5-Validation-and-Demo/19-cloudtrail-settings.png)

*(Hình 5.5.3f: Biểu mẫu Edit chọn Use existing S3 bucket, không bật Log file SSE-KMS encryption, bật Log file validation và Recursive logging. ARN và đường dẫn bucket có Account ID đã được che.)*

Trong ảnh triển khai thực tế, trail sử dụng bucket S3 đã có thay vì tạo bucket mới như lựa chọn hướng dẫn phía trên. Hai ảnh chưa hiển thị event selectors; nếu cần chứng minh Management events đã bật, bổ sung ảnh mục đó. Không dùng các ảnh này để kết luận S3 object-level Data events đã được cấu hình.
