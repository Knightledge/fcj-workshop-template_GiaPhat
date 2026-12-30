---
title: "Allocate and associate an Elastic IP"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 5.3.3. </b> "
---

Cloudflare Tunnel does not need inbound ports, but the instance still needs outbound Internet access (DeepSeek API, SSM, CloudWatch, Cloudflare) and a stable address for SSH. Allocate an Elastic IP and associate it with the instance:

1. Open **EC2 → Network & Security → Elastic IPs** and choose **Allocate Elastic IP address**.
2. Select the new address, choose **Actions → Associate Elastic IP address**, and select the `fabric-advisor-web-server` instance.
3. Confirm the Elastic IP appears as the instance's Public IPv4 address.

![Elastic IP address configuration](../../../images/5-Workshop/5.3-Create-the-EC2-instance/5.3.3-Allocate-and-associate-an-Elastic-IP/elastic-ip-created.png)

Public IPv4 addresses are billed hourly. Keep the Elastic IP attached while the instance is running; do not release it unless you move to SSM-only access with a NAT gateway (which costs more).
