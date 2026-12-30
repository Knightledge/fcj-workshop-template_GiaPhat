---
title: "Create SNS alarms and budget notifications"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 5.8.2. </b> "
---

Create an SNS topic for alerts, allow CloudWatch and Budgets to publish to it, and subscribe your email address:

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

Open the confirmation email and click **Confirm subscription**:

![Amazon SNS subscription confirmation](../../../images/5-Workshop/5.8-Monitoring-with-CloudWatch-Logs-and-AWS-Budgets/5.8.2-Create-SNS-alarms-and-budget-notifications/sns-subscription-confirmed.png)

Create four CloudWatch alarms: EC2 status check, CPU > 80%, memory > 85% and root disk > 80%. You can create them in the console (CloudWatch → Alarms → Create alarm) using the metric and condition screens below, or with the CLI commands that follow.

![CloudWatch alarm metric selection](../../../images/5-Workshop/5.8-Monitoring-with-CloudWatch-Logs-and-AWS-Budgets/5.8.2-Create-SNS-alarms-and-budget-notifications/alarm-select-metric.png)

![CloudWatch alarm conditions and thresholds](../../../images/5-Workshop/5.8-Monitoring-with-CloudWatch-Logs-and-AWS-Budgets/5.8.2-Create-SNS-alarms-and-budget-notifications/alarm-conditions.png)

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

![Configured CloudWatch alarms](../../../images/5-Workshop/5.8-Monitoring-with-CloudWatch-Logs-and-AWS-Budgets/5.8.2-Create-SNS-alarms-and-budget-notifications/alarms-created.png)

Open **Billing and Cost Management → Budgets**, select **My Monthly Cost Budget**, and edit the alerts. Notifications are configured at actual > 50%, 85% and 100%, and forecasted > 100%, with your SNS topic or email as the subscriber. The budget monitors gross usage; account credits may mask charges in the console.

![AWS Budgets dashboard](../../../images/5-Workshop/5.8-Monitoring-with-CloudWatch-Logs-and-AWS-Budgets/5.8.2-Create-SNS-alarms-and-budget-notifications/budgets-panel.png)

![AWS Budgets notification configuration](../../../images/5-Workshop/5.8-Monitoring-with-CloudWatch-Logs-and-AWS-Budgets/5.8.2-Create-SNS-alarms-and-budget-notifications/budget-notifications.png)

Send a test notification to confirm delivery:

```bash
aws sns publish \
  --topic-arn arn:aws:sns:ap-southeast-2:515794172580:fabric-advisor-alerts \
  --subject "Fabric Advisor test alert" \
  --message "Test notification from fabric-advisor monitoring." \
  --region ap-southeast-2
```

![Amazon SNS alert notification email](../../../images/5-Workshop/5.8-Monitoring-with-CloudWatch-Logs-and-AWS-Budgets/5.8.2-Create-SNS-alarms-and-budget-notifications/alert-email.png)

Cost notes:

- Expected gross run rate is roughly **$24-25/month** (`t3.small` + public IPv4/Elastic IP + 8 GB gp3 + CloudWatch); credits may reduce the billed amount. A `$10` budget acts as an early warning; raise it to about `$25` if you want 100% to mean normal monthly spend.
- CloudWatch costs about **$1/month** for two custom metrics, four alarms and small log volume. Log retention is fixed at 14 days.
- DeepSeek API usage is **not** included in AWS Budgets; set a separate limit/alert in the DeepSeek platform.
