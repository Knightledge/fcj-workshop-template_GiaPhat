---
title: "Tạo EC2 instance"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

Trong phần này bạn tạo và chuẩn bị EC2 instance chạy Fabric Advisor API. Instance cần:

- Ubuntu LTS với Java 21 và Node.js
- IAM instance profile cho phép SSM và CloudWatch (không lưu access key trên ổ đĩa)
- Địa chỉ IPv4 công cộng (Elastic IP) cho SSH và truy cập Internet ra ngoài
- Security group chỉ cho phép SSH từ IP của bạn; API **không cần** cổng inbound nào vì Cloudflare Tunnel chỉ kết nối ra ngoài
