# BÀI 1: PHÂN TÍCH & LẠI CHỌN CHIẾN LƯỢC TÀI LIỆU HÓA

## 1. Đáp án Phương án được chọn
* **Phương án được chọn:** **Phương án B** 
  *(Khởi tạo workspace trong Antigravity (version 1.23+), index toàn bộ thư mục Guai-api. Sử dụng prompt: "Act as a System Analyst. Đọc toàn bộ luồng xử lý từ API endpoint /api/v1/checkout, đi qua các service và filter bảo mật. Hãy tổng hợp logic nghiệp vụ thành một bản đặc tả Use Case (SRS format) bao gồm: Pre-conditions, Main flow, và Exceptions.")*

---

## 2. Phân tích lý do chọn Phương án B (Tối ưu nhất)
Phương án B tận dụng tối đa sức mạnh của Antigravity nhờ các yếu tố kỹ thuật sau:
* **Khả năng hiểu ngữ cảnh toàn cục (Global Context Awareness):** 
  Hệ thống Antigravity hoạt động bằng cách lập chỉ mục (Indexing) toàn bộ thư mục dự án (`Guai-api`). Nhờ đó, AI không chỉ đọc từng file đơn lẻ mà còn hiểu được cấu trúc thư mục, mối quan hệ gọi hàm (call graph) giữa Controller, Service, Repository, và đặc biệt là cách các Filter bảo mật (JWT Security Filter) can thiệp vào luồng xử lý của HTTP Request.
* **Tự động hóa việc dò vết luồng dữ liệu (Dataflow & Control flow tracing):** 
  Khi nhận yêu cầu phân tích từ endpoint `/api/v1/checkout`, Antigravity tự động định vị hàm xử lý tương ứng ở lớp Controller, lần theo các lệnh gọi hàm sang Service và Repository, đồng thời phân tích cả các middleware/filter cấu hình bảo mật đứng trước nó. Điều này giúp loại bỏ việc con người phải tự đi tìm file và xâu chuỗi thủ công.
* **Định hình vai trò chuyên gia (Role-based Prompting):** 
  Việc yêu cầu AI đóng vai là **System Analyst (SA)** giúp định hướng mô hình ngôn ngữ lớn (LLM) tập trung vào ngôn ngữ nghiệp vụ, cách tổ chức tài liệu chuẩn SRS (Pre-conditions, Main flow, Exceptions) thay vì chỉ giải thích kỹ thuật khô khan (ví dụ: giải thích câu lệnh SQL hay cú pháp Spring Boot).
* **Đảm bảo tính nhất quán và cập nhật:**
  Khi code có sự thay đổi, do Antigravity hoạt động trực tiếp trên thư mục dự án nên tài liệu sinh ra sẽ luôn phản ánh đúng phiên bản hiện tại của mã nguồn mà không lo lệch pha.

---

## 3. Phân tích lỗ hổng và rủi ro (đặc biệt về thất thoát ngữ cảnh - context loss) của 2 phương án còn lại

### Phương án A (Sử dụng VSCode + Github Copilot Chat cho từng đoạn code):
* **Rủi ro thất thoát ngữ cảnh cực kỳ lớn (Severe Context Loss):**
  * Github Copilot Chat trên VSCode (đặc biệt khi bôi đen từng đoạn) thường chỉ có phạm vi hoạt động trong file hiện tại hoặc các file đang mở (Active Tab). Nó hoàn toàn không thấy được các cấu hình bảo mật nằm ở các gói khác (JWT Security Filter) hay các lớp Mapper, DTO phụ trợ.
  * Khi yêu cầu giải thích từng đoạn code nhỏ, AI sẽ trả về các diễn giải cục bộ, rời rạc. Bản thân AI không biết luồng nghiệp vụ tổng thể bắt đầu từ đâu và kết thúc như thế nào.
* **Tốn nhiều công sức tổng hợp thủ công (High Manual Overhead):**
  * Lập trình viên hoặc SA phải tự đọc hàng chục câu trả lời vụn vặt từ Copilot, sau đó dùng tư duy cá nhân để tự kết nối và viết lại tài liệu. Điều này rất dễ bỏ sót các ràng buộc nghiệp vụ quan trọng nằm ở điểm giao tiếp giữa các tầng (ví dụ: giao dịch database `@Transactional` có rollback khi lỗi ở service hay không).
* **Sản phẩm đầu ra mang tính kỹ thuật thô, không chuẩn SRS:**
  * Giải thích của Copilot thường nghiêng về kỹ thuật (ví dụ: "Hàm này truyền tham số X vào câu query Y"), rất khó để chuyển ngữ trực tiếp sang đặc tả nghiệp vụ dạng Use Case cho các bên liên quan (Business Stakeholders) đọc hiểu.

### Phương án C (Copy thủ công 5 file dán vào ChatGPT/Gemini Web):
* **Giới hạn cửa sổ ngữ cảnh (Context Window Limitation) và nhiễu thông tin (Noise):**
  * Việc copy-paste thủ công 5 file lớn dễ làm quá tải hoặc phân tán sự chú ý của AI. AI có thể gặp hiện tượng "lạc lõng ở giữa" (Lost in the Middle), tức là chú ý nhiều đến phần đầu và phần cuối của đoạn chat mà bỏ qua logic nghiệp vụ cốt lõi ở giữa các file.
* **Mất liên kết cấu trúc và quan hệ phụ thuộc (Dependency Loss):**
  * Khi copy văn bản thô vào giao diện web, AI chỉ nhìn thấy các đoạn text chữ độc lập. Nó mất đi khả năng điều hướng cấu trúc dự án (Project Navigation), không biết chính xác Spring Boot tự động tiêm (Inject) các Bean như thế nào, luồng filter nào chạy trước, filter nào chạy sau, dẫn đến việc phán đoán sai thứ tự thực hiện của luồng Checkout.
* **Rủi ro bảo mật thông tin (Data Leakage):**
  * Việc copy code nguồn dự án dán lên các nền tảng web công cộng (không có cam kết bảo mật doanh nghiệp như các công cụ tích hợp IDE) có thể vi phạm nghiêm trọng chính sách bảo mật thông tin của công ty.
* **Không linh hoạt khi code thay đổi:**
  * Mỗi khi mã nguồn Checkout được tối ưu hoặc sửa đổi, SA lại phải thực hiện lại quy trình copy-paste thủ công này, rất dễ dẫn đến việc dùng nhầm phiên bản code cũ để viết tài liệu mới.
