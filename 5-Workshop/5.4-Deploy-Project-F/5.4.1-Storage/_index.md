---
title: "Amazon S3 and presigned URLs"
weight: 1
chapter: false
pre: "<b>5.4.1. </b>"
---

## Step 1. Create two private S3 buckets
In Singapore, create `project-f-fcode-web-<your-suffix>` for the web build and `project-f-fcode-<your-suffix>` for files. Keep **Block all public access**, **Bucket owner enforced**, and SSE-S3 enabled. Record both names. CloudFront will read the web bucket through OAC.

## Step 2. Configure CORS on the file bucket
Open **Permissions → Cross-origin resource sharing → Edit**. Apply the JSON below, replacing the origin with the actual CloudFront HTTPS origin. The browser uses the presigned URL to upload directly to this bucket.

```json
[
  {
    "AllowedHeaders": [
      "Content-Type",
      "Content-Length",
      "Content-Disposition",
      "x-amz-*"
    ],
    "AllowedMethods": [
      "GET",
      "PUT",
      "HEAD"
    ],
    "AllowedOrigins": [
      "https://*.cloudfront.net",
      "http://localhost:5173"
    ],
    "ExposeHeaders": [
      "ETag",
      "x-amz-request-id"
    ],
    "MaxAgeSeconds": 3600
  }
]
```

## Step 3. Configure a lifecycle rule
In **Management → Create lifecycle rule**, configure the storage-class transitions and incomplete multipart cleanup for lab objects. Check that the chosen archive classes suit the application's retrieval needs.

<!-- Screenshot: Create private s3 buckets (/images/5-Workshop/5.4-Deploy-Project-F/01-create-private-s3-buckets.png) -->

<!-- Screenshot: S3 media cors config (/images/5-Workshop/5.4-Deploy-Project-F/02-s3-media-cors-config.png) -->

<!-- Screenshot: S3 lifecycle rule (/images/5-Workshop/5.4-Deploy-Project-F/03-s3-lifecycle-rule.png) -->
