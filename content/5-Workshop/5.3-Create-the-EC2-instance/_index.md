---
title: "Create the EC2 instance"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

In this section you create and prepare the EC2 instance that runs the Fabric Advisor API. The instance needs:

- Ubuntu LTS with Java 21 and Node.js
- An IAM instance profile that allows SSM and CloudWatch (no access keys on disk)
- A public IPv4 address (Elastic IP) for SSH and outbound Internet access
- A security group that allows SSH only from your own IP; the API needs **no** inbound ports because Cloudflare Tunnel is outbound-only
