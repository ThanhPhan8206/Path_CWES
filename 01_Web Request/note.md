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
