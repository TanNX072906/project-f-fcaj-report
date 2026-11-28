---
title: "VPC and security groups"
weight: 1
chapter: false
pre: "<b>5.3.1. </b>"
---

1. In **VPC → Your VPCs**, create `10.0.0.0/16` in Singapore and enable DNS resolution and hostnames.
2. Create public subnets `10.0.0.0/20`, `10.0.16.0/20` and private subnets `10.0.128.0/20`, `10.0.144.0/20`, with each pair spanning two AZs. Attach an Internet Gateway and add `0.0.0.0/0` to the public route table.
3. In **Endpoints**, create a gateway endpoint for `com.amazonaws.ap-southeast-1.s3` and select the workload route tables. It serves S3 traffic originating in the VPC. Browsers reach S3 directly through presigned URLs.
4. Create three security groups. The lab design allows TCP 80 to the ALB from `com.amazonaws.global.cloudfront.origin-facing`. ECS allows 8080 from the ALB group. RDS allows 5432 from the ECS group. For HTTPS to the ALB, configure the listener, certificate, and port 443 accordingly.
5. Verify the RDS subnets use private route tables and that the database group has no internet inbound rule.

[AWS S3 gateway endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)
