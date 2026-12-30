---
title: "Tạo S3 bucket và bật static website hosting"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 5.6.1. </b> "
---

Chạy các lệnh này từ thư mục gốc repository trên máy local. Tên bucket phải trùng với hostname tùy chỉnh để dùng S3 static website hosting.

```bash
cd /path/to/fabric-intent-extractor-step-2
BUCKET=fabric-advisor.aihoc.ai.vn
REGION=ap-southeast-2

aws s3 mb s3://$BUCKET --region $REGION
aws s3 website s3://$BUCKET/ --index-document index.html

aws s3api put-public-access-block --bucket $BUCKET \
  --public-access-block-configuration 'BlockPublicAcls=false,IgnorePublicAcls=false,BlockPublicPolicy=false,RestrictPublicBuckets=false'

cat > /tmp/bucket-policy.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "PublicReadGetObject",
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::fabric-advisor.aihoc.ai.vn/*"
  }]
}
EOF
aws s3api put-bucket-policy --bucket $BUCKET --policy file:///tmp/bucket-policy.json

aws s3 sync . s3://$BUCKET/ --region $REGION --exclude "*" \
  --include "index.html" --include "app.js" \
  --include "styles.css" --include "Imgs/*"
```

Lưu ý:

- Bucket policy chỉ cho phép public `s3:GetObject`; `ListBucket` vẫn bị từ chối.
- Chỉ upload file front-end. Không upload `.env`, `server.js`, `fabric-advisor.jar`, `pending-mappings.jsonl`, `src/` hay file workshop/báo cáo.
- Kiểm tra website endpoint:

```bash
aws s3api get-bucket-website --bucket $BUCKET
curl -sSI http://fabric-advisor.aihoc.ai.vn.s3-website-ap-southeast-2.amazonaws.com | head -5
```
