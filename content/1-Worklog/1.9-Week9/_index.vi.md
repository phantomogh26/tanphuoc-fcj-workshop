---
title: "Nhật ký công việc tuần 9"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

**Thời gian:** 09/11/2026 – 15/11/2026

### Trọng tâm học tập

* Xác định phạm vi Macket, dịch vụ hỗ trợ tìm tin rao đồ điện tử đã qua sử dụng lấy từ Facebook.
* Chuyển yêu cầu sản phẩm thành thiết kế AWS có cân nhắc khả năng mở rộng và chi phí hạ tầng.
* Chuẩn bị các thành phần mạng, máy chủ ứng dụng, cơ sở dữ liệu và lưu trữ media.
* Khởi tạo môi trường FastAPI và kiểm tra kết nối giữa các thành phần trên đám mây.
* Đưa ứng dụng lên tên miền và bảo vệ truy cập bằng HTTPS.

### Hoạt động học tập trong tuần
| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 1 | Xác định phạm vi dự án Macket<br>Phác thảo các thành phần chính của sản phẩm và luồng dự kiến để thu thập, xử lý tin đăng Facebook. | 09/11/2026 | 09/11/2026 | — |
| 2 | Lên phương án hạ tầng AWS<br>So sánh dịch vụ cho thiết kế dự kiến, gồm EC2, RDS, S3 và Lambda, sau đó rà lại chi phí hạ tầng. | 10/11/2026 | 10/11/2026 | [AWS Pricing Calculator](https://calculator.aws/) |
| 3 | Thiết lập VPC và máy chủ ứng dụng<br>Tạo subnet, bảng định tuyến, Security Group; khởi chạy Ubuntu trên EC2 và thiết lập quản trị từ xa qua SSH. | 11/11/2026 | 11/11/2026 | [Amazon VPC](https://docs.aws.amazon.com/vpc/) |
| 4 | Kết nối tầng cơ sở dữ liệu<br>Khởi tạo PostgreSQL trên RDS, giới hạn quyền truy cập và thiết lập kênh kết nối mã hóa giữa EC2 với RDS. | 12/11/2026 | 12/11/2026 | [Amazon RDS](https://docs.aws.amazon.com/rds/) |
| 5 | Khởi tạo dịch vụ FastAPI<br>Cấu hình SQLAlchemy cùng driver PostgreSQL, bổ sung health check và xử lý lỗi tích hợp database, kiểm thử embedding. | 13/11/2026 | 13/11/2026 | [FastAPI Documentation](https://fastapi.tiangolo.com/) |
| 6 | Chuẩn bị lưu trữ media và phục vụ web<br>Cấu hình S3 để lưu media, đặt Nginx phía trước backend và đăng ký ứng dụng thành dịch vụ systemd. | 14/11/2026 | 14/11/2026 | [Amazon S3](https://docs.aws.amazon.com/s3/) |
| 7 | Mở truy cập an toàn qua tên miền<br>Trỏ macket.io.vn về máy chủ và cấp chứng chỉ HTTPS bằng Certbot. | 14/11/2026 | 14/11/2026 | [Certbot](https://certbot.eff.org/) |

### Kết quả và kiến thức thu nhận

* Đã xác định phạm vi ban đầu của sản phẩm và kiến trúc AWS cho Macket.
* Đã chuẩn bị hạ tầng mạng, máy chủ, cơ sở dữ liệu và lưu trữ nền tảng.
* Cấu hình EC2 và xác nhận kết nối tới PostgreSQL trên RDS.
* Khởi chạy backend FastAPI, kiểm tra endpoint trạng thái của ứng dụng và database.
* Khắc phục lỗi tích hợp database ban đầu và thử nghiệm lưu vector embedding.
* Thiết lập tên miền, reverse proxy Nginx và HTTPS.
* Giao diện ban đầu của Macket đã truy cập được tại macket.io.vn, tạo nền tảng đám mây cho các bước phát triển tiếp theo.
