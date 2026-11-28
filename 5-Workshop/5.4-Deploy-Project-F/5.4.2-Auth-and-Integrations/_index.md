---
title: "Cognito, SES, Bedrock, SSM, and IAM roles"
weight: 2
chapter: false
pre: "<b>5.4.2. </b>"
---

## Step 1. Create the Cognito user pool and app client
In Singapore, create the pool with email sign-in, then create an app client for the backend password-authentication flow. Enable the password authentication flow used by Project F. Record the pool ID and client ID. If the client has a secret, provide it to the backend through secure configuration.

## Step 2. Verify the SES sender
In **SES → Verified identities**, create an email identity or domain and complete verification. For a sandbox account, use a verified recipient for the demo. Record the verified sender.

## Step 3. Check Bedrock in Sydney
Verify that the account can use the configured fast and deep inference profiles in `ap-southeast-2`. Record the inference profile IDs and verify permissions for the models in the profile's destination Regions.

## Step 4. Store secure parameters
In **Systems Manager → Parameter Store**, create the lab parameters for `DB_PASSWORD` and `GEMINI_API_KEY` as `SecureString`. Record the parameter ARNs for the task definition.

## Step 5. Create the ECS execution and task roles

### 5.1 Execution role
Create or update `ecsTaskExecutionRole` for **Elastic Container Service Task**. Attach `AmazonECSTaskExecutionRolePolicy` for image pulls and logs, then grant access to the specific parameters referenced in the task definition.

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

### 5.2 Application task role
Create `project-f-ecs-task-role` for the Spring Boot container. Scope the permissions to the file bucket, Cognito user pool, SES sender, and configured Bedrock profiles. Use the lab-specific values in the policy below.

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

<!-- Screenshot: Cognito user pool and client (/images/5-Workshop/5.4-Deploy-Project-F/04-cognito-user-pool-and-client.png) -->

<!-- Screenshot: Ses verify email identity (/images/5-Workshop/5.4-Deploy-Project-F/05-ses-verify-email-identity.png) -->

<!-- Screenshot: Bedrock sydney inference profile (/images/5-Workshop/5.4-Deploy-Project-F/06-bedrock-sydney-inference-profile.png) -->

<!-- Screenshot: Ssm create securestring parameters (/images/5-Workshop/5.4-Deploy-Project-F/07-ssm-create-securestring-parameters.png) -->

<!-- Screenshot: Iam ecs task role policy (/images/5-Workshop/5.4-Deploy-Project-F/08-iam-ecs-task-role-policy.png) -->
