---
title: "VPC, định tuyến và Security Groups"
weight: 1
chapter: false
pre: "<b>5.3.1. </b>"
---

Trong bước này, chúng ta sẽ tạo mạng ảo **VPC** trải trên 2 vùng khả dụng (**Availability Zones**) tại Singapore (`ap-southeast-1`), cấu hình bảng định tuyến, gắn **S3 Gateway Endpoint** miễn phí và tạo chuỗi **3 Security Groups** bảo vệ từng tầng ứng dụng.

---

## Bước 1: Tạo VPC, 4 Subnets (2 Public, 2 Private) và Internet Gateway

Để tạo nhanh toàn bộ cấu trúc mạng chuẩn mà không phải gõ lẻ từng bảng định tuyến, bạn dùng trình khởi tạo trực quan **VPC and more** trên AWS Console:

1. Trên thanh tìm kiếm **AWS Management Console** (đảm bảo góc trên bên phải đang chọn **`Asia Pacific (Singapore) ap-southeast-1`**), bạn gõ **`VPC`** và mở dịch vụ.
2. Ngay tại trang **VPC dashboard**, bạn bấm nút màu cam **`Create VPC`**.
3. Tại mục **Resources to create**, chọn ô **`VPC and more`**:
   - **Name tag auto-generation**: Điền `projectf` (AWS sẽ tự đặt tên VPC là `projectf-vpc`).
   - **IPv4 CIDR block**: Điền `10.0.0.0/16`.
   - **Number of Availability Zones (AZs)**: Chọn **`2`** (mở rộng *Customize AZs* để chắc chắn đang chọn `ap-southeast-1a` và `ap-southeast-1b`).
   - **Number of public subnets**: Chọn **`2`**.
   - **Number of private subnets**: Chọn **`2`**.
   - Mở rộng mục **Customize subnets CIDR blocks** và điền lần lượt:
     - **Public subnet in ap-southeast-1a**: `10.0.0.0/20`
     - **Public subnet in ap-southeast-1b**: `10.0.16.0/20`
     - **Private subnet in ap-southeast-1a**: `10.0.128.0/20`
     - **Private subnet in ap-southeast-1b**: `10.0.144.0/20`
   - **NAT gateways ($)**: Chọn **`None`** *(chúng ta không dùng NAT Gateway để tiết kiệm hơn $32/tháng)*.
   - **VPC endpoints**: Chọn **`S3 Gateway`** *(AWS sẽ tự động gắn S3 Gateway Endpoint miễn phí vào cả bảng định tuyến Public và Private)*.
   - **DNS options**: Tích chọn cả 2 ô **`Enable DNS hostnames`** và **`Enable DNS resolution`**.
4. Kiểm tra sơ đồ **Preview** bên phải rồi kéo xuống cuối trang bấm nút **`Create VPC`**.

![Khởi tạo VPC 2 AZ kèm 4 Subnets, Internet Gateway và S3 Gateway Endpoint trên VPC Console](/images/5-Workshop/5.3-Network-and-Database/01-create-vpc-and-more.png)
*(Hình 5.3.1: Chọn `VPC and more`, cấu hình CIDR `10.0.0.0/16`, 2 Public Subnets, 2 Private Subnets, `NAT gateways = None` và `VPC endpoints = S3 Gateway`)*

---

## Bước 2: Bật tự động cấp Public IPv4 cho 2 Public Subnets

Vì các task ECS Fargate của chúng ta sẽ chạy trong Public Subnet (được khóa Inbound bằng Security Group) để gọi trực tiếp ra Cognito, SES và Bedrock mà không tốn phí NAT Gateway, bạn bật cờ tự động cấp IP cho 2 Public Subnets như sau:

1. Ở menu bên trái của trang **VPC**, bạn chọn **`Subnets`**.
2. Tích chọn **`projectf-subnet-public1-ap-southeast-1a`** → bấm nút **`Actions`** ở góc phải → chọn **`Edit subnet settings`**.
3. Tại mục **Auto-assign IP settings**, tích vào ô **`Enable auto-assign public IPv4 address`** → bấm **`Save`**.
4. Lặp lại y hệt thao tác trên cho **`projectf-subnet-public2-ap-southeast-1b`**.

![Bật Enable auto-assign public IPv4 address cho 2 Public Subnets](/images/5-Workshop/5.3-Network-and-Database/02-enable-auto-assign-public-ip.png)
*(Hình 5.3.2: Vào `Subnets → Actions → Edit subnet settings` và tích chọn `Enable auto-assign public IPv4 address` cho cả 2 Public Subnets)*

---

