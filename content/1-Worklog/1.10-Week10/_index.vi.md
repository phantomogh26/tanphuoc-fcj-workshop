---
title: "Nhật ký công việc tuần 10"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

**Thời gian:** 16/11/2026 – 22/11/2026

### Trọng tâm học tập

* So sánh các cách thu thập bài đăng trong nhóm Facebook để chọn phương án phù hợp.
* Xây dựng pipeline tự động lấy tin rao đồ điện tử đã qua sử dụng.
* Kiểm soát chi phí và lọc bớt nội dung thương mại không phù hợp.
* Đưa dữ liệu đã chuẩn hóa vào PostgreSQL theo quy trình có thể lặp lại.
* Chuẩn bị đóng gói collector bằng container và cho chạy định kỳ.

### Hoạt động học tập trong tuần
| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 1 | Thử nghiệm crawler Facebook mã nguồn mở<br>Chạy thử crawler từ các thư viện công khai, tìm nguyên nhân lỗi cài dependency và phân tích JSON, rồi khảo sát lựa chọn khác. | 16/11/2026 | 16/11/2026 | [GitHub](https://github.com/) |
| 2 | Đánh giá Actor thu thập nhóm Facebook trên Apify<br>Chạy thử Actor đầu tiên và đánh giá mức phí cùng tỷ lệ lớn bài đăng đến từ người bán thương mại. | 17/11/2026 | 17/11/2026 | [Apify Store](https://apify.com/store) |
| 3 | Điều chỉnh cấu hình thu thập<br>Chuyển sang Actor có chi phí thấp hơn, chọn các nhóm hoạt động tích cực, tinh chỉnh cách sắp xếp, độ mới của bài, tham số thu thập và quy tắc loại người bán. | 18/11/2026 | 18/11/2026 | [Apify Documentation](https://docs.apify.com/) |
| 4 | Xây dựng mô-đun nhập dữ liệu bằng Python<br>Bổ sung khởi chạy tác vụ và lấy dataset, chuẩn hóa bài đăng cùng trường tác giả, ảnh, metadata; triển khai loại trùng và ghi dữ liệu vào database. | 19/11/2026 | 19/11/2026 | [Apify API](https://docs.apify.com/api/v2) |
| 5 | Chuẩn bị container và lịch chạy<br>Thiết lập Docker cho môi trường phát triển và chuẩn bị luồng chạy AWS Lambda với mục tiêu thu thập mỗi 10 phút; rà soát log và xử lý lỗi. | 20/11/2026 | 20/11/2026 | [Docker](https://docs.docker.com/), [AWS Lambda](https://docs.aws.amazon.com/lambda/) |

### Kết quả và kiến thức thu nhận

* Đã đối chiếu nhiều cách lấy dữ liệu Facebook và ghi nhận hạn chế của crawler mã nguồn mở ban đầu.
* Chọn dịch vụ scraping bên ngoài phù hợp hơn về độ ổn định và ngân sách.
* Giảm mức phí scraping ước tính từ khoảng 5 USD còn 0,20 USD trên 1.000 bài khi đổi Apify Actor.
* Tổng hợp các nhóm Facebook hoạt động tích cực, liên quan đến đồ điện tử cũ.
* Xây dựng collector, luồng nhập dữ liệu, kiểm tra trùng lặp và bộ lọc người bán thương mại.
* Chuẩn bị pipeline để đóng gói container và chạy theo lịch.
