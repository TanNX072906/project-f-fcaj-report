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

![Tìm kiếm và mở dịch vụ Aurora and RDS trên AWS Console](/images/5-Workshop/5.3-Network-and-Database/20-rds-search.jpg)

2. Ở menu bên trái, bạn chọn **`Subnet groups`** → bấm nút **`Create DB subnet group`** ở góc trên bên phải.

![Chọn Subnet groups và bấm Create DB subnet group](/images/5-Workshop/5.3-Network-and-Database/21-rds-subnet-groups-create-btn.png)

3. Tại mục **Subnet group details** và **Add subnets**:
   - **Name**: Điền `projectf-rds-subnet-group`
   - **Description**: Điền `Subnet group for Project F RDS PostgreSQL`
   - **VPC**: Chọn **`projectf-vpc`**.
   - **Availability Zones**: Chọn cả **`ap-southeast-1a`** và **`ap-southeast-1b`**.
   - **Subnets**: Chọn 2 Private Subnets (`projectf-subnet-private1-ap-southeast-1a` — `10.0.128.0/20` và `projectf-subnet-private2-ap-southeast-1b` — `10.0.144.0/20`).
   - Bấm nút **`Create`**.

![Điền thông tin projectf-rds-subnet-group và chọn 2 Private Subnets trên 2 AZ](/images/5-Workshop/5.3-Network-and-Database/22-rds-subnet-group-details.jpg)

4. Khi màn hình hiển thị **`Successfully created projectf-rds-subnet-group`** với trạng thái **`Complete`** là hoàn tất.

![Tạo DB Subnet Group projectf-rds-subnet-group thành công](/images/5-Workshop/5.3-Network-and-Database/23-rds-subnet-group-created.png)

---

## Bước 2: Khởi tạo Amazon RDS for PostgreSQL (`project-f-database-1`)

1. Ở menu bên trái của **RDS**, bạn chọn **`Databases`** → bấm nút **`Create database`** → chọn **`Full configuration`**.

![Bấm Create database và chọn Full configuration](/images/5-Workshop/5.3-Network-and-Database/24-rds-create-db-full-config.png)

2. Tại mục **Engine options**, **Choose a database creation method** và **Templates**:
   - **Engine type**: Chọn **`PostgreSQL`**.
   - **Choose a database creation method**: Chọn **`Full configuration`** (hoặc `Standard create`).
   - **Templates**: Chọn **`Dev/Test`** (hoặc **`Free tier`** nếu hiển thị).

![Chọn PostgreSQL, Full configuration và mẫu Dev/Test](/images/5-Workshop/5.3-Network-and-Database/25-rds-engine-template.png)

3. Tại mục **Availability and durability**: Chọn **`Single-AZ DB instance deployment (1 instance)`**.

![Chọn Single-AZ DB instance deployment (1 instance)](/images/5-Workshop/5.3-Network-and-Database/26-rds-single-az.jpg)

4. Tại mục **Settings** và **Credentials Settings**:
   - **Engine version**: Chọn **`PostgreSQL 18.3-R2`** (hoặc bản `18.x` mới nhất).
   - **DB instance identifier**: Điền `project-f-database-1`
   - **Master username**: Điền `postgres`
   - **Credentials management**: Chọn **`Self managed`**.

![Cấu hình Engine version, DB instance identifier và Self managed credentials](/images/5-Workshop/5.3-Network-and-Database/27-rds-settings-credentials.png)

5. Nhập **Master password** và **Confirm master password** (ghi chú lại mật khẩu này để lát nữa lưu vào SSM Parameter Store), giữ **`Password authentication`**.

![Nhập Master password và chọn Password authentication](/images/5-Workshop/5.3-Network-and-Database/28-rds-master-password.png)

6. Tại mục **Instance configuration** và **Storage**:
   - **DB instance class**: Chọn **`Burstable classes (includes t classes)`** → **Instance type**: Chọn **`db.t4g.micro`** (`2 vCPUs`, `1 GiB RAM`).
   - **Storage type**: Chọn **`General Purpose SSD (gp3)`** (hoặc `gp2`).
   - **Allocated storage**: Điền `20` GiB.

![Chọn Instance type db.t4g.micro và Storage gp3 20 GiB](/images/5-Workshop/5.3-Network-and-Database/29-rds-instance-storage.png)

7. Tại mục **Connectivity**:
   - **Compute resource**: Chọn **`Don't connect to an EC2 compute resource`**.
   - **Virtual private cloud (VPC)**: Chọn **`projectf-vpc`**.
   - **DB subnet group**: Chọn **`projectf-rds-subnet-group`**.

