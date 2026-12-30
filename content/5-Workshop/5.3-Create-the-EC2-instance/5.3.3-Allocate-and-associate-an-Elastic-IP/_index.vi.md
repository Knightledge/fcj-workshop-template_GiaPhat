---
title: "Cấp phát và liên kết Elastic IP"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 5.3.3. </b> "
---

Cloudflare Tunnel không cần cổng inbound, nhưng instance vẫn cần truy cập Internet ra ngoài (DeepSeek API, SSM, CloudWatch, Cloudflare) và một địa chỉ ổn định cho SSH. Cấp phát Elastic IP và liên kết với instance:

1. Mở **EC2 → Network & Security → Elastic IPs** và chọn **Allocate Elastic IP address**.
2. Chọn địa chỉ mới, chọn **Actions → Associate Elastic IP address**, rồi chọn instance `fabric-advisor-web-server`.
3. Xác nhận Elastic IP xuất hiện là Public IPv4 address của instance.

![Cấu hình địa chỉ Elastic IP](../../../../images/5-Workshop/5.3-Create-the-EC2-instance/5.3.3-Allocate-and-associate-an-Elastic-IP/elastic-ip-created.png)

Địa chỉ IPv4 công cộng được tính phí theo giờ. Giữ Elastic IP gắn với instance khi instance đang chạy; chỉ release nếu chuyển sang truy cập SSM-only kèm NAT gateway (chi phí cao hơn).
