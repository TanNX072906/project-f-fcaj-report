---
title: "Blog 4: Uploading Files Directly to S3 with Pre-signed URLs — What Does the Backend Still Do?"
date: 2026-11-28
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
---

# Uploading Files Directly to S3 with Pre-signed URLs: What Does the Backend Still Do?

While designing document storage for **Project F — a student club event management system**, I came across a familiar question: does every file need to pass through Spring Boot before reaching S3?

The application handles planning documents, receipt images, and event media. If the backend mainly receives a file and forwards it to storage, there is another approach worth exploring: let the browser upload directly to **Amazon S3**, while the backend manages permissions and business rules.

This article explains that design and the considerations involved in using **S3 Pre-signed URLs**. Confirmation, content validation, and cleanup are described as design requirements; the article does not claim that every step has already been implemented or benchmarked in a deployed system.

> 📌 **Original post link:** [View the post on AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj) *(Note: The article is published in the internal First Cloud AI Journey community group)*

![Screenshot of the post published in the Group](../images/3-blogs/blog3/blog3-post.png)

---

### 1. Why Consider Direct Uploads to S3?

The most straightforward flow is:

```text
Frontend → Backend receives the file → Amazon S3
```

This remains suitable when the backend needs to process data as it receives it. However, when the main task is storage, we can separate binary file transfer from the business API:

```text
Frontend requests a URL from the Backend
    → Frontend uploads directly to S3
    → Backend confirms the upload and saves document information
```

The backend no longer receives the entire file body in this direct-upload flow. In exchange, the application must explicitly manage upload permissions, URL expiration, and the file's state after upload. This is an architectural choice to evaluate against actual requirements, not evidence that every system will automatically become faster or cheaper.

---

### 2. Placing the Upload Flow in Project F's Context

![S3 presigned upload flow: the browser requests a URL from EC2, uploads directly to S3, confirms the file, and stores metadata in RDS](../images/4-blogs/blog3/s3-presigned-upload-flow.png)

*A dedicated illustration for this blog, numbered to match the seven steps below. EC2 is used as an example host for the Spring Boot backend; this is not Project F's overall deployment diagram. With a backend running on ECS Fargate, the direct-upload principle remains similar, but the application uses an IAM Task Role instead of an EC2 Instance Profile.*

The components relevant to uploads are:

| Component | Role in the Flow |
| :--- | :--- |
| **Frontend / Browser** | Selects a file, requests upload permission, transfers the file, and displays the result. |
| **Amazon EC2 — Spring Boot (illustrated example)** | Runs the backend that checks permissions, creates object keys, signs URLs, and handles confirmation. |
| **IAM Role / EC2 Instance Profile** | Grants appropriate AWS permissions to the illustrated EC2 backend without hardcoded access keys. |
| **Amazon S3 — Application files** | Receives and stores file contents in a private bucket. |
| **Amazon RDS for PostgreSQL** | Stores metadata and relationships between files and documents, receipts, or events. |

**CloudFront and the frontend bucket** deliver the user interface. They are not services that the backend contacts to “request a presigned URL.” URL signing happens in the backend through the AWS SDK, using the application's credentials and permissions.

---

### 3. What Happens During an Upload?

A presigned URL authorizes a specific operation on an S3 object for a limited period. For example, the backend signs a URL for `PutObject`, and the frontend sends the file using HTTP `PUT`. The browser does not need to hold an AWS Access Key or Secret Key.

The main flow can be divided into seven steps:

| Step | Action | Purpose |
| :--- | :--- | :--- |
| **1** | The frontend requests a URL with file information and event context. | The backend checks whether the user may add a file to that event. |
| **2** | The backend creates an object key and returns a signed URL. | Establishes the storage location and time-limited upload authorization. A `PENDING` upload session can be recorded before returning the URL. |
| **3** | The frontend uploads directly to S3 using `PUT`. | The file body does not pass through the backend for forwarding. |
| **4** | After a successful PUT, the frontend calls a confirmation API. | Tells the application which upload has completed. |
| **5** | The backend looks up the session and checks the object using `HeadObject`. | Compares existence, size, and metadata with the expected information. |
| **6** | The backend saves a document reference in RDS if the checks pass. | Associates the object key with the correct business record. |
| **7** | The backend returns the result to the frontend. | Displays acceptance or the next processing step. |

