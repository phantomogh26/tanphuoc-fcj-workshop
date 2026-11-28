---
title: "Tự đánh giá"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Trong kỳ thực tập **First Cloud AI Journey (FCAJ)**, tôi áp dụng kiến thức AWS vào **Macket**, ứng dụng giúp người dùng tìm tin rao đồ điện tử đã qua sử dụng. Dự án cho tôi cơ hội nhìn lại khả năng thiết kế kiến trúc, triển khai ứng dụng và xử lý sự cố qua những công việc cụ thể.

### Kết quả đạt được

- **Thiết kế kiến trúc đám mây.** Tôi so sánh Amazon EC2, Amazon RDS, Amazon S3 và AWS Lambda dựa trên nhu cầu của ứng dụng. Tôi học cách giải thích việc chọn dịch vụ dựa trên quyền truy cập, chi phí vận hành và công sức bảo trì.
- **Phát triển ứng dụng.** Tôi tham gia đưa tin rao vào PostgreSQL, phân loại bằng AI Worker, cung cấp dữ liệu qua FastAPI và hiển thị tin theo nhóm sản phẩm trên Macket.
- **Xử lý sự cố.** Khi kiểm tra tích hợp, tôi phát hiện bản ghi mới nằm ở trạng thái chờ vì bước nhập dữ liệu chưa kích hoạt AI Worker. Qua đó, tôi học cách kiểm tra điểm chuyển giao giữa các dịch vụ và theo dõi một bản ghi qua từng bước.
- **Trình bày kỹ thuật.** Nhật ký hằng tuần và bài workshop giúp tôi rèn cách ghi lại quyết định, hướng dẫn người khác dựng lại hệ thống và nêu rõ từng lần kiểm tra đã xác nhận được điều gì.

### Những điểm cần cải thiện

1. **Kiểm tra toàn bộ luồng sớm hơn.** Ngay khi kết nối được hai bước, tôi muốn dùng một tin rao mẫu để theo dõi từ lúc nhập dữ liệu, qua bước xử lý, đến khi hiển thị trên giao diện. Tôi cũng muốn kiểm tra tình huống xử lý lỗi hoặc nhận trùng bản ghi.
2. **Giúp việc truy tìm lỗi dễ hơn.** Tôi muốn dùng cùng một mã bản ghi trong nhật ký của các thành phần và có cách phát hiện những tin rao nằm ở trạng thái chờ quá lâu.
3. **Giải thích quyết định bằng kết quả cụ thể.** Khi trình bày một phương án, tôi muốn nêu rõ yêu cầu cần đáp ứng, điểm đánh đổi và kết quả có thể kiểm chứng.

Mục tiêu tiếp theo của tôi là làm cho hệ thống đã tích hợp dễ chạy, dễ kiểm tra và dễ xử lý sự cố khi bàn giao cho người khác.

[Nhật ký hằng tuần](../1-worklog/) · [Workshop Macket](../5-workshop/)
