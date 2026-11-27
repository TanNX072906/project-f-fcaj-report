# AWS FCAJ Individual Internship Report Template

> **FCAJ COMPLIANCE NOTICE**: All sections in this template (**Student Information**, **12-Week Worklog**, **Events Participated**, **Self-Evaluation**, and **Sharing & Feedback**) **MUST be written individually by each team member** reflecting your own contributions and experiences. Do not submit identical text across members.  
> *(Shared team sections **Proposal**, **Workshop**, and **03 Blogs** are provided in `02-proposal/`, `03-workshop/`, and `04-blogs/`).*

---

## 1. Student Information

- **Full Name**: `<Your Full Name — e.g., Nguyen Xuan Tan>`
- **Phone Number**: `<Your Phone Number>`
- **Email**: `<Your University / Personal Email>`
- **University**: FPT University — Ho Chi Minh City Campus
- **Major**: Software Engineering
- **Company**: Amazon Web Services Vietnam — First Cloud AI Journey (FCAJ)
- **Internship Position**: Cloud & Full-Stack Engineering Intern
- **Internship Duration**: `<DD/MM/2026> – <DD/MM/2026>` *(Minimum 3 months if applying for the official internship stamp)*

---

## 2. 12-Week Worklog (`Week 1 → Week 12`)

> **Customization Guide**: Tailor each week's entries and daily breakdown (`Monday → Friday`) to your specific ownership role (**Member 1**: Core App + VPC/ALB/ECS/Cognito/OIDC; **Member 2**: Finance + RDS/SSM/CloudWatch/SNS/CloudTrail; **Member 3**: Media/Knowledge + S3 Pre-signed/CloudFront/WAF/Bedrock).

