---
title: "RDS PostgreSQL và schema"
weight: 2
chapter: false
pre: "<b>5.3.2. </b>"
---

1. Trong **RDS → Subnet groups**, tạo DB subnet group từ hai subnet private. Tạo PostgreSQL 18 Single-AZ theo cấu hình đồ án, bật mã hóa, đặt **Public access** là **No** và gắn RDS security group. Dùng `project_f_db` làm tên database.
2. Dùng một phiên quản trị có đường mạng riêng đến RDS. Nếu tạm cấp TCP 5432 cho SG của công cụ quản trị, gỡ rule sau khi chuẩn bị DB. Snapshot DB trước khi nâng cấp schema có sẵn.
3. Chuẩn bị baseline nghiệp vụ tương thích Cognito và các migration cho đúng commit. Các migration Supabase về Auth và quyền tham chiếu `auth.users` hoặc role đặc thù Supabase. Với RDS mới, chuẩn bị và kiểm thử baseline tương thích trên database trống trước. Repo có script thay hàm liên kết cho Cognito, script này giả định bảng `club_members` và cột `auth_user_id` đã có. Kho mã nguồn hiện chưa cung cấp một lệnh bootstrap RDS sạch đã xác minh cho toàn bộ chuỗi.
4. Sau khi baseline đã có, áp script Cognito qua `psql -v ON_ERROR_STOP=1 --single-transaction -f docs/aws/rds-cognito-auth-migration.sql` trong phiên kết nối đúng DB. Xác minh role JDBC chỉ có quyền nghiệp vụ cần thiết và quyền thực thi ba hàm liên kết. Rà lại quyền thực thi các hàm `SECURITY DEFINER` trước khi mở dịch vụ.
5. Kiểm tra `club_members.auth_user_id`, `event_feedback_ai_reports`, enum vai trò sự kiện và các hàm `projectf_private`. Cấu hình JDBC dùng TLS rồi kiểm tra kết nối từ mạng của ECS.

[Migration Cognito trên RDS](https://github.com/kazetani-SE/Project-F/blob/main/docs/aws/rds-cognito-auth-migration.sql)
