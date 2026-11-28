---
title: "ECS Fargate và ALB"
weight: 3
chapter: false
pre: "<b>5.4.3. </b>"
---

1. Tạo ECR repository (`project-f-backend`) cho backend trên Amazon ECR Console. Để đẩy image khởi tạo lần đầu lên ECR, bạn có thể bấm nút **View push commands** ngay trên giao diện ECR Console để build và push từ máy cá nhân, hoặc sử dụng workflow GitHub Actions trên **bản Fork** (`<github-username-cua-ban>/Project-F`) mà bạn đã thiết lập ở mục 5.2. Tạo thêm CloudWatch log group (`/ecs/project-f-backend`) có retention phù hợp cho lab.
2. Thay placeholder trong mẫu task definition bằng image URI, role ARN, DB URL, cấu hình Cognito, bucket và ARN tham số SSM. Dùng container port 8080. Giữ schema được quản lý bằng migration và bật xác thực schema khi khởi động.
3. Tạo ALB internet-facing trên hai subnet public và target group kiểu **IP**, HTTP 8080. Dùng `/api/v3/api-docs` (hoặc `/api/swagger-ui/index.html`) làm health check theo mẫu. Tạo listener chuyển tới target group. Kiểm tra health check trực tiếp của target để biết task đã sẵn sàng.
4. Tạo ECS cluster và Fargate service gắn target group. Thiết kế mẫu đặt task trong subnet public, bật public IP để gọi các dịch vụ bên ngoài, và giới hạn inbound vào SG của ALB. Chọn hai subnet và cấu hình autoscaling 1–2 task nếu muốn minh họa scale-out. Xác nhận task chạy và target ở trạng thái **healthy**.
5. Nếu task dừng, đọc **Stopped reason** và log. Kiểm tra lần lượt việc kéo image, đọc SSM, kết nối RDS và đường dẫn health check.

[Mẫu ECS task definition](https://github.com/kazetani-SE/Project-F/blob/main/docs/aws/ecs-task-definition.template.json) · [AWS về ALB trên ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/alb.html)
