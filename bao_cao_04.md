# Báo cáo bài tập 4

```
Phần 1 - Phân tích logic: Thực hiện phân tích kỹ lưỡng về ưu và nhược điểm của SOAP và REST trong ngữ cảnh cụ thể của công ty tài chính đã nêu. Dựa trên phân tích này, hãy đưa ra đề xuất rõ ràng về việc sử dụng SOAP hay REST cho từng mảng hệ thống (legacy core banking và microservices mới). Giải thích chi tiết các lý do đằng sau mỗi lựa chọn của bạn, tập trung vào các khía cạnh quan trọng như:

Hiệu suất: Giao thức nào tối ưu hơn cho yêu cầu về tốc độ và tài nguyên của từng hệ thống?
Bảo mật: Khả năng hỗ trợ và triển khai các tiêu chuẩn bảo mật của từng giao thức như thế nào?
Độ phức tạp: Mức độ phức tạp trong việc phát triển, triển khai và bảo trì của từng giao thức?
Khả năng phát triển: Tốc độ và sự linh hoạt trong việc phát triển các tính năng mới?
Khả năng tích hợp: Mức độ dễ dàng khi tích hợp với các hệ thống khác nhau?
```

- Hiệu suất: REST sẽ có hiệu suất tốt hơn SOAP do sự gọn nhẹ của JSON

- Bảo mật: SOAP sẽ có độ bảo mật cao hơn nhờ vào tiêu chuẩn WS-Sercurity, phù hợp cho giao dịch liên ngân hàng

- Độ phức tạp: REST sẽ đơn giản cho việc bảo trì và mở rộng hệ thống hơn SOAP

- Khả năng phát triển: REST có tốc độ và sự linh hoạt cao hơn SOAP trong việc phát triển các tính năng mới

- Khả năng tích hợp
  - REST dễ tích hợp với các ứng dụng hiện đại (Web, Mobile) vì hầu hết các ngôn ngữ và trình duyệt đều hỗ trợ JSON
  - SOAP lại dễ tích hợp với các hệ thống cũ (Legacy) vì nó có file WSDL

-> Đề xuất lựa chọn kiến trúc
- Hệ thống lõi cũ (Legacy Core Banking): Khuyến nghị sử dụng SOAP.

- Hệ thống ứng dụng mới (Microservices - Web/Mobile): Khuyến nghị sử dụng REST.

## Giải thích chi tiết các quyết định phân tích

### a. Hiệu suất (Performance)
* **REST (Chọn cho Microservices):** Xử lý dữ liệu dựa trên định dạng **JSON** rất gọn nhẹ, không tốn tài nguyên xử lý đóng/mở thẻ cấu trúc phức tạp. REST hoạt động theo cơ chế **Stateless** (không lưu trạng thái), giúp các dịch vụ Microservices dễ dàng mở rộng (scale) tuyến tính, phản hồi tức thì cho hàng triệu request từ ứng dụng di động và web của người dùng cuối.
* **SOAP (Chọn cho Legacy):** Bắt buộc phải đóng gói dữ liệu bằng **XML** và bọc trong một "phong bì" **SOAP Envelope** nặng nề, dẫn đến việc tốn băng thông đường truyền và năng lực tính toán của CPU nhiều hơn. Tuy nhiên, hệ thống Core Banking ưu tiên tính chính xác, toàn vẹn của dữ liệu hơn là tốc độ phản hồi real-time, nên sự đánh đổi này là hoàn toàn hợp lý.

### b. Bảo mật (Security)
* **SOAP (Chọn cho Legacy):** Hỗ trợ tiêu chuẩn **WS-Security**. Điểm ưu việt là nó cho phép mã hóa và ký số (digital signature) **ngay bên trong nội dung Message XML (Cấp độ Message)**. Khi một giao dịch tài chính cốt lõi đi qua nhiều hệ thống trung gian, dữ liệu vẫn được bảo vệ đầu-cuối (end-to-end) tuyệt đối. Ngoài ra, SOAP hỗ trợ **ACID Transactions** (thông qua WS-Coordination), bảo đảm giao dịch tiền tệ luôn nhất quán tuyệt đối (hoặc là thành công hoàn toàn, hoặc là hủy bỏ hoàn toàn).
* **REST (Chọn cho Microservices):** Bảo mật phụ thuộc chủ yếu vào giao thức truyền tải (HTTPS - Cấp độ Transport) và cơ chế Token-based (như OAuth2, JWT). Cách tiếp cận này nhẹ nhàng hơn, đủ an toàn cho các ứng dụng người dùng cuối và không làm giảm hiệu năng của hệ thống Microservices.

