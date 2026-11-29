---
title: "ECR, ALB, and ECS Fargate"
weight: 3
chapter: false
pre: "<b>5.4.3. </b>"
---

With the Database (`5.3.2`), S3 Buckets (`5.4.1`), and Cognito / SES / SSM / IAM Roles (`5.4.2`) in place, we will now create the Docker image repository (**Amazon ECR**), load balancer (**ALB**), and serverless container cluster (**Amazon ECS Fargate**).

---

## Step 1: Create an Amazon ECR Repository (`project-f-backend`)

1. In the **AWS Management Console** search bar (Region **`Asia Pacific (Singapore) ap-southeast-1`**), type **`ECR`** and open **Elastic Container Registry**.
2. In the left navigation menu, under *Private registry*, select **`Repositories`** → click the orange **`Create repository`** button.
3. Under **General settings**:
  - **Repository name**: Enter `project-f-backend`
  - **Image tag mutability**: Keep the default **`Mutable`**.
  - **Encryption settings**: Keep the default **`AES-256`**.
4. Click **`Create repository`**.
5. *(Cost optimization)* Click the newly created **`project-f-backend`** repository → in the left menu select **`Lifecycle Policy`** → click **`Create rule`**:
   - **Rule priority**: `1`
   - **Rule description**: `Remove untagged images after 1 day`
  - **Image status**: Select **`Untagged`**.
  - **Match criteria**: Select **`Days since image created`** → enter **`1`** `Days` → click **`Save`**.
6. Return to the **Repositories** list and copy the **`URI`** of `project-f-backend` (in the format `<ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/project-f-backend`).

![Create ECR Repository project-f-backend and configure Lifecycle Policy](../../../images/5-Workshop/5.4-deploy/4.2.8.1-ecr.png)
![Create ECR Repository project-f-backend and configure Lifecycle Policy](../../../images/5-Workshop/5.4-deploy/4.2.8.2-ecr.png)
![Create ECR Repository project-f-backend and configure Lifecycle Policy](../../../images/5-Workshop/5.4-deploy/4.2.8.3-ecr.png)
![Create ECR Repository project-f-backend and configure Lifecycle Policy](../../../images/5-Workshop/5.4-deploy/4.2.8.4-ecr.png)
![Create ECR Repository project-f-backend and configure Lifecycle Policy](../../../images/5-Workshop/5.4-deploy/4.2.8.5-ecr.png)
![Create ECR Repository project-f-backend and configure Lifecycle Policy](../../../images/5-Workshop/5.4-deploy/4.2.8.6-ecr.png)
*(Figure 5.4.9: Creating the `project-f-backend` private repository on Amazon ECR and saving its URI)*

---

## Step 2: Create a CloudWatch Log Group (`/ecs/project-f-backend`)

So the Fargate container has a log destination from the very first second of startup (and automatically deletes old logs after 7 days to stay within the Free Tier):

1. In the **AWS Console** search bar, type **`CloudWatch`** and open the service.
2. In the left navigation menu, go to **`Logs` → `Log Management`** → click **`Create log group`**:
  - **Log group name**: Enter `/ecs/project-f-backend` exactly.
  - **Retention setting**: Select **`1 week (7 days)`**.
  - **Log class**: Select **`Standard`**.
3. Click **`Create`**.

![Create CloudWatch Log Group /ecs/project-f-backend with 7-day retention](../../../images/5-Workshop/5.4-deploy/4.2.9.1-cloudwatch.png)
![Create CloudWatch Log Group /ecs/project-f-backend with 7-day retention](../../../images/5-Workshop/5.4-deploy/4.2.9.2-cloudwatch.png)
![Create CloudWatch Log Group /ecs/project-f-backend with 7-day retention](../../../images/5-Workshop/5.4-deploy/4.2.9.3-cloudwatch.png)
*(Figure 5.4.10: Creating Log Group `/ecs/project-f-backend` with a retention period of `1 week (7 days)`)*

---

## Step 3: Create a Target Group and Application Load Balancer (`project-f-alb`)

### 3.1. Create an `IP`-Type Target Group (`project-f-backend-ecs`)

1. In the **AWS Console** search bar, type **`Target Groups`** and open **Target Groups**.
2. Click **`Create target group`**.
3. Under **Specify group details**:
   -  **Choose a target type**: Select **`IP addresses`** *(must select `IP addresses` for ECS Fargate `awsvpc`)*.
  - **Target group name**: Enter `project-f-backend-ecs`
  - **Protocol: Port**: Select **`HTTP`** and enter Port **`8080`**.
  - **IP address type**: Select **`IPv4`**.
  - **VPC**: Select **`projectf-vpc`** (created in Section `5.3.1`).
  - **Protocol version**: Keep **`HTTP1`**.
