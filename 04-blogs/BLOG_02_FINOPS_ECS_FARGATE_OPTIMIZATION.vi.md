---
title: "Blog 2 - Thực chiến FinOps trên AWS"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 2.2. </b> "
---

# Thực Chiến FinOps Trên AWS: Cắt Giảm >60% Chi Phí Hạ Tầng ECS Fargate & RDS Mà Không Đánh Đổi Bảo Mật

> 📌 **Link bài viết gốc:** [Xem bài đăng trên AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj) *(Lưu ý: Bài viết được đăng tải trong Group cộng đồng nội bộ First Cloud AI Journey)*

![Ảnh chụp màn hình bài viết FinOps đã đăng](../images/4-blogs/blog2/blog2-post.png)

---

### 1. Bẫy Chi Phí Thường Gặp Khi Triển Khai Kiến Trúc 3 Tầng Trên AWS

Khi chuyển từ các bài lab đơn lẻ sang kiến trúc chuẩn doanh nghiệp với VPC đa AZ, ECS Fargate, ALB và RDS, nhiều nhóm sinh viên thường bất ngờ khi hóa đơn AWS vọt lên mức **$110 – $150/tháng** dù lượng truy cập thực tế chưa cao. Nguyên nhân chủ yếu đến từ các cấu hình mặc định:

- **Duy trì 2 NAT Gateways ở 2 AZ:** Tốn cố định **~$65.70/tháng** (`$0.045/giờ × 2`) chưa tính phí xử lý dữ liệu, ngay cả khi hệ thống không có người dùng.
- **Chạy dư thừa tài nguyên Compute & Database 24/7:** Giữ cố định 2 Fargate Tasks (`0.5 vCPU`) và bật RDS Multi-AZ cho môi trường có lưu lượng thấp vào ban đêm.
- **Tài nguyên "mồ côi" & dịch vụ trả phí cố định:** Để quên Elastic IP chưa gắn hoặc bật `PubliclyAccessible` trên RDS tốn `$3.65/tháng/IP`, hoặc dùng AWS Secrets Manager (`$0.40/secret/tháng`) cho chỉ vài biến môi trường.

---

### 2. Năm Chiến Lược Tối Ưu Hóa Chi Phí (FinOps)

#### 2.1. Thay Thế NAT Gateway Bằng "Lá Chắn" Security Groups 3 Lớp + S3 Gateway Endpoint

Thay vì trả `$32.85 – $65.70/tháng` cho NAT Gateway chỉ để Fargate kéo image từ ECR và gọi API (SES, Bedrock), chúng tôi đặt Fargate Tasks trong Public Subnet (`Assign Public IP = ENABLED`) kết hợp khóa tuyệt đối lưu lượng chiều vào (Inbound):

- **Lớp 1 (`alb-sg`):** Chỉ mở cổng `80`/`443` cho Managed Prefix List của CloudFront (ví dụ `pl-31a34658` tại `us-east-1`). Mọi truy cập trực tiếp vào DNS của ALB đều bị từ chối.
- **Lớp 2 (`ecs-sg`):** Chỉ mở cổng ứng dụng (`8080`) cho duy nhất nguồn từ `alb-sg`. Dù Fargate có Public IPv4, mọi kết nối từ Internet bắn thẳng vào IP của container đều bị chặn 100%.
- **Lớp 3 (`rds-sg`):** Chỉ mở cổng `5432` (PostgreSQL) cho duy nhất nguồn từ `ecs-sg`.
- **Tối ưu luồng dữ liệu S3/ECR:** Gắn thêm **S3 Gateway VPC Endpoint** (miễn phí `$0.00`) vào Route Table để toàn bộ dữ liệu tải layer image từ ECR (lưu trữ trên S3) và file trên S3 đi hoàn toàn trong mạng nội bộ AWS.

*(Lưu ý: Mỗi Fargate Task chạy kiểu này vẫn tốn ~$3.65/tháng cho 1 Public IPv4 động, nhưng vẫn rẻ hơn gần 90% so với việc duy trì NAT Gateway).*

