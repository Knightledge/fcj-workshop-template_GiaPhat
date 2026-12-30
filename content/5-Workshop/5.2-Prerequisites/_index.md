---
title: "Prerequisites"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

#### AWS Environment Overview

Before deploying the application, the AWS environment and required resources must be prepared and verified. The project uses the **Asia Pacific (Sydney)** Region (`ap-southeast-2`) and AWS account `515794172580`. The following AWS resources and external services are used to host and operate the application:

| AWS Resource | Name / Configuration | Purpose |
|---|---|---|
| Amazon EC2 | `fabric-advisor-web-server` (`i-083a36cb824afef37`) - Ubuntu 26.04 LTS, `t3.small`, 8 GB gp3 | Runs the Node.js API (`server.js`) and the Java backend (`fabric-advisor.jar`). |
| Elastic IP | `13.236.58.156` (`eipalloc-0aba7c8f013c974c8`) | Provides a stable public IPv4 address for SSH and outbound Internet access. |
| Amazon S3 | `fabric-advisor.aihoc.ai.vn` - static website hosting, public-read `s3:GetObject` | Stores the static front-end files (`index.html`, `app.js`, `styles.css`, `Imgs/`). |
| AWS Systems Manager Parameter Store | `/fabric-advisor/DEEPSEEK_API_KEY` (`SecureString`, `ap-southeast-2`) | Stores the DeepSeek API key securely; systemd reads it at startup so no key is stored on EC2. |
| IAM Role | `fabric-advisor-ec2-role` - `AmazonSSMManagedInstanceCore`, `CloudWatchAgentServerPolicy`, inline `fabric-advisor-ssm-read` | Grants the EC2 instance permissions for SSM, CloudWatch, and read-only access to the DeepSeek parameter. |
| Security Group | `launch-wizard-4` (`sg-01c25f3cdb0ba6980`) - inbound SSH 22 from trusted IPs only; no inbound 80/443/3000 | Controls inbound and outbound network traffic for the EC2 instance. |
| Amazon CloudWatch | Log group `/fabric-advisor/app` (14-day retention), namespace `FabricAdvisor`, four alarms `fabric-advisor-*` | Collects journald logs and memory/disk metrics, and sends alarm notifications. |
| Amazon SNS | `fabric-advisor-alerts` (`arn:aws:sns:ap-southeast-2:515794172580:fabric-advisor-alerts`) | Delivers email notifications from CloudWatch alarms and AWS Budgets. |
| AWS Budgets | `My Monthly Cost Budget` - `$10`/month, alerts at actual 50/85/100% and forecasted 100% | Monitors and controls AWS spending. |
| Cloudflare DNS | Zone `aihoc.ai.vn` - proxied CNAME `fabric-advisor` → S3 website endpoint; `api` → tunnel | Provides HTTPS hostnames for the front-end and API. |
| Cloudflare Tunnel | `fabric-advisor` - public hostname `api.aihoc.ai.vn` → `http://127.0.0.1:3000` | Exposes the API without opening inbound ports on EC2. |
| DeepSeek API | External LLM service (API key stored in SSM) | Provides the model used by `fabric-advisor.jar` for intent extraction and fabric analysis. |

The AWS resources above have already been provisioned for the Fabric Advisor deployment. Therefore, this section focuses on verifying the existing environment rather than creating duplicate resources.

![FabricAdvisor AI deployment architecture on AWS](../../images/fabricadvisor-architecture.png)

#### Prerequisites

- An AWS account with permissions for EC2, IAM, S3, SSM, CloudWatch, SNS and AWS Budgets
- AWS CLI configured for region `ap-southeast-2`
- A domain managed in Cloudflare (`aihoc.ai.vn` in this workshop)
- A DeepSeek API key (`sk-...`)
- An EC2 key pair (this workshop uses `fabric-advisor.pem`)
- A local machine with JDK 21+, Maven, Node.js, Git, AWS CLI and SSH/scp
- Access to the Cloudflare Zero Trust dashboard to create a tunnel

Verify your local tools and permissions:

```bash
aws sts get-caller-identity
aws configure get region
mvn -version
node --version
chmod 600 ~/.ssh/fabric-advisor.pem
```

The configured region should be `ap-southeast-2`. We do **not** use nginx or CloudFront in this deployment: the front-end is served from S3 through Cloudflare, and the API is exposed through Cloudflare Tunnel.
