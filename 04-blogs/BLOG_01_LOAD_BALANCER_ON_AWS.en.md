---
title: "Blog 1: The Journey of Deploying a System to AWS — From HTTP, Domainless HTTPS to 3 Ways of Building a Load Balancer"
date: 2026-11-29
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

# The Journey of Deploying a System to AWS: From HTTP, Domainless HTTPS to 3 Ways of Building a Load Balancer

I have a small system consisting of a frontend (FE) and a backend (BE). This post recounts my journey of bringing it onto AWS: from a version running on plain HTTP, to enabling HTTPS without spending a dime on buying a domain, and then tinkering through 3 ways of building a Load Balancer to handle traffic across multiple servers. Fixing things as I hit them, patching whatever broke along the way.

> 📌 **Original post link:** [View post on AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj) *(Note: The post is published in the internal First Cloud AI Journey community group)*

![Screenshot of the post published in the Group](../images/4-blogs/blog1/blog1-post.png)

---

### 1. Phase 1: Just Get It Running First (S3 + EC2 over Plain HTTP)

For the first version, I did it in the simplest way possible: built the FE into static files and threw them onto **Amazon S3**, enabling the *Static website hosting* feature so it emitted an HTTP link. On the BE side, I spun up an **EC2** instance in a VPC, opened port `8080` in the Security Group, and configured the FE to call straight into `http://<IP-EC2>:8080`.

Everything ran smoothly because both ends were HTTP. However, showing it off or using it for real felt a bit awkward: the browser slapped a bright red **Not Secure** label right on the address bar, not to mention many modern browser features (like clipboard copy, camera, geolocation...) flat-out block execution if the page doesn't have HTTPS.

---

### 2. Phase 2: Enabling HTTPS Without Buying a Domain Using CloudFront

To get HTTPS on AWS using a free certificate (ACM), you are required to have a custom domain to verify ownership. While I didn't want to buy a domain yet, I remembered that **Amazon CloudFront** provides a built-in `dxxxx.cloudfront.net` domain that supports HTTPS by default.

So I immediately set up 1 CloudFront Distribution to handle both FE and BE:
- **Origin 1 (S3):** Turned off static website hosting, locked down the public bucket, and only allowed CloudFront to read via **Origin Access Control (OAC)**.
- **Origin 2 (EC2):** Pointed to the EC2's Public DNS on port `8080` (HTTP protocol).
- **Routing (Behaviors):** Any request matching `/api/*` was forwarded to EC2 with caching disabled (`CachingDisabled`); everything else (`Default *`) went to S3 to fetch the UI.

The result was super clean: both the web app and the API shared a single `https://dxxxx.cloudfront.net` domain, and the website got its green padlock.

---

### 3. Phase 3: Experimenting with 3 Ways to Build a Load Balancer for the Backend

Later on, I wanted to scale the BE up to 2 EC2 instances to balance traffic and have redundancy in case one died. The problem now was: CloudFront can only point to one fixed entry point (Origin) for `/api/*`, so how do I distribute requests evenly across 2 EC2 instances?

I tried 3 approaches one after another, from a client-side "band-aid" to using AWS's managed service.

#### Approach 1: Load Balancing via Frontend Code (Client-Side Round-Robin)
The first idea that popped into my head was: why spin up an extra load-balancing server and waste money when I can just dump the URL list of both BE instances into the FE's `.env` file and write a round-robin function to call each one in turn.

But as soon as I started implementing it, I ran straight into 3 issues:
1. For the FE (running on HTTPS) to call the 2 new EC2 instances, I would have to create 2 more CloudFront distributions to wrap HTTPS around each of them — both clunky and exposing the entire list of BE endpoints in the client code.
2. The browser hit **CORS** issues again because of cross-domain calls.
3. Most annoyingly, if one EC2 instance died unexpectedly, the FE had no idea and would cheerfully send 50% of user requests straight into that dead server.

I scrapped this idea in a heartbeat.

![Approach 1: Direct Load Balancing on Frontend (Client-Side Round-Robin)](../images/4-blogs/blog1/image1.jpg)

#### Approach 2: Self-Hosting Nginx as a Reverse Proxy / Load Balancer on EC2
Abandoning client-side load balancing, I moved traffic routing back to the BE tier. I spun up an extra small EC2 instance running **Nginx** as an intermediary gateway; CloudFront would point `/api/*` solely to this Nginx instance, and Nginx would then distribute traffic to the 2 BE instances sitting in the inner subnet.

The Nginx configuration I wrote was quite concise:

