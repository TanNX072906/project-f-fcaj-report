---
title: "ECR, ALB và ECS Fargate"
weight: 3
chapter: false
pre: "<b>5.4.3. </b>"
---

Khi đã có đầy đủ Database (`5.3.2`), S3 Bucket (`5.4.1`) và Cognito / SES / SSM / IAM Roles (`5.4.2`), bây giờ chúng ta sẽ tạo kho chứa Docker image (**Amazon ECR**), bộ cân bằng tải (**ALB**) và cụm container phi máy chủ (**Amazon ECS Fargate**).

---

## Bước 1: Tạo Amazon ECR Repository (`project-f-backend`)

1. Trên thanh tìm kiếm **AWS Management Console** (Region **`Asia Pacific (Singapore) ap-southeast-1`**), bạn gõ **`ECR`** và mở dịch vụ **Elastic Container Registry**.
2. Ở menu bên trái, dưới mục *Private registry*, bạn chọn **`Repositories`** → bấm nút màu cam **`Create repository`**.
3. Tại mục **General settings**:
   - **Repository name**: Điền `project-f-backend`
   - **Image tag mutability**: Giữ mặc định **`Mutable`**.
   - **Encryption settings**: Giữ mặc định **`AES-256`**.
4. Bấm nút **`Create repository`**.
5. *(Tối ưu chi phí)* Bấm vào tên repository **`project-f-backend`** vừa tạo → ở menu bên trái chọn **`Lifecycle Policy`** → bấm **`Create rule`**:
   - **Rule priority**: `1`
   - **Rule description**: `Remove untagged images after 1 day`
   - **Image status**: Chọn **`Untagged`**.
   - **Match criteria**: Chọn **`Days since image created`** → điền **`1`** `Days` → bấm **`Save`**.
6. Quay lại danh sách **Repositories** và copy lại chuỗi **`URI`** của `project-f-backend` (có dạng `<ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/project-f-backend`).

![Tạo ECR Repository project-f-backend và cấu hình Lifecycle Policy](../../../images/5-Workshop/5.4-deploy/4.2.8.1-ecr.png)
![Tạo ECR Repository project-f-backend và cấu hình Lifecycle Policy](../../../images/5-Workshop/5.4-deploy/4.2.8.2-ecr.png)
![Tạo ECR Repository project-f-backend và cấu hình Lifecycle Policy](../../../images/5-Workshop/5.4-deploy/4.2.8.3-ecr.png)
![Tạo ECR Repository project-f-backend và cấu hình Lifecycle Policy](../../../images/5-Workshop/5.4-deploy/4.2.8.4-ecr.png)
![Tạo ECR Repository project-f-backend và cấu hình Lifecycle Policy](../../../images/5-Workshop/5.4-deploy/4.2.8.5-ecr.png)
![Tạo ECR Repository project-f-backend và cấu hình Lifecycle Policy](../../../images/5-Workshop/5.4-deploy/4.2.8.6-ecr.png)
*(Hình 5.4.9: Tạo Private repository `project-f-backend` trên Amazon ECR và lưu lại địa chỉ URI)*

---

## Bước 2: Tạo CloudWatch Log Group (`/ecs/project-f-backend`)

Để container Fargate có nơi ghi log ngay từ giây khởi động đầu tiên (và tự động xóa log cũ sau 7 ngày để không vượt hạn mức Free Tier):

1. Trên thanh tìm kiếm **AWS Console**, bạn gõ **`CloudWatch`** và mở dịch vụ.
2. Ở menu bên trái, mở mục **`Logs` → `Log Management`** → bấm nút **`Create log group`**:
   - **Log group name**: Điền chính xác `/ecs/project-f-backend`
   - **Retention setting**: Chọn **`1 week (7 days)`**.
   - **Log class**: Chọn **`Standard`**.
3. Bấm nút **`Create`**.

![Tạo CloudWatch Log Group /ecs/project-f-backend với Retention 7 ngày](../../../images/5-Workshop/5.4-deploy/4.2.9.1-cloudwatch.png)
![Tạo CloudWatch Log Group /ecs/project-f-backend với Retention 7 ngày](../../../images/5-Workshop/5.4-deploy/4.2.9.2-cloudwatch.png)
![Tạo CloudWatch Log Group /ecs/project-f-backend với Retention 7 ngày](../../../images/5-Workshop/5.4-deploy/4.2.9.3-cloudwatch.png)
*(Hình 5.4.10: Tạo Log Group `/ecs/project-f-backend` với thời gian lưu trữ `1 week (7 days)`)*

