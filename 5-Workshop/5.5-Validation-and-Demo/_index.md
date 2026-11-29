---
title: "Validation, monitoring, and demo"
weight: 5
chapter: false
pre: "<b>5.5. </b>"
---

After the GitHub Actions workflow in the `5.4.4` section successfully reports a green tick, we will check the system's health status on the AWS Console, experience the actual business scenario of **Project F** in the browser, and set up the operational warning system (**CloudWatch Alarms + Amazon SNS + AWS CloudTrail**).

---

## Step 1: Check the Healthy status of ECS Fargate and ALB Target Group

1. On **AWS Management Console** (Region **`ap-southeast-1`**), you open service **`ECS` → `Clusters` → `project-f-cluster` → `project-f-backend-service`**:
   - At tab **`Tasks`**, check the task is in state **`Running`**. If there is a container health check, check the **Health status** column. The photo below shows tab `Services`, showing service `Active`, launch type `Fargate` and `1/1 Tasks running`; Target health is compared separately in ALB.
2. Open service **`EC2` → `Target Groups` → `project-f-backend-ecs`**:
   - At the **`Targets`** tab, confirm that Fargate container IP at port `8080` is showing the green status **`Healthy`**.
3. Open a web browser and access the links via the HTTPS domain of CloudFront (`https://<cloudfront-domain-cua-ban>`):
   -  **`https://<cloudfront-domain-cua-ban>/`**: The **Project F** login page interface is displayed.
   -  **`https://<cloudfront-domain-cua-ban>/api/v3/api-docs`** (or `/api/swagger-ui/index.html`): Returns the Spring Boot Backend OpenAPI specification document.
   - *(Security Group security verification)*: If you try to open `http://<alb-dns-name>/api/v3/api-docs` directly in the browser, the connection will be blocked (**Timed out**) because `alb-sg` only receives traffic going through CloudFront.

![ ECS cluster has Active service running on Fargate with 1/1 task Running](../../images/5-Workshop/5.5-Validation-and-Demo/01-ecs-running.png)

*(Figure 5.5.1a: Cluster `project-f-cluster` has one Active service and one Running task. The image does not show the Health status container.)*

![One healthy IP target on port 8080](../../images/5-Workshop/5.5-Validation-and-Demo/02-target-healthy.png)

*(Figure 5.5.1b: Target Group `project-f-backend-ecs` uses target type IP, HTTP:8080, has 1 Healthy target and 0 Unhealthy targets.)*

![Project F login through CloudFront](../../images/5-Workshop/5.5-Validation-and-Demo/03-cloudfront-login.png)

*(Image 5.5.1c: Page `/login` loads via domain HTTPS CloudFront. Email has been covered.)*

![Event list after administrator login](../../images/5-Workshop/5.5-Validation-and-Demo/04-events-admin.png)

*(Figure 5.5.1d: Event list interface after logging in with the account labeled Vice President CLB.)*

---

## Step 2: Demo script of 5 core features on the Web interface

Open the `https://<cloudfront-domain-cua-ban>` website and perform the 5 demo steps below:

