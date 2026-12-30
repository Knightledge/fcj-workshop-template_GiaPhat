---
title: "Store the API key in SSM Parameter Store"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

Store the DeepSeek API key in SSM Parameter Store as a `SecureString`. Run this from your local machine with your admin AWS CLI profile:

```bash
aws ssm put-parameter \
  --name "/fabric-advisor/DEEPSEEK_API_KEY" \
  --type "SecureString" \
  --value "sk-..." \
  --region ap-southeast-2
```

Use `--overwrite` if you need to update an existing parameter. Never commit the key, paste it into the S3 bucket, or create a `.env` file on EC2.

Verify that the EC2 instance role can decrypt and read the parameter:

```bash
export DEEPSEEK_API_KEY=$(aws ssm get-parameter \
  --name /fabric-advisor/DEEPSEEK_API_KEY \
  --with-decryption --query Parameter.Value --output text \
  --region ap-southeast-2)
echo "length ${#DEEPSEEK_API_KEY}"
curl -s https://api.deepseek.com/user/balance \
  -H "Authorization: Bearer $DEEPSEEK_API_KEY"
```

Expected: a non-zero key length and JSON with `"is_available":true`. Avoid showing the real key value in screenshots or your report; the Parameter Store screenshot below masks it.

![API key configuration in SSM Parameter Store](../../images/5-Workshop/5.5-Store-the-API-key-in-SSM-Parameter-Store/parameter-store.png)

![API key verification output](../../images/5-Workshop/5.5-Store-the-API-key-in-SSM-Parameter-Store/verify-api-key.png)
