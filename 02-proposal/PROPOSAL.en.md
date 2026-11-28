---
title: "Proposal"
date: 2026-11-27
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Project F — Multi-Season Club Event, Finance & AI Knowledge Management Platform
## A Unified AWS Cloud-Native Solution Combining Serverless Containers, Edge Security, and Generative AI

### 1. Executive Summary
**Project F** is engineered for university student clubs and academic organizations (modeled for 100–500 active members running 10–20 recurring events annually) to digitize the end-to-end event lifecycle across leadership generations. The platform unifies member and organizer management, transparent budget forecasting and receipt-backed expense approvals, versioned document and media workflows, and AI-assisted post-event knowledge synthesis (Post-Mortems, FAQs, and Participant Surveys). Built natively on **Amazon Web Services (AWS)** using **AWS WAF**, **Amazon CloudFront**, **Amazon S3**, **Amazon ECS Fargate (Multi-AZ Auto Scaling)**, **Amazon RDS for PostgreSQL**, **Amazon Cognito**, **Amazon SES v2**, and **Amazon Bedrock**, the solution delivers elastic scalability, Zero-Trust security, and strict FinOps cost efficiency.

### 2. Problem Statement
### What’s the Problem?
Student organizations typically rely on disconnected spreadsheets, personal cloud folders, and messaging groups to coordinate events. Whenever leadership transitions occur, planning templates, incident resolutions, and attendee feedback are lost (*institutional amnesia*). Financial budgets lack verifiable links to original payment receipts; uploading large design assets (20 MB–50 MB) through traditional backend servers saturates bandwidth and triggers container memory exhaustion; and hundreds of free-text post-event survey responses require hours of manual synthesis.

### The Solution
**Project F** provides a centralized AWS Cloud-Native platform: a **React 19 SPA** stored privately in **Amazon S3** via **Origin Access Control (OAC)** and delivered globally by **Amazon CloudFront** behind **AWS WAF**. Business logic runs on **Spring Boot 3 (Java 21)** containerized in **Amazon ECR** and orchestrated serverlessly on **Amazon ECS Fargate** behind an **Application Load Balancer (ALB)** with **Application Auto Scaling (`Min = 1, Max = 2` across 2 AZs)**. Relational and financial records reside in **Amazon RDS for PostgreSQL 18** isolated in Private Subnets, while heavy binary uploads bypass the backend entirely via **Amazon S3 Pre-signed URLs**. Authentication is handled by **Amazon Cognito**, transactional emails by **Amazon SES v2**, and post-event executive reports, FAQ suggestions, 5-Whys post-mortems, and multi-season RAG chat by **Amazon Bedrock (`ap-southeast-2` Sydney)**.

### Benefits and Return on Investment
The platform standardizes collaboration across four core club departments (`HR`, `PLAN`, `MEDIA`, `ACADEMIC`), cutting new-season budget preparation time by **>70%** via automated previous-season SQL projections and reducing survey synthesis effort by **>85%** through AI executive reporting. Baseline On-Demand infrastructure costs across all 11 billable components total **74.09 USD/month** (889.08 USD/12 months) per the AWS Pricing Calculator, dropping by **54.8% to 33.46 USD/month** under **AWS Free Tier** allowances (and **0.00 USD/month** out-of-pocket during the internship/initial rollout via 200 USD in AWS Promotional Credits), with zero physical hardware or third-party licensing expenses.

### 3. Solution Architecture
The architecture spans two Availability Zones (`ap-southeast-1a` and `ap-southeast-1b`) in Singapore with cross-region GenAI inference in Sydney (`ap-southeast-2`), deployed automatically through a keyless **GitHub Actions + AWS IAM OIDC** pipeline:

![Project F AWS Cloud Architecture](../images/2-proposal/project-f-architecture.png)

