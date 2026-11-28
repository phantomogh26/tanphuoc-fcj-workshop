---
title: "Hear, Think, Speak"
date: 2026-10-24
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài thu hoạch sự kiện “Hear, Think, Speak”

### Mục tiêu sự kiện

- Tìm hiểu các khái niệm **tác nhân AI (AI agent)**, AI có khả năng tự chủ (agentic AI) và hệ thống gồm các tác nhân.
- Khám phá cách dùng AI để bảo mật ứng dụng và tự động hóa kiểm thử bảo mật.
- Tìm hiểu cách **AWS Resource Access Manager (AWS RAM)** hỗ trợ chia sẻ tài nguyên an toàn giữa nhiều tài khoản AWS.
- Hiểu kiến trúc nhiều tài khoản, quyền truy cập tài nguyên và quản trị tập trung.
- Tìm hiểu kiến trúc và cách triển khai **tác nhân AI giọng nói trên AWS**.
- Hiểu những đánh đổi giữa các kiến trúc tác nhân giọng nói và trường hợp áp dụng của từng kiến trúc.

### Nội dung nổi bật

#### Tác nhân AI và tự động hóa bảo mật ứng dụng

- Tìm hiểu tác nhân AI, AI có khả năng tự chủ và hệ thống gồm các tác nhân.
- Khảo sát Amazon Bedrock AgentCore, gồm Runtime và Memory.
- Hiểu cách tác nhân AI tự chủ hỗ trợ bảo mật ứng dụng trong suốt vòng đời phát triển.
- Tìm hiểu **Frontier Agent** và ba khả năng chính:
  - **Rà soát thiết kế:** Phân tích tài liệu kiến trúc trước khi viết mã.
  - **Rà soát mã:** Tự động quét các yêu cầu hợp nhất mã (pull request) để tìm lỗ hổng và thông tin bí mật bị lộ.
  - **Kiểm thử xâm nhập:** Tự động kiểm tra lỗ hổng bảo mật trên ứng dụng đang chạy.
- Tìm hiểu cách tác nhân AI tự lập kế hoạch và thực hiện các tác vụ kiểm tra bảo mật.
- Tìm hiểu cách tác nhân bảo mật dùng kết quả kiểm thử thực tế để xác nhận các lỗ hổng được phát hiện.

#### Bảo mật ứng dụng web với AWS Security Agent

- Tìm hiểu hạn chế của kiểm thử bảo mật truyền thống:
  - Kiểm thử xâm nhập thủ công mất nhiều thời gian.
  - Chi phí thuê chuyên gia bảo mật có chuyên môn sâu tương đối cao.
  - Phạm vi kiểm thử có thể khác nhau tùy vào kinh nghiệm của người thực hiện.
  - Kiểm toán bảo mật qua bên thứ ba có thể làm tăng đáng kể chi phí vận hành.
- Tìm hiểu cách AWS Security Agent tích hợp với pull request trên GitHub và GitLab.
- Xem cách công cụ rà soát tự động để lại nhận xét ngay tại dòng mã liên quan.
- Hiểu cách tính năng Auto-PR Fixes đề xuất bản vá mã nguồn.
- Tìm hiểu cách tính phí theo giờ thực hiện tác vụ và chương trình dùng thử miễn phí được giới thiệu tại sự kiện.
- Nhận diện các hạn chế của tác nhân bảo mật tự chủ:
  - **Rào cản xác thực:** MFA, xác thực sinh trắc học và mTLS có thể khiến tác nhân không hoàn tất tác vụ.
  - **Lỗi logic nghiệp vụ:** Các lỗ hổng loại này khó phát hiện khi thiếu ngữ cảnh.
  - **Thời gian thực hiện tác vụ:** Ứng dụng phức tạp có thể tiêu tốn nhiều giờ chạy, nên cần theo dõi mức sử dụng.

