---
title: "Đề xuất dự án"
date: 2026-12-24
weight: 2
chapter: false
pre: "<b> 2. </b>"
---

# FabricAdvisor AI – Trợ lý AI gợi ý chất liệu vải và mẫu trang phục dành cho người dùng Việt Nam

## 1. Tóm tắt dự án

FabricAdvisor AI là ứng dụng web tích hợp trí tuệ nhân tạo nhằm hỗ trợ người tiêu dùng, các cửa hàng vải và cơ sở may mặc lựa chọn chất liệu phù hợp với nhu cầu. Thay vì yêu cầu người dùng có kiến thức chuyên môn về dệt may, hệ thống cho phép họ mô tả nhu cầu bằng tiếng Việt tự nhiên. Ví dụ, người dùng có thể mô tả: "Mình muốn mua vải để may áo đi làm mùa hè, mặc thoáng mát, giá dưới 200 nghìn".

Hệ thống trích xuất ý định, điều kiện ràng buộc và sở thích, xếp hạng danh mục vải, giải thích các đề xuất bằng tiếng Việt và hiển thị ví dụ về mẫu trang phục phù hợp với loại trang phục (áo hoặc quần).

Giải pháp kết hợp mô hình ngôn ngữ lớn (LLM), Java, các quy tắc nghiệp vụ và hạ tầng điện toán đám mây AWS.

Trong giai đoạn nghiên cứu ban đầu, nhóm chúng em xem xét kiến trúc Serverless. Qua quá trình phát triển, tích hợp và triển khai, nhóm lựa chọn kiến trúc sử dụng Amazon EC2, Amazon S3, Cloudflare Tunnel và DeepSeek API để phù hợp với phạm vi và nhu cầu vận hành của dự án.

Trong 10 tuần thực hiện, nhóm chúng em đã hoàn thành việc phát triển, tích hợp và triển khai thành công ứng dụng, tạo nền tảng để cải thiện chất lượng dữ liệu, khả năng đề xuất và khả năng mở rộng hệ thống trong tương lai.

## 2. Xác định vấn đề

### 2.1. Vấn đề hiện tại là gì?

Phần lớn những người mua vải hoặc đặt may trang phục tại Việt Nam không biết các thuật ngữ chuyên ngành dệt may. Họ mô tả nhu cầu bằng ngôn ngữ thường ngày như: "vải mát", "không nhăn", "quần đi làm", "dưới 200 nghìn". Các danh mục vải hiện có được tổ chức theo thuật ngữ của nhà cung cấp, bảng giá hoặc cửa hàng vật lý, khiến khách hàng phải đến nhiều cửa hàng, hỏi nhân viên và so sánh thủ công. Đồng thời, các tiệm may nhỏ và cửa hàng vải cũng gặp khó khăn trong việc chuyển câu mô tả của khách hàng thành danh sách ngắn các chất liệu phù hợp có giải thích rõ ràng.

Những yêu cầu này không phải lúc nào cũng tương ứng trực tiếp với tên sản phẩm hoặc thông số kỹ thuật trong danh mục vải. Người dùng thường phải tìm kiếm thủ công, tham khảo nhiều nguồn thông tin hoặc dựa vào kinh nghiệm của nhân viên tư vấn. Với các cửa hàng vải và cơ sở may mặc nhỏ, việc chuyển đổi nhu cầu khách hàng thành danh sách sản phẩm phù hợp cũng có thể mất nhiều thời gian. Những khó khăn này tạo ra nhu cầu về một hệ thống có khả năng hiểu tiếng Việt tự nhiên, áp dụng các điều kiện tìm kiếm và đưa ra đề xuất dựa trên dữ liệu có cấu trúc.

### 2.2. Giải pháp đề xuất

FabricAdvisor AI giải quyết vấn đề này thông qua quy trình xử lý gồm ba giai đoạn.

#### Giai đoạn 1 - Trích xuất ý định (Intent Extraction)

Hệ thống sử dụng LLM để phân tích câu nhập của người dùng và xác định thông tin theo các nhóm sau:

- Loại vải.
- Loại trang phục.
- Hoàn cảnh hoặc mục đích sử dụng.
- Mùa và điều kiện thời tiết.
- Đặc tính ưu tiên.
- Giới hạn ngân sách.
- Các đặc tính cần loại trừ.

Kết quả được chuẩn hóa và xác thực bằng JSON Schema cùng các quy tắc nghiệp vụ trước khi chuyển sang giai đoạn tìm kiếm.

#### Giai đoạn 2 - Tìm kiếm và xếp hạng vải (Fabric Search and Ranking)

Hệ thống tìm kiếm trong danh mục vải, loại bỏ những sản phẩm không đáp ứng các điều kiện bắt buộc và xếp hạng các kết quả phù hợp.

| Tiêu chí | Điểm |
| --- | --- |
| Mỗi đặc tính bắt buộc phù hợp | 10 |
| Mỗi đặc tính ưu tiên phù hợp | 3 |
| Mức độ phù hợp với ngân sách | tối đa 5 |
| Mức độ phù hợp với phân khúc giá | tối đa 3 |

Hệ thống lựa chọn tối đa năm kết quả có điểm phù hợp cao nhất.

#### Giai đoạn 3 - Phân tích đề xuất (Recommendation Analysis)

Hệ thống chỉ gửi 5 kết quả hàng đầu đến LLM để tạo đoạn giải thích ngắn bằng tiếng Việt, với phương án dự phòng dựa trên quy tắc Java cho trường hợp không tìm được kết quả. Giao diện web hiển thị 5 loại vải đứng đầu bảng xếp hạng cùng giá tính bằng VND trên mỗi mét, điểm số, nội dung phân tích bằng tiếng Việt và hình ảnh mẫu trang phục phù hợp với loại trang phục đã nhận diện. Mục "Mua vải ở đây" cung cấp không gian để đặt liên kết cửa hàng.

### 2.3. Lợi ích và hiệu quả đầu tư

#### Đối với người tiêu dùng

- Đơn giản hóa quá trình tìm kiếm chất liệu vải.
- Giảm yêu cầu về kiến thức chuyên môn.
- Hỗ trợ lựa chọn sản phẩm theo nhu cầu và ngân sách.
- Cung cấp kết quả có giải thích rõ ràng.

