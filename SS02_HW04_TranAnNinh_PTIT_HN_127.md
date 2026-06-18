# BÀI 4: Phân tích & Lựa chọn (Liêm chính học thuật và Kiểm chứng đầu ra)

## Đáp án lựa chọn: B

## Phân tích lý do lựa chọn

Phương án B là lựa chọn đúng nhất vì thể hiện đầy đủ trách nhiệm của người học khi sử dụng AI hỗ trợ lập trình theo nội dung của Lesson 5.

AI chỉ là công cụ hỗ trợ học tập, không phải công cụ làm bài thay cho người học. Mặc dù đoạn mã do AI sinh ra có thể chạy được, người học vẫn phải chịu trách nhiệm cuối cùng đối với mọi dòng mã được nộp.

Trong trường hợp này, sinh viên đã nhận ra rằng việc sử dụng kiểu dữ liệu `double` trong bài toán tính lãi suất tài chính có thể gây ra sai số làm tròn. Thay vì sao chép nguyên văn kết quả từ AI, sinh viên chủ động:

* Tra cứu tài liệu Java chính thức để tìm hiểu giải pháp phù hợp.
* Tìm hiểu và xác nhận việc sử dụng `BigDecimal` trong các phép tính tài chính.
* Thiết kế lại prompt để yêu cầu AI sinh ra giải pháp tốt hơn.
* Tự viết chương trình kiểm thử với các trường hợp biên như:

  * Số tiền lớn.
  * Lãi suất rất nhỏ.
  * Thời gian gửi kéo dài nhiều tháng hoặc nhiều năm.
* Tự đánh giá kết quả trước khi nộp bài.

Cách làm này thể hiện tư duy:

**Yêu cầu AI → Đọc hiểu → Phản biện/Kiểm chứng → Tinh chỉnh → Áp dụng**

đúng với quy trình làm việc được khuyến nghị trong Lesson 5.

Ngoài ra, sinh viên có thể giải thích được lý do lựa chọn `BigDecimal` và mô tả được cách hoạt động của chương trình. Điều này chứng tỏ người học đã làm chủ kiến thức thay vì phụ thuộc hoàn toàn vào AI.

---

## Nhược điểm của phương án A

Phương án A thể hiện sự phụ thuộc mù quáng vào AI.

Các vấn đề bao gồm:

* Sao chép nguyên văn mã nguồn do AI sinh ra.
* Không kiểm tra tính phù hợp của giải pháp.
* Không đọc hiểu mã nguồn trước khi nộp.
* Tin tưởng hoàn toàn vào nhận định của AI.

Mặc dù chương trình có thể vượt qua một số bộ kiểm thử đơn giản, người học không chứng minh được rằng mình hiểu cách chương trình hoạt động.

Nếu giảng viên yêu cầu giải thích từng dòng lệnh hoặc đưa thêm các trường hợp kiểm thử khác, sinh viên có thể không trả lời được.

Điều này đi ngược lại nguyên tắc:

> Nếu bạn không thể giải thích được đoạn mã, đoạn mã đó không thuộc về bạn.

---

## Nhược điểm của phương án C

Phương án C cũng không đáp ứng yêu cầu của Lesson 5.

Việc đổi từ `double` sang `float` chỉ là thay đổi kỹ thuật mang tính cảm tính và không dựa trên quá trình kiểm chứng nào.

Các hạn chế:

* Không tra cứu tài liệu chính thức.
* Không đánh giá độ chính xác của giải pháp.
* Không thực hiện kiểm thử.
* Không chứng minh được lý do lựa chọn kiểu dữ liệu mới.
* Vẫn tồn tại sai số số thực.

Quan trọng hơn, người học không thực hiện bất kỳ hoạt động học tập hay kiểm chứng nào mà chỉ sửa đổi theo cảm tính.

---

## Kết luận

Phương án B là lựa chọn duy nhất phù hợp với tinh thần của Lesson 5 vì người học:

* Không phụ thuộc mù quáng vào AI.
* Chủ động kiểm chứng đầu ra của AI.
* Tra cứu tài liệu chính thức để xác thực kiến thức.
* Tự thiết kế kiểm thử để đánh giá kết quả.
* Có khả năng giải thích và chịu trách nhiệm đối với mã nguồn của mình.

AI là công cụ hỗ trợ học tập, nhưng người học mới là người chịu trách nhiệm cuối cùng về chất lượng và tính đúng đắn của chương trình được nộp.