---

## Bước 3: Tạo Target Group và Application Load Balancer (`project-f-alb`)

### 3.1. Tạo Target Group kiểu `IP` (`project-f-backend-ecs`)

1. Trên thanh tìm kiếm **AWS Console**, bạn gõ **`Target Groups`** và mở dịch vụ **Target Groups**.
2. bấm nút **`Create target group`**.
3. Tại bước **Specify group details**:
   - **Choose a target type**: Chọn **`IP addresses`** *(bắt buộc phải chọn `IP addresses` cho ECS Fargate `awsvpc`)*.
   - **Target group name**: Điền `project-f-backend-ecs`
   - **Protocol : Port**: Chọn **`HTTP`** và điền Port **`8080`**.
   - **IP address type**: Chọn **`IPv4`**.
   - **VPC**: Chọn **`projectf-vpc`** (tạo ở mục `5.3.1`).
   - **Protocol version**: Giữ **`HTTP1`**.
4. Tại mục **Health checks**:
   - **Health check protocol**: `HTTP`
   - **Health check path**: Điền `/api/v3/api-docs` (hoặc `/api/swagger-ui/index.html`).
   - Mở rộng **Advanced health check settings**:
     - **Healthy threshold**: Điền `2`
     - **Unhealthy threshold**: Điền `3`
     - **Timeout**: Điền `5` seconds
     - **Interval**: Điền `15` seconds
     - **Success codes**: Điền `200`
5. Bấm **`Next`** → tại màn hình *Register targets*, bạn **không cần điền IP nào** (ECS Fargate sẽ tự động đăng ký IP của container vào đây) → bấm **`Next`** và **`Create target group`**.

![Tạo Target Group project-f-backend-ecs với Target type là IP addresses và cổng 8080](../../../images/5-Workshop/5.4-deploy/4.2.10.1-alb.png)
![Tạo Target Group project-f-backend-ecs với Target type là IP addresses và cổng 8080](../../../images/5-Workshop/5.4-deploy/4.2.10.2-alb.png)
![Tạo Target Group project-f-backend-ecs với Target type là IP addresses và cổng 8080](../../../images/5-Workshop/5.4-deploy/4.2.10.3-alb.png)
![Tạo Target Group project-f-backend-ecs với Target type là IP addresses và cổng 8080](../../../images/5-Workshop/5.4-deploy/4.2.10.4-alb.png)
*(Hình 5.4.11: Cấu hình Target Group `project-f-backend-ecs` kiểu `IP addresses`, cổng `8080` và Health check path `/api/v3/api-docs`)*

### 3.2. Tạo Application Load Balancer (`project-f-alb`)

1. Ở menu bên trái của **EC2** (dưới nhóm *Load Balancing*), bạn chọn **`Load Balancers`** → bấm nút **`Create load balancer`**.
2. Dưới thẻ **Application Load Balancer**, bấm nút **`Create`**:
   - **Load balancer name**: Điền `project-f-alb`
   - **Scheme**: Chọn **`Internet-facing`**.
   - **IP address type**: Chọn **`IPv4`**.
3. Tại mục **Network mapping**:
   - **VPC**: Chọn **`projectf-vpc`**.
   - **Mappings**: Tích chọn cả 2 AZ (`ap-southeast-1a` và `ap-southeast-1b`) và ở mỗi AZ hãy chọn đúng **Public Subnet** (`projectf-subnet-public1-ap-southeast-1a` và `projectf-subnet-public2-ap-southeast-1b`).
4. Tại mục **Security groups**:
   - Xóa group `default` và chọn **`alb-sg`** (đã khóa chỉ nhận kết nối từ CloudFront Prefix List ở mục `5.3.1`).
5. Tại mục **Listeners and routing**:
   - **Protocol : Port**: `HTTP : 80`
   - **Default action**: Chọn *Forward to target groups* → chọn **`project-f-backend-ecs`**.
