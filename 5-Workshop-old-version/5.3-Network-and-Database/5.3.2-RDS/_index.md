---
title: "RDS PostgreSQL and schema"
weight: 2
chapter: false
pre: "<b>5.3.2. </b>"
---

After we have the `projectf-vpc` and `rds-sg` networks in section `5.3.1`, we will initialize the **Amazon RDS for PostgreSQL** database and load the entire table structure and sample data from the `./database/*` directory.

---

## Step 1: Create DB Subnet Group in `projectf-vpc` network

1. On the **AWS Management Console** search bar, type **`RDS`** and open the **Aurora and RDS** service.
2. In the left menu, select **`Subnet groups`** → press the orange button **`Create DB subnet group`**.
3. In section **Subnet group details**:
   -  **Name**: Enter `projectf-rds-subnet-group`
   -  **Description**: Enter `Subnet group for Project F RDS PostgreSQL`
  - **VPC**: Select **`projectf-vpc`**.
4. In section **Add subnets**:
   -  **Availability Zones**: Select both **`ap-southeast-1a`** and **`ap-southeast-1b`**.
   -  **Subnets**: Select 2 Private Subnets (`10.0.128.0/20` and `10.0.144.0/20`) *(Note: If you want to load the SQL file directly from the DBeaver application on your personal computer without using Bastion Host in VPC, you can choose 2 Public Subnets during the first load of SQL, then lock Inbound `rds-sg` to only receive from `projectf-ecs-sg`)*.
5. Press the **`Create`** button.

![Create DB Subnet Group for Amazon RDS in projectf-vpc ](/images/5-Workshop/5.3-Network-and-Database/06-create-rds-subnet-group.png)
*(Figure 5.3.6: Fill in the name `projectf-rds-subnet-group`, select `projectf-vpc` and 2 Subnets go through 2 AZ)*

---

## Step 2: Initialize Amazon RDS for PostgreSQL (`project-f-database-1`)

1. In the left menu of **RDS**, select **`Databases`** → press the orange button **`Create database`**.
2. In section **Choose a database creation method**, select **`Standard create`**.
3. In section **Engine options**:
   -  **Engine type**: Select **`PostgreSQL`**.
   -  **Engine version**: Select **`PostgreSQL 18`** (or the latest default `16.x` / `17.x` / `18.x`).
4. In section **Templates**: Select **`Free tier`** (or **`Sandbox / Dev/Test`** if the account has passed the first 12 months).
5. In item **Availability and durability**: If this item is displayed, select **`Single-AZ DB instance deployment (1 instance)`**.
6. In section **Settings**:
   -  **DB instance identifier**: Enter `project-f-database-1`
   -  **Master username**: Enter `postgres`
   - **Credentials management**: Select **`Self managed`** (uncheck *Manage master credentials in AWS Secrets Manager*).
   -  **Master password** & **Confirm master password**: Enter your strong password (for example: `ProjectF_DbPass_2026!`) and **note this password** so we can save it later in the SSM Parameter Store.
7. In section **Instance configuration**:
   - Select line **`Burstable classes (includes t classes)`** → select **`db.t4g.micro`** (`2 vCPUs`, `1 GiB RAM`).
8. In section **Storage**:
   -  **Storage type**: Select **`General Purpose SSD (gp2)`** (or `gp3`).
   -  **Allocated storage**: Enter `20` GiB.
   - Expand *Storage autoscaling* and **uncheck** `Enable storage autoscaling` to permanently control capacity in the lab.
9. In section **Connectivity**:
   -  **Compute resource**: Select **`Don't connect to an EC2 compute resource`**.
   -  **Virtual private cloud (VPC)**: Select **`projectf-vpc`**.
   -  **DB subnet group**: Select **`projectf-rds-subnet-group`**.
   - **Public access**:
     - Select **`No`** to completely isolate in VPC * (or temporarily select **`Yes`** if you connect directly from DBeaver on your personal computer to run the SQL file initialized in Step 3, then press `Modify` to switch back to **`No`** immediately after loading to avoid incurring Public IPv4 fees)*.
   -  **VPC security group (firewall)**: Select **`Choose existing`** → remove group `default` and select **`rds-sg`**.
