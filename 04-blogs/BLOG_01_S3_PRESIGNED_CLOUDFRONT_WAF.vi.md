# [Blog 01] Tối Ưu Hóa Tải Tệp Lớn & Phân Phối SPA An Toàn Với Amazon S3 Pre-signed URL, CloudFront OAC & AWS WAF

> **Nơi đăng tải**: Cộng đồng [AWS Study Group — First Cloud AI Journey](https://www.facebook.com/groups/awsstudygroupfcj)  
> **Link bài đăng Facebook**: `<Dán link bài đăng AWS Study Group sau khi đăng>`

---

## 1. Đặt Vấn Đề: Tại Sao Upload File Qua Backend Truyền Thống Dễ Gây Sập Container?

Khi xây dựng các ứng dụng quản lý thực tế — chẳng hạn nền tảng quản lý sự kiện **Project F** cần nhận hàng trăm hóa đơn chứng từ (`15 MB`) và ấn phẩm thiết kế sự kiện (`50 MB`) — mô hình truyền thống `Browser -> ALB -> Spring Boot Container -> Amazon S3` bộc lộ 3 nhược điểm chí mạng:
1. **Lãng phí gấp đôi băng thông và LCU trên Load Balancer**: Tệp nhị phân phải đi qua mạng 2 chặng (từ người dùng vào container rồi từ container đẩy ngược lên S3).
2. **Nguy cơ `OutOfMemoryError` trên cấu hình Fargate nhỏ**: Chỉ cần 10 người dùng tải đồng thời tệp `50 MB`, bộ đệm multipart dễ dàng làm tràn `1 GB RAM` của container.
3. **Khó mở rộng và lộ bề mặt tấn công nếu mở Public S3 Bucket**.

---

## 2. Giải Pháp Kiến Trúc Kết Hợp S3 Pre-signed URL + CloudFront OAC + AWS WAF

### 2.1. Giải Phóng 100% Băng Thông Tệp Với S3 Pre-signed URL & S3 Gateway Endpoint
Thay vì nhận luồng byte nhị phân, Backend Spring Boot sử dụng `S3Presigner` (AWS SDK for Java v2) để kiểm tra phân quyền RBAC, kích thước và định dạng MIME, sau đó ký một đường dẫn **Pre-signed PUT URL** có hiệu lực ngắn (`10 phút`):

```java
PutObjectRequest objectRequest = PutObjectRequest.builder()
        .bucket(bucketName)
        .key(objectKey)
        .contentType(mimeType)
        .build();

PutObjectPresignRequest presignRequest = PutObjectPresignRequest.builder()
        .signatureDuration(Duration.ofMinutes(10))
        .putObjectRequest(objectRequest)
        .build();
```

Trình duyệt dùng đường dẫn này gửi thẳng lệnh `HTTP PUT` lên bucket đóng kín `project-f-fcode` (bật đầy đủ 4 cờ **Block Public Access**). Các lệnh quản trị S3 từ Fargate đi nội bộ qua **S3 Gateway VPC Endpoint** hoàn toàn miễn phí.

### 2.2. Hợp Nhất Giao Diện SPA & REST API Sau CloudFront OAC + AWS WAF
- **Origin 1 (`/*`)**: Đọc gói tĩnh React 19 từ bucket riêng tư `project-f-fcode-web` thông qua **Origin Access Control (OAC)** kết hợp **CloudFront Function (`viewer-request`)** để điều hướng mượt mà cho React Router.
- **Origin 2 (`/api/*`)**: Chuyển tiếp động về ALB nội bộ mà chỉ mở cổng cho **CloudFront Managed Prefix List (`pl-31a34658`)**, loại bỏ hoàn toàn vấn đề CORS phức tạp lẫn tấn công đi vòng qua CDN.
- **Tinh chỉnh AWS WAF thực chiến**: Bên cạnh Rate-based Rule (`2,000 req/5m/IP`) và `SQLiRuleSet`, chúng tôi cấu hình `RuleActionOverrides` chuyển riêng `SizeRestrictions_BODY` trong `CommonRuleSet` sang `Count` để các API nhập dữ liệu khảo sát JSON lớn không bị chặn nhầm `403`, trong khi vẫn chặn tuyệt đối XSS/RCE.

---

## 3. Kết Quả Thực Tế Đạt Được
- **Băng thông upload qua ECS Fargate giảm về `0 MB`**, giúp container `0.25 vCPU / 1 GB RAM` duy trì mức RAM ổn định `< 55%`.
- Kết hợp **S3 Lifecycle Policy** tự động đẩy ấn phẩm mùa sự kiện cũ sang `Standard-IA` sau 30 ngày và `Glacier` sau 90 ngày, giảm tới **80% chi phí lưu trữ dài hạn**.
