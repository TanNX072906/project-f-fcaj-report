---
title: "Network and database"
weight: 3
chapter: false
pre: "<b>5.3. </b>"
---

In this section, we will build the first infrastructure layer for **Project F** in Region **Singapore (`ap-southeast-1`)** in two closely linked steps:

1. **[5.3.1. Set up a multi-AZ VPC network, S3 Gateway Endpoint and security group chain]({{< relref "/5-Workshop/5.3-Network-and-Database/5.3.1-VPC/_index.md" >}})**:
   - Initialize virtual network `projectf-vpc` (`10.0.0.0/16`) through 2 Availability Zones (`ap-southeast-1a` and `ap-southeast-1b`) with 2 Public Subnets and 2 Private Subnets.
   - Create a free **S3 gateway VPC endpoint** to keep S3 traffic on the AWS network.
   - Restrict each tier with **three security groups**: `CloudFront Prefix List` → `alb-sg` (port `80`) → `projectf-ecs-sg` (port `8080`) → `rds-sg` (port `5432`).
2. **[5.3.2. Initialize Amazon RDS PostgreSQL and load the database Schema]({{< relref "/5-Workshop/5.3-Network-and-Database/5.3.2-RDS/_index.md" >}})**:
   - Create **DB Subnet Group** and initialize **Amazon RDS for PostgreSQL** (`db.t4g.micro`, Single-AZ) using the newly created `rds-sg` in section `5.3.1`.
   - Connect from **DBeaver / pgAdmin 4** on your personal computer to run 2 files to initialize the table structure and sample data in the `./database/*` folder, then lock `rds-sg` to only allow the Backend container (`projectf-ecs-sg`) to access.

> **Practice tip**: Open a small note file (Notepad) to save **VPC ID**, **4 Subnet IDs**, **3 Security Group IDs** and **RDS Endpoint** that arise in this chapter so we can quickly paste it into the configuration in chapter `5.4`.