| STT | Operations performed on the interface | Expected results & Technical demonstration |
|---|---|---|
| **1** | **Provision a member account (Cognito + SES)**: Log in to admin account → **Member → Add member** → enter information → click **`Save member`** according to the actual interface. | Check the received account-level email. To fully reconcile Cognito and RDS, check to add the corresponding user on the User Pool and link `auth_user_id` in table `club_members`; Individual email images do not demonstrate these two operations. |
| **2** | **Log in and check permissions**: Log out and log back in with the email + password you just received in your Gmail inbox. |  API `POST /api/v1/auth/login` authenticates via Cognito, returns the JWT Token and opens the **Chain Events / Club Events** page. |
| **3** | **Upload documents directly to S3 via Pre-signed URL**: Open event → **Documents & Publications → Planning documents → Upload new document** → select demo file smaller than 5MB and click **Save document** (pre-opens `F12 → Network`). | Compare request for URL → upload file → create metadata. The Network photo below shows that `presigned-upload` pays 200, file request pays 200 and `documents` pays 201; We need to open the Method and host of the request file to fully demonstrate that `PUT` goes directly to S3. |
| **4** | **Check SPA Deep-Link Routing (`project-f-spa-rewrite`)**: While on an event details page or member list, press the browser key **`F5` (Reload)**. | Function CloudFront Function `project-f-spa-rewrite` automatically returns `index.html` to help the website reload smoothly without `403/404` errors, while `/api/*` requests retain the standard HTTP code. |
| **5** | **Synthesize post-event survey reports using AI (Amazon Bedrock)**: Open **Knowledge Store → Survey & Feedback** of the event with survey data → create report, or **Reanalyze / Update report** if there is already a saved copy. | Compare results and report update time; Check the backend log to verify the Bedrock call (`ap-southeast-2`) and check the snapshot on RDS as needed. The FAQ photo below is not a proof of the AI survey report. |

###  2.1. Add members and receive account-level emails

![Add member form with Save member button](../../images/5-Workshop/5.5-Validation-and-Demo/05-member-form.png)

*(Figure 5.5.2a: Actual form uses buttons `Lưu thành viên`; MSSV, email and phone number are covered.)*

![Project F account email with credentials redacted](../../images/5-Workshop/5.5-Validation-and-Demo/06-account-email.png)

*(Figure 5.5.2b: Email notifying that the account has been created. Login email and password have been hidden.)*

###  2.2. Log in with the provided account

![Member login with email redacted](../../images/5-Workshop/5.5-Validation-and-Demo/07-member-login.png)

![Event list with the Club Member role label](../../images/5-Workshop/5.5-Validation-and-Demo/08-member-events.png)

*(Figure 5.5.2c –d: Login screen and results after logging in with the CLB Member label. The interface label has not replaced the API authorization test.)*

###  2.3. Upload documents and compare requests

![Three planning documents before the demo upload](../../images/5-Workshop/5.5-Validation-and-Demo/09-documents-before.png)

*(Figure 5.5.2e: The 2026 Hackathon season has 3 planning documents before the demo operation.)*

![Demo upload form with Network recording enabled](../../images/5-Workshop/5.5-Validation-and-Demo/10-upload-form.png)

*(Figure 5.5.2f: Selected 15KB demo file, title `Kế hoạch hackathon 2026`, version `1.3`; Network is recording the request before clicking Save document. The interface displays a limit of 50MB; demo file is smaller than 5MB according to the scenario.)*

![Successful upload and document creation requests](../../images/5-Workshop/5.5-Validation-and-Demo/11-upload-network.png)

*(Figure 5.5.2g: `presigned-upload` pays 200, preflight and file request pays 200, request to create a new `documents` pays 201 and request to download list pays 200. The image does not show the Method column or S3 host.)*

![Four documents after upload including the new v1.3 document](../../images/5-Workshop/5.5-Validation-and-Demo/12-documents-after.png)

*(Figure 5.5.2h: Total documents increase to 4; document `Kế hoạch hackathon 2026` version `v1.3` appears with status Waiting for approval.)*

![Presigned URL API POST returns 200 through CloudFront](../../images/5-Workshop/5.5-Validation-and-Demo/23-presigned-api-headers.png)

*(Figure 5.5.2j: The selected request is `/api/v1/storage/presigned-upload`, Method POST, Status 200 OK, going through the domain name CloudFront. This is API asking for URL, not a PUT file request to S3. The image records an additional upload, when the total documents have increased to 5, different from the demo 3 → 4 documents above.)*

![Browser uploads directly to Amazon S3 using PUT and receives 200 OK](../../images/5-Workshop/5.5-Validation-and-Demo/24-s3-put-success.png)

