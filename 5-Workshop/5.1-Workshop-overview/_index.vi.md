---
title: "Tổng quan và chi phí"
weight: 1
chapter: false
pre: "<b>5.1. </b>"
---

## Kiến trúc

```text
Trình duyệt -> CloudFront + WAF -> S3 web riêng tư (OAC)
                              -> /api/* -> ALB -> ECS Fargate -> RDS PostgreSQL
Trình duyệt -> S3 tệp riêng tư qua URL ký trước do Spring Boot cấp
ECS -> Cognito, SES, SSM và Bedrock Runtime
```

Ứng dụng chính đặt tại Singapore (`ap-southeast-1`). Cấu hình Bedrock Runtime gọi từ Sydney (`ap-southeast-2`) bằng APAC inference profiles. RDS dùng Single-AZ. ECS có thể tăng từ 1 đến 2 task theo tải, nên một task thường trực không đồng nghĩa dự phòng chủ động hai AZ.

## Ước tính chi phí

Bảng dùng số liệu trong bản xuất AWS Pricing Calculator của nhóm. Đơn vị USD/tháng, trước credit và phụ thuộc giả định tải.

| Hạng mục | USD/tháng |
|---|---:|
| Fargate | 13.27 |
| ALB | 18.63 |
| RDS PostgreSQL | 21.01 |
| WAF | 10.12 |
| Public IPv4 | 7.30 |
| S3, truyền dữ liệu, CloudFront, SES, Bedrock và tác vụ khác trong bản tính | 3.76 |
| **Tổng trong bản xuất** | **74.09** |

Khi chạy lab, cập nhật số IPv4, giờ Fargate, LCU, dung lượng RDS và lượng token theo tài khoản của bạn. Kiểm tra credit và hạn mức trực tiếp trong Billing.

[Kiến trúc Project F](https://github.com/kazetani-SE/Project-F/blob/main/docs/ARCHITECTURE_AND_AWS.md) · [AWS Pricing Calculator](https://calculator.aws/)
