---
title: "Verify the deployment end-to-end"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 5.9. </b> "
---

From your local machine, verify the API through the Cloudflare Tunnel:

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

Expected results:

- `/api/health` returns `{"ok":true,"provider":"deepseek","deepseekKeySet":true,...}`.
- The preflight returns `204` with `Access-Control-Allow-Origin: https://fabric-advisor.aihoc.ai.vn`.
- `/api/demo` returns the offline sample matches.
- `POST /api/extract` returns `200` JSON containing the extracted intent, `search.matches`, and `analysis`.

Open `https://fabric-advisor.aihoc.ai.vn` in a browser, enter a Vietnamese request such as “Mình muốn mua vải để may áo đi làm mùa hè, mặc thoáng mát, giá dưới 200 nghìn”, and click **Find fabrics**.

![Vietnamese fabric request entered into FabricAdvisor AI](../../images/5-Workshop/5.9-Verify-the-deployment-end-to-end/verify-input.png)

The result panel should show the pattern/fabric matches, scores, prices, shop links, and the AI analysis paragraph.

![FabricAdvisor AI fabric recommendation results](../../images/5-Workshop/5.9-Verify-the-deployment-end-to-end/verify-results.png)
