---
title: "RDS PostgreSQL and schema initialization"
weight: 2
chapter: false
pre: "<b>5.3.2. </b>"
---

After we have the `projectf-vpc` and `rds-sg` networks in section `5.3.1`, we will initialize the **Amazon RDS for PostgreSQL** database and load the entire table structure and sample data from the `./database/*` directory.

---

## Step 1: Create DB Subnet Group in `projectf-vpc` network

1. On the **AWS Management Console** search bar, type **`RDS`** and open the **Aurora and RDS** service.

![Search and open the Aurora and RDS service on the AWS Console](/images/5-Workshop/5.3-Network-and-Database/20-rds-search.jpg)

2. In the left menu, select **`Subnet groups`** → press the **`Create DB subnet group`** button in the upper right corner.

![Select Subnet groups and click Create DB subnet group](/images/5-Workshop/5.3-Network-and-Database/21-rds-subnet-groups-create-btn.png)

3. In section **Subnet group details** and **Add subnets**:
   -  **Name**: Enter `projectf-rds-subnet-group`
   -  **Description**: Enter `Subnet group for Project F RDS PostgreSQL`
  - **VPC**: Select **`projectf-vpc`**.
   -  **Availability Zones**: Select both **`ap-southeast-1a`** and **`ap-southeast-1b`**.
   -  **Subnets**: Select 2 Private Subnets (`projectf-subnet-private1-ap-southeast-1a` — `10.0.128.0/20` and `projectf-subnet-private2-ap-southeast-1b` — `10.0.144.0/20`).
   - Press the **`Create`** button.

![Fill in projectf-rds-subnet-group information and select 2 Private Subnets above 2 AZ ](/images/5-Workshop/5.3-Network-and-Database/22-rds-subnet-group-details.jpg)

4. When the screen displays **`Successfully created projectf-rds-subnet-group`** with status **`Complete`** is complete.

![Successfully created DB Subnet Group projectf-rds-subnet-group](/images/5-Workshop/5.3-Network-and-Database/23-rds-subnet-group-created.png)

---

## Step 2: Initialize Amazon RDS for PostgreSQL (`project-f-database-1`)

1. In the left menu of **RDS**, select **`Databases`** → press the **`Create database`** button → select **`Full configuration`**.

![Click Create database and select Full configuration](/images/5-Workshop/5.3-Network-and-Database/24-rds-create-db-full-config.png)

2. In section **Engine options**, **Choose a database creation method** and **Templates**:
   -  **Engine type**: Select **`PostgreSQL`**.
   -  **Choose a database creation method**: Select **`Full configuration`** (or `Standard create`).
   -  **Templates**: Select **`Dev/Test`** (or **`Free tier`** if displayed).

![Select PostgreSQL, Full configuration and model Dev/Test ](/images/5-Workshop/5.3-Network-and-Database/25-rds-engine-template.png)

3. In section **Availability and durability**: Select **`Single-AZ DB instance deployment (1 instance)`**.

![Select Single-AZ DB instance deployment (1 instance)](/images/5-Workshop/5.3-Network-and-Database/26-rds-single-az.jpg)

4. In section **Settings** and **Credentials Settings**:
   -  **Engine version**: Select **`PostgreSQL 18.3-R2`** (or the latest version of `18.x`).
   -  **DB instance identifier**: Enter `project-f-database-1`
   -  **Master username**: Enter `postgres`
   -  **Credentials management**: Select **`Self managed`**.

![Configure Engine version, DB instance identifier and Self managed credentials](/images/5-Workshop/5.3-Network-and-Database/27-rds-settings-credentials.png)

5. Enter **Master password** and **Confirm master password** (note this password to save it in the SSM Parameter Store later), keep **`Password authentication`**.

![Enter Master password and select Password authentication](/images/5-Workshop/5.3-Network-and-Database/28-rds-master-password.png)

6. In section **Instance configuration** and **Storage**:
   -  **DB instance class**: Select **`Burstable classes (includes t classes)`** → **Instance type**: Select **`db.t4g.micro`** (`2 vCPUs`, `1 GiB RAM`).
   -  **Storage type**: Select **`General Purpose SSD (gp3)`** (or `gp2`).
   -  **Allocated storage**: Enter `20` GiB.

