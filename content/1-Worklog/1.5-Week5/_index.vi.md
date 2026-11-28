---
title: "Nhật ký công việc tuần 5"
date: 2026-10-12
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

**Thời gian:** 12/10/2026 – 18/10/2026

### Trọng tâm học tập

* Chuyển yêu cầu từ tình huống thương mại điện tử thành các lựa chọn dịch vụ backend.
* Xem xét Lambda và API Gateway như các thành phần xử lý yêu cầu theo mô hình phi máy chủ.
* Liên hệ mô hình dữ liệu DynamoDB với cách ứng dụng đọc và ghi thông tin.
* So sánh SNS và SQS trong thiết kế hướng sự kiện, giảm phụ thuộc giữa các thành phần.
* Ôn kiến trúc đề xuất cùng các cân nhắc về hiệu năng và chi phí.

### Hoạt động học tập trong tuần
| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 1 | Phân tích tình huống khách hàng và yêu cầu backend<br>Trong buổi học, tôi đã xem xét tình huống thương mại điện tử; xác định dịch vụ backend cần di chuyển; phân tích xử lý yêu cầu, lưu trữ dữ liệu, tác vụ bất đồng bộ, thành phần kiến trúc và các ràng buộc. | 12/10/2026 | 12/10/2026 | Customer #1: Use Case and Requirements<br>Customer #1: Requirements Breakdown<br>Course Module 1 |
| 2 | Chọn dịch vụ điện toán phi máy chủ với AWS Lambda<br>Trong buổi học, tôi đã ôn tập mô hình phi máy chủ và Function, Runtime, Handler, Trigger, Execution Role của Lambda; theo dõi cách API Gateway gọi Lambda; xác định tình huống phù hợp cho backend web. | 13/10/2026 | 13/10/2026 | Selecting a Serverless Compute Service<br>AWS Lambda Exploration<br>Compute on AWS |
| 3 | Chọn cơ sở dữ liệu với Amazon DynamoDB<br>Trong buổi học, tôi đã xem xét nhu cầu dữ liệu; tìm hiểu table, item, attribute, partition key và sort key; liên hệ kiểu truy cập với thiết kế và lựa chọn cơ sở dữ liệu. | 14/10/2026 | 14/10/2026 | Choosing an AWS Database Service<br>DynamoDB Exploration<br>Databases on AWS |
| 4 | Thiết kế các thành phần hướng sự kiện và tách rời<br>Trong buổi học, tôi đã tìm hiểu giao tiếp bất đồng bộ; xem xét topic, publisher, subscriber của SNS; tìm hiểu SQS queue, đệm tác vụ, trường hợp dùng SNS/SQS và lợi ích của tách rời. | 15/10/2026 | 15/10/2026 | Building Event-Driven Architectures<br>SNS Exploration<br>Decoupling Solutions on AWS |
| 5 | Ôn tập giải pháp backend phi máy chủ và tối ưu kiến trúc<br>Trong buổi học, tôi đã theo dõi luồng API Gateway, Lambda, DynamoDB, SNS và SQS; xem xét khuyến nghị về hiệu năng, chi phí, Exercise 1, thử thách proof-of-concept và bài đánh giá trong bối cảnh ứng dụng tìm ưu đãi MacBook. | 16/10/2026 | 16/10/2026 | Customer #1: Solution Overview<br>Exercise 1 Walkthrough<br>Architecture Optimizations for Week 1 |

### Kết quả và kiến thức thu nhận

* Đã chuyển yêu cầu khách hàng thành thiết kế backend phi máy chủ.
* Giải thích được cách API Gateway, Lambda và DynamoDB hỗ trợ backend web.
* Phân biệt được thông báo SNS với cơ chế đệm, xử lý nền của SQS.
* Đã xem xét yếu tố hiệu năng và chi phí của thiết kế cho ứng dụng tìm ưu đãi MacBook.