*(Official AWS Architecture Diagram XML: [project-f-architecture.xml](/attachments/project-f-architecture.xml) | Live Production URL: [https://d1tfb39o1ucbfq.cloudfront.net](https://d1tfb39o1ucbfq.cloudfront.net))*

### AWS Services Used
- **AWS WAF**: Edge Layer-7 firewall enforcing IP rate limiting (2,000 req/5 min/IP) and 4 AWS Managed Rule Groups against SQLi, XSS, and botnets.
- **Amazon CloudFront & CloudFront Functions**: Unifies the SPA (`/*`) and REST API (`/api/*`) under a single HTTPS domain with edge SPA route rewriting (`project-f-spa-rewrite`).
- **Amazon S3**: Two private buckets (`BlockPublicAccess = true`) — `project-f-fcode-web` (SPA static bundle via OAC) and `project-f-fcode` (receipts, documents, and media via Pre-signed URLs with S3 Lifecycle transitions to Standard-IA and Glacier).
- **Amazon VPC & S3 Gateway Endpoint**: `10.0.0.0/16` network with 2 Public and 2 Private Subnets plus `projectf-vpce-s3` for free private S3 routing.
- **Application Load Balancer (ALB)**: Layer-7 ingress locked via Security Group exclusively to the CloudFront Managed Prefix List (`pl-31a34658`).
- **Amazon ECS on AWS Fargate & Application Auto Scaling**: Runs Spring Boot containers (`0.25 vCPU, 1 GB RAM`), automatically bursting from 1 to 2 tasks across 2 AZs when CPU > 70% or Memory > 80%.
- **Amazon ECR**: Private container registry with a 1-day untagged image Lifecycle Policy.
- **Amazon RDS for PostgreSQL 18**: Managed database (`db.t4g.micro`, Single-AZ, KMS Encrypted) isolated inside Private Subnets.
- **Amazon Cognito**: Standards-based OAuth2/JWT user pool for club member authentication and RBAC.
- **Amazon SES v2**: Production transactional email delivery using verified domain `@sealfpthackathon.io.vn`.
- **Amazon Bedrock**: Serverless access to `Claude 3 Haiku` (fast tier) and `Claude 3.5 Sonnet v2` (deep analytical tier) via APAC Inference Profiles in Sydney.
- **AWS IAM (OIDC), SSM Parameter Store, CloudWatch, SNS, CloudTrail & AWS Budgets**: Keyless CI/CD deployments, `SecureString` secret injection, centralized logs/metrics, automated email alarms, and multi-region security auditing.

### Component Design
- **Unified Edge & Web Interface**: React 19 + TypeScript + Vite SPA communicating over `/api/v1/*` on the same CloudFront origin, eliminating Mixed Content issues and complex cross-domain cookie/CORS overhead.
- **Offloaded Media Pipeline**: `S3Presigner` issues 10-minute signed PUT/GET URLs (enforcing $\le 15\text{ MB}$ for receipts and $\le 50\text{ MB}$ for documents), keeping 100% of binary file streams off Fargate containers.
- **Business Logic & Data Layer**: Structured using *Package-by-Feature (Vertical Slices)* in Spring Boot 3.3.4, leveraging PostgreSQL `UUID`, `ENUM`, `ARRAY`, `JSONB`, and Read-only SQL Views for real-time budget variance tracking.
- **Resilient GenAI Layer (`AiModelRouter` & `LlmGateway`)**: Routes prompts by complexity to minimize token spend, caches reports in PostgreSQL using *Snapshot Watermarks*, and fails over transparently to **Google Gemini API** and `LocalHeuristicAiEngine`.

### 4. Technical Implementation
**Implementation Phases**
Delivered by a 3-member team under a *Dual-Axis Ownership* model (each member owning one full-stack vertical slice and one AWS infrastructure pillar) across 4 phases:
- **Domain Modeling & Cloud Architecture Design**: Finalize functional specs, PostgreSQL schema, Multi-AZ VPC topology in Draw.io, and AWS Pricing Calculator estimates (Weeks 1–2).
- **Core Cloud Foundation & Shared Services**: Provision VPC, Subnets, S3 Gateway Endpoint, Private RDS, Cognito JWT auth, SES v2, and the shared S3 Pre-signed URL module (Weeks 3–5).
- **Full-Stack Vertical Slices & GenAI Integration**: Implement Events/Members, Finance/SQL Views, Documents/Knowledge Hub, and `AiModelRouter` on Amazon Bedrock Sydney (Weeks 6–8).
- **Containerization, Edge Hardening, OIDC CI/CD & FinOps**: Deploy ECR, ALB, ECS Fargate Auto Scaling, CloudFront OAC + WAF, GitHub Actions OIDC, CloudWatch Alarms + SNS, CloudTrail, and cost optimization audits (Weeks 9–12).

**Technical Requirements**
- **Application Stack**: Java 21, Spring Boot 3.3.4, Spring Security OAuth2 Resource Server, AWS SDK for Java v2 (`s3`, `cognitoidentityprovider`, `sesv2`, `bedrockruntime`), React 19, TypeScript, Vite.
- **Cloud & DevSecOps**: Docker (`linux/amd64`), GitHub Actions OIDC (`AssumeRoleWithWebIdentity`), AWS CLI v2, strict 3-tier Security Group chaining (`pl-31a34658 -> alb-sg -> projectf-ecs-sg -> rds-sg`), and zero hardcoded credentials.

### 5. Timeline & Milestones
**Project Timeline**
- **Weeks 1–2 (Planning & Design)**: Complete system specification, PostgreSQL ERD, AWS architecture diagram, and Pricing Calculator budget.
- **Weeks 3–5 (Cloud Foundation)**: Launch Multi-AZ VPC, RDS PostgreSQL 18, Amazon Cognito login, and S3 Pre-signed URL upload pipeline.
- **Weeks 6–8 (Feature Slices & GenAI)**: Deliver all 3 vertical slices, production SES v2 email notifications, and 4 Bedrock GenAI capabilities.
- **Weeks 9–10 (Production & Keyless CI/CD)**: Go live on ECS Fargate + CloudFront + AWS WAF with automated GitHub Actions OIDC deployments.
- **Weeks 11–12 (Observability, FinOps & Handover)**: Enable Multi-AZ Auto Scaling, CloudWatch + SNS alerts, CloudTrail auditing, E2E validation, and bilingual documentation.

### 6. Budget Estimation
You can view the live public estimate on the [AWS Pricing Calculator](https://calculator.aws/#/estimate?id=75880d1b64a6228dfacdbb4d2aae89d31dc4f24f).  
Or download the [Exported Budget Estimate File (JSON)](/attachments/aws-pricing-calculator-estimate.json).

### Infrastructure Costs
- **AWS Services (`ap-southeast-1` & `ap-southeast-2` Baseline & AWS Free Tier Deductions)**:
    - **AWS Fargate**: **13.27 USD/month** (Linux/x86, 1 baseline task `0.25 vCPU`, `1 GB RAM`, 730 hours/month, 20 GB free ephemeral storage).
    - **Application Load Balancer**: 18.63 USD/month On-Demand → **0.00 USD/month in Year 1** (750 hrs ALB + 15 LCUs included in AWS Free Tier).
    - **Amazon RDS for PostgreSQL**: 21.01 USD/month On-Demand (`db.t4g.micro` Single-AZ, 20 GB `gp2` SSD) → **0.00 USD/month in Year 1** (750 hrs `db.t4g.micro` + 20 GB SSD + 20 GB Backup free).
    - **Amazon S3 Standard**: 0.57 USD/month On-Demand (20 GB storage, 10,000 PUT/POST/LIST, 50,000 GET) → **0.43 USD/month in Year 1** (first 5 GB + 2,000 PUT + 20,000 GET free).
    - **Data Transfer**: 0.60 USD/month On-Demand (5 GB inbound, 5 GB outbound to Internet) → **0.00 USD/month** (within 100 GB/month Always Free outbound allowance).
    - **Amazon CloudFront**: **0.06 USD/month** (1 GB POST/PUT JSON to Origin; 20 GB egress & 200,000 HTTPS requests covered by 1 TB & 10M Always Free tier).
    - **AWS WAF (`project-f-waf`)**: **10.12 USD/month** (1 Web ACL, 1 Custom Rate Rule, 4 AWS Managed Rule Groups, 0.2M requests).
    - **Amazon Simple Email Service (SES)**: 0.20 USD/month On-Demand (2,000 outbound emails/month) → **0.00 USD/month in Year 1** (3,000 emails/month free).
    - **Amazon Bedrock — Anthropic Claude Haiku 4.5 (`ap-southeast-2` Sydney)**: **2.28 USD/month** (On-Demand Standard, ~1,825 requests/month at 400 avg input tokens & 150 avg output tokens per request).
    - **Amazon Elastic Container Registry (ECR)**: 0.05 USD/month On-Demand (0.5 GB private repository storage, 0 GB data transfer) → **0.00 USD/month** (within 500 MB free tier).
    - **Public IPv4 Address (Amazon VPC)**: **7.30 USD/month** (2 public IPv4 addresses × 730 hours/month × 0.005 USD/hour).
    - **Always Free Supporting Services (0.00 USD/month)**: Amazon Cognito (`< 10,000 MAU`), S3 Gateway VPC Endpoint (`projectf-vpce-s3`), Standard SSM Parameter Store, CloudWatch (`< 5 GB` logs w/ 7-day retention & 3 Alarms), Amazon SNS (`< 1,000` email notifications), AWS CloudTrail (1st Management Trail), and AWS IAM OIDC.

- **Total Estimate**:
    - **Standard On-Demand (11 Services in AWS Pricing Calculator)**: **74.09 USD/month** (**889.08 USD/12 months**).
    - **Effective Monthly Cost with AWS Free Tier (-40.63 USD/month, 54.8% reduction)**: **33.46 USD/month** *(and **0.00 USD/month** net out-of-pocket during the project under 200 USD in AWS Promotional Credits)*.

### Cost Optimization Strategies
- **AWS Free Tier Maximization**: Eliminates 40.38 USD/month across RDS, ALB, CloudFront, Cognito, SSM, and observability tooling.
- **Serverless & Pay-Per-Use Elasticity**: Combines ECS Fargate Auto Scaling (`Min = 1, Max = 2`), S3 + CloudFront static hosting, and Bedrock tiered model routing (`Haiku` vs. `Sonnet v2`) with PostgreSQL Snapshot Caching (saving >85% on repeat token calls).
- **Automated Data Lifecycles**: S3 Lifecycle rules transition archived event assets to `Standard-IA` (30 days) and `Glacier` (90 days), paired with 1-day ECR untagged cleanup and 7-day CloudWatch log retention.
- **Compute Right-Sizing & Network FinOps**: Offloads heavy file transfers via S3 Pre-signed URLs to fit comfortably within `0.25 vCPU / 1 GB RAM`, uses Graviton `db.t4g.micro`, and replaces costly NAT Gateways (32.85 USD/month) with CloudFront Prefix-Locked Security Groups and a free S3 Gateway VPC Endpoint.

### 7. Risk Assessment
#### Risk Matrix
- **Billing Spikes from Bot Traffic or Idle Resources**: High impact, medium probability.
- **Regional GenAI Throttling or Quota Limits**: Medium impact, medium probability.
- **Origin-Bypass Attacks or Secret Exposure**: High impact, low probability.
- **Faulty Container Deployment Causing API Downtime**: High impact, low probability.

#### Mitigation Strategies
- **Cost Governance**: Enforce WAF rate limiting (2,000 req/5m/IP), automated S3/ECR/Log lifecycles, and proactive **AWS Budgets (`ProjectF-Monthly-Cap`)** alerts.
- **AI Resilience**: Implement automatic retries and **Multi-Provider Fallback** from Amazon Bedrock to Google Gemini API and `LocalHeuristicAiEngine`.
- **Defense-in-Depth Security**: Lock `alb-sg` to the CloudFront Prefix List, block direct internet access to Fargate and Private RDS, and enforce GitHub OIDC + SSM `SecureString`.

#### Contingency Plans
- Rely on **ECS Deployment Circuit Breaker with Auto-Rollback** to revert unhealthy releases automatically if `/api/v3/api-docs` health checks fail.
- Maintain automated RDS backups and optionally toggle off AWS WAF between event seasons to lower baseline post-Free-Tier spend to ~13.76 USD/month.

### 8. Expected Outcomes
#### Technical Improvements
Replaces fragmented spreadsheets and chat drives with a secure, Multi-AZ elastic AWS platform featuring zero-bandwidth S3 media uploads and automated GenAI post-event analytics.
#### Long-term Value
Preserves institutional event and financial knowledge across generations of student leaders while serving as a reusable, cost-optimized AWS reference architecture for university organizations.
