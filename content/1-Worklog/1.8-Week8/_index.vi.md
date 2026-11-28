---
title: "Nhật ký công việc tuần 8"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

**Thời gian:** 02/11/2026 – 08/11/2026

### Trọng tâm học tập

* Nhận diện thách thức quản trị trong tình huống nhiều tài khoản của startup.
* Tìm hiểu cách Organizations, OU và IAM role tổ chức tài khoản, phân quyền truy cập.
* Ôn Identity Center, trust policy và quyền tối thiểu cho nhân sự cũng như truy cập liên tài khoản.
* Xem ghi log, thiết lập tài khoản và bảo trì định kỳ là các phần của quản trị nhất quán.
* Vận dụng bài capstone để tổng hợp quyết định kiến trúc và quản trị.

### Hoạt động học tập trong tuần
| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 1 | Phân tích tình huống quản trị tài khoản<br>Trong buổi học, tôi đã xem xét tình huống startup; phân tích yêu cầu tách tài khoản, kiểm soát truy cập, ghi log và tiêu chuẩn nhất quán; tìm hiểu lý do chiến lược nhiều tài khoản phù hợp với tổ chức và workload đang phát triển. | 02/11/2026 | 02/11/2026 | Customer #4: Use Case and Requirements<br>Customer #4: Requirements Breakdown<br>Why Multi-Account Strategies? |
| 2 | Tìm hiểu IAM role và truy cập giữa các tài khoản<br>Trong buổi học, tôi đã ôn tập IAM role, quan hệ tin cậy và quyền cần cho việc đảm nhận role liên tài khoản; theo dõi cách principal đảm nhận role khi policy cho phép; cân nhắc quyền tối thiểu và rủi ro truy cập. | 03/11/2026 | 03/11/2026 | IAM Roles - The AWS Authentication Core Mechanism<br>IAM Roles, Trust Relationships, and Permissions |
| 3 | Tổ chức tài khoản với AWS Organizations và OU<br>Trong buổi học, tôi đã tìm hiểu Organizations và quản lý tập trung tài khoản; cách OU nhóm tài khoản và việc di chuyển tài khoản ảnh hưởng đến quản trị; khám phá IAM Identity Center để quản lý quyền truy cập nhân sự. | 04/11/2026 | 04/11/2026 | Organizing Your Accounts Together Using OUs<br>AWS Organizations<br>Moving from One Account to Another |
| 4 | Ôn tập ghi log và cấp phát tài khoản tự động<br>Trong buổi học, tôi đã so sánh dịch vụ ghi log, tìm hiểu CloudTrail ghi nhận hoạt động tài khoản và sự kiện API; xem xét ghi log tập trung, tự động cấp phát, bảo trì thường xuyên và cấu hình tài khoản nhất quán. | 05/11/2026 | 05/11/2026 | Choosing Services for Logging<br>AWS CloudTrail<br>Logging Services |
| 5 | Ôn tập thực hành tốt về nhiều tài khoản và bài tổng kết khóa học<br>Trong buổi học, tôi đã tổng kết mối liên hệ giữa Organizations, IAM role, Identity Center và ghi log; ôn tập capstone, bài đánh giá cuối khóa; cân nhắc cách tách tài khoản, policy truy cập và log tập trung hỗ trợ dự án SaaS khi phát triển. | 06/11/2026 | 06/11/2026 | Multi-Account Best Practices<br>Capstone Project<br>Final Assessment |

### Kết quả và kiến thức thu nhận

* Giải thích được cách Organizations và OU hỗ trợ cấu trúc nhiều tài khoản.
* Mô tả được vai trò của IAM role, quan hệ tin cậy và quyền trong truy cập liên tài khoản.
* Đã ôn Identity Center, CloudTrail, ghi log tập trung và thực hành thiết lập tài khoản.
* Liên hệ được thực hành quản trị nhiều tài khoản với nhu cầu của ứng dụng SaaS đang phát triển.
