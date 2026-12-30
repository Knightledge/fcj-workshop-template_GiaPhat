---
title: "Công khai API bằng Cloudflare Tunnel"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

Cloudflare Tunnel cho phép `cloudflared` trên EC2 tạo kết nối ra ngoài tới Cloudflare. Người dùng truy cập `https://api.aihoc.ai.vn` qua HTTPS; Cloudflare chuyển request qua tunnel tới `http://127.0.0.1:3000`, nên không cần mở cổng inbound nào trên EC2.
