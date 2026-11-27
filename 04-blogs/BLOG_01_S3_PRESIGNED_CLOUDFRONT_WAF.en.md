# [Blog 01] Zero-Bandwidth File Uploads & Secure Unified Edge Delivery with Amazon S3 Pre-signed URLs, CloudFront OAC & AWS WAF

> **Published Channel**: [AWS Study Group — First Cloud AI Journey](https://www.facebook.com/groups/awsstudygroupfcj)  
> **Facebook Post URL**: `<Insert published AWS Study Group post link here>`

---

## 1. The Bottleneck: Why Proxying Large Uploads Through Application Containers Fails

In media-heavy applications like **Project F** — where university event organizers upload `15 MB` financial receipts and `50 MB` design assets — streaming multipart files through `Browser -> ALB -> Spring Boot Fargate -> S3` creates three expensive problems:
1. **Double Bandwidth & Higher ALB LCU Charges**: Every megabyte traverses the network twice.
2. **Heap Exhaustion (`OutOfMemoryError`)**: Ten concurrent `50 MB` uploads can easily crash a cost-optimized `1 GB RAM` container.
3. **Security Trade-offs**: Opening S3 buckets publicly to avoid backend proxying exposes sensitive club financial records.

---

## 2. Cloud-Native Solution: Pre-signed URLs + Unified CloudFront OAC + Tuned AWS WAF

### 2.1. Offloading 100% of File I/O with S3 Pre-signed URLs & Gateway Endpoints
Instead of handling binary streams, Spring Boot validates user RBAC permissions, file size limits, and MIME whitelists, then generates a 10-minute **AWS Signature v4 Pre-signed PUT URL** using `S3Presigner`:

```java
PutObjectRequest objectRequest = PutObjectRequest.builder()
        .bucket(bucketName)
        .key(objectKey)
        .contentType(mimeType)
        .build();

PutObjectPresignRequest presignRequest = PutObjectPresignRequest.builder()
        .signatureDuration(Duration.ofMinutes(10))
        .putObjectRequest(objectRequest)
        .build();
```

The React client uploads the binary stream directly to a strictly private S3 bucket (`BlockPublicAccess = true`), while container-to-S3 API calls stay on the AWS private backbone via a free **S3 Gateway VPC Endpoint**.

### 2.2. Unifying SPA & API Under CloudFront OAC + Origin-Locked AWS WAF
- **Default Behavior (`/*`)**: Serves the React 19 SPA privately from `project-f-fcode-web` via **Origin Access Control (OAC)** paired with a lightweight **CloudFront Function** for SPA route rewriting.
- **API Behavior (`/api/*`)**: Routes REST calls to the ALB, whose Security Group (`alb-sg`) accepts traffic exclusively from the **CloudFront Managed Prefix List (`pl-31a34658`)** — preventing direct-to-ALB bypass attacks.
- **Production WAF Tuning**: Alongside a `2,000 req/5m/IP` rate limit and `AWSManagedRulesSQLiRuleSet`, we overrode `SizeRestrictions_BODY` in `CommonRuleSet` to `Count` so legitimate batch survey JSON imports never trigger false-positive `403` blocks.

---

## 3. Measured Impact
- **Zero upload payload traversing ECS Fargate**, allowing a lean `0.25 vCPU / 1 GB RAM` container to run reliably under `< 55%` memory utilization.
- Paired with **S3 Lifecycle Policies** (`Standard -> Standard-IA` at 30 days, `Glacier` at 90 days), archival storage costs drop by up to **80%** across completed event seasons.