![Cấu hình Connectivity chọn projectf-vpc và projectf-rds-subnet-group](/images/5-Workshop/5.3-Network-and-Database/30-rds-connectivity-vpc.png)

8. Tiếp tục trong mục **Connectivity**:
   - **Public access**: Tạm chọn **`Yes`** nếu bạn cần kết nối từ DBeaver trên máy cá nhân để chạy file SQL khởi tạo ở Bước 3 *(sau khi nạp xong SQL, chúng ta sẽ chuyển về **`No`** ở Bước 4)*.
   - **VPC security group (firewall)**: Chọn **`Choose existing`** → gỡ bỏ group `default` và chọn **`rds-sg`**.
   - **Availability Zone**: Chọn **`ap-southeast-1a`**.

![Chọn Public access, gắn rds-sg và chọn Availability Zone ap-southeast-1a](/images/5-Workshop/5.3-Network-and-Database/31-rds-public-access-sg.jpg)

9. Mở rộng mục **Additional configuration**:
   - **Initial database name**: Điền `project_f_db`.
   - **Encryption**: Giữ tích **`Enable encryption`**.
   - **Backup**: Giữ tích **`Enable automated backup`**.

![Điền Initial database name là project_f_db và giữ Enable encryption](/images/5-Workshop/5.3-Network-and-Database/32-rds-additional-db-name.png)

   - **Backup retention period**: Chọn **`1 day`**.

![Đặt Backup retention period là 1 day](/images/5-Workshop/5.3-Network-and-Database/33-rds-backup-retention.png)

10. Kéo xuống cuối trang kiểm tra **Estimated monthly costs** và bấm nút **`Create database`**. Quá trình khởi tạo mất khoảng 5–7 phút cho đến khi cột **Status** chuyển sang **`Available`**.

![Kiểm tra chi phí ước tính và bấm nút Create database](/images/5-Workshop/5.3-Network-and-Database/34-rds-create-database-btn.png)

11. Khi trạng thái đã là **`Available`**, bạn bấm vào tên **`project-f-database-1`**, nhìn vào tab **`Connectivity & security`** và copy lại địa chỉ **Endpoint** (ví dụ: `project-f-database-1.xxxx.ap-southeast-1.rds.amazonaws.com`).

---

## Bước 3: Mở tạm Route Table và nạp Schema + Seed (`./database/*`) bằng DBeaver

### 3.1. Mở tạm đường Internet Gateway trên Route Table của Private Subnet

Vì RDS đang nằm trong Private Subnet (`ap-southeast-1a`) không có đường ra Internet, để phần mềm DBeaver trên máy tính cá nhân có thể kết nối vào nạp file SQL lần đầu, bạn mở tạm 1 tuyến `0.0.0.0/0` tới Internet Gateway:

1. Trên thanh tìm kiếm **AWS Management Console**, bạn gõ **`Route Table`** và chọn mục **Route table**.

![Tìm kiếm và mở Route table trên AWS Console](/images/5-Workshop/5.3-Network-and-Database/35-route-table-search.jpg)

2. Tích chọn bảng định tuyến **`projectf-rtb-private1-ap-southeast-1a`** (tương ứng với Availability Zone của RDS) → chuyển sang tab **`Routes`** → bấm nút **`Edit routes`**.

![Chọn projectf-rtb-private1-ap-southeast-1a, mở tab Routes và bấm Edit routes](/images/5-Workshop/5.3-Network-and-Database/36-route-table-select-edit.png)

3. Bấm **`Add route`**, điền **Destination** là `0.0.0.0/0`, **Target** chọn **`Internet Gateway`** → chọn **`projectf-igw`** rồi bấm **`Save changes`** (xác nhận dòng `0.0.0.0/0` hiển thị trạng thái **`Active`**).

![Thêm tuyến tạm 0.0.0.0/0 trỏ tới Internet Gateway cho Private Subnet](/images/5-Workshop/5.3-Network-and-Database/37-route-table-igw-added.png)

### 3.2. Kết nối DBeaver và chạy 2 file SQL trong `./database/*`

1. Mở phần mềm **DBeaver** trên máy tính cá nhân của bạn → bấm biểu tượng **`New Database Connection`** → chọn **`PostgreSQL`** → bấm **`Next`**.
2. Tại tab **`Main`**, bạn điền lần lượt:
   - **Host**: Dán địa chỉ **Endpoint** của RDS vừa copy ở Bước 2.
   - **Port**: `5432`
   - **Database**: `project_f_db`.
   - **Username**: `postgres`
   - **Password**: Nhập mật khẩu Master Password bạn đã đặt ở Bước 2.
   - Ở góc trên bên phải khung cấu hình, bấm **`+ SSH, SSL, ...`** → chọn **`SSL`** để mở tab SSL.

