---
title: "VPC, routing, and security groups"
weight: 1
chapter: false
pre: "<b>5.3.1. </b>"
---

## Step 1. Create the VPC and subnets
In Singapore, open **VPC → Your VPCs → Create VPC → VPC and more**. Create `projectf-vpc` with CIDR `10.0.0.0/16` and two AZs. Configure public subnets `10.0.0.0/20` and `10.0.16.0/20`, and private subnets `10.0.128.0/20` and `10.0.144.0/20`. Attach an internet gateway and route public traffic to it. Select the S3 gateway endpoint and the relevant route tables. Review the resources before saving.

## Step 2. Turn on public IPv4 assignment
For each public subnet, open **Actions → Edit subnet settings**, enable automatic public IPv4 assignment, and save.

## Step 3. Configure the three security groups
```text
Internet -> CloudFront (Prefix List) -> [alb-sg :80] -> [projectf-ecs-sg :8080] -> [rds-sg :5432]
```

1. Create `alb-sg` in `projectf-vpc`. Allow TCP 80 from the CloudFront origin-facing managed prefix list.
2. Create `projectf-ecs-sg`. Allow TCP 8080 from `alb-sg`.
3. Create `rds-sg`. Allow PostgreSQL TCP 5432 from `projectf-ecs-sg`. Use the database administration path in step 5.3.2 and remove temporary administration access after initialization.

<!-- Screenshot: Create vpc and more (/images/5-Workshop/5.3-Network-and-Database/01-create-vpc-and-more.png) -->

<!-- Screenshot: Enable auto assign public ip (/images/5-Workshop/5.3-Network-and-Database/02-enable-auto-assign-public-ip.png) -->

<!-- Screenshot: Create alb sg (/images/5-Workshop/5.3-Network-and-Database/03-create-alb-sg.png) -->

<!-- Screenshot: Create ecs sg (/images/5-Workshop/5.3-Network-and-Database/04-create-ecs-sg.png) -->

<!-- Screenshot: Create rds sg (/images/5-Workshop/5.3-Network-and-Database/05-create-rds-sg.png) -->
