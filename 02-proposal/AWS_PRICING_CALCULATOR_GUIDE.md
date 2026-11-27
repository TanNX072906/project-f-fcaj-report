# Hướng Dẫn Điền Nhanh AWS Pricing Calculator Trên Trình Duyệt (3 Phút) — Project F

> **Mục đích**: Giúp bạn tạo bảng dự toán chính thức trên [https://calculator.aws/](https://calculator.aws/) và xuất **Public Share Link** (`https://calculator.aws/#/estimate?id=...`) + file **PDF/CSV** đính kèm vào báo cáo **FCAJ Proposal & Workshop** mà không bị sai lệch đơn vị (`per second` / `millions`).

---

## Bước Khởi Đầu
1. Mở trình duyệt **Opera GX** truy cập: **https://calculator.aws/**
2. Bấm nút **Create estimate** (màu cam).

---

## Danh Sách 6 Dịch Vụ Chính Cần Thêm (Các Dịch Vụ Còn Lại Đều `\$0.00` Trong Free Tier)

> **Lưu ý vàng**: Luôn kiểm tra **ô đơn vị (Dropdown bên phải ô nhập số)** trước khi bấm *Save and add service*!

### 1. AWS Fargate *(Backend Spring Boot Container)*
- Tìm kiếm dịch vụ: `AWS Fargate` -> bấm **Configure**
- **Region**: `Asia Pacific (Singapore)` (`ap-southeast-1`)
- **Operating system**: `Linux` | **CPU Architecture**: `x86`
- **Number of tasks or pods**: nhập `1` -> chọn đơn vị **`per month`** *(hoặc nếu mặc định theo ngày/giờ: đặt `1` task chạy `730 hours/month` / `24 hours per day`)*
- **Average duration**: `730 hours` (hoặc toàn thời gian trong tháng)
- **Amount of vCPU allocated**: `0.25`
- **Amount of memory allocated**: `1` **`GB`**
- **Amount of ephemeral storage allocated**: `20` **`GB`** *(Mặc định miễn phí)*
- Kiểm tra dòng *Monthly cost* ở cuối trang: **~\$11.30 – \$14.10 / month** -> bấm **Save and view summary** -> bấm **Add service**.

---

### 2. Elastic Load Balancing *(Application Load Balancer)*
- Tìm kiếm dịch vụ: `Elastic Load Balancing` -> bấm **Configure**
- **Region**: `Asia Pacific (Singapore)`
- **Load balancer type**: chọn **`Application Load Balancer`**
- **Number of Application Load Balancers**: `1`
- Phần **Load Balancer Capacity Units (LCU)**:
  - *Processed bytes (EC2/IP targets)*: nhập `1` -> đổi đơn vị sang **`GB per month`** *(mặc định hay để `GB per hour`, nhớ đổi sang `GB per month`!)*
  - *Average number of new connections*: `1` `per second` (hoặc `0.1`)
  - *Average connection duration*: `30` `seconds`
  - *Average number of requests per second*: `1`
  - *Average number of rule evaluations per request*: `5`
- Kiểm tra dòng *Monthly cost*: **~\$18.40 – \$19.00 / month** -> bấm **Save and view summary** -> bấm **Add service**.

---

### 3. Amazon RDS for PostgreSQL *(Cơ sở dữ liệu chính)*
- Tìm kiếm dịch vụ: `Amazon RDS for PostgreSQL` -> bấm **Configure**
- **Region**: `Asia Pacific (Singapore)`
- **Nodes / Quantity**: `1`
- **Instance type**: gõ tìm **`db.t4g.micro`**
- **Utilization (On-Demand only)**: `100` `% Utilized/Month`
- **Deployment option**: chọn **`Single-AZ`** *(QUAN TRỌNG: mặc định Calculator hay chọn sẵn `Multi-AZ`, nhớ đổi về `Single-AZ`!)*
- **Pricing model**: `On-Demand`
- Phần **Storage**:
  - *Storage for each RDS instance*: `General Purpose SSD (gp2)` (hoặc `gp3`)
  - *Storage amount*: `20` **`GB`**
- Phần **Backup storage**: để `0` `GB` *(vì 20 GB backup đầu tiên đã miễn phí bằng dung lượng DB)*
- Kiểm tra dòng *Monthly cost*: **~\$16.17 – \$16.65 / month** -> bấm **Save and view summary** -> bấm **Add service**.

---

### 4. Amazon Simple Storage Service (S3) *(SPA Web + Media Pre-signed URL)*
- Tìm kiếm dịch vụ: `Amazon Simple Storage Service` (`S3`) -> bấm **Configure**
- **Region**: `Asia Pacific (Singapore)`
- Tích chọn **`S3 Standard`**:
  - *S3 Standard storage*: `20` **`GB per month`**
  - *PUT, COPY, POST, LIST requests to S3 Standard*: `10000`
  - *GET, SELECT, and all other requests from S3 Standard*: `50000`
- Kiểm tra dòng *Monthly cost*: **~\$0.57 / month** -> bấm **Save and view summary** -> bấm **Add service**.

---

### 5. Amazon CloudFront *(CDN Toàn Cầu)*
- Tìm kiếm dịch vụ: `Amazon CloudFront` -> bấm **Configure**
- Phần **Data transfer out to internet**:
  - Nhập `20` -> chọn đơn vị **`GB`** *(cẩn thận mặc định hay để `TB`!)* tại vùng **Asia / Singapore** (hoặc **India / Asia**).
- Phần **HTTPS requests**:
  - Nhập `20` nếu đơn vị là **`ten thousands (10,000)`**, hoặc `200000` nếu đơn vị là từng request.
- Kiểm tra dòng *Monthly cost*: **\$0.00 – \$2.00 / month** -> bấm **Save and view summary** -> bấm **Add service**.

---

### 6. AWS WAF *(Tường lửa Ứng dụng Web)*
- Tìm kiếm dịch vụ: `AWS WAF` -> bấm **Configure**
- **Number of Web Access Control Lists (Web ACLs) utilized**: `1` `per month`
- **Number of Rules added per Web ACL** *(tổng số rule + managed rule groups)*: `5` `per month`
- **Number of requests received**: nhập `0.2` (đơn vị **`million per month`**)
- Kiểm tra dòng *Monthly cost*: **~\$10.12 / month** -> bấm **Save and view summary**.

*(Tùy chọn cộng điểm: Bạn có thể bấm **Add service** thêm **Amazon Simple Email Service (SES)** với `2,000` outbound emails/tháng ≈ `\$0.20` và **Amazon Bedrock** tại `Asia Pacific (Sydney)` với Claude 3 Haiku `2M input / 0.5M output tokens` ≈ `\$1.13`).*

---

## Bước Cuối: Xuất Link Chia Sẻ & File PDF Đính Kèm Báo Cáo

1. Tại màn hình **My Estimate**, kiểm tra tổng chi phí hàng tháng nằm trong khoảng **\$56 – \$65 USD/month** (On-Demand).
2. Nhìn góc trên bên phải:
   - Bấm **Export** -> chọn **PDF** (lưu thành `budget_estimation.pdf` để nhúng vào thư mục `static/attachments/` trên Hugo).
   - Bấm nút **Share** (màu cam) -> bấm **Agree and continue** -> bấm **Copy public link** (có dạng `https://calculator.aws/#/estimate?id=...`).
3. **Gửi đường link `https://calculator.aws/#/estimate?id=...` đó vào khung chat này** để mình chèn tự động vào toàn bộ file Proposal & Workshop (cả Tiếng Việt & Tiếng Anh)!
