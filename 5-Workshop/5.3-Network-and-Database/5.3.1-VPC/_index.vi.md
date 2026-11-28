---
title: "VPC và security groups"
weight: 1
chapter: false
pre: "<b>5.3.1. </b>"
---

1. Trong **VPC → Your VPCs**, tạo VPC `10.0.0.0/16` tại Singapore, bật DNS resolution và DNS hostnames.
2. Tạo hai subnet public `10.0.0.0/20`, `10.0.16.0/20` và hai subnet private `10.0.128.0/20`, `10.0.144.0/20`, mỗi cặp trải qua hai AZ. Gắn Internet Gateway và tuyến `0.0.0.0/0` cho bảng định tuyến public.
3. Trong **Endpoints**, tạo gateway endpoint `com.amazonaws.ap-southeast-1.s3`, chọn bảng định tuyến mà workload sử dụng. Endpoint này phục vụ lưu lượng S3 từ VPC. Trình duyệt dùng URL ký trước để gọi S3 trực tiếp.
4. Tạo ba security group. ALB nhận TCP 80 từ AWS-managed prefix list `com.amazonaws.global.cloudfront.origin-facing` theo thiết kế mẫu. ECS nhận 8080 từ SG của ALB. RDS nhận 5432 từ SG của ECS. Nếu dùng HTTPS đến ALB, cấu hình listener, chứng chỉ và cổng 443 tương ứng.
5. Kiểm tra subnet RDS dùng route table private và không có inbound database từ Internet.

[AWS về S3 gateway endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)
