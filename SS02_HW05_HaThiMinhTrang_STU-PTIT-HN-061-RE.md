## 1. Mô tả bối cảnh và ý đồ thiết kế quy trình 2 bước

Trong quy trình phát triển phần mềm hiện đại, việc phụ thuộc vào một phiên làm việc duy nhất của AI thường dẫn đến rủi ro "bỏ sót lỗi logic nghiệp vụ" (business logic gaps).

Ý đồ của quy trình 2 bước này là tạo ra một cơ chế **Phản biện độc lập (Self-Correction/Auditing)**:

- **Bước 1 (Generator):** Đóng vai trò là lập trình viên, tập trung vào việc hiện thực hóa các yêu cầu chức năng (Functional Requirements) dựa trên một bộ quy tắc cho sẵn.
- **Bước 2 (Auditor/Verifier):** Thay đổi "vai trò" (Persona) của AI thành một Chuyên gia Kiểm thử/Kiểm toán bảo mật khắt khe. Bước này ép AI phải thoát khỏi tư duy của người viết code để tìm cách "phá vỡ" đoạn code đó thông qua các lỗ hổng kỹ thuật (múi giờ, định dạng, lỗi runtime).

Quy trình này triệt tiêu tối đa các lỗi ngầm (silent bugs) trước khi code được đẩy lên môi trường Production.

---

## 2. Bước 1: Prompt sinh mã nguồn (Code Generation Prompt)

**Prompt sinh mã nguồn:**
"Bạn là một Senior Java Developer. Hãy viết một class có tên `TicketValidator` trong Java để kiểm tra tính hợp lệ của mã số vé (Ticket Code) cho hệ thống 'GreenBus'.

**Quy tắc nghiệp vụ của Mã vé hợp lệ:**

1.  Phải bắt đầu bằng tiền tố `BUS-`.
2.  Tiếp theo là mã viết tắt tỉnh/thành phố gồm đúng 2 ký tự chữ in hoa (Ví dụ: HN, SG, DN).
3.  Tiếp theo là dấu gạch ngang `-`.
4.  Tiếp theo là 6 chữ số biểu diễn ngày đi xe theo định dạng `YYMMDD` (Năm - Tháng - Ngày).
5.  **Ràng buộc logic:** Ngày đi xe này không được là ngày trong quá khứ (phải lớn hơn hoặc bằng ngày hiện tại của hệ thống).

**Yêu cầu kỹ thuật:**

- Chặn tất cả các lỗi biên: mã vé bị null, trống, sai độ dài, hoặc sai định dạng.
- Xử lý ngoại lệ chặt chẽ để tránh lỗi ứng dụng bị sập khi phân tích cú pháp ngày tháng (ví dụ: tháng 13, ngày 32).
- Hãy viết phương thức `public static boolean isValidTicket(String ticketCode)` trả về `true` nếu hợp lệ, ngược lại trả về `false`."

---

## 3. Bước 2: Prompt kiểm chứng độc lập (AI Auditing Prompt)

**Prompt kiểm chứng độc lập:**
"Bạn bây giờ là một Kỹ sư kiểm thử phần mềm (QA/QC) và Chuyên gia Kiểm toán Bảo mật mã nguồn độc lập. Hãy rà soát lại đoạn mã nguồn `TicketValidator` được sinh ra ở Bước 1 một cách khắt khe nhất để tìm ra các lỗi logic tiềm ẩn, lỗi biên hoặc lỗ hổng vận hành.

**Hãy tập trung phản biện các khía cạnh sau:**

1.  **Lỗi NullPointerException / IndexOutOfBoundsException:** Việc cắt chuỗi (`substring`) hoặc tách chuỗi (`split`) có an toàn không nếu chuỗi đầu vào bị thiếu dấu gạch ngang hoặc quá ngắn?
2.  **Vấn đề Múi giờ (Timezone) và Ngày hệ thống:** Việc lấy ngày hiện tại để so sánh có bị ảnh hưởng bởi múi giờ của Server (ví dụ: Server đặt tại Mỹ/UTC nhưng khách hàng đặt vé ở Việt Nam UTC+7) dẫn đến việc khóa vé hợp lệ hoặc chấp nhận vé quá khứ không?
3.  **Vấn đề chuyển giao thế kỷ (Year 2000 / Year 2100):** Định dạng `YY` đang được phân tích như thế nào? Định dạng này có bị hiểu nhầm sang năm 1926 thay vì 2026 không?
4.  **Hiệu năng:** Việc phân tích và biên dịch Regex (nếu có) thực hiện mỗi lần gọi hàm hay đã được tối ưu?

**Đầu ra yêu cầu:**
Chỉ rõ các điểm chưa tốt, giải thích tại sao đó là lỗi tiềm ẩn, và viết lại mã nguồn Java phiên bản tối ưu cuối cùng sử dụng thư viện `java.time` hiện đại để khắc phục triệt để."

---

## 4. Minh chứng thực tế

AI phản hồi prompt Bước 1 và sinh ra đoạn code cơ bản:

```java
import java.text.ParseException;
import java.text.SimpleDateFormat;
import java.util.Date;

public class TicketValidator {

    public static boolean isValidTicket(String ticketCode) {
        if (ticketCode == null || ticketCode.isEmpty()) {
            return false;
        }

        // Kiểm tra tiền tố và cấu trúc cơ bản bằng Regex
        // BUS-[A-Z]{2}-\d{6}
        if (!ticketCode.matches("^BUS-[A-Z]{2}-\\d{6}$")) {
            return false;
        }

        // Tách chuỗi lấy phần ngày tháng (ví dụ: BUS-HN-260615 - lấy "260615")
        String dateStr = ticketCode.substring(7);

        // Phân tích ngày tháng
        SimpleDateFormat sdf = new SimpleDateFormat("yyMMdd");
        sdf.setLenient(false); // Chặn ngày 32 tháng 13

        try {
            Date ticketDate = sdf.parse(dateStr);
            Date today = new Date();

            // Xóa phần giờ, phút, giây của ngày hiện tại để so sánh chính xác ngày
            SimpleDateFormat compareFormat = new SimpleDateFormat("yyyyMMdd");
            String todayStr = compareFormat.format(today);
            Date todayDateOnly = compareFormat.parse(todayStr);

            // Kiểm tra ngày trong quá khứ
            return !ticketDate.before(todayDateOnly);

        } catch (ParseException e) {
            return false; // Định dạng ngày không hợp lệ
        }
    }
}

```
