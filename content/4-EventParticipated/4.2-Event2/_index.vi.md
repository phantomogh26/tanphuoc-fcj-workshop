---
title: "Fireside Chat with Dr. Werner"
date: 2026-10-02
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Bài thu hoạch sự kiện “Fireside Chat with Dr. Werner”

### Mục tiêu sự kiện

- Tìm hiểu quá trình phát triển của **điện toán đám mây** và tương lai của AI.
- Hiểu những thách thức khi xây dựng và vận hành hệ thống trên quy mô toàn cầu.
- Tìm hiểu các nguyên tắc kỹ thuật đứng sau hạ tầng phân tán của Amazon.
- Tìm hiểu cách AI đang thay đổi ngành kỹ thuật phần mềm và vai trò của lập trình viên.
- Hiểu tầm quan trọng của tư duy hệ thống, tinh thần chịu trách nhiệm, giao tiếp và học tập liên tục.
- Trao đổi góc nhìn với các chuyên gia công nghệ và cộng đồng lập trình viên.

### Nội dung nổi bật

#### Sự phát triển của điện toán đám mây và những bài học từ Amazon

- Tìm hiểu những thách thức về hạ tầng mà Amazon gặp phải khi quy mô vận hành tăng lên.
- Hiểu vì sao cơ sở dữ liệu quan hệ truyền thống gặp khó khăn trước lưu lượng và khối lượng công việc ngày càng lớn của Amazon.
- Tìm hiểu sự cố cơ sở dữ liệu nghiêm trọng trong mùa mua sắm cuối năm đã gây thiệt hại đáng kể cho hoạt động kinh doanh.
- Hiểu cách Amazon phân tích mẫu truy cập cơ sở dữ liệu:
  - **70%** là truy vấn đơn giản theo cặp khóa và giá trị.
  - **20%** là truy vấn liên quan đến các bảng riêng lẻ, độc lập với nhau.
  - **10%** là thao tác thực sự cần đến khả năng của cơ sở dữ liệu quan hệ.
- Tìm hiểu cách những phát hiện này ảnh hưởng đến quyết định tự xây dựng công nghệ lưu trữ khóa và giá trị phân tán của Amazon.
- Hiểu nguồn gốc của **Amazon DynamoDB** và tầm quan trọng của việc thiết kế hạ tầng theo nhu cầu thực tế.
- Nhận ra vì sao hệ thống quy mô lớn đôi khi cần giải pháp được xây dựng riêng cho một mục đích cụ thể.

#### Xây dựng hệ thống đáng tin cậy trên quy mô toàn cầu

- Tìm hiểu các nguyên tắc kỹ thuật giúp hệ thống phân tán có tính sẵn sàng cao và khả năng phục hồi.
- Khám phá bốn phương pháp vận hành quan trọng của Amazon:
  - **Đo ở phân vị 99,9:** Độ trễ trung bình có thể che khuất trải nghiệm của người dùng gặp phản hồi chậm. Chỉ số như P99.9 giúp phát hiện các trường hợp này.
  - **Mọi thành phần đều có thể gặp sự cố:** Thiết kế hệ thống với giả định rằng từng thành phần và hạ tầng đều có thể hỏng trong quá trình vận hành.
  - **GameDays:** Chủ động mô phỏng sự cố để đánh giá khả năng chịu lỗi, chuyển đổi dự phòng tự động và phục hồi.
  - **Trả theo mức sử dụng:** Hiểu cách điện toán đám mây thay đổi mô hình chi phí CNTT khi khách hàng trả tiền theo lượng tài nguyên thực tế sử dụng.
- Nhận ra tầm quan trọng của việc tự động hóa quá trình phục hồi để giảm phụ thuộc vào thao tác thủ công.
- Hiểu cách kỷ luật vận hành giúp duy trì độ tin cậy lâu dài của hệ thống.

#### Hình mẫu “Renaissance Developer” trong thời đại AI