#### AWS Resource Access Manager và chia sẻ tài nguyên giữa các tài khoản

- Tìm hiểu cách **AWS Resource Access Manager (AWS RAM)** hỗ trợ chia sẻ tài nguyên an toàn giữa các tài khoản, đơn vị tổ chức (OU) hoặc toàn bộ tổ chức trong AWS Organizations.
- Hiểu các thách thức khi quản lý nhiều tài khoản và lợi ích của việc dùng chung tài nguyên.
- Tìm hiểu các thành phần chính của cấu hình chia sẻ tài nguyên:
  - **Tài nguyên:** Các tài nguyên AWS được chia sẻ.
  - **Chủ thể được cấp quyền (principal):** Tài khoản AWS, OU, tổ chức, vai trò IAM và người dùng.
  - **Quyền được quản lý:** Xác định hành động được phép và điều kiện truy cập.
  - **Cấu hình chia sẻ tài nguyên (resource share):** Liên kết tài nguyên, chủ thể và quyền trong một Region.
- Tìm hiểu quy trình chia sẻ tài nguyên:
  - Bật tính năng chia sẻ với AWS Organizations.
  - Tạo cấu hình chia sẻ tài nguyên.
  - Thêm tài nguyên cần chia sẻ.
  - Thêm chủ thể được cấp quyền.
  - Gắn quyền được quản lý.
- Xem các nhóm tài nguyên AWS có thể chia sẻ:
  - **Điện toán và năng lực cấp phát:** EC2 Capacity Reservations, Capacity Blocks for ML và Dedicated Hosts.
  - **Dữ liệu, AI và vận hành:** Glue Data Catalog, cơ sở dữ liệu, mô hình tùy chỉnh của Amazon Bedrock và tài nguyên SageMaker AI.
  - **Mạng:** Mạng con VPC, Transit Gateway, quy tắc Route 53 Resolver và Cloud WAN.
  - **Bảo mật và khả năng phục hồi:** AWS Private CA, bản sao lưu CloudHSM và chính sách Network Firewall.
- Phân biệt quyền sở hữu tài nguyên với quyền sử dụng tài nguyên được chia sẻ.
- Tìm hiểu cách bên nhận truy cập tài nguyên qua bảng điều khiển của dịch vụ AWS tương ứng, CLI và API.

#### Quyền trong AWS RAM, AWS Organizations, Region và Availability Zone

- Hiểu cách **quyền được quản lý trong AWS RAM** kiểm soát việc truy cập tài nguyên dùng chung.
- Tìm hiểu quyền mặc định và quyền do khách hàng quản lý.
- Tìm hiểu cách các quyền xác định hành động được phép, ARN của tài nguyên, chủ thể và những điều kiện bổ sung.
- Hiểu cách chính sách IAM của bên nhận và chính sách kiểm soát dịch vụ (SCP) áp đặt thêm các giới hạn truy cập.
- Tìm hiểu cách AWS Organizations chia sẻ tài nguyên cho các tài khoản thuộc OU được chọn mà không cần gửi lời mời riêng.
- Hiểu giới hạn chia sẻ theo Region và cách xử lý tài nguyên toàn cầu.
- Tìm hiểu vì sao nên dùng mã định danh Availability Zone (AZ ID) khi chia sẻ mạng con giữa các tài khoản.
- Hiểu rằng cùng một tên AZ có thể tương ứng với các vùng vật lý khác nhau giữa những tài khoản, còn AZ ID xác định nhất quán cùng một vùng vật lý.

#### Kiến trúc doanh nghiệp với AWS RAM trong môi trường nhiều tài khoản