![Điền thông tin kết nối PostgreSQL RDS trên tab Main của DBeaver và bật tab SSL](/images/5-Workshop/5.3-Network-and-Database/38-dbeaver-main-config.png)

3. Chuyển sang tab **`SSL`**:
   - Tại mục **Advanced → SSL mode**: Chọn **`require`**.
   - Bấm nút **`Test Connection ...`** ở góc dưới bên trái.

![Chọn SSL mode là require và bấm Test Connection trên DBeaver](/images/5-Workshop/5.3-Network-and-Database/39-dbeaver-ssl-require.png)

4. Khi hộp thoại hiển thị **`Connected` (`PostgreSQL 18.3`)**, bạn bấm **`OK`** → bấm **`OK / Finish`** để lưu kết nối.

![Kết nối DBeaver tới Amazon RDS PostgreSQL 18.3 thành công](/images/5-Workshop/5.3-Network-and-Database/40-dbeaver-connected.png)

5. Chuột phải vào kết nối RDS vừa tạo trong DBeaver → chọn **`SQL Editor` → `New SQL script`**.

![Mở cửa sổ New SQL script trên DBeaver](/images/5-Workshop/5.3-Network-and-Database/41-dbeaver-new-sql-script.jpg)

6. **Chạy file khởi tạo Schema (`database/init_database.sql`)**:
   - Mở file **`database/init_database.sql`** trên trang GitHub bản Fork của bạn và bấm nút **Copy raw file**.

![Mở file database/init_database.sql trên GitHub](/images/5-Workshop/5.3-Network-and-Database/42-github-init-database-sql.png)

   - Dán toàn bộ nội dung vào cửa sổ SQL Editor trên DBeaver.

![Dán nội dung init_database.sql vào DBeaver SQL Editor](/images/5-Workshop/5.3-Network-and-Database/43-dbeaver-paste-init-sql.jpg)

   - Bấm nút **Execute (`▶`)** (hoặc `Alt + X`) để thực thi toàn bộ script khởi tạo bảng, enum, view và các hàm `projectf_private.*`.

![Thực thi script init_database.sql thành công trên DBeaver](/images/5-Workshop/5.3-Network-and-Database/44-dbeaver-execute-init-sql.jpg)

   - Chuột phải vào cơ sở dữ liệu **`project_f_db`** ở cột bên trái → chọn **`Refresh` (`F5`)** để kiểm tra đã xuất hiện đủ schema **`projectf_private`** và toàn bộ các bảng trong **`public`**.

![Refresh database project_f_db trên DBeaver](/images/5-Workshop/5.3-Network-and-Database/45-dbeaver-refresh-db.png)

![Xác nhận schema projectf_private và các bảng trong public đã được tạo](/images/5-Workshop/5.3-Network-and-Database/46-dbeaver-schemas-tables-created.png)

7. **Chạy file dữ liệu mẫu (`database/seed.sql`)**:
   - Mở file **`database/seed.sql`** trên GitHub và bấm nút **Copy raw file**.

![Copy file database/seed.sql trên GitHub](/images/5-Workshop/5.3-Network-and-Database/47-github-seed-sql.jpg)

   - Dán vào cửa sổ SQL Editor trên DBeaver và bấm **Execute (`▶`)** để nạp dữ liệu mẫu cho các phân hệ.

![Thực thi script seed.sql thành công trên DBeaver](/images/5-Workshop/5.3-Network-and-Database/48-dbeaver-execute-seed-sql.jpg)

   - Chạy thử câu lệnh `SELECT * FROM club_members;` để xác nhận dữ liệu mẫu đã được nạp đầy đủ vào Amazon RDS.

![Kiểm tra dữ liệu mẫu trong bảng club_members trên DBeaver](/images/5-Workshop/5.3-Network-and-Database/49-dbeaver-verify-club-members.jpg)

8. **Đổi Email cho tài khoản Admin (`PRESIDENT`) sang email thật của bạn**:
   - Trong `seed.sql` có sẵn 1 tài khoản quản trị riêng **`AD000001`** (`System Admin`, quyền `PRESIDENT`, email mặc định `admin@projectf.local`).
   - Bạn chạy ngay câu lệnh sau trên DBeaver để đổi email của tài khoản Admin sang **email cá nhân của bạn** *(để lát nữa khi tạo user cùng email này trên Amazon Cognito ở mục `5.4.2` với mật khẩu `Admin32527151`, hệ thống sẽ tự động liên kết `auth_user_id` ngay ở lần đăng nhập đầu tiên)*:
     ```sql
     UPDATE club_members
     SET email = 'email-cua-ban@gmail.com'
     WHERE student_id = 'AD000001';
     ```

