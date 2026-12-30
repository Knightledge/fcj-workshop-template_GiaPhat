---
title: "Giám sát với CloudWatch, Logs và AWS Budgets"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

Phần này bổ sung giám sát và kiểm soát chi phí:

- CloudWatch agent gửi log `journald` của `fabric-advisor` và `cloudflared` tới `/fabric-advisor/app`, lưu 14 ngày.
- Custom metrics `mem_used_percent`, `disk_used_percent` cùng metric EC2 có sẵn (status/CPU).
- Bốn CloudWatch alarm gửi cảnh báo tới SNS topic qua email.
- AWS Budgets cảnh báo chi tiêu thực tế và dự báo.

Chi phí: CloudWatch khoảng **$1/tháng** cho triển khai này (hai custom metric, bốn alarm và lượng log nhỏ).
