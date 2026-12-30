---
title: "Đẩy jar và server.js lên EC2"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 5.4.2. </b> "
---

Kết nối EC2 instance và cài các gói runtime:

```bash
ssh -i ~/.ssh/fabric-advisor.pem ubuntu@<EC2_PUBLIC_IP>
sudo apt update
sudo apt install -y openjdk-21-jre-headless nodejs npm awscli
java -version
node --version
aws --version
```

Từ **máy local**, tạo thư mục ứng dụng và copy hai file API:

```bash
KEY=~/.ssh/fabric-advisor.pem
HOST=ubuntu@<EC2_PUBLIC_IP>

ssh -i "$KEY" "$HOST" 'mkdir -p /home/ubuntu/fabric-advisor'
scp -i "$KEY" target/fabric-advisor.jar server.js \
  "$HOST":/home/ubuntu/fabric-advisor/
```

Kiểm tra trên EC2:

```bash
ls -la /home/ubuntu/fabric-advisor
```

Kết quả mong đợi: `fabric-advisor.jar` và `server.js`. `server.js` tự tìm jar trong thư mục của nó (hoặc `target/`, hoặc `JAR_FILE` nếu được đặt). Không copy front-end tĩnh hay cấu hình nginx lên EC2.
