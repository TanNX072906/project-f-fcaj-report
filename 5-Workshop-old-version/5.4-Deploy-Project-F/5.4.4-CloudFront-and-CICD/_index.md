---
title: "CloudFront, WAF, and CI/CD"
weight: 4
chapter: false
pre: "<b>5.4.4. </b>"
---

In the final step of the deployment, we will create the **AWS WAF** edge protection layer, set up a **Amazon CloudFront** distribution network that unifies both the S3 (`Default (*)`) and Backend ALB (`/api/*`) interfaces under a single HTTPS domain, and then press **`Run workflow`** on the GitHub Fork to automatically push the entire application to AWS.

---

## Step 1: Create AWS WAF Web ACL (`project-f-waf`) for CloudFront

1. On the **AWS Management Console** search bar, type **`WAF`** and open the **WAF & Shield** service.
2. In the left menu, select **`Web ACLs`**.
3. In the **Region** selection box of the ACLs Web panel, scroll down the list and select **`Global (CloudFront)`** → press the orange button **`Create web ACL`**.
4. At step **Step 1: Describe web ACL and associate it with AWS resources**:
   -  **Resource type**: Select **`CloudFront distributions`**.
   -  **Name**: Enter `project-f-waf`
   - Press **`Next`**.
5. At step **Step 2: Add rules and rule groups**:
   - **5.1. Add Rate-based anti-spam / DDoS rule**:
     - Press **`Add rules` → `Add my own rules and rule groups`** → select **`Rule builder`**.
     -  **Name**: Enter `RateLimit2000Per5Min`
     -  **Type**: Select **`Rate-based rule`**.
     -  **Rate limit**: Enter `2000` (Evaluation window: `5 minutes`).
     -  **Action**: Select **`Block`** → press **`Add rule`**.
   - **5.2. Add AWS Managed Rules**:
     - Click **`Add rules` → `Add managed rule groups`** → expand group **`AWS managed rule groups`**.
     - Turn on switch **`Add to web ACL`** for 4 built-in free rule sets:
       1. **`Amazon IP reputation list`**
       2.  **`Common rule set`** *(Click the **`Edit`** button in line `Common rule set` → find rule `SizeRestrictions_BODY` and switch to **`Override to Count`** to not mistakenly block JSON requests to survey events larger than 8KB → press **`Save rule`**)*.
       3. **`Known bad inputs`**
       4. **`SQL database`**
     - Press **`Add rules`** → press **`Next`**.
6. Go through the steps *Set rule priority* and *Configure metrics* with default → press **`Create web ACL`**.

![Create AWS WAF Web ACL project-f-waf in Global scope (CloudFront)](/images/5-Workshop/5.4-Deploy-Project-F/15-create-waf-web-acl.png)
*(Figure 5.4.15: Initialize `project-f-waf` in scope `Global (CloudFront)` with Rate Limit 2,000 req/5m and 4 sets of AWS Managed Rule Groups)*

---

## Step 2: Create CloudFront Function (`project-f-spa-rewrite`) for React SPA routing

When the user clicks to reload the page at a deep path like `/events` or `/members`, S3 does not have a physical file named `/events`. Instead of using *Custom Error Pages 403/404 * (which would corrupt the error code JSON of API `/api/*`), we use a lightweight **CloudFront Function** to convert the interface paths to `/index.html`:

1. On the **AWS Console** search bar, type **`CloudFront`** and open the **Amazon CloudFront** service.
2. In the left menu, select **`Functions`** → press the **`Create function`** button:
   -  **Name**: Enter `project-f-spa-rewrite`
   -  **Runtime**: Select **`cloudfront-js-2.0`**.
   - Press **`Create function`**.
3. On the **`Build`** tab, delete the sample code in cell **Function code** and paste the code below:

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
4. Click the **`Save changes`** button, then switch to the **`Publish`** tab (located next to the *Build* tab) and click the **`Publish function`** button.

![Create and Publish CloudFront Function project-f-spa-rewrite](/images/5-Workshop/5.4-Deploy-Project-F/16-cloudfront-function-spa-rewrite.png)
*(Figure 5.4.16: Paste the source code `project-f-spa-rewrite` into tab `Build`, click `Save changes`, then switch to tab `Publish`, click `Publish function`)*

---

## Step 3: Create CloudFront Distribution with 2 Origins (S3 Web + ALB API)

###  3.1. Create Distribution connecting the first Origin (S3 Frontend via OAC)

1. In the left menu of **CloudFront**, select **`Distributions`** → press the orange button **`Create distribution`**.
2. In section **Origin**:
   -  **Origin domain**: Click on the cell and select web interface bucket **`project-f-fcode-web-<ten-ban>.s3.ap-southeast-1.amazonaws.com`**.
   -  **Origin access**: Select **`Origin access control settings (recommended)`** → press **`Create new OAC`** button → keep default (*Sign requests*) and press **`Create`**.
3. In section **Default cache behavior**:
   -  **Viewer protocol policy**: Select **`Redirect HTTP to HTTPS`**.
   -  **Allowed HTTP methods**: Select **`GET, HEAD, OPTIONS`**.
   -  **Cache policy**: Keep default **`CachingOptimized`**.
   - Scroll down to section **Function associations**:
     - At line **Viewer request**: Select **`CloudFront Functions`** → select the **`project-f-spa-rewrite`** function just published in Step 2.
4. In section **Web Application Firewall (WAF)**:
   - Select **`Enable security protections`** → select **`Use existing WAF configuration`** and select **`project-f-waf`** created in Step 1.
5. In section **Settings**:
   -  **Default root object - optional**: Enter `index.html`
   -  **Description**: Enter `Project F CloudFront Distribution`
6. Press the **`Create distribution`** button.

