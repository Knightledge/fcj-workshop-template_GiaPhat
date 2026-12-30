---
title: "Tạo bản ghi CNAME trong Cloudflare DNS"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 5.6.3. </b> "
---

Trong Cloudflare dashboard của zone `aihoc.ai.vn`, mở **DNS → Records → Add record**:

- **Type**: `CNAME`
- **Name**: `fabric-advisor`
- **Target**: `fabric-advisor.aihoc.ai.vn.s3-website-ap-southeast-2.amazonaws.com`
- **Proxy status**: Proxied (mây cam)
- **SSL/TLS mode**: Flexible cho hostname này vì S3 website endpoint chỉ dùng HTTP; bật **Always Use HTTPS**

Kiểm tra từ máy local:

```bash
dig +short fabric-advisor.aihoc.ai.vn
curl -sSI https://fabric-advisor.aihoc.ai.vn | head -5
curl -sS https://fabric-advisor.aihoc.ai.vn/app.js | grep -o 'https://api.aihoc.ai.vn'
```

Lệnh cuối phải in ra `https://api.aihoc.ai.vn`, chứng tỏ `app.js` mới có `API_BASE` đã được deploy. Nếu không in ra gì, hãy purge cache Cloudflare và sync lại file. Mở trực tiếp `https://api.aihoc.ai.vn` trên trình duyệt sẽ thấy `404 Not found` vì API chỉ phục vụ `/api/*`; hãy mở `https://fabric-advisor.aihoc.ai.vn` cho giao diện.
