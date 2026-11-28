---
title: "Dọn dẹp tài nguyên"
weight: 6
chapter: false
pre: "<b>5.6. </b>"
---

Chỉ dọn tài nguyên được tạo riêng cho lab. Kiểm tra tài khoản, Region và tag trước khi xóa. Lưu nhật ký và quyết định giữ snapshot hoặc dữ liệu cần cho buổi báo cáo.

1. Gỡ Web ACL khỏi CloudFront, vô hiệu hóa distribution, chờ trạng thái **Deployed**, rồi xóa distribution, OAC và Web ACL của lab.
2. Gỡ chính sách ECS autoscaling, hạ desired count về 0 và xóa ECS service. Chờ task dừng trước khi dọn ECS cluster, ALB, target group và ECR của lab.
3. Xóa RDS sau khi đã giữ bản sao cần thiết và xử lý deletion protection. Ghi lại snapshot cần giữ vì snapshot và backup có thể tiếp tục phát sinh chi phí.
4. Dừng CloudTrail của lab trước khi dọn bucket audit. Dọn bucket frontend, tệp và audit sau khi sao lưu theo nhu cầu. Với bucket có versioning, kiểm tra phiên bản cũ và delete marker.
5. Xóa Cognito pool, tham số SSM, alarm, SNS topic, log group và IAM role chuyên dụng. Chỉ gỡ SES identity nếu identity được tạo riêng cho lab và không còn phụ thuộc.
6. Xóa S3 gateway endpoint, security group, route chứa tài nguyên đã xóa, subnet, Internet Gateway và VPC của lab. Kiểm tra ENI phụ thuộc nếu có lỗi.
7. Đối chiếu tài nguyên còn lại và chi phí trong Billing, gồm public IPv4, snapshot, ECR image và log retention. Giữ AWS Budget đến khi số liệu chi phí đã cập nhật.
