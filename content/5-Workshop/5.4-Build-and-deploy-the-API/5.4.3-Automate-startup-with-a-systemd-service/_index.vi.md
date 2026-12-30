---
title: "Tự động khởi động bằng systemd service"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 5.4.3. </b> "
---

Tạo systemd unit để tự khởi động `node server.js` khi boot. Unit đọc DeepSeek key từ SSM Parameter Store lúc khởi động nên không có key nào được lưu trên ổ đĩa.

```bash
sudo vim /etc/systemd/system/fabric-advisor.service
```

Dán nội dung sau:

```ini
[Unit]
Description=Fabric Advisor API
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=ubuntu
WorkingDirectory=/home/ubuntu/fabric-advisor
Environment=SERVE_STATIC=off
Environment=MAX_CONCURRENT_REQUESTS=2
Environment=CORS_ORIGIN=https://fabric-advisor.aihoc.ai.vn
# Keep the total CLI time under Cloudflare's ~100 s proxied request limit.
Environment=DEEPSEEK_TIMEOUT_SECONDS=40
Environment=CLI_TIMEOUT_SECONDS=90
ExecStart=/bin/sh -c 'export DEEPSEEK_API_KEY=$(/usr/bin/aws ssm get-parameter --name /fabric-advisor/DEEPSEEK_API_KEY --with-decryption --region ap-southeast-2 --query Parameter.Value --output text) && exec /usr/bin/node /home/ubuntu/fabric-advisor/server.js'
Restart=always
RestartSec=3
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

Nạp và khởi động service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now fabric-advisor
sudo systemctl status fabric-advisor --no-pager
sudo ss -ltnp | grep ':3000'
curl -sS http://127.0.0.1:3000/api/health
```

Kết quả mong đợi: service `active (running)`, Node lắng nghe trên `127.0.0.1:3000`, và `/api/health` trả JSON có `"provider":"deepseek"` và `"deepseekKeySet":true`. `SERVE_STATIC=off` nghĩa là EC2 chỉ phục vụ API; giao diện nằm trên S3.

![Trạng thái systemd service của Fabric Advisor](../../../../images/5-Workshop/5.4-Build-and-deploy-the-API/5.4.3-Automate-startup-with-a-systemd-service/systemd-service-status.png)
