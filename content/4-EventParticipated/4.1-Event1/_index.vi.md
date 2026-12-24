---
title: "Sự kiện 1"
date: 2026-10-24
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Bài thu hoạch: “Meetup First Cloud AI Journey”

**Thời gian:** 9:00, ngày 24/10/2026
**Địa điểm:** Lầu 26, Bitexco Financial Tower

### Mục đích của sự kiện

- Chia sẻ kiến thức thực tế về Cloud và AI Agent từ các kỹ sư doanh nghiệp
- Giới thiệu giải pháp trên AWS về voice AI, chia sẻ tài nguyên, kiểm thử bảo mật và triển khai agent
- Tạo sân chơi để cộng đồng và sinh viên học hỏi, kết nối

### Danh sách diễn giả

- **Anh Kiệt Trần** – Revve AI
- **Anh Long Huỳnh** – Styl Solution
- **Anh Thịnh Nguyễn** – Styl Solution
- **Anh Xuân An** – Leader AWS Student Builder Group HCMUTE
- **Anh Khoa Kiều** – Tech Lead ACB
- **Anh Nghi Danh** – AWS Community Builder

### Nội dung nổi bật

#### Session 1: Hear, Think, Speak – Building a Vietnamese voice-AI contact center on AWS

- Kiến trúc Voice AI với độ trễ giảm xuống khoảng 1,8 giây để hội thoại mượt hơn
- Live demo: AI gọi điện bằng tiếng Việt để phỏng vấn sơ tuyển vị trí Cloud Engineer

#### Session 2: AWS Resource Access Manager

- Chia sẻ tài nguyên an toàn giữa các tài khoản trong AWS Organizations
- Tiết kiệm chi phí và quản trị mạng tập trung
- Kết hợp IAM policy với SCP để không ai vượt quá trần quyền hạn

#### Session 3: AWS Pentest với AWS Continuum / Security Agent

- Đánh giá an toàn hạ tầng từ sớm, gồm review code Terraform
- Gắn trực tiếp vào pull request trên GitLab/GitHub để bắt lỗi
- Security Agent đóng vai người dùng thực để pentest tự động trên môi trường SIT/UAT trước khi deploy thật

#### Session 4: Amazon Bedrock AgentCore

- Hai nền tảng đưa Agent lên production: Agent Runtime và Memory
- Agent Runtime: chạy agent trên MicroVM, hướng đến tiết kiệm chi phí
- Memory: phân tầng Short-term đồng bộ và Long-term bất đồng bộ để Agent hiểu sâu ngữ cảnh người dùng

#### Session 5: Kiro Crew

- Để AI Agent chạy 24/7 hỗ trợ review code và kiểm tra hệ thống
- Artifacts: tự động thu thập dữ liệu việc làm thực tế và dựng biểu đồ ngay trong khung chat
- Context Window: Auto Compact khi ngữ cảnh chạm 70–90%, và Break down context để xem lượng token của từng thành phần
- Memory và Guardrails: dọn memory cũ để tránh phình chi phí, chặn AI tự ý xóa hạ tầng hoặc làm lộ secret/credential

### Những gì học được

#### Tư duy thiết kế

- Tốc độ phản hồi ảnh hưởng lớn đến trải nghiệm, nhất là với ứng dụng giọng nói
- Bảo mật cần được kiểm tra từ sớm, không đợi đến sau khi triển khai
- AI Agent cần giới hạn rõ ràng, không chỉ cần năng lực

#### Kiến trúc kỹ thuật

- Độ trễ là mục tiêu thiết kế quan trọng của voice AI
- IAM policy và SCP phối hợp để kiểm soát quyền giữa nhiều tài khoản
- Short-term và Long-term memory phục vụ các mục đích khác nhau
- Quản lý context và memory giúp kiểm soát token và chi phí

### Ứng dụng vào công việc

- Thiết lập guardrails và bảo vệ credential khi dùng AI Agent
- Theo dõi context và lượng token khi làm việc với công cụ AI
- Review code hạ tầng trước khi deploy
- Cân nhắc AWS Resource Access Manager khi nhiều tài khoản cần dùng chung tài nguyên

### Trải nghiệm trong sự kiện

Tham gia meetup **“First Cloud AI Journey”** là một trải nghiệm đáng nhớ, giúp em thấy kiến thức thực tế rộng lớn và thú vị.

#### Học hỏi từ các diễn giả
- Các anh Tech Lead và kỹ sư chia sẻ cách ứng dụng Cloud và AI Agent qua 5 session.

#### Demo và trải nghiệm kỹ thuật
- Cuộc gọi phỏng vấn bằng voice AI tiếng Việt rất ấn tượng và tự nhiên.

#### Trao đổi
- Kiro Crew là session em tâm đắc nhất, phần hỏi đáp kỹ thuật cuối giờ rất cuốn hút.

#### Bài học rút ra
- Em cần tự tin giao lưu hơn, chủ động kết nối và nỗ lực học hỏi.
- Em xin cảm ơn các anh speaker và ban tổ chức đã tạo ra sân chơi công nghệ cho cộng đồng và sinh viên.

#### Một số hình ảnh khi tham gia sự kiện
![First Cloud AI Journey Meetup](/fcj-workshop-template_GiaPhat/images/4-EventParticipated/4.1-Event1/24_10_26.jpg)