- Tìm hiểu cách AI thay đổi các kỹ năng mà kỹ sư phần mềm cần để làm việc hiệu quả.
- Khám phá năm phẩm chất của **Renaissance Developer**, hình mẫu lập trình viên có kiến thức đa lĩnh vực:
  - **Tò mò và học tập liên tục:** Học công nghệ mới, thử nghiệm công cụ chưa quen và thích nghi với những thay đổi trong cách làm kỹ thuật.
  - **Tư duy hệ thống:** Hiểu kiến trúc tổng thể và cách từng thành phần tương tác trong hệ thống phức tạp.
  - **Tinh thần chịu trách nhiệm:** Chịu trách nhiệm về phần mềm mình xây dựng, từ độ tin cậy và bảo mật đến cách phần mềm hoạt động trong thực tế.
  - **Năng lực hình chữ T:** Có chuyên môn sâu trong một lĩnh vực kỹ thuật và kiến thức rộng ở các lĩnh vực liên quan.
  - **Kỹ năng giao tiếp:** Hiểu yêu cầu của khách hàng, xác định vấn đề kinh doanh thực tế và truyền đạt các quyết định kỹ thuật.
- Hiểu nguyên tắc **“Bạn xây dựng hệ thống thì bạn chịu trách nhiệm về hệ thống đó.”**
- Nhận ra trách nhiệm của lập trình viên đối với cả mã do AI tạo ra.
- Hiểu vì sao kỹ sư cần nắm các nguyên tắc rộng hơn từng ngôn ngữ lập trình hay framework cụ thể.
- Tìm hiểu cách kết hợp chuyên môn sâu và kiến thức rộng để đưa ra quyết định kiến trúc tốt hơn.

#### AI và năng suất phát triển phần mềm

- Hiểu cách AI rút ngắn thời gian xây dựng nguyên mẫu và thử nghiệm ý tưởng.
- Tìm hiểu cách một số công việc phát triển từng mất nhiều tuần có thể hoàn thành trong vài giờ khi có AI hỗ trợ.
- Sử dụng AI để tăng năng suất và tiếp tục dựa vào phán đoán chuyên môn khi ra quyết định.
- Hiểu các hạn chế của mã do AI tạo ra, gồm lỗ hổng bảo mật tiềm ẩn, tình huống biên và hiệu năng kém.
- Nhận ra tầm quan trọng của việc rà soát, xác thực và kiểm thử kết quả do AI tạo ra trước khi triển khai thực tế.
- Hiểu vì sao khả năng phán đoán, sáng tạo, đồng cảm và tinh thần trách nhiệm nghề nghiệp vẫn cần thiết.
- Nhận ra giá trị của việc học và thử nghiệm công nghệ mới khi công cụ và cách làm thay đổi.

### Bài học rút ra

#### Kiến trúc đám mây và hệ thống phân tán

- Hiểu cách những giới hạn hạ tầng thực tế thúc đẩy sự ra đời của công nghệ mới như DynamoDB.
- Chọn giải pháp lưu trữ dữ liệu dựa trên cách ứng dụng thực sự truy cập và xử lý dữ liệu.
- Nắm các nguyên tắc về tính sẵn sàng cao, khả năng chịu lỗi và phục hồi tự động.
- Hiểu vì sao các chỉ số độ trễ ở phân vị cao quan trọng khi đánh giá hiệu năng hệ thống.
- Nhận ra giá trị của việc mô phỏng sự cố và kiểm tra khả năng vận hành thường xuyên qua GameDays.
- Hiểu cách mô hình trả theo mức sử dụng ảnh hưởng đến kế hoạch hạ tầng và quản lý chi phí.

#### Kỹ thuật phần mềm trong thời đại AI

- Hiểu cách AI thay đổi quy trình phát triển và vì sao kiến thức kỹ thuật nền tảng vẫn quan trọng.
- Nhận ra vai trò của tư duy hệ thống khi thiết kế ứng dụng phức tạp.
- Hiểu trách nhiệm của kỹ sư đối với chất lượng phần mềm và cách phần mềm hoạt động khi triển khai thực tế.
- Phát triển đồng thời chuyên môn kỹ thuật sâu và kiến thức rộng ở các lĩnh vực liên quan.
- Xem giao tiếp là một kỹ năng kỹ thuật thiết yếu, nhất là khi chuyển yêu cầu kinh doanh thành giải pháp.
- Duy trì việc học tập khi công nghệ và công cụ phát triển thay đổi nhanh.

