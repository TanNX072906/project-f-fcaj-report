---
title: "S3 and presigned URLs"
weight: 1
chapter: false
pre: "<b>5.4.1. </b>"
---

1. Create separate S3 buckets for frontend assets and business files. Enable Block Public Access and Bucket owner enforced on both.
2. Adapt the file bucket CORS sample to the exact CloudFront HTTPS origin. Allow `PUT`, `GET`, and `HEAD` as in the sample and check the browser's request headers. CORS governs browser behavior. S3 still checks permissions and the signature.
3. Grant the ECS task role S3 access scoped by bucket and prefix. Set `AWS_S3_BUCKET` to the file bucket and use the sample's 10-minute expiration. Configure Lifecycle after checking the retrieval needs of archived documents.
4. During the demo, `POST /api/v1/storage/presigned-upload` issues a URL. The browser sends the `PUT` to S3 before saving document metadata through the API. Redact signed URLs in recordings and logs.

[CORS sample](https://github.com/kazetani-SE/Project-F/blob/main/docs/aws/s3-cors-policy.json) · [Lifecycle sample](https://github.com/kazetani-SE/Project-F/blob/main/docs/aws/s3-lifecycle-rule.json) · [AWS presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)