- Hiểu cách AWS RAM hỗ trợ quản lý hạ tầng tập trung trong môi trường AWS nền tảng (landing zone) của doanh nghiệp.
- Tìm hiểu kiến trúc **VPC dùng chung**, cho phép nhiều tài khoản sử dụng hạ tầng mạng do một đầu mối quản lý.
- Hiểu cách các tài khoản chạy ứng dụng có thể tạo tài nguyên trong mạng con dùng chung mà không cần dựng lại hạ tầng VPC.
- Tìm hiểu cách tập trung hạ tầng mạng để sử dụng tài nguyên hiệu quả hơn và giảm trùng lặp.
- Xem các trường hợp sử dụng trong doanh nghiệp, gồm dịch vụ dùng chung, công cụ bảo mật, DNS, ghi nhật ký và nền tảng dữ liệu.
- Hiểu cách AWS RAM hỗ trợ kiến trúc mạng có trung tâm kết nối (hub-and-spoke) và quản lý tài nguyên tập trung.
- Tìm hiểu các cách vận hành:
  - **AWS CloudTrail:** Ghi lại hoạt động chia sẻ tài nguyên để phục vụ kiểm toán.
  - **Amazon EventBridge:** Theo dõi thay đổi trạng thái chia sẻ tài nguyên.
  - **AWS CloudFormation:** Quản lý cấu hình chia sẻ tài nguyên bằng mã hạ tầng.
- Nhận ra tầm quan trọng của hạn mức, AZ ID, quản lý quyền và giám sát tài nguyên thường xuyên.

#### Xây dựng tác nhân AI giọng nói cho doanh nghiệp trên AWS

- Tìm hiểu kiến trúc hệ thống AI giọng nói được triển khai trong tài khoản AWS của khách hàng.
- Khám phá cách tích hợp ứng dụng web, phần mềm gọi điện, cuộc gọi điện thoại, mô hình ngôn ngữ lớn (LLM) và API của hệ thống phía máy chủ.
- Tìm hiểu cách truy cập khả năng xử lý của LLM trên **Amazon Bedrock** qua AWS PrivateLink.
- Hiểu vai trò của các dịch vụ AWS trong kiến trúc:
  - **AWS WAF và Application Load Balancer:** Xử lý lưu lượng web và kiểm soát truy cập ứng dụng.
  - **Amazon EC2:** Chạy hạ tầng máy chủ SIP.
  - **Amazon EKS:** Chạy các tiến trình xử lý của tác nhân giọng nói.
  - **Amazon S3:** Lưu bản ghi âm cuộc gọi và các kết quả liên quan.
  - **Amazon RDS và ElastiCache:** Lưu dữ liệu ứng dụng và hỗ trợ bộ nhớ đệm.
- Tìm hiểu các thành phần xử lý một cuộc gọi:
  - **Máy chủ đa phương tiện:** Quản lý kết nối WebRTC.
  - **Khử tiếng ồn:** Dùng Krisp để cải thiện chất lượng âm thanh.
  - **Phát hiện tiếng nói (VAD):** Dùng Silero và Smart Turn để nhận biết tiếng nói và quản lý lượt hội thoại.
  - **Chuyển giọng nói thành văn bản (STT):** Chuyển lời nói đầu vào thành văn bản.
  - **LLM và bộ điều phối hội thoại:** Xử lý yêu cầu, gọi công cụ và truy xuất thông tin.
  - **Chuyển văn bản thành giọng nói (TTS):** Phát phản hồi dưới dạng lời nói.
- Hiểu các yếu tố ảnh hưởng đến độ trễ, gồm thời gian chờ để xác định người dùng đã nói xong, độ trễ đến token đầu tiên của LLM và cách xử lý khi người dùng ngắt lời.
- Tìm hiểu các bước sau cuộc gọi, gồm lưu bản ghi âm vào S3, chuyển lời nói thành văn bản, tóm tắt, chấm điểm chất lượng và tích hợp webhook.

#### Ứng dụng AI giọng nói tại một ngân hàng Việt Nam

