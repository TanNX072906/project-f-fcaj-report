# [Blog 02] Thực Chiến FinOps Trên AWS: Cắt Giảm >60% Chi Phí Hạ Tầng ECS Fargate & RDS Mà Không Đánh Đổi Bảo Mật

> **Nơi đăng tải**: Cộng đồng [AWS Study Group — First Cloud AI Journey](https://www.facebook.com/groups/awsstudygroupfcj)  
> **Link bài đăng Facebook**: `<Dán link bài đăng AWS Study Group sau khi đăng>`

---

## 1. Bẫy Chi Phí Thường Gặp Khi Triển Khai Kiến Trúc 3 Tầng Trên AWS

Khi mới chuyển đổi từ bài lab đơn giản sang kiến trúc doanh nghiệp với VPC đa AZ, ECS Fargate, ALB và RDS, rất nhiều nhóm sinh viên gặp tình trạng hóa đơn AWS vọt lên **\$110 – \$150/tháng** do:
- Đặt 2 NAT Gateways ở 2 AZ tốn cố định **\$65.70/tháng** ngay cả khi không có người dùng.
- Chạy cố định 2 Fargate Tasks `0.5 vCPU` 24/7 và bật RDS Multi-AZ cho lượng truy cập nội bộ thấp vào ban đêm.
- Để quên các **Public IPv4 / Elastic IP mồ côi** (\$3.60/tháng/IP) hoặc dùng AWS Secrets Manager (\$0.40/secret/tháng) cho ít biến cấu hình.

---

## 2. Năm Chiến Lược Tối Ưu Hóa Chi Phí (FinOps) Đã Áp Dụng Trên Project F

### 2.1. Thay Thế NAT Gateway Bằng Chuỗi Khóa Security Groups 3 Lớp + S3 Gateway Endpoint
Thay vì tốn \$32.85 – \$65.70/tháng cho NAT Gateway chỉ để Fargate kéo image ECR và gọi SES/Bedrock, chúng tôi đặt Fargate trong Public Subnet nhưng **khóa tuyệt đối cổng vào**:
- `alb-sg`: Chỉ mở cổng `80` cho `pl-31a34658` (CloudFront).
- `projectf-ecs-sg`: Chỉ mở cổng `8080` cho `alb-sg` (mọi truy cập từ Internet vào thẳng IP của Fargate đều bị chặn 100%).
- Gắn thêm **S3 Gateway VPC Endpoint** miễn phí vào Public Route Table để lưu lượng S3 không đi ra Internet.

### 2.2. Co Giãn Đa AZ Theo Tải Thực Tế (`Min=1, Max=2`) Thay Vì Chạy Cố Định 2 Tasks
Cấu hình **Application Auto Scaling** giữ `1` task (`0.25 vCPU / 1 GB RAM`) ở chế độ bình thường và tự động khởi chạy task thứ 2 ở AZ còn lại trong `60 giây` khi `CPU > 70%` hoặc `Memory > 80%`, tiết kiệm **50% chi phí compute cơ sở**.

### 2.3. Kiểm Toán & Thu Hồi Triệt Để Public IPv4 Thừa Trên RDS Private Subnet
Trong quá trình kiểm toán bằng AWS CLI (`aws ec2 describe-addresses`), nhóm phát hiện cờ `PubliclyAccessible=true` trên RDS đặt trong Private Subnet vẫn âm thầm giữ 1 Elastic IP tốn **\$3.60/tháng** dù không có đường ra Internet Gateway. Tắt cờ này cùng việc giải phóng các EIP chưa gắn giúp tiết kiệm ngay **\$7.20/tháng**.

### 2.4. Tận Dụng Tối Đa Hạn Mức `Always Free` Của Hệ Sinh Thái Quản Trị AWS
- Dùng **SSM Parameter Store (Standard `SecureString`)** thay cho Secrets Manager: **\$0.00/tháng**.
- Đặt thời hạn lưu trữ **CloudWatch Logs = 7 ngày** và **ECR Lifecycle xóa untagged images sau 1 ngày** để luôn nằm gọn trong ngưỡng miễn phí (`5 GB` Logs & `500 MB` ECR).
- Khai thác `1 TB/tháng` băng thông miễn phí vĩnh viễn của **Amazon CloudFront** và `10,000 MAU` miễn phí của **Amazon Cognito**.

---

## 3. Tổng Kết Hiệu Quả Tài Chính
Nhờ áp dụng kỷ luật FinOps kết hợp cảnh báo tự động trên **AWS Budgets**, tổng chi phí vận hành của toàn bộ **15 dịch vụ AWS** giảm từ mức `>\$110/tháng` xuống còn `~\$0–\$30/tháng` trong năm đầu Free Tier/Credits mà vẫn giữ trọn vẹn lớp bảo vệ WAF, OIDC và Auto Scaling đa AZ.
