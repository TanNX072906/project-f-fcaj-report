---
title: "Blog 2 - Hands-On FinOps on AWS"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 2.2. </b> "
---

# Hands-On FinOps on AWS: Cutting >60% of ECS Fargate & RDS Infrastructure Costs Without Sacrificing Security

> 📌 **Original post link:** [View post on AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj) *(Note: The post is published in the internal First Cloud AI Journey community group)*

![Screenshot of the published FinOps post](../images/4-blogs/blog2/blog2-post.png)

---

### 1. Common Cost Traps When Deploying a 3-Tier Architecture on AWS

When moving from isolated labs to an enterprise-grade architecture with a multi-AZ VPC, ECS Fargate, ALB, and RDS, many student teams are surprised when their AWS bill spikes to **$110 – $150/month** even though actual traffic is still low. The causes mainly stem from default configurations:

- **Maintaining 2 NAT Gateways across 2 AZs:** Costs a fixed **~$65.70/month** (`$0.045/hour × 2`) before data processing fees, even when the system has no users.
- **Running Over-Provisioned Compute & Database Resources 24/7:** Keeping 2 Fargate Tasks (`0.5 vCPU`) fixed and enabling RDS Multi-AZ for an environment with low traffic at night.
- **"Orphaned" resources & fixed-cost services:** Forgetting an unassociated Elastic IP or enabling `PubliclyAccessible` on RDS costs `$3.65/month/IP`, or using AWS Secrets Manager (`$0.40/secret/month`) for just a few environment variables.

---

### 2. Five Cost Optimization Strategies (FinOps)

#### 2.1. Replacing NAT Gateways with a 3-Tier Security Group "Shield" + S3 Gateway Endpoint

Instead of paying `$32.85 – $65.70/month` for NAT Gateways just so Fargate can pull images from ECR and call APIs (SES, Bedrock), we placed Fargate Tasks in a Public Subnet (`Assign Public IP = ENABLED`) combined with strict inbound traffic lockdown:

- **Tier 1 (`alb-sg`):** Only opens port `80`/`443` to CloudFront's Managed Prefix List (for example `pl-31a34658` in `us-east-1`). All direct access to the ALB's DNS is denied.
- **Tier 2 (`ecs-sg`):** Only opens the application port (`8080`) to traffic sourced exclusively from `alb-sg`. Even though Fargate has a Public IPv4 address, every connection from the Internet aimed straight at the container's IP is blocked 100%.
- **Tier 3 (`rds-sg`):** Only opens port `5432` (PostgreSQL) to traffic sourced exclusively from `ecs-sg`.
- **Optimizing S3/ECR data flow:** Added an **S3 Gateway VPC Endpoint** (free `$0.00`) to the Route Table so all data pulling image layers from ECR (stored on S3) and files on S3 travels completely within AWS's internal network.

*(Note: Each Fargate Task running this way still costs ~$3.65/month for 1 dynamic Public IPv4 address, but is still nearly 90% cheaper than maintaining a NAT Gateway).*

#### 2.2. Multi-AZ Auto Scaling Based on Actual Load (`Min=1`, `Max=2`) Instead of Running 2 Fixed Tasks

Instead of running 2 tasks continuously in parallel, we configured **ECS Service Auto Scaling** spread across 2 Availability Zones:

- **Normal state:** Maintains 1 task configured with `0.25 vCPU / 1 GB RAM`, immediately cutting baseline compute costs by 50%.
- **Under high load:** Automatically launches a 2nd task in the other AZ within ~60 seconds when `CPUUtilization > 70%` or `MemoryUtilization > 80%`, ensuring High Availability when events take place.

#### 2.3. Optimizing RDS Architecture: Single-AZ & Storage Autoscaling

Given the nature of an internal operations management system that does not require second-level RPO/RTO like a financial system:

- Switched from Multi-AZ to **Single-AZ** (`db.t4g.micro` or `db.t3.micro`), immediately reducing RDS instance and storage costs by 50% while keeping daily *Automated Backups* intact for recovery when needed.
- Set a right-sized initial capacity (`20 GB gp3`) combined with enabling **Storage Autoscaling** instead of over-provisioning upfront.

#### 2.4. Auditing & Thoroughly Reclaiming Excess Public IPv4 Addresses Across Infrastructure

After AWS began charging `$0.005/hour` for every Public IPv4 address, the team audited the entire account using **VPC IPAM Public IP Insights** and the **AWS CLI**:

- Discovered the `PubliclyAccessible=true` flag mistakenly enabled on RDS (even though it was placed in a Private Subnet with no route to an Internet Gateway), causing AWS to still allocate 1 Public IPv4 address wasting `$3.65/month`.
- Reviewed and released unassociated Elastic IPs (EIPs) via the `aws ec2 describe-addresses` command. This cleanup immediately saved `$7.30/month`.

#### 2.5. Maximizing Free Tier Quotas Across the AWS Ecosystem

- **Configuration management:** Used **AWS Systems Manager (SSM) Parameter Store** (`Standard SecureString`) instead of Secrets Manager — free `$0.00/month` (*Always Free*).
- **Log & Image management:** Set Retention for **CloudWatch Logs** = `7 days` (fitting comfortably within the 5 GB *Always Free* threshold) and configured an **ECR Lifecycle Policy** to automatically delete untagged images after 1 day (optimized within the first-year 500 MB *Free Tier*).
- **Edge & Identity:** Leveraged `1 TB/month` of free bandwidth from **Amazon CloudFront** and `10,000 MAU` free from **Amazon Cognito** (*Always Free*).

---

### 3. Financial Impact Summary

By applying FinOps discipline combined with setting up automated spending alerts via **AWS Budgets**, the total operating cost across all 15 AWS services dropped from an estimated **>$110/month** down to **~$0 – $30/month** (when combining Free Tier/Credits) while preserving the full CloudFront + WAF perimeter defense, GitHub OIDC authentication, and Multi-AZ Auto Scaling capability.

![Chart or summary table of costs before and after FinOps optimization](../images/4-blogs/blog2/image1.jpg)