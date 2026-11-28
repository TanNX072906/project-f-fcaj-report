---
title: "Cognito, SES và Bedrock"
weight: 2
chapter: false
pre: "<b>5.4.2. </b>"
---

1. Tạo Cognito User Pool và app client cho luồng đăng nhập bằng mật khẩu qua API backend. Khớp region, pool ID và client ID với task definition. Nếu app client có client secret, lưu ở backend và truyền qua SSM. Tạo tài khoản thử và liên kết với thành viên CLB đang hoạt động.
2. Tại SES Singapore, xác minh sender hoặc domain và cấu hình SMTP TLS theo mẫu. Nếu còn sandbox, dùng địa chỉ nhận đã xác minh cho buổi demo. Tạo SecureString cho thông tin SMTP.
3. Nếu demo AI, kiểm tra quyền gọi inference profile FAST/DEEP trên Bedrock Runtime Sydney và model ở các vùng đích cần thiết. Các ID mặc định nằm trong `application.yml`. Xác minh báo cáo phản hồi bằng dữ liệu giả và dùng log để xác định provider thực sự xử lý.
4. Tách ECS execution role dùng để đọc SSM, kéo image và ghi log khỏi task role dùng cho lệnh gọi dịch vụ của ứng dụng. Chỉ cấp quyền cho tài nguyên lab tương ứng.

[Cấu hình backend](https://github.com/kazetani-SE/Project-F/blob/main/backend/src/main/resources/application.yml) · [Mẫu ECS task](https://github.com/kazetani-SE/Project-F/blob/main/docs/aws/ecs-task-definition.template.json)
