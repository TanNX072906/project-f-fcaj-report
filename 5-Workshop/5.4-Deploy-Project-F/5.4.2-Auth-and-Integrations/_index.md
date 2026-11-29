---
title: "Cognito, SES, Bedrock, SSM, and IAM Roles"
weight: 2
chapter: false
pre: "<b>5.4.2. </b>"
---

Before launching the Backend container on ECS Fargate in Section `5.4.3`, we need to prepare all supporting services that the Backend will call: **Amazon Cognito** (authentication & account management), **Amazon SES** (password notification emails), **Amazon Bedrock** (AI report generation), **SSM Parameter Store** (storing Database passwords & API keys), and **two IAM Roles** for the ECS Task.

---

## Step 1: Create an Amazon Cognito User Pool and App Client

**Project F** uses a Backend-driven authentication model (`AdminInitiateAuth` and `AdminCreateUser`), so we will configure a User Pool that allows Email sign-in and enables password authentication flows for the App Client:

1. In the **AWS Management Console** search bar (Region **`Asia Pacific (Singapore) ap-southeast-1`**), type **`Cognito`** and open **Amazon Cognito**.
![Search Cognito](../../../images/5-Workshop/5.4-deploy/4.2.1.1-search.png)
2. On the **User pools** page, click the orange **`Create user pool`** button:
- **Application type**: Select **`Single-page application (SPA)`** (or **`Traditional web application`** without a client secret).
  - **Name your application**: Enter `project-f-web-client`.
  - **Options for sign-in identifiers**: Check **`Email`**.
  - **Required attributes for sign-up**: Select **`email`**.
  - Click **`Create user directory`** (or step through the wizard with **No MFA**, **Self-registration: Disabled / Only allow administrators to create users**, and name the User Pool `project-f-user-pool`).
   ![Create Cognito](../../../images/5-Workshop/5.4-deploy/4.2.1.2-create.png)
   ![Create Cognito](../../../images/5-Workshop/5.4-deploy/4.2.2.1-cognito.png)
   ![Create Cognito](../../../images/5-Workshop/5.4-deploy/4.2.2.2-cognito.png)
    ![Create Cognito](../../../images/5-Workshop/5.4-deploy/4.2.2.3-cognito.png)
3. Once the User Pool is created:
- On the User Pool **Overview** page, copy the **`User pool ID`** (for example: `ap-southeast-1_xxxxxxxxx`).
  - In the left navigation menu, select **`App clients`** → click **`project-f-web-client`**:
    - Copy the **`Client ID`** (for example: `4ro67foj128drth6bnl3tjb8o3`).
    - Check the **Client secret** field: Ensure the App Client **does not have a Client Secret enabled** (if quick creation generated a Client Secret automatically, click **`Create app client`** to create a Public client without checking *Generate a client secret*).
    - Under the **App client information** tab, click **`Edit`**: In the **Authentication flows** section, check all 3 options:
      - **`ALLOW_USER_PASSWORD_AUTH`** (`Choice-based sign-in` / password auth)
      - **`ALLOW_ADMIN_USER_PASSWORD_AUTH`** (`Sign in with server-side administrative credentials`)
      - **`ALLOW_REFRESH_TOKEN_AUTH`**
    - Click **`Save changes`**.

![Create User Pool](../../../images/5-Workshop/5.4-deploy/4.2.3.1-cognito.png)
![Create User Pool](../../../images/5-Workshop/5.4-deploy/4.2.3.2-cognito.png)
![Create User Pool](../../../images/5-Workshop/5.4-deploy/4.2.3.3-cognito.png)
![Create User Pool](../../../images/5-Workshop/5.4-deploy/4.2.3.4-cognito.png)

### Create the initial administrator's Cognito user

Open the user pool's **Users** page and choose **Create user**. Select **Don't send an invitation**, enter the administrator email matching the `AD000001` record prepared in section `5.3.2`, and select **Mark email address as verified**. Choose **Set a password**, enter a private temporary password, then choose **Create user** and verify the resulting status. Email and user identifiers in the screenshots are redacted.

![Cognito Users page and Create user action](../../../images/5-Workshop/5.4-deploy/4.2.3.5-cognito-users.png)

![Create user form with email redacted and password masked](../../../images/5-Workshop/5.4-deploy/4.2.3.6-cognito-create-user.png)

![Created Cognito user with Enabled and Force change password statuses](../../../images/5-Workshop/5.4-deploy/4.2.3.7-cognito-user-created.png)

---

## Step 2: Verify Notification Email Addresses on Amazon SES