6. Kéo xuống cuối trang và bấm nút **`Create load balancer`**. Sau khi tạo xong, bạn lưu lại địa chỉ **DNS name** của `project-f-alb` (ví dụ: `project-f-alb-xxxx.ap-southeast-1.elb.amazonaws.com`) để lát nữa gắn làm Origin cho CloudFront.

![Tạo Application Load Balancer project-f-alb trên 2 Public Subnets gắn alb-sg](../../../images/5-Workshop/5.4-deploy/4.2.10.5-alb.png)
![Tạo Application Load Balancer project-f-alb trên 2 Public Subnets gắn alb-sg](../../../images/5-Workshop/5.4-deploy/4.2.10.6-alb.png)
![Tạo Application Load Balancer project-f-alb trên 2 Public Subnets gắn alb-sg](../../../images/5-Workshop/5.4-deploy/4.2.10.7-alb.png)
![Tạo Application Load Balancer project-f-alb trên 2 Public Subnets gắn alb-sg](../../../images/5-Workshop/5.4-deploy/4.2.10.8-alb.png)
![Tạo Application Load Balancer project-f-alb trên 2 Public Subnets gắn alb-sg](../../../images/5-Workshop/5.4-deploy/4.2.10.9-alb.png)
![Tạo Application Load Balancer project-f-alb trên 2 Public Subnets gắn alb-sg](../../../images/5-Workshop/5.4-deploy/4.2.10.10-alb.png)
*(Hình 5.4.12: Khởi tạo `project-f-alb` trên 2 Public Subnets, gắn `alb-sg` và chuyển tiếp `HTTP:80` về `project-f-backend-ecs`)*

---

## Bước 4: Tạo ECS Cluster và đăng ký Task Definition (`project-f-backend-task`)

### 4.1. Tạo ECS Cluster (`project-f-cluster`)

1. Trên thanh tìm kiếm **AWS Console**, bạn gõ **`ECS`** và mở dịch vụ **Elastic Container Service**.
2. Ở menu bên trái, chọn **`Clusters`** → bấm nút màu cam **`Create cluster`**:
   - **Cluster name**: Điền `project-f-cluster`
   - **Infrastructure**: Giữ tích chọn **`Fargate only (serverless)`**.
3. Bấm nút **`Create`**.

### 4.2. Đăng ký Task Definition (`project-f-backend-task`)

1. Ở menu bên trái của **ECS**, bạn chọn **`Task definitions`** → bấm **`Create new task definition`** → chọn **`Create new task definition with JSON`**.
2. Xóa nội dung mẫu và dán đoạn JSON dưới đây vào khung soạn thảo (nhớ thay các thông số `<ACCOUNT_ID>`, `<RDS_ENDPOINT>`, `<TEN_BUCKET_S3_MEDIA_CUA_BAN>`, `<COGNITO_USER_POOL_ID>`, `<COGNITO_APP_CLIENT_ID>` và `<EMAIL_SES_DA_VERIFIED>` bằng đúng giá trị bạn đã tạo ở các bước trước):