4. Under **Health checks**:
   - **Health check protocol**: `HTTP`
  - **Health check path**: Enter `/api/v3/api-docs` (or `/api/swagger-ui/index.html`).
  - Expand **Advanced health check settings**:
    - **Healthy threshold**: Enter `2`
    - **Unhealthy threshold**: Enter `3`
    - **Timeout**: Enter `5` seconds
    - **Interval**: Enter `15` seconds
    - **Success codes**: Enter `200`
5. Click **`Next`** → on the *Register targets* screen, **do not enter any IP addresses** (ECS Fargate will automatically register the container IPs here) → click **`Next`** and **`Create target group`**.

![Create Target Group project-f-backend-ecs with IP addresses target type and port 8080](../../../images/5-Workshop/5.4-deploy/4.2.10.1-alb.png)
![Create Target Group project-f-backend-ecs with IP addresses target type and port 8080](../../../images/5-Workshop/5.4-deploy/4.2.10.2-alb.png)
![Create Target Group project-f-backend-ecs with IP addresses target type and port 8080](../../../images/5-Workshop/5.4-deploy/4.2.10.3-alb.png)
![Create Target Group project-f-backend-ecs with IP addresses target type and port 8080](../../../images/5-Workshop/5.4-deploy/4.2.10.4-alb.png)
*(Figure 5.4.11: Configuring Target Group `project-f-backend-ecs` with target type `IP addresses`, port `8080`, and health check path `/api/v3/api-docs`)*

### 3.2. Create an Application Load Balancer (`project-f-alb`)

1. In the left navigation menu of **EC2** (under *Load Balancing*), select **`Load Balancers`** → click **`Create load balancer`**.
2. Under the **Application Load Balancer** card, click **`Create`**:
  - **Load balancer name**: Enter `project-f-alb`
  - **Scheme**: Select **`Internet-facing`**.
  - **IP address type**: Select **`IPv4`**.
3. Under **Network mapping**:
  - **VPC**: Select **`projectf-vpc`**.
  - **Mappings**: Check both AZs (`ap-southeast-1a` and `ap-southeast-1b`) and select the corresponding **Public Subnet** in each AZ (`projectf-subnet-public1-ap-southeast-1a` and `projectf-subnet-public2-ap-southeast-1b`).
4. Under **Security groups**:
  - Remove the `default` group and select **`alb-sg`** (restricted to accept traffic only from the CloudFront Prefix List in Section `5.3.1`).
5. Under **Listeners and routing**:
   - **Protocol: Port**: `HTTP : 80`
  - **Default action**: Select *Forward to target groups* → select **`project-f-backend-ecs`**.
6. Scroll to the bottom of the page and click **`Create load balancer`**. Once created, record the **DNS name** of `project-f-alb` (for example: `project-f-alb-xxxx.ap-southeast-1.elb.amazonaws.com`) to attach as an Origin for CloudFront later.

![Create Application Load Balancer project-f-alb across 2 Public Subnets with alb-sg](../../../images/5-Workshop/5.4-deploy/4.2.10.5-alb.png)
![Create Application Load Balancer project-f-alb across 2 Public Subnets with alb-sg](../../../images/5-Workshop/5.4-deploy/4.2.10.6-alb.png)
![Create Application Load Balancer project-f-alb across 2 Public Subnets with alb-sg](../../../images/5-Workshop/5.4-deploy/4.2.10.7-alb.png)
![Create Application Load Balancer project-f-alb across 2 Public Subnets with alb-sg](../../../images/5-Workshop/5.4-deploy/4.2.10.8-alb.png)
![Create Application Load Balancer project-f-alb across 2 Public Subnets with alb-sg](../../../images/5-Workshop/5.4-deploy/4.2.10.9-alb.png)
![Create Application Load Balancer project-f-alb across 2 Public Subnets with alb-sg](../../../images/5-Workshop/5.4-deploy/4.2.10.10-alb.png)
*(Figure 5.4.12: Provisioning `project-f-alb` across two Public Subnets, attaching `alb-sg`, and forwarding `HTTP:80` to `project-f-backend-ecs`)*

---

## Step 4: Create an ECS Cluster and Register a Task Definition (`project-f-backend-task`)

### 4.1. Create an ECS Cluster (`project-f-cluster`)

1. In the **AWS Console** search bar, type **`ECS`** and open **Elastic Container Service**.
2. In the left navigation menu, select **`Clusters`** → click the orange **`Create cluster`** button:
  - **Cluster name**: Enter `project-f-cluster`
  - **Infrastructure**: Keep **`Fargate only (serverless)`** checked.
3. Click **`Create`**.

### 4.2. Register a Task Definition (`project-f-backend-task`)

