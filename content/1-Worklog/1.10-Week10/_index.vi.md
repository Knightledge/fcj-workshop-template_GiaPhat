---
title: "Worklog Tuần 10"
date: 2026-12-14
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

## Mục tiêu tuần 10

Nghiên cứu phương án triển khai front-end Fabric Advisor trên AWS.

## Công việc cần thực hiện trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| Thứ Hai, 14/12/2026 | Rà soát output front-end để xác nhận có thể host dưới dạng static site (HTML/CSS/JS). | 14/12/2026 | 14/12/2026 | [docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHost...](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html) |
| Thứ Ba, 15/12/2026 | Tìm hiểu cấu hình Amazon S3 static website hosting (bucket policy, public access, index document). | 15/12/2026 | 15/12/2026 | [docs.aws.amazon.com/cloudfront](https://docs.aws.amazon.com/cloudfront/) |
| Thứ Tư, 16/12/2026 | Tìm hiểu Amazon CloudFront để phân phối HTTPS và caching phía trước S3. | 16/12/2026 | 16/12/2026 | [aws.amazon.com/s3/pricing](https://aws.amazon.com/s3/pricing/) |
| Thứ Năm, 17/12/2026 | So sánh các phương án triển khai (chỉ S3 vs. S3 + CloudFront) xét về chi phí, bảo mật và độ đơn giản. | 17/12/2026 | 17/12/2026 | [aws.amazon.com/cloudfront/pricing](https://aws.amazon.com/cloudfront/pricing/) |
| Thứ Sáu, 18/12/2026 | Lập bản nháp kế hoạch triển khai và checklist cho front-end Fabric Advisor. | 18/12/2026 | 18/12/2026 | Team notes |

## Kết quả đạt được trong tuần 10

- Xác nhận front-end phù hợp để host tĩnh trên S3.
- Hiểu cấu hình S3 + CloudFront để phân phối HTTPS an toàn.
- Tạo được kế hoạch/checklist triển khai cho dự án.