![Select Instance type db.t4g.micro and Storage gp3 20 GiB ](/images/5-Workshop/5.3-Network-and-Database/29-rds-instance-storage.png)

7. In section **Connectivity**:
   -  **Compute resource**: Select **`Don't connect to an EC2 compute resource`**.
   -  **Virtual private cloud (VPC)**: Select **`projectf-vpc`**.
   -  **DB subnet group**: Select **`projectf-rds-subnet-group`**.

![Connectivity configuration select projectf-vpc and projectf-rds-subnet-group ](/images/5-Workshop/5.3-Network-and-Database/30-rds-connectivity-vpc.png)

8. Continue in section **Connectivity**:
   -  **Public access**: Temporarily select **`Yes`** if you need to connect from DBeaver on your personal computer to run the SQL file initialized in Step 3 *(after loading SQL, we will switch back to **`No`** in Step 4)*.
   -  **VPC security group (firewall)**: Select **`Choose existing`** → remove group `default` and select **`rds-sg`**.
   -  **Availability Zone**: Select **`ap-southeast-1a`**.

![Select Public access, attach rds-sg and select Availability Zone ap-southeast-1a ](/images/5-Workshop/5.3-Network-and-Database/31-rds-public-access-sg.jpg)

9. Expand entry **Additional configuration**:
   -  **Initial database name**: Enter `project_f_db`.
   -  **Encryption**: Keep the product **`Enable encryption`**.
   -  **Backup**: Keep the product **`Enable automated backup`**.

![Enter Initial database name as project_f_db and keep Enable encryption](/images/5-Workshop/5.3-Network-and-Database/32-rds-additional-db-name.png)

   -  **Backup retention period**: Select **`1 day`**.

![Set Backup retention period to 1 day](/images/5-Workshop/5.3-Network-and-Database/33-rds-backup-retention.png)

10. Scroll down to the bottom of the **Estimated monthly costs** test page and press the **`Create database`** button. The initialization process takes about 5–7 minutes until the **Status** column changes to **`Available`**.

![Check the estimated cost and click the Create database button](/images/5-Workshop/5.3-Network-and-Database/34-rds-create-database-btn.png)

11. When the status is **`Available`**, click on the name **`project-f-database-1`**, look at the **`Connectivity & security`** tab and copy the address **Endpoint** (for example: `project-f-database-1.xxxx.ap-southeast-1.rds.amazonaws.com`).

---

## Step 3: Open Route Table temporarily and load Schema + Seed (`./database/*`) with DBeaver

###  3.1. Temporarily open Internet Gateway on Private Subnet's Route Table

Because RDS is in a Private Subnet (`ap-southeast-1a`) with no access to the Internet, so that the DBeaver software on your personal computer can connect to load the SQL file for the first time, you temporarily open a `0.0.0.0/0` route to the Internet Gateway:

1. On the **AWS Management Console** search bar, type **`Route Table`** and select **Route table**.

![Search and open Route table on AWS Console](/images/5-Workshop/5.3-Network-and-Database/35-route-table-search.jpg)

2. Select routing table **`projectf-rtb-private1-ap-southeast-1a`** (corresponding to Availability Zone of RDS) → switch to tab **`Routes`** → press button **`Edit routes`**.

![Select projectf-rtb-private1-ap-southeast-1a, open the Routes tab and click Edit routes](/images/5-Workshop/5.3-Network-and-Database/36-route-table-select-edit.png)

3. Click **`Add route`**, enter **Destination** as `0.0.0.0/0`, **Target** select **`Internet Gateway`** → select **`projectf-igw`** then press **`Save changes`** (confirm line `0.0.0.0/0` displays the status **`Active`**).

![Add temporary route 0.0.0.0/0 pointing to Internet Gateway for Private Subnet](/images/5-Workshop/5.3-Network-and-Database/37-route-table-igw-added.png)

###  3.2. Connect DBeaver and run 2 files SQL in `./database/*`