When the Club President clicks **"Provision Account & Send Email"** on the Web UI, the Backend uses the **AWS SDK for Java (`SesV2Client`)** to send a temporary password to the member's inbox. Because new AWS accounts default to **SES Sandbox** mode, verify both the sender email address and a test recipient email address:

1. In the **AWS Console** search bar (Region **`ap-southeast-1`**), type **`SES`** and open **Amazon Simple Email Service**.
2. In the left navigation menu, select **`Identities`** (under *Configuration*) → click **`Create identity`**.
3. Under **Identity details**:
  - Select **`Email address`**.
  - **Email address**: Enter your first email address (used as the sender email `AWS_SES_FROM_EMAIL`, for example: `your-sender-email@gmail.com`).
  - Click **`Create identity`**.
4. Open the Gmail inbox you just entered and click the verification link from Amazon Web Services so the status in the Console turns green **`Verified`**.
5. *(If your SES account is in Sandbox mode)*: Click **`Create identity`** once more to verify a second email address (used as the member's recipient email when running the demo).

![Verify sender and recipient Email addresses on Amazon SES Verified identities](../../../images/5-Workshop/5.4-deploy/4.2.4.1-ses.png)
![Verify sender and recipient Email addresses on Amazon SES Verified identities](../../../images/5-Workshop/5.4-deploy/4.2.4.2-ses.png)
![Verify sender and recipient Email addresses on Amazon SES Verified identities](../../../images/5-Workshop/5.4-deploy/4.2.4.3-ses.png)
![Verify sender and recipient Email addresses on Amazon SES Verified identities](../../../images/5-Workshop/5.4-deploy/4.2.4.4-ses.png)
![Verify sender and recipient Email addresses on Amazon SES Verified identities](../../../images/5-Workshop/5.4-deploy/4.2.4.5-ses.png)
*(Figure 5.4.5: Verifying email addresses under `Amazon SES → Verified identities` until the `Verified` status is displayed)*

### Verify a sending domain and request production access

Complete these steps in **Singapore (`ap-southeast-1`)**, where the backend calls Amazon SES.

![SES setup page showing Verify sending domain and Request production access](../../../images/5-Workshop/5.4-deploy/4.2.4.6-ses-production-access.png)

1. Use a domain whose public DNS you can edit. If you need a domain, register one with a registrar and locate its DNS management page.
2. In Amazon SES, open **Get set up**. Under **Verify sending domain**, choose **Create identity → Domain**. Enter your domain or sending subdomain, such as `mail.example.com`, select **Easy DKIM**, and choose **Create identity**.
3. Open the identity and add the three DKIM **CNAME** records provided by SES to the domain's public DNS zone, such as a Route 53 public hosted zone. Wait for the identity to show **Verified** and DKIM to show **Successful**. [AWS guide to verifying domains](https://docs.aws.amazon.com/ses/latest/dg/creating-identities.html)
4. Go to **Account dashboard → View Get set up page → Request production access**. Select **Transactional** for Project F account emails, enter the actual project website URL and a monitored contact email, and select a contact language. Once you have a process for handling bounces and complaints, accept the AWS acknowledgement and choose **Submit request**. [AWS guide to requesting production access](https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html)
5. After AWS approves the request, check the account status in the same Region. Set `AWS_SES_FROM_EMAIL` to an address on the verified domain, such as `no-reply@mail.example.com`, and test delivery to an address you control that has not been verified in SES.

---

## Step 3: Verify AI Models on Amazon Bedrock (Sydney Region `ap-southeast-2`)

**Project F** invokes Claude models on **Amazon Bedrock** in the **Sydney (`ap-southeast-2`)** Region via Cross-Region Inference Profiles (`apac.anthropic.claude-3-haiku-20240307-v1:0`) and automatically falls back to the **Gemini API** or **Heuristic Engine** if Bedrock access is not enabled on the account:

1. In the top-right corner of the AWS Console, switch the Region to **`Asia Pacific (Sydney) ap-southeast-2`**.
2. Type **`Bedrock`** in the search bar and open **Amazon Bedrock**.
3. In the left navigation menu, go to **`Cross-region inference` → `Inference profiles`** to verify the Inference Profile IDs:
  - **Fast tier (`FAST`)**: `apac.anthropic.claude-3-haiku-20240307-v1:0`
  - **Deep tier (`DEEP`)**: `apac.anthropic.claude-3-5-sonnet-20241022-v2:0`
4. After checking, **switch the Region in the top-right corner back to `Asia Pacific (Singapore) ap-southeast-1`** to continue with the remaining steps.

![Check Claude APAC Inference Profile on Amazon Bedrock in Sydney Region](../../../images/5-Workshop/5.4-deploy/4.2.5.1-bedrock.png)
![Check Claude APAC Inference Profile on Amazon Bedrock in Sydney Region](../../../images/5-Workshop/5.4-deploy/4.2.5.2-bedrock.png)
![Check Claude APAC Inference Profile on Amazon Bedrock in Sydney Region](../../../images/5-Workshop/5.4-deploy/4.2.5.3-bedrock.png)
*(Figure 5.4.6: Checking Inference Profile `apac.anthropic.claude-3-haiku-20240307-v1:0` in the Sydney `ap-southeast-2` Region)*

---

## Step 4: Store Secrets in AWS Systems Manager (SSM) Parameter Store

To avoid hardcoding Database passwords in the ECS configuration file, we will store secrets as encrypted `SecureString` parameters in **SSM Parameter Store** (the Standard tier is completely free):

1. Ensure you are in the **`Asia Pacific (Singapore) ap-southeast-1`** Region. Type **`Parameter Store`** in the AWS Console search bar and open **Systems Manager → Parameter Store**.
2. Click the orange **`Create parameter`** button:
  - **Name**: Enter `/project-f/prod/DB_PASSWORD`
  - **Tier**: Select **`Standard`** (Free).
  - **Type**: Select **`SecureString`**.
  - **KMS key source**: Keep the default **`My current account`** (`alias/aws/ssm`).
  - **Value**: Enter the exact RDS PostgreSQL Master Password you set in Section `5.3.2`.
  - Click **`Create parameter`**.
3. *(Optional)* If you have a fallback Gemini API Key for AI features, click **`Create parameter`** once more:
  - **Name**: `/project-f/prod/GEMINI_API_KEY`
  - **Type**: **`SecureString`**
  - **Value**: Enter your Gemini API Key (or enter `placeholder-key` if you only use Bedrock/Heuristic) → click **`Create parameter`**.

![Create SecureString parameter on SSM Parameter Store](../../../images/5-Workshop/5.4-deploy/4.2.6.1-param.png)
![Create SecureString parameter on SSM Parameter Store](../../../images/5-Workshop/5.4-deploy/4.2.6.2-param.png)
![Create SecureString parameter on SSM Parameter Store](../../../images/5-Workshop/5.4-deploy/4.2.6.3-param.png)
![Create SecureString parameter on SSM Parameter Store](../../../images/5-Workshop/5.4-deploy/4.2.6.4-param.png)
*(Figure 5.4.7: Creating `/project-f/prod/DB_PASSWORD` and `/project-f/prod/GEMINI_API_KEY` as `SecureString` parameters in SSM Parameter Store)*

---

## Step 5: Create Two IAM Roles for ECS Fargate (`Execution Role` and `Task Role`)

The container running on ECS Fargate requires two IAM Roles with clearly separated responsibilities:
- **`ecsTaskExecutionRole`**: Used by the **ECS agent infrastructure** to pull container images from ECR, push logs to CloudWatch, and decrypt `SecureString` parameters from SSM Parameter Store at container startup.
- **`project-f-ecs-task-role`**: Used by the **Spring Boot application code** inside the container to call S3 (sign Pre-signed URLs), Cognito (create users/authenticate), SES (send emails), and Bedrock (invoke AI models).

### 5.1. Create or Update `ecsTaskExecutionRole`

1. Open the **`IAM`** service → select **`Roles`** in the left navigation menu → click **`Create role`**:
  - **Trusted entity type**: Select **`AWS service`**.
  - **Service or use case**: Select **`Elastic Container Service`** → check **`Elastic Container Service Task`** → click **`Next`**.
2. On the **Add permissions** step:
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

### 5.2. Create `project-f-ecs-task-role` for the Spring Boot Application

1. Return to **IAM → Roles** → click **`Create role`**:
  - **Trusted entity type**: Select **`AWS service`**.
  - **Service or use case**: Select **`Elastic Container Service`** → select **`Elastic Container Service Task`** → click **`Next`**.
2. On the **Add permissions** step, click **`Next`** to skip attaching managed policies, set **Role name** to `project-f-ecs-task-role`, and click **`Create role`**.
3. Open the newly created **`project-f-ecs-task-role`** → click **`Add permissions` → `Create inline policy`** → switch to the **`JSON`** tab and paste the policy below (replace `<ACCOUNT_ID>` and `<YOUR_S3_MEDIA_BUCKET_NAME>` to match Section `5.4.1`):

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
        "arn:aws:s3:::<YOUR_S3_MEDIA_BUCKET_NAME>",
        "arn:aws:s3:::<YOUR_S3_MEDIA_BUCKET_NAME>/*"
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
