---
title: "Install and configure the CloudWatch agent"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 5.8.1. </b> "
---

The IAM role from section 5.3.2 already includes `CloudWatchAgentServerPolicy`. Install the agent on Ubuntu; version **1.300070.0 or newer** is required for native `journald` log collection.

```bash
sudo apt update
sudo apt install -y amazon-cloudwatch-agent
/opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent --version
```

You can also install and configure the agent from the CloudWatch console (**CloudWatch → Getting Started → CloudWatch Agent → Install and configure agent**), selecting the instance and allowing it to attach `CloudWatchAgentServerPolicy`.

![Amazon CloudWatch agent installation screen](../../../images/5-Workshop/5.8-Monitoring-with-CloudWatch-Logs-and-AWS-Budgets/5.8.1-Install-and-configure-the-CloudWatch-agent/cloudwatch-agent.png)

![CloudWatch agent setup and configuration](../../../images/5-Workshop/5.8-Monitoring-with-CloudWatch-Logs-and-AWS-Budgets/5.8.1-Install-and-configure-the-CloudWatch-agent/cloudwatch-agent-setup.png)

Create `/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json`:

```bash
sudo vim /opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json
```

```json
{
  "agent": { "metrics_collection_interval": 60 },
  "metrics": {
    "namespace": "FabricAdvisor",
    "append_dimensions": { "InstanceId": "${aws:InstanceId}" },
    "aggregation_dimensions": [["InstanceId"]],
    "metrics_collected": {
      "mem": {
        "measurement": ["mem_used_percent"],
        "metrics_collection_interval": 60
      },
      "disk": {
        "measurement": ["disk_used_percent"],
        "resources": ["/"],
        "drop_device": true,
        "metrics_collection_interval": 60
      }
    }
  },
  "logs": {
    "logs_collected": {
      "journald": {
        "collect_list": [
          {
            "units": ["fabric-advisor.service", "cloudflared.service"],
            "priority": "info",
            "log_group_name": "/fabric-advisor/app",
            "log_stream_name": "{instance_id}",
            "retention_in_days": 14
          }
        ]
      }
    }
  }
}
```

Validate and start the agent:

```bash
python3 -m json.tool /opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json >/dev/null && echo "JSON OK"
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
  -a fetch-config -m ec2 -s \
  -c file:/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json
sudo systemctl enable --now amazon-cloudwatch-agent
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a status
```

Expected: `"status": "running"` and `"configstatus": "configured"`.

Verify from your **local machine** using your admin CLI profile (the EC2 instance role intentionally cannot read logs/metrics):

```bash
aws logs describe-log-groups --log-group-name-prefix /fabric-advisor --region ap-southeast-2
aws logs tail /fabric-advisor/app --since 10m --region ap-southeast-2
aws cloudwatch list-metrics --namespace FabricAdvisor --region ap-southeast-2
```

The agent creates `/fabric-advisor/app` automatically on the first pushed event and applies 14-day retention. The `journald` collector starts from the current time, so restart `fabric-advisor` if no events appear yet (`sudo systemctl restart fabric-advisor`). Metrics take about one minute to appear.

![CloudWatch log group for Fabric Advisor](../../../images/5-Workshop/5.8-Monitoring-with-CloudWatch-Logs-and-AWS-Budgets/5.8.1-Install-and-configure-the-CloudWatch-agent/cloudwatch-log-group.png)