```json
{
  "family": "project-f-backend-task",
  "networkMode": "awsvpc",
  "requiresCompatibilities": [
    "FARGATE"
  ],
  "cpu": "256",
  "memory": "1024",
  "executionRoleArn": "arn:aws:iam::<ACCOUNT_ID>:role/ecsTaskExecutionRole",
  "taskRoleArn": "arn:aws:iam::<ACCOUNT_ID>:role/project-f-ecs-task-role",
  "runtimePlatform": {
    "cpuArchitecture": "X86_64",
    "operatingSystemFamily": "LINUX"
  },
  "containerDefinitions": [
    {
      "name": "backend",
      "image": "<ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/project-f-backend:latest",
      "essential": true,
      "portMappings": [
        {
          "name": "backend-8080-tcp",
          "containerPort": 8080,
          "hostPort": 8080,
          "protocol": "tcp"
        }
      ],
      "environment": [
        { "name": "SERVER_PORT", "value": "8080" },
        { "name": "DB_URL", "value": "jdbc:postgresql://<RDS_ENDPOINT>:5432/postgres?sslmode=require" },
        { "name": "DB_USERNAME", "value": "postgres" },
        { "name": "JPA_DDL_AUTO", "value": "validate" },
        { "name": "AWS_REGION", "value": "ap-southeast-1" },
        { "name": "AWS_S3_BUCKET", "value": "<TEN_BUCKET_S3_MEDIA_CUA_BAN>" },
        { "name": "AWS_S3_PRESIGN_EXPIRATION_MINUTES", "value": "10" },
        { "name": "AWS_COGNITO_REGION", "value": "ap-southeast-1" },
        { "name": "AWS_COGNITO_USER_POOL_ID", "value": "<COGNITO_USER_POOL_ID>" },
        { "name": "AWS_COGNITO_CLIENT_ID", "value": "<COGNITO_APP_CLIENT_ID>" },
        { "name": "AWS_COGNITO_JWK_SET_URI", "value": "https://cognito-idp.ap-southeast-1.amazonaws.com/<COGNITO_USER_POOL_ID>/.well-known/jwks.json" },
        { "name": "AWS_COGNITO_ISSUER_URI", "value": "https://cognito-idp.ap-southeast-1.amazonaws.com/<COGNITO_USER_POOL_ID>" },
        { "name": "AWS_SES_FROM_EMAIL", "value": "<EMAIL_SES_DA_VERIFIED>" },
        { "name": "AI_PROVIDER", "value": "bedrock" },
        { "name": "AWS_BEDROCK_REGION", "value": "ap-southeast-2" },
        { "name": "AWS_BEDROCK_MODEL_FAST", "value": "apac.anthropic.claude-3-haiku-20240307-v1:0" },
        { "name": "AWS_BEDROCK_MODEL_DEEP", "value": "apac.anthropic.claude-3-5-sonnet-20241022-v2:0" }
      ],
      "secrets": [
        {
          "name": "DB_PASSWORD",
          "valueFrom": "arn:aws:ssm:ap-southeast-1:<ACCOUNT_ID>:parameter/project-f/prod/DB_PASSWORD"
        },
        {
          "name": "GEMINI_API_KEY",
          "valueFrom": "arn:aws:ssm:ap-southeast-1:<ACCOUNT_ID>:parameter/project-f/prod/GEMINI_API_KEY"
        }
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/project-f-backend",
          "awslogs-region": "ap-southeast-1",
          "awslogs-stream-prefix": "ecs"
        }
      }
    }
  ]
}
```
3. Bấm nút **`Create`** ở cuối trang để lưu bản Revision 1 của Task Definition `project-f-backend-task`.

![Đăng ký ECS Task Definition project-f-backend-task bằng JSON](../../../images/5-Workshop/5.4-deploy/4.2.11.1-cluster.png)
![Đăng ký ECS Task Definition project-f-backend-task bằng JSON](../../../images/5-Workshop/5.4-deploy/4.2.11.2-cluster.png)
![Đăng ký ECS Task Definition project-f-backend-task bằng JSON](../../../images/5-Workshop/5.4-deploy/4.2.11.3-cluster.png)
![Đăng ký ECS Task Definition project-f-backend-task bằng JSON](../../../images/5-Workshop/5.4-deploy/4.2.11.4-cluster.png)
*(Hình 5.4.13: Dán cấu hình JSON của `project-f-backend-task` (`0.25 vCPU`, `1 GB RAM`) và bấm `Create`)*

---

## Bước 5: Tạo ECS Fargate Service (`project-f-backend-service`) kèm Auto Scaling

1. Ở menu bên trái của **ECS**, bạn chọn **`Clusters`** → bấm vào **`project-f-cluster`**.
2. Tại tab **`Services`**, bấm nút **`Create`**:
   - **Service name**: Điền `project-f-backend-service`
   - **Desired tasks**: Điền `1`.
   - **Compute options**: Chọn **`Launch type`** → chọn **`FARGATE`** (Version `LATEST`).
   - **Application type**: Chọn **`Service`**.
   - **Task definition → Family**: Chọn **`project-f-backend-task`** (Revision mới nhất).
3. Mở rộng mục **Deployment configuration**:
   - Tích chọn **`Use deployment circuit breaker`** và tích thêm **`Rollback on failure`**.
