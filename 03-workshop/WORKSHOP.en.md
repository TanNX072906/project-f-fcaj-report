# Technical Workshop Lab Guide (End-to-End Reproducible) — Project F

> **Workshop Topic**: Deploying a Cloud-Native Multi-Season Club Event Management Platform on AWS with ECS Fargate Auto Scaling, CloudFront + WAF, S3 Pre-signed URLs, and Amazon Bedrock Multi-Tier AI  
> **Language**: English (`en`) — *Vietnamese version available at [`WORKSHOP.vi.md`](./WORKSHOP.vi.md)*

---

## 1. Workshop Overview

In this hands-on, end-to-end workshop, you will architect, deploy, secure, monitor, and optimize the production cloud infrastructure for **Project F** on **Amazon Web Services (AWS)**:
- Serve a **React 19 SPA** and **Spring Boot 3.3.4 REST API** under a unified HTTPS domain via **Amazon CloudFront**, **CloudFront Functions**, **Origin Access Control (OAC)**, and Layer-7 **AWS WAF** protection.
- Run serverless containers on **Amazon ECS Fargate** behind an **Application Load Balancer**, dynamically scaling across two Availability Zones (`ap-southeast-1a` & `ap-southeast-1b`, `Min=1, Max=2`) protected by **three-tier Security Group chaining**.
- Isolate **Amazon RDS for PostgreSQL 18** in Private Subnets while offloading 100% of binary file transfers to **Amazon S3 Pre-signed URLs** over an **S3 Gateway VPC Endpoint** with **S3 Lifecycle** tiering.
- Integrate **Amazon Cognito**, **Amazon SES v2**, complexity-routed Generative AI on **Amazon Bedrock (`ap-southeast-2` Sydney)** with automatic failover to **Google Gemini API**, keyless **GitHub Actions OIDC** CI/CD, and automated alerting via **CloudWatch Alarms + Amazon SNS + AWS CloudTrail**.

---

## 2. Prerequisites

1. **AWS Account & Permissions**:
   - Active AWS Account deploying core workloads in **`ap-southeast-1` (Singapore)**, GenAI inference in **`ap-southeast-2` (Sydney)**, and global edge security in **`us-east-1`**.
   - Administrative or scoped IAM permissions for VPC, ECS, ECR, ELBv2, RDS, S3, CloudFront, WAFv2, Cognito, SESv2, Bedrock, SSM, CloudWatch, SNS, CloudTrail, and IAM.
2. **Local Workstation Tooling**:
   - **AWS CLI v2** (`>= 2.15`), **Git**, **Docker Desktop** (`buildx` enabled), **JDK 21**, **Maven 3.9+**, **Node.js 22/24+**.
   - Authenticate your CLI session:
     ```bash
     aws login # or aws configure
     aws sts get-caller-identity
     ```

---

## 3. Detailed Architecture & Data Flows

*(Official AWS Architecture Diagram XML available at [`../01-group-submission/project-f-architecture.xml`](../01-group-submission/project-f-architecture.xml))*

### 3.1. Runtime Request Flows (`1 → 10`)
1. **`[1]` Users → AWS WAF (`project-f-waf`)**: Enforces IP rate limiting (`<= 2,000 req/5m/IP`) and inspects traffic against IP Reputation, Known Bad Inputs, SQLi, and Common Rule Sets.
2. **`[2]` AWS WAF → Amazon CloudFront (`E2LJYITZ24MT4R`) → S3 Web SPA (`project-f-fcode-web`)**: Client-side routes are rewritten by `project-f-spa-rewrite` (`viewer-request`) and fetched privately via **OAC**.
3. **`[3]` Amazon CloudFront (`/api/*`) → Internet Gateway → ALB (`project-f-alb`)**: Forwards dynamic REST methods with `CachingDisabled`. `alb-sg` accepts inbound port `80` exclusively from the **CloudFront Managed Prefix List (`pl-31a34658`)**.
4. **`[4]` ALB → ECS Fargate (`project-f-backend-service`)**: Routes traffic to port `8080`. When average CPU exceeds `70%` (or memory exceeds `80%`), **Application Auto Scaling** launches a burst task in the secondary AZ.
5. **`[5]` ECS Fargate → Amazon Cognito**: Validates JWT access tokens and provisions club member accounts.
6. **`[6]` ECS Fargate → Amazon RDS PostgreSQL 18 (`projectf-database-1`)**: Connects over TLS (`?sslmode=require`) to port `5432` inside the isolated Private Subnet.
7. **`[7]` & `[8]` ECS Fargate ↔ S3 Media (`project-f-fcode`) ↔ Users**: Fargate generates short-lived **Pre-signed PUT/GET URLs** (traversing `projectf-vpce-s3`); browsers upload/download files directly to/from S3.
8. **`[9]` ECS Fargate → Amazon SES v2**: Sends transactional notifications over STARTTLS SMTP (`587`) from `@sealfpthackathon.io.vn`.
9. **`[10]` ECS Fargate → Amazon Bedrock (`ap-southeast-2`)**: `AiModelRouter` dispatches fast queries to `apac.anthropic.claude-3-haiku-20240307-v1:0` and deep analytical syntheses to `apac.anthropic.claude-3-5-sonnet-20241022-v2:0`, falling back automatically to Gemini API if unavailable.

