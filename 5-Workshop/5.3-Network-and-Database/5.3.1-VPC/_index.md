---
title: "VPC, routing, and security groups"
weight: 1
chapter: false
pre: "<b>5.3.1. </b>"
---

In this step, create a VPC across two Availability Zones in Singapore (`ap-southeast-1`). Configure routing, add a free **S3 gateway endpoint**, and use three security groups to control traffic between application tiers.

---

## Step 1: Create VPC, 4 Subnets (2 Public, 2 Private) and Internet Gateway

To quickly create the entire standard network structure without having to type each routing table individually, you use the **VPC and more** visual generator on the AWS Console:

1. On the **AWS Management Console** search bar (make sure **`Asia Pacific (Singapore) ap-southeast-1`** is selected in the upper right corner), type **`VPC`** and open the **VPC** service.

![Search and open the VPC service on the AWS Console](/images/5-Workshop/5.3-Network-and-Database/01-vpc-search.jpg)

2. In the left menu, select **`Your VPCs`** and then press the **`Create VPC`** button in the upper right corner.

![Click the Create VPC button on the Your VPCs page ](/images/5-Workshop/5.3-Network-and-Database/02-vpc-create-btn.png)

3. In section **Resources to create**, select box **`VPC and more`** and then fill in:
   -  **Name tag auto-generation**: Keep **`Auto-generate`** and enter `projectf` (AWS will automatically name VPC as `projectf-vpc`).
   -  **IPv4 CIDR block**: Enter `10.0.0.0/16`.
   -  **IPv6 CIDR block**: Hold **`No IPv6 CIDR block`**.
   -  **Tenancy**: Hold **`Default`**.

![Select VPC and more, name projectf and CIDR 10.0.0.0/16 ](/images/5-Workshop/5.3-Network-and-Database/03-vpc-and-more-settings.png)

4. Scroll down to the number of AZ and Subnet:
   -  **Number of Availability Zones (AZs)**: Select **`2`**.
   -  **Number of public subnets**: Select **`2`**.
   -  **Number of private subnets**: Select **`2`**.
   - *(Optional)* Expand **Customize subnets CIDR blocks** if you want to set the correct ranges according to your design: Public `10.0.0.0/20` and `10.0.16.0/20`; Private `10.0.128.0/20` and `10.0.144.0/20`.

![Select 2 AZ, 2 public subnets and 2 private subnets](/images/5-Workshop/5.3-Network-and-Database/04-vpc-az-subnets.jpg)

5. Scroll down and configure:
   -  **NAT gateways ($)**: Choose **`None`** *(do not use NAT Gateway to save more than $32/month)*.
   -  **VPC endpoints**: Select **`S3 Gateway`** *(AWS attaches the free S3 Gateway Endpoint to the routing tables)*.
   -  **DNS options**: Check both boxes **`Enable DNS hostnames`** and **`Enable DNS resolution`**.
   - Check the **Preview** diagram on the right and then press the **`Create VPC`** button.

![Select NAT gateways None, S3 Gateway, enable DNS hostnames and click Create VPC ](/images/5-Workshop/5.3-Network-and-Database/05-vpc-nat-endpoint-dns.jpg)

6. When created, the `projectf-vpc` detail page displays **Resource map** including 4 Subnets, Route tables, Internet Gateway (`projectf-igw`) and S3 Gateway Endpoint (`projectf-vpce-s3`). You **copy the VPC ID** to use in the following steps.

![Resource map of projectf-vpc after successfully created](/images/5-Workshop/5.3-Network-and-Database/06-vpc-created-resource-map.jpg)

---

## Step 2: Turn on automatically granting Public IPv4 to 2 Public Subnets

Because our ECS Fargate tasks will run in the Public Subnet (locked Inbound by Security Group) to directly call Cognito, SES and Bedrock without NAT Gateway fees, you enable the IP automatic flag for 2 Public Subnets as follows:

1. On the left menu of page **VPC**, select **`Subnets`** and type `projectf` in the filter box to correctly display the 4 Subnets just created.

![List of 4 Subnets of projectf-vpc](/images/5-Workshop/5.3-Network-and-Database/07-subnets-list.png)

2. Select a Public Subnet (for example `projectf-subnet-public2-ap-southeast-1b`) → press the **`Actions`** button in the right corner → select **`Edit subnet settings`**.

![Select Public Subnet then click Actions and Edit subnet settings](/images/5-Workshop/5.3-Network-and-Database/08-subnet-edit-settings-menu.jpg)

3. In section **Auto-assign IP settings**, check box **`Enable auto-assign public IPv4 address`** → scroll down to the bottom of the page and click **`Save`**.

