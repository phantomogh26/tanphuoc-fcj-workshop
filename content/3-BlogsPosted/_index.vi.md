---
title: "Các bài blog đã đăng"
date: 2026-11-23
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Phần này tổng hợp ba bài viết về AWS mà tôi tìm hiểu trong kỳ thực tập FCJ. Hai bài đầu trình bày cách dùng các dịch vụ phi máy chủ để thu thập và chuẩn hóa bài đăng mạng xã hội, sau đó phân tích nội dung bằng Amazon Bedrock. Chủ đề này giúp tôi hiểu rõ hơn luồng xử lý tin đăng trong dự án Macket. Bài thứ ba giải thích khi nào nên triển khai trên nhiều Availability Zone hoặc nhiều Region và mỗi lựa chọn ảnh hưởng thế nào đến khả năng phục hồi và chi phí.

### [Blog 1 - Phân tích dữ liệu mạng xã hội với Amazon Bedrock](3.1-blog1/)
Tổng quan quy trình phân tích dữ liệu mạng xã hội theo hướng sự kiện với Amazon Bedrock, SQS, Lambda, Step Functions, S3, Athena và QuickSight.

### [Blog 2 - Xây dựng pipeline thu thập dữ liệu mạng xã hội trên AWS](3.2-blog2/)
Tổng quan quy trình phi máy chủ theo hướng sự kiện để thu thập, chuẩn hóa và lưu trữ dữ liệu mạng xã hội với EventBridge, SQS, Step Functions, Lambda, DynamoDB, Comprehend và S3.

### [Blog 3 - Availability Zone trong AWS là gì?](3.3-blog3/)
Giải thích Region, Availability Zone, Multi-AZ, Multi-Region, tính sẵn sàng cao và các đánh đổi về chi phí, khả năng phục hồi.
