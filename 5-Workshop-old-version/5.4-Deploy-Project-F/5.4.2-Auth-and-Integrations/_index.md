---
title: "Cognito, SES, and Bedrock"
weight: 2
chapter: false
pre: "<b>5.4.2. </b>"
---

Before launching the Backend container on ECS Fargate in section `5.4.3`, we need to fully prepare the auxiliary services that the Backend will call: **Amazon Cognito** (login & account management), **Amazon SES** (send password email), **Amazon Bedrock** (summarize reports AI), **SSM Parameter Store** (save Database password & API key) and **2 IAM Roles** for ECS Task.

---

## Step 1: Create Amazon Cognito User Pool and App Client

 **Project F** uses the Backend authentication model (`AdminInitiateAuth` and `AdminCreateUser`), so we will configure the User Pool to allow login by Email and enable the password authentication flow for the App Client:

1. On the **AWS Management Console** (Region **`Asia Pacific (Singapore) ap-southeast-1`**) search bar, type **`Cognito`** and open the **Amazon Cognito** service.
2. At page **User pools**, click the orange button **`Create user pool`**:
   -  **Application type**: Select **`Single-page application (SPA)`** (or **`Traditional web application`** without client secret).
   -  **Name your application**: Enter `project-f-web-client`.
   - **Options for sign-in identifiers**: Select **`Email`**.
   -  **Required attributes for sign-up**: Select **`email`**.
   - Click the **`Create user directory`** button (or go through the wizard steps with setting **No MFA**, **Self-registration: Disabled / Only allow administrators to create users**, and naming the User Pool `project-f-user-pool`).
3. After the User Pool is created:
   - At page **Overview** of the User Pool, copy **`User pool ID`** (for example: `ap-southeast-1_xxxxxxxxx`).
   - In the left menu, select **`App clients`** → click **`project-f-web-client`**:
     - Copy **`Client ID`** (for example: `4ro67foj128drth6bnl3tjb8o3`).
     - Check item **Client secret**: Make sure App Client **does not enable Client Secret** (if the quick creation interface automatically generates Client Secret, click **`Create app client`** to create a Public client without checking *Generate a client secret*).
     - At tab **App client information**, click **`Edit`**: In section **Authentication flows**, select all 3 lines:
       - **`ALLOW_USER_PASSWORD_AUTH`** (`Choice-based sign-in` / password auth)
       - **`ALLOW_ADMIN_USER_PASSWORD_AUTH`** (`Sign in with server-side administrative credentials`)
       - **`ALLOW_REFRESH_TOKEN_AUTH`**
     - Press **`Save changes`**.

![Configure Cognito User Pool and enable Authentication flows on App Client](/images/5-Workshop/5.4-Deploy-Project-F/04-cognito-user-pool-and-client.png)
*(Figure 5.4.4: Copy `User pool ID`, `Client ID` and enable `ALLOW_USER_PASSWORD_AUTH`, `ALLOW_ADMIN_USER_PASSWORD_AUTH`, `ALLOW_REFRESH_TOKEN_AUTH` for App Client)*

---

## Step 2: Verify the Email address that sends notifications on Amazon SES

When Chairman CLB presses the **"Grant account & send email"** button on the Web interface, the Backend will use **AWS SDK for Java (`SesV2Client`)** to send a temporary password to the member's mailbox. Since the default AWS account is in **SES Sandbox** mode, please verify the sending email address and the test receiving email address:

1. On the search bar **AWS Console** (Region **`ap-southeast-1`**), type **`SES`** and open **Amazon Simple Email Service**.
2. In the left menu, select **`Verified identities`** (under the *Configuration* group) → press the **`Create identity`** button.
3. In section **Identity details**:
   - Select **`Email address`**.
   - **Email address**: Enter your first email address (used as the outgoing email `AWS_SES_FROM_EMAIL`, e.g. `your-sender-email@gmail.com`).
   - Press **`Create identity`**.
4. Open the Gmail mailbox you just imported, click on the confirmation link from Amazon Web Services so that the status on the Console turns green **`Verified`**.
5. *(If your SES account is in Sandbox mode)*: Click **`Create identity`** again to verify the second email address (used as the email of the member receiving the password during the demo).

![Verify sending and receiving email addresses on Amazon SES Verified identities](/images/5-Workshop/5.4-Deploy-Project-F/05-ses-verify-email-identity.png)
*(Figure 5.4.5: Verify email address on `Amazon SES → Verified identities` until showing status `Verified`)*

---

## Step 3: Check out model AI on Amazon Bedrock (Region Sydney `ap-southeast-2`)

 **Project F** calls the Claude model on **Amazon Bedrock** in Region **Sydney (`ap-southeast-2`)** through the Cross-Region Inference Profile (`apac.anthropic.claude-3-haiku-20240307-v1:0`) and automatically fallsback to **Gemini API** or **Heuristic Engine** if the account has not opened Bedrock rights:

1. In the upper right corner of AWS Console, switch Region to **`Asia Pacific (Sydney) ap-southeast-2`**.
2. Type **`Bedrock`** in the search bar and open **Amazon Bedrock**.
3. In the left menu, open item **`Cross-region inference` → `Inference profiles`** to check the Inference Profile code ID:
   - **Fast layer (`FAST`)**: `apac.anthropic.claude-3-haiku-20240307-v1:0`
   - **Deep layer (`DEEP`)**: `apac.anthropic.claude-3-5-sonnet-20241022-v2:0`
4. After checking, you **switch the Region in the upper right corner back to `Asia Pacific (Singapore) ap-southeast-1`** to do the next steps.

![Check out Claude's APAC Inference Profile on Amazon Bedrock in Region Sydney](/images/5-Workshop/5.4-Deploy-Project-F/06-bedrock-sydney-inference-profile.png)
*(Figure 5.4.6: Check Inference Profile `apac.anthropic.claude-3-haiku-20240307-v1:0` at Region Sydney `ap-southeast-2`)*

---

## Step 4: Save confidential information to AWS Systems Manager (SSM) Parameter Store

To never have to write the Database password into the ECS configuration file, we will store the password in encrypted form `SecureString` on **SSM Parameter Store** (Standard tier is completely free):

1. Make sure you are in Region **`Asia Pacific (Singapore) ap-southeast-1`**. Type **`Parameter Store`** in the AWS Console search bar and open the **Systems Manager → Parameter Store** service.
2. Press the orange button **`Create parameter`**:
   -  **Name**: Enter `/project-f/prod/DB_PASSWORD`
   -  **Tier**: Select **`Standard`** (Free).
   -  **Type**: Select **`SecureString`**.
   -  **KMS key source**: Keep default **`My current account`** (`alias/aws/ssm`).
   -  **Value**: Enter the exact Master Password of RDS PostgreSQL that you set in section `5.3.2`.
   - Press **`Create parameter`**.
3. *(Optional)* If you have a Gemini API spare key for AI, press **`Create parameter`** again:
   - **Name**: `/project-f/prod/GEMINI_API_KEY`
   - **Type**: **`SecureString`**
   -  **Value**: Enter your Gemini API Key (or enter the string `placeholder-key` if only using Bedrock/Heuristic) → press **`Create parameter`**.

![Create parameter SecureString on SSM Parameter Store](/images/5-Workshop/5.4-Deploy-Project-F/07-ssm-create-securestring-parameters.png)
*(Figure 5.4.7: Create parameters `/project-f/prod/DB_PASSWORD` and `/project-f/prod/GEMINI_API_KEY` with type `SecureString` on SSM Parameter Store)*

---

## Step 5: Create 2 IAM Roles for ECS Fargate (`Execution Role` and `Task Role`)

Containers running on ECS Fargate need 2 IAM Roles with clearly separated tasks:
-  **`ecsTaskExecutionRole`**: For the **ECS agent infrastructure** to pull images from ECR, log to CloudWatch and decode `SecureString` parameters from SSM Parameter Store at container startup.
-  **`project-f-ecs-task-role`**: For **code Spring Boot** inside the container to call S3 (sign Pre-signed URL), Cognito (create user/login), SES (send email) and Bedrock (call AI).

###  5.1. Create or update `ecsTaskExecutionRole`

1. Open service **`IAM`** → select **`Roles`** in the left menu → press **`Create role`**:
   -  **Trusted entity type**: Select **`AWS service`**.
   -  **Service or use case**: Select **`Elastic Container Service`** → check **`Elastic Container Service Task`** → press **`Next`**.
2. At step **Add permissions**:
   - Find and select **`AmazonECSTaskExecutionRolePolicy`** → press **`Next`**.
3. Set **Role name** to `ecsTaskExecutionRole` → press **`Create role`**. *(If your account already has a role named `ecsTaskExecutionRole`, you just need to click on that role to do step 4 below)*.
4. Open role **`ecsTaskExecutionRole`**, in tab **`Permissions`**, click **`Add permissions` → `Create inline policy`**:
   - Switch to tab **`JSON`** and paste the policy section that allows reading parameters SSM `/project-f/prod/*` below (remember to replace `<ACCOUNT_ID>` with your 12-digit Account ID):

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
   - Click **`Next`** → name **Policy name** as `ProjectF-SSM-ReadSecrets` → press **`Create policy`**.

###  5.2. Create `project-f-ecs-task-role` for Spring Boot application

1. Go back to **IAM → Roles** → press **`Create role`**:
   -  **Trusted entity type**: Select **`AWS service`**.
   -  **Service or use case**: Select **`Elastic Container Service`** → select **`Elastic Container Service Task`** → press **`Next`**.
2. At step **Add permissions**, click **`Next`** to bypass managed policy, set **Role name** to `project-f-ecs-task-role` and click **`Create role`**.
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
4. Press **`Next`** → set **Policy name** to `ProjectF-Backend-Runtime-Policy` → press **`Create policy`**.

![Create project-f-ecs-task-role to grant S3, Cognito, SES and Bedrock permissions to the Backend](/images/5-Workshop/5.4-Deploy-Project-F/08-iam-ecs-task-role-policy.png)
*(Figure 5.4.8: Attach inline policy `ProjectF-Backend-Runtime-Policy` to `project-f-ecs-task-role`)*
