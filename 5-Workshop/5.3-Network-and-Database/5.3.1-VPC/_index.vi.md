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

1. Trên thanh tìm kiếm **AWS Management Console** (đảm bảo góc trên bên phải đang chọn **`Asia Pacific (Singapore) ap-southeast-1`**), bạn gõ **`VPC`** và mở dịch vụ **VPC**.

![Tìm kiếm và mở dịch vụ VPC trên AWS Console](/images/5-Workshop/5.3-Network-and-Database/01-vpc-search.jpg)

2. Ở menu bên trái, chọn **`Your VPCs`** rồi bấm nút **`Create VPC`** ở góc trên bên phải.

![Bấm nút Create VPC tại trang Your VPCs](/images/5-Workshop/5.3-Network-and-Database/02-vpc-create-btn.png)

3. Tại mục **Resources to create**, chọn ô **`VPC and more`** rồi điền:
   - **Name tag auto-generation**: Giữ tích **`Auto-generate`** và điền `projectf` (AWS sẽ tự đặt tên VPC là `projectf-vpc`).
   - **IPv4 CIDR block**: Điền `10.0.0.0/16`.
   - **IPv6 CIDR block**: Giữ **`No IPv6 CIDR block`**.
   - **Tenancy**: Giữ **`Default`**.

![Chọn VPC and more, đặt tên projectf và CIDR 10.0.0.0/16](/images/5-Workshop/5.3-Network-and-Database/03-vpc-and-more-settings.png)

4. Kéo xuống phần số lượng AZ và Subnet:
   - **Number of Availability Zones (AZs)**: Chọn **`2`**.
   - **Number of public subnets**: Chọn **`2`**.
   - **Number of private subnets**: Chọn **`2`**.
   - *(Tùy chọn)* Mở rộng **Customize subnets CIDR blocks** nếu muốn đặt đúng dải theo thiết kế: Public `10.0.0.0/20` và `10.0.16.0/20`; Private `10.0.128.0/20` và `10.0.144.0/20`.

![Chọn 2 AZ, 2 public subnets và 2 private subnets](/images/5-Workshop/5.3-Network-and-Database/04-vpc-az-subnets.jpg)

5. Kéo xuống tiếp và cấu hình:
   - **NAT gateways ($)**: Chọn **`None`** *(không dùng NAT Gateway để tiết kiệm hơn $32/tháng)*.
   - **VPC endpoints**: Chọn **`S3 Gateway`** *(AWS tự gắn S3 Gateway Endpoint miễn phí vào các bảng định tuyến)*.
   - **DNS options**: Tích chọn cả 2 ô **`Enable DNS hostnames`** và **`Enable DNS resolution`**.
   - Kiểm tra sơ đồ **Preview** bên phải rồi bấm nút **`Create VPC`**.

![Chọn NAT gateways None, S3 Gateway, bật DNS hostnames và bấm Create VPC](/images/5-Workshop/5.3-Network-and-Database/05-vpc-nat-endpoint-dns.jpg)

6. Khi tạo xong, trang chi tiết `projectf-vpc` hiển thị **Resource map** gồm 4 Subnets, các Route tables, Internet Gateway (`projectf-igw`) và S3 Gateway Endpoint (`projectf-vpce-s3`). Bạn **copy lại VPC ID** để dùng ở các bước sau.

![Resource map của projectf-vpc sau khi tạo thành công](/images/5-Workshop/5.3-Network-and-Database/06-vpc-created-resource-map.jpg)

---

## Bước 2: Bật tự động cấp Public IPv4 cho 2 Public Subnets

Vì các task ECS Fargate của chúng ta sẽ chạy trong Public Subnet (được khóa Inbound bằng Security Group) để gọi trực tiếp ra Cognito, SES và Bedrock mà không tốn phí NAT Gateway, bạn bật cờ tự động cấp IP cho 2 Public Subnets như sau:

1. Ở menu bên trái của trang **VPC**, bạn chọn **`Subnets`** và gõ `projectf` vào ô lọc để hiển thị đúng 4 Subnets vừa tạo.

![Danh sách 4 Subnets của projectf-vpc](/images/5-Workshop/5.3-Network-and-Database/07-subnets-list.png)

2. Tích chọn một Public Subnet (ví dụ `projectf-subnet-public2-ap-southeast-1b`) → bấm nút **`Actions`** ở góc phải → chọn **`Edit subnet settings`**.

![Chọn Public Subnet rồi bấm Actions và Edit subnet settings](/images/5-Workshop/5.3-Network-and-Database/08-subnet-edit-settings-menu.jpg)

3. Tại mục **Auto-assign IP settings**, tích vào ô **`Enable auto-assign public IPv4 address`** → kéo xuống cuối trang bấm **`Save`**.

![Tích Enable auto-assign public IPv4 address cho Public Subnet](/images/5-Workshop/5.3-Network-and-Database/09-subnet-public-auto-assign-ip.jpg)

