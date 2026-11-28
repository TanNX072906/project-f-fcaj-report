---
title: "Validation, monitoring, and demo"
weight: 5
chapter: false
pre: "<b>5.5. </b>"
---

## Step 1. Verify ECS and ALB health
Verify that the ECS service has a running and healthy task, and that the IP target on port 8080 is healthy. Open the CloudFront HTTPS URL and `/api/v3/api-docs` (or `/api/swagger-ui/index.html`). Record the observed status of the direct ALB connection as part of the security-group validation.

## Step 2. Demonstrate five core features

| Step | Action | Expected result |
|---|---|---|
| 1 | Provision a test club member as an administrator | Cognito creates the user, SES sends the temporary password, and PostgreSQL records the Cognito linkage. |
| 2 | Sign in as the test member with the provided credentials | The Cognito-backed login returns a JWT and opens the event page. |
| 3 | Upload a PDF under 5 MB from Documents or Expenses with DevTools open | The API issues a presigned URL, the browser sends a direct S3 PUT, and the application saves metadata. |
| 4 | Reload a deep event link | The CloudFront function serves the SPA route and API requests keep their HTTP statuses. |
| 5 | Generate an AI report for an event with sample feedback | The application generates the analysis and stores the snapshot in `event_feedback_ai_reports`. |

## Step 3. Configure monitoring and alerts

### 3.1 SNS
Create the **Standard** topic `project-f-ops-alerts`. Add an email subscription and confirm it from the inbox.

### 3.2 CloudWatch
Create a CloudWatch alarm for the ALB's `HTTPCode_ELB_5XX_Count`. Use **Sum**, a five-minute period, and threshold **greater than or equal to 5**. Send alarm notifications to `project-f-ops-alerts` and save it as `project-f-alb-5xx-errors`. Configure CPU monitoring as appropriate for the lab.

### 3.3 Optional CloudTrail
Create `project-f-audit-trail` with a dedicated S3 bucket and management events enabled. Confirm that logging starts.

<!-- Screenshot: Verify alb healthy and cloudfront ui (/images/5-Workshop/5.5-Validation-and-Demo/01-verify-alb-healthy-and-cloudfront-ui.png) -->

<!-- Screenshot: Demo presigned upload and cognito ses (/images/5-Workshop/5.5-Validation-and-Demo/02-demo-presigned-upload-and-cognito-ses.png) -->

<!-- Screenshot: Cloudwatch alarm and sns (/images/5-Workshop/5.5-Validation-and-Demo/03-cloudwatch-alarm-and-sns.png) -->
