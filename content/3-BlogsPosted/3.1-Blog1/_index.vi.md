---
title: "Phân tích dữ liệu mạng xã hội với Amazon Bedrock"
date: 2026-11-15
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

**Ngày đăng:** 15/11/2026

[Xem bài viết gốc trên Facebook](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2338745343557091)

Một doanh nghiệp có thể nhận được hàng nghìn bài đăng, bình luận và đánh giá mỗi ngày trên Facebook, Instagram hay X. Việc đọc và phân loại thủ công những nội dung này sẽ tốn nhiều thời gian, đặc biệt khi doanh nghiệp muốn nhanh chóng phát hiện khách hàng đang phàn nàn về vấn đề gì hoặc sản phẩm nào đang được quan tâm.
Guidance for Social Media Insights on AWS đưa ra một kiến trúc giúp tự động thu thập dữ liệu mạng xã hội, sử dụng Amazon Bedrock để phân tích nội dung và chuyển kết quả thành những thông tin có thể khai thác.

## 1. Tổng quan kiến trúc

Thay vì chỉ lưu trữ bài đăng dưới dạng văn bản, hệ thống sử dụng Large Language Model (LLM) để trích xuất các thông tin có cấu trúc như:

- **Cảm xúc (sentiment):** Cảm xúc của người đăng, chẳng hạn tích cực, tiêu cực hoặc trung lập.
- **Chủ đề (topics):** Chủ đề chính được đề cập.
- **Thực thể (entities):** Các thực thể như tên sản phẩm, thương hiệu hoặc tổ chức.
- **Địa điểm (locations):** Địa điểm được nhắc đến trong bài đăng.

Ví dụ, khi khách hàng đăng bài: "Sản phẩm A có chất lượng tốt nhưng thời gian giao hàng quá lâu tại Hà Nội", hệ thống có thể xác định cảm xúc chung, sản phẩm được nhắc đến, vấn đề giao hàng và địa điểm liên quan.

## 2. Quy trình hoạt động

Kiến trúc được chia thành các giai đoạn chính:

### Bước 1. Thu thập dữ liệu mạng xã hội

Amazon ECS chạy các container trên AWS Fargate để duy trì kết nối với những nền tảng mạng xã hội được tích hợp.
Thông tin xác thực và access token được lưu trong AWS Systems Manager Parameter Store, trong khi Amazon ECR lưu trữ container image.

### Bước 2. Tiếp nhận bài đăng

Khi có bài đăng mới, dữ liệu được đưa vào Amazon SQS.
SQS đóng vai trò hàng đợi trung gian, giúp tách biệt quá trình thu thập dữ liệu khỏi quá trình xử lý. Nhờ đó, hệ thống có thể tiếp nhận dữ liệu ngay cả khi lượng bài đăng tăng đột biến.

### Bước 3. Điều phối xử lý

AWS Lambda thực hiện các tác vụ xử lý riêng biệt, còn AWS Step Functions điều phối thứ tự thực hiện các tác vụ này.
Cách tổ chức này giúp chia quy trình thành những bước nhỏ, dễ theo dõi và xử lý lỗi hơn.

### Bước 4. Phân tích bằng Amazon Bedrock

Nội dung bài đăng được gửi đến một Foundation Model thông qua Amazon Bedrock.
LLM phân tích văn bản và trả về các thông tin như sentiment, topics, entities và locations. Đây là bước chuyển đổi dữ liệu văn bản chưa có cấu trúc thành dữ liệu có thể phân tích.

### Bước 5. Xử lý và lưu trữ kết quả

Amazon Location Service có thể chuyển đổi tên địa điểm được trích xuất thành tọa độ địa lý.
Sau đó, nội dung bài đăng cùng metadata đã phân tích được lưu vào Amazon S3 để phục vụ truy vấn và phân tích về sau.

### Bước 6. Truy vấn và trực quan hóa

Amazon Athena cho phép truy vấn dữ liệu đã lưu trên S3 bằng SQL mà không cần xây dựng một hệ thống database riêng.
Amazon QuickSight có thể sử dụng dữ liệu này để xây dựng dashboard, giúp doanh nghiệp theo dõi cảm xúc khách hàng, chủ đề nổi bật và xu hướng thảo luận.

