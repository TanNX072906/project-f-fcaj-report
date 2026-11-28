---
title: "Network and database"
weight: 3
chapter: false
pre: "<b>5.3. </b>"
---

Prepare the VPC and PostgreSQL before deploying application services.

1. [Create the VPC, routing, and security groups]({{< relref "/5-Workshop/5.3-Network-and-Database/5.3.1-VPC/_index.md" >}}). Use two public and two private subnets across two Singapore Availability Zones. Create the S3 gateway endpoint and restrict access between CloudFront, ALB, ECS, and PostgreSQL.
2. [Create RDS and load the schema]({{< relref "/5-Workshop/5.3-Network-and-Database/5.3.2-RDS/_index.md" >}}). Load the initialization and demo SQL from `database/`, then verify that the RDS security group accepts application connections from the ECS security group.
