---
title: "Amazon S3 và cấu hình Pre-signed URL"
weight: 1
chapter: false
pre: "<b>5.4.1. </b>"
---

Trong bước này, chúng ta sẽ tạo 2 bucket **Amazon S3** tại Region **Singapore (`ap-southeast-1`)**:
- **Bucket 1 (`project-f-fcode-web-<ten-ban>`)**: Chứa mã nguồn tĩnh của giao diện React SPA (sẽ chỉ cho phép CloudFront đọc qua OAC ở mục `5.4.4`).
- **Bucket 2 (`project-f-fcode-<ten-ban>`)**: Chứa tệp đính kèm nghiệp vụ (hóa đơn PDF/ảnh, tài liệu kế hoạch, ấn phẩm truyền thông) được trình duyệt tải lên/tải xuống trực tiếp qua **S3 Pre-signed URL**.

*(Lưu ý: Tên bucket S3 là duy nhất trên toàn cầu, nên bạn hãy gắn thêm hậu tố tên viết tắt hoặc số ngẫu nhiên của bạn vào sau tên bucket, ví dụ: `project-f-fcode-web-tan01` và `project-f-fcode-tan01`).*

---

## Bước 1: Tạo 2 S3 Buckets ở chế độ Private hoàn toàn

1. Trên thanh tìm kiếm **AWS Management Console** (Region **`Asia Pacific (Singapore) ap-southeast-1`**), bạn gõ **`S3`** và mở dịch vụ **Amazon S3**.
![Tìm kiếm S3](../../../images/5-Workshop/5.4-deploy/4.1.1-s3-search.png)
2. Bấm nút màu cam **`Create bucket`**:
   - **Bucket type**: Chọn **`General purpose`**.
   - **Bucket name**: Điền tên bucket giao diện web của bạn (ví dụ: `project-f-fcode-web-<ten-ban>`).
   - **Object Ownership**: Giữ mặc định **`ACLs disabled (recommended)`** (*Bucket owner enforced*).
   - **Block Public Access settings for this bucket**: Giữ tích chọn **`Block all public access`** *(tuyệt đối không mở public bucket)*.
   - **Bucket Versioning**: Chọn **`Disable`**.
   - **Default encryption**: Giữ mặc định **`Server-side encryption with Amazon S3 managed keys (SSE-S3)`**.
   - Kéo xuống cuối trang và bấm nút **`Create bucket`**.
   ![Tạo bucket](../../../images/5-Workshop/5.4-deploy/4.1.2-create-bucket.png)
   ![Cấu hình bucket-1](../../../images/5-Workshop/5.4-deploy/4.1.2.1-setting-bucket.png)
   ![Cấu hình bucket-2](../../../images/5-Workshop/5.4-deploy/4.1.2.2-setting-bucket.png)
   ![Cấu hình bucket-3](../../../images/5-Workshop/5.4-deploy/4.1.2.3-setting-bucket.png)

3. Bạn bấm **`Create bucket`** thêm một lần nữa và làm y hệt các thiết lập trên để tạo bucket thứ hai cho tệp đính kèm nghiệp vụ: **`project-f-fcode-<ten-ban>`**.

![Tạo 2 S3 Buckets với chế độ Block all public access và ACLs disabled](../../../images/5-Workshop/5.4-deploy/4.1.2.4-result.png)
*(Hình 5.4.1: Khởi tạo 2 bucket `project-f-fcode-web-<ten-ban>` và `project-f-fcode-<ten-ban>` với `Block all public access` được bật)*

---

## Bước 2: Cấu hình CORS cho Bucket tệp nghiệp vụ (`project-f-fcode-<ten-ban>`)

Để trình duyệt của người dùng có thể thực hiện lệnh `PUT` đẩy thẳng file PDF/hình ảnh từ giao diện Web lên bucket `project-f-fcode-<ten-ban>` bằng **Pre-signed URL**, chúng ta cần cấu hình **CORS** trên bucket này:

1. Tại danh sách **General purpose buckets**, bạn bấm vào tên bucket tệp nghiệp vụ **`project-f-fcode-<ten-ban>`**.
2. Chuyển sang tab **`Permissions`** → kéo xuống cuối trang tìm mục **Cross-origin resource sharing (CORS)** và bấm nút **`Edit`**.
3. Dán đoạn cấu hình JSON dưới đây vào khung soạn thảo rồi bấm **`Save changes`**:
   *(Ở bước này chúng ta để `"https://*.cloudfront.net"` để khớp ngay với tên miền CloudFront sẽ tạo ở mục `5.4.4`; sau khi có tên miền CloudFront cụ thể, bạn có thể thay bằng đúng domain CloudFront của bạn)*:

```json
[
  {
    "AllowedHeaders": [
      "Content-Type",
      "Content-Length",
      "Content-Disposition",
      "x-amz-*"
    ],
    "AllowedMethods": [
      "GET",
      "PUT",
      "HEAD"
    ],
    "AllowedOrigins": [
      "https://*.cloudfront.net",
      "http://localhost:5173"
    ],
    "ExposeHeaders": [
      "ETag",
      "x-amz-request-id"
    ],
    "MaxAgeSeconds": 3600
  }
]
```

![Cấu hình CORS trên bucket project-f-fcode cho phép trình duyệt PUT/GET qua Pre-signed URL](../../../images/5-Workshop/5.4-deploy/4.1.3.1-cors.png)
![Cấu hình CORS trên bucket project-f-fcode cho phép trình duyệt PUT/GET qua Pre-signed URL](../../../images/5-Workshop/5.4-deploy/4.1.3.2-cors.png)
![Cấu hình CORS trên bucket project-f-fcode cho phép trình duyệt PUT/GET qua Pre-signed URL](../../../images/5-Workshop/5.4-deploy/4.1.3.3-cors.png)
*(Hình 5.4.2: Dán cấu hình JSON vào mục `Cross-origin resource sharing (CORS)` của bucket tệp nghiệp vụ và bấm `Save changes`)*

---

## Bước 3: Thiết lập S3 Lifecycle Rule để tự động tối ưu chi phí lưu trữ

Để các hóa đơn, tài liệu của những mùa sự kiện cũ tự động chuyển sang tầng lưu trữ lạnh giá rẻ và tự động dọn dẹp các phiên upload dở dang, bạn thiết lập **Lifecycle Rule** trên cùng bucket **`project-f-fcode-<ten-ban>`**:

1. Trong giao diện bucket **`project-f-fcode-<ten-ban>`**, bạn chuyển sang tab **`Management`**.
2. Tại mục **Lifecycle rules**, bấm nút **`Create lifecycle rule`**:
   - **Lifecycle rule name**: Điền `project-f-seasonal-storage-tiering`
   - **Choose a rule scope**: Chọn **`Apply to all objects in the bucket`** → tích vào ô xác nhận **`I acknowledge that this rule will apply to all objects in the bucket`**.
   - Tại mục **Lifecycle rule actions**, bạn tích chọn 2 ô:
     - **`Transition current versions of objects between storage classes`**:
       - Dòng 1: Chọn **`Standard-IA`** và điền **`30`** ở ô *Days after object creation*.
       - Bấm **`Add transition`** → Dòng 2: Chọn **`Glacier Instant Retrieval`** (hoặc *Glacier Flexible Retrieval*) và điền **`90`** ở ô *Days after object creation*.
     - **`Delete expired object delete markers or incomplete multipart uploads`**:
       - Tích chọn **`Delete incomplete multipart uploads`** và điền **`7`** ngày.
3. Bấm nút **`Create rule`** để hoàn tất.

![Tạo S3 Lifecycle Rule chuyển lớp lưu trữ sau 30/90 ngày và xóa multipart upload dở dang sau 7 ngày](../../../images/5-Workshop/5.4-deploy/4.1.4.1-lifecycle.png)
![Tạo S3 Lifecycle Rule chuyển lớp lưu trữ sau 30/90 ngày và xóa multipart upload dở dang sau 7 ngày](../../../images/5-Workshop/5.4-deploy/4.1.4.2-lifecycle.png)
![Tạo S3 Lifecycle Rule chuyển lớp lưu trữ sau 30/90 ngày và xóa multipart upload dở dang sau 7 ngày](../../../images/5-Workshop/5.4-deploy/4.1.4.3-lifecycle.png)
*(Hình 5.4.3: Thiết lập Lifecycle Rule `project-f-seasonal-storage-tiering` trong tab `Management` của bucket tệp nghiệp vụ)*

[Mẫu CORS trong repo](https://github.com/kazetani-SE/Project-F/blob/main/docs/aws/s3-cors-policy.json) · [Mẫu Lifecycle trong repo](https://github.com/kazetani-SE/Project-F/blob/main/docs/aws/s3-lifecycle-rule.json)
