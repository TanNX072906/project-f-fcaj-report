---
title: "ECR, ALB, and ECS Fargate"
weight: 3
chapter: false
pre: "<b>5.4.3. </b>"
---

## Step 1. Create the ECR repository
In **ECR → Private registry → Repositories**, create `project-f-backend` and record its URI. The workflow in 5.4.4 builds and pushes the backend image.

## Step 2. Create the CloudWatch log group
In **CloudWatch → Logs → Log groups**, create `/ecs/project-f-backend` and set retention to seven days.

## Step 3. Create the target group and ALB

### 3.1 Target group
In **EC2 → Target Groups**, create `project-f-backend-ecs` with target type **IP**, HTTP port 8080, and the lab VPC. Set the health-check path to /api/v3/api-docs (or /api/swagger-ui/index.html). ECS registers the task IPs when you create the service.

### 3.2 Application Load Balancer
Create the internet-facing `project-f-alb` in both public subnets. Select `alb-sg` and configure the HTTP port 80 listener to forward to `project-f-backend-ecs`. Record its DNS name for CloudFront.

## Step 4. Create the cluster and register a task definition

### 4.1 ECS cluster
Create `project-f-cluster` with AWS Fargate infrastructure.

### 4.2 Task definition
In **ECS → Task definitions**, create the `project-f-backend-task` revision. Replace all example identifiers with your account, lab resources, and image URI. Check the execution role, task role, port, environment, secrets, and log configuration before registering.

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

## Step 5. Create the ECS service and scaling policy
Create `project-f-backend-service` with the new task definition and one desired task. Select the two public subnets, enable public IP assignment as in the lab design, attach `projectf-ecs-sg`, and select the existing ALB and target group. Set task scaling from 1 to 2 and configure ECSServiceAverageCPUUtilization target tracking at 70%. Check the deployment events, task logs, and target health after a valid image is deployed.

<!-- Screenshot: Create ecr repository (/images/5-Workshop/5.4-Deploy-Project-F/09-create-ecr-repository.png) -->

<!-- Screenshot: Create cloudwatch log group (/images/5-Workshop/5.4-Deploy-Project-F/10-create-cloudwatch-log-group.png) -->

<!-- Screenshot: Create alb target group (/images/5-Workshop/5.4-Deploy-Project-F/11-create-alb-target-group.png) -->

<!-- Screenshot: Create application load balancer (/images/5-Workshop/5.4-Deploy-Project-F/12-create-application-load-balancer.png) -->

<!-- Screenshot: Register ecs task definition (/images/5-Workshop/5.4-Deploy-Project-F/13-register-ecs-task-definition.png) -->

<!-- Screenshot: Create ecs fargate service (/images/5-Workshop/5.4-Deploy-Project-F/14-create-ecs-fargate-service.png) -->
