---
title: "CloudFront, WAF, and CI/CD"
weight: 4
chapter: false
pre: "<b>5.4.4. </b>"
---

1. Create the CloudFront distribution with the frontend's S3 REST origin. Create an OAC that signs requests, scope the bucket policy to the distribution ARN, and set `index.html` as the root object.
2. Add an ALB origin for `/api/*`. Disable API caching, allow the HTTP methods used by the API, and forward `Authorization`, query strings, and required headers. Preserve the `/api` prefix for Spring Boot's servlet context.
3. Attach a CloudFront Function to the frontend behavior to rewrite SPA routes such as `/events` to `/index.html`. Reload a deep link and verify API errors retain their original status. To restrict origin access to a specific distribution, add a dedicated origin header and a matching listener rule. The CloudFront prefix list identifies the CloudFront source network.
4. Associate a **CloudFront** scope Web ACL. Review WAF sampled requests from normal application usage. Start in Count mode when the effect of a rule on valid payloads is uncertain.
5. Configure GitHub OIDC for the authorized repository and branch or environment. Set `AWS_ROLE_ARN` and deployment variables per the workflow. Build Vite with `/api/v1` and mock mode disabled. Run `npm ci && npm run build` locally or use the workflow to sync `dist/`, invalidate CloudFront, update the ECS image, and wait for stability.

[Deploy workflow](https://github.com/kazetani-SE/Project-F/blob/main/.github/workflows/deploy.yaml) · [AWS OAC guide](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
