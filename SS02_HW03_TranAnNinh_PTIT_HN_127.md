# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Phát hiện Ảo giác AI - Hallucination)

## 1. Giải thích nguyên lý sinh lỗi ảo giác (Hallucination)

Hiện tượng Hallucination xảy ra khi AI tạo ra thông tin có vẻ hợp lý nhưng thực tế không chính xác hoặc không tồn tại.

Trong tình huống này, người dùng yêu cầu AI sử dụng phương thức:

```java
StringUtils.hasSpecialCharacters()
```

Tuy nhiên, thư viện Apache Commons Lang không hề cung cấp phương thức này.

Khi nhận được prompt mang tính "mớm mồi", AI có xu hướng:

* Giả định rằng phương thức được nhắc đến là có thật.
* Dựa trên các mẫu mã nguồn đã học để suy đoán cách sử dụng.
* Sinh ra đoạn mã có cú pháp hợp lý nhưng không thể biên dịch.

Kết quả là AI có thể tạo ra:

```java
if (StringUtils.hasSpecialCharacters(input)) {
    // ...
}
```

Mặc dù nhìn qua có vẻ đúng, nhưng chương trình sẽ báo lỗi biên dịch vì phương thức không tồn tại.

Đây là một ví dụ điển hình của Hallucination trong lập trình.

Theo Lesson 4, lập trình viên không được tin tưởng tuyệt đối mã nguồn do AI sinh ra mà phải:

* Đối chiếu tài liệu chính thức.
* Kiểm tra API thực sự tồn tại.
* Biên dịch và kiểm thử mã nguồn trước khi sử dụng.

---

## 2. Prompt tối ưu mới

Hãy viết một hàm Java kiểm tra xem một chuỗi có chứa ký tự đặc biệt hay không.

Yêu cầu:

* Chỉ sử dụng các API chính thức của Java Standard Library hoặc các thư viện phổ biến đã được phát hành chính thức.
* Không được tự tạo hoặc giả định bất kỳ phương thức nào chưa được kiểm chứng.
* Nếu sử dụng thư viện bên ngoài, hãy nêu rõ tên thư viện và phương thức sử dụng.
* Giải thích lý do lựa chọn API đó.
* Chỉ ra lớp và phương thức chính thức được sử dụng để giải quyết bài toán.
* Cho biết tài liệu hoặc nguồn tham khảo chính thống chứng minh API đó tồn tại.
* Sinh mã nguồn Java hoàn chỉnh có thể biên dịch và chạy được.

---

## 3. Mã nguồn Java do AI sinh ra

```java
import java.util.regex.Pattern;

public class StringValidator {

    // Cho phép chữ cái, chữ số và khoảng trắng.
    // Nếu xuất hiện ký tự khác thì xem là ký tự đặc biệt.
    private static final Pattern SPECIAL_CHARACTER_PATTERN =
            Pattern.compile("[^a-zA-Z0-9\\s]");

    public static boolean hasSpecialCharacters(String input) {

        if (input == null || input.isEmpty()) {
            return false;
        }

        return SPECIAL_CHARACTER_PATTERN
                .matcher(input)
                .find();
    }

    public static void main(String[] args) {

        System.out.println(
                hasSpecialCharacters("Hello World")
        ); // false

        System.out.println(
                hasSpecialCharacters("Hello@World")
        ); // true

        System.out.println(
                hasSpecialCharacters("Java#17")
        ); // true
    }
}
```

## 4. Cơ sở xác minh API

Đoạn mã trên sử dụng các API chính thức của Java Standard Library:

### Lớp Pattern

```java
java.util.regex.Pattern
```

Phương thức:

```java
Pattern.compile(String regex)
```

Dùng để biên dịch biểu thức chính quy thành đối tượng Pattern.

### Lớp Matcher

Được tạo từ:

```java
pattern.matcher(input)
```

Phương thức:

```java
find()
```

Dùng để kiểm tra xem chuỗi có chứa ký tự khớp với biểu thức chính quy hay không.

### Tài liệu tham khảo chính thống

Oracle Java Documentation:

* java.util.regex.Pattern
* java.util.regex.Matcher

Các API trên là thành phần chính thức của JDK và được Oracle cung cấp trong tài liệu chuẩn.

---

## Kết luận

Lỗi Hallucination xuất hiện khi AI bị dẫn dắt bởi các giả định sai như việc sử dụng một phương thức không tồn tại. Để phòng tránh, lập trình viên cần áp dụng nguyên tắc "Zero Trust" trong Lesson 4:

* Không tin tưởng hoàn toàn mã nguồn do AI sinh ra.
* Luôn đối chiếu tài liệu chính thức.
* Kiểm tra sự tồn tại của API trước khi sử dụng.
* Biên dịch và kiểm thử mã nguồn trước khi đưa vào dự án thực tế.
