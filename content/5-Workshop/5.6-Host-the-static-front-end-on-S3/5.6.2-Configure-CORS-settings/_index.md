---
title: "Configure CORS settings"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 5.6.2. </b> "
---

The browser loads the page from `https://fabric-advisor.aihoc.ai.vn` and calls the API at `https://api.aihoc.ai.vn/api/extract`, which is a cross-origin request. CORS is handled by `server.js`, not by S3:

- `server.js` reads allowed origins from the `CORS_ORIGIN` environment variable (comma-separated).
- Requests from an allowed origin receive `Access-Control-Allow-Origin`, `Access-Control-Allow-Methods: GET, POST, OPTIONS`, and `Access-Control-Allow-Headers: Content-Type`.
- `OPTIONS /api/*` preflight requests return `204`.
- The same CORS headers are added to error responses so the browser can read JSON errors.

No S3 bucket CORS configuration is needed because the static assets are fetched from the same Cloudflare/S3 hostname. Ensure the systemd unit from section 5.4.3 contains:

```ini
Environment=CORS_ORIGIN=https://fabric-advisor.aihoc.ai.vn
```

If you change the front-end hostname later, update `CORS_ORIGIN` and restart the service. After the Cloudflare Tunnel is configured in section 5.7, verify the preflight from your local machine:

```bash
curl -sS -i -X OPTIONS https://api.aihoc.ai.vn/api/extract \
  -H 'Origin: https://fabric-advisor.aihoc.ai.vn' \
  -H 'Access-Control-Request-Method: POST' \
  -H 'Access-Control-Request-Headers: Content-Type' | head -12
```

Expected: `204` and `Access-Control-Allow-Origin: https://fabric-advisor.aihoc.ai.vn`. Before the tunnel exists, you can test the same request against `http://127.0.0.1:3000/api/extract` on EC2.