#### 2.2. Co Giãn Đa AZ Theo Tải Thực Tế (`Min=1`, `Max=2`) Thay Vì Chạy Cố Định 2 Tasks

Thay vì chạy song song 2 tasks liên tục, chúng tôi cấu hình **ECS Service Auto Scaling** trải đều trên 2 Availability Zones:

- **Trạng thái bình thường:** Duy trì 1 task cấu hình `0.25 vCPU / 1 GB RAM`, giúp cắt giảm ngay 50% chi phí compute cơ sở.
- **Khi có tải cao:** Tự động khởi chạy task thứ 2 ở AZ còn lại trong vòng ~60 giây khi `CPUUtilization > 70%` hoặc `MemoryUtilization > 80%`, đảm bảo tính sẵn sàng cao (High Availability) khi sự kiện diễn ra.

#### 2.3. Tối Ưu Kiến Trúc RDS: Single-AZ & Storage Autoscaling

Với đặc thù hệ thống quản lý vận hành nội bộ không yêu cầu RPO/RTO tính bằng giây như hệ thống tài chính:

- Chuyển từ Multi-AZ sang **Single-AZ** (`db.t4g.micro` hoặc `db.t3.micro`), giảm ngay 50% chi phí instance và storage của RDS mà vẫn giữ nguyên cơ chế *Automated Backups* hàng ngày để khôi phục khi cần.
- Thiết lập dung lượng khởi tạo vừa đủ (`20 GB gp3`) kết hợp bật **Storage Autoscaling** thay vì cấp phát dư thừa ngay từ đầu.

#### 2.4. Kiểm Toán & Thu Hồi Triệt Để Public IPv4 Thừa Trên Hạ Tầng

Sau khi AWS tính phí `$0.005/giờ` cho mọi địa chỉ Public IPv4, nhóm đã thực hiện kiểm toán toàn bộ tài khoản bằng **VPC IPAM Public IP Insights** và **AWS CLI**:

- Phát hiện cờ `PubliclyAccessible=true` bị bật nhầm trên RDS (dù đặt trong Private Subnet và không có route ra Internet Gateway), khiến AWS vẫn cấp phát 1 Public IPv4 gây lãng phí `$3.65/tháng`.
- Rà soát và giải phóng các Elastic IP (EIP) không gắn với tài nguyên nào qua lệnh `aws ec2 describe-addresses`. Việc dọn dẹp này giúp tiết kiệm ngay `$7.30/tháng`.

#### 2.5. Tận Dụng Tối Đa Hạn Mức Miễn Phí Của Hệ Sinh Thái AWS

- **Quản lý cấu hình:** Dùng **AWS Systems Manager (SSM) Parameter Store** (`Standard SecureString`) thay cho Secrets Manager — miễn phí `$0.00/tháng` (*Always Free*).
- **Quản trị Log & Image:** Đặt Retention cho **CloudWatch Logs** = `7 ngày` (nằm gọn trong ngưỡng 5 GB *Always Free*) và cấu hình **ECR Lifecycle Policy** tự động xóa untagged images sau 1 ngày (tối ưu trong 500 MB *Free Tier* năm đầu).
- **Edge & Identity:** Khai thác `1 TB/tháng` băng thông miễn phí của **Amazon CloudFront** và `10,000 MAU` miễn phí của **Amazon Cognito** (*Always Free*).

---

### 3. Tổng Kết Hiệu Quả Tài Chính

Nhờ áp dụng kỷ luật FinOps kết hợp thiết lập cảnh báo chi tiêu tự động qua **AWS Budgets**, tổng chi phí vận hành của toàn bộ 15 dịch vụ AWS trên đã giảm từ mức dự kiến **>$110/tháng** xuống còn **~$0 – $30/tháng** (khi kết hợp Free Tier/Credits) mà vẫn giữ trọn vẹn lớp phòng thủ CloudFront + WAF, xác thực GitHub OIDC và khả năng Auto Scaling đa AZ.

![Biểu đồ hoặc bảng tổng hợp chi phí trước và sau khi tối ưu FinOps](../images/4-blogs/blog2/image1.jpg)