4. Lặp lại y hệt thao tác trên cho Public Subnet còn lại (`projectf-subnet-public1-ap-southeast-1a`): tích chọn subnet → `Actions` → `Edit subnet settings` → tích `Enable auto-assign public IPv4 address` → `Save`.

![Chọn Public Subnet public1 rồi bấm Actions và Edit subnet settings](/images/5-Workshop/5.3-Network-and-Database/10-subnet-public1-edit-menu.png)

---

## Bước 3: Thiết lập chuỗi 3 Security Groups khóa chặt theo tầng

Chúng ta sẽ tạo 3 Security Groups liên kết nối tiếp nhau để đảm bảo người dùng bên ngoài bắt buộc phải đi qua **CloudFront + WAF**, không thể gọi tắt vào ALB, ECS hay RDS:

```text
Internet -> CloudFront (Prefix List) -> [alb-sg :80] -> [projectf-ecs-sg :8080] -> [rds-sg :5432]
```

### 3.1. Tạo Security Group thứ nhất cho ALB (`alb-sg`)

1. Trên thanh tìm kiếm **AWS Management Console**, bạn gõ **`Security groups`** và chọn mục **Security groups** (hoặc chọn trực tiếp ở menu bên trái trong trang **VPC**).

![Tìm kiếm và mở Security groups trên AWS Console](/images/5-Workshop/5.3-Network-and-Database/11-sg-search.jpg)

2. Bấm nút **`Create security group`** ở góc trên bên phải.

![Bấm nút Create security group](/images/5-Workshop/5.3-Network-and-Database/12-sg-create-btn.png)

3. Tại mục **Basic details**:
   - **Security group name**: Điền `alb-sg`
   - **Description**: Điền `Allow HTTP traffic only from CloudFront origin-facing prefix list`
   - **VPC**: Xổ danh sách và chọn **`projectf-vpc`** vừa tạo ở Bước 1.

![Điền Basic details và chọn projectf-vpc cho alb-sg](/images/5-Workshop/5.3-Network-and-Database/13-alb-sg-basic-details.png)

4. Tại mục **Inbound rules**, bấm **`Add rule`**:
   - **Type**: Chọn **`HTTP`** (Port `80`).
   - **Source**: Chọn **`Custom`** → gõ `pl-31a34658` và chọn **`com.amazonaws.global.cloudfront.origin-facing (pl-31a34658)`**.
   - Giữ nguyên **Outbound rules** mặc định (`All traffic` → `0.0.0.0/0`), kéo xuống cuối trang bấm **`Create security group`**.

![Cấu hình Inbound rule HTTP 80 từ pl-31a34658 và bấm Create security group](/images/5-Workshop/5.3-Network-and-Database/14-alb-sg-inbound-rules.png)

5. Khi màn hình hiển thị thông báo xanh **`Security group (... | alb-sg) was created successfully`** là hoàn tất.

![Tạo Security Group alb-sg thành công](/images/5-Workshop/5.3-Network-and-Database/15-alb-sg-created.png)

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

![Cấu hình Security Group projectf-ecs-sg mở cổng 8080 từ alb-sg](/images/5-Workshop/5.3-Network-and-Database/16-ecs-sg-config.png)

![Tạo Security Group projectf-ecs-sg thành công](/images/5-Workshop/5.3-Network-and-Database/17-ecs-sg-created.png)

### 3.3. Tạo Security Group thứ ba cho Amazon RDS (`rds-sg`)

1. Quay lại danh sách **Security groups** → bấm **`Create security group`**.
2. Tại mục **Basic details**:
   - **Security group name**: Điền `rds-sg`
   - **Description**: Điền `Allow PostgreSQL 5432 from ECS security group`
   - **VPC**: Chọn **`projectf-vpc`**.
3. Tại mục **Inbound rules**, bấm **`Add rule`**:
   - **Dòng 1**: **Type** chọn **`PostgreSQL`** (Port `5432`), **Source** chọn **`Custom`** → gõ `projectf-ecs-sg` và chọn Security Group **`projectf-ecs-sg`** vừa tạo ở mục 3.2.
   - **Dòng 2 (mở tạm để nạp SQL từ máy cá nhân ở mục `5.3.2`)**: Bấm **`Add rule`**, **Type** chọn **`PostgreSQL`** (Port `5432`), **Source** chọn **`Anywhere-IPv4`** (`0.0.0.0/0`). *(Ngay sau khi nạp xong file SQL ở mục `5.3.2`, chúng ta sẽ xóa dòng này đi để khóa kín Database).*
4. Bấm **`Create security group`**.

![Cấu hình Security Group rds-sg mở cổng 5432 từ projectf-ecs-sg và tạm thời Anywhere-IPv4](/images/5-Workshop/5.3-Network-and-Database/18-rds-sg-config.png)

![Tạo Security Group rds-sg thành công](/images/5-Workshop/5.3-Network-and-Database/19-rds-sg-created.png)

[Tài liệu tham khảo AWS về S3 Gateway Endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)