1. Open **DBeaver** software on your personal computer → click **`New Database Connection`** icon → select **`PostgreSQL`** → click **`Next`**.
2. At the **`Main`** tab, fill in the following:
   -  **Host**: Paste the **Endpoint** address of RDS just copied in Step 2.
   - **Port**: `5432`
   - **Database**: `project_f_db`.
   - **Username**: `postgres`
   -  **Password**: Enter the Master Password you set in Step 2.
   - In the upper right corner of the configuration frame, click **`+ SSH, SSL, ...`** → select **`SSL`** to open the SSL tab.

![Fill in the PostgreSQL RDS connection information on the Main tab of DBeaver and enable the SSL tab ](/images/5-Workshop/5.3-Network-and-Database/38-dbeaver-main-config.png)

3. Switch to tab **`SSL`**:
   - In section **Advanced → SSL mode**: Select **`require`**.
   - Press the **`Test Connection ...`** button in the lower left corner.

![Select SSL mode as require and click Test Connection on DBeaver ](/images/5-Workshop/5.3-Network-and-Database/39-dbeaver-ssl-require.png)

4. When the dialog box displays **`Connected` (`PostgreSQL 18.3`)**, click **`OK`** → click **`OK / Finish`** to save the connection.

![Connect DBeaver to Amazon RDS PostgreSQL 18.3 successfully](/images/5-Workshop/5.3-Network-and-Database/40-dbeaver-connected.png)

5. Right-click on the connection RDS just created in DBeaver → select **`SQL Editor` → `New SQL script`**.

![Open the New SQL script window on DBeaver](/images/5-Workshop/5.3-Network-and-Database/41-dbeaver-new-sql-script.jpg)

6. **Run the Schema initialization file (`database/init_database.sql`)**:
   - Open the **`database/init_database.sql`** file on your Fork GitHub page and press the **Copy raw file** button.

![Open file database/init_database.sql on GitHub ](/images/5-Workshop/5.3-Network-and-Database/42-github-init-database-sql.png)

   - Paste the entire content into the SQL Editor window on DBeaver.

![Paste the contents of init_database.sql into the DBeaver SQL Editor](/images/5-Workshop/5.3-Network-and-Database/43-dbeaver-paste-init-sql.jpg)

   - Click button **Execute (`▶`)** (or `Alt + X`) to execute the entire table initialization script, enum, view and `projectf_private.*` functions.

![Execution of script init_database.sql successfully on DBeaver ](/images/5-Workshop/5.3-Network-and-Database/44-dbeaver-execute-init-sql.jpg)

   - Right-click on database **`project_f_db`** in the left column → select **`Refresh` (`F5`)** to check that the **`projectf_private`** schema and all tables in **`public`** appear.

![Refresh database project_f_db on DBeaver ](/images/5-Workshop/5.3-Network-and-Database/45-dbeaver-refresh-db.png)

![Confirm the projectf_private schema and public tables have been created](/images/5-Workshop/5.3-Network-and-Database/46-dbeaver-schemas-tables-created.png)

7. **Run the sample data file (`database/seed.sql`)**:
   - Open file **`database/seed.sql`** on GitHub and press the **Copy raw file** button.

![Copy file database/seed.sql on GitHub ](/images/5-Workshop/5.3-Network-and-Database/47-github-seed-sql.jpg)

   - Paste into the SQL Editor window on DBeaver and click **Execute (`▶`)** to load sample data for the subsystems.

![Execution of script seed.sql successfully on DBeaver ](/images/5-Workshop/5.3-Network-and-Database/48-dbeaver-execute-seed-sql.jpg)

   - Test the `SELECT * FROM club_members;` statement to confirm that the sample data is fully loaded into Amazon RDS.

![Check the sample data in table club_members on DBeaver ](/images/5-Workshop/5.3-Network-and-Database/49-dbeaver-verify-club-members.jpg)

8. **Change the Email for the Admin account (`PRESIDENT`) to your real email**:
   - In `seed.sql`, there is a separate administrative account **`AD000001`** (`System Admin`, `PRESIDENT` rights, default email `admin@projectf.local`).
   - Immediately run the following command on DBeaver to change the Admin account's email to **your personal email** *(later when you create a user with this email on Amazon Cognito in section `5.4.2` with password `Admin32527151`, the system will automatically link `auth_user_id` at the first login)*:
     ```sql
     UPDATE club_members
     SET email = 'email-cua-ban@gmail.com'
     WHERE student_id = 'AD000001';
     ```

