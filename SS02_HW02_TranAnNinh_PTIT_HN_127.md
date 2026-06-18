# BÀI 2: Tối ưu Prompt (Bảo mật thông tin nhạy cảm)

## Prompt sau khi tối ưu

Hãy đóng vai một lập trình viên Java Backend có kinh nghiệm.

Tôi cần xây dựng lớp `VNPayPaymentService` để xử lý thanh toán trực tuyến qua VNPay.

Yêu cầu bắt buộc:

* Không được sử dụng hoặc yêu cầu bất kỳ API Key, Secret Key hay thông tin nhạy cảm thực tế nào.
* Tuyệt đối không hardcode khóa bí mật trong mã nguồn.
* Sử dụng `System.getenv("VNPAY_HASH_SECRET")` để đọc khóa bí mật từ biến môi trường.
* Nếu biến môi trường không tồn tại, bằng `null` hoặc rỗng thì phải ném ra ngoại lệ phù hợp để ngăn hệ thống hoạt động với cấu hình không an toàn.
* Chỉ sử dụng các API Java chuẩn, không tự tạo hoặc giả định các thư viện, phương thức không tồn tại.
* Viết mã nguồn Java hoàn chỉnh cho lớp `VNPayPaymentService`.
* Áp dụng các thực hành bảo mật tốt nhất (Security Best Practices).
* Không ghi log hoặc hiển thị giá trị Secret Key ra màn hình.

Sau khi sinh mã nguồn, hãy giải thích ngắn gọn cách đoạn mã giúp giảm rủi ro rò rỉ dữ liệu và tuân thủ nguyên tắc bảo mật.

---

## Mã nguồn Java an toàn

```java
public class VNPayPaymentService {

    private final String hashSecret;

    public VNPayPaymentService() {
        this.hashSecret = loadHashSecret();
    }

    private String loadHashSecret() {
        String secret = System.getenv("VNPAY_HASH_SECRET");

        if (secret == null || secret.trim().isEmpty()) {
            throw new IllegalStateException(
                    "Missing required environment variable: VNPAY_HASH_SECRET"
            );
        }

        return secret;
    }

    public String createPaymentUrl(
            String transactionRef,
            long amount,
            String orderInfo
    ) {

        // Ví dụ minh họa tạo URL thanh toán
        StringBuilder paymentUrl = new StringBuilder();

        paymentUrl.append("https://sandbox.vnpayment.vn/paymentv2/vpcpay.html");
        paymentUrl.append("?vnp_TxnRef=").append(transactionRef);
        paymentUrl.append("&vnp_Amount=").append(amount);
        paymentUrl.append("&vnp_OrderInfo=").append(orderInfo);

        /*
         * Thực tế cần sử dụng hashSecret để tạo chữ ký bảo mật
         * theo tài liệu chính thức của VNPay.
         * Kỹ sư phải kiểm tra lại tài liệu VNPay để xác nhận
         * thuật toán và API sử dụng là chính xác.
         */

        return paymentUrl.toString();
    }
}
```

## Giải thích

Đoạn mã trên tuân thủ các nguyên tắc của Lesson 4:

### 1. Bảo mật dữ liệu (Data Privacy & Security)

* Không gửi Secret Key thật cho AI.
* Không hardcode khóa bí mật trong mã nguồn.
* Sử dụng biến môi trường thông qua `System.getenv()`.

### 2. Phòng tránh rủi ro cấu hình

* Nếu biến môi trường không tồn tại hoặc rỗng, chương trình sẽ ném `IllegalStateException`.
* Ngăn hệ thống chạy với cấu hình không an toàn.

### 3. Trách nhiệm của kỹ sư (Accountability)

* Không tin tưởng tuyệt đối mã nguồn do AI sinh ra.
* Phải đối chiếu tài liệu chính thức của VNPay để xác nhận các API và thuật toán sử dụng.
* Chỉ triển khai sau khi đã tự kiểm tra và kiểm thử đầy đủ.

### Nguyên tắc "3 Không" của Lesson 4

* Không đưa API Key hoặc thông tin nhạy cảm lên AI công cộng.
* Không tin tưởng 100% mã nguồn AI tạo ra.
* Không commit hoặc deploy khi chưa tự đọc hiểu và kiểm thử mã nguồn.
