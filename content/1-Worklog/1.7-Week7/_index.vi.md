---
title: "Worklog Tuần 7"
date: 2026-11-23
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

## Mục tiêu tuần 7

Nghiên cứu luồng xử lý backend và hiểu sâu hơn về module trích xuất ý định bằng AI.

## Công việc cần thực hiện trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| Thứ Hai, 23/11/2026 | Tìm hiểu entry point Java CLI (FabricExtractorCli) và 3 giai đoạn xử lý (trích xuất ý định, xếp hạng, phân tích). | 23/11/2026 | 23/11/2026 | Fabric Advisor repository (README) |
| Thứ Ba, 24/11/2026 | Rà soát cách backend kết nối với cấu hình local Llama (llama-server) / DeepSeek API. | 24/11/2026 | 24/11/2026 | [docs.oracle.com/en/java](https://docs.oracle.com/en/java/) |
| Thứ Tư, 25/11/2026 | Xem xét định dạng prompt/input dùng cho trích xuất ý định và các trường JSON đầu ra có cấu trúc. | 25/11/2026 | 25/11/2026 | [github.com/ggerganov/llama.cpp](https://github.com/ggerganov/llama.cpp) |
| Thứ Năm, 26/11/2026 | Kiểm thử backend/CLI với các yêu cầu vải tiếng Việt mẫu và quan sát kết quả đầu ra. | 26/11/2026 | 26/11/2026 | [www.sqlite.org/docs.html](https://www.sqlite.org/docs.html) |
| Thứ Sáu, 27/11/2026 | Ghi chép các vấn đề và trường hợp biên (ví dụ: input mơ hồ, thiếu trường dữ liệu) để cải thiện sau. | 27/11/2026 | 27/11/2026 | Team notes |

## Kết quả đạt được trong tuần 7

- Hiểu được luồng xử lý 3 giai đoạn của backend và cơ chế trích xuất ý định.
- Xác minh hành vi backend với các yêu cầu tiếng Việt mẫu.
- Ghi chép các trường hợp biên để định hướng cải thiện.