#### AI và năng suất của lập trình viên

- Nhận ra cách AI đẩy nhanh việc tạo nguyên mẫu và phát triển phần mềm.
- Hiểu tầm quan trọng của việc con người kiểm tra mã do AI tạo ra.
- Đánh giá giải pháp do AI đề xuất về tính đúng đắn, bảo mật, hiệu năng và khả năng bảo trì.
- Sử dụng AI như công cụ hỗ trợ phát triển và chịu trách nhiệm về kết quả kỹ thuật.

### Ứng dụng vào công việc

- Xem xét mẫu truy cập dữ liệu và yêu cầu của ứng dụng khi chọn cơ sở dữ liệu và thiết kế lưu trữ.
- Áp dụng nguyên tắc chịu lỗi khi thiết kế hệ thống trên AWS để sự cố ở một thành phần không làm gián đoạn toàn bộ dịch vụ.
- Theo dõi độ trễ ở các phân vị cao cùng những chỉ số hiệu năng khác, bên cạnh thời gian phản hồi trung bình.
- Cân nhắc mô phỏng sự cố và cơ chế phục hồi tự động khi đánh giá độ tin cậy của hệ thống.
- Dùng công cụ AI để tăng tốc tạo nguyên mẫu, phát triển và thử nghiệm với sự giám sát của con người.
- Kiểm tra và kiểm thử kỹ mã do AI tạo ra trước khi tích hợp vào ứng dụng.
- Mở rộng hiểu biết về kiến trúc hệ thống, cơ sở dữ liệu, mạng, bảo mật và thiết kế ứng dụng.
- Cải thiện kỹ năng giao tiếp để hiểu yêu cầu, xác định đúng vấn đề và giải thích các đánh đổi kỹ thuật.
- Chịu trách nhiệm với hệ thống trong suốt vòng đời, từ triển khai và giám sát đến xử lý sự cố và bảo trì.

### Trải nghiệm khi tham gia sự kiện

Tham gia **Fireside Chat with Dr. Werner** giúp tôi tiếp cận góc nhìn của một trong những người có nhiều đóng góp cho điện toán đám mây hiện đại. Buổi trao đổi đề cập đến quá trình phát triển hạ tầng của Amazon, các nguyên tắc kỹ thuật và những quyết định khi xây dựng hệ thống vận hành trên quy mô toàn cầu.

Chủ đề tôi thấy đặc biệt thú vị là nguồn gốc của DynamoDB. Câu chuyện cho thấy những giới hạn hạ tầng thực tế có thể thúc đẩy đổi mới công nghệ. Tôi cũng hiểu rõ hơn tầm quan trọng của việc phân tích mẫu sử dụng, chọn công nghệ phù hợp và thiết kế hệ thống hướng đến độ tin cậy, khả năng mở rộng.

Cuộc trao đổi về **Renaissance Developer** cũng để lại cho tôi một bài học. Khi AI ngày càng ảnh hưởng đến cách phát triển phần mềm, kỹ sư cần kết hợp kiến thức chuyên môn với tư duy hệ thống, khả năng giao tiếp, sự tò mò và tinh thần chịu trách nhiệm. AI giúp đẩy nhanh quá trình phát triển, còn những người xây dựng phần mềm vẫn chịu trách nhiệm về sản phẩm cuối cùng.

> Fireside Chat with Dr. Werner giúp tôi hiểu thêm về hệ thống phân tán, phương pháp vận hành và tương lai của kỹ thuật phần mềm. Buổi trao đổi nhắc tôi tiếp tục học hỏi, rèn tư duy hệ thống và chịu trách nhiệm về các giải pháp mình xây dựng trong thời đại AI.

![Hình ảnh tại sự kiện Fireside Chat with Dr. Werner](/images/4-EventParticipated/4.2-Fireside-Chat/event-image.jpg)
