---
title: "Validation and demo"
weight: 5
chapter: false
pre: "<b>5.5. </b>"
---

After the GitHub Actions workflow in the `5.4.4` section successfully reports a green tick, we will check the system's health status on the AWS Console, experience the actual business scenario of **Project F** in the browser, and set up the operational warning system (**CloudWatch Alarms + Amazon SNS + AWS CloudTrail**).

---

## Step 1: Check the Healthy status of ECS Fargate and ALB Target Group

1. On **AWS Management Console** (Region **`ap-southeast-1`**), you open service **`ECS` → `Clusters` → `project-f-cluster` → `project-f-backend-service`**:
   - At tab **`Tasks`**, confirm that `1` task is in state **`Running`** and column **Health status** displays **`Healthy`**.
2. Open service **`EC2` → `Target Groups` → `project-f-backend-ecs`**:
   - At the **`Targets`** tab, confirm that Fargate container IP at port `8080` is showing the green status **`Healthy`**.
3. Open a web browser and access the links via the HTTPS domain of CloudFront (`https://<cloudfront-domain-cua-ban>`):
   -  **`https://<cloudfront-domain-cua-ban>/`**: The **Project F** login page interface is displayed.
   -  **`https://<cloudfront-domain-cua-ban>/api/v3/api-docs`** (or `/api/swagger-ui/index.html`): Returns the Spring Boot Backend OpenAPI specification document.
   - *(Security Group security verification)*: If you try to open `http://<alb-dns-name>/api/v3/api-docs` directly in the browser, the connection will be blocked (**Timed out**) because `alb-sg` only receives traffic going through CloudFront.

![Check out Target Group Healthy and the Project F interface on CloudFront HTTPS ](/images/5-Workshop/5.5-Validation-and-Demo/01-verify-alb-healthy-and-cloudfront-ui.png)
*(Figure 5.5.1: Confirm Target in `project-f-backend-ecs` in state `Healthy` and open Project F interface via domain HTTPS of CloudFront)*

---

## Step 2: Demo script of 5 core features on the Web interface

Open the `https://<cloudfront-domain-cua-ban>` website and perform the 5 demo steps below:

| STT | Operations performed on the interface | Expected results & Technical demonstration |
|---|---|---|
| **1** | **Grant member account (Cognito + SES)**: Log in to the sample admin account → go to **Member** section → click **Add member** (or select 1 member) and click **`Grant account & send email`** button. | The backend automatically creates a user on **Amazon Cognito User Pool**, sends an email containing a temporary password via **Amazon SES** to your Gmail mailbox and links `auth_user_id` in the `club_members` table on RDS. |
| **2** | **Log in and check permissions**: Log out and log back in with the email + password you just received in your Gmail inbox. |  API `POST /api/v1/auth/login` authenticates via Cognito, returns the JWT Token and opens the **Chain Events / Club Events** page. |
| **3** | **Upload invoices / documents directly to S3 via Pre-signed URL**: Open an event → go to the **Documents** tab (or **Expenditures & Invoices**) → select a PDF file under 5MB to upload (`F12 → Network` is already open). | In the `Network` tab, you see 3 separate steps: `(1)` Call API to get Pre-signed URL → `(2)` Browser `PUT` directs the binary file to `project-f-fcode-<ten-ban>.s3.ap-southeast-1.amazonaws.com` (`200 OK`) → `(3)` Backend saves metadata to RDS. |
| **4** | **Check SPA Deep-Link Routing (`project-f-spa-rewrite`)**: While on an event details page or member list, press the browser key **`F5` (Reload)**. | Function CloudFront Function `project-f-spa-rewrite` automatically returns `index.html` to help the website reload smoothly without `403/404` errors, while `/api/*` requests retain the standard HTTP code. |
| **5** | **Synthesize a post-event survey report using AI (Amazon Bedrock)**: Open the **Survey & Response** tab of an event that already has survey data → click the **`Synthesize AI Report`** button. | The backend calls `AiModelRouter` to **Amazon Bedrock (`ap-southeast-2`)** to generate a report analyzing strengths, limitations and suggestions for improvement, then saves the Snapshot to table `event_feedback_ai_reports` on RDS. |

![Demonstrate Upload flow S3 Pre-signed URL and grant Cognito + SES account on Project F interface](/images/5-Workshop/5.5-Validation-and-Demo/02-demo-presigned-upload-and-cognito-ses.png)
*(Figure 5.5.2: Demonstration of the Network tab when browsing `PUT` files directly to Amazon S3 via Pre-signed URL and account level email sent from Amazon SES)*

---

## Step 3: Set up Automatic Monitoring and Alarms (SNS + CloudWatch Alarms + CloudTrail)

To receive immediate email notifications when the system has a `5xx` error or a CPU overload, as well as keep a security audit trail, you can do this on the AWS Console:

###  3.1. Create Amazon SNS Topic to receive email alerts

1. On the search bar **AWS Console** (Region **`ap-southeast-1`**), type **`SNS`** and open **Simple Notification Service**.
2. In the left menu, select **`Topics`** → press **`Create topic`**:
   -  **Type**: Select **`Standard`**.
   -  **Name**: Enter `project-f-ops-alerts` → press **`Create topic`**.
3. Right on the detail page of topic `project-f-ops-alerts`, click the **`Create subscription`** button:
   -  **Protocol**: Select **`Email`**.
   -  **Endpoint**: Enter your personal email address → press **`Create subscription`**.
4. Open your email inbox and click on the **`Confirm subscription`** link to change the status to **`Confirmed`**.

###  3.2. Create CloudWatch Alarm to warn of ALB 5xx and CPU high errors

1. Open service **`CloudWatch`** → in the left menu select **`Alarms` → `All alarms`** → press button **`Create alarm`**.
2. Click **`Select metric`** → select **`ApplicationELB` → `Per AppELB Metrics`** → check the **`HTTPCode_ELB_5XX_Count`** index of `project-f-alb` → press **`Select metric`**:
   -  **Statistic**: Select **`Sum`**, **Period**: Select **`5 minutes`**.
   -  **Conditions**: Select **`Static`**, **`Greater/Equal` (`>=`)**, and fill in the **`5`** threshold → press **`Next`**.
3. In section **Notification**:
   - Select **`In alarm`** → select **`Select an existing SNS topic`** → select **`project-f-ops-alerts`** → press **`Next`**.
4. Set **Alarm name** to `project-f-alb-5xx-errors` → press **`Next`** → **`Create alarm`**.

![Create CloudWatch Alarm project-f-alb-5xx-errors connects to SNS Topic to receive email alerts](/images/5-Workshop/5.5-Validation-and-Demo/03-cloudwatch-alarm-and-sns.png)
*(Figure 5.5.3: Set up CloudWatch Alarm `project-f-alb-5xx-errors` to send alerts via SNS Topic `project-f-ops-alerts`)*

###  3.3. Enable AWS CloudTrail account audit logging (Optional)

1. Open **`CloudTrail`** service on AWS Console → select **`Trails`** in the left menu → click **`Create trail`**.
2. At step **Choose trail attributes**:
   -  **Trail name**: Enter `project-f-audit-trail`
   -  **Storage location**: Select **`Create new S3 bucket`** (e.g. `project-f-cloudtrail-<ten-ban>`).
   - Uncheck *Log file SSE-KMS encryption* (use default SSE-S3 encryption to avoid wasting KMS key) → press **`Next`**.
3. Hold down **`Management events`** → press **`Next`** → **`Create trail`**.
