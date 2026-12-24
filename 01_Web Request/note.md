# 01 - Web Requests

## 1. HTTP là gì?

- **HTTP (HyperText Transfer Protocol)** là một **giao thức (Protocol)** nằm ở **tầng Ứng dụng (Application Layer)** — tầng cao nhất nơi phần mềm tương tác trực tiếp với mạng.
  - **Giao thức (Protocol):** Bộ quy tắc chung quy định cách 2 máy tính giao tiếp để hiểu được nhau.
  - **Mục đích:** Truyền tải tài nguyên web (HTML, ảnh, JSON, file...) giữa **Client** (máy khách: trình duyệt, `curl`, Burp Suite) và **Server** (máy chủ web).

### Mô hình hoạt động
- **Client – Server (Request – Response):**
  - **Client** chủ động gửi **HTTP Request** (gói tin yêu cầu).
  - **Server** xử lý và trả về **HTTP Response** (gói tin phản hồi) kèm **Status Code** (mã trạng thái, ví dụ `200 OK`, `404 Not Found`).
- **Tầng vận chuyển & Cổng (Port):**
  - Chạy trên nền **TCP** (đảm bảo dữ liệu đến đủ, đúng thứ tự, không rơi rớt).
  - **HTTP:** Port mặc định `80` (không mã hóa).
  - **HTTPS:** Port mặc định `443` (có mã hóa TLS).

### Đặc tính cốt lõi (Góc nhìn Pentest)
- **Plaintext (Văn bản rõ):** Dữ liệu truyền đi ở dạng chữ thường, không mã hóa -> dễ bị nghe lén (**Sniffing / MITM**), lộ thông tin nhạy cảm hoặc mật khẩu.
- **Stateless (Phi trạng thái):** Server không tự nhớ các request trước đó; mỗi request là độc lập -> ứng dụng web phải dùng thêm **Cookie / Session / Token** để duy trì trạng thái đăng nhập (đây là nguồn gốc nhiều lỗi như Session Hijacking, CSRF, Broken Authentication).


> [!IMPORTANT]
> ### Câu hỏi tự kiểm tra (Phỏng vấn & Ôn tập)
>
> **1. HTTP nằm ở tầng nào và chạy trên nền giao thức vận chuyển nào?**
> <details><summary>Xem đáp án</summary>HTTP nằm ở <b>tầng Ứng dụng (Application Layer)</b>. HTTP/1.1 và HTTP/2 chạy trên nền <b>TCP</b> (đảm bảo dữ liệu đủ và đúng thứ tự), còn HTTP/3 chạy trên <b>QUIC (UDP)</b>. Cổng mặc định của HTTP là <code>80</code>, HTTPS là <code>443</code>.</details>
>
> **2. Tính chất Stateless của HTTP nghĩa là gì? Vậy làm sao website nhớ được bạn đã đăng nhập?**
> <details><summary>Xem đáp án</summary><b>Stateless (phi trạng thái)</b> nghĩa là mỗi cặp Request – Response độc lập hoàn toàn, server không tự nhớ request trước đó của ai. Website khắc phục bằng cách cấp <b>Cookie / Session ID / Token (JWT)</b> để client tự động gửi kèm trong mỗi request sau đó.</details>
>
> **3. Tại sao dùng HTTP thuần lại nguy hiểm về mặt bảo mật?**
> <details><summary>Xem đáp án</summary>Vì HTTP truyền dữ liệu dạng <b>Plaintext (văn bản rõ, không mã hóa)</b>. Kẻ tấn công ở giữa mạng có thể nghe lén (<b>Sniffing / MITM</b>) để đọc trọn mật khẩu, cookie hoặc sửa nội dung gói tin trên đường truyền.</details>
>
> **4. Khi mở web bằng trình duyệt (Chrome) với dùng `curl` khác nhau ở điểm nào về mặt HTTP?**
> <details><summary>Xem đáp án</summary>Cả hai đều gửi HTTP Request và nhận HTTP Response giống nhau. Khác ở chỗ trình duyệt sẽ <b>render</b> (biên dịch HTML/CSS/JS) thành giao diện và tự chạy JavaScript, còn <code>curl</code> hiển thị nguyên văn dữ liệu thô server trả về — giúp Pentester soi rõ mã nguồn và header thật.</details>
