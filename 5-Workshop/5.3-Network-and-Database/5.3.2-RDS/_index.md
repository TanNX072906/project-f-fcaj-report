---
title: "RDS PostgreSQL and schema"
weight: 2
chapter: false
pre: "<b>5.3.2. </b>"
---

1. In **RDS → Subnet groups**, create a DB subnet group from both private subnets. Create encrypted Single-AZ PostgreSQL 18 as documented, set **Public access** to **No**, and attach the RDS security group. Set the database name to `project_f_db`.
2. Use an administration session with private network access to RDS. Remove any temporary 5432 rule granted to the administration tool's security group after setup. Take a snapshot before upgrading an existing database.
3. Prepare the Cognito-compatible business schema and migrations for the chosen commit. Supabase Auth and permission migrations reference `auth.users` or Supabase-specific roles. For a fresh RDS database, prepare and validate a compatible baseline on a disposable database first. The repository's Cognito script assumes `club_members` and `auth_user_id` already exist. The repository does not provide a verified single-command clean RDS bootstrap for the full chain.
4. After the baseline is present, apply the Cognito script using `psql -v ON_ERROR_STOP=1 --single-transaction -f docs/aws/rds-cognito-auth-migration.sql` while targeting the correct database. Confirm the JDBC role has the required business grants and execute access to the three linking functions. Review execute grants on the `SECURITY DEFINER` functions before exposing the service.
5. Check `club_members.auth_user_id`, `event_feedback_ai_reports`, the event-role enum, and the `projectf_private` functions. Configure TLS for JDBC and verify connectivity from the ECS network.

[RDS Cognito migration](https://github.com/kazetani-SE/Project-F/blob/main/docs/aws/rds-cognito-auth-migration.sql)
