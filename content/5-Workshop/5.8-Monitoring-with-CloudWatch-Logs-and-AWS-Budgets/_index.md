---
title: "Monitoring with CloudWatch, Logs, and AWS Budgets"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

This section adds observability and cost controls:

- CloudWatch agent ships `journald` logs for `fabric-advisor` and `cloudflared` to `/fabric-advisor/app` with 14-day retention.
- Custom metrics `mem_used_percent` and `disk_used_percent` plus built-in EC2 status/CPU metrics.
- Four CloudWatch alarms publish to an SNS topic that sends email alerts.
- AWS Budgets alerts on actual and forecasted spend.

Cost note: CloudWatch costs about **$1/month** for this deployment (two custom metrics, four alarms, and small log volume).
