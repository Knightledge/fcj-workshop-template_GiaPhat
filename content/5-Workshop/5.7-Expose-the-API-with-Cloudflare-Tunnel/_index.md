---
title: "Expose the API with Cloudflare Tunnel"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

Cloudflare Tunnel lets `cloudflared` on EC2 create outbound connections to Cloudflare. Visitors reach `https://api.aihoc.ai.vn` over HTTPS; Cloudflare forwards requests through the tunnel to `http://127.0.0.1:3000`, so no inbound security-group port is needed on EC2.