The original filename can be stored separately for display. The backend should generate object keys rather than depend on user-chosen filenames, for example:

```text
pending-uploads/{eventId}/{uploadId}/document.pdf
```

This path is a design example, not a requirement to use that exact structure. The confirmation API should also tolerate repeated calls without creating two documents for the same upload.

---

### 4. What Remains the Backend's Responsibility?

#### 4.1. Authorizing the Request Before Signing a URL

The backend determines who is uploading, which event owns the file, and whether that event still allows changes. Checking the declared type and size helps reject invalid requests early, but does not prove that the uploaded file actually matches those declarations.

#### 4.2. Distinguishing “Uploaded” from “Document Saved”

A user may successfully upload a file and close the tab before confirmation. The object exists in S3, but no business document references it. The application therefore needs to reconcile expired sessions and clean up unused files.

If format validation or malware scanning is required, a `PROCESSING` state should precede availability. `HeadObject` retrieves metadata; it does not inspect the complete file contents or establish that the file is safe.

#### 4.3. Protecting the URL and the Accepted File

A presigned URL is **not single-use by default**. It can be reused while valid, and its effective lifetime is also limited by the credentials used to sign it. Avoid sharing the URL unnecessarily or writing the complete URL to logs.

Updating a database record to `READY` does not automatically invalidate an existing upload URL. If the accepted file must remain unchanged, the design needs to pin a specific object version or move the accepted copy to a location that the old URL cannot overwrite.

#### 4.4. Authorizing Downloads Separately

Permission to upload a receipt does not imply permission to read every receipt in the system. The backend must still authorize access to the specific document before issuing a download URL.

---

### 5. A Checklist for Student Projects

1. **Keep the bucket private:** Retain S3 Block Public Access and grant necessary permissions to the backend's IAM role.
2. **Let the backend manage object keys:** Associate each upload with its user and business context.
3. **Choose an appropriate URL lifetime:** Send the correct HTTP method and any headers required by the signed request.
4. **Configure browser CORS:** Allow only the necessary origins, methods, and headers. CORS does not replace authorization.
5. **Confirm after upload:** Check the actual object rather than relying exclusively on the frontend's success message.
6. **Define the file lifecycle:** Handle repeated confirmation and abandoned uploads; separate temporary files from active documents before applying cleanup rules.

Three useful scenarios to test are closing the tab after upload, calling confirmation twice, and reusing an old upload URL. These reveal more about the document lifecycle than testing only one successful upload.

---

### 6. What I Took Away

**Presigned URLs change the path taken by a file; access control and acceptance remain the application's responsibility.**

For Project F's document requirements, the useful lesson goes beyond calling an SDK to obtain a URL. It is about designing the complete path from file selection to association with the correct document. The same reasoning can help with CV uploads, assignments, application documents, or receipt images.

Do you use frontend confirmation APIs or S3 events for post-upload processing? How do you handle files that were uploaded successfully but then abandoned by the user?

---

### References

- [AWS — Uploading objects with presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html)
- [AWS — Download and upload objects with presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)
- [AWS — HeadObject API](https://docs.aws.amazon.com/AmazonS3/latest/API/API_HeadObject.html)
- [AWS — Configuring cross-origin resource sharing (CORS)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/enabling-cors-examples.html)
- [AWS — IAM roles for Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html)
- [AWS — Amazon ECS task IAM role](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-iam-roles.html)

#AWS #AWSStudyGroup #AmazonS3 #PresignedURL #SpringBoot #CloudSecurity