![Update email for Admin account AD000001 on DBeaver ](/images/5-Workshop/5.3-Network-and-Database/50-dbeaver-update-admin-email.png)

---

## Step 4: Lock private access rights for RDS after loading SQL

Immediately after loading the 2 files SQL on DBeaver, close all temporary open routes to 100% isolate the database from the Internet:

###  4.1. Delete the temporary Internet Gateway route on the Route Table

1. On the **AWS Console** search bar, type **`Route Table`** and open the **Route table** entry.

![Search Route table on AWS Console](/images/5-Workshop/5.3-Network-and-Database/51-lock-rtb-search.jpg)

2. Select **`projectf-rtb-private1-ap-southeast-1a`** → **`Routes`** tab → click **`Edit routes`**.

![Select projectf-rtb-private1-ap-southeast-1a and click Edit routes](/images/5-Workshop/5.3-Network-and-Database/52-lock-rtb-select-edit.jpg)

3. At line `0.0.0.0/0` pointing to Internet Gateway, click **`Remove`** → click **`Save changes`**.

![Delete route 0.0.0.0/0 to Internet Gateway and click Save changes](/images/5-Workshop/5.3-Network-and-Database/53-lock-rtb-remove-igw.png)

![Route table update successful — Private Subnet no longer has a route to the Internet](/images/5-Workshop/5.3-Network-and-Database/54-lock-rtb-updated.png)

###  4.2. Delete the rule to temporarily open `Anywhere-IPv4` on `rds-sg`

1. Search for **`Security Group`** on the AWS Console search bar → open **`Security groups`** and filter `rds` to select **`rds-sg`**.

![Search for Security groups on AWS Console](/images/5-Workshop/5.3-Network-and-Database/55-lock-sg-search.jpg)

![Select Security Group rds-sg in the list](/images/5-Workshop/5.3-Network-and-Database/56-lock-sg-list.png)

2. At the **`Inbound rules`** tab, click **`Edit inbound rules`**.

![Click Edit inbound rules on rds-sg](/images/5-Workshop/5.3-Network-and-Database/57-lock-sg-edit-inbound.png)

3. Press **`Delete`** in line `0.0.0.0/0` (only keep **only 1 line** allowing port `5432` from **`projectf-ecs-sg`**) → press **`Save rules`**.

![Delete rule 0.0.0.0/0 and click Save rules](/images/5-Workshop/5.3-Network-and-Database/58-lock-sg-delete-anywhere.png)

![Successfully locked rds-sg — only 1 Inbound rule left from projectf-ecs-sg ](/images/5-Workshop/5.3-Network-and-Database/59-lock-sg-saved.png)

###  4.3. Turn off `Public access` on Amazon RDS (`Not publicly accessible`)

1. Find **`RDS`** in the AWS Console search bar → open **`Aurora and RDS` → `Databases`**.

![Search for Aurora and RDS on the AWS Console](/images/5-Workshop/5.3-Network-and-Database/60-lock-rds-search.jpg)

2. Select **`project-f-database-1`** → press the **`Modify`** button in the upper right corner.

![Select project-f-database-1 and press the Modify button](/images/5-Workshop/5.3-Network-and-Database/61-lock-rds-modify-btn.png)

3. Scroll down to section **Connectivity → Additional configuration → Public access**, switch to **`Not publicly accessible`** → scroll down to the bottom of the page and click **`Continue`**.

![Switch Public access to Not publicly accessible](/images/5-Workshop/5.3-Network-and-Database/62-lock-rds-not-public.png)

4. At screen **Summary of modifications**, select **`Apply immediately`** → press **`Modify DB instance`**.

![Select Apply immediately and click Modify DB instance](/images/5-Workshop/5.3-Network-and-Database/63-lock-rds-apply-immediately.png)

5. When the screen displays the green message **`Successfully modified project-f-database-1`**, the database has been completely isolated in the Private Subnet.

![Update project-f-database-1 to Not publicly accessible successfully](/images/5-Workshop/5.3-Network-and-Database/64-lock-rds-modified.png)