4. Mở rộng mục **Networking**:
   - **VPC**: Chọn **`projectf-vpc`**.
   - **Subnets**: Chọn 2 Public Subnets (`projectf-subnet-public1-ap-southeast-1a` và `projectf-subnet-public2-ap-southeast-1b`).
   - **Security group**: Xóa group `default` và chọn **`projectf-ecs-sg`**.
   - **Public IP**: Bắt buộc gạt sang **`Turned on`** *(để Fargate task có thể kéo image từ ECR và gọi ra Cognito, SES, Bedrock qua Internet Gateway mà không cần NAT Gateway)*.
5. Mở rộng mục **Load balancing**:
   - **Load balancer type**: Chọn **`Application Load Balancer`**.
   - Chọn **`Use an existing load balancer`** → chọn **`project-f-alb`**.
   - Chọn **`Use an existing listener`** → chọn **`80:HTTP`**.
   - Chọn **`Use an existing target group`** → chọn **`project-f-backend-ecs`**.
   - **Health check grace period**: Điền `120` seconds (giúp Spring Boot có đủ thời gian khởi động trước khi ALB kiểm tra sức khỏe).
6. Mở rộng mục **Service auto scaling (optional)**:
   - Tích chọn **`Use service auto scaling`**.
   - **Minimum number of tasks**: Điền `1`.
   - **Maximum number of tasks**: Điền `2`.
   - Bấm **`Add scaling policy`**:
     - **Policy type**: Chọn **`Target tracking`**.
     - **Policy name**: Điền `project-f-ecs-cpu-target-70`
     - **ECS service metric**: Chọn **`ECSServiceAverageCPUUtilization`**.
     - **Target value**: Điền `70`.
     - **Scale-out cooldown period**: `60` seconds; **Scale-in cooldown period**: `300` seconds.
7. Kéo xuống cuối trang và bấm nút **`Create`**.

![Khởi tạo ECS Fargate Service gắn ALB và Auto Scaling 1-2 tasks](../../../images/5-Workshop/5.4-deploy/4.2.12.1-fargate.png)
![Chọn Task definition family và Service name](../../../images/5-Workshop/5.4-deploy/4.2.12.2-fargate.png)
![Chọn Compute options Launch type Fargate](../../../images/5-Workshop/5.4-deploy/4.2.12.3-fargate.png)
![Cấu hình Deployment configuration với Health check grace period 120s và Circuit breaker](../../../images/5-Workshop/5.4-deploy/4.2.12.4-fargate.png)
![Cấu hình Networking chọn projectf-vpc, 2 Public Subnets, projectf-ecs-sg và Public IP Turned on](../../../images/5-Workshop/5.4-deploy/4.2.12.5-fargate.png)
![Cấu hình Load balancing chọn Application Load Balancer project-f-alb](../../../images/5-Workshop/5.4-deploy/4.2.12.6-fargate.jpg)
![Chọn Target group project-f-backend-ecs và Health check /api/v3/api-docs](../../../images/5-Workshop/5.4-deploy/4.2.12.7-fargate.png)
![Cấu hình Service auto scaling 1-2 tasks Target tracking CPU 70%](../../../images/5-Workshop/5.4-deploy/4.2.12.8-fargate.jpg)
![Hoàn tất Scale-in cooldown 300s và bấm Create Service](../../../images/5-Workshop/5.4-deploy/4.2.12.9-fargate.png)
*(Hình 5.4.14: Cấu hình `project-f-backend-service` trên 2 Public Subnets với `Public IP = Turned on`, gắn `project-f-ecs-sg`, `project-f-backend-ecs` và Auto Scaling `1–2 tasks`)*

> **Lưu ý**: Ngay lúc mới tạo Service, nếu bạn chưa chạy GitHub Actions lần nào thì kho ECR `project-f-backend` đang trống (chưa có image `:latest`). Đừng lo! Ở mục **`5.4.4`** ngay tiếp theo, khi chúng ta bấm **`Run workflow`** trên bản Fork GitHub, GitHub Actions sẽ tự động build Docker image đẩy lên ECR và kích hoạt `project-f-backend-service` chuyển sang trạng thái **`Running / Healthy`**!

[Mẫu ECS Task Definition trong repo](https://github.com/kazetani-SE/Project-F/blob/main/docs/aws/ecs-task-definition.template.json) · [Tài liệu AWS về ALB trên ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/alb.html)