#### Đối với doanh nghiệp và cửa hàng vải

- Hỗ trợ quá trình tư vấn khách hàng.
- Giảm thời gian tìm kiếm sản phẩm thủ công.
- Tạo thêm cơ hội kết nối khách hàng với nhà cung cấp.
- Hỗ trợ phát triển các kênh bán hàng trực tuyến.

#### Đối với nhóm phát triển

- Tích lũy kinh nghiệm tích hợp AI vào ứng dụng thực tế.
- Áp dụng kiến thức về AWS, lập trình và thiết kế hệ thống.
- Xây dựng nền tảng để tiếp tục cải tiến.

Trong tương lai, dự án có thể nghiên cứu cơ hội tạo doanh thu thông qua quảng cáo, giới thiệu sản phẩm hoặc hợp tác với nhà cung cấp vải.

Hiệu quả đầu tư về doanh thu và thời gian tiết kiệm cần được đánh giá thêm dựa trên dữ liệu sử dụng thực tế.

## 3. Kiến trúc giải pháp

### 3.1. Tổng quan kiến trúc

FabricAdvisor AI được thiết kế theo mô hình phân tách giao diện người dùng, các dịch vụ xử lý, danh mục dữ liệu và mô hình AI.

**Luồng truy cập giao diện:**

Trình duyệt người dùng → Cloudflare → Amazon S3 → Giao diện web

**Luồng xử lý yêu cầu:**

Trình duyệt người dùng → Cloudflare Tunnel → Amazon EC2 → Node.js API → Java Backend

Java Backend thực hiện các chức năng sau:

- Phân tích yêu cầu thông qua DeepSeek API.
- Chuẩn hóa và xác thực dữ liệu đầu vào.
- Tìm kiếm trong danh mục vải.
- Tính điểm và xếp hạng kết quả.
- Tạo nội dung giải thích.
- Trả kết quả về giao diện người dùng.

AWS Systems Manager Parameter Store hỗ trợ quản lý thông tin cấu hình nhạy cảm. Amazon CloudWatch hỗ trợ giám sát hệ thống.

![Sơ đồ kiến trúc hệ thống FabricAdvisor AI](../../images/fabricadvisor-architecture.png)

### 3.2. Các dịch vụ AWS được sử dụng

| Dịch vụ | Vai trò |
| --- | --- |
| Amazon EC2 | Vận hành Node.js API và Java Backend |
| Amazon S3 | Lưu trữ giao diện web tĩnh và tài nguyên hình ảnh |
| Amazon EBS | Cung cấp bộ nhớ lưu trữ cho EC2 |
| Elastic IP | Cung cấp địa chỉ IPv4 công cộng cố định |
| AWS IAM | Quản lý quyền truy cập các tài nguyên AWS |
| AWS Systems Manager Parameter Store | Lưu trữ cấu hình và API key dưới dạng tham số SecureString |
| Amazon CloudWatch | Giám sát hệ thống, nhật ký và cảnh báo |
| Amazon SNS | Gửi thông báo cảnh báo |
| AWS Budgets | Theo dõi chi phí và gửi cảnh báo ngân sách |

#### Các dịch vụ và công nghệ bên ngoài được tích hợp với AWS

| Công nghệ | Vai trò |
| --- | --- |
| Cloudflare DNS | Quản lý tên miền |
| Cloudflare Tunnel | Kết nối yêu cầu API đến máy chủ |
| DeepSeek API | Phân tích ngôn ngữ và tạo nội dung giải thích |
| Java 21 | Xử lý dữ liệu và logic nghiệp vụ |
| Node.js | Tiếp nhận yêu cầu API và gọi Java Backend |
| HTML, CSS, JavaScript | Xây dựng giao diện người dùng |

### 3.3. Thiết kế thành phần

#### Lớp giao diện người dùng (Frontend Layer)

Cung cấp giao diện nhập yêu cầu bằng tiếng Việt và hiển thị các đề xuất, thông tin vải, điểm phù hợp và mẫu trang phục.

#### Lớp API (API Layer)

Tiếp nhận yêu cầu từ frontend, chuyển dữ liệu đến Java Backend và trả về kết quả ở định dạng JSON.

#### Lớp xử lý AI (AI Processing Layer)

Phân tích ngôn ngữ tự nhiên, xác định từ khóa và tạo nội dung giải thích dựa trên kết quả tìm kiếm.

#### Lớp logic nghiệp vụ (Business Logic Layer)

Xác thực dữ liệu, xử lý giới hạn ngân sách, chuẩn hóa từ khóa và áp dụng các quy tắc nghiệp vụ.

#### Lớp dữ liệu (Data Layer)

Quản lý danh mục vải, giá, đặc tính và các thông tin khác phục vụ tìm kiếm và xếp hạng.

#### Lớp bảo mật và giám sát (Security and Monitoring Layer)

Quản lý thông tin cấu hình nhạy cảm, quyền truy cập, nhật ký vận hành và cảnh báo chi phí.

### 3.4. Quá trình phát triển kiến trúc

Trong giai đoạn đề xuất ban đầu, nhóm chúng em xem xét kiến trúc Serverless gồm Amazon CloudFront, Amazon API Gateway, AWS Lambda, Amazon ECR và Amazon DynamoDB.

Sau khi nghiên cứu và triển khai, nhóm áp dụng kiến trúc EC2 kết hợp Amazon S3 và Cloudflare Tunnel cho phiên bản hiện tại.

Các dịch vụ Serverless và phương án mở rộng như Amazon ECS, Amazon Bedrock hoặc AWS Auto Scaling có thể được nghiên cứu thêm khi nhu cầu sử dụng tăng lên.

## 4. Triển khai kỹ thuật

### 4.1. Tổng quan kiến trúc

FabricAdvisor AI được triển khai dưới dạng ứng dụng web hai tầng, phân tách frontend tĩnh với dịch vụ xử lý backend và tích hợp quy trình AI chuyên biệt phục vụ đề xuất.