*(Figure 5.5.2j-2: Request file has host `project-f-fcode.s3.ap-southeast-1.amazonaws.com`, Method PUT and Status 200 OK, confirming direct upload from the browser to S3. The entire URL downline containing pre-signed parameters, token and signature has been masked; host S3, method and status are still displayed.)*

###  2.4. Warehouse of knowledge

![Two FAQ entries in the 2026 Hackathon knowledge base](../../images/5-Workshop/5.5-Validation-and-Demo/13-knowledge-faq.png)

*(Figure 5.5.2i: Tab FAQ has 2 questions; Survey & Feedback tab of season 2026 has 0 responses. This is an illustration of the knowledge base, not the results of calling AI.)*

###  2.5. Reload deep link via CloudFront

![Deep document route loads successfully with document and API requests returning 200](../../images/5-Workshop/5.5-Validation-and-Demo/20-deep-link-reload.png)

*(Figure 5.5.2k: The address bar holds the `/events/00000000-0000-4000-c000-000000000002/documents` path. The network records that `documents` document type requests pay 200 and XHR requests to download documents, publications, events, and roles all pay 200; the interface still displays 4 documents. The image records the result of reloading the deep path, not directly displaying the code or association of CloudFront Function.)*

###  2.6. AI survey report and input data

Switch to season **F-Code Hackathon 2025: Code for Green**, select **Knowledge Store → Survey & Feedback** to view reports and survey data.

![Saved AI survey report for Hackathon 2025](../../images/5-Workshop/5.5-Validation-and-Demo/21-ai-report-snapshot.png)

*(Figure 5.5.2l: Saved report with update time 17:37:13 on 28/11/2026, including summary, strengths, limitations and recommendations by committee. Yellow alerts indicate new responses from the previous analysis; this image does not demonstrate a new Bedrock call. The 85%/10%/5% nuance ratios are what the report is displaying, not a direct count of respondents in the set of 2 votes.)*

![Statistics of two survey responses have an average score of 4.5 out of 5](../../images/5-Workshop/5.5-Validation-and-Demo/22-feedback-data.png)

*(Figure 5.5.2m: Sample data has 2 responses from 2 import batches: attendees 5/5 and BTC 4/5, average 4, 5/5. Photo shows survey source and detailed responses for comparison with report.)*

Image POST in image 5.5.2j and image PUT in image 5.5.2j-2 distinguish two steps: the backend level URL is pre-signed, then the browser sends the file directly to S3. The Network overview is in figure 5.5.2g, adding the results of creating metadata `documents` returns 201.

---

## Step 3: Set up Automatic Monitoring and Alarms (SNS + CloudWatch Alarms + CloudTrail)

To configure notification when the number of `5xx` errors generated by ALB reaches a threshold and save an audit trail, you do so on the AWS Console. The set of images below records the configuration at the time of shooting, not tested for sending end-to-end alerts.

###  3.1. Create Amazon SNS Topic to receive email alerts

1. On the search bar **AWS Console** (Region **`ap-southeast-1`**), type **`SNS`** and open **Simple Notification Service**.
2. In the left menu, select **`Topics`** → press **`Create topic`**:
   -  **Type**: Select **`Standard`**.
   -  **Name**: Enter `project-f-ops-alerts` → press **`Create topic`**.
3. Right on the detail page of topic `project-f-ops-alerts`, click the **`Create subscription`** button:
   -  **Protocol**: Select **`Email`**.
   -  **Endpoint**: Enter your personal email address → press **`Create subscription`**.
4. Open your email inbox and click on the **`Confirm subscription`** link to change the status to **`Confirmed`**.

![SNS Standard topic with a confirmed email subscription](../../images/5-Workshop/5.5-Validation-and-Demo/14-sns-confirmed.png)

*(Figure 5.5.3a: Topic `project-f-ops-alerts` has type Standard and a subscription EMAIL in Confirmed state. Email, subscription ID and account identifier have been masked.)*

