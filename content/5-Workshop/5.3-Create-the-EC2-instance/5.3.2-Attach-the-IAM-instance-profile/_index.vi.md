---
title: "Gắn IAM instance profile"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 5.3.2. </b> "
---

EC2 instance cần đọc DeepSeek key từ SSM Parameter Store và gửi log/metric lên CloudWatch. Hãy dùng IAM role thay vì lưu AWS access key trên server.

1. Mở **IAM → Roles → Create role**.
2. Chọn trusted entity **AWS service → EC2**.
3. Role name: `fabric-advisor-ec2-role`. Description: *Allows fabric-advisor EC2 instance to call Systems Manager, CloudWatch, and read the DeepSeek API key from Parameter Store.*
4. Gắn các AWS managed policies:
   - `AmazonSSMManagedInstanceCore` - SSM Session Manager và Run Command
   - `CloudWatchAgentServerPolicy` - CloudWatch agent
5. Tạo inline policy tên `fabric-advisor-ssm-read`, chỉ cho phép `ssm:GetParameter` trên parameter của key:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ssm:GetParameter",
      "Resource": "arn:aws:ssm:ap-southeast-2:515794172580:parameter/fabric-advisor/DEEPSEEK_API_KEY"
    }
  ]
}
```

6. Tạo role. Sau đó mở **EC2 → Instances → instance của bạn → Actions → Security → Modify IAM role**, chọn `fabric-advisor-ec2-role`, rồi chọn **Update IAM role**.

Giữ role ở quyền tối thiểu: hai managed policy trên và quyền inline `ssm:GetParameter` mà thôi. Không tạo access key cho instance.

![Tạo IAM role cho EC2](../../../../images/5-Workshop/5.3-Create-the-EC2-instance/5.3.2-Attach-the-IAM-instance-profile/create-iam-role.png)

![Cấu hình chính sách quyền truy cập IAM](../../../../images/5-Workshop/5.3-Create-the-EC2-instance/5.3.2-Attach-the-IAM-instance-profile/iam-policy.png)

![IAM role và các quyền đã được gắn](../../../../images/5-Workshop/5.3-Create-the-EC2-instance/5.3.2-Attach-the-IAM-instance-profile/iam-role-attached.png)

![Gắn IAM role vào EC2 instance](../../../../images/5-Workshop/5.3-Create-the-EC2-instance/5.3.2-Attach-the-IAM-instance-profile/attach-iam-role.png)
