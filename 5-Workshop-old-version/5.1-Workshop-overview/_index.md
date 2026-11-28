---
title: "Overview and cost"
weight: 1
chapter: false
pre: "<b>5.1. </b>"
---

## Architecture

```text
Browser -> CloudFront + WAF -> Private S3 web origin (OAC)
                           -> /api/* -> ALB -> ECS Fargate -> RDS PostgreSQL
Browser -> Private S3 file bucket through Spring Boot presigned URLs
ECS -> Cognito, SES, SSM, and Bedrock Runtime
```

The main stack runs in Singapore (`ap-southeast-1`). Bedrock Runtime is configured in Sydney (`ap-southeast-2`) with APAC inference profiles. RDS uses Single-AZ. ECS can scale from one task to two under load, so the baseline does not provide active two-AZ redundancy.

## Estimated cost

The figures below come from the team's AWS Pricing Calculator export, in USD per month before credits and subject to its workload assumptions.

| Item | USD/month |
|---|---:|
| Fargate | 13.27 |
| ALB | 18.63 |
| RDS PostgreSQL | 21.01 |
| WAF | 10.12 |
| Public IPv4 | 7.30 |
| S3, data transfer, CloudFront, SES, Bedrock, and other entries | 3.76 |
| **Export total** | **74.09** |

Update the address count, Fargate hours, LCU usage, RDS storage, and token volume for your lab. Check credits and allowances in Billing.

[Project F architecture](https://github.com/kazetani-SE/Project-F/blob/main/docs/ARCHITECTURE_AND_AWS.md) · [AWS Pricing Calculator](https://calculator.aws/)
