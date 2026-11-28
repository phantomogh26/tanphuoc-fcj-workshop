---
title: "Cloud Mastery"
date: 2026-11-14
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Bài thu hoạch sự kiện “Cloud Mastery”

### Mục tiêu sự kiện

- Tìm hiểu cách xây dựng, triển khai và quản lý tác nhân AI bằng **Amazon Bedrock AgentCore**.
- Khám phá khả năng quan sát, quản lý bộ nhớ, quản lý danh tính và môi trường thực thi của tác nhân.
- Tìm hiểu cách tích hợp tác nhân AI với các hệ thống doanh nghiệp và công cụ bên ngoài.
- Hiểu những thách thức khi ứng dụng AI trong doanh nghiệp.
- Tìm hiểu cách cải thiện khả năng mở rộng, bảo mật, độ tin cậy và hiệu quả chi phí của hệ thống AI.

### Nội dung nổi bật

#### Hiệu năng tác nhân và tình trạng dịch vụ

- Hiểu vì sao việc theo dõi hiệu năng tác nhân đòi hỏi khả năng quan sát toàn bộ quá trình thực thi.
- Tìm hiểu **Amazon Bedrock AgentCore Observability**.
- Theo dõi quá trình thực thi bằng dấu vết (trace), các bước trong dấu vết (span) và dữ liệu đo đạc (telemetry).
- Theo dõi các chỉ số hiệu năng, lượng token sử dụng và độ trễ.
- Phát hiện lỗi và xử lý sự cố ở từng bước thực thi.
- Hiểu vai trò của khả năng quan sát đối với việc tuân thủ, truy vết và phân tích nguyên nhân gốc rễ.

#### AgentCore Memory và khả năng ghi nhớ ngữ cảnh

- Phân biệt **bộ nhớ ngắn hạn** và **bộ nhớ dài hạn**.
- Tìm hiểu cách tác nhân lưu và truy xuất thông tin qua nhiều phiên.
- Tìm hiểu bộ nhớ ngữ nghĩa và bộ nhớ tình tiết.
- Hiểu các bước trích xuất, tổng hợp và truy xuất thông tin đã lưu.
- Tìm hiểu cách tổ chức bộ nhớ theo không gian tên (namespace) và cách cô lập dữ liệu.
- Tìm hiểu cách AgentCore Memory tự động quản lý bộ nhớ và giúp tác nhân sử dụng ngữ cảnh khi tương tác.
- Nhận diện các thách thức thường gặp về độ chính xác khi truy xuất, quyền riêng tư, bảo mật và khả năng quan sát.

#### Cấp quyền truy cập trong Bedrock AgentCore Gateway

- Tìm hiểu cách **Amazon Bedrock AgentCore Gateway** kết nối tác nhân AI với công cụ và API bên ngoài.
- Khám phá quy trình cấp quyền cho yêu cầu đi vào và đi ra.
- Tìm hiểu cách OAuth 2.0 và mã thông báo JWT hỗ trợ truy cập an toàn.
- Hiểu cách xác định danh tính của khối lượng công việc và trao đổi mã thông báo.
- Tìm hiểu cách **AgentCore Identity** quản lý thông tin xác thực, cấp quyền và bảo vệ quyền truy cập tài nguyên bên ngoài.

#### Xây dựng và mở rộng tác nhân với AgentCore Runtime và Strands

- Tìm hiểu kiến trúc của **Amazon Bedrock AgentCore Runtime**.
- Khám phá cách triển khai **Strands Agents** bằng AgentCore Runtime.
- Tìm hiểu kiến trúc chung của tác nhân và các thành phần xử lý yêu cầu đi vào, đi ra.
- Hiểu cách tác nhân tương tác với công cụ và dịch vụ bên ngoài.
- Tìm hiểu mã thông báo truy cập cho khối lượng công việc và cách thực thi tác nhân an toàn.
- Tìm hiểu cách mở rộng khối lượng công việc của tác nhân mà vẫn giữ môi trường thực thi nhất quán.

#### Ứng dụng AI từ từng tác nhân đến quy mô doanh nghiệp

- Tìm hiểu các thách thức khi mở rộng tác nhân AI trong doanh nghiệp.
- Xem trường hợp của Cox Automotive về bảo mật và khả năng mở rộng.
- Tìm hiểu cách hợp nhất nhiều tác nhân chuyên biệt trên một nền tảng chung.
- Xem quá trình chuyển từ các tác nhân hỗ trợ riêng lẻ sang nền tảng quản lý tập trung.
- Hiểu cách tự động hóa bằng AI cải thiện hiệu quả vận hành và giảm công việc thủ công.
- Khám phá ứng dụng AI trong hỗ trợ khách hàng và vận hành doanh nghiệp.

#### Xây dựng giải pháp AI doanh nghiệp với AWS qua ví dụ chuỗi nhà hàng