### 3.2. Keyless CI/CD Pipeline Flows (`1 → 4`)
- **`[1]`** Developers push changes to `main` on GitHub.
- **`[2]`** **GitHub Actions** exchanges its OIDC JWT for temporary `project-f-github-actions-role` credentials, builds `linux/amd64` container images, and pushes to **Amazon ECR**.
- **`[3]`** Registers a new **ECS Task Definition** revision and triggers a rolling Fargate deployment guarded by **Deployment Circuit Breaker Auto-Rollback**.
- **`[4]`** Builds the Vite SPA bundle, syncs immutable assets to `project-f-fcode-web`, and invalidates CloudFront (`/*`).

### 3.3. AWS Well-Architected Six-Pillar Alignment
- **Operational Excellence**: Path-filtered CI/CD deployments, unified `/api/v3/api-docs` health checks, automated SNS email alerts.
- **Security**: Keyless GitHub OIDC, SSM `SecureString` secrets, S3 OAC, CloudFront Prefix-Locked Security Groups, Multi-Region CloudTrail.
- **Reliability**: Multi-AZ ECS Auto Scaling, Deployment Circuit Breaker rollback, Multi-Provider GenAI failover (`Bedrock -> Gemini -> Heuristic`).
- **Performance Efficiency**: Edge Brotli/Gzip compression, direct-to-S3 Pre-signed URL offloading, RDS Performance Insights.
- **Cost Optimization**: Zero NAT Gateway fees (saving \$32.85/month), free Standard SSM parameters, automated S3 & ECR lifecycles.
- **Sustainability**: ARM64 Graviton database instance (`db.t4g.micro`) and scale-to-one off-peak container footprint.

### 3.4. Cost Estimation & Operational Cost Optimization