| Week | Tasks Performed | Key Outcomes & Deliverables | Official References |
| :---: | :--- | :--- | :--- |
| **Week 1** | Onboarded to FCAJ, secured AWS account with root/IAM MFA, configured `ProjectF-Monthly-Cap` in AWS Budgets, and studied core AWS Cloud Practitioner modules. | Secured AWS environment with active billing guardrails (\$5–\$10 alerts). | [AWS IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html), [AWS Budgets Docs](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) |
| **Week 2** | Gathered club event management requirements (**Project F**), modeled PostgreSQL schema, and drafted the initial Multi-AZ architecture in Draw.io. | Finalized `SYSTEM_SPECIFICATION.md`, ERD, and 3-member Dual-Axis task allocation. | [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) |
| **Week 3** | Provisioned `projectf-vpc` (`10.0.0.0/16`) with 2 Public and 2 Private Subnets across `ap-southeast-1a` and `1b`, Internet Gateway, and custom Route Tables. | Operational Multi-AZ network isolating backend database subnets from the internet. | [Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) |
| **Week 4** | Launched **Amazon RDS for PostgreSQL 18** (`db.t4g.micro`, KMS Encrypted), applied database migrations/SQL Views, and scaffolded Spring Boot 3 + React 19. | Verified TLS database connectivity (`sslmode=require`) and completed Phase 0 shared app shell. | [Amazon RDS for PostgreSQL](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_PostgreSQL.html) |
| **Week 5** | Integrated **Amazon Cognito** OAuth2/JWT authentication and built the shared **S3 Pre-signed URL** upload/download module (`S3Presigner`) with CORS. | Working JWT role-based login and zero-bandwidth direct-to-S3 file transfers. | [Amazon Cognito Developer Guide](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-identity-pools.html), [S3 Pre-signed URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) |
| **Week 6** | Implemented assigned full-stack vertical slice (*M1: Members/Events | M2: Budget/Expense/Benchmarks | M3: Versioned Documents/Media*). | Delivered tested REST endpoints and React 19 UI screens integrated with RDS and S3. | [AWS SDK for Java 2.x](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/home.html) |
| **Week 7** | Configured **Amazon SES v2** production access (`sealfpthackathon.io.vn`) and implemented Post-Mortem Incidents, Pinned FAQs, and `JSONB` Event Feedbacks. | Production transactional emails enabled (`50,000/day` quota) and dynamic survey ingestion completed. | [Amazon SES v2 Developer Guide](https://docs.aws.amazon.com/ses/latest/dg/Welcome.html) |
| **Week 8** | Integrated **Amazon Bedrock (`ap-southeast-2` Sydney)** with `AiModelRouter` (`Haiku` vs. `Sonnet v2`), PostgreSQL snapshot watermark caching, and Gemini fallback. | Delivered 4 resilient GenAI features while cutting repeated token costs by >85%. | [Amazon Bedrock User Guide](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html), [Cross-Region Inference](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles-support.html) |
| **Week 9** | Containerized Spring Boot on **Amazon ECR**, deployed **ALB** + **Amazon ECS Fargate**, and injected KMS secrets via **SSM Parameter Store**. | Serverless backend running healthy on Fargate with zero plaintext secrets in code or env files. | [Amazon ECS on AWS Fargate](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html), [SSM Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html) |
| **Week 10** | Deployed SPA to **S3 + CloudFront (OAC + CloudFront Function)**, attached **AWS WAF (`project-f-waf`)**, and automated keyless CI/CD via **GitHub Actions OIDC**. | Live HTTPS production at `https://d1tfb39o1ucbfq.cloudfront.net` with automated rolling deployments. | [CloudFront OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html), [AWS WAF Docs](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html), [GitHub OIDC with AWS](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services) |
| **Week 11** | Configured **ECS Auto Scaling** (`Min=1, Max=2` across 2 AZs), locked 3-tier Security Groups (`pl-31a34658`), attached **S3 Gateway Endpoint**, and enabled **CloudWatch + SNS + CloudTrail**. | Achieved zero-bypass security posture, automated burst scaling, and real-time email alerting. | [ECS Service Auto Scaling](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-auto-scaling.html), [Amazon CloudWatch Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html) |
| **Week 12** | Conducted FinOps cost audit (reclaimed idle EIPs/EC2s, enabled S3 & ECR Lifecycles), ran E2E load/failover tests, authored 3 blogs, and finalized bilingual FCAJ documentation. | Optimized monthly cloud spend, validated live production demo, and completed all FCAJ deliverables. | [AWS Pricing Calculator](https://calculator.aws/), [S3 Lifecycle Management](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html) |

*(Tip: Expand each week on your personal Hugo report page with `Monday → Friday` daily bullet logs describing your specific commits and AWS tasks).*

---

## 3. Events Participated (Minimum 03 Events Required)

> **MANDATORY**: Include a **clear, unobstructed check-in photo of your face** at each event.

### Event 1: `<Event Title 1 — e.g., AWS First Cloud AI Journey Kick-off / AWS Cloud Day / GenAI Builders Workshop>`
- **Date & Time**: `<DD/MM/2026, HH:MM – HH:MM>`
- **Location**: `<e.g., AWS Vietnam Office, 36th Floor, Bitexco Financial Tower, District 1, HCMC>`
- **Role**: Attendee
- **Key Takeaways**: `<3–4 bullet points summarizing the technical sessions>`
- **Check-in Photo (Clear Face)**: `![Event 1 Check-in](./images/event-1-checkin.jpg)`
- **Personal Reflection & Project Application**: `<How insights from this event shaped your work on Project F>`

### Event 2: `<Event Title 2>`
- **Date & Time**: `<DD/MM/2026>`
- **Location**: `<Venue>`
- **Role**: Attendee
- **Key Takeaways**: `<Key technical learnings>`
- **Check-in Photo (Clear Face)**: `![Event 2 Check-in](./images/event-2-checkin.jpg)`
- **Personal Reflection & Project Application**: `<Connection to your AWS Pillar / Slice>`

### Event 3: `<Event Title 3>`
- **Date & Time**: `<DD/MM/2026>`
- **Location**: `<Venue>`
- **Role**: Attendee
- **Key Takeaways**: `<Key technical learnings>`
- **Check-in Photo (Clear Face)**: `![Event 3 Check-in](./images/event-3-checkin.jpg)`
- **Personal Reflection & Project Application**: `<Connection to your AWS Pillar / Slice>`

---

## 4. Self-Evaluation

| # | Evaluation Criterion | Rating (`Good` / `Fair` / `Average`) | Specific Personal Commentary & Evidence |
| :-: | :--- | :---: | :--- |
| 1 | **Technical Knowledge** | `Good` | `<Personalize: Hands-on proficiency designing and operating VPC, ECS Fargate, RDS, S3 Pre-signed URLs, CloudFront/WAF, and Bedrock>` |
| 2 | **Self-Learning & Research Ability** | `Good` | `<Personalize: Independently researched official AWS docs to solve Sydney Bedrock Inference Profiles and keyless GitHub OIDC>` |
| 3 | **Proactiveness** | `Good` | `<Personalize: Proactively audited billing metrics, reclaimed unused Elastic IPs, and tightened Security Group rules>` |
| 4 | **Discipline & Rule Compliance** | `Good` | `<Personalize: Consistently maintained daily/weekly worklogs, met office attendance requirements, and enforced zero hardcoded secrets>` |
| 5 | **Communication Skills** | `Good` | `<Personalize: Clearly articulated API contracts and cloud architecture trade-offs during team syncs and mentor reviews>` |
| 6 | **Teamwork** | `Good` | `<Personalize: Collaborated smoothly across Dual-Axis ownership boundaries with clean Git workflows and shared S3/Auth modules>` |
| 7 | **Problem-Solving Capability** | `Good` | `<Personalize: Describe one concrete production bug or infrastructure issue you diagnosed and resolved>` |
| 8 | **Contribution to Workshop** | `Good` | `<Personalize: Delivered assigned full-stack slice, provisioned assigned AWS Pillar, and co-authored bilingual lab documentation>` |

---

## 5. Sharing and Feedback

1. **Reflections on the AWS FCAJ Internship Program**:
   `<Write 4–6 authentic sentences in your own voice about the practical cloud engineering culture, mentorship support, and transitioning from local academic projects to running a real 15-service production stack on AWS>`.
2. **Overall Satisfaction Level**: `<e.g., Highly Satisfied (9.5/10)>`.
3. **Areas for Improvement**:
   `<e.g., Adding mid-program hands-on security & FinOps architecture review clinics to help teams catch unused EIPs or overly permissive Security Groups earlier>`.
4. **Would you recommend FCAJ to friends and juniors? Why?**:
   `Yes, wholeheartedly. <Briefly explain why: real-world ownership of production AWS services, cost-conscious architecture design, and strong community mentorship>`.
