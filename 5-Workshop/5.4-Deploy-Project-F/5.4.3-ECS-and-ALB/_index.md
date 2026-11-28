---
title: "ECS Fargate and ALB"
weight: 3
chapter: false
pre: "<b>5.4.3. </b>"
---

1. Create a backend ECR repository. Build the backend Dockerfile and push the image tagged with its commit. Create a CloudWatch log group with appropriate lab retention.
2. Fill the task definition template with the image URI, role ARNs, DB URL, Cognito configuration, file bucket, and SSM parameter ARNs. Use container port 8080. Manage the schema through migrations and enable startup schema validation.
3. Create an internet-facing ALB in two public subnets and an **IP** target group on HTTP 8080. Set the health path to `/api/v3/api-docs` as documented. Forward the listener to the target group. Check target health directly to confirm task availability.
4. Create an ECS cluster and Fargate service attached to the target group. The reference design runs tasks in public subnets with public IPs for outbound access and allows inbound traffic only from the ALB group. Select both subnets and configure one-to-two-task scaling to demonstrate scale-out. Verify the task is running and the target is **healthy**.
5. If a task stops, check **Stopped reason** and logs. Inspect image pulls, SSM access, RDS connectivity, and the health path in that order.

[ECS task-definition template](https://github.com/kazetani-SE/Project-F/blob/main/docs/aws/ecs-task-definition.template.json) · [AWS ALB for ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/alb.html)
