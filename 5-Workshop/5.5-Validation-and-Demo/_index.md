---
title: "Validation and demo"
weight: 5
chapter: false
pre: "<b>5.5. </b>"
---

## Pre-demo checks

Set `SITE_URL` to the lab distribution's HTTPS URL.

```bash
curl -fsS -o /dev/null -w '%{http_code}\n' "$SITE_URL/"
curl -fsS -o /dev/null -w '%{http_code}\n' "$SITE_URL/api/v3/api-docs"
curl -sS -o /dev/null -w '%{http_code}\n' "$SITE_URL/api/v1/auth/me"
```

Expect `200`, `200`, and `401`, respectively. Verify healthy ALB targets and the expected ECS task count. OpenAPI verifies routing, while signing in exercises the application's data connection.

## Demo script

| Action | Expected result and evidence |
|---|---|
| Sign in as a test member and open an event | The event page loads. Record the commit and demo timestamp. |
| Upload a sample PDF in Documents as an authorized user | Network shows the signing request, a successful S3 PUT, and the document-save request. Redact tokens and signed URLs. |
| Attempt a document write as an event organizer with ordinary club membership | The API returns `403`. Record the account's role alongside the result. |
| Reload an event route | The SPA loads at the deep link. Verify API failures retain JSON and their HTTP status. |
| If AI is enabled, generate a report from synthetic feedback | Record the status, provider, and latency from actual logs or results. |

## Monitoring

Inspect ECS logs in CloudWatch. Create ALB 5xx and ECS/RDS CPU alarms tied to an SNS topic with a confirmed email subscription. Use a dedicated lab alarm for notification testing. If you configure CloudTrail, send management events to a dedicated audit bucket and restrict log access.

**Evidence to add after the lab** includes the demo URL, target health, a redacted upload trace, and a backup recording.
