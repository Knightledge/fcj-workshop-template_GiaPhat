---
title: "Tạo tunnel và public hostname cho api.aihoc.ai.vn"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 5.7.1. </b> "
---

Ban đầu chúng em thử dùng CloudFront phía trước triển khai, nhưng tạo distribution thất bại vì tài khoản AWS phải được xác minh trước khi thêm tài nguyên CloudFront. Chúng em chuyển sang Cloudflare Tunnel - phù hợp hơn với kiến trúc này: TLS miễn phí, không cần cổng inbound và định tuyến trực tiếp tới API tại `127.0.0.1:3000`.

![Lỗi khi tạo CloudFront distribution](../../../../images/5-Workshop/5.7-Expose-the-API-with-Cloudflare-Tunnel/5.7.1-Create-the-tunnel-and-public-hostname-for-api-aihoc-ai-vn/cloudfront-error.png)

Cài `cloudflared` trên EC2:

```bash
sudo apt install cloudflared
# If apt cannot locate the package, add Cloudflare's repository first:
sudo mkdir -p --mode=0755 /usr/share/keyrings
curl -fsSL https://pkg.cloudflare.com/cloudflare-main.gpg | sudo tee /usr/share/keyrings/cloudflare-main.gpg >/dev/null
echo 'deb [signed-by=/usr/share/keyrings/cloudflare-main.gpg] https://pkg.cloudflare.com/cloudflared any main' | sudo tee /etc/apt/sources.list.d/cloudflared.list
sudo apt-get update && sudo apt-get install -y cloudflared
```

Tạo một tunnel **riêng** trong Cloudflare Zero Trust dashboard: **Networks → Tunnels → Create a tunnel → Cloudflared**, đặt tên `fabric-advisor`, và copy token. Không dùng lại token của tunnel trên máy khác, vì Cloudflare sẽ cân bằng tải mọi hostname qua cả hai máy. Coi token như mật khẩu - không commit hay đưa vào ảnh chụp màn hình; ảnh bên dưới đã che token.

```bash
sudo cloudflared service install <TUNNEL_TOKEN>
sudo systemctl status cloudflared --no-pager
```

![Cài đặt cloudflared trên EC2](../../../../images/5-Workshop/5.7-Expose-the-API-with-Cloudflare-Tunnel/5.7.1-Create-the-tunnel-and-public-hostname-for-api-aihoc-ai-vn/install-cloudflared.png)

![Trạng thái dịch vụ cloudflared](../../../../images/5-Workshop/5.7-Expose-the-API-with-Cloudflare-Tunnel/5.7.1-Create-the-tunnel-and-public-hostname-for-api-aihoc-ai-vn/cloudflared-status.png)

Trong tunnel, mở **Public Hostname → Add a public hostname**:

- **Subdomain**: `api`
- **Domain**: `aihoc.ai.vn`
- **Service**: `HTTP` → `127.0.0.1:3000`

Lưu route. Cloudflare tự tạo bản ghi DNS proxied `api` → `<tunnel-id>.cfargotunnel.com`.

![Cấu hình public hostname của Cloudflare Tunnel](../../../../images/5-Workshop/5.7-Expose-the-API-with-Cloudflare-Tunnel/5.7.1-Create-the-tunnel-and-public-hostname-for-api-aihoc-ai-vn/cloudflare-public-hostname.png)

Kiểm tra API qua tunnel:

```bash
curl -sS http://127.0.0.1:3000/api/health
curl -sS https://api.aihoc.ai.vn/api/health
```

Lưu ý: request qua Cloudflare proxy có giới hạn timeout khoảng 100 giây trên gói Free/Pro (HTTP 524). Vì `analyze:true` gọi DeepSeek hai lần, `DEEPSEEK_TIMEOUT_SECONDS=40` và `CLI_TIMEOUT_SECONDS=90` giữ request dưới giới hạn này.
