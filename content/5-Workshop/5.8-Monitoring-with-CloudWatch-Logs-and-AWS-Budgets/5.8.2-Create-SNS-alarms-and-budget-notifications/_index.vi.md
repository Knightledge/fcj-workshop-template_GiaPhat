---
title: "Tạo SNS alarms và thông báo ngân sách"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 5.8.2. </b> "
---

Tạo SNS topic cho cảnh báo, cho phép CloudWatch và Budgets publish vào topic, và đăng ký email của bạn:

```bash
TOPIC_ARN=arn:aws:sns:ap-southeast-2:515794172580:fabric-advisor-alerts

cat > /tmp/fabric-sns-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowOwner",
      "Effect": "Allow",
      "Principal": {"AWS": "arn:aws:iam::515794172580:root"},
      "Action": [
        "SNS:Publish", "SNS:Subscribe", "SNS:Unsubscribe",
        "SNS:GetTopicAttributes", "SNS:SetTopicAttributes",
        "SNS:AddPermission", "SNS:RemovePermission",
        "SNS:DeleteTopic", "SNS:ListSubscriptionsByTopic"
      ],
      "Resource": "$TOPIC_ARN"
    },
    {
      "Sid": "AllowCloudWatchPublish",
      "Effect": "Allow",
      "Principal": {"Service": "cloudwatch.amazonaws.com"},
      "Action": "SNS:Publish",
      "Resource": "$TOPIC_ARN",
      "Condition": {"StringEquals": {"aws:SourceOwner": "515794172580"}}
    },
    {
      "Sid": "AllowBudgetsPublish",
      "Effect": "Allow",
      "Principal": {"Service": "budgets.amazonaws.com"},
      "Action": "SNS:Publish",
      "Resource": "$TOPIC_ARN",
      "Condition": {"StringEquals": {"aws:SourceAccount": "515794172580"}}
    }
  ]
}
EOF

aws sns create-topic --name fabric-advisor-alerts --region ap-southeast-2
aws sns set-topic-attributes --topic-arn "$TOPIC_ARN" \
  --attribute-name Policy --attribute-value "$(cat /tmp/fabric-sns-policy.json)" \
  --region ap-southeast-2
aws sns subscribe --topic-arn "$TOPIC_ARN" --protocol email \
  --notification-endpoint <your-email> --region ap-southeast-2
```

Mở email xác nhận và nhấn **Confirm subscription**:

![Xác nhận đăng ký nhận thông báo Amazon SNS](../../../../images/5-Workshop/5.8-Monitoring-with-CloudWatch-Logs-and-AWS-Budgets/5.8.2-Create-SNS-alarms-and-budget-notifications/sns-subscription-confirmed.png)

Tạo bốn CloudWatch alarm: kiểm tra trạng thái EC2, CPU > 80%, bộ nhớ > 85% và ổ đĩa root > 80%. Có thể tạo trên console (CloudWatch → Alarms → Create alarm) theo các màn hình metric và điều kiện bên dưới, hoặc dùng lệnh CLI sau.

![Chọn metric cho cảnh báo CloudWatch](../../../../images/5-Workshop/5.8-Monitoring-with-CloudWatch-Logs-and-AWS-Budgets/5.8.2-Create-SNS-alarms-and-budget-notifications/alarm-select-metric.png)

![Cấu hình điều kiện và ngưỡng cảnh báo CloudWatch](../../../../images/5-Workshop/5.8-Monitoring-with-CloudWatch-Logs-and-AWS-Budgets/5.8.2-Create-SNS-alarms-and-budget-notifications/alarm-conditions.png)

