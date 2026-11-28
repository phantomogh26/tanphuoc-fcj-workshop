---
title: "Nhật ký công việc tuần 11"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

**Thời gian:** 23/11/2026 – 29/11/2026

### Trọng tâm học tập

* Thiết kế luồng phân loại để tách tin rao đồ điện tử phù hợp khỏi quảng cáo thương mại và bài đăng khác.
* Xử lý dữ liệu scraping bằng AI Worker và theo dõi trạng thái từng bản ghi.
* Cung cấp dữ liệu thu thập qua FastAPI và hỗ trợ duyệt theo sản phẩm.
* Xây dựng giao diện Macket dạng marketplace, phân nhóm đồ điện tử và mẫu MacBook.
* Kiểm tra sự phối hợp giữa thu thập, xử lý, lưu trữ và hiển thị dữ liệu.

### Hoạt động học tập trong tuần
| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 1 | Xây dựng quy tắc phân loại bài đăng<br>Phác thảo các bước xử lý AI và xem mẫu bài Facebook để phân biệt tin rao phù hợp, nội dung quảng bá thương mại và dấu hiệu của người bán cá nhân. | 23/11/2026 | 23/11/2026 | — |
| 2 | Phát triển AI Worker<br>Thiết lập worker xử lý bài đăng cùng các trạng thái phân loại; xem lại phần tích hợp vector embedding và khả năng dùng để tìm sản phẩm tương tự. | 24/11/2026 | 24/11/2026 | [PostgreSQL](https://www.postgresql.org/docs/) |
| 3 | Cung cấp tin đăng qua API backend<br>Bổ sung route FastAPI để lấy bài đã scrape và duyệt theo sản phẩm, kết nối truy vấn PostgreSQL, đồng thời rà luồng media trên S3. | 25/11/2026 | 25/11/2026 | [FastAPI Documentation](https://fastapi.tiangolo.com/) |
| 4 | Phát triển giao diện Macket<br>Xây dựng frontend dạng marketplace, nhóm tin theo danh mục điện tử và mẫu MacBook, rồi kết nối giao diện với API backend. | 26/11/2026 | 26/11/2026 | — |
| 5 | Kiểm tra luồng tích hợp ứng dụng<br>Kiểm thử cùng lúc Apify, ingestion, PostgreSQL trên RDS, AI Worker và ứng dụng web; log cho thấy bản ghi mới vẫn chờ do ingestion chưa tự khởi chạy worker. | 27/11/2026 | 27/11/2026 | [AWS Lambda](https://docs.aws.amazon.com/lambda/) |

### Kết quả và kiến thức thu nhận

* Thiết lập quy trình dùng AI để phân loại bài đăng đã thu thập.
* Xác định dấu hiệu nhận diện tin đồ điện tử phù hợp và người bán thương mại.
* Kết nối API backend với dữ liệu Facebook lưu trong PostgreSQL.
* Tạo giao diện marketplace để duyệt tin theo danh mục sản phẩm.
* Kiểm tra luồng thu thập và nhập dữ liệu thủ công giữa các thành phần.
* Phát hiện ingestion chưa kích hoạt AI Worker tự động, khiến dữ liệu mới ở trạng thái chờ.
