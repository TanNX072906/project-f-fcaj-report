---
title: "Cognito, SES, Bedrock, SSM, and IAM Roles"
weight: 2
chapter: false
pre: "<b>5.4.2. </b>"
---

Before launching the Backend container on ECS Fargate in section `5.4.3`, we need to fully prepare the auxiliary services that the Backend will call: **Amazon Cognito** (login & account management), **Amazon SES** (send password email), **Amazon Bedrock** (summarize reports AI), **SSM Parameter Store** (save Database password & API key) and **2 IAM Roles** for ECS Task.

---

## Step 1: Create Amazon Cognito User Pool and App Client

**Project F** uses a Backend-driven authentication model (`AdminInitiateAuth` and `AdminCreateUser`), so we will configure a User Pool that allows Email sign-in and enables password authentication flows for the App Client:

1. In the **AWS Management Console** search bar (Region **`Asia Pacific (Singapore) ap-southeast-1`**), type **`Cognito`** and open **Amazon Cognito**.
![Search Cognito](../../../images/5-Workshop/5.4-deploy/4.2.1.1-search.png)
2. At page **User pools**, click the orange button **`Create user pool`**:
- **Application type**: Select **`Single-page application (SPA)`** (or **`Traditional web application`** without a client secret).
   -  **Name your application**: Enter `project-f-web-client`.
   - **Options for sign-in identifiers**: Select **`Email`**.
   -  **Required attributes for sign-up**: Select **`email`**.
  - Click **`Create user directory`** (or step through the wizard with **No MFA**, **Self-registration: Disabled / Only allow administrators to create users**, and name the User Pool `project-f-user-pool`).
  ![Create cognito](../../../images/5-Workshop/5.4-deploy/4.2.1.2-create.png)
  ![Create cognito](../../../images/5-Workshop/5.4-deploy/4.2.2.1-cognito.png)
  ![Create cognito](../../../images/5-Workshop/5.4-deploy/4.2.2.2-cognito.png)
   ![Create cognito](../../../images/5-Workshop/5.4-deploy/4.2.2.3-cognito.png)
3. After the User Pool is created:
- On the User Pool **Overview** page, copy the **`User pool ID`** (for example: `ap-southeast-1_xxxxxxxxx`).
  - In the left navigation menu, select **`App clients`** → click **`project-f-web-client`**:
     - Copy **`Client ID`** (for example: `4ro67foj128drth6bnl3tjb8o3`).
     - Check item **Client secret**: Make sure App Client **does not enable Client Secret** (if the quick creation interface automatically generates Client Secret, click **`Create app client`** to create a Public client without checking *Generate a client secret*).
     - At tab **App client information**, click **`Edit`**: In section **Authentication flows**, select all 3 lines:
      - **`ALLOW_USER_PASSWORD_AUTH`** (`Choice-based sign-in` / password auth)
      - **`ALLOW_ADMIN_USER_PASSWORD_AUTH`** (`Sign in with server-side administrative credentials`)
       - **`ALLOW_REFRESH_TOKEN_AUTH`**
     - Press **`Save changes`**.

![Create User Pool](../../../images/5-Workshop/5.4-deploy/4.2.3.1-cognito.png)
![Create User Pool](../../../images/5-Workshop/5.4-deploy/4.2.3.2-cognito.png)
![Create User Pool](../../../images/5-Workshop/5.4-deploy/4.2.3.3-cognito.png)
![Create User Pool](../../../images/5-Workshop/5.4-deploy/4.2.3.4-cognito.png)

4. **Create first Admin account on Cognito (matches `AD000001` in `seed.sql`)**:
   - In the left menu of User Pool, select **`Users`** → press the **`Create user`** button.
   -  **Invitation message**: Select **`Don't send an invitation`**.
   - **Email address**: Enter the **exact email address** you just updated for account `AD000001` in section `5.3.2`, and select **`Mark email address as verified`**.
   -  **Temporary password**: Select **`Set a password`** and fill in **`Admin@12345`** → press **`Create user`**.
   *(When logging in for the first time on the Web interface with this email and password `Admin@12345`, the system will automatically associate `auth_user_id` with the role `PRESIDENT` in `club_members`).*