```bash
REGION=ap-southeast-2
INSTANCE_ID=i-083a36cb824afef37
TOPIC_ARN=arn:aws:sns:ap-southeast-2:515794172580:fabric-advisor-alerts

aws cloudwatch put-metric-alarm --region $REGION \
  --alarm-name fabric-advisor-ec2-status-check \
  --alarm-description "EC2 status check failed" \
  --namespace AWS/EC2 --metric-name StatusCheckFailed \
  --dimensions Name=InstanceId,Value=$INSTANCE_ID \
  --statistic Maximum --period 60 --evaluation-periods 2 \
  --threshold 1 --comparison-operator GreaterThanOrEqualToThreshold \
  --treat-missing-data breaching --alarm-actions $TOPIC_ARN

aws cloudwatch put-metric-alarm --region $REGION \
  --alarm-name fabric-advisor-cpu-high \
  --alarm-description "CPU utilization above 80%" \
  --namespace AWS/EC2 --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=$INSTANCE_ID \
  --statistic Average --period 300 --evaluation-periods 2 \
  --threshold 80 --comparison-operator GreaterThanThreshold \
  --unit Percent --alarm-actions $TOPIC_ARN

aws cloudwatch put-metric-alarm --region $REGION \
  --alarm-name fabric-advisor-memory-high \
  --alarm-description "Memory usage above 85%" \
  --namespace FabricAdvisor --metric-name mem_used_percent \
  --dimensions Name=InstanceId,Value=$INSTANCE_ID \
  --statistic Average --period 300 --evaluation-periods 2 \
  --threshold 85 --comparison-operator GreaterThanThreshold \
  --unit Percent --treat-missing-data breaching --alarm-actions $TOPIC_ARN

aws cloudwatch put-metric-alarm --region $REGION \
  --alarm-name fabric-advisor-disk-high \
  --alarm-description "Root disk usage above 80%" \
  --namespace FabricAdvisor --metric-name disk_used_percent \
  --dimensions Name=InstanceId,Value=$INSTANCE_ID \
  --statistic Average --period 300 --evaluation-periods 2 \
  --threshold 80 --comparison-operator GreaterThanThreshold \
  --unit Percent --treat-missing-data breaching --alarm-actions $TOPIC_ARN

aws cloudwatch describe-alarms --region ap-southeast-2 \
  --query 'MetricAlarms[].{Name:AlarmName,State:StateValue,Metric:MetricName}'
```

![Danh sách cảnh báo CloudWatch đã cấu hình](../../../../images/5-Workshop/5.8-Monitoring-with-CloudWatch-Logs-and-AWS-Budgets/5.8.2-Create-SNS-alarms-and-budget-notifications/alarms-created.png)

Mở **Billing and Cost Management → Budgets**, chọn **My Monthly Cost Budget**, và chỉnh sửa cảnh báo. Các thông báo được cấu hình ở mức thực tế > 50%, 85%, 100% và dự báo > 100%, với subscriber là SNS topic hoặc email của bạn. Budget theo dõi mức dùng gộp; credit tài khoản có thể che khoản phí trên console.

![Giao diện quản lý ngân sách AWS Budgets](../../../../images/5-Workshop/5.8-Monitoring-with-CloudWatch-Logs-and-AWS-Budgets/5.8.2-Create-SNS-alarms-and-budget-notifications/budgets-panel.png)

![Cấu hình thông báo ngân sách AWS Budgets](../../../../images/5-Workshop/5.8-Monitoring-with-CloudWatch-Logs-and-AWS-Budgets/5.8.2-Create-SNS-alarms-and-budget-notifications/budget-notifications.png)

Gửi thông báo test để xác nhận nhận được mail:

```bash
aws sns publish \
  --topic-arn arn:aws:sns:ap-southeast-2:515794172580:fabric-advisor-alerts \
  --subject "Fabric Advisor test alert" \
  --message "Test notification from fabric-advisor monitoring." \
  --region ap-southeast-2
```

![Email thông báo cảnh báo từ Amazon SNS](../../../../images/5-Workshop/5.8-Monitoring-with-CloudWatch-Logs-and-AWS-Budgets/5.8.2-Create-SNS-alarms-and-budget-notifications/alert-email.png)

Lưu ý chi phí:

- Chi phí gộp dự kiến khoảng **$24-25/tháng** (`t3.small` + IPv4 công cộng/Elastic IP + 8 GB gp3 + CloudWatch); credit có thể làm giảm số tiền thực trả. Budget `$10` đóng vai trò cảnh báo sớm; tăng lên khoảng `$25` nếu muốn mức 100% tương ứng chi tiêu bình thường cả tháng.
- CloudWatch tốn khoảng **$1/tháng** cho hai custom metric, bốn alarm và lượng log nhỏ. Log retention cố định 14 ngày.
- Sử dụng DeepSeek API **không** nằm trong AWS Budgets; hãy đặt giới hạn/cảnh báo riêng trên nền tảng DeepSeek.
