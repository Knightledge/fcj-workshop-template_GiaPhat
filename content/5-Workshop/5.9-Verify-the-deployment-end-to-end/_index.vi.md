---
title: "Kiểm tra triển khai end-to-end"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 5.9. </b> "
---

Từ máy local, kiểm tra API qua Cloudflare Tunnel:

```bash
# Health through the tunnel (expect provider:"deepseek", deepseekKeySet:true)
curl -sS https://api.aihoc.ai.vn/api/health

# CORS preflight from the front-end origin (expect 204 + Access-Control-Allow-Origin)
curl -sS -i -X OPTIONS https://api.aihoc.ai.vn/api/extract \
  -H 'Origin: https://fabric-advisor.aihoc.ai.vn' \
  -H 'Access-Control-Request-Method: POST' \
  -H 'Access-Control-Request-Headers: Content-Type' | head -12

# Offline sample run (no model call)
curl -sS https://api.aihoc.ai.vn/api/demo

# Real request (may take 10-60 seconds; expect HTTP 200 JSON)
curl -sS -i -X POST https://api.aihoc.ai.vn/api/extract \
  -H 'Origin: https://fabric-advisor.aihoc.ai.vn' \
  -H 'Content-Type: application/json' \
  -d '{"sentence":"Tìm vải may áo sơ mi mùa hè, giá dưới 200k","analyze":true}'
```

Kết quả mong đợi:

- `/api/health` trả `{"ok":true,"provider":"deepseek","deepseekKeySet":true,...}`.
- Preflight trả `204` kèm `Access-Control-Allow-Origin: https://fabric-advisor.aihoc.ai.vn`.
- `/api/demo` trả các kết quả mẫu offline.
- `POST /api/extract` trả JSON `200` gồm intent đã trích xuất, `search.matches` và `analysis`.

Mở `https://fabric-advisor.aihoc.ai.vn` trên trình duyệt, nhập câu tiếng Việt như “Mình muốn mua vải để may áo đi làm mùa hè, mặc thoáng mát, giá dưới 200 nghìn”, và nhấn **Find fabrics**.

![Nhập yêu cầu tìm vải bằng tiếng Việt vào FabricAdvisor AI](../../../images/5-Workshop/5.9-Verify-the-deployment-end-to-end/verify-input.png)

Panel kết quả sẽ hiển thị các gợi ý vải/pattern, điểm số, giá, link mua hàng và đoạn phân tích AI.

![Kết quả đề xuất vải của FabricAdvisor AI](../../../images/5-Workshop/5.9-Verify-the-deployment-end-to-end/verify-results.png)