![Cognito Users page and Create user action](../../../images/5-Workshop/5.4-deploy/4.2.3.5-cognito-users.png)
![Create user form with email redacted and password masked](../../../images/5-Workshop/5.4-deploy/4.2.3.6-cognito-create-user.png)
![Created Cognito user with Enabled and Force change password statuses](../../../images/5-Workshop/5.4-deploy/4.2.3.7-cognito-user-created.png)
*(Figure 5.4.4b: Create the first Admin account on `Amazon Cognito → Users → Create user` with `Email verified: Yes` and status `Enabled`)*

---

## Step 2: Verify the Email address that sends notifications on Amazon SES

When Chairman CLB presses the **"Grant account & send email"** button on the Web interface, the Backend will use **AWS SDK for Java (`SesV2Client`)** to send a temporary password to the member's mailbox. Since the default AWS account is in **SES Sandbox** mode, please verify the sending email address and the test receiving email address:

1. In the **AWS Console** search bar (Region **`ap-southeast-1`**), type **`SES`** and open **Amazon Simple Email Service**.
2. In the left navigation menu, select **`Identities`** (under *Configuration*) → click **`Create identity`**.
3. In section **Identity details**:
   - Select **`Email address`**.
  - **Email address**: Enter your first email address (used as the sender email `AWS_SES_FROM_EMAIL`, for example: `your-sender-email@gmail.com`).
   - Press **`Create identity`**.
4. Open the Gmail mailbox you just imported, click on the confirmation link from Amazon Web Services so that the status on the Console turns green **`Verified`**.
5. *(If your SES account is in Sandbox mode)*: Click **`Create identity`** again to verify the second email address (used as the email of the member receiving the password during the demo).

![Verify sender and recipient Email addresses on Amazon SES Verified identities](../../../images/5-Workshop/5.4-deploy/4.2.4.1-ses.png)
![Verify sender and recipient Email addresses on Amazon SES Verified identities](../../../images/5-Workshop/5.4-deploy/4.2.4.2-ses.png)
![Verify sender and recipient Email addresses on Amazon SES Verified identities](../../../images/5-Workshop/5.4-deploy/4.2.4.3-ses.png)
![Verify sender and recipient Email addresses on Amazon SES Verified identities](../../../images/5-Workshop/5.4-deploy/4.2.4.4-ses.png)
![Verify sender and recipient Email addresses on Amazon SES Verified identities](../../../images/5-Workshop/5.4-deploy/4.2.4.5-ses.png)
*(Figure 5.4.5: Verifying email addresses under `Amazon SES → Verified identities` until the `Verified` status is displayed)*

> **Note about Production Access:** To send email to all addresses without being limited by Sandbox mode, you need to verify the sending domain and fill in the real **Website URL** when sending the request for AWS. This step will be performed in **section `5.4.4` (Step 5)** right after you have finished configuring CloudFront and have an accessible host link.

---

## Step 3: Check out model AI on Amazon Bedrock (Region Sydney `ap-southeast-2`)

**Project F** invokes Claude models on **Amazon Bedrock** in the **Sydney (`ap-southeast-2`)** Region via Cross-Region Inference Profiles (`apac.anthropic.claude-3-haiku-20240307-v1:0`) and automatically falls back to the **Gemini API** or **Heuristic Engine** if Bedrock access is not enabled on the account:

1. In the upper right corner of AWS Console, switch Region to **`Asia Pacific (Sydney) ap-southeast-2`**.
2. Type **`Bedrock`** in the search bar and open **Amazon Bedrock**.
3. In the left navigation menu, go to **`Cross-region inference` → `Inference profiles`** to verify the Inference Profile IDs:
  - **Fast tier (`FAST`)**: `apac.anthropic.claude-3-haiku-20240307-v1:0`
  - **Deep tier (`DEEP`)**: `apac.anthropic.claude-3-5-sonnet-20241022-v2:0`
4. After checking, you **switch the Region in the upper right corner back to `Asia Pacific (Singapore) ap-southeast-1`** to do the next steps.

![Check Claude APAC Inference Profile on Amazon Bedrock in Sydney Region](../../../images/5-Workshop/5.4-deploy/4.2.5.1-bedrock.png)
![Check Claude APAC Inference Profile on Amazon Bedrock in Sydney Region](../../../images/5-Workshop/5.4-deploy/4.2.5.2-bedrock.png)
![Check Claude APAC Inference Profile on Amazon Bedrock in Sydney Region](../../../images/5-Workshop/5.4-deploy/4.2.5.3-bedrock.png)
*(Figure 5.4.6: Checking Inference Profile `apac.anthropic.claude-3-haiku-20240307-v1:0` in the Sydney `ap-southeast-2` Region)*

