---
title: "Validation, monitoring, and demo"
weight: 5
chapter: false
pre: "<b>5.5. </b>"
---

## Step 1. Verify ECS and ALB health
Verify that the ECS service has a running and healthy task, and that the IP target on port 8080 is healthy. Open the CloudFront HTTPS URL and `/api/v3/api-docs` (or `/api/swagger-ui/index.html`). Record the observed status of the direct ALB connection as part of the security-group validation.

![Active ECS service running one Fargate task](../../images/5-Workshop/5.5-Validation-and-Demo/01-ecs-running.png)

*Figure 5.5.1a: `project-f-cluster` has an Active service using Fargate and 1/1 tasks running. This Services screenshot does not show container health status.*

![One healthy IP target on port 8080](../../images/5-Workshop/5.5-Validation-and-Demo/02-target-healthy.png)

*Figure 5.5.1b: `project-f-backend-ecs` uses IP targets and HTTP:8080, with one Healthy target and zero Unhealthy targets.*

![Project F login through CloudFront](../../images/5-Workshop/5.5-Validation-and-Demo/03-cloudfront-login.png)

*Figure 5.5.1c: The login page loads through the CloudFront HTTPS domain. The email address is redacted.*

![Event list after administrator login](../../images/5-Workshop/5.5-Validation-and-Demo/04-events-admin.png)

*Figure 5.5.1d: The event list is displayed after login with the club vice-president role label.*

## Step 2. Demonstrate five core features

| Step | Action | Expected result |
|---|---|---|
| 1 | As an administrator, open Members → Add member and submit using `Lưu thành viên` (Save member). | Verify receipt of the account email. Check Cognito and the PostgreSQL `auth_user_id` linkage separately; an email screenshot alone does not prove these operations. |
| 2 | Sign in as the test member with the provided credentials | The Cognito-backed login returns a JWT and opens the event page. |
| 3 | Open Documents & Publications → Planning documents and upload a demo file under 5 MB with DevTools open. | Verify the presigned URL request, file upload and metadata creation. The supplied capture shows 200/201 responses; inspect Method and the file request host separately to demonstrate direct S3 PUT. |
| 4 | Reload a deep event link | The CloudFront function serves the SPA route and API requests keep their HTTP statuses. |
| 5 | Open Knowledge → Surveys & Feedback for a season with feedback. Generate a report, or use Reanalyze / Update report if a snapshot exists. | Inspect the report and update timestamp; correlate backend logs and RDS records to verify Bedrock invocation and snapshot storage. The FAQ capture below is not an AI report. |

### 2.1 Member creation and account email

![Add member form with Save member button](../../images/5-Workshop/5.5-Validation-and-Demo/05-member-form.png)

*Figure 5.5.2a: The actual form uses `Lưu thành viên` (Save member). Student ID, email and phone number are redacted.*

![Project F account email with credentials redacted](../../images/5-Workshop/5.5-Validation-and-Demo/06-account-email.png)

*Figure 5.5.2b: The received email confirms account creation. The login email and password are fully covered.*

### 2.2 Sign in with the provisioned account

![Member login with email redacted](../../images/5-Workshop/5.5-Validation-and-Demo/07-member-login.png)

![Event list with the Club Member role label](../../images/5-Workshop/5.5-Validation-and-Demo/08-member-events.png)

*Figures 5.5.2c–d: The login screen and the event page after member login. A role label alone does not establish API authorization enforcement.*

### 2.3 Document upload and request verification

![Three planning documents before the demo upload](../../images/5-Workshop/5.5-Validation-and-Demo/09-documents-before.png)

*Figure 5.5.2e: The 2026 Hackathon season has three planning documents before the demo.*

![Demo upload form with Network recording enabled](../../images/5-Workshop/5.5-Validation-and-Demo/10-upload-form.png)

*Figure 5.5.2f: A 15 KB demo file is selected with title `Kế hoạch hackathon 2026` and version `1.3`. The interface displays a 50 MB limit; the demo file is below the 5 MB scenario size.*

![Successful upload and document creation requests](../../images/5-Workshop/5.5-Validation-and-Demo/11-upload-network.png)

*Figure 5.5.2g: `presigned-upload` returns 200, file preflight and upload requests return 200, document creation returns 201, and the document list request returns 200. Method and the S3 host are not visible in this capture.*

![Four documents after upload including the new v1.3 document](../../images/5-Workshop/5.5-Validation-and-Demo/12-documents-after.png)

*Figure 5.5.2h: The total increases to four; `Kế hoạch hackathon 2026` version `v1.3` appears as Pending approval.*

![Presigned URL API POST returns 200 through CloudFront](../../images/5-Workshop/5.5-Validation-and-Demo/23-presigned-api-headers.png)

*Figure 5.5.2j: The selected request is `/api/v1/storage/presigned-upload`, Method POST, Status 200 OK, through CloudFront. This is the URL-issuing API, not the S3 file PUT. This capture shows a subsequent upload, with five documents, rather than the earlier three-to-four document demo.*

![Browser uploads directly to Amazon S3 using PUT and receives 200 OK](../../images/5-Workshop/5.5-Validation-and-Demo/24-s3-put-success.png)

*Figure 5.5.2j-2: The file request targets `project-f-fcode.s3.ap-southeast-1.amazonaws.com` with Method PUT and Status 200 OK, confirming direct browser-to-S3 upload. All wrapped URL text containing signed parameters, tokens and signatures is redacted; the S3 host, method and status remain visible.*

