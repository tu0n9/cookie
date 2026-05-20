#  Cookie Management API & Dashboard PoC

Một hệ thống Proof of Concept (PoC) bao gồm RESTful API và Dashboard, được thiết kế để mô phỏng và trực quan hóa luồng dữ liệu (Data Exfiltration) trong các kịch bản tấn công thông qua trình duyệt (Browser-based attacks).

Dự án này là thành phần Backend đi kèm với các bài lab phân tích tiện ích mở rộng (Browser Extension) hoặc các lỗ hổng XSS (Cross-Site Scripting), giúp nghiên cứu cách dữ liệu phiên (Session Data) bị rò rỉ và cách phòng chống hiệu quả.

> ** Tuyên bố miễn trừ trách nhiệm (Disclaimer):**
> Dự án chỉ phục vụ mục đích giáo dục, nghiên cứu an toàn thông tin và thực hành trong môi trường Lab cục bộ (Localhost). Tuyệt đối không triển khai hệ thống này trên môi trường Internet công cộng hoặc sử dụng để thu thập dữ liệu trái phép.

##  Tính năng nổi bật

* **Data Reception API:** Cung cấp endpoint để tiếp nhận các luồng dữ liệu giả định (Cookies, Tokens) được gửi về từ môi trường máy khách (Client-side).
* **Real-time Dashboard:** Xây dựng giao diện trực quan hóa dữ liệu, giúp người nghiên cứu dễ dàng theo dõi, phân loại và phân tích các thông tin nhạy cảm bị rò rỉ trong quá trình mô phỏng tấn công.
* **Log Management:** Quản lý và lưu trữ dữ liệu mô phỏng để phục vụ cho việc đối chiếu và viết báo cáo đánh giá an toàn thông tin.

##  Giá trị nghiên cứu (Security Context)

Hệ thống này được xây dựng để làm rõ hậu quả của việc quản lý phiên (Session Management) lỏng lẻo. Bằng cách quan sát cách dữ liệu bị gửi về một máy chủ bên thứ ba, các lập trình viên có thể hiểu rõ hơn về mức độ nghiêm trọng của:
1. **Lỗ hổng XSS (Cross-Site Scripting):** Khi kẻ tấn công có thể thực thi mã JavaScript trên trình duyệt nạn nhân.
2. **Malicious Extensions:** Sự nguy hiểm của việc cấp quyền đọc/ghi DOM cho các tiện ích mở rộng không đáng tin cậy.

##  Khuyến nghị phòng thủ (Defensive Measures)

Việc hiểu rõ cơ chế hoạt động của Dashboard này giúp củng cố tầm quan trọng của các biện pháp bảo mật phía máy chủ và máy khách:

* **Bảo vệ Cookie (Cookie Flags):** * Cấu hình cờ `HttpOnly` để ngăn chặn JavaScript (từ XSS hoặc Extension) truy cập vào Session Cookie.
  * Cấu hình cờ `Secure` để đảm bảo Cookie chỉ được truyền tải qua kết nối mã hóa HTTPS.
* **Content Security Policy (CSP):** Triển khai header CSP chặt chẽ để hạn chế các domain bên ngoài mà trình duyệt được phép gửi dữ liệu tới, chặn đứng quá trình Data Exfiltration về các API lạ.
* **Session Invalidations:** Áp dụng cơ chế hết hạn phiên (Session Timeout) và ràng buộc phiên với địa chỉ IP hoặc Fingerprint để hạn chế việc tái sử dụng Cookie bị đánh cắp.

##  Môi trường thực hành

Dự án này được thiết kế để chạy trên môi trường cục bộ (Local Environment).
