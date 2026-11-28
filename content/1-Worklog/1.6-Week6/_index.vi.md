---
title: "Nhật ký công việc tuần 6"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

**Thời gian:** 19/10/2026 – 25/10/2026

### Trọng tâm học tập

* Chuyển tình huống clickstream thành yêu cầu thu thập và phân tích dữ liệu.
* Đánh giá S3 làm lớp lưu trữ và Kinesis Data Firehose làm phương án tiếp nhận dữ liệu.
* Theo dõi hành trình dữ liệu từ lúc tiếp nhận đến truy vấn Athena và trực quan hóa bằng QuickSight.
* Liên hệ kiến trúc trong khóa học với luồng Apify-to-AWS dự kiến cho dự án.

### Hoạt động học tập trong tuần
| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 1 | Phân tích tình huống phân tích dữ liệu clickstream<br>Trong buổi học, tôi đã xem xét lý do công ty phần mềm thu thập dữ liệu clickstream; phân tích yêu cầu về nguồn, tiếp nhận, lưu trữ, truy vấn và trực quan hóa; ôn tập các nhóm dịch vụ dữ liệu AWS. | 19/10/2026 | 19/10/2026 | Customer #2: Use Case and Requirements<br>Customer #2: Requirements Breakdown<br>An Overview of Data Analytics on AWS |
| 2 | Chọn Amazon S3 làm lớp lưu trữ phân tích<br>Trong buổi học, tôi đã tìm hiểu S3 trong phân tích dữ liệu; xem xét bucket, object, storage class và kiểu truy cập; tìm hiểu Cross-Region Replication và vòng đời object để quản lý độ bền, lưu trữ. | 20/10/2026 | 20/10/2026 | Why Amazon S3 for Storage?<br>Exploring Amazon S3<br>Amazon S3 Cross-Region Replication and Object Lifecycle |
| 3 | Chọn dịch vụ tiếp nhận dữ liệu với Amazon Kinesis<br>Trong buổi học, tôi đã phân biệt tiếp nhận theo lô và truyền luồng; tìm hiểu Kinesis Data Firehose chuyển dữ liệu đến nơi lưu trữ; so sánh các lựa chọn Kinesis cho tình huống khách hàng. | 21/10/2026 | 21/10/2026 | Choosing a Service for Data Ingestion<br>Exploring Amazon Kinesis<br>Differences Between Amazon Kinesis Services |
| 4 | Truy vấn và trực quan hóa dữ liệu phân tích<br>Trong buổi học, tôi đã xem xét cách Athena truy vấn dữ liệu S3 và QuickSight trực quan hóa kết quả; theo dõi luồng từ Kinesis Data Firehose đến S3, Athena và QuickSight; cân nhắc cách kết quả hỗ trợ quyết định kinh doanh. | 22/10/2026 | 22/10/2026 | Accessing the Ingested Data<br>Exploring Amazon Athena<br>Visualizing the Data |
| 5 | Ôn tập kiến trúc phân tích dữ liệu và các phương án tối ưu<br>Trong buổi học, tôi đã tổng kết vai trò S3, Kinesis Data Firehose, Athena, QuickSight; học khuyến nghị tối ưu tuần 2, Exercise 2, thử thách proof-of-concept và bài đánh giá; so sánh với luồng Apify-to-AWS dự kiến cho dự án. | 23/10/2026 | 23/10/2026 | Customer #2: Solution Overview<br>Exercise 2 Walkthrough<br>Architecture Optimizations for Week 2 |

### Kết quả và kiến thức thu nhận

* Đã phác thảo các giai đoạn của pipeline phân tích dữ liệu phi máy chủ.
* Mô tả được cách S3 và Kinesis Data Firehose đảm nhiệm lưu trữ, tiếp nhận dữ liệu.
* Giải thích được cách Athena và QuickSight truy vấn, trình bày dữ liệu phân tích.
* Đã liên hệ mô hình trong khóa học với luồng Apify-to-AWS dự kiến.
