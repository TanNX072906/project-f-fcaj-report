---
title: "CloudFront, WAF, and GitHub Actions CI/CD"
weight: 4
chapter: false
pre: "<b>5.4.4. </b>"
---

## Step 1. Create the WAF web ACL
In **WAF & Shield**, create `project-f-waf` for **Global (CloudFront)**. Select the managed rule groups and rate-based rule specified for the lab. Review the configuration before attaching it to CloudFront.

![WAF project-f-waf, five rules, and CloudFront Global scope highlighted in red](../../../images/5-Workshop/5.4-Deploy-Project-F/15-create-waf-web-acl.png)

*Figure 5.4.15: Red boxes identify the web ACL name, rule count, and CloudFront global scope.*

![The rate-based rule and four AWS managed rule groups](../../../images/5-Workshop/5.4-Deploy-Project-F/15b-waf-rules.png)

*Figure 5.4.15b: The five rule entries are visible. This list does not establish their detailed actions, evaluation window, or the `SizeRestrictions_BODY` override; inspect the corresponding rule to verify those settings.*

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

![CloudFront function name, Development selection, and SPA rewrite code](../../../images/5-Workshop/5.4-Deploy-Project-F/16-cloudfront-function-spa-rewrite.png)

*Figure 5.4.16: Red boxes highlight the function name, selected Development version, and rewrite code.*

> **Evidence check:** The screenshot includes Live runtime information, but the code pane has `Development` selected. It does not establish the contents of the Live version or the frontend behavior's Viewer request association. Verify both separately; this screenshot alone does not prove that the function is unpublished.

## Step 3. Configure CloudFront origins and behaviors

### 3.1 Frontend origin
Create a distribution with the frontend S3 REST origin and a new signing OAC. Set the root object to `index.html`, redirect HTTP to HTTPS, and attach the published function to the default behavior's **Viewer request** event. Attach `project-f-waf`.

![CloudFront distribution domain and the current Default root object field](../../../images/5-Workshop/5.4-Deploy-Project-F/17-create-cloudfront-distribution.png)

*Figure 5.4.17: Red boxes identify the distribution domain and Default root object, which currently displays a dash.*

> **Configuration to verify:** This lab specifies `index.html`, while the captured setting is empty. Check this before marking the step complete. An empty setting does not by itself prove the website is broken if an associated function rewrites `/` to `/index.html`.

![CloudFront Security shows project-f-waf enabled](../../../images/5-Workshop/5.4-Deploy-Project-F/17b-cloudfront-waf-enabled.png)

*Figure 5.4.17b: The Security tab shows the associated `project-f-waf (WAFv2)` protection enabled.*

### 3.2 Bucket policy
Copy the distribution's OAC bucket policy and paste it into **S3 → frontend bucket → Permissions → Bucket policy**.

![Select the project-f-fcode-web frontend bucket](../../../images/5-Workshop/5.4-Deploy-Project-F/18a-s3-frontend-bucket.png)

*Figure 5.4.18a: Select the frontend bucket used by your deployment rather than a media bucket or another similarly named bucket.*

![Frontend S3 bucket policy restricted to the CloudFront distribution](../../../images/5-Workshop/5.4-Deploy-Project-F/18-s3-frontend-oac-bucket-policy.png)

*Figure 5.4.18: Red boxes highlight Block Public Access On, the CloudFront service principal, `s3:GetObject`, the frontend bucket resource, and the distribution-specific `AWS:SourceArn` condition.*

### 3.3 API origin
Add `project-f-alb-origin` using the ALB DNS name and HTTP port 80 for this lab design. Add behavior `/api/*`, redirect viewers to HTTPS, enable the required REST methods, and select `CachingDisabled` and `AllViewerExceptHostHeader`. Save the distribution ID and HTTPS hostname.

![The API path, ALB origin, HTTPS redirect, and allowed HTTP methods](../../../images/5-Workshop/5.4-Deploy-Project-F/19-cloudfront-api-behavior.png)

*Figure 5.4.19: Verify `/api/*`, the ALB origin, Redirect HTTP to HTTPS, and all required REST methods.*

![S3 frontend and load balancer origins in CloudFront](../../../images/5-Workshop/5.4-Deploy-Project-F/17c-cloudfront-origins.png)

*Figure 5.4.17c: Two origins are present: frontend S3 with an OAC ID in the Origin access column, and Elastic Load Balancing for the API.*

![API and frontend behaviors with separate cache policies](../../../images/5-Workshop/5.4-Deploy-Project-F/17d-cloudfront-behaviors.png)

*Figure 5.4.17d: `/api/*` routes to ALB with CachingDisabled; Default routes to S3 with CachingOptimized. Both redirect HTTP to HTTPS.*

![CachingDisabled and AllViewerExceptHostHeader for the API behavior](../../../images/5-Workshop/5.4-Deploy-Project-F/19b-cloudfront-api-cache-policy.png)

*Figure 5.4.19b: Verify the API cache policy and origin request policy highlighted in red.*

![No function associations on the API behavior](../../../images/5-Workshop/5.4-Deploy-Project-F/19c-cloudfront-api-no-function.png)

*Figure 5.4.19c: No association is shown for the API behavior. This is not evidence that the frontend SPA rewrite is missing; verify that function on Default instead.*

## Step 4. Deploy from the GitHub fork
Set the repository secret `AWS_ROLE_ARN` and the seven deploy variables from section 5.2. In **Actions → Deploy to AWS (S3/CloudFront & ECS Fargate) → Run workflow**, select both the frontend and backend deployment options. Confirm both jobs complete successfully. [Workflow source](https://github.com/kazetani-SE/Project-F/blob/main/.github/workflows/deploy.yaml)

![Successful GitHub Actions run with both frontend and backend deployment jobs](../../../images/5-Workshop/5.4-Deploy-Project-F/20-github-actions-run-workflow-success.png)

*Figure 5.4.20: Run #10 in `kazetani-SE/Project-F`, branch main, commit `0be7025`, completed successfully with both deployment jobs green. The observed duration is 6m 49s. Node.js warnings remain visible and did not cause this run to fail.*

Red outlines direct attention to the fields being checked. Reference copies under `images/5-Workshop/5.4-Deploy-Project-F/originals/` are also redacted to protect personal and account information.
