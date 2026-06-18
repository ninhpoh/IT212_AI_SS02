# BÀI 1: Phân tích & Lựa chọn Công cụ Tối ưu

## Đáp án lựa chọn: C

## Phân tích vì sao phương án C là tối ưu nhất

Phương án C là lựa chọn tối ưu nhất vì sử dụng đúng công cụ cho từng loại công việc dựa trên phạm vi ngữ cảnh (Context Window) và hạn chế tối đa việc chuyển đổi ngữ cảnh (Context Switching), từ đó nâng cao năng suất và độ chính xác trong quá trình phát triển phần mềm.

### 1. Sử dụng Web Chat để viết tài liệu API Guide

Viết tài liệu API là công việc thiên về ngôn ngữ tự nhiên, yêu cầu khả năng diễn đạt rõ ràng, tổ chức nội dung logic và mô tả nghiệp vụ cho các thành viên khác trong nhóm. Các công cụ Web Chat như ChatGPT hoặc Claude có thế mạnh về:

* Soạn thảo văn bản và tài liệu.
* Tổ chức nội dung Markdown.
* Giải thích nghiệp vụ và quy trình.
* Hỗ trợ chỉnh sửa văn phong.

Do đó, Web Chat là lựa chọn phù hợp nhất cho tác vụ này.

### 2. Sử dụng Agentic/Repository-wide Assistant để Refactor lớp Book

Việc cập nhật cấu trúc và logic của đối tượng `Book` trên nhiều tệp tin liên quan như:

* `Book.java`
* `BookService.java`
* `BookController.java`
* `BookRepository.java`

đòi hỏi công cụ phải hiểu được mối quan hệ giữa các thành phần trong toàn bộ dự án.

Agentic Assistant có khả năng:

* Phân tích toàn bộ repository.
* Hiểu dependency giữa các file.
* Tìm kiếm và cập nhật tất cả vị trí liên quan.
* Đảm bảo tính đồng bộ của thay đổi trên toàn hệ thống.

Điều này giúp tận dụng ngữ cảnh ở cấp độ dự án thay vì chỉ ở một file đơn lẻ.

### 3. Sử dụng Inline Assistant để sửa lỗi cú pháp nhỏ

Các lỗi như:

* Thiếu dấu `;`
* Sai kiểu dữ liệu
* Lỗi cú pháp tại một dòng cụ thể

thường chỉ liên quan đến phạm vi rất nhỏ của mã nguồn.

Inline Assistant hoạt động trực tiếp trong IDE nên:

* Hiểu ngữ cảnh xung quanh dòng mã hiện tại.
* Đưa ra gợi ý tức thời.
* Không cần rời khỏi IDE.
* Giảm thời gian xử lý các lỗi đơn giản.

### Lợi ích về quản lý ngữ cảnh và năng suất

Phương án C giúp:

* Giảm Context Switching giữa nhiều công cụ.
* Hạn chế thao tác sao chép mã nguồn thủ công.
* Sử dụng đúng công cụ cho đúng nhiệm vụ.
* Tăng tốc độ làm việc.
* Giảm nguy cơ sai sót khi chỉnh sửa nhiều file liên quan.

---

## Nhược điểm của phương án A

Phương án A sử dụng Web Chat cho tất cả tác vụ.

### Hạn chế

* Phải liên tục copy-paste giữa IDE và trình duyệt.
* Tốn thời gian chuyển đổi ngữ cảnh.
* AI không có khả năng quan sát toàn bộ repository một cách tự động.
* Dễ bỏ sót các file phụ thuộc khi refactor.
* Nguy cơ sử dụng phiên bản mã nguồn không đồng nhất.

Đặc biệt với tác vụ cập nhật đối tượng `Book` trên nhiều file, việc quản lý thủ công sẽ rất kém hiệu quả.

---

## Nhược điểm của phương án B

Phương án B sử dụng Inline Assistant cho tất cả tác vụ.

### Hạn chế

* Không phù hợp để viết tài liệu dài hoặc tài liệu Markdown hoàn chỉnh.
* Khả năng lập luận và tổ chức nội dung kém hơn Web Chat.
* Chỉ nhìn thấy một phần nhỏ của mã nguồn.
* Không đủ ngữ cảnh để thực hiện refactor trên toàn bộ dự án.
* Dễ bỏ sót các dependency giữa nhiều file.

Inline Assistant phù hợp với các chỉnh sửa nhỏ nhưng không phải lựa chọn tối ưu cho các nhiệm vụ quy mô lớn.

---

## Kết luận

Phương án C là lựa chọn tối ưu nhất vì tận dụng đúng thế mạnh của từng loại công cụ:

| Tác vụ              | Công cụ phù hợp                   |
| ------------------- | --------------------------------- |
| Viết tài liệu API   | Web Chat                          |
| Refactor nhiều file | Agentic/Repository-wide Assistant |
| Sửa lỗi cú pháp nhỏ | Inline Assistant                  |

Cách tiếp cận này giúp quản lý ngữ cảnh hiệu quả, giảm chi phí chuyển đổi ngữ cảnh và nâng cao năng suất lập trình trong các dự án thực tế.
