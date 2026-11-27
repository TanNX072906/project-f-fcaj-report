# [Blog 02] Practical AWS FinOps: Cutting ECS Fargate & RDS Infrastructure Costs by Over 60% Without Compromising Security

> **Published Channel**: [AWS Study Group — First Cloud AI Journey](https://www.facebook.com/groups/awsstudygroupfcj)  
> **Facebook Post URL**: `<Insert published AWS Study Group post link here>`

---

## 1. Common Cloud Billing Traps in Three-Tier Architectures

When teams graduate from single-EC2 labs to multi-AZ container architectures with VPCs, ECS Fargate, ALB, and RDS, monthly AWS bills frequently jump past **\$110–\$150/month** due to three silent cost drivers:
- Running dual **NAT Gateways** across two AZs (**\$65.70/month** fixed cost before a single byte of user traffic).
- Over-provisioning 24/7 Multi-AZ compute and standby databases for workloads with predictable daytime traffic peaks.
- Paying **\$3.60/month per idle or misconfigured Public IPv4 address** and \$0.40/secret/month in Secrets Manager.

---

## 2. Five FinOps Engineering Patterns Applied in Project F

### 2.1. Replacing NAT Gateways with Prefix-Locked Security Groups & S3 Gateway Endpoints
Rather than spending \$32.85–\$65.70/month on NAT Gateways solely so Fargate can pull ECR images and reach AWS APIs, we placed Fargate tasks in Public Subnets while **enforcing strict zero-bypass ingress chaining**:
- `alb-sg` accepts TCP `80` solely from the **CloudFront Managed Prefix List (`pl-31a34658`)**.
- `projectf-ecs-sg` accepts TCP `8080` solely from `alb-sg` (blocking 100% of direct internet access to task IPs).
- A free **S3 Gateway VPC Endpoint** routes all S3 traffic internally over the AWS network.

### 2.2. Elastic Multi-AZ Bursting (`Min=1, Max=2`) Instead of Static Dual Tasks
Using **ECS Application Auto Scaling**, the service runs a single right-sized task (`0.25 vCPU / 1 GB RAM`) off-peak and automatically launches a second task in the alternate AZ within `60 seconds` whenever `CPU > 70%` or `Memory > 80%`, cutting baseline compute spend in half.

### 2.3. Auditing & Reclaiming Hidden Public IPv4 Charges on Private RDS
An `aws ec2 describe-addresses` audit revealed that leaving `PubliclyAccessible=true` on an RDS instance inside an isolated Private Subnet still allocates a billable **\$3.60/month** Elastic IP that external clients cannot even route to. Disabling `PubliclyAccessible` and releasing unattached EIPs immediately saved **\$7.20/month**.

### 2.4. Maximizing AWS `Always Free` Operational Allowances
- **SSM Parameter Store (Standard `SecureString`)** replaces Secrets Manager at **\$0.00/month**.
- **7-day CloudWatch Log retention** and a **1-day ECR untagged image Lifecycle Policy** keep observability and container storage permanently inside the `5 GB` and `500 MB` free tiers.
- **Amazon CloudFront** (`1 TB/mo` egress) and **Amazon Cognito** (`10,000 MAU`) operate at **\$0.00/month**.

---

## 3. Bottom-Line Result
Combined with automated **AWS Budgets** alerts, these FinOps patterns reduced the footprint of our **15-service production stack** from `>\$110/month` down to `~\$0–\$30/month` under AWS Free Tier/Credits — without sacrificing Layer-7 WAF protection, OIDC keyless deployments, or Multi-AZ burst elasticity.