---

## Step 4: Save confidential information to AWS Systems Manager (SSM) Parameter Store

To never have to write the Database password into the ECS configuration file, we will store the password in encrypted form `SecureString` on **SSM Parameter Store** (Standard tier is completely free):

1. Ensure you are in the **`Asia Pacific (Singapore) ap-southeast-1`** Region. Type **`Parameter Store`** in the AWS Console search bar and open **Systems Manager → Parameter Store**.
2. Press the orange button **`Create parameter`**:
   -  **Name**: Enter `/project-f/prod/DB_PASSWORD`
   -  **Tier**: Select **`Standard`** (Free).
   -  **Type**: Select **`SecureString`**.
  - **KMS key source**: Keep the default **`My current account`** (`alias/aws/ssm`).
   -  **Value**: Enter the exact Master Password of RDS PostgreSQL that you set in section `5.3.2`.
   - Press **`Create parameter`**.
3. *(Optional)* If you have a Gemini API spare key for AI, press **`Create parameter`** again:
   - **Name**: `/project-f/prod/GEMINI_API_KEY`
   - **Type**: **`SecureString`**
  - **Value**: Enter your Gemini API Key (or enter `placeholder-key` if you only use Bedrock/Heuristic) → click **`Create parameter`**.

![Create SecureString parameter on SSM Parameter Store](../../../images/5-Workshop/5.4-deploy/4.2.6.1-param.png)
![Create SecureString parameter on SSM Parameter Store](../../../images/5-Workshop/5.4-deploy/4.2.6.2-param.png)
![Create SecureString parameter on SSM Parameter Store](../../../images/5-Workshop/5.4-deploy/4.2.6.3-param.png)
![Create SecureString parameter on SSM Parameter Store](../../../images/5-Workshop/5.4-deploy/4.2.6.4-param.png)
*(Figure 5.4.7: Creating `/project-f/prod/DB_PASSWORD` and `/project-f/prod/GEMINI_API_KEY` as `SecureString` parameters in SSM Parameter Store)*

---

## Step 5: Create 2 IAM Roles for ECS Fargate (`Execution Role` and `Task Role`)

Containers running on ECS Fargate need 2 IAM Roles with clearly separated tasks:
- **`ecsTaskExecutionRole`**: Used by the **ECS agent infrastructure** to pull container images from ECR, push logs to CloudWatch, and decrypt `SecureString` parameters from SSM Parameter Store at container startup.
-  **`project-f-ecs-task-role`**: For **code Spring Boot** inside the container to call S3 (sign Pre-signed URL), Cognito (create user/login), SES (send email) and Bedrock (call AI).

###  5.1. Create or update `ecsTaskExecutionRole`

1. Open the **`IAM`** service → select **`Roles`** in the left navigation menu → click **`Create role`**:
   -  **Trusted entity type**: Select **`AWS service`**.
   -  **Service or use case**: Select **`Elastic Container Service`** → check **`Elastic Container Service Task`** → press **`Next`**.
2. At step **Add permissions**:
  - Search for and check **`AmazonECSTaskExecutionRolePolicy`** → click **`Next`**.