- Tìm hiểu thử nghiệm chứng minh tính khả thi tại một ngân hàng lớn ở Việt Nam.
- Hiểu cách tác nhân giọng nói xử lý cuộc gọi đến và thực hiện cuộc gọi đi cho ngân hàng.
- Xem các tình huống cụ thể:
  - **Cuộc gọi đến:** Xử lý yêu cầu khóa thẻ và tra cứu giao dịch.
  - **Xác minh danh tính:** Kiểm tra số căn cước công dân và ngày sinh. Nếu xác minh không thành công sau các lần thử, chuyển cuộc gọi cho nhân viên.
  - **Cuộc gọi đi:** Gọi giới thiệu thẻ tín dụng theo kịch bản.
  - **Tích hợp hệ thống ngân hàng lõi:** Tương tác với hệ thống qua các API đã được công bố.
- Xem kết quả thử nghiệm được trình bày:
  - 799 cuộc gọi thử nghiệm trong một tháng.
  - Tỷ lệ nhận diện đúng ý định đạt 93% trên 871 lượt hội thoại đã gán nhãn.
  - Phân loại đúng 35/35 kết quả cuộc gọi đi.
- Hiểu cách kiểm tra ngẫu nhiên bởi con người và dữ liệu đã gán nhãn giúp đánh giá hiệu năng hệ thống.

#### Ba cách xây dựng tác nhân giọng nói

- Tìm hiểu ba hướng thiết kế:
  - **Kiến trúc nối tiếp (cascade):** ASR → LLM → TTS, tách riêng nhận dạng giọng nói, xử lý ngôn ngữ và tạo giọng nói.
  - **Kiến trúc giọng nói sang giọng nói (S2S):** Một mô hình duy nhất tiếp nhận âm thanh và tạo âm thanh phản hồi.
  - **Kiến trúc S2S song công toàn phần:** Hỗ trợ nghe và nói đồng thời qua hai luồng âm thanh riêng.
- So sánh các cách tiếp cận theo độ trễ, độ tự nhiên, khả năng kiểm soát, chi phí và mức hỗ trợ ngôn ngữ.
- Hiểu lợi ích của kiến trúc nối tiếp khi cần đặt điểm kiểm tra giữa các bước và kiểm soát phản hồi chặt hơn.
- Tìm hiểu khả năng giữ lại ngữ điệu và sắc thái cảm xúc của mô hình S2S.
- Hiểu những thách thức của hệ thống giọng nói song công toàn phần, gồm độ phức tạp vận hành và chi phí hạ tầng.
- Hiểu những đánh đổi giữa dịch vụ do AWS quản lý và các thành phần tự triển khai.

### Bài học rút ra

#### Phát triển tác nhân AI và bảo mật

- Hiểu cách tác nhân AI tự chủ hỗ trợ rà soát thiết kế, rà soát mã và kiểm thử xâm nhập.
- Nhận ra tiềm năng giảm thời gian và chi phí vận hành của công việc kiểm thử bảo mật.
- Hiểu các thách thức của kiểm thử tự động về xác thực, logic nghiệp vụ và mức tiêu thụ tài nguyên.
- Nhận ra tầm quan trọng của việc tích hợp kiểm thử bảo mật xuyên suốt vòng đời phát triển phần mềm.

#### Kiến trúc AWS và quản lý tài nguyên

- Hiểu cách **AWS RAM** chia sẻ tài nguyên giữa các tài khoản AWS mà không cần nhân bản hạ tầng.
- Phân biệt tài nguyên, chủ thể, quyền được quản lý và cấu hình chia sẻ tài nguyên.
- Hiểu cách AWS Organizations và SCP hỗ trợ quản trị tập trung và cấp quyền tối thiểu.
- Nhận ra vai trò của Region và AZ ID khi thiết kế kiến trúc nhiều tài khoản.
- Tìm hiểu cách VPC dùng chung và quản lý mạng tập trung cải thiện mức sử dụng tài nguyên và tính nhất quán.
- Hiểu vai trò của CloudTrail, EventBridge và CloudFormation trong hoạt động chia sẻ tài nguyên.