10. Expand entry **Additional configuration**:
    -  **Initial database name**: Enter `project_f_db` *(or keep the default `postgres` according to your JDBC series)*.
    -  **Backup**: Set **Backup retention period** to `1 day`.
    -  **Encryption**: Keep the product **`Enable encryption`**.
11. Scroll to the bottom of the page and click the button **`Create database`**. The initialization process will take about 5–7 minutes until the column is ready **Status** turns blue **`Available`**.

![Initialize RDS PostgreSQL db.t4g.micro attach rds-sg ](/images/5-Workshop/5.3-Network-and-Database/07-create-rds-postgres-instance.png)
*(Figure 5.3.7: Configuring `project-f-database-1` with `db.t4g.micro`, `20 GiB`, attaching `projectf-vpc` and `rds-sg`)*

12. When the status is **`Available`**, click on the name **`project-f-database-1`**, look at the **`Connectivity & security`** tab and copy the address **Endpoint** (for example: `project-f-database-1.xxxx.ap-southeast-1.rds.amazonaws.com`).

---

## Step 3: Load file SQL to initialize Schema and sample data (`./database/*`) with DBeaver

Once RDS is ready, we'll run the SQL file to initialize all the tables, views, Cognito binding functions, and sample data from the project's `./database/*` folder:

1. Open the **DBeaver** (or **pgAdmin 4**) software on your personal computer → click the **`New Database Connection`** icon → select **`PostgreSQL`** → click **`Next`**.
2. At the **Main** tab, fill in the boxes:
   -  **Host**: Paste the **Endpoint** address of RDS just copied in Step 2.
   - **Port**: `5432`
   -  **Database**: `postgres` (or `project_f_db`).
   - **Username**: `postgres`
   -  **Password**: Enter the Master Password you set in Step 2.
3. Switch to tab **`SSL`** (located right next to the *Main* tab):
   - Select **`Use SSL`** and select **SSL mode** as **`require`**.
4. Press button **`Test Connection...`** to confirm successful connection → press **`Finish`**.
5. Right-click on the newly created connection RDS in DBeaver → select **`SQL Editor` → `New SQL Script`**:
   - **Run the Unified Schema initialization file**: Open the initialization file in the `./database/` folder (downloaded from your GitHub Fork), paste it into the SQL Editor window, and click **`Execute SQL Script` (`Alt + X`)** to create full tables, enums, views, and `projectf_private.*` functions that are compatible with Amazon Cognito.
   - **Run the sample data file (Seed)**: Continue to open the seed file in the `./database/` folder and press **`Execute SQL Script` (`Alt + X`)** to load the sample club, event season and admin account data.

![Connect DBeaver to Amazon RDS and run the initialization script with seed data in the database directory](/images/5-Workshop/5.3-Network-and-Database/08-dbeaver-run-init-and-seed-sql.png)
*(Figure 5.3.8: Connect DBeaver to Endpoint of RDS with `SSL mode = require` and execute 2 initialization & seed files SQL from folder `./database/*`)*

---

## Step 4: Lock private access rights for RDS after loading SQL

Right after loading 2 files SQL on DBeaver:
1. You go back to **VPC → Security groups → `rds-sg` → Edit inbound rules**: Delete the temporary line `My IP` (if any), keep only **only 1 line** allowing port `5432` from **`projectf-ecs-sg`**.
2. If in Step 2 you temporarily enabled `Public access = Yes` to load SQL from your personal computer, go to **RDS → Databases → `project-f-database-1` → Modify** → switch **Public access** to **`No`** → select **`Apply immediately`** to immediately revoke Public IPv4 and ensure the Database is completely isolated from the Internet.