3. Set **Role name** to `ecsTaskExecutionRole` → click **`Create role`**. *(If your account already has a role named `ecsTaskExecutionRole`, simply click into that existing role and proceed to step 4 below)*.
4. Open the **`ecsTaskExecutionRole`** role, go to the **`Permissions`** tab, and click **`Add permissions` → `Create inline policy`**:
  - Switch to the **`JSON`** tab and paste the policy below to grant read access to `/project-f/prod/*` SSM parameters (replace `<ACCOUNT_ID>` with your 12-digit AWS Account ID):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadProjectFSsmParameters",
      "Effect": "Allow",
      "Action": [
        "ssm:GetParameters",
        "ssm:GetParameter",
        "kms:Decrypt"
      ],
      "Resource": [
        "arn:aws:ssm:ap-southeast-1:<ACCOUNT_ID>:parameter/project-f/prod/*",
        "arn:aws:kms:ap-southeast-1:<ACCOUNT_ID>:key/*"
      ]
    }
  ]
}
```
- Click **`Next`** → set **Policy name** to `ProjectF-SSM-ReadSecrets` → click **`Create policy`**.

###  5.2. Create `project-f-ecs-task-role` for Spring Boot application

1. Go back to **IAM → Roles** → press **`Create role`**:
   -  **Trusted entity type**: Select **`AWS service`**.
   -  **Service or use case**: Select **`Elastic Container Service`** → select **`Elastic Container Service Task`** → press **`Next`**.
2. On the **Add permissions** step, click **`Next`** to skip attaching managed policies, set **Role name** to `project-f-ecs-task-role`, and click **`Create role`**.
3. Open the newly created role **`project-f-ecs-task-role`** → click **`Add permissions` → `Create inline policy`** → switch to tab **`JSON`** and paste the policy below (replace `<ACCOUNT_ID>` and bucket name `<TEN_BUCKET_S3_MEDIA_CUA_BAN>` to match section `5.4.1`):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowS3PresignedAndObjectAccess",
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject",
        "s3:DeleteObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::<TEN_BUCKET_S3_MEDIA_CUA_BAN>",
        "arn:aws:s3:::<TEN_BUCKET_S3_MEDIA_CUA_BAN>/*"
      ]
    },
    {
      "Sid": "AllowCognitoAuthAndProvisioning",
      "Effect": "Allow",
      "Action": [
        "cognito-idp:AdminInitiateAuth",
        "cognito-idp:InitiateAuth",
        "cognito-idp:AdminCreateUser",
        "cognito-idp:AdminGetUser",
        "cognito-idp:AdminSetUserPassword",
        "cognito-idp:AdminUpdateUserAttributes",
        "cognito-idp:ListUsers",
        "cognito-idp:ForgotPassword",
        "cognito-idp:ConfirmForgotPassword"
      ],
      "Resource": "arn:aws:cognito-idp:ap-southeast-1:<ACCOUNT_ID>:userpool/*"
    },
    {
      "Sid": "AllowSesSendEmail",
      "Effect": "Allow",
      "Action": [
        "ses:SendEmail",
        "ses:SendRawEmail"
      ],
      "Resource": "*"
    },
    {
      "Sid": "AllowBedrockCrossRegionInference",
      "Effect": "Allow",
      "Action": [
        "bedrock:InvokeModel",
        "bedrock:InvokeModelWithResponseStream"
      ],
      "Resource": [
        "arn:aws:bedrock:*::foundation-model/*",
        "arn:aws:bedrock:*:<ACCOUNT_ID>:inference-profile/*"
      ]
    }
  ]
}
```
4. Click **`Next`** → set **Policy name** to `ProjectF-Backend-Runtime-Policy` → click **`Create policy`**.

![Create project-f-ecs-task-role granting S3, Cognito, SES, and Bedrock permissions to the Backend](../../../images/5-Workshop/5.4-deploy/4.2.7.1-iam.png)
![Create project-f-ecs-task-role granting S3, Cognito, SES, and Bedrock permissions to the Backend](../../../images/5-Workshop/5.4-deploy/4.2.7.2-iam.png)
![Create project-f-ecs-task-role granting S3, Cognito, SES, and Bedrock permissions to the Backend](../../../images/5-Workshop/5.4-deploy/4.2.7.3-iam.png)
![Create project-f-ecs-task-role granting S3, Cognito, SES, and Bedrock permissions to the Backend](../../../images/5-Workshop/5.4-deploy/4.2.7.4-iam.png)
![Create project-f-ecs-task-role granting S3, Cognito, SES, and Bedrock permissions to the Backend](../../../images/5-Workshop/5.4-deploy/4.2.7.5-iam.png)
![Create project-f-ecs-task-role granting S3, Cognito, SES, and Bedrock permissions to the Backend](../../../images/5-Workshop/5.4-deploy/4.2.7.6-iam.png)
![Create project-f-ecs-task-role granting S3, Cognito, SES, and Bedrock permissions to the Backend](../../../images/5-Workshop/5.4-deploy/4.2.7.7-iam.png)
![Create project-f-ecs-task-role granting S3, Cognito, SES, and Bedrock permissions to the Backend](../../../images/5-Workshop/5.4-deploy/4.2.7.8-iam.png)
*(Figure 5.4.8: Attaching the `ProjectF-Backend-Runtime-Policy` inline policy to `project-f-ecs-task-role`)*