![Create CloudFront Distribution with S3 OAC, attach project-f-spa-rewrite and project-f-waf ](/images/5-Workshop/5.4-Deploy-Project-F/17-create-cloudfront-distribution.png)
*(Figure 5.4.17: Initialize CloudFront Distribution, connect bucket S3 Frontend via OAC, attach functions `project-f-spa-rewrite` and `project-f-waf`)*

###  3.2. Update Bucket Policy for S3 Frontend (`project-f-fcode-web-<ten-ban>`)

1. Immediately after pressing `Create distribution`, a blue notification bar appears at the top of the page with the button **`Copy policy`** *(The S3 bucket policy needs to be updated)*. You press the **`Copy policy`** button.
2. Open service **Amazon S3** → click on interface bucket **`project-f-fcode-web-<ten-ban>`** → select tab **`Permissions`** → in section **Bucket policy** click **`Edit`** → paste the JSON segment you just copied and click **`Save changes`**.

![Paste the Bucket Policy allowing CloudFront OAC to read privately from the S3 Frontend bucket](/images/5-Workshop/5.4-Deploy-Project-F/18-s3-frontend-oac-bucket-policy.png)
*(Figure 5.4.18: Copy policy OAC from CloudFront and paste it into `Permissions → Bucket policy` of bucket `project-f-fcode-web-<ten-ban>`)*

###  3.3. Add a second Origin (`project-f-alb`) and Behavior `/api/*`

1. Return to the details page of the newly created **CloudFront Distribution** → switch to the **`Origins`** tab → click the **`Create origin`** button:
   -  **Origin domain**: Select **`project-f-alb`** (or paste DNS name of ALB from section `5.4.3`).
   -  **Protocol**: Select **`HTTP only`** (Port `80`).
   -  **Name**: Set to `project-f-alb-origin` → press **`Create origin`**.
2. Switch to the **`Behaviors`** tab (next to the *Origins* tab) → press the **`Create behavior`** button:
   -  **Path pattern**: Fill in `/api/*` correctly
   -  **Origin and origin groups**: Select **`project-f-alb-origin`**.
   -  **Viewer protocol policy**: Select **`Redirect HTTP to HTTPS`**.
   -  **Allowed HTTP methods**: Select **`GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE`** *(to fully support REST API operations)*.
   - In section **Cache key and origin requests**:
     - Select **`Cache policy and origin request policy (recommended)`**.
     - **Cache policy**: Select **`CachingDisabled`** *(absolutely do not cache dynamic data of API)*.
     -  **Origin request policy**: Select **`AllViewerExceptHostHeader`** *(to fully forward the `Authorization: Bearer ...` header and query string to Spring Boot)*.
3. Press the **`Create behavior`** button.
4. Go back to the **`General`** tab of CloudFront Distribution, copy **`Distribution ID`** (for example: `E2LJYITZ24MT4R`) and **`Distribution domain name`** (for example: `https://d1tfb39o1ucbfq.cloudfront.net`).

![Create Behavior /api/* that forwards to ALB Origin with CachingDisabled and AllViewerExceptHostHeader ](/images/5-Workshop/5.4-Deploy-Project-F/19-cloudfront-api-behavior.png)
*(Figure 5.4.19: Behavior configuration `/api/*` points to `project-f-alb-origin` with `CachingDisabled` and `AllViewerExceptHostHeader`)*

---

## Step 4: Fill in the variable in Fork GitHub and press `Run workflow` to Deploy automatically

Now the entire AWS infrastructure is ready! You open the GitHub page **your Fork** (`https://github.com/<github-username-cua-ban>/Project-F`) to activate the CI/CD stream automatically:

1. Go to tab **`Settings` → `Secrets and variables` → `Actions`**:
   - At tab **`Secrets`**: Check if there is secret **`AWS_ROLE_ARN`** (ARN of role OIDC you created in section `5.2 - Bước 6`, or 2 secrets `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`).
   - At tab **`Variables`**: Fill in the exact names of the resources you just created into the 7 variables:
     - `S3_FRONTEND_BUCKET`: `project-f-fcode-web-<ten-ban>`
     -  `CLOUDFRONT_DISTRIBUTION_ID`: Distribution code ID of CloudFront (for example: `E2LJYITZ24MT4R`)
     - `ECR_BACKEND_REPOSITORY`: `project-f-backend`
     - `ECS_CLUSTER`: `project-f-cluster`
     - `ECS_SERVICE`: `project-f-backend-service`
     - `ECS_TASK_DEFINITION_FAMILY`: `project-f-backend-task`
     - `ECS_CONTAINER_NAME`: `backend`
2. On the menu bar of Fork GitHub, click on the **`Actions`** tab:
   - In the left column, select workflow **`Deploy to AWS (S3/CloudFront & ECS Fargate)`**.
   - Click the **`Run workflow`** button in the right corner → keep ticking both boxes **`Deploy Frontend to S3 & CloudFront`** and **`Build & Deploy Backend to ECR & ECS Fargate`** → press the green button **`Run workflow`**.
3. After about 3–5 minutes, both jobs **`Deploy Frontend (S3 + CloudFront)`** and **`Deploy Backend (ECR + ECS Fargate)`** will show a completed green tick!

![Activate Run workflow on the Actions tab of Fork GitHub ](/images/5-Workshop/5.4-Deploy-Project-F/20-github-actions-run-workflow-success.png)
*(Figure 5.4.20: Open tab `Actions` on Fork GitHub, click `Run workflow` and watch both Frontend & Backend jobs deploy successfully)*

[Deploy workflow](https://github.com/kazetani-SE/Project-F/blob/main/.github/workflows/deploy.yaml) · [AWS OAC guide](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
