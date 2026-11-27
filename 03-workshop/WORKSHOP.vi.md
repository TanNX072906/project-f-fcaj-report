# Hướng Dẫn Thực Hành Workshop Kỹ Thuật (End-to-End Lab Guide) — Project F

> **Chủ đề Workshop**: Triển khai Nền tảng Quản lý Sự kiện Đa Mùa Cloud-Native trên AWS với ECS Fargate Auto Scaling, CloudFront + WAF, S3 Pre-signed URLs và Amazon Bedrock Multi-Tier AI  
> **Phiên bản ngôn ngữ**: Tiếng Việt (`vi`) — *Xem bản Tiếng Anh tại [`WORKSHOP.en.md`](./WORKSHOP.en.md)*

---

## 1. Tổng Quan Về Workshop (Overview)

Trong bài thực hành Workshop này, bạn sẽ xây dựng từ đầu đến cuối (**End-to-End Reproducible**) hạ tầng sản xuất thực tế cho **Project F** trên nền tảng **Amazon Web Services (AWS)**:
- Phân phối giao diện **React 19 SPA** và **Spring Boot 3.3.4 REST API** dưới một tên miền HTTPS thống nhất qua **Amazon CloudFront**, **CloudFront Functions**, **Origin Access Control (OAC)** và bảo vệ lớp 7 bởi **AWS WAF**.
- Vận hành container phi máy chủ trên **Amazon ECS Fargate** đặt sau **Application Load Balancer**, tự động co giãn đa vùng khả dụng (**Application Auto Scaling** từ `1` lên `2` tasks qua `ap-southeast-1a` & `ap-southeast-1b`) với chuỗi khóa **Security Groups 3 lớp**.
- Cô lập **Amazon RDS for PostgreSQL 18** trong Private Subnet, giải phóng 100% tải tệp lớn sang **Amazon S3 Pre-signed URLs** đi qua **S3 Gateway VPC Endpoint** kèm chính sách lưu trữ lạnh **S3 Lifecycle**.
- Tích hợp **Amazon Cognito**, **Amazon SES v2**, định tuyến AI thông minh trên **Amazon Bedrock (`ap-southeast-2` Sydney)** kèm dự phòng **Google Gemini API**, triển khai CI/CD không khóa tĩnh bằng **GitHub Actions IAM OIDC**, và giám sát tự động qua **CloudWatch Alarms + Amazon SNS + AWS CloudTrail**.

---

## 2. Điều Kiện Tiên Quyết (Prerequisites)

1. **Tài khoản & Quyền hạn AWS**:
   - Tài khoản AWS đang hoạt động, khuyến nghị triển khai hạ tầng chính tại **`ap-southeast-1` (Singapore)**, AI Bedrock tại **`ap-southeast-2` (Sydney)** và WAF/CloudFront tại **`us-east-1` (Global)**.
   - IAM User / Role quản trị có quyền khởi tạo VPC, ECS, ECR, ELBv2, RDS, S3, CloudFront, WAFv2, Cognito, SESv2, Bedrock, SSM, CloudWatch, SNS, CloudTrail và IAM.
2. **Công cụ cài đặt trên máy trạm**:
   - **AWS CLI v2** (`>= 2.15`), **Git**, **Docker Desktop** (hỗ trợ `buildx`), **JDK 21**, **Maven 3.9+**, **Node.js 22/24+**.
   - Xác thực phiên làm việc:
     ```bash
     aws login # hoặc aws configure
     aws sts get-caller-identity
     ```

---

## 3. Kiến Trúc Chi Tiết & Luồng Dữ Liệu (Architecture & Data Flow)

*(Sơ đồ kiến trúc chuẩn AWS Icons tại [`../01-group-submission/project-f-architecture.xml`](../01-group-submission/project-f-architecture.xml))*