- Hiểu khoảng cách giữa dự án AI trong học tập và yêu cầu thực tế của doanh nghiệp.
- Tìm hiểu bốn khía cạnh khi xây dựng AI cho doanh nghiệp:
  - **Điện toán đám mây:** Nền tảng hạ tầng và vận hành.
  - **Bốn yếu tố cốt lõi:** Độ tin cậy, bảo mật, khả năng mở rộng và hiệu quả chi phí.
  - **Quy trình AI:** Kết nối dữ liệu, mô hình, tính năng và người dùng.
  - **Lộ trình triển khai:** Đưa nguyên mẫu thành giải pháp sẵn sàng vận hành thực tế.
- Hiểu tầm quan trọng của việc chọn mô hình AI phù hợp với từng tác vụ.
- Tìm hiểu bộ công cụ AI trên AWS, gồm **AWS Lambda**, **Amazon Bedrock** và **Amazon Bedrock AgentCore**.
- Hiểu các yêu cầu của một hệ thống AI doanh nghiệp, từ mô hình và quy trình xử lý dữ liệu đến bảo mật, độ tin cậy và khả năng mở rộng.
- Phân tích tình huống phát triển từ nguyên mẫu tại bếp gia đình thành chuỗi nhà hàng với bếp trung tâm phục vụ đơn trực tuyến.

### Bài học rút ra

#### Phát triển tác nhân AI

- Hiểu vai trò của khả năng quan sát khi theo dõi và xử lý sự cố của tác nhân AI.
- Phân biệt mục đích của bộ nhớ ngắn hạn và dài hạn.
- Hiểu cách bộ nhớ giúp duy trì ngữ cảnh và cá nhân hóa trải nghiệm qua nhiều phiên.
- Tìm hiểu cách AgentCore Gateway và Identity bảo vệ tương tác giữa tác nhân và công cụ.
- Nắm vai trò của AgentCore Runtime trong việc triển khai và mở rộng tác nhân AI.

#### Kiến trúc và dịch vụ AWS

- Hiểu khả năng của **Amazon Bedrock AgentCore** và các thành phần của dịch vụ.
- Tìm hiểu cách các dịch vụ AWS hỗ trợ thực thi tác nhân, quản lý bộ nhớ, theo dõi và cấp quyền.
- Nhận ra tầm quan trọng của việc tích hợp bảo mật và quản lý danh tính vào kiến trúc AI.
- Hiểu cách AWS Lambda, Amazon Bedrock và AgentCore hỗ trợ các giai đoạn khác nhau của ứng dụng AI doanh nghiệp.

#### Triển khai AI trong doanh nghiệp

- Phân biệt yêu cầu của nguyên mẫu trong học tập và hệ thống đang vận hành tại doanh nghiệp.
- Nhận ra tầm quan trọng của độ tin cậy, bảo mật, khả năng mở rộng và hiệu quả chi phí.
- Tìm hiểu cách chọn mô hình AI theo từng tác vụ.
- Hiểu lợi ích của việc hợp nhất các tác nhân chuyên biệt trên một nền tảng chung.
- Nhận ra rằng mô hình là một thành phần trong giải pháp AI hoàn chỉnh.

### Ứng dụng vào công việc

- Áp dụng các khái niệm từ **Amazon Bedrock AgentCore Observability** khi theo dõi tác nhân và xử lý hành vi bất thường.
- Cân nhắc bộ nhớ ngắn hạn và dài hạn cho ứng dụng AI cần duy trì ngữ cảnh qua nhiều phiên.
- Chọn cơ chế quản lý danh tính và cấp quyền phù hợp khi kết nối tác nhân với API và dịch vụ bên ngoài.
- Cân nhắc AgentCore Runtime khi thiết kế hệ thống tác nhân AI cần mở rộng.
- Đánh giá bảo mật, độ tin cậy, khả năng mở rộng và hiệu quả chi phí trước khi đưa giải pháp AI vào vận hành thực tế.
- Chọn mô hình AI và dịch vụ AWS theo yêu cầu cụ thể của từng ứng dụng.

### Trải nghiệm khi tham gia sự kiện

Tham gia **Cloud Mastery** giúp tôi hiểu sâu hơn về các dịch vụ AWS và cách ứng dụng chúng để xây dựng giải pháp AI cho doanh nghiệp. Các phiên trình bày đi vào những khía cạnh thực tế khi phát triển tác nhân AI với Amazon Bedrock AgentCore, đặc biệt là khả năng quan sát, quản lý bộ nhớ, danh tính và triển khai môi trường thực thi.

Các phiên về AI doanh nghiệp giúp tôi hiểu rõ hơn những khó khăn khi đưa nguyên mẫu vào vận hành thực tế. Qua ví dụ từ Cox Automotive và tình huống chuỗi nhà hàng, tôi thấy khả năng mở rộng, bảo mật, độ tin cậy và hiệu quả chi phí ảnh hưởng trực tiếp đến các quyết định về kiến trúc.

> Cloud Mastery mở rộng hiểu biết của tôi về Amazon Bedrock AgentCore, kiến trúc AI doanh nghiệp và các yêu cầu kỹ thuật, vận hành khi triển khai giải pháp AI có khả năng mở rộng.

![Hình ảnh tại sự kiện Cloud Mastery](/images/4-EventParticipated/4.1-Cloud-Mastery/event-image.jpg)
