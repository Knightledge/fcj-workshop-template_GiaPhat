---
title: "Dọn dẹp tài nguyên"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 5.10. </b> "
---

Khi hoàn thành workshop, hãy dọn dẹp tài nguyên để tránh phát sinh chi phí. Các thao tác này sẽ xóa tài nguyên - kiểm tra kỹ tài khoản và tên tài nguyên trước khi chạy.

1. **Cloudflare**
   - Xóa tunnel `fabric-advisor` và public hostname `api.aihoc.ai.vn` trong Zero Trust → Networks → Tunnels.
   - Xóa bản ghi CNAME proxied `fabric-advisor` trong DNS của zone `aihoc.ai.vn`.
   - Trên EC2: `sudo cloudflared service uninstall`.

2. **S3**
   ```bash
   aws s3 rb s3://fabric-advisor.aihoc.ai.vn --force
   ```

3. **EC2 và IAM**
   - Terminate instance `fabric-advisor-web-server`.
   - Release địa chỉ Elastic IP.
   - Xóa security group `launch-wizard-4`.
   - Xóa IAM role `fabric-advisor-ec2-role` (và instance profile), bao gồm inline policy `fabric-advisor-ssm-read`.

4. **SSM Parameter Store**
   ```bash
   aws ssm delete-parameter \
     --name /fabric-advisor/DEEPSEEK_API_KEY --region ap-southeast-2
   ```

5. **Monitoring**
   - Xóa bốn CloudWatch alarm (`fabric-advisor-*`).
   - Xóa log group `/fabric-advisor/app`.
   - Xóa SNS topic `fabric-advisor-alerts` và subscription email.
   - Xóa hoặc đặt lại cảnh báo của `My Monthly Cost Budget` nếu không còn dùng.

6. **DeepSeek**
   - Thu hồi API key trên nền tảng DeepSeek nếu không còn cần thiết.
