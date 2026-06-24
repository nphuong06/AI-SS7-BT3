## **Phân tích lỗi Clean Code trong mã nguồn ban đầu**

* **Tên biến khó hiểu**: `f`, `out`, `r`, `l`, `t`, `list` → không rõ nghĩa, vi phạm quy ước đặt tên.  
* **Hardcode đường dẫn**: truyền trực tiếp file path, không có cấu hình.  
* **Vi phạm SRP (Single Responsibility Principle)**: một phương thức `gen` vừa đọc file, vừa xử lý logic, vừa ghi file.  
* **Thiếu logging**: chỉ dùng `System.out.println`, không có cơ chế log chuẩn.  
* **Xử lý lỗi kém**: không bắt ngoại lệ `IOException`, `NumberFormatException`, dễ gây crash toàn bộ chương trình.  
* **Cấu trúc lồng nhau sâu**: if-else và vòng lặp lồng nhau, khó đọc, khó bảo trì.

## **Chuỗi Prompt Cải tiến (Refinement Chain)**

### **Vòng 1 – Robustness**

Prompt:

"Hãy refactor lớp ReportGenerator để bổ sung kiểm tra null, rỗng, và xử lý ngoại lệ an toàn. Khi gặp `IOException` hoặc `NumberFormatException`, bỏ qua dòng lỗi nhưng không làm sập chương trình. Đảm bảo tài nguyên được đóng bằng try-with-resources."

### **Vòng 2 – Clean Code & SRP**

Prompt:

"Hãy tái cấu trúc lớp ReportGenerator theo nguyên tắc SRP. Tách riêng các nhiệm vụ: (1) đọc file, (2) xử lý tính toán tổng số tiền và danh sách đơn hàng, (3) ghi file báo cáo. Đặt tên biến rõ nghĩa theo CamelCase. Trả về kết quả qua đối tượng trung gian thay vì biến toàn cục."

### **Vòng 3 – Logging & Context Tuning**

Prompt:

"Hãy tích hợp Lombok với annotation `@Slf4j` để thay thế `System.out.println`. Trích xuất các tham số hardcode (file input/output path) ra ngoài cấu hình hoặc truyền động qua tham số. Đảm bảo code cuối cùng chuẩn doanh nghiệp, dễ bảo trì."

## **Mã nguồn Java hoàn chỉnh sau tối ưu**

java

import lombok.extern.slf4j.Slf4j;

import java.io.\*;

import java.util.\*;

import java.util.concurrent.ConcurrentHashMap;

@Slf4j

public class ReportGenerator {

    // DTO trung gian để chứa kết quả xử lý

    public static class ReportResult {

        private final double totalAmount;

        private final List\<String\> orderIds;

        public ReportResult(double totalAmount, List\<String\> orderIds) {

            this.totalAmount \= totalAmount;

            this.orderIds \= orderIds;

        }

        public double getTotalAmount() {

            return totalAmount;

        }

        public List\<String\> getOrderIds() {

            return orderIds;

        }

    }

    // Đọc file và trả về danh sách dòng

    private List\<String\> readFile(String inputFilePath) {

        List\<String\> lines \= new ArrayList\<\>();

        try (BufferedReader reader \= new BufferedReader(new FileReader(inputFilePath))) {

            String line;

            while ((line \= reader.readLine()) \!= null) {

                if (\!line.isBlank()) {

                    lines.add(line);

                }

            }

        } catch (IOException e) {

            log.error("Error reading file {}: {}", inputFilePath, e.getMessage());

        }

        return lines;

    }

    // Xử lý dữ liệu: tính tổng và lọc đơn hàng

    private ReportResult processOrders(List\<String\> lines) {

        double totalAmount \= 0;

        List\<String\> validOrderIds \= new ArrayList\<\>();

        for (String line : lines) {

            try {

                String\[\] parts \= line.split(",");

                if (parts.length \< 3\) {

                    log.warn("Invalid line format: {}", line);

                    continue;

                }

                String orderId \= parts\[0\].trim();

                double amount \= Double.parseDouble(parts\[1\].trim());

                String status \= parts\[2\].trim();

                if ("COMPLETED".equalsIgnoreCase(status) && amount \> 100\) {

                    totalAmount \+= amount;

                    validOrderIds.add(orderId);

                }

            } catch (NumberFormatException e) {

                log.warn("Skipping line due to invalid number format: {}", line);

            }

        }

        return new ReportResult(totalAmount, validOrderIds);

    }

    // Ghi kết quả ra file báo cáo

    private void writeReport(String outputFilePath, ReportResult result) {

        try (PrintWriter writer \= new PrintWriter(new FileWriter(outputFilePath))) {

            writer.println("Total: " \+ result.getTotalAmount());

            for (String orderId : result.getOrderIds()) {

                writer.println("Order ID: " \+ orderId);

            }

        } catch (IOException e) {

            log.error("Error writing report to {}: {}", outputFilePath, e.getMessage());

        }

    }

    // Phương thức chính để chạy toàn bộ quy trình

    public void generateReport(String inputFilePath, String outputFilePath) {

        log.info("Starting report generation for file: {}", inputFilePath);

        List\<String\> lines \= readFile(inputFilePath);

        ReportResult result \= processOrders(lines);

        writeReport(outputFilePath, result);

        log.info("Report generation completed. Output file: {}", outputFilePath);

    }

    // Demo main

    public static void main(String\[\] args) {

        ReportGenerator generator \= new ReportGenerator();

        generator.generateReport("orders.csv", "report.txt");

    }

}