1. In the left navigation menu of **ECS**, select **`Task definitions`** → click **`Create new task definition`** → select **`Create new task definition with JSON`**.
2. Delete the sample content and paste the following JSON into the editor box (remember to replace the parameters `<ACCOUNT_ID>`, `<RDS_ENDPOINT>`, `<TEN_BUCKET_S3_MEDIA_CUA_BAN>`, `<COGNITO_USER_POOL_ID>`, `<COGNITO_APP_CLIENT_ID>` and `<EMAIL_SES_DA_VERIFIED>` with the correct values you created in the previous steps):

```json
{
  "family": "project-f-backend-task",
  "networkMode": "awsvpc",
  "requiresCompatibilities": [
    "FARGATE"
  ],
  "cpu": "256",
  "memory": "1024",
  "executionRoleArn": "arn:aws:iam::<ACCOUNT_ID>:role/ecsTaskExecutionRole",
  "taskRoleArn": "arn:aws:iam::<ACCOUNT_ID>:role/project-f-ecs-task-role",
  "runtimePlatform": {
    "cpuArchitecture": "X86_64",
    "operatingSystemFamily": "LINUX"
  },
  "containerDefinitions": [
    {
      "name": "backend",
      "image": "<ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/project-f-backend:latest",
      "essential": true,
      "portMappings": [
        {
          "name": "backend-8080-tcp",
          "containerPort": 8080,
          "hostPort": 8080,
          "protocol": "tcp"
        }
      ],
      "environment": [
        { "name": "SERVER_PORT", "value": "8080" },
        { "name": "DB_URL", "value": "jdbc:postgresql://<RDS_ENDPOINT>:5432/postgres?sslmode=require" },
        { "name": "DB_USERNAME", "value": "postgres" },
        { "name": "JPA_DDL_AUTO", "value": "validate" },
        { "name": "AWS_REGION", "value": "ap-southeast-1" },
        { "name": "AWS_S3_BUCKET", "value": "<TEN_BUCKET_S3_MEDIA_CUA_BAN>" },
        { "name": "AWS_S3_PRESIGN_EXPIRATION_MINUTES", "value": "10" },
        { "name": "AWS_COGNITO_REGION", "value": "ap-southeast-1" },
        { "name": "AWS_COGNITO_USER_POOL_ID", "value": "<COGNITO_USER_POOL_ID>" },
        { "name": "AWS_COGNITO_CLIENT_ID", "value": "<COGNITO_APP_CLIENT_ID>" },
        { "name": "AWS_COGNITO_JWK_SET_URI", "value": "https://cognito-idp.ap-southeast-1.amazonaws.com/<COGNITO_USER_POOL_ID>/.well-known/jwks.json" },
        { "name": "AWS_COGNITO_ISSUER_URI", "value": "https://cognito-idp.ap-southeast-1.amazonaws.com/<COGNITO_USER_POOL_ID>" },
        { "name": "AWS_SES_FROM_EMAIL", "value": "<EMAIL_SES_DA_VERIFIED>" },
        { "name": "AI_PROVIDER", "value": "bedrock" },
        { "name": "AWS_BEDROCK_REGION", "value": "ap-southeast-2" },
        { "name": "AWS_BEDROCK_MODEL_FAST", "value": "apac.anthropic.claude-3-haiku-20240307-v1:0" },
        { "name": "AWS_BEDROCK_MODEL_DEEP", "value": "apac.anthropic.claude-3-5-sonnet-20241022-v2:0" }
      ],
      "secrets": [
        {
          "name": "DB_PASSWORD",
          "valueFrom": "arn:aws:ssm:ap-southeast-1:<ACCOUNT_ID>:parameter/project-f/prod/DB_PASSWORD"
        },
        {
          "name": "GEMINI_API_KEY",
          "valueFrom": "arn:aws:ssm:ap-southeast-1:<ACCOUNT_ID>:parameter/project-f/prod/GEMINI_API_KEY"
        }
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/project-f-backend",
          "awslogs-region": "ap-southeast-1",
          "awslogs-stream-prefix": "ecs"
        }
      }
    }
  ]
}
```
3. Click **`Create`** at the bottom of the page to save Revision 1 of the `project-f-backend-task` Task Definition.

![Register ECS Task Definition project-f-backend-task using JSON](../../../images/5-Workshop/5.4-deploy/4.2.11.1-cluster.png)
![Register ECS Task Definition project-f-backend-task using JSON](../../../images/5-Workshop/5.4-deploy/4.2.11.2-cluster.png)
![Register ECS Task Definition project-f-backend-task using JSON](../../../images/5-Workshop/5.4-deploy/4.2.11.3-cluster.png)
![Register ECS Task Definition project-f-backend-task using JSON](../../../images/5-Workshop/5.4-deploy/4.2.11.4-cluster.png)
*(Figure 5.4.13: Pasting the JSON configuration for `project-f-backend-task` (`0.25 vCPU`, `1 GB RAM`) and clicking `Create`)*

