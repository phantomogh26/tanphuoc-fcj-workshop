---
title: "Nhật ký công việc tuần 12"
date: 2026-11-30
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

**Thời gian:** 30/11/2026 – 06/12/2026

### Trọng tâm học tập

* Rà soát các dịch vụ Macket đã triển khai và xác nhận cách EC2, RDS PostgreSQL, S3 kết nối với nhau.
* Cải thiện kết nối mạng riêng giữa máy chủ ứng dụng và S3.
* Kiểm tra log vận hành, kết quả ingestion, điểm nghẽn tích hợp và cơ hội giảm chi phí.
* Cập nhật sơ đồ kiến trúc theo môi trường thực tế.
* Tổng hợp tình hình triển khai và chuẩn bị báo cáo thực tập cuối kỳ.

### Hoạt động học tập trong tuần
| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 1 | Kiểm tra tài nguyên và quyền truy cập<br>Xác nhận kết nối giữa EC2, PostgreSQL trên RDS và S3, sau đó rà soát Security Group cùng quyền trên tài nguyên. | 30/11/2026 | 30/11/2026 | [Amazon VPC](https://docs.aws.amazon.com/vpc/) |
| 2 | Định tuyến lưu lượng S3 qua VPC Gateway Endpoint<br>Cấu hình S3 Gateway VPC Endpoint cho kết nối EC2 đến S3, kiểm tra bảng định tuyến liên quan và theo dõi đường đi của request S3. | 01/12/2026 | 01/12/2026 | [Gateway Endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html) |
| 3 | Rà soát tình trạng ứng dụng và chi phí<br>Kiểm tra log ứng dụng, kết quả ingestion và vấn đề AI Worker còn tồn đọng; cân nhắc các hướng giảm chi phí, tăng độ tin cậy và tự động hóa. | 02/12/2026 | 02/12/2026 | [AWS Pricing Calculator](https://calculator.aws/) |
| 4 | Cập nhật sơ đồ kiến trúc đám mây<br>Chỉnh sơ đồ để thể hiện dịch vụ đã triển khai, bố trí subnet và các kết nối giữa thành phần. | 03/12/2026 | 03/12/2026 | — |
| 5 | Tổng kết triển khai và chuẩn bị tài liệu bàn giao<br>Ghi lại kết quả dự án, giới hạn kỹ thuật và hướng cải thiện tiếp theo, đồng thời hoàn thiện báo cáo thực tập cuối kỳ. | 04/12/2026 | 05/12/2026 | — |

### Kết quả và kiến thức thu nhận

* Rà soát tình trạng hoạt động của Macket và môi trường AWS.
* Thiết lập S3 Gateway VPC Endpoint để tài nguyên trong VPC truy cập S3 theo đường riêng.
* Kiểm tra lại quy tắc mạng, quyền tài nguyên và chi phí hạ tầng.
* Ghi nhận các vấn đề tích hợp còn tồn đọng cùng phương án xử lý tiềm năng.
* Cập nhật sơ đồ kiến trúc cho khớp với cấu hình đã triển khai.
* Tổng kết công việc dự án và chuẩn bị tài liệu kỹ thuật cuối kỳ.
