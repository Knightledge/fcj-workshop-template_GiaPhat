---
title: "Create the CNAME record in Cloudflare DNS"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 5.6.3. </b> "
---

In the Cloudflare dashboard for the zone `aihoc.ai.vn`, open **DNS → Records → Add record**:

- **Type**: `CNAME`
- **Name**: `fabric-advisor`
- **Target**: `fabric-advisor.aihoc.ai.vn.s3-website-ap-southeast-2.amazonaws.com`
- **Proxy status**: Proxied (orange cloud)
- **SSL/TLS mode**: Flexible for this hostname, because the S3 website endpoint is HTTP-only; enable **Always Use HTTPS**

Verify from your local machine:

```bash
dig +short fabric-advisor.aihoc.ai.vn
curl -sSI https://fabric-advisor.aihoc.ai.vn | head -5
curl -sS https://fabric-advisor.aihoc.ai.vn/app.js | grep -o 'https://api.aihoc.ai.vn'
```

The last command must print `https://api.aihoc.ai.vn`, proving that the new `app.js` with `API_BASE` is live. If it prints nothing, purge the Cloudflare cache and re-sync the files. Opening `https://api.aihoc.ai.vn` directly in a browser shows `404 Not found` by design because the API only serves `/api/*`; open `https://fabric-advisor.aihoc.ai.vn` for the UI.