Frontend được lưu trữ trên Amazon S3 và phân phối qua Cloudflare, trong khi backend vận hành trên Amazon EC2. Cloudflare Tunnel hỗ trợ kết nối API từ bên ngoài mà không cần mở công khai các cổng ứng dụng inbound.

Backend kết hợp máy chủ HTTP Node.js, quy trình xử lý bằng Java, dữ liệu vải có cấu trúc và DeepSeek API để đưa ra các đề xuất dựa trên tiếng Việt tự nhiên.

Kiến trúc sử dụng AWS Systems Manager Parameter Store để quản lý thông tin nhạy cảm, Amazon CloudWatch để giám sát, Amazon SNS để gửi thông báo và AWS Budgets để quản lý chi phí.

### 4.2. Công nghệ sử dụng

Các công nghệ sau được lựa chọn để hỗ trợ phát triển, tích hợp và triển khai FabricAdvisor AI.

| Thành phần | Công nghệ | Chi tiết triển khai |
| --- | --- | --- |
| Frontend | HTML, CSS, Vanilla JavaScript | Giao diện tĩnh và tài nguyên hình ảnh được lưu trữ trên Amazon S3, phân phối qua Cloudflare. |
| Web API | Node.js 22 | Máy chủ HTTP chạy tại `127.0.0.1:3000`, cung cấp API endpoint, xác thực yêu cầu, CORS, giới hạn xử lý đồng thời và thời gian chờ. |
| Backend | Java 21, Maven | Tệp thực thi `fabric-advisor.jar` chứa logic xử lý AI, xác thực, tìm kiếm và xếp hạng. |
| Nhà cung cấp AI | DeepSeek API | Sử dụng mô hình deepseek-flash với JSON mode, temperature 0.0, tối đa 4.096 token đầu ra và tắt thinking mode. |
| Quản lý dữ liệu | JSON, CSV, SQLite trong bộ nhớ | Lưu trữ định nghĩa từ khóa, vải mẫu và thông tin có cấu trúc phục vụ tìm kiếm, xếp hạng. |
| Hạ tầng đám mây | Amazon EC2, Amazon EBS, Elastic IP | Ubuntu 26.04 trên instance t3.small với ổ gp3 dung lượng 8 GB. |
| Kết nối mạng | Cloudflare DNS và Tunnel | Phân phối frontend và cung cấp kết nối từ bên ngoài đến backend API thông qua đường hầm outbound. |
| Bảo mật | AWS IAM, SSM Parameter Store | Quản lý quyền truy cập và bảo vệ các giá trị cấu hình nhạy cảm. |
| Giám sát | Amazon CloudWatch, Amazon SNS, AWS Budgets | Thu thập nhật ký và chỉ số, gửi thông báo và theo dõi chi phí hạ tầng. |
| Kiểm thử | JUnit, Golden-set Evaluation | Hỗ trợ xác thực tự động, kiểm thử hồi quy và đánh giá các yêu cầu tiếng Việt. |

### 4.3. Quy trình AI và trích xuất dữ liệu

FabricAdvisor AI kết hợp mô hình ngôn ngữ lớn với các quy tắc nghiệp vụ xác định và quá trình xử lý dữ liệu có cấu trúc. Thay vì phụ thuộc hoàn toàn vào đề xuất do AI tạo ra, hệ thống xác thực thông tin được trích xuất và thực hiện lựa chọn vải một cách độc lập.

#### Giai đoạn 1 – Trích xuất ý định (Intent Extraction)

Java CLI gửi yêu cầu tiếng Việt của người dùng đến mô hình DeepSeek cùng hướng dẫn trong `prompts/extract-intent.txt`, JSON Schema và các gợi ý danh mục liên quan.

Mô hình trích xuất các cụm từ từ câu ban đầu và phân loại theo nhóm và vai trò:

- Đặc tính bắt buộc.
- Đặc tính ưu tiên.
- Đặc tính cần loại trừ.
- Thông tin được yêu cầu.
- Đối tượng của yêu cầu.
- Điều kiện giá và ngân sách.

Java kiểm tra các cụm từ trích xuất có xuất hiện trong câu ban đầu và xác thực phản hồi theo JSON Schema.

Nếu xác thực thất bại, hệ thống thực hiện một lần thử lại kèm lỗi xác thực. Nếu phản hồi vẫn không hợp lệ, hệ thống trả về phản hồi lỗi có cấu trúc.

#### Giai đoạn 2 – Ánh xạ và chuẩn hóa cụm từ (Phrase Translation and Normalisation)

Các cụm từ được trích xuất được ánh xạ sang mã định danh đã định nghĩa trong danh mục.

Hệ thống kiểm tra các từ đồng nghĩa hiện có trước tiên. Các cụm từ chưa nhận diện được nhóm lại và gửi tới mô hình ngôn ngữ; mô hình chỉ được chọn mã định danh từ nhóm danh mục tương ứng hoặc trả về không có kết quả phù hợp.

Danh mục từ khóa bao gồm:

| Nhóm danh mục | Số lượng loại |
| --- | --- |
| Loại vải | 12 |
| Đặc tính chất liệu | 13 |
| Loại trang phục | 13 |
| Hoàn cảnh sử dụng | 5 |
| Mùa | 5 |
| Tổng cộng | 48 |

Mỗi kết quả ánh xạ ghi lại nguồn xử lý: từ đồng nghĩa hiện có, mô hình AI hoặc chưa ánh xạ thành công.

Các thuật ngữ chưa được nhận diện được đưa vào `unmapped_terms`, trong khi những ánh xạ do mô hình tạo ra hoặc chưa thành công được ghi vào `pending-mappings.jsonl` để rà soát sau.

Sau đó, các quy tắc Java xử lý phủ định, giá trị trùng lặp, biểu thức giá tiếng Việt, ràng buộc theo loại tư vấn và chuẩn hóa dữ liệu.

#### Giai đoạn 2 – Tìm kiếm và xếp hạng vải (Fabric Search and Ranking)

Khi loại tư vấn được xác định là `find_fabric`, hệ thống tải 26 mẫu vải trình diễn từ `fabrics.csv` vào cơ sở dữ liệu SQLite trong bộ nhớ.