###  3.2. Create CloudWatch Alarm to warn of ALB 5xx error

1. Open service **`CloudWatch`** → in the left menu select **`Alarms` → `All alarms`** → press button **`Create alarm`**.
2. Click **`Select metric`** → select **`ApplicationELB` → `Per AppELB Metrics`** → check the **`HTTPCode_ELB_5XX_Count`** index of `project-f-alb` → press **`Select metric`**:
   -  **Statistic**: Select **`Sum`**, **Period**: Select **`5 minutes`**.
   -  **Conditions**: Select **`Static`**, **`Greater/Equal` (`>=`)**, and fill in the **`5`** threshold → press **`Next`**.
3. In section **Notification**:
   - Select **`In alarm`** → select **`Select an existing SNS topic`** → select **`project-f-ops-alerts`** → press **`Next`**.
4. Set **Alarm name** to `project-f-alb-5xx-errors` → press **`Next`** → **`Create alarm`**.

![Selected ALB 5xx alarm in OK state](../../images/5-Workshop/5.5-Validation-and-Demo/15-alarm-overview.png)

*(Figure 5.5.3b: The selected Alarm is `project-f-alb-5xx-errors`, the status is OK. Another TargetTracking alarm in the left column is Printing alarm; this is not the status of the ALB 5xx alarm being viewed. The graph area does not yet show metric data points.)*

![ALB 5xx metric, threshold and period](../../images/5-Workshop/5.5-Validation-and-Demo/16-alarm-details.png)

*(Figure 5.5.3c: Namespace `AWS/ApplicationELB`, metric `HTTPCode_ELB_5XX_Count`, statistic Sum, period 5 minutes, threshold ≥5 with 1/1 datapoint; Actions enabled. Missing data is treated as good/not breaching, so the OK status does not automatically prove that there has been a request or that the metric value is 0.)*

![Alarm action sends notifications to the SNS topic](../../images/5-Workshop/5.5-Validation-and-Demo/17-alarm-sns-action.png)

*(Figure 5.5.3d: Actions tab configures the Notification sent to `project-f-ops-alerts` when the alarm switches to In alarm. The photo confirms the action configuration, but does not confirm the actual alarm email has been sent or received.)*

###  3.3. Enable AWS CloudTrail account audit logging (Optional)

1. Open **`CloudTrail`** service on AWS Console → select **`Trails`** in the left menu → click **`Create trail`**.
2. At step **Choose trail attributes**:
   -  **Trail name**: Enter `project-f-audit-trail`
   -  **Storage location**: Select **`Create new S3 bucket`** (e.g. `project-f-cloudtrail-<ten-ban>`).
   - Uncheck *Log file SSE-KMS encryption* (use default SSE-S3 encryption to avoid wasting KMS key) → press **`Next`**.
3. Hold down **`Management events`** → press **`Next`** → **`Create trail`**.

![CloudTrail logging with a delivered log file](../../images/5-Workshop/5.5-Validation-and-Demo/18-cloudtrail-logging.png)

*(Figure 5.5.3e: Trail `project-f-audit-trail` is Logging, Multi-region trail = Yes and at one point Last log file delivered. Log file validation and Recursive logging are Enabled; SNS notification delivery is Disabled.)*

![CloudTrail settings using an existing S3 bucket](../../images/5-Workshop/5.5-Validation-and-Demo/19-cloudtrail-settings.png)

*(Figure 5.5.3f: Edit form select Use existing S3 bucket, do not turn on Log file SSE-KMS encryption, turn on Log file validation and Recursive logging. ARN and the bucket path with Account ID have been covered.)*

In the actual deployment image, trail uses an existing S3 bucket instead of creating a new bucket as selected in the instructions above. The two images do not show event selectors; If you need to prove that Management events are enabled, add an image of that item. Do not use these images to conclude that S3 object-level Data events have been configured.
