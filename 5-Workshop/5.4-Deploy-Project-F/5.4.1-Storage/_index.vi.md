---
title: "S3 và URL ký trước"
weight: 1
chapter: false
pre: "<b>5.4.1. </b>"
---

1. Tạo hai bucket S3 riêng cho frontend và tệp nghiệp vụ. Bật Block Public Access cho cả hai và dùng Bucket owner enforced.
2. Trên bucket tệp, điều chỉnh mẫu CORS với origin HTTPS chính xác từ CloudFront. Cho phép `PUT`, `GET`, `HEAD` theo mẫu và kiểm tra header trình duyệt gửi. CORS chỉ kiểm soát hành vi trình duyệt. S3 vẫn xác minh quyền và chữ ký.
3. Cấp quyền S3 theo bucket/prefix cho ECS task role. Đặt `AWS_S3_BUCKET` cho bucket tệp và TTL ký trước 10 phút theo mẫu. Cấu hình Lifecycle sau khi xem xét khả năng đọc lại tài liệu đã chuyển lớp lưu trữ.
4. Khi demo, API `POST /api/v1/storage/presigned-upload` cấp URL. Trình duyệt thực hiện `PUT` tới S3, sau đó mới gửi metadata tài liệu đến API. URL ký trước cần được che khi quay màn hình hoặc xuất log.

[Mẫu CORS](https://github.com/kazetani-SE/Project-F/blob/main/docs/aws/s3-cors-policy.json) · [Mẫu Lifecycle](https://github.com/kazetani-SE/Project-F/blob/main/docs/aws/s3-lifecycle-rule.json) · [AWS về URL ký trước](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)