## 3. Vai trò của các dịch vụ AWS

- **ECS & Fargate:** Chạy tiến trình thu thập dữ liệu
- **ECR:** Lưu trữ container image
- **Parameter Store:** Quản lý access token
- **SQS:** Tiếp nhận và xếp hàng dữ liệu
- **Lambda:** Thực hiện các tác vụ xử lý
- **Step Functions:** Điều phối workflow
- **Bedrock:** Phân tích nội dung bằng LLM
- **Location Service:** Chuyển tên địa điểm thành tọa độ
- **S3:** Lưu trữ dữ liệu và kết quả
- **Athena:** Truy vấn dữ liệu bằng SQL
- **QuickSight:** Xây dựng dashboard

## 4. Một số vấn đề System Design đáng chú ý

### Tách biệt Data Ingestion và Data Processing

Sử dụng SQS làm hàng đợi giúp hệ thống không phải xử lý ngay lập tức mọi bài đăng khi dữ liệu vừa được thu thập. Điều này giúp giảm sự phụ thuộc giữa các thành phần và tăng khả năng chịu tải.

### Sử dụng LLM thay vì xử lý văn bản theo quy tắc cố định

Các phương pháp truyền thống thường phải xây dựng nhiều quy tắc hoặc mô hình riêng cho từng loại thông tin. Bedrock cho phép sử dụng LLM để xử lý nhiều nhiệm vụ ngôn ngữ trong cùng một workflow.
Tuy nhiên, kết quả từ LLM vẫn cần được kiểm tra và chuẩn hóa trước khi lưu trữ hoặc sử dụng cho báo cáo.

### Tối ưu chi phí xử lý

Không nhất thiết phải phân tích mọi bài đăng ngay khi nhận được. Với những hệ thống không yêu cầu độ trễ thấp, có thể gom dữ liệu thành các batch rồi xử lý theo lịch để giảm số lần gọi model và chi phí vận hành.

## 5. Bài học về System Design

Guidance for Social Media Insights on AWS cho thấy cách kết hợp kiến trúc event-driven với Generative AI để giải quyết một bài toán dữ liệu thực tế.
Thay vì xây dựng một hệ thống chỉ thu thập và lưu trữ bài đăng, doanh nghiệp có thể tạo ra một pipeline hoàn chỉnh:

Social Media → Data Ingestion → Processing → AI Analysis → Data Storage → Analytics.

Trong đó, Amazon Bedrock đóng vai trò phân tích ngôn ngữ, còn những dịch vụ như SQS, Lambda, Step Functions và S3 đảm nhiệm việc tiếp nhận, điều phối và lưu trữ dữ liệu.
Một lưu ý khi triển khai hiện nay: kiến trúc tham khảo ban đầu có Amazon Lookout for Metrics để phát hiện bất thường, nhưng dịch vụ này đã kết thúc hỗ trợ ngày 10/10/2025. Nếu xây dựng hệ thống mới, cần lựa chọn giải pháp thay thế như Amazon OpenSearch anomaly detection hoặc các dịch vụ AWS được khuyến nghị hiện hành.

## Tài liệu tham khảo

- [Hướng dẫn phân tích dữ liệu mạng xã hội trên AWS](https://docs.aws.amazon.com/solutions/social-media-insights-on-aws/)
- [Sơ đồ kiến trúc (PDF)](https://d1.awsstatic.com/solutions/guidance/architecture-diagrams/social-media-insights-on-aws.pdf)
- [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/)
- [Amazon SQS](https://docs.aws.amazon.com/sqs/)
- [AWS Step Functions](https://docs.aws.amazon.com/step-functions/)
- [Amazon Athena](https://docs.aws.amazon.com/athena/)
- [Amazon QuickSight](https://docs.aws.amazon.com/quicksight/)

![Sơ đồ phân tích dữ liệu mạng xã hội trên AWS](/images/3-BlogsPosted/3.1-Blog1/blogimage1.jpg)
