---
title: "Launch EC2 and configure the security group"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 5.3.1. </b> "
---

1. Open the EC2 console in `ap-southeast-2` and choose **Launch instance**.
2. **Name**: `fabric-advisor-web-server`.
3. **AMI**: Ubuntu Server 26.04 LTS (x86_64).
4. **Instance type**: `t3.small` (2 vCPU, 2 GiB) is enough for this workshop; use `t3.medium` if you expect more traffic.
5. **Key pair**: create or select `fabric-advisor`, download `fabric-advisor.pem`, and keep it private.
6. **Network settings**: create a security group (for example `launch-wizard-4`) with:
   - SSH (TCP 22) from **My IP** only
   - **Do not** open HTTP 80, HTTPS 443, or port 3000. Cloudflare Tunnel connects outbound to Cloudflare and reaches `127.0.0.1:3000` locally on the instance.
7. **Storage**: 8 GB gp3 is sufficient.
8. Launch the instance and wait for **Instance state = Running** and **Status check = 3/3 passed**.

![EC2 instance launch screen](../../../images/5-Workshop/5.3-Create-the-EC2-instance/5.3.1-Launch-EC2-and-configure-the-security-group/launch-instance.png)

![EC2 instances after launch](../../../images/5-Workshop/5.3-Create-the-EC2-instance/5.3.1-Launch-EC2-and-configure-the-security-group/instances-created.png)

Note the **Instance ID** and **Public IPv4 address**. Connect from your local machine to confirm SSH access:

```bash
ssh -i ~/.ssh/fabric-advisor.pem ubuntu@<EC2_PUBLIC_IP>
lsb_release -ds
```
