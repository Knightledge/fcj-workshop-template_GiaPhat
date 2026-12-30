---
title: "Khởi chạy EC2 và cấu hình security group"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 5.3.1. </b> "
---

1. Mở EC2 console ở region `ap-southeast-2` và chọn **Launch instance**.
2. **Name**: `fabric-advisor-web-server`.
3. **AMI**: Ubuntu Server 26.04 LTS (x86_64).
4. **Instance type**: `t3.small` (2 vCPU, 2 GiB) là đủ cho workshop này; dùng `t3.medium` nếu cần nhiều tải hơn.
5. **Key pair**: tạo hoặc chọn `fabric-advisor`, tải file `fabric-advisor.pem` và giữ bí mật.
6. **Network settings**: tạo security group (ví dụ `launch-wizard-4`) với:
   - SSH (TCP 22) chỉ từ **My IP**
   - **Không** mở HTTP 80, HTTPS 443 hoặc cổng 3000. Cloudflare Tunnel kết nối ra ngoài tới Cloudflare và gọi `127.0.0.1:3000` nội bộ trên instance.
7. **Storage**: 8 GB gp3 là đủ.
8. Launch instance và chờ **Instance state = Running**, **Status check = 3/3 passed**.

![Màn hình khởi chạy EC2 instance](../../../../images/5-Workshop/5.3-Create-the-EC2-instance/5.3.1-Launch-EC2-and-configure-the-security-group/launch-instance.png)

![Danh sách EC2 instance sau khi khởi chạy](../../../../images/5-Workshop/5.3-Create-the-EC2-instance/5.3.1-Launch-EC2-and-configure-the-security-group/instances-created.png)

Ghi lại **Instance ID** và **Public IPv4 address**. Kết nối từ máy local để kiểm tra SSH:

```bash
ssh -i ~/.ssh/fabric-advisor.pem ubuntu@<EC2_PUBLIC_IP>
lsb_release -ds
```
