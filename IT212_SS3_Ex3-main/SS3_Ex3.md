# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Code Tracing & AI Verification)

### 1. Phân tích lý do thất bại của prompt thô

Prompt *"Code này có chạy được không?"* thất bại trong việc tìm lỗi logic biên vì những lý do sau:
* **Câu hỏi đóng (Yes/No Question):** Bản chất câu hỏi này tập trung vào tính hợp lệ của cú pháp (Syntax). AI sẽ ưu tiên phân tích xem đoạn code có biên dịch (compile) thành công hay không. Vì cú pháp vòng lặp và kiểu trả về hoàn toàn đúng, AI sẽ trả lời "Có".
* **Thiếu định hướng kiểm thử (Missing QA Mindset):** Khi không được giao vai trò cụ thể, AI thường giả định "đường dẫn hạnh phúc" (Happy Path - người dùng luôn nhập danh sách có phần tử). AI mắc hội chứng "chiều lòng" (Sycophancy), lười tư duy sâu về các trường hợp ngoại lệ (Edge Cases) trừ khi bị ép buộc phải đóng vai trò người "bắt lỗi".
* **Thiếu ngữ cảnh và ràng buộc:** Prompt không yêu cầu đánh giá tính an toàn, không nhắc đến dữ liệu thực tế (vốn chứa nhiều rủi ro `null` hoặc dữ liệu rỗng), dẫn đến việc bỏ sót `NullPointerException` và `ArithmeticException` (chia cho 0).

---

### 2. Nội dung Prompt tối ưu mới do bạn thiết kế

Để ép AI tìm ra lỗi và sửa chữa, ta áp dụng cấu trúc 5 thành phần:

**Prompt:**
> "Hãy đóng vai trò là một Chuyên gia Kiểm thử (Senior QA/Tester) và Java Developer thực thụ. 
> Nhiệm vụ của bạn là kiểm toán (audit) đoạn mã nguồn hàm `calculateAverage` dưới đây để tìm ra các lỗi logic tiềm ẩn có thể làm sập chương trình. 
> 
> ```java
> public class AverageCalculator {
>     public static double calculateAverage(List<Integer> numbers) {
>         int sum = 0;
>         for (int num : numbers) {
>             sum += num;
>         }
>         return (double) sum / numbers.size();
>     }
> }
> ```
> 
> Yêu cầu thực hiện:
> 1. Phân tích rõ các trường hợp biên (Edge Cases) khiến hàm này thất bại (Ví dụ: `NullPointerException`, chia cho 0).
> 2. Cung cấp mã nguồn Java đã sửa lỗi hoàn chỉnh (Xử lý các ngoại lệ một cách an toàn).
> 3. Cung cấp một lớp JUnit 5 Test (`AverageCalculatorTest`) chứa các test case bao phủ cả 'Happy Path' và các 'Edge Cases' đã nêu ở trên.
> Hãy trình bày kết quả bằng giải thích ngắn gọn và các khối code (code block)."

---

### 3. Phản hồi của AI (Phân tích, Code đã sửa và JUnit Test)

Dưới đây là kết quả AI sinh ra sau khi chạy prompt tối ưu:

**[BẮT ĐẦU PHẢN HỒI CỦA AI]**

Chào bạn, dưới góc độ của một QA/Tester, đoạn mã nguồn trên rất nguy hiểm nếu đưa vào môi trường thực tế (Production). Nó gặp hai lỗi "chí mạng" tại các trường hợp biên:
1. **Lỗi `NullPointerException`:** Nếu tham số `numbers` truyền vào là `null`, vòng lặp `for (int num : numbers)` sẽ lập tức ném ra ngoại lệ NullPointerException, làm sập chương trình.
2. **Lỗi Chia cho 0 (`ArithmeticException` hoặc trả về `NaN`):** Nếu `numbers` là một danh sách rỗng (khởi tạo nhưng không có phần tử, `numbers.size() == 0`), phép chia cho `numbers.size()` ở cuối hàm sẽ chia cho 0. Kết quả kiểu `double` chia cho 0 sẽ trả về `NaN` (Not a Number), làm sai lệch toàn bộ luồng tính toán tài chính/toán học phía sau.

Dưới đây là mã nguồn đã được sửa lỗi và các Unit Test đi kèm:

#### Mã nguồn Java đã sửa đổi an toàn

```java
import java.util.List;

public class AverageCalculator {
    public static double calculateAverage(List<Integer> numbers) {
        // Xử lý ngay trường hợp biên: null hoặc rỗng
        if (numbers == null || numbers.isEmpty()) {
            throw new IllegalArgumentException("Danh sách đầu vào không được null hoặc rỗng");
            // Hoặc có thể return 0.0 tùy thuộc vào logic nghiệp vụ của hệ thống
        }

        int sum = 0;
        for (Integer num : numbers) {
            // Tránh lỗi NullPointerException nếu bản thân phần tử trong List bị null
            if (num != null) {
                sum += num;
            }
        }
        
        return (double) sum / numbers.size();
    }
}