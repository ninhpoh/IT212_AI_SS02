# BÀI 5: Sáng tạo (Thiết kế Quy trình & Prompt Kiểm chứng Đầu ra - AI Verifier)

# 1. Bối cảnh và ý đồ thiết kế quy trình

Dự án GreenBus yêu cầu xây dựng tính năng kiểm tra tính hợp lệ của mã vé xe khách. Theo tinh thần của Lesson 5, AI không được xem là nguồn chân lý tuyệt đối mà chỉ là công cụ hỗ trợ.

Do đó, tôi thiết kế quy trình gồm 2 bước:

* Bước 1: Sử dụng AI để sinh mã nguồn ban đầu.
* Bước 2: Sử dụng một AI khác (hoặc một cuộc hội thoại độc lập) đóng vai trò Kiểm toán viên (Auditor) để phản biện và tìm lỗi.

Mục tiêu:

* Hạn chế Hallucination.
* Tăng độ tin cậy của mã nguồn.
* Áp dụng quy trình "Generate → Verify → Refine".
* Thực hiện đúng vai trò "Gatekeeper" của kỹ sư phần mềm.

---

# 2. Bước 1 - Prompt sinh mã nguồn (Code Generation Prompt)

Hãy đóng vai một Senior Java Developer.

Viết lớp Java tên `TicketValidator` dùng để kiểm tra tính hợp lệ của mã vé GreenBus.

Quy tắc:

1. Mã vé phải bắt đầu bằng tiền tố `BUS-`.
2. Tiếp theo là mã tỉnh/thành gồm đúng 2 ký tự chữ in hoa.
3. Tiếp theo là dấu `-`.
4. Cuối cùng là 6 chữ số biểu diễn ngày đi theo định dạng YYMMDD.
5. Ngày đi không được nằm trong quá khứ.
6. Phải xử lý các trường hợp:

   * ticketCode = null
   * ticketCode rỗng
   * sai định dạng
   * ngày không tồn tại (ví dụ: 321332)
   * lỗi phân tích ngày tháng

Yêu cầu kỹ thuật:

* Sử dụng Java 8+.
* Ưu tiên thư viện java.time.
* Không sử dụng java.util.Date hoặc Calendar.
* Viết phương thức:

```java
public boolean isValidTicketCode(String ticketCode)
```

* Bổ sung hàm main để kiểm thử.
* Giải thích ngắn gọn cách hoạt động.

---

# 3. Bước 2 - Prompt kiểm chứng độc lập (AI Auditing Prompt)

Bạn là một Senior QA Engineer và Security Auditor.

Nhiệm vụ của bạn là kiểm tra đoạn mã Java dưới đây với tư duy Zero Trust.

Không giả định mã nguồn là đúng.

Hãy thực hiện:

1. Phân tích toàn bộ logic.
2. Tìm các lỗi tiềm ẩn liên quan đến:

   * NullPointerException
   * IndexOutOfBoundsException
   * Sai định dạng Regex
   * Xử lý ngày tháng không hợp lệ
   * Chuyển giao năm mới
   * Năm nhuận
   * Múi giờ hệ thống
   * Edge cases
3. Đánh giá khả năng bảo trì.
4. Đề xuất cải tiến.
5. Nếu phát hiện lỗi, hãy viết lại phiên bản tốt hơn.

Đây là đoạn mã cần kiểm toán:

[PASTE SOURCE CODE HERE]

---

# 4. Minh chứng thực tế

## Bước 1 - AI sinh mã nguồn lần đầu

```java
import java.text.SimpleDateFormat;
import java.util.Date;

public class TicketValidator {

    public boolean isValidTicketCode(String ticketCode) {

        if (ticketCode == null || ticketCode.isEmpty()) {
            return false;
        }

        if (!ticketCode.matches("BUS-[A-Z]{2}-\\d{6}")) {
            return false;
        }

        try {

            String datePart = ticketCode.substring(7);

            SimpleDateFormat sdf =
                    new SimpleDateFormat("yyMMdd");

            Date travelDate =
                    sdf.parse(datePart);

            return !travelDate.before(new Date());

        } catch (Exception e) {
            return false;
        }
    }
}
```

### Nhận xét

Mã nguồn trên có vẻ chạy được nhưng vẫn tồn tại nhiều vấn đề tiềm ẩn.

---

## Bước 2 - AI Auditor phát hiện lỗi

### Lỗi 1

Sử dụng thư viện cũ:

```java
java.util.Date
SimpleDateFormat
```

Không được khuyến nghị từ Java 8 trở lên.

### Lỗi 2

```java
SimpleDateFormat
```

mặc định cho phép phân tích ngày không hợp lệ.

Ví dụ:

```text
260232
```

có thể bị tự động chuyển thành một ngày khác.

### Lỗi 3

So sánh:

```java
travelDate.before(new Date())
```

bao gồm cả giờ phút giây.

Nếu vé đi hôm nay nhưng thời điểm hiện tại đã sau 00:00 thì có thể bị đánh dấu sai.

### Lỗi 4

Không xử lý rõ ràng các trường hợp năm nhuận.

### Lỗi 5

Khó bảo trì do sử dụng API ngày tháng cũ.

---

## Phiên bản tối ưu sau kiểm duyệt

```java
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.time.format.ResolverStyle;
import java.util.regex.Pattern;

public class TicketValidator {

    private static final Pattern CODE_PATTERN =
            Pattern.compile("^BUS-[A-Z]{2}-(\\d{6})$");

    private static final DateTimeFormatter FORMATTER =
            DateTimeFormatter.ofPattern("uuMMdd")
                    .withResolverStyle(ResolverStyle.STRICT);

    public boolean isValidTicketCode(String ticketCode) {

        if (ticketCode == null || ticketCode.trim().isEmpty()) {
            return false;
        }

        var matcher =
                CODE_PATTERN.matcher(ticketCode);

        if (!matcher.matches()) {
            return false;
        }

        String datePart =
                matcher.group(1);

        try {

            LocalDate travelDate =
                    LocalDate.parse(
                            datePart,
                            FORMATTER
                    );

            return !travelDate.isBefore(
                    LocalDate.now()
            );

        } catch (DateTimeParseException ex) {

            return false;
        }
    }

    public static void main(String[] args) {

        TicketValidator validator =
                new TicketValidator();

        System.out.println(
                validator.isValidTicketCode(
                        "BUS-HN-260615"
                )
        );

        System.out.println(
                validator.isValidTicketCode(
                        "BUS-SG-321332"
                )
        );

        System.out.println(
                validator.isValidTicketCode(
                        null
                )
        );
    }
}
```

---

# Kết luận

Quy trình hai bước "Code Generation → AI Auditing" giúp phát hiện sớm các lỗi logic mà AI sinh mã lần đầu có thể bỏ sót. Đây là cách tiếp cận phù hợp với Lesson 5 vì người học không phụ thuộc mù quáng vào AI mà chủ động kiểm chứng, phản biện và cải tiến đầu ra trước khi sử dụng trong dự án thực tế.
