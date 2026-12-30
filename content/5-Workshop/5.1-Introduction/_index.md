---
title: "Introduction"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

Fabric Advisor is an AI-powered fabric recommendation assistant. A user describes what kind of fabric they need in Vietnamese - for example, “Tìm vải may áo sơ mi mùa hè, giá dưới 200k” - and the application extracts the intent, searches the fabric catalogue, ranks the matches, and explains the best choices.

In this workshop you deploy the application on AWS with two hostnames:

```text
Browser (HTTPS)
 ├─ https://fabric-advisor.aihoc.ai.vn ──Cloudflare──> S3 static website (index.html, app.js, styles.css, Imgs/)
 └─ https://api.aihoc.ai.vn ──Cloudflare──> Cloudflare Tunnel (cloudflared on EC2)
                                                ↓ 127.0.0.1:3000
                                            node server.js (fabric-advisor.service)
                                                ↓
                                            fabric-advisor.jar → DeepSeek API
```

### What you will build

- An EC2 instance (Ubuntu) running the Node API and the Java fat jar
- A least-privilege IAM instance profile for SSM and CloudWatch
- The DeepSeek API key stored securely in SSM Parameter Store
- The static front-end hosted on S3 behind Cloudflare DNS
- Cloudflare Tunnel exposing `api.aihoc.ai.vn` without inbound ports
- CloudWatch logs, metrics, alarms, and an AWS Budget
- End-to-end verification and clean-up steps
