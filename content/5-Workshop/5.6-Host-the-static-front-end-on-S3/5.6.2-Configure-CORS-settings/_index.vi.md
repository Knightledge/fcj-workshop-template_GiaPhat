---
title: "Cấu hình CORS"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 5.6.2. </b> "
---

Trình duyệt tải trang từ `https://fabric-advisor.aihoc.ai.vn` và gọi API tại `https://api.aihoc.ai.vn/api/extract` - đây là request cross-origin. CORS được xử lý bởi `server.js`, không phải bởi S3:

- `server.js` đọc danh sách origin được phép từ biến môi trường `CORS_ORIGIN` (phân tách bằng dấu phẩy).
- Request từ origin được phép nhận `Access-Control-Allow-Origin`, `Access-Control-Allow-Methods: GET, POST, OPTIONS`, và `Access-Control-Allow-Headers: Content-Type`.
- Preflight `OPTIONS /api/*` trả về `204`.
- Các header CORS cũng được thêm vào response lỗi để trình duyệt đọc được JSON error.

Không cần cấu hình CORS cho S3 bucket vì asset tĩnh được tải từ cùng hostname Cloudflare/S3. Đảm bảo systemd unit ở phần 5.4.3 có dòng:

```ini
Environment=CORS_ORIGIN=https://fabric-advisor.aihoc.ai.vn
```

Nếu sau này đổi hostname front-end, cập nhật `CORS_ORIGIN` và restart service. Sau khi cấu hình Cloudflare Tunnel ở phần 5.7, kiểm tra preflight từ máy local:

```bash
curl -sS -i -X OPTIONS https://api.aihoc.ai.vn/api/extract \
  -H 'Origin: https://fabric-advisor.aihoc.ai.vn' \
  -H 'Access-Control-Request-Method: POST' \
  -H 'Access-Control-Request-Headers: Content-Type' | head -12
```

Kết quả mong đợi: `204` và `Access-Control-Allow-Origin: https://fabric-advisor.aihoc.ai.vn`. Trước khi có tunnel, có thể test request tương tự trên EC2 với `http://127.0.0.1:3000/api/extract`.
