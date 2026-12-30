---
title: "Push the jar and server.js to EC2"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 5.4.2. </b> "
---

Connect to the EC2 instance and install the runtime packages:

```bash
ssh -i ~/.ssh/fabric-advisor.pem ubuntu@<EC2_PUBLIC_IP>
sudo apt update
sudo apt install -y openjdk-21-jre-headless nodejs npm awscli
java -version
node --version
aws --version
```

From your **local machine**, create the application directory and copy the two API files:

```bash
KEY=~/.ssh/fabric-advisor.pem
HOST=ubuntu@<EC2_PUBLIC_IP>

ssh -i "$KEY" "$HOST" 'mkdir -p /home/ubuntu/fabric-advisor'
scp -i "$KEY" target/fabric-advisor.jar server.js \
  "$HOST":/home/ubuntu/fabric-advisor/
```

Verify on EC2:

```bash
ls -la /home/ubuntu/fabric-advisor
```

Expected: `fabric-advisor.jar` and `server.js`. `server.js` resolves the jar from its own directory (or `target/`, or `JAR_FILE` if set). Do not copy the static front-end or nginx configuration to EC2.
