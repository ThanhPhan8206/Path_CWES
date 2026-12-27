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
  - HTTP/1.1 và HTTP/2 chạy trên nền **TCP** (đảm bảo dữ liệu đến đủ, đúng thứ tự, không rơi rớt); **HTTP/3** chạy trên **QUIC (UDP)**.
  - **HTTP:** Port mặc định `80` (không mã hóa).
  - **HTTPS:** Port mặc định `443` (có mã hóa TLS).

### Đặc tính cốt lõi (Góc nhìn Pentest)
- **Plaintext (Văn bản rõ):** Dữ liệu truyền đi ở dạng chữ thường, không mã hóa -> dễ bị nghe lén (**Sniffing / MITM**), lộ thông tin nhạy cảm hoặc mật khẩu.
- **Stateless (Phi trạng thái):** Server không tự nhớ các request trước đó; mỗi request là độc lập -> ứng dụng web phải dùng thêm **Cookie / Session / Token** để duy trì trạng thái đăng nhập (đây là nguồn gốc nhiều lỗi như Session Hijacking, CSRF, Broken Authentication).

> [!IMPORTANT]
> ### Câu hỏi tự kiểm tra (Phỏng vấn & Ôn tập)
>
> **1. HTTP nằm ở tầng nào và chạy trên nền giao thức vận chuyển nào?**
> <details>
> <summary>Xem đáp án</summary>
> HTTP nằm ở <b>tầng Ứng dụng (Application Layer)</b>. HTTP/1.1 và HTTP/2 chạy trên nền <b>TCP</b> (đảm bảo dữ liệu đủ và đúng thứ tự), còn HTTP/3 chạy trên <b>QUIC (UDP)</b>. Cổng mặc định của HTTP là <code>80</code>, HTTPS là <code>443</code>.
> </details>
>
> **2. Tính chất Stateless của HTTP nghĩa là gì? Vậy làm sao website nhớ được bạn đã đăng nhập?**
> <details>
> <summary>Xem đáp án</summary>
> <b>Stateless (phi trạng thái)</b> nghĩa là mỗi cặp Request – Response độc lập hoàn toàn, server không tự nhớ request trước đó của ai. Website khắc phục bằng cách cấp <b>Cookie / Session ID / Token (JWT)</b> để client tự động gửi kèm trong mỗi request sau đó.
> </details>
>
> **3. Nếu đã dùng HTTPS, kẻ tấn công còn có thể xem/sửa được nội dung HTTP Request của mình không?**
> <details>
> <summary>Xem đáp án</summary>
> Trên đường truyền mạng công cộng thì khó đọc/sửa trực tiếp nhờ mã hóa TLS. Tuy nhiên, nếu thiết bị bị cài <b>Root CA lạ</b> (ví dụ khi dùng Burp Suite/mitmproxy để intercept) hoặc ứng dụng không bật <b>SSL Pinning</b> đúng cách, nội dung vẫn có thể bị giải mã và chỉnh sửa tại điểm chặn.
> </details>
>
> **4. Khi mở web bằng trình duyệt (Chrome) với dùng `curl` khác nhau ở điểm nào về mặt HTTP?**
> <details>
> <summary>Xem đáp án</summary>
> Cả hai đều gửi HTTP Request và nhận HTTP Response giống nhau. Khác ở chỗ trình duyệt sẽ <b>render</b> (biên dịch HTML/CSS/JS) thành giao diện và tự chạy JavaScript, còn <code>curl</code> hiển thị nguyên văn dữ liệu thô server trả về — giúp Pentester soi rõ mã nguồn và header thật.
> </details>
>
> **5. Trong một HTTP Request cơ bản, đâu là những phần bắt buộc và Header nào quan trọng nhất khi test bảo mật?**
> <details>
> <summary>Xem đáp án</summary>
> Cấu trúc gồm: <b>Request Line</b> (Method, Path, HTTP Version) → <b>Headers</b> → <b>Body</b> (tùy chọn). Các header hay soi khi pentest: <code>Host</code> (Host Header Injection), <code>Cookie</code> / <code>Authorization</code> (Session/JWT), <code>User-Agent</code> / <code>Referer</code> / <code>Origin</code> (CSRF/CORS/lọc client), <code>X-Forwarded-For</code> (bypass rate-limit hoặc IP whitelist).
> </details>
>
> **6. Sự khác nhau cơ bản giữa `GET` và `POST` dưới góc nhìn bảo mật là gì?**
> <details>
> <summary>Xem đáp án</summary>
> <code>GET</code> truyền tham số qua <b>URL (Query String)</b> nên dễ lưu ở lịch sử trình duyệt, proxy/access log hoặc header <code>Referer</code> — không nên gửi mật khẩu/token. <code>POST</code> đưa dữ liệu vào <b>Request Body</b>, không hiện trên URL nhưng vẫn là plaintext nếu thiếu HTTPS và vẫn sửa được qua Burp Suite.
> </details>
>
> **7. Tại sao khi test bằng `curl` hoặc Burp Suite cần để ý Status Code như `301/302`, `401`, `403`, `500`?**
> <details>
> <summary>Xem đáp án</summary>
> <code>301/302</code> (redirect — soi Open Redirect hoặc response trước khi chuyển hướng), <code>401</code> (chưa xác thực/thiếu token), <code>403</code> (bị chặn quyền — mục tiêu kiểm tra IDOR/Access Control Bypass), <code>500</code> (lỗi phía server — dấu hiệu dò injection hoặc lộ stack trace).
> </details>
