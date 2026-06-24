# BÀI 3: Thực hành Refactor & Nâng cấp Giao dịch (Refinement Process - Robustness & Logging)

### 1. Phân tích các lỗi vi phạm Clean Code của mã nguồn ban đầu
Đoạn mã `ReportGenerator` của lập trình viên tập sự mắc phải những lỗi vi phạm tiêu chuẩn nghiêm trọng:
- **Vi phạm SRP (Single Responsibility Principle):** Hàm `gen` ôm đồm quá nhiều việc: từ mở luồng file (I/O), phân tích cú pháp (Parsing), tính toán logic (Business Logic), cho đến ghi dữ liệu ra file đầu ra (Output). Nếu logic tính toán thuế hoặc định dạng file thay đổi, ta phải sửa lại toàn bộ class, rất dễ phát sinh lỗi.
- **Mã nguồn khó đọc (Naming Convention):** Các tên biến `f`, `out`, `l`, `t`, `p`, `amt` là những ví dụ điển hình của việc viết tắt vô nghĩa. Người đọc sau không thể hiểu được `p[2]` là trường gì (Status hay ID?), `t` là `totalAmount` hay `tax`?
- **Thiếu kiểm soát ngoại lệ (Exception Handling):** Code dùng `throws Exception` chung chung, không bắt các lỗi cụ thể (IOException, NumberFormatException) và đóng tài nguyên (close) một cách thủ công dễ gây rò rỉ nếu xảy ra lỗi giữa chừng (không dùng `try-with-resources`).
- **Magic Numbers & Hardcoding:** Các chỉ số index mảng `p[1]`, `p[2]` và ngưỡng `100` là những con số ma thuật (Magic Numbers). Nếu cấu trúc file CSV thay đổi, toàn bộ logic sẽ bị phá vỡ.
- **Logging sơ sài:** Dùng `System.out.println` không phù hợp cho môi trường Production vì không thể kiểm soát cấp độ log, định dạng log, hoặc ghi log ra file tập trung.

---

### 2. Chi tiết nội dung 3 lượt Prompt tương ứng với 3 vòng cải tiến

#### ■ Lượt Prompt 1: Vòng 1 (Robustness - Nâng cao tính bền vững)
```text
[Vai trò] Hãy đóng vai trò là một Senior Backend Engineer.
[Nhiệm vụ] Hãy refactor lớp `ReportGenerator` tập trung vào tính bền vững (Robustness):
1. Chuyển đổi cách mở file từ đọc thủ công sang sử dụng `try-with-resources` để đảm bảo file luôn được đóng an toàn.
2. Thêm kiểm tra dữ liệu đầu vào: Nếu file đầu vào không tồn tại, ném `FileNotFoundException` rõ ràng.
3. Trong vòng lặp while, hãy bắt lỗi `NumberFormatException` khi chuyển đổi `p[1]` thành double. Nếu một dòng bị lỗi định dạng, hãy ghi log cảnh báo và "bỏ qua dòng đó" thay vì để cả chương trình bị sập.
4. Đảm bảo mã không gặp lỗi nếu chuỗi bị null hoặc dòng dữ liệu ít hơn 3 cột.
```

#### ■ Lượt Prompt 2: Vòng 2 (Clean Code & SRP - Tách biệt trách nhiệm)
```text
[Nhiệm vụ] Tiếp tục tối ưu lớp `ReportGenerator` theo nguyên tắc SRP và Clean Code:
1. Tách logic nghiệp vụ thành 3 phương thức riêng biệt: `readOrders`, `calculateReport`, và `writeReport`.
2. Đổi tên tất cả biến (f, out, l, t, p, amt) thành tên rõ nghĩa (camelCase).
3. Định nghĩa các hằng số (Constants) cho chỉ số cột (vd: AMOUNT_INDEX = 1) thay vì dùng số cứng (Magic Numbers).
4. Sử dụng Java Stream API nếu có thể để làm code xử lý danh sách gọn gàng hơn.
```

#### ■ Lượt Prompt 3: Vòng 3 (Logging & Context Tuning - Cấu hình chuyên nghiệp)
```text
[Nhiệm vụ] Hoàn thiện lớp theo chuẩn doanh nghiệp (Production-ready):
1. Tích hợp Lombok `@Slf4j` và thay thế mọi `System.out.println` bằng các log tương ứng (`log.info`, `log.warn`, `log.error`).
2. Trích xuất các tham số cấu hình (ví dụ: số tiền ngưỡng tối thiểu là 100) ra thành biến cấu hình có thể truyền vào từ constructor.
3. Trả về một đối tượng `ReportResult` thay vì xử lý in ra màn hình ở cuối hàm.
```

---

### 3. Mã nguồn Java hoàn chỉnh sau tối ưu (Kết quả Vòng 3)

```java
import lombok.Builder;
import lombok.Getter;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import java.io.*;
import java.nio.file.Files;
import java.nio.file.Paths;
import java.util.*;
import java.util.stream.Collectors;

@Slf4j
@RequiredArgsConstructor
public class ReportGenerator {

    private static final int AMOUNT_INDEX = 1;
    private static final int STATUS_INDEX = 2;
    private static final String STATUS_COMPLETED = "COMPLETED";
    
    private final double minOrderAmount;

    @Getter
    @Builder
    public static class ReportResult {
        private final double totalAmount;
        private final int processedCount;
    }

    public ReportResult generate(String inputFilePath, String outputFilePath) throws IOException {
        log.info("Bắt đầu xử lý báo cáo từ file: {}", inputFilePath);
        
        List<String> lines = Files.readAllLines(Paths.get(inputFilePath));
        List<OrderRecord> orders = readOrders(lines);
        
        double total = calculateTotal(orders);
        writeReport(orders, total, outputFilePath);
        
        log.info("Hoàn tất xử lý báo cáo. Tổng giá trị: {}", total);
        return ReportResult.builder().totalAmount(total).processedCount(orders.size()).build();
    }

    private List<OrderRecord> readOrders(List<String> lines) {
        return lines.stream()
                .map(line -> line.split(","))
                .filter(parts -> parts.length >= 3)
                .filter(parts -> STATUS_COMPLETED.equals(parts[STATUS_INDEX]))
                .map(this::parseToOrder)
                .filter(Objects::nonNull)
                .filter(order -> order.amount() > minOrderAmount)
                .collect(Collectors.toList());
    }

    private OrderRecord parseToOrder(String[] parts) {
        try {
            return new OrderRecord(parts[0], Double.parseDouble(parts[AMOUNT_INDEX]));
        } catch (NumberFormatException e) {
            log.warn("Bỏ qua dòng dữ liệu lỗi định dạng số tiền: {}", Arrays.toString(parts));
            return null;
        }
    }

    private double calculateTotal(List<OrderRecord> orders) {
        return orders.stream().mapToDouble(OrderRecord::amount).sum();
    }

    private void writeReport(List<OrderRecord> orders, double total, String outputPath) throws IOException {
        try (PrintWriter writer = new PrintWriter(new FileWriter(outputPath))) {
            writer.println("Total: " + total);
            orders.forEach(order -> writer.println("Order ID: " + order.id()));
        }
    }
}

record OrderRecord(String id, double amount) {}
```
