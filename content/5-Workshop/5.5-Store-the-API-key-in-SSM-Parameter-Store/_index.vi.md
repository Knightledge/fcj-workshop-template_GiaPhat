---
title: "Lưu API key trong SSM Parameter Store"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

Lưu DeepSeek API key vào SSM Parameter Store dưới dạng `SecureString`. Chạy lệnh từ máy local với AWS CLI admin của bạn:

```bash
aws ssm put-parameter \
  --name "/fabric-advisor/DEEPSEEK_API_KEY" \
  --type "SecureString" \
  --value "sk-..." \
  --region ap-southeast-2
```

Thêm `--overwrite` nếu cần cập nhật parameter đã tồn tại. Không commit key, không đưa key lên S3 bucket, và không tạo file `.env` trên EC2.

Kiểm tra EC2 instance role có thể giải mã và đọc parameter:

```bash
export DEEPSEEK_API_KEY=$(aws ssm get-parameter \
  --name /fabric-advisor/DEEPSEEK_API_KEY \
  --with-decryption --query Parameter.Value --output text \
  --region ap-southeast-2)
echo "length ${#DEEPSEEK_API_KEY}"
curl -s https://api.deepseek.com/user/balance \
  -H "Authorization: Bearer $DEEPSEEK_API_KEY"
```

Kết quả mong đợi: độ dài key khác 0 và JSON có `"is_available":true`. Tránh để lộ giá trị key thật trong ảnh chụp màn hình hoặc báo cáo; ảnh Parameter Store bên dưới đã che giá trị.

![Cấu hình API key trong SSM Parameter Store](../../../images/5-Workshop/5.5-Store-the-API-key-in-SSM-Parameter-Store/parameter-store.png)

![Kết quả kiểm tra cấu hình API key](../../../images/5-Workshop/5.5-Store-the-API-key-in-SSM-Parameter-Store/verify-api-key.png)