```nginx
upstream backend {
    server 10.0.1.10:8080 max_fails=2 fail_timeout=10s;
    server 10.0.2.20:8080 max_fails=2 fail_timeout=10s;
}

server {
    listen 80;
    location / {
        proxy_pass http://backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $http_x_forwarded_proto;
        proxy_next_upstream error timeout http_502 http_503;
    }
}
```

Testing with Nginx 1.24 showed it ran very smoothly: I abruptly shut down one BE instance, fired 10 continuous requests, and still got `200` responses consistently; after turning it back on and waiting 10 seconds (`fail_timeout`), that node automatically rejoined the rotation, and original headers like `X-Forwarded-Proto` were preserved.

![Approach 2: Self-Hosted EC2 Running Nginx as Reverse Proxy / Load Balancer](../images/4-blogs/blog1/image2.jpg)

After using it for a while, I realized this setup still had drawbacks:
- **Passive health checks:** The open-source version of Nginx only knows a node is dead when an actual user request hits it and fails, rather than proactively pinging beforehand to avoid it.
- **Single Point of Failure (SPOF):** The entire system relies on a single Nginx EC2 instance. If it hangs or gets overloaded, the whole system goes down with it, not to mention having to handle OS patching and configuration maintenance myself.

#### Approach 3: Switching to AWS Application Load Balancer (ALB)
To thoroughly solve the two weaknesses of self-hosted Nginx, I decided to replace the Nginx EC2 instance with **AWS Application Load Balancer (ALB)**. Moving to ALB took a huge load off my mind:
- **Active health checks:** ALB automatically pings the `/health` endpoint of each BE instance periodically. Any instance that responds slowly or errors out is immediately removed from the rotation before users even notice.
- **Managed & Multi-AZ:** AWS manages it automatically, distributes the ALB across multiple Availability Zones (AZs), and scales it automatically with traffic—no more worrying about a single intermediary server crashing.
- **Tighter security:** The Security Group of the 2 BE EC2 instances only needs to open port `8080` exclusively to the ALB's Security Group (`sg-alb`), blocking all direct external access.

![Approach 3: Using AWS Application Load Balancer (ALB) Combined with CloudFront](../images/4-blogs/blog1/image3.jpg)

---

### 4. 6-Step Checklist to Rebuild the Standard Architecture (CloudFront + S3 + ALB)

If you want to rebuild this final architecture yourself (assuming the BE runs on port `8080` and has a `/health` endpoint returning `200` without auth), here is the checklist of steps I followed to avoid minor pitfalls:

1. **Security Group:** Create `sg-alb` opening port `80` to `0.0.0.0/0`; create `sg-ec2` opening port `8080` with the Source specified as `sg-alb`.
2. **EC2 (2 instances):** Launch 2 instances in 2 different AZs, attaching `sg-ec2`. Remember to configure the app to listen on `0.0.0.0:8080` (do not use `127.0.0.1` or ALB won't be able to reach it).
3. **Target Group:** Create a Target Group of type *Instances*, HTTP protocol on port `8080`, health check path `/health` (expecting status `200`), then register the 2 EC2 instances. Seeing *Unused* right after creation is normal.
4. **ALB:** Create an *internet-facing* ALB, select at least 2 AZs along with 2 corresponding public subnets, attach `sg-alb`, and configure an HTTP Listener on port `80` forwarding to the Target Group above. Wait a few minutes for the ALB to become *Active*, and the 2 EC2 instances will turn *Healthy*.
  - *Debugging tips:* If it says *Request timed out*, recheck Security Groups or `0.0.0.0`; *Connection refused* means the app isn't running or is on the wrong port; `401/403/404` means the `/health` path is wrong.
5. **S3 Bucket:** Create a bucket, keep *Block all public access = ON* (do not turn it off). Upload all FE build files.
6. **CloudFront (1 single Distribution):**
  - **Origin 1 (S3):** Point to the S3 bucket, select **Origin Access Control (OAC)**, and remember to click *Copy policy* and paste it back into the S3 Bucket Policy. Set *Default root object* to `index.html`. If using an SPA (React/Vue Router), go to the *Error pages* tab and map `403` and `404` errors to `/index.html` returning status `200` so pressing F5 doesn't break the page.
  - **Origin 2 (ALB):** Point to the ALB's DNS, choose *HTTP only* protocol on port `80` (do not choose HTTPS at this hop since the ALB doesn't have an SSL certificate yet, which easily causes `502/504` errors).
  - **Behaviors:** Create a `/api/*` behavior pointing to the ALB Origin (enable all HTTP methods, Cache policy = `CachingDisabled`, Origin request policy = `AllViewer`), keep the `Default (*)` behavior pointing to S3, and set both to *Redirect HTTP to HTTPS*.
  - *Path note:* CloudFront forwards `/api/xxx` as-is down to the ALB, so configure your BE to listen under the `/api` prefix or use a CloudFront Function to strip `/api`. Verify by opening `https://dxxxx.cloudfront.net/api/health` $\rightarrow$ returning `200` means you're done.

