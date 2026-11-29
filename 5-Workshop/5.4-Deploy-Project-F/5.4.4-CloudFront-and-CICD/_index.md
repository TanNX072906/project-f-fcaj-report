---
title: "CloudFront, WAF, and GitHub Actions CI/CD"
weight: 4
chapter: false
pre: "<b>5.4.4. </b>"
---

In the final step of the deployment, we will create the **AWS WAF** edge protection layer, set up a **Amazon CloudFront** distribution network that unifies both the S3 (`Default (*)`) and Backend ALB (`/api/*`) interfaces under a single HTTPS domain, and then press **`Run workflow`** on the GitHub Fork to automatically push the entire application to AWS.

---

## Step 1: Create CloudFront Function (`project-f-spa-rewrite`) for React SPA routing

When the user clicks to reload the page at a deep path like `/events` or `/members`, S3 does not have a physical file named `/events`. Instead of using *Custom Error Pages 403/404 * (which would corrupt the error code JSON of API `/api/*`), we use a lightweight **CloudFront Function** to convert the interface paths to `/index.html`:

1. On the **AWS Console** search bar, type **`CloudFront`** and open the **Amazon CloudFront** service.

![Search and open CloudFront service ](/images/5-Workshop/5.4-deploy/4.4.2.1-cf-search.png)

2. In the left menu, select **`Functions`** → press the **`Create function`** button:
   -  **Name**: Enter `project-f-spa-rewrite`
   -  **Runtime**: Select **`cloudfront-js-2.0`**.
   - Press **`Create function`**.

![Select Functions in the left menu and click Create function](/images/5-Workshop/5.4-deploy/4.4.2.2-cf-functions-create.png)

![Successfully created new CloudFront Function project-f-spa-rewrite](/images/5-Workshop/5.4-deploy/4.4.2.3-cf-function-created.png)

3. On the **`Build`** tab, delete the sample code in box **Function code** and paste the code below, then click the **`Save changes`** button:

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

![Paste the project-f-spa-rewrite source code and click Save changes](/images/5-Workshop/5.4-deploy/4.4.2.4-cf-function-code-saved.png)

4. Switch to the **`Publish`** tab (located right next to the *Test* tab) and click the **`Publish function`** button.

![Switch to the Publish tab and click Publish function](/images/5-Workshop/5.4-deploy/4.4.2.5-cf-function-publish.png)

---

## Step 2: Create CloudFront Distribution with 2 Origins (S3 Web + ALB API)

###  2.1. Create Distribution connecting the first Origin (S3 Frontend via OAC)

1. In the left menu of **CloudFront**, select **`Distributions`** → press the **`Create distribution`** button.

![Select Distributions and click Create distribution](/images/5-Workshop/5.4-deploy/4.4.2.6-cf-distributions-create.png)

2.  **Step 1 — Choose a plan**: Select **`Pay as you go`** → press **`Next`**.

![Choose the Pay as you go package on CloudFront ](/images/5-Workshop/5.4-deploy/4.4.2.7-cf-choose-plan.jpg)

3. **Step 2 — Get started**:
   -  **Distribution name**: Enter `project-f-cloudfront`
   - **Description - *optional***: Enter `Project F CloudFront Distribution`
   -  **Distribution type**: Hold **`Single website configuration`** → press **`Next`**.

![Enter the Distribution name as project-f-cloudfront and click Next](/images/5-Workshop/5.4-deploy/4.4.2.8-cf-get-started.png)

4. **Step 3 — Specify origin**:
   -  **Origin type**: Select **`Amazon S3`**.
   - **S3 origin**: Click `Browse S3` to select **`project-f-fcode-web-<ten-ban>.s3.ap-southeast-1.amazonaws.com`** web interface bucket.

![Select Origin type as Amazon S3 and point to the S3 Frontend bucket](/images/5-Workshop/5.4-deploy/4.4.2.9-cf-specify-origin.png)

   -  **Settings**: Keep **`Allow private S3 bucket access to CloudFront - Recommended`** checked (CloudFront automatically creates OAC and updates S3 Bucket Policy), keep **`Use recommended origin settings`** and **`Use recommended cache settings tailored to serving S3 content`** → press **`Next`**.

![Keep the default Settings configuration for S3 Origin and click Next](/images/5-Workshop/5.4-deploy/4.4.2.10-cf-origin-settings.png)

5. **Step 4 — Enable security**:
   - Temporarily select **`Do not enable security protections`** *(we will create `project-f-waf` and attach it directly to this Distribution in Step 3)* → click **`Next`**.

![Temporarily select Do not enable security protections and click Next](/images/5-Workshop/5.4-deploy/4.4.2.11-cf-enable-security.png)

6. **Step 5 — Review and create**:
   - Check the information again and press **`Create distribution`**.

![Check the information in Review and create and click Create distribution](/images/5-Workshop/5.4-deploy/4.4.2.12-cf-review-create.png)

   - After creating, go to the **`General` → `Settings` → `Edit`** tab and set **Default root object** to `index.html`; and go to tab ** `Behaviors` → `Default (*)` → `Edit` → `Function associations` → `Viewer request` ** attach the function ** `project-f-spa-rewrite` ** published in Step 1.