Cơ sở dữ liệu chứa thông tin vải và các đặc tính tương ứng thông qua hai bảng fabric và `fabric_tag`.

Bộ lọc SQL loại bỏ những mẫu vải có đặc tính cần loại trừ hoặc có giá nằm ngoài ngân sách của người dùng.

Các mẫu vải còn lại được đánh giá theo cơ chế tính điểm sau:

| Tiêu chí xếp hạng | Điểm |
| --- | --- |
| Mỗi thẻ đặc tính bắt buộc phù hợp | 10 điểm |
| Mỗi thẻ đặc tính ưu tiên phù hợp | 3 điểm |
| Mức độ gần với giá mục tiêu | Tối đa 5 điểm |
| Mức độ phù hợp với phân khúc giá | 3 điểm |

Khi các mẫu vải có cùng điểm số, hệ thống ưu tiên giá thấp hơn, sau đó sắp xếp theo thứ tự chữ cái.

Năm kết quả xếp hạng cao nhất được trả về cùng điểm số, đặc tính phù hợp và còn thiếu, các bộ lọc đã áp dụng và ghi chú giải thích.

#### Giai đoạn 3 – Phân tích đề xuất (Recommendation Analysis)

Khi chức năng phân tích được kích hoạt thông qua `analyze: true`, thành phần `RankingAnalyzer` gửi yêu cầu ban đầu của người dùng và bảng thông tin ngắn gọn về năm kết quả xếp hạng cao nhất tới DeepSeek.

Mô hình AI tạo một đoạn giải thích ngắn bằng tiếng Việt dựa trên dữ liệu được cung cấp.

Phản hồi được kiểm tra để phát hiện giá không có căn cứ và số lượng kết quả không chính xác. Nếu xác thực thất bại, hệ thống trả về nội dung tóm tắt do Java tạo theo các quy tắc xác định.

Các yêu cầu không có kết quả phù hợp hoặc thuộc loại tư vấn chưa được hỗ trợ nhận phản hồi định sẵn mà không cần gọi mô hình thêm lần nữa.

Cách tiếp cận này giúp giảm hiện tượng AI tạo thông tin sai lệch, duy trì tính nhất quán với danh mục thực tế và kiểm soát lượng token sử dụng.

### 4.4. Triển khai Web API và giao diện

#### Web API

Máy chủ Node.js đóng vai trò là lớp giao tiếp giữa frontend và quy trình xử lý bằng Java.

Hệ thống cung cấp các endpoint sau:

| Endpoint | Mục đích |
| --- | --- |
| `/api/health` | Kiểm tra cấu hình nhà cung cấp API và trạng thái API key. |
| `/api/demo` | Cung cấp kết quả trình diễn bằng dữ liệu tích hợp mà không gọi AI bên ngoài. |
| `/api/extract` | Xử lý yêu cầu tiếng Việt và trả về các đề xuất có cấu trúc. |

Máy chủ xác thực câu nhập, chuẩn bị các tham số CLI tương ứng và truyền nội dung người dùng cho tiến trình Java thông qua standard input.

Để bảo vệ tài nguyên hệ thống và kiểm soát mức sử dụng AI, các giới hạn vận hành được cấu hình như sau:

| Cấu hình | Giá trị |
| --- | --- |
| Kích thước request body tối đa | 20 KB |
| Số tiến trình Java đồng thời tối đa | 2 |
| Thời gian chờ Java CLI | 90 giây |
| Thời gian chờ DeepSeek API | 40 giây |
| Địa chỉ máy chủ lắng nghe | `127.0.0.1:3000` |
| Phản hồi khi quá tải | HTTP 503 |

Các cấu hình thời gian chờ này nhằm giảm khả năng yêu cầu vượt quá thời gian chờ của Cloudflare proxy.

CORS được giới hạn ở tên miền frontend chính thức của ứng dụng. Các yêu cầu preflight trả về HTTP 204 và các header CORS cũng được đưa vào phản hồi lỗi.

#### Frontend

Frontend được phát triển bằng HTML, CSS và Vanilla JavaScript.

Người dùng nhập yêu cầu bằng tiếng Việt, sau đó ứng dụng gửi yêu cầu đến:

`https://api.aihoc.ai.vn/api/extract`

Phản hồi được xử lý và hiển thị thông qua các thành phần giao diện sau:

- Các đề xuất vải đã được xếp hạng.
- Giá vải và điểm phù hợp.
- Hình ảnh mẫu trang phục tương ứng.
- Liên kết nhà cung cấp và cửa hàng.
- Nội dung giải thích bằng tiếng Việt do AI tạo ra.

Frontend hỗ trợ cả môi trường phát triển local và môi trường triển khai chính thức bằng cách lựa chọn địa chỉ API thích hợp.

### 4.5. Triển khai và bảo mật

#### Đóng gói ứng dụng

Java backend được đóng gói thành shaded JAR có thể thực thi bằng Maven.

`mvn -q clean package`

Khi sửa mã nguồn Java, cần xây dựng lại JAR; các thay đổi Node.js có thể triển khai bằng cách cập nhật `server.js`.

#### Triển khai Amazon EC2

Backend được triển khai trên Amazon EC2 t3.small chạy Ubuntu 26.04.

Các tệp ứng dụng được lưu tại:

`/home/ubuntu/fabric-advisor/`

Dịch vụ systemd quản lý ứng dụng Node.js và cung cấp cấu hình khi chạy, bao gồm giới hạn xử lý đồng thời, thiết lập CORS và thời gian chờ yêu cầu.

DeepSeek API key được lấy từ AWS Systems Manager Parameter Store khi dịch vụ khởi động.

#### Triển khai Amazon S3

Frontend tĩnh được triển khai trên Amazon S3 bucket fabric-advisor.aihoc.ai.vn.

Static website hosting được bật, với quyền truy cập công khai giới hạn ở việc đọc đối tượng.

Chỉ các tệp frontend và hình ảnh cần thiết được tải lên thông qua đồng bộ bằng AWS CLI.

#### Tích hợp Cloudflare

Cloudflare DNS cung cấp quyền truy cập frontend thông qua bản ghi CNAME có proxy, với Flexible SSL và chuyển hướng HTTPS được bật.

