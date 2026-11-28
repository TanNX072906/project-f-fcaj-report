---
title: "RDS PostgreSQL and schema initialization"
weight: 2
chapter: false
pre: "<b>5.3.2. </b>"
---

## Step 1. Create the DB subnet group
Open **RDS → Subnet groups → Create DB subnet group**. Select `projectf-vpc` and both private subnets in different Availability Zones.

## Step 2. Create the PostgreSQL instance
Choose **Standard create**, PostgreSQL 18, the sandbox or development template available to your account, and a single instance such as `db.t4g.micro`. Use General Purpose SSD, set the instance identifier to `project-f-database-1`, and enter the master username and password. Select the lab VPC, DB subnet group, and `rds-sg`. Use port 5432 and create `project_f_db` as the initial database. Record the endpoint after the instance becomes available.

## Step 3. Load the SQL files
Connect using DBeaver or pgAdmin with the RDS endpoint, port 5432, database `project_f_db`, and the configured credentials. Use a connection from within the VPC, such as a bastion or tunnel, for a private DB. In the SQL editor, execute `database/init_database.sql` on the empty database, then execute `database/seed.sql` if the lab needs demo data. Refresh the schema explorer and verify that the tables and sample rows appear.

## Step 4. Remove temporary database access
In `rds-sg`, remove any temporary inbound rule for the administrator's IP. Keep TCP 5432 from `projectf-ecs-sg`. If public access was temporarily enabled under the lab procedure, modify the instance and set **Public access** to **No**.

<!-- Screenshot: Create rds subnet group (/images/5-Workshop/5.3-Network-and-Database/06-create-rds-subnet-group.png) -->

<!-- Screenshot: Create rds postgres instance (/images/5-Workshop/5.3-Network-and-Database/07-create-rds-postgres-instance.png) -->

<!-- Screenshot: Dbeaver run init and seed sql (/images/5-Workshop/5.3-Network-and-Database/08-dbeaver-run-init-and-seed-sql.png) -->