![CloudFront distribution domain and the current Default root object field](../../../images/5-Workshop/5.4-Deploy-Project-F/17-create-cloudfront-distribution.png)

*The Default root object field in the image is showing `-`; Need to compare the actual configuration and SPA rewrite when verifying the index.html setting step.*

###  2.2. Update Bucket Policy for S3 Frontend (`project-f-fcode-web-<ten-ban>`)

1. Immediately after pressing `Create distribution`, a blue notification bar appears at the top of the page with the button **`Copy policy`** *(The S3 bucket policy needs to be updated)*. You press the **`Copy policy`** button.
2. Open service **Amazon S3** → click on interface bucket **`project-f-fcode-web-<ten-ban>`** → select tab **`Permissions`** → in section **Bucket policy** click **`Edit`** → paste the JSON segment you just copied and click **`Save changes`**.

![Select the project-f-fcode-web frontend bucket](../../../images/5-Workshop/5.4-Deploy-Project-F/18a-s3-frontend-bucket.png)

![Frontend S3 bucket policy restricted to the CloudFront distribution](../../../images/5-Workshop/5.4-Deploy-Project-F/18-s3-frontend-oac-bucket-policy.png)
*(Figure 5.4.18: Copy policy OAC from CloudFront and paste it into `Permissions → Bucket policy` of bucket `project-f-fcode-web-<ten-ban>`)*

###  2.3. Add a second Origin (`project-f-alb`) and Behavior `/api/*`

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

![The API path, ALB origin, HTTPS redirect, and allowed HTTP methods](../../../images/5-Workshop/5.4-Deploy-Project-F/19-cloudfront-api-behavior.png)

![S3 frontend and load balancer origins in CloudFront](../../../images/5-Workshop/5.4-Deploy-Project-F/17c-cloudfront-origins.png)

![API and frontend behaviors with separate cache policies](../../../images/5-Workshop/5.4-Deploy-Project-F/17d-cloudfront-behaviors.png)

![CachingDisabled and AllViewerExceptHostHeader for the API behavior](../../../images/5-Workshop/5.4-Deploy-Project-F/19b-cloudfront-api-cache-policy.png)

![No function associations on the API behavior](../../../images/5-Workshop/5.4-Deploy-Project-F/19c-cloudfront-api-no-function.png)

*No association in the image is of behavior API. Check SPA rewrite on Default frontend behavior, do not infer missing rewrite from this API image.*
*(Figure 5.4.19: Behavior configuration `/api/*` points to `project-f-alb-origin` with `CachingDisabled` and `AllViewerExceptHostHeader`)*

---

## Step 3: Create AWS WAF Protection pack / Web ACL (`project-f-waf`) attached to CloudFront

1. On the **AWS Management Console** search bar, type **`WAF`** and open the **WAF & Shield** service.

![Search and open WAF & Shield service](/images/5-Workshop/5.4-deploy/4.4.1.1-waf-search.png)

2. In the left menu, select **`Protection packs (web ACLs)`** → in box **Region scope**, select **`CloudFront (Global)`** → press the **`Create protection pack (web ACL)`** button.

![Select Protection packs (web ACLs), Region scope CloudFront (Global) and click Create protection pack](/images/5-Workshop/5.4-deploy/4.4.1.2-waf-protection-packs.png)

3. In section **Tell us about your app**:
   -  **App category**: Select **`Other`** (or **`Education`**).
   -  **App focus**: Select **`Both API and web`** (because Project F serves both React SPA and REST API `/api/*`).

![Fill in the Tell us about your app section on AWS WAF ](/images/5-Workshop/5.4-deploy/4.4.1.3-waf-tell-us-about-app.png)

4. In section **Select resources to protect**: Click **`Add resources` → `CloudFront distributions`** and select **CloudFront Distribution** just created in Step 2 *(or click `Skip for now` and then attach it later in the Security tab of CloudFront)*.

![Select CloudFront Distribution in Select resources to protect](/images/5-Workshop/5.4-deploy/4.4.1.4-waf-skip-resources.png)

5. In section **Choose initial protections** and **Name and describe**:
   - Select **`Build your own pack`** (or choose the standard package and then customize) and add:
     - **Rate-based rule**: `RateLimit2000Per5Min` (`2000` requests / `5 minutes`, Action: `Block`).
     -  **AWS Managed Rule Groups**: `Amazon IP reputation list`, `Common rule set` *(go to Edit, move `SizeRestrictions_BODY` to `Override to Count`)*, `Known bad inputs`, and `SQL database`.
   -  **Name and describe**: Name **`project-f-waf`** → press **`Create protection pack (web ACL)`**.

![CloudFront Security shows project-f-waf enabled](../../../images/5-Workshop/5.4-Deploy-Project-F/17b-cloudfront-waf-enabled.png)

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

![Successful GitHub Actions run with both frontend and backend deployment jobs](../../../images/5-Workshop/5.4-Deploy-Project-F/20-github-actions-run-workflow-success.png)

