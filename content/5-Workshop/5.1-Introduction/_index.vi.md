---
title: "Giới thiệu"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

Fabric Advisor là trợ lý AI gợi ý vải. Người dùng mô tả nhu cầu bằng tiếng Việt - ví dụ “Tìm vải may áo sơ mi mùa hè, giá dưới 200k” - ứng dụng sẽ trích xuất ý định, tìm kiếm trong danh mục vải, xếp hạng kết quả và giải thích lựa chọn phù hợp.

Trong workshop này, bạn triển khai ứng dụng lên AWS với hai tên miền:

```text
Browser (HTTPS)
 ├─ https://fabric-advisor.aihoc.ai.vn ──Cloudflare──> S3 static website (index.html, app.js, styles.css, Imgs/)
 └─ https://api.aihoc.ai.vn ──Cloudflare──> Cloudflare Tunnel (cloudflared on EC2)
                                                ↓ 127.0.0.1:3000
                                            node server.js (fabric-advisor.service)
                                                ↓
                                            fabric-advisor.jar → DeepSeek API
```

### Những gì bạn sẽ xây dựng

- Một EC2 instance (Ubuntu) chạy Node API và Java fat jar
- IAM instance profile quyền tối thiểu cho SSM và CloudWatch
- DeepSeek API key được lưu an toàn trong SSM Parameter Store
- Front-end tĩnh lưu trên S3 phía sau Cloudflare DNS
- Cloudflare Tunnel công khai `api.aihoc.ai.vn` mà không cần mở cổng inbound
- CloudWatch logs, metrics, alarms và AWS Budget
- Các bước kiểm tra end-to-end và dọn dẹp tài nguyên
