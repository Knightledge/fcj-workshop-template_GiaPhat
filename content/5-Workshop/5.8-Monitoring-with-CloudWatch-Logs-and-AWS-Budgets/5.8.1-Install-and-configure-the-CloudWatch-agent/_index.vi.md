---
title: "Cài đặt và cấu hình CloudWatch agent"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 5.8.1. </b> "
---

IAM role ở phần 5.3.2 đã có sẵn `CloudWatchAgentServerPolicy`. Cài agent trên Ubuntu; cần phiên bản **1.300070.0 trở lên** để hỗ trợ thu thập log `journald`.

```bash
sudo apt update
sudo apt install -y amazon-cloudwatch-agent
/opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent --version
```

Bạn cũng có thể cài và cấu hình agent từ CloudWatch console (**CloudWatch → Getting Started → CloudWatch Agent → Install and configure agent**), chọn instance và cho phép gắn `CloudWatchAgentServerPolicy`.

![Màn hình cài đặt Amazon CloudWatch agent](../../../../images/5-Workshop/5.8-Monitoring-with-CloudWatch-Logs-and-AWS-Budgets/5.8.1-Install-and-configure-the-CloudWatch-agent/cloudwatch-agent.png)

![Thiết lập và cấu hình CloudWatch agent](../../../../images/5-Workshop/5.8-Monitoring-with-CloudWatch-Logs-and-AWS-Budgets/5.8.1-Install-and-configure-the-CloudWatch-agent/cloudwatch-agent-setup.png)

Tạo file `/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json`:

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

Kiểm tra JSON và khởi động agent:

```bash
python3 -m json.tool /opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json >/dev/null && echo "JSON OK"
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
  -a fetch-config -m ec2 -s \
  -c file:/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json
sudo systemctl enable --now amazon-cloudwatch-agent
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a status
```

Kết quả mong đợi: `"status": "running"` và `"configstatus": "configured"`.

Kiểm tra từ **máy local** bằng AWS CLI admin (EC2 instance role cố ý không có quyền đọc log/metric):

```bash
aws logs describe-log-groups --log-group-name-prefix /fabric-advisor --region ap-southeast-2
aws logs tail /fabric-advisor/app --since 10m --region ap-southeast-2
aws cloudwatch list-metrics --namespace FabricAdvisor --region ap-southeast-2
```

Agent tự tạo log group `/fabric-advisor/app` khi có event đầu tiên và áp dụng retention 14 ngày. Bộ thu `journald` bắt đầu từ thời điểm hiện tại, nên nếu chưa thấy log hãy restart `fabric-advisor` (`sudo systemctl restart fabric-advisor`). Metric cần khoảng một phút để xuất hiện.

![CloudWatch log group của Fabric Advisor](../../../../images/5-Workshop/5.8-Monitoring-with-CloudWatch-Logs-and-AWS-Budgets/5.8.1-Install-and-configure-the-CloudWatch-agent/cloudwatch-log-group.png)