### 3.1. Luồng Xử Lý Thời Gian Thực (Runtime Flows `1 → 10`)
1. **`[1]` Users → AWS WAF (`project-f-waf`)**: Kiểm tra tốc độ truy cập (`<= 2,000 req/5m/IP`), lọc IP độc hại, SQLi và XSS trước khi chạm tới CDN.
2. **`[2]` AWS WAF → Amazon CloudFront (`E2LJYITZ24MT4R`) → S3 Web SPA (`project-f-fcode-web`)**: Mọi đường dẫn giao diện được hàm `project-f-spa-rewrite` viết lại về `/index.html` và đọc riêng tư từ S3 qua **OAC**.
3. **`[3]` Amazon CloudFront (`/api/*`) → Internet Gateway → ALB (`project-f-alb`)**: Chuyển tiếp các phương thức REST (`GET/POST/PUT/PATCH/DELETE/OPTIONS`) không lưu đệm (`CachingDisabled`). `alb-sg` chỉ mở cổng `80` cho **Prefix List `pl-31a34658`** của CloudFront.
4. **`[4]` ALB → ECS Fargate (`project-f-backend-service`)**: Chuyển tiếp tới cổng `8080` của Fargate container. Khi CPU trung bình `> 70%`, **Application Auto Scaling** tự động bật thêm container thứ 2 ở AZ còn lại.
5. **`[5]` ECS Fargate → Amazon Cognito**: Xác thực JWT Token và đồng bộ tài khoản thành viên CLB.
6. **`[6]` ECS Fargate → Amazon RDS PostgreSQL 18 (`projectf-database-1`)**: Kết nối mã hóa `?sslmode=require` tới cổng `5432` trong Private Subnet.
7. **`[7]` & `[8]` ECS Fargate ↔ S3 Media (`project-f-fcode`) ↔ Users**: Fargate sinh **Pre-signed PUT/GET URL** (đi nội bộ qua `projectf-vpce-s3`); trình duyệt người dùng upload/download tệp nhị phân trực tiếp với S3.
8. **`[9]` ECS Fargate → Amazon SES v2**: Gửi email thông báo qua STARTTLS SMTP (`587`) với tên miền xác thực `@sealfpthackathon.io.vn`.
9. **`[10]` ECS Fargate → Amazon Bedrock (`ap-southeast-2`)**: `AiModelRouter` gọi `apac.anthropic.claude-3-haiku-20240307-v1:0` (tác vụ nhanh) hoặc `apac.anthropic.claude-3-5-sonnet-20241022-v2:0` (báo cáo sâu), tự động fallback sang Gemini API nếu lỗi.

### 3.2. Luồng CI/CD Phi Khóa Tĩnh (Purple Flows `1 → 4`)
- **`[1]`** Lập trình viên đẩy code lên nhánh `main` trên GitHub.
- **`[2]`** **GitHub Actions** đổi OIDC JWT lấy quyền tạm thời của `project-f-github-actions-role`, build và đẩy Docker image lên **Amazon ECR**.
- **`[3]`** Cập nhật **ECS Task Definition** mới và kích hoạt Rolling Update có **Circuit Breaker Auto-Rollback**.
- **`[4]`** Build gói tĩnh Vite SPA, đồng bộ lên `project-f-fcode-web` và tạo CloudFront Invalidation `/*`.

### 3.3. Tuân Thủ 6 Trụ Cột AWS Well-Architected Framework
- **Operational Excellence**: CI/CD tự động theo đường dẫn thay đổi (`dorny/paths-filter`), Health Check đồng nhất `/api/v3/api-docs`, cảnh báo SNS tự động.
- **Security**: IAM OIDC, SSM `SecureString`, OAC, 3-Tier Security Groups khóa theo CloudFront Prefix List, CloudTrail đa vùng.
- **Reliability**: ECS Auto Scaling đa AZ, Circuit Breaker rollback, AI Multi-Provider Fallback (`Bedrock -> Gemini -> Heuristic`).
- **Performance Efficiency**: CloudFront nén Brotli/Gzip tại biên, S3 Pre-signed URL giải phóng I/O cho container, RDS `gp2/gp3` kèm Performance Insights.
- **Cost Optimization**: Không dùng NAT Gateway (tiết kiệm \$32.85/tháng), SSM Standard miễn phí, S3 & ECR Lifecycle tự động dọn/chuyển lạnh dữ liệu.
- **Sustainability**: Dùng vi xử lý AWS Graviton (`db.t4g.micro`) tiết kiệm điện năng và co giãn số lượng Fargate task về `1` ngoài giờ cao điểm.

