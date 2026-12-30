---
title: "Clean up"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 5.10. </b> "
---

When you finish the workshop, clean up the resources to avoid ongoing charges. These actions are destructive - confirm the account and resource names before running them.

1. **Cloudflare**
   - Delete the tunnel `fabric-advisor` and its public hostname `api.aihoc.ai.vn` in Zero Trust → Networks → Tunnels.
   - Delete the proxied CNAME record `fabric-advisor` in DNS for zone `aihoc.ai.vn`.
   - On EC2: `sudo cloudflared service uninstall`.

2. **S3**
   ```bash
   aws s3 rb s3://fabric-advisor.aihoc.ai.vn --force
   ```

3. **EC2 and IAM**
   - Terminate the `fabric-advisor-web-server` instance.
   - Release the Elastic IP address.
   - Delete the security group `launch-wizard-4`.
   - Delete the IAM role `fabric-advisor-ec2-role` (and its instance profile), including the inline policy `fabric-advisor-ssm-read`.

4. **SSM Parameter Store**
   ```bash
   aws ssm delete-parameter \
     --name /fabric-advisor/DEEPSEEK_API_KEY --region ap-southeast-2
   ```

5. **Monitoring**
   - Delete the four CloudWatch alarms (`fabric-advisor-*`).
   - Delete the log group `/fabric-advisor/app`.
   - Delete the SNS topic `fabric-advisor-alerts` and its email subscription.
   - Remove or reset `My Monthly Cost Budget` alerts if no longer needed.

6. **DeepSeek**
   - Revoke the API key in the DeepSeek platform if it is no longer needed.