![Cập nhật email cho tài khoản Admin AD000001 trên DBeaver](/images/5-Workshop/5.3-Network-and-Database/50-dbeaver-update-admin-email.png)

---

## Bước 4: Khóa lại quyền truy cập riêng tư cho RDS sau khi nạp xong SQL

Ngay sau khi nạp xong 2 file SQL trên DBeaver, bạn đóng toàn bộ đường mở tạm để cô lập 100% cơ sở dữ liệu với Internet:

### 4.1. Xóa tuyến Internet Gateway tạm trên Route Table

1. Trên thanh tìm kiếm **AWS Console**, gõ **`Route Table`** và mở mục **Route table**.

![Tìm kiếm Route table trên AWS Console](/images/5-Workshop/5.3-Network-and-Database/51-lock-rtb-search.jpg)

2. Tích chọn **`projectf-rtb-private1-ap-southeast-1a`** → tab **`Routes`** → bấm **`Edit routes`**.

![Chọn projectf-rtb-private1-ap-southeast-1a và bấm Edit routes](/images/5-Workshop/5.3-Network-and-Database/52-lock-rtb-select-edit.jpg)

3. Tại dòng `0.0.0.0/0` trỏ tới Internet Gateway, bấm **`Remove`** → bấm **`Save changes`**.

![Xóa tuyến 0.0.0.0/0 tới Internet Gateway và bấm Save changes](/images/5-Workshop/5.3-Network-and-Database/53-lock-rtb-remove-igw.png)

![Cập nhật Route table thành công — Private Subnet không còn đường ra Internet](/images/5-Workshop/5.3-Network-and-Database/54-lock-rtb-updated.png)

### 4.2. Xóa rule mở tạm `Anywhere-IPv4` trên `rds-sg`

1. Tìm **`Security Group`** trên thanh tìm kiếm AWS Console → mở **`Security groups`** và lọc `rds` để chọn **`rds-sg`**.

![Tìm kiếm Security groups trên AWS Console](/images/5-Workshop/5.3-Network-and-Database/55-lock-sg-search.jpg)

![Chọn Security Group rds-sg trong danh sách](/images/5-Workshop/5.3-Network-and-Database/56-lock-sg-list.png)

2. Tại tab **`Inbound rules`**, bấm **`Edit inbound rules`**.

![Bấm Edit inbound rules trên rds-sg](/images/5-Workshop/5.3-Network-and-Database/57-lock-sg-edit-inbound.png)

3. Bấm **`Delete`** ở dòng `0.0.0.0/0` (chỉ giữ lại **duy nhất 1 dòng** cho phép cổng `5432` từ **`projectf-ecs-sg`**) → bấm **`Save rules`**.

![Xóa rule 0.0.0.0/0 và bấm Save rules](/images/5-Workshop/5.3-Network-and-Database/58-lock-sg-delete-anywhere.png)

![Khóa rds-sg thành công — chỉ còn 1 Inbound rule từ projectf-ecs-sg](/images/5-Workshop/5.3-Network-and-Database/59-lock-sg-saved.png)

### 4.3. Tắt `Public access` trên Amazon RDS (`Not publicly accessible`)

1. Tìm **`RDS`** trên thanh tìm kiếm AWS Console → mở **`Aurora and RDS` → `Databases`**.

![Tìm kiếm Aurora and RDS trên AWS Console](/images/5-Workshop/5.3-Network-and-Database/60-lock-rds-search.jpg)

2. Tích chọn **`project-f-database-1`** → bấm nút **`Modify`** ở góc trên bên phải.

![Chọn project-f-database-1 và bấm nút Modify](/images/5-Workshop/5.3-Network-and-Database/61-lock-rds-modify-btn.png)

3. Kéo xuống mục **Connectivity → Additional configuration → Public access**, chuyển sang **`Not publicly accessible`** → kéo xuống cuối trang bấm **`Continue`**.

![Chuyển Public access về Not publicly accessible](/images/5-Workshop/5.3-Network-and-Database/62-lock-rds-not-public.png)

4. Tại màn hình **Summary of modifications**, chọn **`Apply immediately`** → bấm **`Modify DB instance`**.

![Chọn Apply immediately và bấm Modify DB instance](/images/5-Workshop/5.3-Network-and-Database/63-lock-rds-apply-immediately.png)

5. Khi màn hình hiển thị thông báo xanh **`Successfully modified project-f-database-1`** là cơ sở dữ liệu đã được cô lập hoàn toàn trong Private Subnet.

![Cập nhật project-f-database-1 sang Not publicly accessible thành công](/images/5-Workshop/5.3-Network-and-Database/64-lock-rds-modified.png)