---

### 5. Practical Limitations & Cost Considerations

#### Limitations to Keep in Mind
- **No End-to-End Encryption Yet:** The hop from the user to CloudFront is HTTPS, but the internal hop from CloudFront down to the ALB still travels over HTTP port `80`. To encrypt both hops end-to-end, you still need to buy a domain to request an ACM certificate and attach it to the ALB.
- **Default Domain Name:** The `.cloudfront.net` suffix lacks branding, can occasionally be blocked by certain corporate networks by mistake, and cannot be used to configure sending emails from a custom domain.
- **Database Bottleneck:** Two `t3.micro` instances handle BE code just fine, but when traffic genuinely spikes, the Database will be the very first bottleneck.

#### Cost Estimate (Sydney Region — running 24/7, 730 hours/month)
- **Placing EC2 in Public Subnets (without NAT Gateway):** Costs roughly **~$54/month** (including 2 `t3.micro` EC2 instances ~$19.27, `2×8GB` EBS volumes ~$1.54, fixed ALB ~$18.40 + LCU ~$0.40, and Public IPv4 charges ~$14.60).
- **Placing EC2 in Private Subnets + deploying NAT Gateway:** Jumps to roughly **~$94/month** (the NAT Gateway alone eats up around ~$43/month).
- **Small-capacity S3 and CloudFront:** Fit comfortably within the Free Tier.

> ⚠️ **Resource cleanup note:** Set up an AWS Budget alert beforehand to avoid unexpected charges. When deleting resources, remember to follow the exact order: **Disable then Delete CloudFront $\rightarrow$ Empty then Delete S3 $\rightarrow$ ALB $\rightarrow$ Target Group $\rightarrow$ EC2 $\rightarrow$ Security Group** (delete `sg-ec2` before `sg-alb` since they reference each other).

---

### 6. Summary: Which Approach Should You Choose?

| Option | Pros | Cons | Best For |
| :--- | :--- | :--- | :--- |
| **Approach 1: FE Round-Robin** | Quick and simple, zero extra intermediary server costs. | Exposes endpoint list on the client, hits CORS issues, cannot auto-remove dead nodes. | Testing Client-Side Load Balancing concepts or spinning up a super-fast PoC. |
| **Approach 2: EC2 running Nginx** | Deep configuration control, saves ~$18–20/month in fixed ALB fees. | Easily becomes a Single Point of Failure (SPOF), passive health checks, self-managed server ops. | Dev/staging environments, small student projects, or practicing Linux & Reverse Proxy. |
| **Approach 3: CloudFront + ALB** | Handles traffic well, active health checks, runs Multi-AZ, and unifies FE/BE under 1 HTTPS domain. | Higher monthly maintenance cost, more initial configuration steps. | Capstone/thesis defenses or getting familiar with real-world architectures before Production. |

From a bare-bones HTTP setup at the beginning to standing up a full Multi-AZ cluster with HTTPS, every error encountered was another chance to understand more deeply how browsers enforce security and how a Load Balancer truly protects the system behind it.

---

### References

**Technical Documentation:**
- [Configuring CloudFront Origin Access Control (OAC) for S3](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [Routing Multiple Origins by Path Pattern (`/api/*`) on CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/distribution-web-values-specify.html#DownloadDistValuesPathPattern)
- [Configuring Target Groups & Active Health Checks for ALB](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)
- [Configuring Nginx Reverse Proxy & Upstream Failover](https://nginx.org/en/docs/http/ngx_http_upstream_module.html)

**AWS Pricing References:**
- [AWS Pricing Calculator](https://calculator.aws/)
- [Amazon VPC Pricing (Public IPv4 & NAT Gateway)](https://aws.amazon.com/vpc/pricing/)
- [Elastic Load Balancing Pricing (ALB & LCU)](https://aws.amazon.com/elasticloadbalancing/pricing/)
- [Amazon CloudFront Pricing](https://aws.amazon.com/cloudfront/pricing/)
- [Amazon S3 Pricing](https://aws.amazon.com/s3/pricing/)
- [Amazon EBS Pricing](https://aws.amazon.com/ebs/pricing/)