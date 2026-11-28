---
title: "RDS PostgreSQL và nạp Schema"
weight: 2
chapter: false
pre: "<b>5.3.2. </b>"
---

Sau khi đã có mạng `projectf-vpc` và `rds-sg` ở mục `5.3.1`, chúng ta sẽ khởi tạo cơ sở dữ liệu **Amazon RDS for PostgreSQL** và nạp toàn bộ cấu trúc bảng cùng dữ liệu mẫu từ thư mục `./database/*`.

---

## Bước 1: Tạo DB Subnet Group trong mạng `projectf-vpc`

1. Trên thanh tìm kiếm **AWS Management Console**, bạn gõ **`RDS`** và mở dịch vụ **Aurora and RDS**.
2. Ở menu bên trái, bạn chọn **`Subnet groups`** → bấm nút màu cam **`Create DB subnet group`**.
3. Tại mục **Subnet group details**:
   - **Name**: Điền `projectf-rds-subnet-group`
   - **Description**: Điền `Subnet group for Project F RDS PostgreSQL`
   - **VPC**: Chọn **`projectf-vpc`**.
4. Tại mục **Add subnets**:
   - **Availability Zones**: Tích chọn cả **`ap-southeast-1a`** và **`ap-southeast-1b`**.
   - **Subnets**: Chọn 2 Private Subnets (`10.0.128.0/20` và `10.0.144.0/20`) *(Lưu ý: Nếu bạn muốn nạp trực tiếp file SQL từ ứng dụng DBeaver trên máy tính cá nhân mà không dùng Bastion Host trong VPC, bạn có thể chọn 2 Public Subnets trong thời gian nạp SQL đầu tiên, sau đó khóa kín Inbound `rds-sg` chỉ nhận từ `projectf-ecs-sg`)*.
5. Bấm nút **`Create`**.

![Tạo DB Subnet Group cho Amazon RDS trong projectf-vpc](/images/5-Workshop/5.3-Network-and-Database/06-create-rds-subnet-group.png)
*(Hình 5.3.6: Điền tên `projectf-rds-subnet-group`, chọn `projectf-vpc` và 2 Subnets trải qua 2 AZ)*

---

## Bước 2: Khởi tạo Amazon RDS for PostgreSQL (`project-f-database-1`)

1. Ở menu bên trái của **RDS**, bạn chọn **`Databases`** → bấm nút màu cam **`Create database`**.
2. Tại mục **Choose a database creation method**, chọn **`Standard create`**.
3. Tại mục **Engine options**:
   - **Engine type**: Chọn **`PostgreSQL`**.
   - **Engine version**: Chọn **`PostgreSQL 18`** (hoặc bản `16.x`/`17.x`/`18.x` mặc định mới nhất).
4. Tại mục **Templates**: Chọn **`Free tier`** (hoặc **`Sandbox / Dev/Test`** nếu tài khoản đã qua 12 tháng đầu).
5. Tại mục **Availability and durability**: Nếu mục này hiển thị, chọn **`Single-AZ DB instance deployment (1 instance)`**.
6. Tại mục **Settings**:
   - **DB instance identifier**: Điền `project-f-database-1`
   - **Master username**: Điền `postgres`
   - **Credentials management**: Chọn **`Self managed`** (bỏ tích *Manage master credentials in AWS Secrets Manager*).
   - **Master password** & **Confirm master password**: Nhập một mật khẩu mạnh của bạn (ví dụ: `ProjectF_DbPass_2026!`) và **ghi chú lại mật khẩu này** để lát nữa chúng ta lưu vào SSM Parameter Store.
7. Tại mục **Instance configuration**:
   - Chọn dòng **`Burstable classes (includes t classes)`** → chọn **`db.t4g.micro`** (`2 vCPUs`, `1 GiB RAM`).
8. Tại mục **Storage**:
   - **Storage type**: Chọn **`General Purpose SSD (gp2)`** (hoặc `gp3`).
   - **Allocated storage**: Điền `20` GiB.
   - Mở rộng *Storage autoscaling* và **bỏ tích** `Enable storage autoscaling` để kiểm soát cố định dung lượng trong bài lab.
9. Tại mục **Connectivity**:
   - **Compute resource**: Chọn **`Don't connect to an EC2 compute resource`**.
   - **Virtual private cloud (VPC)**: Chọn **`projectf-vpc`**.
   - **DB subnet group**: Chọn **`projectf-rds-subnet-group`**.
   - **Public access**:
     - Chọn **`No`** để cô lập hoàn toàn trong VPC *(hoặc tạm chọn **`Yes`** nếu bạn kết nối thẳng từ DBeaver trên máy cá nhân để chạy file SQL khởi tạo ở Bước 3, sau đó bấm `Modify` chuyển lại về **`No`** ngay khi nạp xong để không phát sinh phí Public IPv4)*.
   - **VPC security group (firewall)**: Chọn **`Choose existing`** → gỡ bỏ group `default` và chọn **`rds-sg`**.
