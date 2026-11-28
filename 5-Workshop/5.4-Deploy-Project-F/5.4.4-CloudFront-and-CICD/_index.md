---
title: "CloudFront, WAF, and GitHub Actions CI/CD"
weight: 4
chapter: false
pre: "<b>5.4.4. </b>"
---

## Step 1. Create the WAF web ACL
In **WAF & Shield**, create `project-f-waf` for **Global (CloudFront)**. Select the managed rule groups and rate-based rule specified for the lab. Review the configuration before attaching it to CloudFront.

## Step 2. Create the SPA rewrite function
Create `project-f-spa-rewrite` under **CloudFront → Functions**. Paste the handler, save it, and publish the function.

```javascript
function handler(event) {
    var request = event.request;
    var uri = request.uri;

    if (!uri.startsWith('/api/') && !uri.includes('.')) {
        request.uri = '/index.html';
    }

    return request;
}
```

## Step 3. Configure CloudFront origins and behaviors

### 3.1 Frontend origin
Create a distribution with the frontend S3 REST origin and a new signing OAC. Set the root object to `index.html`, redirect HTTP to HTTPS, and attach the published function to the default behavior's **Viewer request** event. Attach `project-f-waf`.

### 3.2 Bucket policy
Copy the distribution's OAC bucket policy and paste it into **S3 → frontend bucket → Permissions → Bucket policy**.

### 3.3 API origin
Add `project-f-alb-origin` using the ALB DNS name and HTTP port 80 for this lab design. Add behavior `/api/*`, redirect viewers to HTTPS, enable the required REST methods, and select `CachingDisabled` and `AllViewerExceptHostHeader`. Save the distribution ID and HTTPS hostname.

## Step 4. Deploy from the GitHub fork
Set the repository secret `AWS_ROLE_ARN` and the seven deploy variables from section 5.2. In **Actions → Deploy to AWS (S3/CloudFront & ECS Fargate) → Run workflow**, select both the frontend and backend deployment options. Confirm both jobs complete successfully. [Workflow source](https://github.com/kazetani-SE/Project-F/blob/main/.github/workflows/deploy.yaml)

<!-- Screenshot: Create waf web acl (/images/5-Workshop/5.4-Deploy-Project-F/15-create-waf-web-acl.png) -->

<!-- Screenshot: Cloudfront function spa rewrite (/images/5-Workshop/5.4-Deploy-Project-F/16-cloudfront-function-spa-rewrite.png) -->

<!-- Screenshot: Create cloudfront distribution (/images/5-Workshop/5.4-Deploy-Project-F/17-create-cloudfront-distribution.png) -->

<!-- Screenshot: S3 frontend oac bucket policy (/images/5-Workshop/5.4-Deploy-Project-F/18-s3-frontend-oac-bucket-policy.png) -->

<!-- Screenshot: Cloudfront api behavior (/images/5-Workshop/5.4-Deploy-Project-F/19-cloudfront-api-behavior.png) -->

<!-- Screenshot: Github actions run workflow success (/images/5-Workshop/5.4-Deploy-Project-F/20-github-actions-run-workflow-success.png) -->