Backend được công khai thông qua Cloudflare Tunnel riêng sử dụng api.aihoc.ai.vn, chuyển tiếp các yêu cầu từ bên ngoài tới máy chủ Node.js nội bộ.

Security Group của EC2 chỉ cho phép SSH từ các địa chỉ IP đáng tin cậy và không mở inbound HTTP, HTTPS hoặc cổng 3000.

#### Quản lý thông tin nhạy cảm và quyền truy cập

Thông tin xác thực nhạy cảm được quản lý qua AWS Systems Manager Parameter Store dưới dạng tham số SecureString.

EC2 instance sử dụng IAM Role `fabric-advisor-ec2-role` với các quyền phục vụ:

- Các hoạt động AWS Systems Manager.
- Các hoạt động CloudWatch Agent.
- Đọc tham số chứa DeepSeek API key cần thiết.

Không có AWS access key hoặc DeepSeek API key lâu dài được lưu trên ổ đĩa của EC2 instance.

AWS Lambda, API Gateway, CloudFront, Amazon ECR, DynamoDB, MongoDB, Secrets Manager và nginx không được sử dụng trong kiến trúc triển khai hiện tại.

#### Giám sát và thu thập nhật ký

Amazon CloudWatch Agent thu thập nhật ký ứng dụng và Cloudflare Tunnel từ systemd journald vào log group `/fabric-advisor/app`.

Nhật ký được lưu giữ trong 14 ngày.

Bốn cảnh báo CloudWatch giám sát:

- Kiểm tra trạng thái EC2 instance.
- Mức sử dụng CPU.
- Mức sử dụng bộ nhớ.
- Mức sử dụng ổ đĩa gốc.

Amazon SNS gửi thông báo qua email, trong khi AWS Budgets theo dõi chi phí hạ tầng hàng tháng và gửi cảnh báo ngân sách.

### 4.6. Kiểm thử và đảm bảo chất lượng

Dự án kết hợp kiểm thử tự động, đánh giá có cấu trúc và xác thực toàn bộ hệ thống nhằm nâng cao độ tin cậy.

| Phương pháp kiểm thử | Triển khai |
| --- | --- |
| Kiểm thử JUnit tự động | 166 test annotations trong 22 test classes. |
| Đánh giá Golden Set | 38 câu kiểm thử tiếng Việt với các trường JSON kỳ vọng. |
| Kiểm thử giới hạn prompt | Xác thực đầu vào tối đa được hỗ trợ với giới hạn ngữ cảnh local 8.192 token. |
| Trình diễn offline | Sử dụng dữ liệu tích hợp mà không gọi mô hình bên ngoài. |
| Kiểm thử API | Xác thực endpoint, CORS, xử lý yêu cầu và phản hồi có cấu trúc. |
| Kiểm thử end-to-end | Kiểm tra frontend, backend, tích hợp AI và triển khai đám mây. |
| Xác thực giám sát | Kiểm tra nhật ký CloudWatch, cảnh báo, email SNS và thông báo ngân sách. |

Bộ kiểm thử tự động bao gồm xác thực danh mục, phân tích giá, trích xuất ý định, ánh xạ cụm từ, xếp hạng, rà soát ánh xạ và hoạt động CLI.

Đánh giá Golden Set hỗ trợ kiểm thử hồi quy bằng cách so sánh các trường trích xuất với kết quả kỳ vọng và nhận diện những cụm từ được ánh xạ sai hoặc chưa được ánh xạ.

Chế độ trình diễn offline cung cấp cách thức kiểm tra lặp lại giao diện và quy trình đề xuất mà không tiêu tốn token DeepSeek API.

Các bước kiểm tra end-to-end được thực hiện sau khi triển khai nhằm xác nhận hoạt động của ứng dụng và các dịch vụ AWS hỗ trợ.

### 4.7. Khả năng mở rộng và giới hạn hiện tại

Kiến trúc hiện tại được thiết kế phục vụ mục đích trình diễn và môi trường có lưu lượng truy cập thấp.

Một EC2 t3.small với giới hạn hai tiến trình Java đồng thời tạo nền tảng phù hợp cho phạm vi hiện tại của dự án.

Tuy nhiên, một số khía cạnh cần tiếp tục phát triển.

| Giới hạn hiện tại | Định hướng cải thiện |
| --- | --- |
| Một EC2 instance | Triển khai nhiều bản sao API hoặc triển khai bằng container. |
| Hai tiến trình Java đồng thời | Tăng khả năng xử lý dựa trên kiểm thử tải. |
| Tệp rà soát ánh xạ lưu trữ local | Xem xét lưu trữ dùng chung như Amazon S3 hoặc DynamoDB. |
| Giới hạn loại tư vấn có thể xếp hạng | Mở rộng xếp hạng cho yêu cầu so sánh và tra cứu thông tin vải. |
| Phụ thuộc LLM bên ngoài | Cải thiện khả năng phục hồi và cơ chế dự phòng của nhà cung cấp. |
| Danh mục vải trình diễn | Mở rộng và xác thực tập dữ liệu. |

Hiện tại, chỉ loại tư vấn `find_fabric` hỗ trợ đầy đủ quy trình tìm kiếm và xếp hạng. Các loại tư vấn khác, gồm `compare_fabrics` và `ask_fabric_details`, có thể được trích xuất nhưng cần phát triển thêm khả năng hỗ trợ xếp hạng.

Các yêu cầu trên môi trường triển khai chính thức được xử lý bằng dịch vụ đám mây DeepSeek bên ngoài. Do đó, người dùng nên tránh gửi thông tin nhạy cảm khi chưa có sự cho phép phù hợp. Các tệp rà soát ánh xạ local và nhật ký ứng dụng cũng có thể chứa nội dung do người dùng cung cấp.

Dự án không fine-tuning trọng số mô hình. Thay vào đó, quá trình cải thiện liên tục được thực hiện thông qua dữ liệu danh mục đã được tuyển chọn, điều chỉnh prompt, quy tắc nghiệp vụ xác định, kiểm thử hồi quy Golden Set và rà soát có hệ thống những ánh xạ chưa được nhận diện.

