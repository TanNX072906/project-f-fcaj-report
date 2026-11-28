---
title: "Mạng và cơ sở dữ liệu"
weight: 3
chapter: false
pre: "<b>5.3. </b>"
---

Trong phần này, chúng ta sẽ xây dựng lớp nền tảng hạ tầng đầu tiên cho **Project F** tại Region **Singapore (`ap-southeast-1`)** theo hai bước liên kết chặt chẽ với nhau:

1. **[5.3.1. Thiết lập mạng VPC đa AZ, S3 Gateway Endpoint và chuỗi Security Groups]({{< relref "/5-Workshop/5.3-Network-and-Database/5.3.1-VPC/_index.md" >}})**:
   - Khởi tạo mạng ảo `projectf-vpc` (`10.0.0.0/16`) trải qua 2 Availability Zones (`ap-southeast-1a` và `ap-southeast-1b`) với 2 Public Subnets và 2 Private Subnets.
   - Tạo **S3 Gateway VPC Endpoint** miễn phí để lưu lượng gọi S3 đi nội bộ trong mạng AWS.
   - Thiết lập chuỗi **3 Security Groups** khóa chặt theo tầng: `CloudFront Prefix List` → `alb-sg` (cổng `80`) → `projectf-ecs-sg` (cổng `8080`) → `rds-sg` (cổng `5432`).
2. **[5.3.2. Khởi tạo Amazon RDS PostgreSQL và nạp Schema cơ sở dữ liệu]({{< relref "/5-Workshop/5.3-Network-and-Database/5.3.2-RDS/_index.md" >}})**:
   - Tạo **DB Subnet Group** và khởi tạo **Amazon RDS for PostgreSQL** (`db.t4g.micro`, Single-AZ) sử dụng `rds-sg` vừa tạo ở mục `5.3.1`.
   - Kết nối từ **DBeaver / pgAdmin 4** trên máy cá nhân để chạy 2 file khởi tạo cấu trúc bảng và dữ liệu mẫu trong thư mục `./database/*`, sau đó khóa kín `rds-sg` chỉ cho phép container Backend (`projectf-ecs-sg`) truy cập.

> **Mẹo thực hành**: Bạn hãy mở sẵn một file ghi chú nhỏ (Notepad) để lưu lại **VPC ID**, **4 Subnet IDs**, **3 Security Group IDs** và **RDS Endpoint** phát sinh trong chương này để chúng ta dán nhanh vào cấu hình ở chương `5.4`.
