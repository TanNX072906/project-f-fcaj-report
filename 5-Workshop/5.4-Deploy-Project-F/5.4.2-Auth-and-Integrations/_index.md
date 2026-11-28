---
title: "Cognito, SES, and Bedrock"
weight: 2
chapter: false
pre: "<b>5.4.2. </b>"
---

1. Create a Cognito user pool and app client for the backend password sign-in flow. Match the region, pool ID, and client ID in the task definition. If the app client has a secret, inject it into the backend through SSM. Create test accounts and link them to active club members.
2. In SES Singapore, verify a sender or domain and configure SMTP TLS using the sample. If the account is in the sandbox, use verified recipients for the demo. Store SMTP credentials as SecureString parameters.
3. For the AI demo, check permission to invoke the FAST and DEEP inference profiles through Bedrock Runtime in Sydney and the models in required destination regions. Default IDs are in `application.yml`. Generate a feedback report with synthetic data and use logs to identify the provider that handled it.
4. Separate the ECS execution role for SSM, image pulls, and logging from the application task role for service calls. Scope each role to the relevant lab resources.

[Backend configuration](https://github.com/kazetani-SE/Project-F/blob/main/backend/src/main/resources/application.yml) · [ECS task template](https://github.com/kazetani-SE/Project-F/blob/main/docs/aws/ecs-task-definition.template.json)
