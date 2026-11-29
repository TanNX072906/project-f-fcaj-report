---
title: "VPC and security groups"
weight: 1
chapter: false
pre: "<b>5.3.1. </b>"
---

In this step, create a VPC across two Availability Zones in Singapore (`ap-southeast-1`). Configure routing, add a free **S3 gateway endpoint**, and use three security groups to control traffic between application tiers.

---

## Step 1: Create VPC, 4 Subnets (2 Public, 2 Private) and Internet Gateway

To quickly create the entire standard network structure without having to type each routing table individually, you use the **VPC and more** visual generator on the AWS Console:

1. On the **AWS Management Console** search bar (make sure **`Asia Pacific (Singapore) ap-southeast-1`** is selected in the upper right corner), type **`VPC`** and open the service.
2. Right on page **VPC dashboard**, click the orange button **`Create VPC`**.
3. In section **Resources to create**, select cell **`VPC and more`**:
   -  **Name tag auto-generation**: Enter `projectf` (AWS will automatically name VPC as `projectf-vpc`).
   -  **IPv4 CIDR block**: Enter `10.0.0.0/16`.
   -  **Number of Availability Zones (AZs)**: Select **`2`** (expand *Customize AZs * to make sure `ap-southeast-1a` and `ap-southeast-1b` are selected).
   -  **Number of public subnets**: Select **`2`**.
   -  **Number of private subnets**: Select **`2`**.
   - Expand section **Customize subnets CIDR blocks** and fill in the following:
     - **Public subnet in ap-southeast-1a**: `10.0.0.0/20`
     - **Public subnet in ap-southeast-1b**: `10.0.16.0/20`
     - **Private subnet in ap-southeast-1a**: `10.0.128.0/20`
     - **Private subnet in ap-southeast-1b**: `10.0.144.0/20`
   -  **NAT gateways ($)**: Choose **`None`** *(we don't use NAT Gateway to save more than $32/month)*.
   -  **VPC endpoints**: Select **`S3 Gateway`** *(AWS will automatically attach the free S3 Gateway Endpoint to both Public and Private routing tables)*.
   -  **DNS options**: Check both boxes **`Enable DNS hostnames`** and **`Enable DNS resolution`**.
4. Check the **Preview** diagram on the right, then scroll down to the bottom of the page and press the **`Create VPC`** button.

![Initialize VPC 2 AZ with 4 Subnets, Internet Gateway and S3 Gateway Endpoint on VPC Console](/images/5-Workshop/5.3-Network-and-Database/01-create-vpc-and-more.png)
*(Figure 5.3.1: Select `VPC and more`, configure CIDR `10.0.0.0/16`, 2 Public Subnets, 2 Private Subnets, `NAT gateways = None` and `VPC endpoints = S3 Gateway`)*

---

## Step 2: Turn on automatically granting Public IPv4 to 2 Public Subnets

Because our ECS Fargate tasks will run in the Public Subnet (locked Inbound by Security Group) to directly call Cognito, SES and Bedrock without NAT Gateway fees, you enable the IP automatic flag for 2 Public Subnets as follows:

1. In the left menu of page **VPC**, select **`Subnets`**.
2. Select **`projectf-subnet-public1-ap-southeast-1a`** → press the **`Actions`** button in the right corner → select **`Edit subnet settings`**.
3. In section **Auto-assign IP settings**, check box **`Enable auto-assign public IPv4 address`** → click **`Save`**.
4. Repeat the above operation exactly for **`projectf-subnet-public2-ap-southeast-1b`**.

![Turn on Enable auto-assign public IPv4 address for 2 Public Subnets](/images/5-Workshop/5.3-Network-and-Database/02-enable-auto-assign-public-ip.png)
*(Figure 5.3.2: Go to `Subnets → Actions → Edit subnet settings` and select `Enable auto-assign public IPv4 address` for both Public Subnets)*

---

## Step 3: Set up a chain of 3 Security Groups to lock each layer

We will create 3 Security Groups linked in series to ensure that external users must go through **CloudFront + WAF** and cannot be shortened to ALB, ECS or RDS:

```text
Internet -> CloudFront (Prefix List) -> [alb-sg :80] -> [projectf-ecs-sg :8080] -> [rds-sg :5432]
```

###  3.1. Create the first Security Group for ALB (`alb-sg`)

1. In the left menu of **VPC**, select **`Security groups`** (under the *Security* group) → press the **`Create security group`** button.
2. In section **Basic details**:
   -  **Security group name**: Enter `alb-sg`
   -  **Description**: Enter `Allow HTTP traffic only from CloudFront origin-facing prefix list`
   -  **VPC**: Draw the list and select **`projectf-vpc`** just created in Step 1.
3. In section **Inbound rules**, click **`Add rule`**:
   -  **Type**: Select **`HTTP`** (Port `80`).
   -  **Source**: Select **`Custom`** → type in the box next to the word `pl-` and select **`com.amazonaws.global.cloudfront.origin-facing (pl-31a34658)`**.
4. Keep the default **Outbound rules** (`All traffic` → `0.0.0.0/0`), scroll down to the bottom of the page and click **`Create security group`**.

![Create Security Group alb-sg to only open port 80 for CloudFront Prefix List](/images/5-Workshop/5.3-Network-and-Database/03-create-alb-sg.png)
*(Figure 5.3.3: Configuring `alb-sg` in `projectf-vpc` with Inbound `HTTP (80)` from Prefix List of CloudFront)*

###  3.2. Create a second Security Group for ECS Fargate (`projectf-ecs-sg`)

1. Return to the **Security groups** list → click **`Create security group`**.
2. In section **Basic details**:
   -  **Security group name**: Enter `projectf-ecs-sg`
   -  **Description**: Enter `Allow port 8080 traffic only from ALB security group`
  - **VPC**: Select **`projectf-vpc`**.
3. In section **Inbound rules**, click **`Add rule`**:
   -  **Type**: Select **`Custom TCP`**.
   -  **Port range**: Enter `8080`.
   - **Source**: Select **`Custom`** → type `alb-sg` and select the correct Security Group **`alb-sg`** just created in section 3.1.
4. Press **`Create security group`**.

![Create Security Group projectf-ecs-sg to only receive port 8080 connections from alb-sg ](/images/5-Workshop/5.3-Network-and-Database/04-create-ecs-sg.png)
*(Figure 5.3.4: Configure `projectf-ecs-sg` to only open port `8080` for source `alb-sg`)*

###  3.3. Create a third Security Group for Amazon RDS (`rds-sg`)

1. Return to the **Security groups** list → click **`Create security group`**.
2. In section **Basic details**:
   -  **Security group name**: Enter `rds-sg`
   -  **Description**: Enter `Allow PostgreSQL 5432 from ECS security group`
  - **VPC**: Select **`projectf-vpc`**.
3. In section **Inbound rules**, click **`Add rule`**:
   -  **Type**: Select **`PostgreSQL`** (Port `5432`).
   -  **Source**: Select **`Custom`** → type `projectf-ecs-sg` and select Security Group **`projectf-ecs-sg`** just created in section 3.2.
   - *(Practice note: If in the next step `5.3.2` you need to connect from DBeaver on your personal computer to load the SQL file for the first time, press `Add rule` to add 1 line `PostgreSQL (5432)` and `Source = My IP`, and immediately after loading SQL, we will delete that line `My IP`).*
4. Press **`Create security group`**.

![Create Security Group rds-sg to allow port 5432 from projectf-ecs-sg ](/images/5-Workshop/5.3-Network-and-Database/05-create-rds-sg.png)
*(Figure 5.3.5: Configure `rds-sg` to open port `5432` for `projectf-ecs-sg`)*

[AWS reference to S3 Gateway Endpoints ](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)