Các phương án mở rộng trong tương lai bao gồm Application Load Balancer, Amazon ECS Fargate và EC2 Auto Scaling, tùy thuộc vào khối lượng công việc thực tế, yêu cầu hiệu năng và chi phí vận hành.

## 5. Tiến độ và các cột mốc

Dự án được thực hiện trong 10 tuần với sự phối hợp của năm thành viên.

| Tuần | Hoạt động chính | Cột mốc |
| --- | --- | --- |
| 1 | Thành lập nhóm và tìm hiểu năng lực từng thành viên | Hoàn thành tổ chức nhóm |
| 2 | Nghiên cứu chủ đề và chuẩn bị Proposal | Xác định đề tài dự án |
| 3 | Lập kế hoạch và phân chia trách nhiệm | Thống nhất phạm vi dự án |
| 4 | Nghiên cứu AI, AWS và công nghệ phát triển | Xác định hướng tiếp cận kỹ thuật |
| 5 | Nghiên cứu chi tiết kiến trúc và các thành phần | Chuẩn bị triển khai |
| 6 | Bắt đầu phát triển frontend, backend và hệ thống AI | Xây dựng các thành phần cơ bản |
| 7 | Kiểm thử, điều chỉnh prompt và xử lý lỗi | Cải thiện các thành phần |
| 8 | Tích hợp hệ thống và kiểm thử end-to-end | Ứng dụng hoạt động trên môi trường local |
| 9 | Triển khai ứng dụng lên AWS | Hoàn thành triển khai |
| 10 | Rà soát kết quả, hoàn thiện tài liệu và Workshop | Hoàn thành dự án |

### Đóng góp cá nhân

Trong quá trình thực hiện dự án, em tập trung vào các nhiệm vụ liên quan đến hệ thống AI, bao gồm:

- Nghiên cứu và chuẩn bị bản nháp prompt ban đầu.
- Hoàn thiện danh sách prompt và các trường dữ liệu đầu ra.
- Hỗ trợ chuẩn bị dữ liệu SQLite mẫu.
- Kiểm thử và phân tích các trường hợp AI tạo ra kết quả chưa chính xác.
- Phối hợp với các thành viên khác trong quá trình tích hợp.
- Đóng góp vào tài liệu kỹ thuật và báo cáo dự án.

Thông qua các nhiệm vụ này, em hiểu rõ hơn cách kết hợp mô hình AI với các quy tắc nghiệp vụ và dữ liệu có cấu trúc trong một ứng dụng thực tế.

## 6. Ước tính ngân sách

Chi phí hàng tháng ước tính cho khối lượng trình diễn khoảng 3.000 lượt tìm kiếm mỗi tháng tại khu vực Asia Pacific (Sydney), ap-southeast-2, tính bằng USD. Giá AWS giả định sử dụng theo nhu cầu sau khi hết thời hạn Free Tier 12 tháng, nếu có. Kiến trúc Fabric Advisor hiện tại sử dụng EC2 + S3 + Cloudflare Tunnel + SSM Parameter Store + DeepSeek API

### 6.1. Chi phí hạ tầng

| Tài nguyên AWS / bên ngoài | Cấu hình / mức sử dụng | Chi phí hàng tháng ước tính |
| --- | --- | --- |
| Amazon EC2 | t3.small theo nhu cầu, 730 giờ ($0.0264/giờ), Ubuntu 26.04, chạy Node.js API và `fabric-advisor.jar` | $19.27 |
| Public IPv4 / Elastic IP | 1 địa chỉ, 730 giờ (~$0.005/giờ), dùng cho SSH và kết nối Internet outbound | ~$3.65 |
| Amazon EBS | Ổ đĩa gốc gp3 dung lượng 8 GB | ~$0.64 |
| Amazon S3 | Bucket frontend tĩnh fabric-advisor.aihoc.ai.vn, khoảng 1 MB lưu trữ và lưu lượng yêu cầu thấp | ~$0.05 |
| AWS Systems Manager Parameter Store | 1 tham số SecureString `/fabric-advisor/DEEPSEEK_API_KEY`; tham số standard không có phí hàng tháng (không sử dụng Secrets Manager) | $0.00 |
| Amazon CloudWatch | Log group `/fabric-advisor/app` lưu giữ 14 ngày, 2 chỉ số tùy chỉnh, 4 cảnh báo, lượng nhật ký nhỏ | ~$1.00 |
| Amazon SNS | Thông báo email cho CloudWatch alarms và AWS Budgets | $0.00 |
| AWS Budgets | 1 ngân sách chi phí hàng tháng với cảnh báo | $0.00 |
| Cloudflare DNS và Tunnel | Gói miễn phí; DNS có proxy cho frontend và đường hầm outbound cho API (không dùng CloudFront hoặc API Gateway) | $0.00 |
| Tổng chi phí hạ tầng AWS |  | ~$24.61/tháng |
| Tên miền (tùy chọn) | aihoc.ai.vn tại Matbao | ~1.25/tháng tương đương) |

Khoản tín dụng tài khoản có thể tạm thời bù trừ chi phí AWS trong Billing console, nhưng tổng chi phí vận hành theo mức hiện tại khoảng $24-25/tháng trước khi tính sử dụng DeepSeek.

### 6.2. Chi phí LLM API (DeepSeek)

Fabric Advisor sử dụng deepseek-flash (DeepSeek-V4.1-Flash-1214) với thinking mode được tắt. Giá DeepSeek tính trên 1 triệu token:

| Mô hình | Khung giờ | Đầu vào: cache hit | Đầu vào: cache miss | Đầu ra |
| --- | --- | --- | --- | --- |
| deepseek-flash | Ngoài giờ cao điểm | $0.003 | $0.15 | $0.60 |
| deepseek-flash | Giờ cao điểm | $0.006 | $0.30 | $1.20 |

Giờ cao điểm là 01:00-04:00 và 06:00-10:00 UTC, từ thứ Hai đến thứ Sáu, tương ứng 08:00-11:00 và 13:00-17:00 tại Việt Nam (UTC+7). Cuối tuần và các khung giờ còn lại là ngoài giờ cao điểm.