### 3.4. Dự Toán Chi Phí & Chiến Lược Tối Ưu Vận Hành (Cost Estimation & Optimization)

- 🔗 **Link AWS Pricing Calculator công khai**: [https://calculator.aws/#/estimate?id=75880d1b64a6228dfacdbb4d2aae89d31dc4f24f](https://calculator.aws/#/estimate?id=75880d1b64a6228dfacdbb4d2aae89d31dc4f24f)

| Dịch vụ trên Pricing Calculator | Giá On-Demand (Tháng) | Chính sách AWS Free Tier khấu trừ | Thực tính sau Free Tier |
| :--- | :---: | :--- | :---: |
| **Amazon RDS PostgreSQL** (`db.t4g.micro` Single-AZ, 20GB) | **\$21.01** | Miễn phí `750h` + `20 GB` SSD + `20 GB` Backup (12 tháng đầu) | **\$0.00** |
| **Application Load Balancer** (`1 ALB` + LCU CLB) | **\$18.63** | Miễn phí `750h` ALB + `15 LCUs` (12 tháng đầu) | **\$0.00** |
| **Data Transfer** (`5 GB` Out ra Internet) | **\$0.60** | Miễn phí vĩnh viễn `100 GB/tháng` Outbound (Always Free) | **\$0.00** |
| **Amazon S3 Standard** (`20 GB`, `10k PUT`, `50k GET`) | **\$0.57** | Miễn phí `5 GB` đầu + `2,000 PUT` + `20,000 GET` (12 tháng đầu) | **\$0.43** |
| **Amazon CloudFront** (`1 GB` POST/PUT về Origin) | **\$0.06** | Đã miễn phí `1 TB` Out + `10M` HTTPS reqs + `2M` CF Functions | **\$0.06** |
| **AWS Fargate** (`0.25 vCPU`, `1 GB RAM`, `730h`) | **\$13.27** | Không có Free Tier riêng *(dùng `FARGATE_SPOT` giảm 70% còn ~\$3.98)* | **\$13.27** |
| **AWS WAF** (`1 WebACL` + `1 Rate Rule` + `4 Managed Groups`) | **\$10.12** | Không có Free Tier riêng *(có thể tắt ngoài mùa sự kiện)* | **\$10.12** |
| **TỔNG CỘNG (7 DỊCH VỤ CHÍNH)** | **\$74.09 / tháng** | **Tiết kiệm `-\$40.38 / tháng` (~62.8%) nhờ AWS Free Tier** | **\$33.46 / tháng** |

*(Các dịch vụ **Cognito `<10k MAU`**, **S3 Gateway Endpoint**, **SSM Parameter Store Standard**, **CloudWatch `<5GB` + 3 Alarms**, **SNS**, **CloudTrail**, **ECR `<500MB`**, **SES `<3,000 mail`** đều đạt **\$0.00** nhờ hạn mức Free Tier/Always Free; **Amazon Bedrock** trả theo token thực dùng ~\$1.13–\$1.50/tháng; toàn bộ hóa đơn hiện được khấu trừ về **\$0.00 thực trả** nhờ gói **\$200 AWS Promotional Credit**).*

**4 Phương Án Tối Ưu Chi Phí Trọng Tâm (Cost Optimization Pillars)**:
1. **Tận dụng AWS Free Tier**: Triệt tiêu hoàn toàn chi phí của RDS (\$21.01), ALB (\$18.63), CDN, Auth và bộ công cụ giám sát/bảo mật.
2. **Kiến trúc Serverless trả tiền theo lượt sử dụng**: Dùng **ECS Fargate Auto Scaling (`Min=1, Max=2`)**, **S3 + CloudFront SPA**, và định tuyến phân tầng **Bedrock (`Haiku` vs. `Sonnet v2`)** kèm Snapshot Cache trên PostgreSQL.
3. **Thiết lập vòng đời dữ liệu (Lifecycle Policies)**: Bật **S3 Lifecycle** chuyển dữ liệu mùa sự kiện cũ sang `Standard-IA` (30 ngày) và `Glacier` (90 ngày); đặt **ECR Lifecycle = 1 ngày** cho untagged images và **CloudWatch Retention = 7 ngày**.
4. **Right-sizing Compute & Tối ưu Mạng**: Giải phóng tải file lớn qua **S3 Pre-signed URLs** để chạy mượt trên `0.25 vCPU / 1 GB RAM`, dùng chip Graviton `db.t4g.micro`, và thay thế NAT Gateway đắt đỏ (\$32.85/tháng) bằng Security Group khóa Prefix List CloudFront + **S3 Gateway VPC Endpoint** miễn phí.

---

## 4. Hướng Dẫn Triển Khai Thực Hành Từng Bước (Step-by-Step Lab Guide)

### Bước 1: Khởi Tạo Mạng VPC Đa AZ, S3 Gateway Endpoint & Security Groups
```bash
export AWS_REGION="ap-southeast-1"

# 1.1. Tạo VPC (10.0.0.0/16) và bật DNS Hostnames
VPC_ID=$(aws ec2 create-vpc --cidr-block 10.0.0.0/16 --region $AWS_REGION \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=projectf-vpc}]' \
  --query 'Vpc.VpcId' --output text)
aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-hostnames "{\"Value\":true}"

# 1.2. Tạo 2 Public Subnets & 2 Private Subnets trên 2 AZ (1a & 1b)
PUB_1A=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.0.0.0/20 --availability-zone ap-southeast-1a --query 'Subnet.SubnetId' --output text)
PUB_1B=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.0.16.0/20 --availability-zone ap-southeast-1b --query 'Subnet.SubnetId' --output text)
PRIV_1A=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.0.128.0/20 --availability-zone ap-southeast-1a --query 'Subnet.SubnetId' --output text)
PRIV_1B=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.0.144.0/20 --availability-zone ap-southeast-1b --query 'Subnet.SubnetId' --output text)

# 1.3. Tạo Internet Gateway, Route Tables & S3 Gateway VPC Endpoint (Miễn phí)
IGW_ID=$(aws ec2 create-internet-gateway --query 'InternetGateway.InternetGatewayId' --output text)
aws ec2 attach-internet-gateway --vpc-id $VPC_ID --internet-gateway-id $IGW_ID
PUB_RTB=$(aws ec2 create-route-table --vpc-id $VPC_ID --query 'RouteTable.RouteTableId' --output text)
aws ec2 create-route --route-table-id $PUB_RTB --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW_ID
aws ec2 associate-route-table --subnet-id $PUB_1A --route-table-id $PUB_RTB
aws ec2 associate-route-table --subnet-id $PUB_1B --route-table-id $PUB_RTB

PRIV_RTB=$(aws ec2 create-route-table --vpc-id $VPC_ID --query 'RouteTable.RouteTableId' --output text)
aws ec2 associate-route-table --subnet-id $PRIV_1A --route-table-id $PRIV_RTB
aws ec2 associate-route-table --subnet-id $PRIV_1B --route-table-id $PRIV_RTB

aws ec2 create-vpc-endpoint --vpc-id $VPC_ID --service-name com.amazonaws.ap-southeast-1.s3 \
  --vpc-endpoint-type Gateway --route-table-ids $PUB_RTB $PRIV_RTB

# 1.4. Tạo chuỗi 3 Security Groups Least-Privilege (CloudFront -> ALB -> ECS -> RDS)
ALB_SG=$(aws ec2 create-security-group --group-name alb-sg --description "Allow CloudFront only" --vpc-id $VPC_ID --query 'GroupId' --output text)
aws ec2 authorize-security-group-ingress --group-id $ALB_SG \
  --ip-permissions "IpProtocol=tcp,FromPort=80,ToPort=80,PrefixListIds=[{PrefixListId=pl-31a34658,Description='CloudFront Origin Facing'}]"

ECS_SG=$(aws ec2 create-security-group --group-name projectf-ecs-sg --description "Allow ALB only" --vpc-id $VPC_ID --query 'GroupId' --output text)
aws ec2 authorize-security-group-ingress --group-id $ECS_SG --protocol tcp --port 8080 --source-group $ALB_SG

RDS_SG=$(aws ec2 create-security-group --group-name rds-sg --description "Allow ECS only" --vpc-id $VPC_ID --query 'GroupId' --output text)
aws ec2 authorize-security-group-ingress --group-id $RDS_SG --protocol tcp --port 5432 --source-group $ECS_SG
```

### Bước 2: Khởi Tạo Amazon RDS PostgreSQL 18 & SSM Parameter Store
```bash
# 2.1. Tạo DB Subnet Group trong Private Subnets & khởi tạo RDS Single-AZ
aws rds create-db-subnet-group --db-subnet-group-name projectf-rds-subnet-group \
  --db-subnet-group-description "Private subnets for Project F RDS" --subnet-ids $PRIV_1A $PRIV_1B

aws rds create-db-instance --db-instance-identifier projectf-database-1 \
  --db-instance-class db.t4g.micro --engine postgres --engine-version 18.3 \
  --master-username postgres --master-user-password "<STRONG_DB_PASSWORD>" \
  --allocated-storage 20 --db-subnet-group-name projectf-rds-subnet-group \
  --vpc-security-group-ids $RDS_SG --no-publicly-accessible \
  --storage-encrypted --deletion-protection --backup-retention-period 1

# 2.2. Lưu trữ bí mật an toàn trên SSM Parameter Store (Standard - Miễn phí)
aws ssm put-parameter --name "/project-f/prod/DB_PASSWORD" --type SecureString --value "<STRONG_DB_PASSWORD>"
aws ssm put-parameter --name "/project-f/prod/SPRING_MAIL_USERNAME" --type SecureString --value "<SES_SMTP_USER>"
aws ssm put-parameter --name "/project-f/prod/SPRING_MAIL_PASSWORD" --type SecureString --value "<SES_SMTP_PASS>"
aws ssm put-parameter --name "/project-f/prod/GEMINI_API_KEY" --type SecureString --value "<GEMINI_API_KEY>"
```

### Bước 3: Thiết Lập Amazon S3 (SPA Bucket + Media Bucket, CORS & Lifecycle)
```bash
# 3.1. Tạo 2 bucket và chặn tuyệt đối Public Access
for B in project-f-fcode project-f-fcode-web; do
  aws s3api create-bucket --bucket $B --region ap-southeast-1 --create-bucket-configuration LocationConstraint=ap-southeast-1
  aws s3api put-public-access-block --bucket $B \
    --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
done

# 3.2. Áp dụng CORS & Lifecycle Policy cho bucket lưu trữ tệp đính kèm
aws s3api put-bucket-cors --bucket project-f-fcode --cors-configuration file://docs/aws/s3-cors-policy.json
aws s3api put-bucket-lifecycle-configuration --bucket project-f-fcode --lifecycle-configuration file://docs/aws/s3-lifecycle-rule.json
```

### Bước 4: Cấu Hình Amazon Cognito, SES v2 & IAM Roles (Kèm Bedrock Sydney)
1. Khởi tạo **Cognito User Pool** (`AllowAdminCreateUserOnly=true`) và App Client `project-f-web-client`.
2. Xác thực domain email trên **Amazon SES v2** và tạo SMTP Credentials.
3. Gắn inline policy [`docs/aws/iam-ecs-task-s3-policy.json`](../07-aws-configs/iam-ecs-task-s3-policy.json) (bao gồm quyền S3, Cognito, SES và **Amazon Bedrock `InvokeModel` tại Sydney `ap-southeast-2`**) vào `project-f-ecs-task-role`; gắn quyền đọc `/project-f/prod/*` cho `ecsTaskExecutionRole`.

### Bước 5: Đẩy Image Lên ECR, Triển Khai ALB + ECS Fargate & Auto Scaling Đa AZ
```bash
# 5.1. Tạo ECR Repository kèm Lifecycle xóa untagged images sau 1 ngày
aws ecr create-repository --repository-name project-f-backend --region ap-southeast-1

# 5.2. Tạo ALB & Target Group đồng bộ Health Check tại /api/v3/api-docs
ALB_ARN=$(aws elbv2 create-load-balancer --name project-f-alb --subnets $PUB_1A $PUB_1B --security-groups $ALB_SG --query 'LoadBalancers[0].LoadBalancerArn' --output text)
TG_ARN=$(aws elbv2 create-target-group --name project-f-backend-ecs --protocol HTTP --port 8080 --vpc-id $VPC_ID --target-type ip \
  --health-check-path "/api/v3/api-docs" --healthy-threshold-count 2 --health-check-interval-seconds 15 --query 'TargetGroups[0].TargetGroupArn' --output text)
aws elbv2 create-listener --load-balancer-arn $ALB_ARN --protocol HTTP --port 80 --default-actions Type=forward,TargetGroupArn=$TG_ARN

# 5.3. Tạo ECS Cluster, đăng ký Task Definition (AI_PROVIDER=bedrock, AWS_BEDROCK_REGION=ap-southeast-2) & Fargate Service
aws ecs create-cluster --cluster-name project-f-cluster --capacity-providers FARGATE FARGATE_SPOT
aws ecs register-task-definition --cli-input-json file://docs/aws/ecs-task-definition.template.json
aws ecs create-service --cluster project-f-cluster --service-name project-f-backend-service \
  --task-definition project-f-backend-task --desired-count 1 --launch-type FARGATE \
  --deployment-configuration "deploymentCircuitBreaker={enable=true,rollback=true},maximumPercent=200,minimumHealthyPercent=100" \
  --network-configuration "awsvpcConfiguration={subnets=[$PUB_1A,$PUB_1B],securityGroups=[$ECS_SG],assignPublicIp=ENABLED}" \
  --load-balancers "targetGroupArn=$TG_ARN,containerName=backend,containerPort=8080"

# 5.4. Đăng ký Auto Scaling đa AZ (Min=1, Max=2 khi CPU > 70%)
aws application-autoscaling register-scalable-target --service-namespace ecs \
  --scalable-dimension ecs:service:DesiredCount \
  --resource-id service/project-f-cluster/project-f-backend-service --min-capacity 1 --max-capacity 2
aws application-autoscaling put-scaling-policy --policy-name project-f-ecs-cpu-target-70 \
  --service-namespace ecs --scalable-dimension ecs:service:DesiredCount \
  --resource-id service/project-f-cluster/project-f-backend-service --policy-type TargetTrackingScaling \
  --target-tracking-scaling-policy-configuration '{"TargetValue":70.0,"PredefinedMetricSpecification":{"PredefinedMetricType":"ECSServiceAverageCPUUtilization"},"ScaleOutCooldown":60,"ScaleInCooldown":300}'
```

### Bước 6: Thiết Lập CloudFront (OAC + Function) & AWS WAF (`project-f-waf`)
1. Tạo **AWS WAF WebACL** (`scope=CLOUDFRONT`, `region=us-east-1`) gồm Rate-based Rule (`2,000 req/5m/IP`), IP Reputation, Known Bad Inputs, SQLi và Common Rule Set (override `SizeRestrictions_BODY -> Count`).
2. Tạo **CloudFront Distribution** gắn `project-f-waf`:
   - Origin 1 (`Default (*)`): S3 `project-f-fcode-web` qua **OAC**, gắn **CloudFront Function `project-f-spa-rewrite`** ở sự kiện `viewer-request`.
   - Origin 2 (`/api/*`): ALB `project-f-alb` (`CachingDisabled`, `AllViewerExceptHostHeader`).

### Bước 7: Kết Nối GitHub Actions CI/CD Qua AWS IAM OIDC
1. Tạo IAM OIDC Provider `https://token.actions.githubusercontent.com` và role `project-f-github-actions-role` giới hạn điều kiện `token.actions.githubusercontent.com:sub = repo:kazetani-SE/Project-F:*`.
2. Khai báo secret `AWS_ROLE_ARN` trên GitHub; workflow [`.github/workflows/deploy.yaml`](https://github.com/kazetani-SE/Project-F/blob/main/.github/workflows/deploy.yaml) tự động phát hiện thư mục thay đổi (`frontend/` hoặc `backend/`) để triển khai độc lập.

### Bước 8: Giám Sát CloudWatch Alarms, Amazon SNS & AWS CloudTrail
```bash
SNS_ARN=$(aws sns create-topic --name project-f-ops-alerts --query 'TopicArn' --output text)
aws sns subscribe --topic-arn $SNS_ARN --protocol email --notification-endpoint "event.fcode.sys@gmail.com"

aws cloudwatch put-metric-alarm --alarm-name "project-f-alb-5xx-errors" --namespace "AWS/ApplicationELB" \
  --metric-name "HTTPCode_ELB_5XX_Count" --dimensions Name=LoadBalancer,Value=app/project-f-alb/<ALB_SUFFIX> \
  --statistic Sum --period 300 --evaluation-periods 1 --threshold 5 \
  --comparison-operator GreaterThanOrEqualToThreshold --alarm-actions $SNS_ARN

aws cloudtrail create-trail --name project-f-audit-trail --s3-bucket-name project-f-cloudtrail-499388132896 --is-multi-region-trail --enable-log-file-validation
aws cloudtrail start-logging --name project-f-audit-trail
```

---

## 5. Kiểm Thử, Đo Lường & Xác Thực (Testing & Validation)

1. **Kiểm tra End-to-End qua CDN & WAF**:
   ```bash
   curl -I https://d1tfb39o1ucbfq.cloudfront.net/
   curl -fsS https://d1tfb39o1ucbfq.cloudfront.net/api/v3/api-docs | head -c 300
   ```
   *(Kết quả mong đợi: Mã `HTTP/2 200` cho cả giao diện SPA và đặc tả OpenAPI).*
2. **Kiểm chứng Zero-Bypass Security Group**:
   - Thử gọi trực tiếp `http://project-f-alb-239816730.ap-southeast-1.elb.amazonaws.com/api/v3/api-docs` hoặc `http://<Fargate-Public-IP>:8080` từ mạng ngoài -> Request bị **Connection Timed Out** 100% do `alb-sg` chỉ mở cho CloudFront Prefix List và `projectf-ecs-sg` chỉ mở cho `alb-sg`.
3. **Kiểm chứng S3 Pre-signed Upload**:
   - Trên giao diện Web, tải lên 1 file PDF 10MB ở mục Tài liệu sự kiện -> Mở F12 Network Tab quan sát lệnh `PUT` đi thẳng lên `project-f-fcode.s3.ap-southeast-1.amazonaws.com` trả về `200 OK` kèm header `ETag`.
4. **Kiểm tra Logs, Alarms & Kịch bản Fallback AI**:
   - Theo dõi log trực tiếp: `aws logs tail /ecs/project-f-backend --follow`.
   - Kiểm thử lỗi / quá tải: Dùng `aws cloudwatch set-alarm-state --alarm-name project-f-alb-5xx-errors --state-value ALARM --state-reason "Workshop Alert Test"` -> Kiểm tra hộp thư nhận email cảnh báo tức thời từ **Amazon SNS**.

---

## 6. Quy Trình Dọn Dẹp Tài Nguyên Triệt Để (Clean-up Guide)

> **Cảnh báo quan trọng**: Thực hiện đầy đủ 8 bước theo đúng thứ tự phụ thuộc dưới đây sau khi hoàn tất bảo vệ đồ án để đảm bảo tài khoản AWS về mức **\$0.00/tháng**.

```bash
export AWS_REGION="ap-southeast-1"

# Bước 1: Gỡ WAF khỏi CloudFront, Disable & Xóa CloudFront Distribution + WAF WebACL
# (Chờ Status chuyển sang Deployed sau khi đặt Enabled=false rồi chạy delete-distribution)
aws wafv2 delete-web-acl --name project-f-waf --scope CLOUDFRONT --id <WAF_ID> --lock-token <LOCK_TOKEN> --region us-east-1

# Bước 2: Gỡ Auto Scaling, hạ DesiredCount=0 và xóa ECS Service + Cluster + ECR
aws ecs update-service --cluster project-f-cluster --service project-f-backend-service --desired-count 0 --region $AWS_REGION
aws ecs delete-service --cluster project-f-cluster --service project-f-backend-service --force --region $AWS_REGION
aws ecs delete-cluster --cluster project-f-cluster --region $AWS_REGION
aws ecr delete-repository --repository-name project-f-backend --force --region $AWS_REGION

# Bước 3: Xóa Application Load Balancer & Target Group
aws elbv2 delete-load-balancer --load-balancer-arn <ALB_ARN> --region $AWS_REGION
aws elbv2 delete-target-group --target-group-arn <TG_ARN> --region $AWS_REGION

# Bước 4: Tắt Deletion Protection và xóa RDS Instance (bỏ final snapshot nếu không cần giữ dữ liệu)
aws rds modify-db-instance --db-instance-identifier projectf-database-1 --no-deletion-protection --apply-immediately --region $AWS_REGION
aws rds delete-db-instance --db-instance-identifier projectf-database-1 --skip-final-snapshot --delete-automated-backups --region $AWS_REGION

# Bước 5: Dừng CloudTrail và làm rỗng + xóa toàn bộ S3 Buckets
aws cloudtrail delete-trail --name project-f-audit-trail --region $AWS_REGION
for B in project-f-fcode project-f-fcode-web project-f-cloudtrail-499388132896; do
  aws s3 rm s3://$B --recursive
  aws s3 rb s3://$B --force
done

# Bước 6: Xóa Cognito User Pool & SSM Parameters
aws cognito-idp modify-user-pool --user-pool-id ap-southeast-1_UXatbaZ41 --deletion-protection INACTIVE --region $AWS_REGION
aws cognito-idp delete-user-pool --user-pool-id ap-southeast-1_UXatbaZ41 --region $AWS_REGION
aws ssm delete-parameters --names /project-f/prod/DB_PASSWORD /project-f/prod/SPRING_MAIL_USERNAME /project-f/prod/SPRING_MAIL_PASSWORD /project-f/prod/GEMINI_API_KEY --region $AWS_REGION

# Bước 7: Xóa CloudWatch Alarms, Log Groups & SNS Topic
aws cloudwatch delete-alarms --alarm-names project-f-alb-5xx-errors project-f-ecs-cpu-high project-f-rds-cpu-high --region $AWS_REGION
aws logs delete-log-group --log-group-name /ecs/project-f-backend --region $AWS_REGION
aws sns delete-topic --topic-arn <SNS_ARN> --region $AWS_REGION

# Bước 8: Kiểm tra không còn Elastic IP mồ côi & xóa VPC Endpoints, Subnets, SGs, IGW, VPC
aws ec2 describe-addresses --region $AWS_REGION
```

---

## 7. Minh Chứng Sản Phẩm Chạy Thực Tế & Bài Học Kinh Nghiệm (Demo & Troubleshooting)

- **Link Production Hoạt Động Thực Tế**: https://d1tfb39o1ucbfq.cloudfront.net
- **Link OpenAPI / Health Verification**: https://d1tfb39o1ucbfq.cloudfront.net/api/v3/api-docs
- **Video Demo Dự Phòng**: `<Đính kèm link YouTube / Google Drive quay màn hình luồng thực tế tại đây>`

### Các Sự Cố Kỹ Thuật Đã Xử Lý Thực Chiến (Troubleshooting Reflections)
1. **Lỗi gọi trực tiếp Model ID trên Bedrock Sydney (`ap-southeast-2`)**: Khi gọi thẳng `anthropic.claude-3-haiku-20240307-v1:0` tại Sydney, Bedrock trả lỗi `ValidationException` do yêu cầu gọi qua Cross-Region Inference Profile. *Cách xử lý*: Chuyển sang Inference Profile ID `apac.anthropic.claude-3-haiku-20240307-v1:0` và cấp quyền IAM trên cả `foundation-model/*` lẫn `inference-profile/*`.
2. **AWS WAF chặn nhầm payload JSON lớn (`403 Forbidden`)**: Quy tắc `SizeRestrictions_BODY` trong `AWSManagedRulesCommonRuleSet` mặc định chặn body `> 8 KB` khi import bảng khảo sát sự kiện. *Cách xử lý*: Cấu hình `RuleActionOverrides` chuyển riêng `SizeRestrictions_BODY` sang `Count` trong khi vẫn giữ `Block` cho toàn bộ luật chống XSS/RCE còn lại.
3. **Phát sinh phí ngầm từ Public IPv4 trên RDS trong Private Subnet**: Dù RDS đặt trong Private Subnet không có đường ra Internet, bật cờ `PubliclyAccessible=true` vẫn khiến AWS cấp phát 1 Elastic IP tính phí \$3.60/tháng. *Cách xử lý*: Chuyển `PubliclyAccessible=false` để thu hồi IP ngay lập tức mà không ảnh hưởng kết nối nội bộ từ Fargate.