- 🔗 **Public AWS Pricing Calculator Estimate**: [https://calculator.aws/#/estimate?id=5f31132131ca3ccb257bf37bbab7d31781dd96cf](https://calculator.aws/#/estimate?id=5f31132131ca3ccb257bf37bbab7d31781dd96cf)

| Pricing Calculator Service | Monthly On-Demand | Applicable AWS Free Tier Deduction | Effective After Free Tier |
| :--- | :---: | :--- | :---: |
| **Amazon RDS PostgreSQL** (`db.t4g.micro` Single-AZ, 20GB) | **\$21.01** | `750 hrs` + `20 GB` SSD + `20 GB` Backup free (12-Month Free Tier) | **\$0.00** |
| **Application Load Balancer** (`1 ALB` + club LCU) | **\$18.63** | `750 hrs` ALB + `15 LCUs` free (12-Month Free Tier) | **\$0.00** |
| **Data Transfer** (`5 GB` Outbound to Internet) | **\$0.60** | First `100 GB/month` Outbound permanently free (Always Free) | **\$0.00** |
| **Amazon S3 Standard** (`20 GB`, `10k PUT`, `50k GET`) | **\$0.57** | First `5 GB` + `2,000 PUT` + `20,000 GET` free (12-Month Free Tier) | **\$0.43** |
| **Amazon CloudFront** (`1 GB` POST/PUT to Origin) | **\$0.06** | `1 TB` Out + `10M` HTTPS reqs + `2M` CF Functions Always Free | **\$0.06** |
| **AWS Fargate** (`0.25 vCPU`, `1 GB RAM`, `730h`) | **\$13.27** | No standalone Free Tier *(`FARGATE_SPOT` cuts this 70% to ~\$3.98)* | **\$13.27** |
| **AWS WAF** (`1 WebACL` + `1 Rate Rule` + `4 Managed Groups`) | **\$10.12** | No standalone Free Tier *(can be disabled off-season)* | **\$10.12** |
| **SUBTOTAL (7 CALCULATOR ITEMS)** | **\$64.26 / month** | **Saves `-\$40.38 / month` (~62.8%) via AWS Free Tier** | **\$23.88 / month** |

*(Supporting services — **Cognito `<10k MAU`**, **S3 Gateway Endpoint**, **Standard SSM**, **CloudWatch `<5GB` + 3 Alarms**, **SNS**, **CloudTrail**, **ECR `<500MB`**, and **SES `<3,000 emails`** — incur **\$0.00** within Free/Always-Free tiers; **Amazon Bedrock** averages ~\$1.13–\$1.50/month pay-per-token; total out-of-pocket spend is **\$0.00/month** under the account's **\$200 AWS Promotional Credits**).*

**Four Core Cost Optimization Strategies**:
1. **AWS Free Tier Maximization**: Eliminates 100% of RDS (\$21.01), ALB (\$18.63), CDN egress, authentication, secret storage, and observability costs.
2. **Serverless & Pay-Per-Use Architecture**: Combines **ECS Fargate Auto Scaling (`Min=1, Max=2`)**, **S3 + CloudFront static hosting**, and **Bedrock tiered routing (`Haiku` vs. `Sonnet v2`)** with PostgreSQL Snapshot Caching.
3. **Automated Data & Log Lifecycles**: Transitions completed-season S3 media to `Standard-IA` (30d) and `Glacier` (90d), expires untagged ECR images after 1 day, and caps CloudWatch Logs at 7 days.
4. **Right-Sized Compute & Network FinOps**: Offloads `15 MB–50 MB` uploads via **S3 Pre-signed URLs** to fit comfortably in `0.25 vCPU / 1 GB RAM`, selects ARM64 Graviton `db.t4g.micro`, and replaces costly NAT Gateways (\$32.85/month) with CloudFront Prefix-Locked Security Groups + a free **S3 Gateway VPC Endpoint**.

---

## 4. Step-by-Step Reproducible Lab Guide

### Step 1: Provision Multi-AZ VPC, S3 Gateway Endpoint & 3-Tier Security Groups
```bash
export AWS_REGION="ap-southeast-1"

# 1.1. Create VPC (10.0.0.0/16) and enable DNS hostnames
VPC_ID=$(aws ec2 create-vpc --cidr-block 10.0.0.0/16 --region $AWS_REGION \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=projectf-vpc}]' \
  --query 'Vpc.VpcId' --output text)
aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-hostnames "{\"Value\":true}"

# 1.2. Create 2 Public Subnets & 2 Private Subnets across 2 AZs (1a & 1b)
PUB_1A=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.0.0.0/20 --availability-zone ap-southeast-1a --query 'Subnet.SubnetId' --output text)
PUB_1B=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.0.16.0/20 --availability-zone ap-southeast-1b --query 'Subnet.SubnetId' --output text)
PRIV_1A=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.0.128.0/20 --availability-zone ap-southeast-1a --query 'Subnet.SubnetId' --output text)
PRIV_1B=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.0.144.0/20 --availability-zone ap-southeast-1b --query 'Subnet.SubnetId' --output text)

# 1.3. Attach Internet Gateway, configure Route Tables & free S3 Gateway VPC Endpoint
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

# 1.4. Create strict 3-Tier Security Groups (CloudFront -> ALB -> ECS -> RDS)
ALB_SG=$(aws ec2 create-security-group --group-name alb-sg --description "Allow CloudFront only" --vpc-id $VPC_ID --query 'GroupId' --output text)
aws ec2 authorize-security-group-ingress --group-id $ALB_SG \
  --ip-permissions "IpProtocol=tcp,FromPort=80,ToPort=80,PrefixListIds=[{PrefixListId=pl-31a34658,Description='CloudFront Origin Facing'}]"

ECS_SG=$(aws ec2 create-security-group --group-name projectf-ecs-sg --description "Allow ALB only" --vpc-id $VPC_ID --query 'GroupId' --output text)
aws ec2 authorize-security-group-ingress --group-id $ECS_SG --protocol tcp --port 8080 --source-group $ALB_SG

RDS_SG=$(aws ec2 create-security-group --group-name rds-sg --description "Allow ECS only" --vpc-id $VPC_ID --query 'GroupId' --output text)
aws ec2 authorize-security-group-ingress --group-id $RDS_SG --protocol tcp --port 5432 --source-group $ECS_SG
```

### Step 2: Deploy Private Amazon RDS PostgreSQL 18 & SSM Parameter Store Secrets
```bash
aws rds create-db-subnet-group --db-subnet-group-name projectf-rds-subnet-group \
  --db-subnet-group-description "Private subnets for Project F RDS" --subnet-ids $PRIV_1A $PRIV_1B

aws rds create-db-instance --db-instance-identifier projectf-database-1 \
  --db-instance-class db.t4g.micro --engine postgres --engine-version 18.3 \
  --master-username postgres --master-user-password "<STRONG_DB_PASSWORD>" \
  --allocated-storage 20 --db-subnet-group-name projectf-rds-subnet-group \
  --vpc-security-group-ids $RDS_SG --no-publicly-accessible \
  --storage-encrypted --deletion-protection --backup-retention-period 1

aws ssm put-parameter --name "/project-f/prod/DB_PASSWORD" --type SecureString --value "<STRONG_DB_PASSWORD>"
aws ssm put-parameter --name "/project-f/prod/SPRING_MAIL_USERNAME" --type SecureString --value "<SES_SMTP_USER>"
aws ssm put-parameter --name "/project-f/prod/SPRING_MAIL_PASSWORD" --type SecureString --value "<SES_SMTP_PASS>"
aws ssm put-parameter --name "/project-f/prod/GEMINI_API_KEY" --type SecureString --value "<GEMINI_API_KEY>"
```

### Step 3: Configure Private S3 Buckets, Pre-signed CORS & Archival Lifecycle
```bash
for B in project-f-fcode project-f-fcode-web; do
  aws s3api create-bucket --bucket $B --region ap-southeast-1 --create-bucket-configuration LocationConstraint=ap-southeast-1
  aws s3api put-public-access-block --bucket $B \
    --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
done

aws s3api put-bucket-cors --bucket project-f-fcode --cors-configuration file://docs/aws/s3-cors-policy.json
aws s3api put-bucket-lifecycle-configuration --bucket project-f-fcode --lifecycle-configuration file://docs/aws/s3-lifecycle-rule.json
```

### Step 4: Configure Cognito, SES v2 & Least-Privilege IAM Roles (With Sydney Bedrock)
1. Create **Cognito User Pool** (`AllowAdminCreateUserOnly=true`) and App Client `project-f-web-client`.
2. Verify domain identity on **Amazon SES v2** and generate SMTP credentials.
3. Attach inline policy [`docs/aws/iam-ecs-task-s3-policy.json`](../07-aws-configs/iam-ecs-task-s3-policy.json) (granting S3, Cognito, SES, and **Bedrock `InvokeModel` across `foundation-model` and `inference-profile` in `ap-southeast-2`**) to `project-f-ecs-task-role`; scope `ecsTaskExecutionRole` strictly to `/project-f/prod/*`.

### Step 5: Provision ECR, ALB, ECS Fargate & Multi-AZ Application Auto Scaling
```bash
aws ecr create-repository --repository-name project-f-backend --region ap-southeast-1

ALB_ARN=$(aws elbv2 create-load-balancer --name project-f-alb --subnets $PUB_1A $PUB_1B --security-groups $ALB_SG --query 'LoadBalancers[0].LoadBalancerArn' --output text)
TG_ARN=$(aws elbv2 create-target-group --name project-f-backend-ecs --protocol HTTP --port 8080 --vpc-id $VPC_ID --target-type ip \
  --health-check-path "/api/v3/api-docs" --healthy-threshold-count 2 --health-check-interval-seconds 15 --query 'TargetGroups[0].TargetGroupArn' --output text)
aws elbv2 create-listener --load-balancer-arn $ALB_ARN --protocol HTTP --port 80 --default-actions Type=forward,TargetGroupArn=$TG_ARN

aws ecs create-cluster --cluster-name project-f-cluster --capacity-providers FARGATE FARGATE_SPOT
aws ecs register-task-definition --cli-input-json file://docs/aws/ecs-task-definition.template.json
aws ecs create-service --cluster project-f-cluster --service-name project-f-backend-service \
  --task-definition project-f-backend-task --desired-count 1 --launch-type FARGATE \
  --deployment-configuration "deploymentCircuitBreaker={enable=true,rollback=true},maximumPercent=200,minimumHealthyPercent=100" \
  --network-configuration "awsvpcConfiguration={subnets=[$PUB_1A,$PUB_1B],securityGroups=[$ECS_SG],assignPublicIp=ENABLED}" \
  --load-balancers "targetGroupArn=$TG_ARN,containerName=backend,containerPort=8080"

aws application-autoscaling register-scalable-target --service-namespace ecs \
  --scalable-dimension ecs:service:DesiredCount \
  --resource-id service/project-f-cluster/project-f-backend-service --min-capacity 1 --max-capacity 2
aws application-autoscaling put-scaling-policy --policy-name project-f-ecs-cpu-target-70 \
  --service-namespace ecs --scalable-dimension ecs:service:DesiredCount \
  --resource-id service/project-f-cluster/project-f-backend-service --policy-type TargetTrackingScaling \
  --target-tracking-scaling-policy-configuration '{"TargetValue":70.0,"PredefinedMetricSpecification":{"PredefinedMetricType":"ECSServiceAverageCPUUtilization"},"ScaleOutCooldown":60,"ScaleInCooldown":300}'
```

### Step 6: Configure CloudFront (OAC + Function) & AWS WAF (`project-f-waf`)
1. Create **AWS WAF WebACL** (`scope=CLOUDFRONT`, `region=us-east-1`) combining a `2,000 req/5m/IP` rate limit with IP Reputation, Known Bad Inputs, SQLi, and Common Rule Set (`SizeRestrictions_BODY -> Count`).
2. Create **CloudFront Distribution** associated with `project-f-waf`:
   - Origin 1 (`Default (*)`): S3 `project-f-fcode-web` via **OAC**, attaching `project-f-spa-rewrite` on `viewer-request`.
   - Origin 2 (`/api/*`): ALB `project-f-alb` (`CachingDisabled`, `AllViewerExceptHostHeader`).

### Step 7: Enable Keyless GitHub Actions CI/CD via IAM OIDC
1. Create IAM OIDC Provider `https://token.actions.githubusercontent.com` and `project-f-github-actions-role` conditioned on `repo:kazetani-SE/Project-F:*`.
2. Store the role ARN in GitHub Secret `AWS_ROLE_ARN` so [`.github/workflows/deploy.yaml`](https://github.com/kazetani-SE/Project-F/blob/main/.github/workflows/deploy.yaml) executes path-filtered rolling deployments without static keys.

### Step 8: Enable CloudWatch Alarms, Amazon SNS Alerts & Multi-Region CloudTrail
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

## 5. Testing & Validation

1. **End-to-End HTTPS Verification via WAF & CloudFront**:
   ```bash
   curl -I https://d1tfb39o1ucbfq.cloudfront.net/
   curl -fsS https://d1tfb39o1ucbfq.cloudfront.net/api/v3/api-docs | head -c 300
   ```
   *(Expected: `HTTP/2 200` for both SPA HTML and Spring Boot OpenAPI JSON).*
2. **Origin-Bypass Security Validation**:
   - Attempt direct requests to `http://project-f-alb-239816730.ap-southeast-1.elb.amazonaws.com` or `http://<Fargate-Public-IP>:8080` -> Connections **time out** because `alb-sg` only permits `pl-31a34658` and `projectf-ecs-sg` only permits `alb-sg`.
3. **Direct-to-S3 Pre-signed URL Validation**:
   - Upload a 10 MB PDF proposal in the Web UI -> Inspect Browser DevTools Network tab to confirm a direct `PUT` to `project-f-fcode.s3.ap-southeast-1.amazonaws.com` returning `200 OK` with `ETag`.
4. **Logs & Alarm Trigger Validation**:
   - Stream container logs: `aws logs tail /ecs/project-f-backend --follow`.
   - Trigger test alert: `aws cloudwatch set-alarm-state --alarm-name project-f-alb-5xx-errors --state-value ALARM --state-reason "Workshop Alert Verification"` -> Confirm immediate email delivery via **Amazon SNS**.

---

## 6. Resource Clean-up Guide

> **Important**: Follow all 8 steps in exact dependency order after concluding the workshop/defense to avoid any residual AWS charges (**\$0.00/month**).

```bash
export AWS_REGION="ap-southeast-1"

# Step 1: Disassociate WAF, Disable & Delete CloudFront Distribution + WAF WebACL
aws wafv2 delete-web-acl --name project-f-waf --scope CLOUDFRONT --id <WAF_ID> --lock-token <LOCK_TOKEN> --region us-east-1

# Step 2: Scale down and delete ECS Service, Cluster & ECR Repository
aws ecs update-service --cluster project-f-cluster --service project-f-backend-service --desired-count 0 --region $AWS_REGION
aws ecs delete-service --cluster project-f-cluster --service project-f-backend-service --force --region $AWS_REGION
aws ecs delete-cluster --cluster project-f-cluster --region $AWS_REGION
aws ecr delete-repository --repository-name project-f-backend --force --region $AWS_REGION

# Step 3: Delete Application Load Balancer & Target Group
aws elbv2 delete-load-balancer --load-balancer-arn <ALB_ARN> --region $AWS_REGION
aws elbv2 delete-target-group --target-group-arn <TG_ARN> --region $AWS_REGION

# Step 4: Disable Deletion Protection and delete RDS Instance
aws rds modify-db-instance --db-instance-identifier projectf-database-1 --no-deletion-protection --apply-immediately --region $AWS_REGION
aws rds delete-db-instance --db-instance-identifier projectf-database-1 --skip-final-snapshot --delete-automated-backups --region $AWS_REGION

# Step 5: Delete CloudTrail and empty + remove all S3 Buckets
aws cloudtrail delete-trail --name project-f-audit-trail --region $AWS_REGION
for B in project-f-fcode project-f-fcode-web project-f-cloudtrail-499388132896; do
  aws s3 rm s3://$B --recursive
  aws s3 rb s3://$B --force
done

# Step 6: Delete Cognito User Pool & SSM SecureString Parameters
aws cognito-idp modify-user-pool --user-pool-id ap-southeast-1_UXatbaZ41 --deletion-protection INACTIVE --region $AWS_REGION
aws cognito-idp delete-user-pool --user-pool-id ap-southeast-1_UXatbaZ41 --region $AWS_REGION
aws ssm delete-parameters --names /project-f/prod/DB_PASSWORD /project-f/prod/SPRING_MAIL_USERNAME /project-f/prod/SPRING_MAIL_PASSWORD /project-f/prod/GEMINI_API_KEY --region $AWS_REGION

# Step 7: Delete CloudWatch Alarms, Log Groups & SNS Topic
aws cloudwatch delete-alarms --alarm-names project-f-alb-5xx-errors project-f-ecs-cpu-high project-f-rds-cpu-high --region $AWS_REGION
aws logs delete-log-group --log-group-name /ecs/project-f-backend --region $AWS_REGION
aws sns delete-topic --topic-arn <SNS_ARN> --region $AWS_REGION

# Step 8: Verify zero unattached Elastic IPs & delete VPC Endpoints, Subnets, SGs, IGW, VPC
aws ec2 describe-addresses --region $AWS_REGION
```

---

## 7. Live Demo Evidence & Troubleshooting Reflections

- **Live Production Application**: https://d1tfb39o1ucbfq.cloudfront.net
- **Live OpenAPI / Health Endpoint**: https://d1tfb39o1ucbfq.cloudfront.net/api/v3/api-docs
- **Demo Walkthrough Video**: `<Insert YouTube / Google Drive recording link here>`

### Key Engineering Lessons & Troubleshooting Resolved
1. **Cross-Region Inference Profile Requirement on Bedrock Sydney (`ap-southeast-2`)**: Invoking bare `anthropic.claude-3-haiku-20240307-v1:0` in `ap-southeast-2` throws a `ValidationException` because on-demand throughput requires Inference Profiles. *Resolution*: Switched to `apac.anthropic.claude-3-haiku-20240307-v1:0` and granted IAM permissions on both `foundation-model/*` and `inference-profile/*`.
2. **Preventing False-Positive `403` Blocks on Large Survey Imports in AWS WAF**: Default `SizeRestrictions_BODY` in `AWSManagedRulesCommonRuleSet` blocks JSON bodies exceeding `8 KB`. *Resolution*: Applied a targeted `RuleActionOverride` setting `SizeRestrictions_BODY` to `Count` while keeping SQLi/XSS rules strictly on `Block`.
3. **Eliminating Hidden Public IPv4 Billing on Private-Subnet RDS**: Leaving `PubliclyAccessible=true` on an RDS instance inside a Private Subnet allocates a billable \$3.60/month Elastic IP even though no Internet Gateway route exists. *Resolution*: Modified RDS with `--no-publicly-accessible` to reclaim the IP with zero internal downtime.
