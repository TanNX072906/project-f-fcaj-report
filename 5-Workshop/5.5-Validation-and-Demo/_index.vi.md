---
title: "Kiểm chứng và demo"
weight: 5
chapter: false
pre: "<b>5.5. </b>"
---

## Kiểm tra trước buổi báo cáo

Đặt `SITE_URL` thành URL HTTPS của distribution lab.

```bash
curl -fsS -o /dev/null -w '%{http_code}\n' "$SITE_URL/"
curl -fsS -o /dev/null -w '%{http_code}\n' "$SITE_URL/api/v3/api-docs"
curl -sS -o /dev/null -w '%{http_code}\n' "$SITE_URL/api/v1/auth/me"
```

Kỳ vọng lần lượt `200`, `200`, `401`. Kiểm tra target ALB đang healthy và ECS có đủ task. OpenAPI xác nhận tuyến API, còn luồng đăng nhập có kiểm tra kết nối dữ liệu ứng dụng.

## Kịch bản demo

| Thao tác | Kỳ vọng và minh chứng cần lưu |
|---|---|
| Đăng nhập bằng thành viên thử và mở sự kiện | Trang sự kiện hiển thị. Ghi lại mã commit và thời điểm demo. |
| Tải PDF mẫu trong tab Tài liệu bằng tài khoản có quyền | Network cho thấy API cấp URL, PUT đến S3 thành công, sau đó có request lưu tài liệu. Che token và URL ký trước. |
| Thử thao tác ghi tài liệu bằng thành viên thường thuộc BTC và không giữ vai trò quản trị CLB | API từ chối thao tác ghi với `403`. Trình bày quyền của tài khoản thử cùng kết quả. |
| Tải lại route sự kiện | SPA mở lại từ URL sâu. Kiểm tra lỗi API vẫn là JSON với mã HTTP tương ứng. |
| Nếu bật AI, tạo báo cáo từ khảo sát giả lập | Ghi trạng thái, provider và thời gian xử lý dựa trên log hoặc kết quả thực tế. |

## Giám sát

Xem log ECS trong CloudWatch. Tạo alarm ALB 5xx và CPU ECS/RDS, nối với SNS topic đã xác nhận email. Khi thực tập cảnh báo, dùng alarm dành riêng cho lab. Nếu cấu hình CloudTrail, bật ghi sự kiện quản trị đến bucket audit riêng và giới hạn quyền đọc nhật ký.

**Minh chứng cần bổ sung sau khi chạy lab** gồm URL demo, ảnh target health, chuỗi request tải tệp đã che thông tin và video dự phòng.