## Bước 3: Thiết lập chuỗi 3 Security Groups khóa chặt theo tầng

Chúng ta sẽ tạo 3 Security Groups liên kết nối tiếp nhau để đảm bảo người dùng bên ngoài bắt buộc phải đi qua **CloudFront + WAF**, không thể gọi tắt vào ALB, ECS hay RDS:

```text
Internet -> CloudFront (Prefix List) -> [alb-sg :80] -> [projectf-ecs-sg :8080] -> [rds-sg :5432]
```

### 3.1. Tạo Security Group thứ nhất cho ALB (`alb-sg`)

1. Ở menu bên trái của **VPC**, bạn chọn **`Security groups`** (dưới nhóm *Security*) → bấm nút **`Create security group`**.
2. Tại mục **Basic details**:
   - **Security group name**: Điền `alb-sg`
   - **Description**: Điền `Allow HTTP traffic only from CloudFront origin-facing prefix list`
   - **VPC**: Xổ danh sách và chọn **`projectf-vpc`** vừa tạo ở Bước 1.
3. Tại mục **Inbound rules**, bấm **`Add rule`**:
   - **Type**: Chọn **`HTTP`** (Port `80`).
   - **Source**: Chọn **`Custom`** → gõ vào ô bên cạnh chữ `pl-` và chọn **`com.amazonaws.global.cloudfront.origin-facing (pl-31a34658)`**.
4. Giữ nguyên **Outbound rules** mặc định (`All traffic` → `0.0.0.0/0`), kéo xuống cuối trang bấm **`Create security group`**.

![Tạo Security Group alb-sg chỉ mở cổng 80 cho CloudFront Prefix List](/images/5-Workshop/5.3-Network-and-Database/03-create-alb-sg.png)
*(Hình 5.3.3: Cấu hình `alb-sg` trong `projectf-vpc` với Inbound `HTTP (80)` từ Prefix List của CloudFront)*

### 3.2. Tạo Security Group thứ hai cho ECS Fargate (`projectf-ecs-sg`)

1. Quay lại danh sách **Security groups** → bấm **`Create security group`**.
2. Tại mục **Basic details**:
   - **Security group name**: Điền `projectf-ecs-sg`
   - **Description**: Điền `Allow port 8080 traffic only from ALB security group`
   - **VPC**: Chọn **`projectf-vpc`**.
3. Tại mục **Inbound rules**, bấm **`Add rule`**:
   - **Type**: Chọn **`Custom TCP`**.
   - **Port range**: Điền `8080`.
   - **Source**: Chọn **`Custom`** → gõ `alb-sg` và chọn đúng Security Group **`alb-sg`** vừa tạo ở mục 3.1.
4. Bấm **`Create security group`**.

![Tạo Security Group projectf-ecs-sg chỉ nhận kết nối cổng 8080 từ alb-sg](/images/5-Workshop/5.3-Network-and-Database/04-create-ecs-sg.png)
*(Hình 5.3.4: Cấu hình `projectf-ecs-sg` chỉ mở cổng `8080` cho nguồn là `alb-sg`)*

### 3.3. Tạo Security Group thứ ba cho Amazon RDS (`rds-sg`)

1. Quay lại danh sách **Security groups** → bấm **`Create security group`**.
2. Tại mục **Basic details**:
   - **Security group name**: Điền `rds-sg`
   - **Description**: Điền `Allow PostgreSQL 5432 from ECS security group`
   - **VPC**: Chọn **`projectf-vpc`**.
3. Tại mục **Inbound rules**, bấm **`Add rule`**:
   - **Type**: Chọn **`PostgreSQL`** (Port `5432`).
   - **Source**: Chọn **`Custom`** → gõ `projectf-ecs-sg` và chọn Security Group **`projectf-ecs-sg`** vừa tạo ở mục 3.2.
   - *(Lưu ý thực hành: Nếu ở bước `5.3.2` tiếp theo bạn cần kết nối từ DBeaver trên máy tính cá nhân để nạp file SQL lần đầu tiên, bạn bấm `Add rule` thêm 1 dòng `PostgreSQL (5432)` với `Source = My IP`, và ngay sau khi nạp xong SQL chúng ta sẽ xóa dòng `My IP` đó đi).*
4. Bấm **`Create security group`**.

![Tạo Security Group rds-sg cho phép cổng 5432 từ projectf-ecs-sg](/images/5-Workshop/5.3-Network-and-Database/05-create-rds-sg.png)
*(Hình 5.3.5: Cấu hình `rds-sg` mở cổng `5432` cho `projectf-ecs-sg`)*

[Tài liệu tham khảo AWS về S3 Gateway Endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)
