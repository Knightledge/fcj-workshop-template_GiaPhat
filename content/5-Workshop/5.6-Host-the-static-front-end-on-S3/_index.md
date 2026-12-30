---
title: "Host the static front-end on S3"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

The front-end is a static site (`index.html`, `app.js`, `styles.css`, `Imgs/`). Host it in an S3 bucket named after the custom domain and put Cloudflare in front for HTTPS. The API remains on EC2 at `https://api.aihoc.ai.vn`.
