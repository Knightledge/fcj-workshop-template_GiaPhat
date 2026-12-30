---
title: "Workshop"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Triển khai FabricAdvisor AI trên AWS

#### Tổng quan

**Fabric Advisor** là trợ lý AI gợi ý vải. Người dùng mô tả loại vải cần tìm bằng tiếng Việt - ví dụ: “Tìm vải may áo sơ mi mùa hè, giá dưới 200k” - ứng dụng sẽ trích xuất ý định, tìm kiếm trong danh mục vải, xếp hạng các loại vải phù hợp và giải thích lựa chọn tốt nhất.

Trong workshop này, bạn triển khai ứng dụng lên AWS với front-end tĩnh trên Amazon S3 và API Node.js/Java trên Amazon EC2. Front-end được phục vụ qua Cloudflare DNS tại `https://fabric-advisor.aihoc.ai.vn`, còn API được công khai tại `https://api.aihoc.ai.vn` bằng Cloudflare Tunnel mà không cần mở cổng inbound trên EC2. DeepSeek API key được lưu an toàn trong AWS Systems Manager Parameter Store, và instance được giám sát bằng CloudWatch logs, metrics, alarms và AWS Budgets.

#### Nội dung

1. [Giới thiệu](5.1-introduction/)
2. [Các bước chuẩn bị](5.2-prerequisites/)
3. [Tạo EC2 instance](5.3-create-the-ec2-instance/)
    1. [Khởi chạy EC2 và cấu hình security group](5.3-create-the-ec2-instance/5.3.1-launch-ec2-and-configure-the-security-group/)
    2. [Gắn IAM instance profile](5.3-create-the-ec2-instance/5.3.2-attach-the-iam-instance-profile/)
    3. [Cấp phát và liên kết Elastic IP](5.3-create-the-ec2-instance/5.3.3-allocate-and-associate-an-elastic-ip/)
4. [Build và triển khai API](5.4-build-and-deploy-the-api/)
    1. [Biên dịch fabric-advisor.jar tại máy local](5.4-build-and-deploy-the-api/5.4.1-compile-fabric-advisor-jar-locally/)
    2. [Đẩy jar và server.js lên EC2](5.4-build-and-deploy-the-api/5.4.2-push-the-jar-and-server-js-to-ec2/)
    3. [Tự động khởi động bằng systemd service](5.4-build-and-deploy-the-api/5.4.3-automate-startup-with-a-systemd-service/)
5. [Lưu API key trong SSM Parameter Store](5.5-store-the-api-key-in-ssm-parameter-store/)
6. [Host front-end tĩnh trên S3](5.6-host-the-static-front-end-on-s3/)
    1. [Tạo S3 bucket và bật static website hosting](5.6-host-the-static-front-end-on-s3/5.6.1-create-the-s3-bucket-and-enable-static-website-hosting/)
    2. [Cấu hình CORS](5.6-host-the-static-front-end-on-s3/5.6.2-configure-cors-settings/)
    3. [Tạo bản ghi CNAME trong Cloudflare DNS](5.6-host-the-static-front-end-on-s3/5.6.3-create-the-cname-record-in-cloudflare-dns/)
7. [Công khai API bằng Cloudflare Tunnel](5.7-expose-the-api-with-cloudflare-tunnel/)
    1. [Tạo tunnel và public hostname cho api.aihoc.ai.vn](5.7-expose-the-api-with-cloudflare-tunnel/5.7.1-create-the-tunnel-and-public-hostname-for-api-aihoc-ai-vn/)
8. [Giám sát với CloudWatch, Logs và AWS Budgets](5.8-monitoring-with-cloudwatch-logs-and-aws-budgets/)
    1. [Cài đặt và cấu hình CloudWatch agent](5.8-monitoring-with-cloudwatch-logs-and-aws-budgets/5.8.1-install-and-configure-the-cloudwatch-agent/)
    2. [Tạo SNS alarms và thông báo ngân sách](5.8-monitoring-with-cloudwatch-logs-and-aws-budgets/5.8.2-create-sns-alarms-and-budget-notifications/)
9. [Kiểm tra triển khai end-to-end](5.9-verify-the-deployment-end-to-end/)
10. [Dọn dẹp tài nguyên](5.10-clean-up/)
