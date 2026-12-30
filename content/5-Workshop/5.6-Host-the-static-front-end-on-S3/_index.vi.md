---
title: "Host front-end tĩnh trên S3"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

Front-end là một site tĩnh (`index.html`, `app.js`, `styles.css`, `Imgs/`). Hãy host nó trong S3 bucket có tên trùng với tên miền tùy chỉnh và đặt Cloudflare phía trước để có HTTPS. API vẫn nằm trên EC2 tại `https://api.aihoc.ai.vn`.
