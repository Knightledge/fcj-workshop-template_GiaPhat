---
title: "Workshop"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Deploying FabricAdvisor AI on AWS

#### Overview

**Fabric Advisor** is an AI-powered fabric recommendation assistant. Users describe the fabric they need in Vietnamese - for example, “Tìm vải may áo sơ mi mùa hè, giá dưới 200k” - and the application extracts the intent, searches the fabric catalogue, ranks matching fabrics, and explains the best choices.

In this workshop, you deploy the application on AWS with a static front-end on Amazon S3 and a Node.js/Java API on Amazon EC2. The front-end is served through Cloudflare DNS at `https://fabric-advisor.aihoc.ai.vn`, while the API is exposed at `https://api.aihoc.ai.vn` through Cloudflare Tunnel without opening inbound ports on EC2. The DeepSeek API key is stored securely in AWS Systems Manager Parameter Store, and the instance is monitored with CloudWatch logs, metrics, alarms, and AWS Budgets.

#### Content

1. [Introduction](5.1-introduction/)
2. [Prerequisites](5.2-prerequisites/)
3. [Create the EC2 instance](5.3-create-the-ec2-instance/)
    1. [Launch EC2 and configure the security group](5.3-create-the-ec2-instance/5.3.1-launch-ec2-and-configure-the-security-group/)
    2. [Attach the IAM instance profile](5.3-create-the-ec2-instance/5.3.2-attach-the-iam-instance-profile/)
    3. [Allocate and associate an Elastic IP](5.3-create-the-ec2-instance/5.3.3-allocate-and-associate-an-elastic-ip/)
4. [Build and deploy the API](5.4-build-and-deploy-the-api/)
    1. [Compile fabric-advisor.jar locally](5.4-build-and-deploy-the-api/5.4.1-compile-fabric-advisor-jar-locally/)
    2. [Push the jar and server.js to EC2](5.4-build-and-deploy-the-api/5.4.2-push-the-jar-and-server-js-to-ec2/)
    3. [Automate startup with a systemd service](5.4-build-and-deploy-the-api/5.4.3-automate-startup-with-a-systemd-service/)
5. [Store the API key in SSM Parameter Store](5.5-store-the-api-key-in-ssm-parameter-store/)
6. [Host the static front-end on S3](5.6-host-the-static-front-end-on-s3/)
    1. [Create the S3 bucket and enable static website hosting](5.6-host-the-static-front-end-on-s3/5.6.1-create-the-s3-bucket-and-enable-static-website-hosting/)
    2. [Configure CORS settings](5.6-host-the-static-front-end-on-s3/5.6.2-configure-cors-settings/)
    3. [Create the CNAME record in Cloudflare DNS](5.6-host-the-static-front-end-on-s3/5.6.3-create-the-cname-record-in-cloudflare-dns/)
7. [Expose the API with Cloudflare Tunnel](5.7-expose-the-api-with-cloudflare-tunnel/)
    1. [Create the tunnel and public hostname for api.aihoc.ai.vn](5.7-expose-the-api-with-cloudflare-tunnel/5.7.1-create-the-tunnel-and-public-hostname-for-api-aihoc-ai-vn/)
8. [Monitoring with CloudWatch, Logs, and AWS Budgets](5.8-monitoring-with-cloudwatch-logs-and-aws-budgets/)
    1. [Install and configure the CloudWatch agent](5.8-monitoring-with-cloudwatch-logs-and-aws-budgets/5.8.1-install-and-configure-the-cloudwatch-agent/)
    2. [Create SNS alarms and budget notifications](5.8-monitoring-with-cloudwatch-logs-and-aws-budgets/5.8.2-create-sns-alarms-and-budget-notifications/)
9. [Verify the deployment end-to-end](5.9-verify-the-deployment-end-to-end/)
10. [Clean up](5.10-clean-up/)
