---
title: "Create the tunnel and public hostname for api.aihoc.ai.vn"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 5.7.1. </b> "
---

We first tried CloudFront in front of the deployment, but creating a distribution failed because the AWS account must be verified before adding CloudFront resources. We switched to Cloudflare Tunnel, which fits this architecture better: free TLS, no inbound ports, and direct routing to the API on `127.0.0.1:3000`.

![CloudFront distribution creation error](../../../images/5-Workshop/5.7-Expose-the-API-with-Cloudflare-Tunnel/5.7.1-Create-the-tunnel-and-public-hostname-for-api-aihoc-ai-vn/cloudfront-error.png)

Install `cloudflared` on EC2:

```bash
sudo apt install cloudflared
# If apt cannot locate the package, add Cloudflare's repository first:
sudo mkdir -p --mode=0755 /usr/share/keyrings
curl -fsSL https://pkg.cloudflare.com/cloudflare-main.gpg | sudo tee /usr/share/keyrings/cloudflare-main.gpg >/dev/null
echo 'deb [signed-by=/usr/share/keyrings/cloudflare-main.gpg] https://pkg.cloudflare.com/cloudflared any main' | sudo tee /etc/apt/sources.list.d/cloudflared.list
sudo apt-get update && sudo apt-get install -y cloudflared
```

Create a **dedicated** tunnel in the Cloudflare Zero Trust dashboard: **Networks → Tunnels → Create a tunnel → Cloudflared**, name it `fabric-advisor`, and copy the token. Do not reuse another machine's tunnel token, because Cloudflare would load-balance all hostnames across both machines. Treat the token as a secret - never commit it or include it in screenshots; the screenshot below masks it.

```bash
sudo cloudflared service install <TUNNEL_TOKEN>
sudo systemctl status cloudflared --no-pager
```

![Installing cloudflared on EC2](../../../images/5-Workshop/5.7-Expose-the-API-with-Cloudflare-Tunnel/5.7.1-Create-the-tunnel-and-public-hostname-for-api-aihoc-ai-vn/install-cloudflared.png)

![Cloudflared service status](../../../images/5-Workshop/5.7-Expose-the-API-with-Cloudflare-Tunnel/5.7.1-Create-the-tunnel-and-public-hostname-for-api-aihoc-ai-vn/cloudflared-status.png)

In the tunnel, open **Public Hostname → Add a public hostname**:

- **Subdomain**: `api`
- **Domain**: `aihoc.ai.vn`
- **Service**: `HTTP` → `127.0.0.1:3000`

Save the route. Cloudflare automatically creates the proxied DNS record `api` → `<tunnel-id>.cfargotunnel.com`.

![Cloudflare Tunnel public hostname configuration](../../../images/5-Workshop/5.7-Expose-the-API-with-Cloudflare-Tunnel/5.7.1-Create-the-tunnel-and-public-hostname-for-api-aihoc-ai-vn/cloudflare-public-hostname.png)

Verify the API through the tunnel:

```bash
curl -sS http://127.0.0.1:3000/api/health
curl -sS https://api.aihoc.ai.vn/api/health
```

Note: Cloudflare proxied requests time out at about 100 seconds on Free/Pro plans (HTTP 524). Because `analyze:true` makes two DeepSeek calls, `DEEPSEEK_TIMEOUT_SECONDS=40` and `CLI_TIMEOUT_SECONDS=90` keep the request below that limit.