#### AI giọng nói và ứng dụng doanh nghiệp

- Nắm các thành phần chính của một hệ thống AI giọng nói hoàn chỉnh.
- Hiểu cách tích hợp Amazon Bedrock vào quy trình xử lý giọng nói.
- Nhận ra tầm quan trọng của độ trễ, khả năng xử lý khi người dùng ngắt lời và nhận biết lượt hội thoại.
- So sánh kiến trúc nối tiếp, giọng nói sang giọng nói và song công toàn phần.
- Hiểu vai trò của việc tích hợp tác nhân giọng nói với các API và hệ thống phía máy chủ hiện có của doanh nghiệp.
- Hiểu cách dùng chỉ số hiệu năng từ thử nghiệm thực tế để đánh giá chất lượng tương tác với khách hàng.

### Ứng dụng vào công việc

- Cân nhắc dùng tác nhân AI để tự động hóa rà soát thiết kế, rà soát mã và kiểm thử bảo mật.
- Đánh giá yêu cầu xác thực và hạn chế về logic nghiệp vụ trước khi dựa vào tác nhân bảo mật tự chủ.
- Dùng **AWS RAM** khi thiết kế kiến trúc nhiều tài khoản cần chia sẻ tài nguyên tập trung.
- Kết hợp quyền được quản lý, chính sách IAM và SCP để áp dụng nguyên tắc cấp quyền tối thiểu.
- Cân nhắc VPC dùng chung khi nhiều tài khoản chạy ứng dụng cần dùng chung hạ tầng mạng.
- Dùng CloudTrail và EventBridge để giám sát và kiểm toán hoạt động chia sẻ tài nguyên.
- Cân nhắc Amazon Bedrock khi tích hợp LLM vào ứng dụng giọng nói.
- Đánh giá độ trễ, độ chính xác, hỗ trợ ngôn ngữ và chi phí vận hành khi chọn kiến trúc AI giọng nói.
- Thiết kế quy trình sau cuộc gọi để lưu bản ghi âm, tạo bản chép lời, tóm tắt nội dung và đánh giá chất lượng tương tác.

### Trải nghiệm khi tham gia sự kiện

Tham gia **Hear, Think, Speak** giúp tôi tìm hiểu cách ứng dụng AI và AWS trong thực tế, từ tác nhân bảo mật tự chủ đến quản lý tài nguyên doanh nghiệp và hệ thống AI giọng nói.

Các phiên về tác nhân AI giới thiệu cách hệ thống tự chủ hỗ trợ nhiều giai đoạn của bảo mật ứng dụng, gồm rà soát thiết kế, rà soát mã và kiểm thử xâm nhập. Phần trình bày về AWS RAM giúp tôi hiểu sâu hơn về kiến trúc nhiều tài khoản, chia sẻ tài nguyên tập trung và quản trị truy cập qua các tình huống doanh nghiệp.

Phiên AI giọng nói đặc biệt hữu ích vì cho thấy cách nhiều công nghệ phối hợp để tạo thành một hệ thống hội thoại hoàn chỉnh. Ví dụ tại ngân hàng Việt Nam giúp tôi hình dung cách tích hợp tác nhân AI với hạ tầng sẵn có của doanh nghiệp, đồng thời cân nhắc độ trễ, độ chính xác và yêu cầu vận hành.

> Hear, Think, Speak giúp tôi hiểu thêm về tác nhân AI, kiến trúc AWS nhiều tài khoản và hệ thống AI giọng nói. Tôi cũng hiểu rõ hơn những thách thức thực tế khi triển khai các giải pháp AI cần bảo mật, khả năng mở rộng và độ tin cậy trong doanh nghiệp.

![Hình ảnh tại sự kiện Hear, Think, Speak](/images/4-EventParticipated/4.3-Hear-Think-Speak/event-image.jpg)
