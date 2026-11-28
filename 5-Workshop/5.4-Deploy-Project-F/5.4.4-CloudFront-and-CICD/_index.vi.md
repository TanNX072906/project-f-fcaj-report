---
title: "CloudFront, WAF và CI/CD"
weight: 4
chapter: false
pre: "<b>5.4.4. </b>"
---

1. Tạo CloudFront distribution với S3 REST origin cho frontend. Tạo OAC, bật ký request và giới hạn bucket policy theo distribution ARN. Đặt root object `index.html`.
2. Thêm ALB origin cho behavior `/api/*`, tắt cache API, cho phép các HTTP method của REST API và chuyển tiếp `Authorization`, query string cùng header cần thiết. Giữ tiền tố `/api` để khớp servlet context Spring Boot.
3. Gắn CloudFront Function vào behavior frontend để rewrite các route SPA như `/events` về `/index.html`. Thử tải lại route sâu và bảo đảm lỗi API giữ mã HTTP gốc. Nếu giới hạn origin theo distribution là yêu cầu của lab, bổ sung origin header riêng và listener rule tương ứng. Prefix list CloudFront xác định mạng nguồn CloudFront.
4. Gắn Web ACL scope **CloudFront** và rà lại WAF sampled requests cho các request nghiệp vụ. Kiểm tra ở chế độ Count trước khi bật Block nếu chưa rõ tác động đến payload hợp lệ.
5. Hoàn tất cấu hình GitHub OIDC trên AWS IAM trỏ về **bản Fork** của bạn (`repo:<github-username-cua-ban>/Project-F:*`), điền secret `AWS_ROLE_ARN` cùng các biến triển khai (`S3_FRONTEND_BUCKET`, `CLOUDFRONT_DISTRIBUTION_ID`, `ECR_BACKEND_REPOSITORY`, `ECS_CLUSTER`, `ECS_SERVICE`, `ECS_TASK_DEFINITION_FAMILY`, `ECS_CONTAINER_NAME`) trong mục **Settings → Secrets and variables → Actions** trên repo đã Fork của bạn. Sau đó mở tab **Actions → Deploy to AWS (S3/CloudFront & ECS Fargate) → Run workflow** (hoặc `git push` lên nhánh `main` của bản Fork) để tự động build frontend đồng bộ lên S3, tạo invalidation CloudFront, build Docker image mới đẩy lên ECR, cập nhật revision ECS Task Definition và chờ Fargate service ổn định.

[Deploy workflow](https://github.com/kazetani-SE/Project-F/blob/main/.github/workflows/deploy.yaml) · [AWS về OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
