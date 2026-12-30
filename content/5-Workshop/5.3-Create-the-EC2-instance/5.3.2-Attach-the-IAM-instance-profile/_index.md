---
title: "Attach the IAM instance profile"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 5.3.2. </b> "
---

The EC2 instance must read the DeepSeek key from SSM Parameter Store and send logs/metrics to CloudWatch. Use an IAM role instead of storing AWS access keys on the server.

1. Open **IAM → Roles → Create role**.
2. Select trusted entity **AWS service → EC2**.
3. Role name: `fabric-advisor-ec2-role`. Description: *Allows fabric-advisor EC2 instance to call Systems Manager, CloudWatch, and read the DeepSeek API key from Parameter Store.*
4. Attach these AWS managed policies:
   - `AmazonSSMManagedInstanceCore` - SSM Session Manager and Run Command
   - `CloudWatchAgentServerPolicy` - CloudWatch agent
5. Create an inline policy named `fabric-advisor-ssm-read` with only `ssm:GetParameter` on the key parameter:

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

6. Create the role. Then open **EC2 → Instances → your instance → Actions → Security → Modify IAM role**, select `fabric-advisor-ec2-role`, and choose **Update IAM role**.

Keep the role minimal: the two managed policies above and the inline `ssm:GetParameter` permission only. Do not create access keys for the instance.

![Creating an IAM role for EC2](../../../images/5-Workshop/5.3-Create-the-EC2-instance/5.3.2-Attach-the-IAM-instance-profile/create-iam-role.png)

![IAM permissions policy configuration](../../../images/5-Workshop/5.3-Create-the-EC2-instance/5.3.2-Attach-the-IAM-instance-profile/iam-policy.png)

![IAM role and attached permissions](../../../images/5-Workshop/5.3-Create-the-EC2-instance/5.3.2-Attach-the-IAM-instance-profile/iam-role-attached.png)

![Attaching the IAM role to an EC2 instance](../../../images/5-Workshop/5.3-Create-the-EC2-instance/5.3.2-Attach-the-IAM-instance-profile/attach-iam-role.png)
