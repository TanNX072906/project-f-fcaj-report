---
title: "Amazon S3 and Pre-signed URL Configuration"
weight: 1
chapter: false
pre: "<b>5.4.1. </b>"
---

In this step, we will create two **Amazon S3** buckets in the **Singapore (`ap-southeast-1`)** Region:
-  **Bucket 1 (`project-f-fcode-web-<ten-ban>`)**: Contains the static source code of the React SPA interface (will only allow CloudFront to read through OAC in section `5.4.4`).
-  **Bucket 2 (`project-f-fcode-<ten-ban>`)**: Contains business attachments (PDF invoices/photos, planning documents, media publications) uploaded/downloaded directly by the browser via **S3 Pre-signed URL**.

*(Note: S3 bucket names are globally unique, so append your initials or a random number suffix to the bucket names, for example: `project-f-fcode-web-tan01` and `project-f-fcode-tan01`).*

---

## Step 1: Create Two Strictly Private S3 Buckets

1. In the **AWS Management Console** search bar (Region **`Asia Pacific (Singapore) ap-southeast-1`**), type **`S3`** and open **Amazon S3**.
![Search S3](../../../images/5-Workshop/5.4-deploy/4.1.1-s3-search.png)
2. Click the orange **`Create bucket`** button:
- **Bucket type**: Select **`General purpose`**.
   -  **Bucket name**: Enter the name of your web interface bucket (for example: `project-f-fcode-web-<ten-ban>`).
  - **Object Ownership**: Keep the default **`ACLs disabled (recommended)`** (*Bucket owner enforced*).
  - **Block Public Access settings for this bucket**: Keep **`Block all public access`** checked *(do not make the bucket public)*.
  - **Bucket Versioning**: Select **`Disable`**.
  - **Default encryption**: Keep the default **`Server-side encryption with Amazon S3 managed keys (SSE-S3)`**.
  - Scroll to the bottom of the page and click **`Create bucket`**.
  ![Create bucket](../../../images/5-Workshop/5.4-deploy/4.1.2-create-bucket.png)
  ![Bucket configuration-1](../../../images/5-Workshop/5.4-deploy/4.1.2.1-setting-bucket.png)
  ![Bucket configuration-2](../../../images/5-Workshop/5.4-deploy/4.1.2.2-setting-bucket.png)
  ![Bucket configuration-3](../../../images/5-Workshop/5.4-deploy/4.1.2.3-setting-bucket.png)

3. Click **`Create bucket`** one more time and follow the same settings above to create a second bucket for business attachments: **`project-f-fcode-<ten-ban>`**.

![Create 2 S3 Buckets with Block all public access and ACLs disabled](../../../images/5-Workshop/5.4-deploy/4.1.2.4-result.png)
*(Figure 5.4.1: Initialize 2 buckets `project-f-fcode-web-<ten-ban>` and `project-f-fcode-<ten-ban>` with `Block all public access` enabled)*

---

## Step 2: Configure CORS for the Business File Bucket (`project-f-fcode-<ten-ban>`)

In order for the user's browser to execute the command `PUT` to push the file PDF /image directly from the Web interface to bucket `project-f-fcode-<ten-ban>` using **Pre-signed URL**, we need to configure **CORS** on this bucket:

1. In the **General purpose buckets** list, click on the business file bucket name **`project-f-fcode-<ten-ban>`**.
2. Switch to the **`Permissions`** tab → scroll to the bottom to find **Cross-origin resource sharing (CORS)** and click **`Edit`**.
3. Paste the JSON configuration below into the editor and click **`Save changes`**:
   *(Here we use `"https://*.cloudfront.net"` to match the CloudFront domain created in Section `5.4.4`; once you have your exact CloudFront domain, you can replace it with your specific domain)*:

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

![Configure CORS on project-f-fcode bucket to allow browser PUT/GET via Pre-signed URL](../../../images/5-Workshop/5.4-deploy/4.1.3.1-cors.png)
![Configure CORS on project-f-fcode bucket to allow browser PUT/GET via Pre-signed URL](../../../images/5-Workshop/5.4-deploy/4.1.3.2-cors.png)
![Configure CORS on project-f-fcode bucket to allow browser PUT/GET via Pre-signed URL](../../../images/5-Workshop/5.4-deploy/4.1.3.3-cors.png)
*(Figure 5.4.2: Pasting the JSON configuration into `Cross-origin resource sharing (CORS)` on the operational file bucket and clicking `Save changes`)*

---

## Step 3: Set Up an S3 Lifecycle Rule to Automatically Optimize Storage Costs

To automatically transfer invoices and documents from old event seasons to the cheap cold storage layer and automatically clean up unfinished upload sessions, you set up **Lifecycle Rule** on the same bucket as **`project-f-fcode-<ten-ban>`**:

1. In the **`project-f-fcode-<ten-ban>`** bucket interface, switch to the **`Management`** tab.
2. Under **Lifecycle rules**, click **`Create lifecycle rule`**:
  - **Lifecycle rule name**: Enter `project-f-seasonal-storage-tiering`
  - **Choose a rule scope**: Select **`Apply to all objects in the bucket`** → check the confirmation box **`I acknowledge that this rule will apply to all objects in the bucket`**.
  - Under **Lifecycle rule actions**, check both options:
     - **`Transition current versions of objects between storage classes`**:
      - Row 1: Select **`Standard-IA`** and enter **`30`** in *Days after object creation*.
      - Click **`Add transition`** → Row 2: Select **`Glacier Instant Retrieval`** (or *Glacier Flexible Retrieval*) and enter **`90`** in *Days after object creation*.
     - **`Delete expired object delete markers or incomplete multipart uploads`**:
      - Check **`Delete incomplete multipart uploads`** and enter **`7`** days.
3. Click **`Create rule`** to finish.

![Create S3 Lifecycle Rule to transition storage class after 30/90 days and delete incomplete multipart uploads after 7 days](../../../images/5-Workshop/5.4-deploy/4.1.4.1-lifecycle.png)
![Create S3 Lifecycle Rule to transition storage class after 30/90 days and delete incomplete multipart uploads after 7 days](../../../images/5-Workshop/5.4-deploy/4.1.4.2-lifecycle.png)
![Create S3 Lifecycle Rule to transition storage class after 30/90 days and delete incomplete multipart uploads after 7 days](../../../images/5-Workshop/5.4-deploy/4.1.4.3-lifecycle.png)
*(Figure 5.4.3: Configuring the `project-f-seasonal-storage-tiering` Lifecycle Rule in the `Management` tab of the operational file bucket)*

[CORS sample in repo](https://github.com/kazetani-SE/Project-F/blob/main/docs/aws/s3-cors-policy.json) · [Lifecycle sample in repo](https://github.com/kazetani-SE/Project-F/blob/main/docs/aws/s3-lifecycle-rule.json)
