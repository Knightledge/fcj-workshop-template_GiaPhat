---
title: "Các bước chuẩn bị"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

#### Tổng quan môi trường AWS

Trước khi triển khai ứng dụng, môi trường AWS và các tài nguyên cần thiết phải được chuẩn bị và kiểm tra. Dự án sử dụng Region **Asia Pacific (Sydney)** (`ap-southeast-2`) và tài khoản AWS `515794172580`. Các tài nguyên AWS và dịch vụ bên ngoài sau được dùng để host và vận hành ứng dụng:

| Tài nguyên AWS | Tên / Cấu hình | Mục đích |
|---|---|---|
| Amazon EC2 | `fabric-advisor-web-server` (`i-083a36cb824afef37`) - Ubuntu 26.04 LTS, `t3.small`, 8 GB gp3 | Chạy Node.js API (`server.js`) và backend Java (`fabric-advisor.jar`). |
| Elastic IP | `13.236.58.156` (`eipalloc-0aba7c8f013c974c8`) | Cung cấp địa chỉ IPv4 công cộng cố định cho SSH và kết nối Internet ra ngoài. |
| Amazon S3 | `fabric-advisor.aihoc.ai.vn` - static website hosting, public-read `s3:GetObject` | Lưu các file front-end tĩnh (`index.html`, `app.js`, `styles.css`, `Imgs/`). |
| AWS Systems Manager Parameter Store | `/fabric-advisor/DEEPSEEK_API_KEY` (`SecureString`, `ap-southeast-2`) | Lưu DeepSeek API key an toàn; systemd đọc khi khởi động nên không lưu key trên EC2. |
| IAM Role | `fabric-advisor-ec2-role` - `AmazonSSMManagedInstanceCore`, `CloudWatchAgentServerPolicy`, inline `fabric-advisor-ssm-read` | Cấp quyền cho EC2 instance dùng SSM, CloudWatch và chỉ đọc parameter DeepSeek. |
| Security Group | `launch-wizard-4` (`sg-01c25f3cdb0ba6980`) - inbound SSH 22 chỉ từ IP tin cậy; không mở 80/443/3000 | Kiểm soát lưu lượng mạng vào/ra của EC2 instance. |
| Amazon CloudWatch | Log group `/fabric-advisor/app` (lưu 14 ngày), namespace `FabricAdvisor`, bốn alarm `fabric-advisor-*` | Thu thập log journald, metric bộ nhớ/ổ đĩa và gửi cảnh báo. |
| Amazon SNS | `fabric-advisor-alerts` (`arn:aws:sns:ap-southeast-2:515794172580:fabric-advisor-alerts`) | Gửi email thông báo từ CloudWatch alarm và AWS Budgets. |
| AWS Budgets | `My Monthly Cost Budget` - `$10`/tháng, cảnh báo actual 50/85/100% và forecasted 100% | Theo dõi và kiểm soát chi phí AWS. |
| Cloudflare DNS | Zone `aihoc.ai.vn` - CNAME proxied `fabric-advisor` → S3 website endpoint; `api` → tunnel | Cung cấp tên miền HTTPS cho front-end và API. |
| Cloudflare Tunnel | `fabric-advisor` - public hostname `api.aihoc.ai.vn` → `http://127.0.0.1:3000` | Công khai API mà không cần mở cổng inbound trên EC2. |
| DeepSeek API | Dịch vụ LLM bên ngoài (API key lưu trong SSM) | Cung cấp model cho `fabric-advisor.jar` để trích xuất ý định và phân tích vải. |

Các tài nguyên AWS trên đã được cấp phát sẵn cho triển khai Fabric Advisor. Vì vậy, phần này tập trung vào việc kiểm tra môi trường hiện có thay vì tạo trùng tài nguyên.

![Sơ đồ kiến trúc triển khai FabricAdvisor AI trên AWS](../../../images/fabricadvisor-architecture.png)

#### Các bước chuẩn bị

- Tài khoản AWS có quyền với EC2, IAM, S3, SSM, CloudWatch, SNS và AWS Budgets
- AWS CLI đã cấu hình cho region `ap-southeast-2`
- Tên miền được quản lý trên Cloudflare (`aihoc.ai.vn` trong workshop này)
- DeepSeek API key (`sk-...`)
- EC2 key pair (workshop này dùng `fabric-advisor.pem`)
- Máy local có JDK 21+, Maven, Node.js, Git, AWS CLI và SSH/scp
- Quyền truy cập Cloudflare Zero Trust dashboard để tạo tunnel

Kiểm tra công cụ và quyền trên máy local:

```bash
aws sts get-caller-identity
aws configure get region
mvn -version
node --version
chmod 600 ~/.ssh/fabric-advisor.pem
```

Region mong đợi là `ap-southeast-2`. Trong triển khai này chúng ta **không** dùng nginx hay CloudFront: front-end được phục vụ từ S3 thông qua Cloudflare, còn API được công khai bằng Cloudflare Tunnel.