### 2.4 Knowledge base

![Two FAQ entries in the 2026 Hackathon knowledge base](../../images/5-Workshop/5.5-Validation-and-Demo/13-knowledge-faq.png)

*Figure 5.5.2i: The FAQ tab has two entries, while Surveys & Feedback has zero responses for this season. This illustrates the knowledge base, not an AI invocation.*

### 2.5 Reload a deep link through CloudFront

![Deep document route loads successfully with document and API requests returning 200](../../images/5-Workshop/5.5-Validation-and-Demo/20-deep-link-reload.png)

*Figure 5.5.2k: The address bar retains `/events/00000000-0000-4000-c000-000000000002/documents`. Network shows the `documents` request of type document returning 200, along with successful document, media, event and role XHR requests; the UI still displays four documents. This captures the deep-route reload result, not the CloudFront Function code or association.*

### 2.6 Survey AI report and input data

Switch to **F-Code Hackathon 2025: Code for Green**, then open **Knowledge → Surveys & Feedback** to view the report and source feedback.

![Saved AI survey report for Hackathon 2025](../../images/5-Workshop/5.5-Validation-and-Demo/21-ai-report-snapshot.png)

*Figure 5.5.2l: The saved report is timestamped 17:37:13 on November 28, 2026 and contains a summary, strengths, issues and recommendations by team. The yellow banner indicates feedback added since the previous analysis; this screenshot does not establish a new Bedrock invocation. The displayed 85%/10%/5% sentiment figures belong to the report and are not direct respondent-count percentages for the two-response sample.*

![Two feedback responses with an average rating of 4.5 out of 5](../../images/5-Workshop/5.5-Validation-and-Demo/22-feedback-data.png)

*Figure 5.5.2m: The sample contains two responses from two import batches: one attendee rating of 5/5 and one organizer rating of 4/5, averaging 4.5/5. Source surveys and detailed responses allow comparison with the report.*

The POST in Figure 5.5.2j and the PUT in Figure 5.5.2j-2 distinguish URL issuance by the backend from direct file upload by the browser to S3. The Network overview in Figure 5.5.2g additionally shows metadata creation via `documents` returning 201.

## Step 3. Configure monitoring and alerts

### 3.1 SNS
Create the **Standard** topic `project-f-ops-alerts`. Add an email subscription and confirm it from the inbox.

![SNS Standard topic with a confirmed email subscription](../../images/5-Workshop/5.5-Validation-and-Demo/14-sns-confirmed.png)

*Figure 5.5.3a: `project-f-ops-alerts` is a Standard topic with one EMAIL subscription in Confirmed state. The endpoint email, subscription ID and account identifiers are redacted.*

### 3.2 CloudWatch
Create a CloudWatch alarm for the ALB's `HTTPCode_ELB_5XX_Count`. Use **Sum**, a five-minute period, and threshold **greater than or equal to 5**. Send alarm notifications to `project-f-ops-alerts` and save it as `project-f-alb-5xx-errors`. These captures document configuration, not an end-to-end alert-delivery test.

![Selected ALB 5xx alarm in OK state](../../images/5-Workshop/5.5-Validation-and-Demo/15-alarm-overview.png)

*Figure 5.5.3b: The selected alarm `project-f-alb-5xx-errors` is OK. A different TargetTracking alarm in the sidebar is In alarm; that state does not belong to the selected ALB alarm. The graph does not show metric datapoints.*

![ALB 5xx metric, threshold and period](../../images/5-Workshop/5.5-Validation-and-Demo/16-alarm-details.png)

*Figure 5.5.3c: Namespace `AWS/ApplicationELB`, metric `HTTPCode_ELB_5XX_Count`, Sum, five-minute period, threshold ≥5 and 1/1 datapoint; actions are enabled. Missing data is treated as good/not breaching, so OK alone does not establish request traffic or a measured zero value.*

![Alarm action sends notifications to the SNS topic](../../images/5-Workshop/5.5-Validation-and-Demo/17-alarm-sns-action.png)

*Figure 5.5.3d: The Notification action targets `project-f-ops-alerts` when the alarm transitions to In alarm. This proves the action configuration, not actual delivery or receipt of an alert email.*

### 3.3 Optional CloudTrail
Create `project-f-audit-trail` with a dedicated S3 bucket and management events enabled. Confirm that logging starts.

![CloudTrail logging with a delivered log file](../../images/5-Workshop/5.5-Validation-and-Demo/18-cloudtrail-logging.png)

*Figure 5.5.3e: `project-f-audit-trail` is Logging, is a multi-region trail and shows a Last log file delivered timestamp. Log file validation and recursive logging are enabled; SNS notification delivery is disabled.*

![CloudTrail settings using an existing S3 bucket](../../images/5-Workshop/5.5-Validation-and-Demo/19-cloudtrail-settings.png)

*Figure 5.5.3f: The Edit form selects Use existing S3 bucket, leaves Log file SSE-KMS encryption unchecked, and enables log file validation and recursive logging. Account-bearing ARNs and bucket paths are redacted.*

The captured deployment uses an existing bucket. These screenshots do not show event selectors; add that view to establish Management events configuration. They do not establish that S3 object-level Data events are enabled.