*Run #10, main branch, commit `0be7025` has Success status; The time in the photo is 6 minutes 49 seconds. Alarm Node.js is still displayed but does not trigger failure.*
*(Figure 5.4.20: Open tab `Actions` on Fork GitHub, click `Run workflow` and watch both Frontend & Backend jobs deploy successfully)*

---

## Step 5 (Production Options): Verify the sending domain and apply for Amazon SES Production Access

After having an actual working CloudFront host link (`https://<distribution-domain>.cloudfront.net`), if you want the system to send emails to any member without first verifying each recipient address like in Sandbox mode, perform the following steps in Region **`Asia Pacific (Singapore) ap-southeast-1`**:

![SES setup page with Verify sending domain and Request production access](../../../images/5-Workshop/5.4-deploy/4.2.4.6-ses-production-access.png)
*(Image 5.4.21: Page `Get set up` on Amazon SES with two entries `Verify sending domain` and `Request production access`)*

###  5.1. Verify sending domain name (Sending Domain)
1. **Domain preparation:** Make sure you own a domain (or subdomain) and have permission to edit the public DNS record (on Route 53, Cloudflare, or the domain provider).
2. **Create Domain Identity on SES:**
   - In the menu on the left of **Amazon SES**, select **`Get set up`** → in section **Verify sending domain**, click **`Create identity`** (or go to **`Identities` → `Create identity`**).
   -  **Identity type**: Select **`Domain`**.
   -  **Domain**: Enter your mailing domain (for example, `mail.example.com`).
   - In section **Advanced DKIM settings**:
     - Select **`Easy DKIM`** and **DKIM signing key length**: **`RSA_2048_BIT`**.
     - **Publish DNS records to Route53**:
       > **Note:** Only select **`Enabled`** if your domain name is being managed on **Amazon Route 53** (SES will automatically push 3 `CNAME` records into the Hosted Zone). If you register/manage DNS with another provider (Cloudflare, Namecheap, GoDaddy, TenTen...), **no need to check** this box — keep the default and add records manually in step 3.
     -  **DKIM signatures**: Keep **`Enabled`** selected.
   - Press **`Create identity`**.
3. **Obtain and configure DNS Records (DKIM):**
   - After creating (or from the menu on the left of **`Configuration` → `Identities`** and then click on the newly created domain name), select the **`Authentication`** tab.
   - Scroll down to the **DomainKeys Identified Mail (DKIM)** section and expand the **`Publish DNS records`** section.
   - In the table displaying **3 `CNAME`** records (including columns `Type`, `Name`, `Value`), click the copy icon in each line or click **`Download .csv record set`** to download the entire list of records.
   - Open the domain's DNS manager (Public Hosted Zone on Route 53, Cloudflare, or the domain registrar's admin page) and create **3 `CNAME`** records corresponding to `Name` (`<token>._domainkey.<domain>`) and `Value` (`<token>.dkim.amazonses.com`). *(Note: If using Cloudflare, turn off Proxy and set to **`DNS only`** — gray cloud icon).*
4. **Successful DNS verification test:**
   - Return to the Domain Identity details page on **Amazon SES** (click the refresh button in the upper right corner if necessary).
   - After DNS finishes syncing (usually takes a few minutes, up to 72 hours according to AWS), check:
     - In frame **Summary**: item **Identity status** displays the green check mark **`Verified`** and button **`Send test email`** in the upper right corner is ready.
     - At tab **`Authentication`**: section **DKIM configuration** changes from `Pending` to **`Successful`**.
   - *(Reference: [Instructions for verifying domain names of AWS ](https://docs.aws.amazon.com/ses/latest/dg/creating-identities.html))*

###  5.2. Submit a Production Access authorization request
1. **Open Production Access application form:**
   - In the menu on the left of **Amazon SES**, select **`Get set up`** (or **`Account dashboard` → `View Get set up page`**) → in section **Request production access**, click **`Request production access`**.
2. **Fill in usage information:**
   -  **Mail type**: Select **`Transactional`** (used for account-level email and password reset of Project F).
   -  **Website URL**: Paste exactly the **CloudFront HTTPS** (`https://<distribution-domain>.cloudfront.net`) host link you just deployed in Step 4 (or custom domain of CLB).
   -  **Use case description**: Briefly describe the purpose of sending transactional emails to CLB members and how you handle bounces (*bounces*) / complaints (*complaints*).
   -  **Contact language** & **Additional contacts**: Select contact language and enter email with regular followers.
3. **Confirm and submit request:**
   - Check to confirm compliance with the mailing terms of AWS → press **`Submit request`**. *(Reference: [Instructions for applying for Production Access of AWS ](https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html))*
4. **Update and test after approval:**
   - When AWS approves (the account status in the same Region `ap-southeast-1` changes from `Sandbox` to **`Production`**), update the `AWS_SES_FROM_EMAIL` environment variable in ECS Task Definition to the address belonging to the verified domain (for example, `no-reply@mail.example.com`).
   - Send a test email to any unverified address in SES to confirm the sending flow works properly.

[Workflow file deploy.yaml ](https://github.com/kazetani-SE/Project-F/blob/main/.github/workflows/deploy.yaml) · [Document AWS about CloudFront OAC ](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