![Check Enable auto-assign public IPv4 address for Public Subnet](/images/5-Workshop/5.3-Network-and-Database/09-subnet-public-auto-assign-ip.jpg)

4. Repeat the above operation exactly for the remaining Public Subnet (`projectf-subnet-public1-ap-southeast-1a`): select subnet → `Actions` → `Edit subnet settings` → select `Enable auto-assign public IPv4 address` → `Save`.

![Select Public Subnet public1 then click Actions and Edit subnet settings](/images/5-Workshop/5.3-Network-and-Database/10-subnet-public1-edit-menu.png)

---

## Step 3: Set up a chain of 3 Security Groups to lock each layer

We will create 3 Security Groups linked in series to ensure that external users must go through **CloudFront + WAF** and cannot be shortened to ALB, ECS or RDS:

```text
Internet -> CloudFront (Prefix List) -> [alb-sg :80] -> [projectf-ecs-sg :8080] -> [rds-sg :5432]
```

###  3.1. Create the first Security Group for ALB (`alb-sg`)

1. On the **AWS Management Console** search bar, type **`Security groups`** and select **Security groups** (or select directly from the left menu on the **VPC** page).

![Search and open Security groups on AWS Console](/images/5-Workshop/5.3-Network-and-Database/11-sg-search.jpg)

2. Press the **`Create security group`** button in the upper right corner.

![Click the Create security group button](/images/5-Workshop/5.3-Network-and-Database/12-sg-create-btn.png)

3. In section **Basic details**:
   -  **Security group name**: Enter `alb-sg`
   -  **Description**: Enter `Allow HTTP traffic only from CloudFront origin-facing prefix list`
   -  **VPC**: Draw the list and select **`projectf-vpc`** just created in Step 1.

![Fill in Basic details and select projectf-vpc for alb-sg ](/images/5-Workshop/5.3-Network-and-Database/13-alb-sg-basic-details.png)

4. In section **Inbound rules**, click **`Add rule`**:
   -  **Type**: Select **`HTTP`** (Port `80`).
   -  **Source**: Select **`Custom`** → type `pl-31a34658` and select **`com.amazonaws.global.cloudfront.origin-facing (pl-31a34658)`**.
   - Keep the default **Outbound rules** (`All traffic` → `0.0.0.0/0`), scroll down to the bottom of the page and click **`Create security group`**.

![Configure Inbound rule HTTP 80 from pl-31a34658 and click Create security group](/images/5-Workshop/5.3-Network-and-Database/14-alb-sg-inbound-rules.png)

5. When the screen displays the green message **`Security group (... | alb-sg) was created successfully`**, it is complete.

![Successfully created Security Group alb-sg](/images/5-Workshop/5.3-Network-and-Database/15-alb-sg-created.png)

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

![Configure Security Group projectf-ecs-sg to open port 8080 from alb-sg ](/images/5-Workshop/5.3-Network-and-Database/16-ecs-sg-config.png)

![Successfully created Security Group projectf-ecs-sg](/images/5-Workshop/5.3-Network-and-Database/17-ecs-sg-created.png)

###  3.3. Create a third Security Group for Amazon RDS (`rds-sg`)

1. Return to the **Security groups** list → click **`Create security group`**.
2. In section **Basic details**:
   -  **Security group name**: Enter `rds-sg`
   -  **Description**: Enter `Allow PostgreSQL 5432 from ECS security group`
  - **VPC**: Select **`projectf-vpc`**.
3. In section **Inbound rules**, click **`Add rule`**:
   - **Line 1**: **Type** select **`PostgreSQL`** (Port `5432`), **Source** select **`Custom`** → type `projectf-ecs-sg` and select Security Group **`projectf-ecs-sg`** just created in section 3.2.
   - **Line 2 (open temporarily to load SQL from personal computer in section `5.3.2`)**: Click **`Add rule`**, **Type** select **`PostgreSQL`** (Port `5432`), **Source** select **`Anywhere-IPv4`** (`0.0.0.0/0`). *(Immediately after loading the SQL file in section `5.3.2`, we will delete this line to lock the Database).*
4. Press **`Create security group`**.

![Configure Security Group rds-sg to open port 5432 from projectf-ecs-sg and temporarily Anywhere-IPv4 ](/images/5-Workshop/5.3-Network-and-Database/18-rds-sg-config.png)

![Successfully created Security Group rds-sg](/images/5-Workshop/5.3-Network-and-Database/19-rds-sg-created.png)

[AWS reference to S3 Gateway Endpoints ](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)