Mỗi yêu cầu POST `/api/extract` với `analyze: true` thực hiện 2-3 lần gọi DeepSeek (trích xuất ý định, ánh xạ cụm từ tùy chọn, phân tích xếp hạng). Dự toán: khoảng 7.000 token đầu vào và 800 token đầu ra mỗi lượt tìm kiếm, theo giả định thận trọng (không có cache hit).

| Khối lượng sử dụng | Ngoài giờ cao điểm | Giờ cao điểm |
| --- | --- | --- |
| Chi phí mỗi lượt tìm kiếm | ~$0.00153 | ~$0.00306 |
| 3.000 lượt tìm kiếm/tháng | ~$4.59 | ~$9.18 |

Với cơ chế automatic prefix caching và khoảng 50% token đầu vào có cache hit, chi phí ngoài giờ cao điểm giảm còn khoảng $3.05 cho 3.000 lượt tìm kiếm. Do đó, chi phí LLM khoảng $3-9 cho 3.000 lượt tìm kiếm/tháng, tùy vào tỷ lệ cache hit và việc sử dụng trong giờ cao điểm.

Trong quá trình phát triển local, mã nguồn cũng hỗ trợ nhà cung cấp llama-server chạy cục bộ, có thể giảm chi phí LLM xuống 0 cho mục đích phát triển và trình diễn offline; môi trường triển khai chính thức sử dụng DeepSeek.

### 6.3. Tổng chi phí hàng tháng ước tính

| Thành phần | Ước tính thấp | Ước tính cao |
| --- | --- | --- |
| Hạ tầng AWS (EC2, EIP, EBS, S3, CloudWatch, v.v.) | $24.61 | $24.61 |
| DeepSeek API (3.000 lượt tìm kiếm/tháng) | ~$3.05 (ngoài giờ cao điểm có cache) | ~$9.18 (giờ cao điểm, không cache) |
| Tổng mỗi tháng | ~$27.66 | ~$33.79 |
| Ước tính 12 tháng | ~$331.92 | ~$405.48 |
| Tên miền (tùy chọn, Matbao) | ~$15/năm | ~$15/năm |

Cảnh báo ngân sách: AWS Budgets hiện thiết lập My Monthly Cost Budget ở mức $10/tháng với cảnh báo khi chi phí thực tế đạt 50%, 85%, 100% và dự báo đạt 100%, thông qua email SNS. Lưu ý thông báo AWS Budget chỉ là cảnh báo, không phải giới hạn chi tiêu cứng. Tuy nhiên, việc áp dụng giới hạn cứng cần Budget Action hoặc service quotas. Cũng cần đặt giới hạn sử dụng riêng trên nền tảng DeepSeek vì chi phí DeepSeek không nằm trong AWS Budgets.

### 6.4. Mô hình mở rộng

Mô hình hiện tại (trình diễn / lưu lượng thấp): Một EC2 t3.small chạy `server.js` thông qua systemd và khởi tạo Java CLI; `MAX_CONCURRENT_REQUESTS=2` giới hạn số yêu cầu đồng thời và trả về HTTP 503 khi bận. Frontend tĩnh nằm trên S3 và Cloudflare Tunnel công khai API mà không mở cổng inbound. Mô hình này đơn giản và chi phí thấp, nhưng khả năng xử lý bị giới hạn bởi một instance và hai tiến trình Java đồng thời. Chi phí chủ yếu là cố định (~$24.61/tháng AWS) cộng với chi phí DeepSeek thay đổi theo mức sử dụng.

| Giai đoạn | Kiến trúc | Phương án mở rộng | Ảnh hưởng chi phí |
| --- | --- | --- | --- |
| 1. Demo (hiện tại) | Một EC2 t3.small + S3 + Cloudflare Tunnel | `MAX_CONCURRENT_REQUESTS=2`; nâng cấp theo chiều dọc lên t3.medium nếu CPU/RAM là điểm nghẽn | Cố định khoảng $24.61/tháng; t3.medium làm chi phí tính toán EC2 tăng khoảng gấp đôi |
| 2. Nhiều bản sao API | Hai hoặc nhiều EC2 instance phía sau Application Load Balancer (hoặc nhiều bản sao Cloudflare Tunnel) | Node API không lưu trạng thái; chuyển `pending-mappings.jsonl` và dữ liệu dùng chung sang S3 hoặc DynamoDB; health checks và target groups | Chi phí EC2 tăng gần tuyến tính cộng phí ALB theo giờ; DeepSeek tăng theo số yêu cầu |
| 3. Mở rộng bằng container được quản lý | Container image (Node + Java jar) chạy trên ECS Fargate hoặc EC2 Auto Scaling; S3 + CloudFront/API Gateway tùy chọn | Auto Scaling theo CPU/yêu cầu; dữ liệu trạng thái dùng chung trong DynamoDB/S3; cấu hình và thông tin nhạy cảm trong SSM Parameter Store; CloudWatch alarms | Chi phí task theo mức sử dụng; nhiều thành phần hơn nhưng mở rộng theo chiều ngang và loại bỏ tình trạng gián đoạn do chỉ có một instance |

Yếu tố chi phí chính khi mở rộng là lượng token DeepSeek thay vì tài nguyên tính toán AWS: 10.000 lượt tìm kiếm/tháng làm tăng khoảng $10-31/tháng chi phí DeepSeek bên cạnh hạ tầng EC2 cố định, trong khi mở rộng theo chiều ngang chỉ tăng chi phí tính toán và load balancer khi lưu lượng tăng; các vấn đề về khả năng mở rộng cần được kiểm thử thêm.

## 7. Đánh giá rủi ro

### 7.1. Ma trận rủi ro

| Rủi ro | Khả năng xảy ra dự kiến | Mức ảnh hưởng |
| --- | --- | --- |
| AI hiểu sai yêu cầu người dùng | Cao | Cao |
| Danh mục dữ liệu chưa đầy đủ | Cao | Trung bình |
| Xử lý sai điều kiện ngân sách | Trung bình | Cao |
| DeepSeek API bị gián đoạn | Trung bình | Cao |
| Máy chủ quá tải hoặc gặp sự cố | Trung bình | Cao |
| Chi phí vượt dự kiến | Trung bình | Trung bình |
| Lộ thông tin cấu hình hoặc API key | Thấp | Cao |
| Lạm dụng API hoặc prompt injection | Trung bình | Cao |