10. Mở rộng mục **Additional configuration**:
    - **Initial database name**: Điền `project_f_db` *(hoặc giữ mặc định `postgres` theo chuỗi JDBC của bạn)*.
    - **Backup**: Đặt **Backup retention period** là `1 day`.
    - **Encryption**: Giữ tích **`Enable encryption`**.
11. Kéo xuống cuối trang và bấm nút **`Create database`**. Quá trình khởi tạo sẽ mất khoảng 5–7 phút cho đến khi cột **Status** chuyển sang màu xanh **`Available`**.

![Khởi tạo RDS PostgreSQL db.t4g.micro gắn rds-sg](/images/5-Workshop/5.3-Network-and-Database/07-create-rds-postgres-instance.png)
*(Hình 5.3.7: Cấu hình `project-f-database-1` với `db.t4g.micro`, `20 GiB`, gắn `projectf-vpc` và `rds-sg`)*

12. Khi trạng thái đã là **`Available`**, bạn bấm vào tên **`project-f-database-1`**, nhìn vào tab **`Connectivity & security`** và copy lại địa chỉ **Endpoint** (ví dụ: `project-f-database-1.xxxx.ap-southeast-1.rds.amazonaws.com`).

---

## Bước 3: Nạp file SQL khởi tạo Schema và dữ liệu mẫu (`./database/*`) bằng DBeaver

Khi RDS đã sẵn sàng, chúng ta sẽ chạy file SQL khởi tạo toàn bộ bảng, view, hàm liên kết Cognito và dữ liệu mẫu từ thư mục `./database/*` của dự án:

1. Mở phần mềm **DBeaver** (hoặc **pgAdmin 4**) trên máy tính cá nhân của bạn → bấm biểu tượng **`New Database Connection`** → chọn **`PostgreSQL`** → bấm **`Next`**.
2. Tại tab **Main**, bạn điền các ô:
   - **Host**: Dán địa chỉ **Endpoint** của RDS vừa copy ở Bước 2.
   - **Port**: `5432`
   - **Database**: `postgres` (hoặc `project_f_db`).
   - **Username**: `postgres`
   - **Password**: Nhập mật khẩu Master Password bạn đã đặt ở Bước 2.
3. Chuyển sang tab **`SSL`** (nằm ngay cạnh tab *Main*):
   - Tích chọn **`Use SSL`** và chọn **SSL mode** là **`require`**.
4. Bấm nút **`Test Connection...`** để xác nhận kết nối thành công → bấm **`Finish`**.
5. Chuột phải vào kết nối RDS vừa tạo trong DBeaver → chọn **`SQL Editor` → `New SQL Script`**:
   - **Chạy file khởi tạo Schema thống nhất**: Mở file khởi tạo trong thư mục `./database/` (tải từ bản Fork GitHub của bạn), dán vào cửa sổ SQL Editor và bấm **`Execute SQL Script` (`Alt + X`)** để tạo đầy đủ bảng, enum, view và các hàm `projectf_private.*` tương thích với Amazon Cognito.
   - **Chạy file dữ liệu mẫu (Seed)**: Tiếp tục mở file seed trong thư mục `./database/` và bấm **`Execute SQL Script` (`Alt + X`)** để nạp dữ liệu câu lạc bộ, mùa sự kiện và tài khoản quản trị mẫu.

![Kết nối DBeaver tới Amazon RDS và chạy script khởi tạo cùng dữ liệu seed trong thư mục database](/images/5-Workshop/5.3-Network-and-Database/08-dbeaver-run-init-and-seed-sql.png)
*(Hình 5.3.8: Kết nối DBeaver tới Endpoint của RDS với `SSL mode = require` và thực thi 2 file SQL khởi tạo & seed từ thư mục `./database/*`)*

---

## Bước 4: Khóa lại quyền truy cập riêng tư cho RDS sau khi nạp xong SQL

Ngay sau khi nạp xong 2 file SQL trên DBeaver:
1. Bạn vào lại **VPC → Security groups → `rds-sg` → Edit inbound rules**: Xóa dòng `My IP` tạm thời (nếu có), chỉ giữ lại **duy nhất 1 dòng** cho phép cổng `5432` từ **`projectf-ecs-sg`**.
2. Nếu ở Bước 2 bạn có bật tạm `Public access = Yes` để nạp SQL từ máy cá nhân, bạn vào **RDS → Databases → `project-f-database-1` → Modify** → chuyển **Public access** về **`No`** → chọn **`Apply immediately`** để thu hồi ngay Public IPv4 và đảm bảo Database hoàn toàn cô lập với Internet.