---

## Step 5: Create an ECS Fargate Service (`project-f-backend-service`) with Auto Scaling

1. In the left navigation menu of **ECS**, select **`Clusters`** → click **`project-f-cluster`**.
2. On the **`Services`** tab, click **`Create`**:
  - **Service name**: Enter `project-f-backend-service`
  - **Desired tasks**: Enter `1`.
  - **Compute options**: Select **`Launch type`** → select **`FARGATE`** (Version `LATEST`).
  - **Application type**: Select **`Service`**.
  - **Task definition → Family**: Select **`project-f-backend-task`** (latest revision).
3. Expand **Deployment configuration**:
  - Check **`Use deployment circuit breaker`** and also check **`Rollback on failure`**.
4. Expand **Networking**:
  - **VPC**: Select **`projectf-vpc`**.
  - **Subnets**: Select both Public Subnets (`projectf-subnet-public1-ap-southeast-1a` and `projectf-subnet-public2-ap-southeast-1b`).
  - **Security group**: Remove the `default` group and select **`projectf-ecs-sg`**.
  - **Public IP**: Must be switched to **`Turned on`** *(so the Fargate task can pull images from ECR and reach Cognito, SES, and Bedrock via the Internet Gateway without needing a NAT Gateway)*.
5. Expand **Load balancing**:
  - **Load balancer type**: Select **`Application Load Balancer`**.
  - Select **`Use an existing load balancer`** → select **`project-f-alb`**.
  - Select **`Use an existing listener`** → select **`80:HTTP`**.
  - Select **`Use an existing target group`** → select **`project-f-backend-ecs`**.
  - **Health check grace period**: Enter `120` seconds (gives Spring Boot enough time to start up before ALB performs health checks).
6. Expand **Service auto scaling (optional)**:
  - Check **`Use service auto scaling`**.
  - **Minimum number of tasks**: Enter `1`.
  - **Maximum number of tasks**: Enter `2`.
  - Click **`Add scaling policy`**:
    - **Policy type**: Select **`Target tracking`**.
    - **Policy name**: Enter `project-f-ecs-cpu-target-70`
    - **ECS service metric**: Select **`ECSServiceAverageCPUUtilization`**.
    - **Target value**: Enter `70`.
    - **Scale-out cooldown period**: `60` seconds; **Scale-in cooldown period**: `300` seconds.
7. Scroll to the bottom of the page and click **`Create`**.

![Provision ECS Fargate Service with ALB and Auto Scaling 1-2 tasks](../../../images/5-Workshop/5.4-deploy/4.2.12.1-fargate.png)
![Provision ECS Fargate Service with ALB and Auto Scaling 1-2 tasks](../../../images/5-Workshop/5.4-deploy/4.2.12.2-fargate.png)
![Provision ECS Fargate Service with ALB and Auto Scaling 1-2 tasks](../../../images/5-Workshop/5.4-deploy/4.2.12.3-fargate.png)
![Provision ECS Fargate Service with ALB and Auto Scaling 1-2 tasks](../../../images/5-Workshop/5.4-deploy/4.2.12.4-fargate.png)
![Provision ECS Fargate Service with ALB and Auto Scaling 1-2 tasks](../../../images/5-Workshop/5.4-deploy/4.2.12.5-fargate.png)
![Provision ECS Fargate Service with ALB and Auto Scaling 1-2 tasks](../../../images/5-Workshop/5.4-deploy/4.2.12.6-fargate.jpg)
![Provision ECS Fargate Service with ALB and Auto Scaling 1-2 tasks](../../../images/5-Workshop/5.4-deploy/4.2.12.7-fargate.png)
![Provision ECS Fargate Service with ALB and Auto Scaling 1-2 tasks](../../../images/5-Workshop/5.4-deploy/4.2.12.8-fargate.jpg)
![Set the scale-in cooldown to 300 seconds and choose Create Service](../../../images/5-Workshop/5.4-deploy/4.2.12.9-fargate.png)
*(Figure 5.4.14: Configuring `project-f-backend-service` on 2 Public Subnets with `Public IP = Turned on`, attaching `project-f-ecs-sg`, `project-f-backend-ecs` and Auto Scaling `1–2 tasks`)*

> **Note**: Immediately after creating the Service, if you have not run GitHub Actions yet, the `project-f-backend` ECR repository will still be empty (no `:latest` image yet). Do not worry! In Section **`5.4.4`** next, when we click **`Run workflow`** on the forked GitHub repository, GitHub Actions will automatically build and push the Docker image to ECR and bring `project-f-backend-service` to the **`Running / Healthy`** state!

[ECS Task Definition sample in repo](https://github.com/kazetani-SE/Project-F/blob/main/docs/aws/ecs-task-definition.template.json) · [AWS documentation on ALB with ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/alb.html)