### 7.2. Biện pháp giảm thiểu rủi ro

#### Kiểm soát độ chính xác của AI

- Xác thực đầu ra bằng JSON Schema.
- Sử dụng các quy tắc nghiệp vụ độc lập.
- Đối chiếu kết quả với danh mục thực tế.
- Yêu cầu người dùng cung cấp thêm thông tin khi cần thiết.

#### Cải thiện chất lượng dữ liệu

- Ghi nhận các từ khóa chưa được nhận diện.
- Kiểm tra dữ liệu trước khi bổ sung vào danh mục.
- Cải thiện prompt và quy tắc phân loại dựa trên kết quả kiểm thử.

#### Bảo mật hệ thống

- Quản lý API key qua Parameter Store.
- Không đưa API key vào mã nguồn frontend.
- Áp dụng nguyên tắc cấp quyền tối thiểu.
- Tách biệt mô hình AI và lớp truy cập dữ liệu.
- Hạn chế lượng thông tin nhạy cảm gửi tới nhà cung cấp AI bên ngoài.

#### Kiểm soát chi phí và hiệu năng

- Giám sát hệ thống thông qua CloudWatch.
- Cấu hình cảnh báo ngân sách.
- Giới hạn các yêu cầu đồng thời.
- Tối ưu mức sử dụng tài nguyên và token.

### 7.3. Phương án dự phòng

| Tình huống | Phương án xử lý |
| --- | --- |
| Không nhận diện được yêu cầu | Đề nghị người dùng diễn đạt lại |
| Không tìm thấy mẫu vải phù hợp | Thông báo rõ ràng thay vì tạo dữ liệu không có thật |
| AI không tạo được giải thích hợp lệ | Sử dụng nội dung tóm tắt dựa trên quy tắc Java khi khả thi |
| DeepSeek API gặp sự cố | Hiển thị lỗi và cho phép người dùng thử lại |
| Máy chủ quá tải | Giới hạn yêu cầu và đánh giá nhu cầu nâng cấp |
| Chi phí tăng cao | Rà soát tài nguyên, token và điều chỉnh mức sử dụng |
| Lộ API key | Thu hồi, thay thế key và rà soát nhật ký truy cập |

## 8. Kết quả kỳ vọng

### 8.1. Cải thiện kỹ thuật:

**Nâng cao độ chính xác khi trích xuất bằng AI:** Dự án có Golden Set offline và chế độ `--eval` để so sánh đầu ra AI với các trường kỳ vọng. Những trường hợp lỗi thực tế có thể được bổ sung vào Golden Set và xử lý bằng cách cập nhật mô tả danh mục, prompt hoặc các quy tắc xác định. Điều này tạo ra quy trình kiểm thử hồi quy có thể lặp lại và cải thiện độ chính xác mà không cần huấn luyện lại hoặc fine-tuning mô hình, do đó không có rủi ro đầu độc dữ liệu huấn luyện.

**Nâng cao chất lượng tập dữ liệu:** `pending-mappings.jsonl` ghi nhận các cụm từ mô hình phải ánh xạ hoặc không ánh xạ được; `--review` nhóm các cụm từ lặp lại hoặc không nhất quán và in ra các mục danh mục sẵn sàng để bổ sung. Rà soát các cụm từ này và bổ sung các mục đúng vào `fabric-keywords.json` giúp danh mục ngày càng đầy đủ hơn và giảm số lần gọi mô hình trong tương lai. Vì nhật ký chứa câu nhập của khách hàng, cần giữ nhật ký ở môi trường local, bảo mật và rà soát trước khi chia sẻ.

**Giảm lỗi phân loại:** Xác thực JSON Schema, đối chiếu từ đồng nghĩa trong danh mục, trích xuất giá theo quy tắc xác định, quy tắc xử lý kết quả và một lần thử sửa lỗi giúp phát hiện đầu ra mô hình không hợp lệ; câu không dấu và mức giá quá lớn được từ chối sớm. Kiểm thử hồi quy Golden Set và `PromptBudgetTest` giúp ngăn các thay đổi làm suy giảm độ chính xác. Điều này được thực hiện thông qua điều chỉnh prompt, danh mục và ca kiểm thử thay vì fine-tuning mô hình

### 8.2. Giá trị lâu dài

**Phát triển tập dữ liệu có trách nhiệm:** Xây dựng tập dữ liệu đáng tin cậy, được duy trì theo các nguyên tắc đạo đức, hỗ trợ phát triển AI có trách nhiệm và giảm nguy cơ thông tin sai lệch hoặc gây hiểu nhầm.

**Cải thiện trải nghiệm tìm kiếm:** Cung cấp kết quả tìm kiếm chính xác và phù hợp hơn, giúp người dùng tìm thông tin vải cần thiết dễ dàng và nhanh chóng hơn.

**Khả năng thích ứng và mở rộng:** Quy trình xử lý được thiết kế theo module: trích xuất ý định, ánh xạ danh mục, tìm kiếm/xếp hạng bằng SQLite và phân tích được tách biệt; nhà cung cấp mô hình có thể chuyển đổi giữa DeepSeek và llama-server chạy local. Vải và thẻ đặc tính được quản lý bằng các tệp CSV và JSON nên việc bổ sung mục mới tương đối đơn giản. EC2 t3.small hiện tại với `MAX_CONCURRENT_REQUESTS=2` phù hợp cho trình diễn hoặc lưu lượng thấp; lưu lượng cao hơn cần các bước mở rộng đã nêu trong tài liệu (nhiều bản sao với lưu trữ dùng chung hoặc ECS Fargate/Auto Scaling).

**Cơ hội kinh doanh và doanh thu:** Trang kết quả đã có khu vực liên kết cửa hàng và có thể hỗ trợ liên kết affiliate, danh sách vải được tài trợ hoặc hợp tác với nhà cung cấp khi bổ sung liên kết thực tế và tính năng theo dõi. Kiếm tiền là cơ hội trong tương lai, không phải tính năng thanh toán đã được triển khai trong phạm vi dự án hiện tại.