### c. Độ phức tạp và Khả năng bảo trì (Complexity & Maintainability)
* **REST (Chọn cho Microservices):** Cực kỳ đơn giản và trực quan. REST tận dụng các phương thức chuẩn có sẵn của giao thức HTTP (GET, POST, PUT, DELETE). Mã nguồn ngắn gọn, tường minh, giúp các đội phát triển Microservices có thể tự bảo trì, chỉnh sửa các dịch vụ độc lập mà không lo phá vỡ hệ thống chung.
* **SOAP (Chọn cho Legacy):** Độ phức tạp rất cao. SOAP đòi hỏi cấu hình nghiêm ngặt thông qua file **WSDL** (Web Services Description Language). Bất kỳ một thay đổi nhỏ nào về cấu trúc dữ liệu cũng yêu cầu cả bên gửi và bên nhận phải cập nhật lại cấu hình. Tuy nhiên, chính sự "khó tính" này đóng vai trò như một bản hợp đồng kỹ thuật nghiêm ngặt, giúp Core Banking hạn chế tối đa sai sót cấu trúc dữ liệu giữa các phòng ban.

### d. Khả năng phát triển nhanh (Agility & Development Speed)
* **REST (Chọn cho Microservices):** Các lập trình viên Frontend và Mobile có thể dễ dàng hiểu và tích hợp REST API một cách nhanh chóng. Tốc độ phát triển tính năng mới (ví dụ: tích hợp ví điện tử, tạo thêm tính năng khuyến mãi) đạt hiệu suất cao, giúp công ty nhanh chóng chiếm lĩnh thị trường chuyển đổi số.
* **SOAP (Chọn cho Legacy):** Tốc độ phát triển và triển khai chậm do quy trình đóng gói dữ liệu phức tạp. Điều này lại vô tình phù hợp với hệ thống Core Banking – nơi các tính năng cốt lõi rất ít khi thay đổi và mỗi lần thay đổi đều phải trải qua quy trình kiểm thử (QC) cực kỳ nghiêm ngặt.

### e. Khả năng tích hợp (Interoperability)
* **REST (Chọn cho Microservices):** Tương thích hoàn hảo với mọi nền tảng công nghệ hiện đại, môi trường Cloud và các thiết bị di động (Android, iOS).
* **SOAP (Chọn cho Legacy):** SOAP hoàn toàn độc lập với giao thức truyền tải (có thể chạy trên HTTP, SMTP, JMS, FTP...). Các hệ thống doanh nghiệp lâu đời (như IBM, Oracle, SAP) đều có sẵn các bộ Adapter hỗ trợ SOAP cực mạnh, giúp việc kết nối nội bộ giữa các phân hệ cũ trở nên đồng bộ và an toàn.

---

## Thuật ngữ cốt lõi (Glossary)

* **SOAP (Simple Object Access Protocol):** Giao thức dựa trên kiến trúc hướng dịch vụ, sử dụng định dạng XML để truyền tải thông điệp, độc lập với nền tảng và có tính tuân thủ quy trình cao.
* **REST (Representational State Transfer):** Kiểu kiến trúc phần mềm tận dụng các tính năng sẵn có của giao thức HTTP, sử dụng các định dạng dữ liệu gọn nhẹ (chủ yếu là JSON) để đại diện cho tài nguyên (Resources).
* **WSDL (Web Services Description Language):** File cấu hình bằng XML định nghĩa "hợp đồng" của SOAP Web Service, mô tả rõ ràng các hàm, tham số truyền vào và kiểu dữ liệu trả về.
* **JSON (JavaScript Object Notation):** Định dạng lưu trữ và truyền tải dữ liệu dạng văn bản (text) theo cặp `Key - Value`, siêu gọn nhẹ và là tiêu chuẩn của các API hiện đại.
* **Idempotent (Tính đồng nhất):** Tính chất của một API mà khi phía client gọi liên tiếp nhiều lần với cùng một tập dữ liệu, kết quả hệ thống nhận được và trạng thái của Server vẫn giữ nguyên không thay đổi (Ví dụ: phương thức GET, PUT, DELETE).
* **WS-Security (Web Services Security):** Tiêu chuẩn bảo mật nâng cao dành riêng cho SOAP, cung cấp các cơ chế bảo mật cấp độ message bao gồm xác thực, toàn vẹn dữ liệu và mã hóa nội dung truyền tải.