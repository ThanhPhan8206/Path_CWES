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
- **Plaintext (Văn bản rõ):** Dữ liệu truyền đi ở dạng chữ thường, không mã hóa $\rightarrow$ dễ bị nghe lén (**Sniffing / MITM**), lộ thông tin nhạy cảm hoặc mật khẩu.
- **Stateless (Phi trạng thái):** Server không tự nhớ các request trước đó; mỗi request là độc lập $\rightarrow$ ứng dụng web phải dùng thêm **Cookie / Session / Token** để duy trì trạng thái đăng nhập (đây là nguồn gốc nhiều lỗi như Session Hijacking, CSRF, Broken Authentication).

> [!IMPORTANT]
> ### Câu hỏi tự kiểm tra (Phần 1)
>
> **1. HTTP là gì và nằm ở tầng nào trong mô hình mạng?**
> <details>
> <summary>Xem đáp án</summary>
> <b>HTTP (HyperText Transfer Protocol)</b> là giao thức nằm ở <b>tầng Ứng dụng (Application Layer)</b>, dùng bộ quy tắc chung để truyền tải tài nguyên web (HTML, ảnh, JSON, file...) giữa <b>Client</b> (trình duyệt, <code>curl</code>) và <b>Server</b>.
> </details>
>
> **2. Mô hình hoạt động của HTTP là gì? Ai là người chủ động gửi trước?**
> <details>
> <summary>Xem đáp án</summary>
> HTTP hoạt động theo mô hình <b>Client – Server (Request – Response)</b>. <b>Client</b> luôn là bên chủ động gửi <b>HTTP Request</b> (yêu cầu), sau đó <b>Server</b> xử lý và trả về <b>HTTP Response</b> (phản hồi) kèm <b>Status Code</b> (ví dụ <code>200 OK</code>, <code>404 Not Found</code>).
> </details>
>
> **3. HTTP chạy trên nền giao thức vận chuyển nào và sử dụng cổng (port) mặc định nào?**
> <details>
> <summary>Xem đáp án</summary>
> HTTP/1.1 và HTTP/2 chạy trên nền <b>TCP</b> (đảm bảo dữ liệu đến đủ, đúng thứ tự), còn <b>HTTP/3</b> chạy trên <b>QUIC (UDP)</b>. Port mặc định của <b>HTTP</b> là <code>80</code> (không mã hóa), của <b>HTTPS</b> là <code>443</code> (có mã hóa TLS).
> </details>
>
> **4. Tính chất Plaintext của HTTP nghĩa là gì? Khác gì so với HTTPS?**
> <details>
> <summary>Xem đáp án</summary>
> <b>Plaintext (văn bản rõ)</b> nghĩa là nội dung dữ liệu truyền đi ở dạng chữ thường, không được mã hóa nên ai nằm trên đường truyền cũng có thể đọc được. <b>HTTPS</b> là HTTP được bọc thêm lớp mã hóa <b>TLS</b> để dữ liệu không thể đọc trực tiếp trên đường truyền.
> </details>
>
> **5. Tính chất Stateless (phi trạng thái) của HTTP nghĩa là gì?**
> <details>
> <summary>Xem đáp án</summary>
> Nghĩa là mỗi cặp <b>Request – Response</b> hoàn toàn độc lập với nhau; server không tự động ghi nhớ các request trước đó của cùng một người dùng. Để duy trì trạng thái (như đăng nhập hay giỏ hàng), web phải dùng thêm cơ chế bổ sung như <b>Cookie / Session / Token</b>.
> </details>

---

## 2. Cấu trúc HTTP Request & Response

Mọi gói tin HTTP đều tuân theo cùng một khung gồm 4 phần theo đúng thứ tự: **Dòng đầu → Headers → Dòng trống → Body**.

### A. HTTP Request (Gói tin Client gửi lên Server)

**Ví dụ đầy đủ (Đăng nhập):**
```http
POST /login HTTP/1.1
Host: www.facebook.com
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/131.0
Content-Type: application/x-www-form-urlencoded
Content-Length: 40
Cookie: datr=xyz999; locale=vi_VN

email=thanh@gmail.com&pass=MatKhauCuaToi
```

**Cấu trúc chi tiết:**
1. **Request Line (Dòng đầu):** `Method` `Path` `HTTP Version` (vd: `POST /login HTTP/1.1`).
   - `Method`: Hành động muốn thực hiện (`GET` lấy dữ liệu, `POST` gửi dữ liệu lên, `PUT` cập nhật, `DELETE` xóa).
   - `Path`: Đường dẫn tài nguyên trên server (vd: `/login`, `/api/users`).
   - `HTTP Version`: Phiên bản giao thức (`HTTP/1.1`, `HTTP/2`).
2. **Headers (Thông tin bổ sung — dạng `Key: Value`):**
   - `Host`: Tên miền của server đích (bắt buộc trong HTTP/1.1, chỉ ghi tên miền, không kèm `https://`).
   - `User-Agent`: Cho biết Client là trình duyệt hoặc công cụ gì.
   - `Content-Type`: Định dạng dữ liệu nằm trong phần Body (vd: `application/x-www-form-urlencoded`, `application/json`).
   - `Content-Length`: Kích thước của phần Body (tính bằng byte).
   - `Cookie` / `Authorization`: Thông tin phiên làm việc để server nhận diện người dùng.
3. **Dòng trống (`\r\n`):** Vạch ngăn cách bắt buộc báo hiệu *hết Headers, bắt đầu tới Body*.
4. **Body (Dữ liệu chính gửi lên):** Nội dung gửi cho server (form data, JSON...). Request `GET` thường **không có Body** vì tham số đã nằm trên URL.

### B. HTTP Response (Gói tin Server trả về cho Client)

**Ví dụ đầy đủ (Server phản hồi):**
```http
HTTP/1.1 200 OK
Date: Sun, 27 Dec 2026 03:41:00 GMT
Content-Type: text/html; charset=utf-8
Content-Length: 58
Set-Cookie: c_user=1000123456; HttpOnly; Secure

<html><body><h1>Chào mừng bạn đến với Facebook!</h1></body></html>
```

**Cấu trúc chi tiết:**
1. **Status Line (Dòng đầu):** `HTTP Version` `Status Code` `Reason Phrase` (vd: `HTTP/1.1 200 OK`).
   - `HTTP Version`: Phiên bản HTTP server dùng phản hồi.
   - `Status Code`: Mã trạng thái 3 chữ số (`200` thành công, `302` chuyển hướng, `404` không tìm thấy, `500` lỗi server).
   - `Reason Phrase`: Chữ giải thích ngắn gọn cho mã trạng thái.
2. **Headers (Thông tin mô tả phản hồi — dạng `Key: Value`):**
   - `Date`: Thời điểm server tạo phản hồi.
   - `Content-Type`: Định dạng dữ liệu trong Body (`text/html`, `application/json`, `image/png`...) để trình duyệt biết cách hiển thị.
   - `Content-Length`: Kích thước phần Body (tính bằng byte).
   - `Set-Cookie`: Server gửi xuống yêu cầu trình duyệt lưu lại Cookie cho các request sau.
   - `Location`: Đường dẫn đích khi server chuyển hướng (`301`/`302`).
3. **Dòng trống (`\r\n`):** Ngăn cách bắt buộc giữa Headers và Body.
4. **Body (Nội dung trả về):** HTML, JSON, ảnh hoặc file tải về.

> [!IMPORTANT]
> ### Câu hỏi tự kiểm tra (Phần 2)
>
> **1. Một HTTP Request và HTTP Response gồm những thành phần cơ bản nào theo đúng thứ tự?**
> <details>
> <summary>Xem đáp án</summary>
> Cả hai đều gồm 4 phần theo thứ tự: <b>Dòng đầu → Headers → Dòng trống (<code>\r\n</code>) → Body</b>. Khác nhau ở dòng đầu: Request là <i>Request Line</i> (Method, Path, HTTP Version), còn Response là <i>Status Line</i> (HTTP Version, Status Code, Reason Phrase).
> </details>
>
> **2. Dòng trống giữa `Headers` và `Body` có vai trò gì?**
> <details>
> <summary>Xem đáp án</summary>
> Là vạch ngăn cách bắt buộc báo cho server hoặc trình duyệt biết đã hết phần <b>Headers</b> và bắt đầu tới phần <b>Body</b>. Nếu thiếu dòng trống này, bên nhận sẽ đọc sai cấu trúc gói tin và có thể trả về lỗi.
> </details>
>
> **3. Header `Content-Type` có tác dụng gì trong Request và Response?**
> <details>
> <summary>Xem đáp án</summary>
> Báo cho bên nhận biết định dạng của dữ liệu nằm trong phần <b>Body</b> (ví dụ: <code>application/x-www-form-urlencoded</code>, <code>application/json</code>, <code>text/html</code>) để xử lý hoặc hiển thị đúng cách.
> </details>
>
> **4. (Góc nhìn Pentest) Trong một HTTP Request, thành phần nào có thể bị kẻ tấn công chỉnh sửa và giả mạo?**
> <details>
> <summary>Xem đáp án</summary>
> <b>Tất cả mọi thứ</b> — từ <code>Method</code>, <code>Path</code>, tất cả các <code>Headers</code> (<code>Host</code>, <code>User-Agent</code>, <code>Cookie</code>, <code>Content-Type</code>...) cho đến phần <code>Body</code>. Nguyên tắc cốt lõi khi pentest là server không bao giờ được tin tưởng tuyệt đối bất kỳ dữ liệu nào từ phía Client gửi lên.
> </details>

---

## 3. HTTP Methods (Hành động của yêu cầu)

HTTP Method nằm ở ngay từ đầu tiên của **Request Line**. Nó giống như **động từ**, nói cho Server biết bạn muốn làm gì với dữ liệu tại đường dẫn (`Path`) đó.

Để dễ hiểu, hãy tưởng tượng bạn đang thao tác với **Hồ sơ cá nhân** của mình trên một trang web:

| Method | Hành động | Dữ liệu gửi nằm ở đâu? | Ví dụ dễ hiểu |
| :--- | :--- | :--- | :--- |
| **`GET`** | **Xem** dữ liệu | Trên URL (Query String) | `GET /profile?id=5` (Xem hồ sơ người dùng số 5) |
| **`POST`** | **Tạo mới** / Gửi dữ liệu | Trong Body (ẩn bên dưới) | `POST /register` (Đăng ký tạo tài khoản mới) |
| **`PUT`** | **Sửa toàn bộ** (Ghi đè) | Trong Body | `PUT /users/5` (Cập nhật lại toàn bộ thông tin hồ sơ) |
| **`PATCH`** | **Sửa một phần** | Trong Body | `PATCH /users/5` (Chỉ đổi mỗi số điện thoại, giữ nguyên tên/email) |
| **`DELETE`** | **Xóa** dữ liệu | Thường trên URL | `DELETE /users/5` (Xóa tài khoản số 5) |

### 💡 Lưu ý quan trọng cho người mới:
* **Sự khác biệt khi bấm F5 (tải lại trang):** 
  * Với `GET`, bạn bấm F5 bao nhiêu lần thì trang web cũng chỉ hiển thị lại nội dung đó (an toàn, không làm thay đổi dữ liệu).
  * Với `POST`, nếu bạn bấm F5 lúc đang thanh toán, trình duyệt sẽ cảnh báo vì có thể gửi lại yêu cầu và làm bạn bị **trừ tiền 2 lần**.
* **2 Method phụ hay gặp khi đi Pentest:**
  * **`HEAD`:** Giống hệt `GET` nhưng Server chỉ trả về phần tiêu đề (**Headers**), không trả nội dung (**Body**). Dùng để kiểm tra nhanh xem file/trang có tồn tại không hoặc nặng bao nhiêu MB.
  * **`OPTIONS`:** Hỏi thăm Server xem *"Đường dẫn này cho phép tôi dùng những Method nào?"* (Ví dụ Server trả lời: `Allow: GET, POST`).


> [!IMPORTANT]
> ### Câu hỏi tự kiểm tra
>
> **1. Một HTTP Request và HTTP Response gồm những thành phần cơ bản nào theo đúng thứ tự?**
> <details>
> <summary>Xem đáp án</summary>
> Cả hai đều gồm 4 phần theo thứ tự: <b>Dòng đầu → Headers → Dòng trống (<code>\r\n</code>) → Body</b>. Khác nhau ở dòng đầu: Request là <i>Request Line</i> (Method, Path, HTTP Version), còn Response là <i>Status Line</i> (HTTP Version, Status Code, Reason Phrase).
> </details>
>
> **2. Dòng trống giữa `Headers` và `Body` có vai trò gì?**
> <details>
> <summary>Xem đáp án</summary>
> Là vạch ngăn cách bắt buộc báo cho server hoặc trình duyệt biết đã hết phần <b>Headers</b> và bắt đầu tới phần <b>Body</b>. Nếu thiếu dòng trống này, bên nhận sẽ đọc sai cấu trúc gói tin và có thể trả về lỗi.
> </details>
>
> **3. Header `Content-Type` có tác dụng gì trong Request và Response?**
> <details>
> <summary>Xem đáp án</summary>
> Báo cho bên nhận biết định dạng của dữ liệu nằm trong phần <b>Body</b> (ví dụ: <code>application/x-www-form-urlencoded</code>, <code>application/json</code>, <code>text/html</code>) để xử lý hoặc hiển thị đúng cách.
> </details>
>
> **4. (Góc nhìn Pentest) Trong một HTTP Request, thành phần nào có thể bị kẻ tấn công chỉnh sửa và giả mạo?**
> <details>
> <summary>Xem đáp án</summary>
> <b>Tất cả mọi thứ</b> — từ <code>Method</code>, <code>Path</code>, tất cả các <code>Headers</code> (<code>Host</code>, <code>User-Agent</code>, <code>Cookie</code>, <code>Content-Type</code>...) cho đến phần <code>Body</code>. Nguyên tắc cốt lõi khi pentest là server không bao giờ được tin tưởng tuyệt đối bất kỳ dữ liệu nào từ phía Client gửi lên.
> </details>
> </details>




---

## 3. HTTP Methods (Hành động của yêu cầu)

HTTP Method nằm ở ngay từ đầu tiên của **Request Line**. Nó giống như **động từ**, nói cho Server biết bạn muốn làm gì với dữ liệu tại đường dẫn (`Path`) đó.

Để dễ hiểu, hãy tưởng tượng bạn đang thao tác với **Hồ sơ cá nhân** của mình trên một trang web:

| Method | Hành động | Dữ liệu gửi nằm ở đâu? | Ví dụ dễ hiểu |
| :--- | :--- | :--- | :--- |
| **`GET`** | **Xem** dữ liệu | Trên URL (Query String) | `GET /profile?id=5` (Xem hồ sơ người dùng số 5) |
| **`POST`** | **Tạo mới** / Gửi dữ liệu | Trong Body (ẩn bên dưới) | `POST /register` (Đăng ký tạo tài khoản mới) |
| **`PUT`** | **Sửa toàn bộ** (Ghi đè) | Trong Body | `PUT /users/5` (Cập nhật lại toàn bộ thông tin hồ sơ) |
| **`PATCH`** | **Sửa một phần** | Trong Body | `PATCH /users/5` (Chỉ đổi mỗi số điện thoại, giữ nguyên tên/email) |
| **`DELETE`** | **Xóa** dữ liệu | Thường trên URL | `DELETE /users/5` (Xóa tài khoản số 5) |

### 💡 Lưu ý quan trọng cho người mới:
* **Sự khác biệt khi bấm F5 (tải lại trang):** 
  * Với `GET`, bạn bấm F5 bao nhiêu lần thì trang web cũng chỉ hiển thị lại nội dung đó (an toàn, không làm thay đổi dữ liệu).
  * Với `POST`, nếu bạn bấm F5 lúc đang thanh toán, trình duyệt sẽ cảnh báo vì có thể gửi lại yêu cầu và làm bạn bị **trừ tiền 2 lần**.
* **2 Method phụ hay gặp khi đi Pentest:**
  * **`HEAD`:** Giống hệt `GET` nhưng Server chỉ trả về phần tiêu đề (**Headers**), không trả nội dung (**Body**). Dùng để kiểm tra nhanh xem file/trang có tồn tại không hoặc nặng bao nhiêu MB.
  * **`OPTIONS`:** Hỏi thăm Server xem *"Đường dẫn này cho phép tôi dùng những Method nào?"* (Ví dụ Server trả lời: `Allow: GET, POST`).

> [!IMPORTANT]
> ### Câu hỏi tự kiểm tra (Phần 3)
>
> **1. Khi chỉ muốn đổi ảnh đại diện (Avatar) mà giữ nguyên các thông tin khác, lập trình viên thường dùng `PUT` hay `PATCH`?**
> <details>
> <summary>Xem đáp án</summary>
> Thường dùng <b><code>PATCH</code></b> vì chỉ cập nhật <b>một phần</b> dữ liệu. Nếu dùng <code>PUT</code>, bạn phải gửi lại toàn bộ thông tin (tên, tuổi, email, avatar...) để ghi đè lên bản cũ.
> </details>
>
> **2. Tại sao chức năng Đăng nhập lại dùng `POST` chứ không dùng `GET`?**
> <details>
> <summary>Xem đáp án</summary>
> Vì <code>GET</code> đưa dữ liệu lên thanh địa chỉ <b>URL</b> (ví dụ: <code>/login?user=admin&pass=123456</code>). Mật khẩu sẽ bị lưu lại trong lịch sử trình duyệt, nhật ký (log) của Server và dễ bị người ngồi cạnh nhìn thấy. Dùng <code>POST</code> sẽ giấu mật khẩu vào phần <b>Body</b> kín đáo hơn.
> </details>
>
> **3. (Góc nhìn Pentest) Tại sao khi gặp một trang báo lỗi "Không có quyền truy cập (403 Forbidden)" bằng `GET`, Pentester lại thử đổi sang `POST` hoặc `HEAD`?**
> <details>
> <summary>Xem đáp án</summary>
> Đây là kỹ thuật <b>HTTP Verb Tampering</b>. Đôi khi lập trình viên chỉ cài đặt kiểm tra quyền ở phương thức <code>GET</code> mà quên khóa các phương thức khác. Đổi sang <code>POST</code> hoặc <code>HEAD</code> có thể giúp vượt qua lớp kiểm tra này để đọc hoặc chỉnh sửa dữ liệu trái phép.
> </details>
---

## 4. HTTP Status Codes (Mã trạng thái phản hồi)

Nếu HTTP Method là **câu hỏi** của Client, thì Status Code (nằm ở dòng đầu tiên của **Response**) chính là **câu trả lời nhanh** từ Server. Nó là một con số gồm 3 chữ số, cho biết yêu cầu của bạn đã thành công hay thất bại, và lý do là gì.

### 🚦 Quy tắc "Nhìn số đầu đoán bệnh"

| Nhóm | Ý nghĩa chung | Ví dụ đời thường |
| :--- | :--- | :--- |
| **`1xx`** | **Đang xử lý** (Informational) | *"Tôi đã nhận được yêu cầu, đợi chút nhé..."* (Chạy ngầm, ít gặp khi test web) |
| **`2xx`** | **Thành công** (Success) | *"Mọi thứ ổn cả, hàng của bạn đây!"* |
| **`3xx`** | **Chuyển hướng** (Redirection) | *"Món này chuyển sang quầy bên cạnh rồi, sang đó nhé."* |
| **`4xx`** | **Lỗi do Client** (Người dùng sai) | *"Bạn gõ sai địa chỉ rồi"* hoặc *"Bạn chưa mua vé nên không được vào."* |
| **`5xx`** | **Lỗi do Server** (Hệ thống hỏng) | *"Bếp nhà hàng đang bị cháy, không nấu được món cho bạn."* |

---

### 📌 Các mã "sống còn" bắt buộc phải nhớ

| Mã | Tên gọi | Ý nghĩa dễ hiểu | Tình huống thực tế & Góc nhìn Pentest |
| :--- | :--- | :--- | :--- |
| **`200`** | **OK** | Thành công mỹ mãn | Tải trang web hoặc tìm kiếm dữ liệu thành công. |
| **`201`** | **Created** | Đã tạo mới thành công | Thường gặp sau khi gửi request `POST` để đăng ký tài khoản hoặc tạo bài viết mới. |
| **`301` / `302`** | **Redirect** | Chuyển hướng sang URL khác | Vào trang `/admin` khi chưa đăng nhập $\rightarrow$ bị đá (`302`) về trang `/login`.<br>**Pentest:** Cẩn thận lỗi **Open Redirect** (lừa chuyển hướng sang web độc hại). |
| **`400`** | **Bad Request** | Yêu cầu bị sai cú pháp | Gửi thiếu dữ liệu, sai định dạng JSON khiến Server không đọc được. |
| **`401`** | **Unauthorized** | **Chưa biết bạn là ai** | Bạn chưa đăng nhập, hoặc phiên đăng nhập (Cookie/Token) đã hết hạn. Chỉ cần đăng nhập đúng là vào được. |
| **`403`** | **Forbidden** | **Biết bạn là ai, nhưng CẤM VÀO** | Đã đăng nhập rồi, nhưng tài khoản không đủ quyền (ví dụ User thường cố vào trang Admin).<br>**Pentest:** Chứng tỏ trang/file đó **có tồn tại thật**, có thể thử kỹ thuật **403 Bypass**. |
| **`404`** | **Not Found** | Không tìm thấy | Gõ sai đường dẫn URL hoặc tài nguyên đó không tồn tại.<br>**Pentest:** Dùng công cụ Fuzzing để dò các trang ẩn trả về `200` hoặc `403` thay vì `404`. |
| **`405`** | **Method Not Allowed** | Sai hành động (Method) | Đường dẫn này chỉ cho phép `GET` (xem) nhưng bạn lại gửi `DELETE` (xóa). |
| **`500`** | **Internal Server Error** | Lỗi sập code bên trong Server | **Tín hiệu vàng cho Pentest!** Khi nhập ký tự lạ (như `'`, `"`, `{{7*7}}`) mà Server trả về `500`, dữ liệu đầu vào đã làm gãy câu lệnh xử lý bên trong (dấu hiệu mạnh của **SQL Injection**). |

> [!IMPORTANT]
> ### Câu hỏi tự kiểm tra (Phần 4)
>
> **1. Phân biệt nhanh sự khác nhau giữa `401 Unauthorized` và `403 Forbidden`?**
> <details>
> <summary>Xem đáp án</summary>
> <ul>
> <li><b><code>401</code> (Chưa biết bạn là ai):</b> Bạn chưa đăng nhập, hoặc sai mật khẩu/token.</li>
> <li><b><code>403</code> (Biết bạn là ai nhưng cấm vào):</b> Bạn đã đăng nhập thành công, nhưng tài khoản của bạn không đủ quyền hạn để truy cập tài nguyên này.</li>
> </ul>
> </details>
>
> **2. (Góc nhìn Pentest) Bạn đang ở trang hồ sơ của mình (<code>GET /user/100</code>), thử đổi số <code>100</code> thành <code>101</code> thì Server trả về <code>403</code>. Điều này cho biết gì?**
> <details>
> <summary>Xem đáp án</summary>
> Tài khoản số <code>101</code> <b>có tồn tại thật</b> trên hệ thống (nếu không tồn tại thì Server đã trả về <code>404</code>), nhưng Server đã chặn lại vì bạn không có quyền xem dữ liệu của người khác.
> </details>
>
> **3. (Góc nhìn Pentest) Khi nhập <code>admin</code> vào ô tìm kiếm thì trả về <code>200</code>, nhưng nhập <code>admin'</code> (thêm dấu nháy đơn) lại trả về <code>500</code>. Đây là dấu hiệu của lỗi gì?**
> <details>
> <summary>Xem đáp án</summary>
> Đây là dấu hiệu điển hình của lỗi <b>SQL Injection</b>. Dấu nháy đơn (<code>'</code>) đã làm gãy cú pháp câu lệnh truy vấn SQL bên trong Server khiến hệ thống bị lỗi xử lý.
> </details>

---

## 5. HTTP Headers (Thông tin đính kèm gói tin)

Nếu gói tin HTTP là một bức thư tay, thì **HTTP Headers** chính là những thông tin phụ ghi ở mặt sau phong bì (người gửi dùng thiết bị gì, đi từ trang nào tới, đang cầm thẻ thành viên nào...). 

Cấu trúc luôn có dạng: `Tên-Header: Giá-trị` (mỗi header nằm trên một dòng).

> 💡 **Tư duy Pentest:** Toàn bộ Request Headers đều được gửi từ máy của Client, nên kẻ tấn công có thể **tự do chỉnh sửa hoặc giả mạo** bất kỳ giá trị nào để đánh lừa Server.

---

### 📤 1. Request Headers quan trọng (Client gửi lên Server)

| Header | Ý nghĩa dễ hiểu | Ví dụ | Góc nhìn Pentest |
| :--- | :--- | :--- | :--- |
| **`Host`** | Tên miền trang web bạn muốn truy cập | `Host: example.com` | Sửa thành tên miền độc hại có thể gây lỗi **Host Header Injection** (ví dụ: chiếm đoạt link reset mật khẩu). |
| **`User-Agent`** | "Chứng minh thư" trình duyệt & thiết bị | `User-Agent: Mozilla/5.0 (Windows NT 10.0)...` | Sửa từ tên tool (`sqlmap`, `python`) sang trình duyệt thật để vượt qua các bộ lọc chặn Bot đơn giản. |
| **`Cookie` / `Authorization`** | "Thẻ ra vào" chứng minh bạn đã đăng nhập | `Cookie: session_id=abc123xyz` | Nếu đánh cắp được chuỗi này của nạn nhân, hacker có thể chiếm quyền tài khoản mà không cần mật khẩu (**Session Hijacking**). |
| **`Referer`** | Khai báo bạn vừa bấm link từ trang nào tới | `Referer: https://google.com` | Giả mạo đường dẫn nội bộ (ví dụ `Referer: https://web.com`) để lừa các trang chỉ kiểm tra nguồn truy cập. |
| **`X-Forwarded-For`** | Khai báo địa chỉ IP thật của người dùng | `X-Forwarded-For: 127.0.0.1` | Chèn `127.0.0.1` để giả làm người dùng nội bộ (Bypass `403`), hoặc đổi IP ngẫu nhiên để né giới hạn số lần đăng nhập sai. |

---

### 📥 2. Response Headers quan trọng (Server trả về Client)

| Header | Ý nghĩa dễ hiểu | Góc nhìn Pentest |
| :--- | :--- | :--- |
| **`Set-Cookie`** | Server cấp cho trình duyệt "thẻ ra vào" mới sau khi đăng nhập | Kiểm tra xem Cookie có được gắn cờ bảo vệ (`HttpOnly`, `Secure`) hay không. Nếu thiếu `HttpOnly`, dễ bị đánh cắp qua lỗi **XSS**. |
| **`Location`** | Đi kèm mã `301`/`302`, ép trình duyệt nhảy sang URL mới | Kiểm tra xem có thể điều khiển giá trị này để chuyển hướng người dùng sang web lừa đảo (**Open Redirect**) không. |
| **`Server` / `X-Powered-By`** | Tiết lộ phần mềm & phiên bản Server đang chạy (Apache, Nginx, PHP...) | Lỗi **Lộ lọt thông tin (Information Disclosure)**. Biết chính xác phiên bản phần mềm giúp Pentester tìm lỗ hổng (CVE) tương ứng để khai thác. |

---

> [!IMPORTANT]
> ### Câu hỏi tự kiểm tra (Phần 5)
>
> **1. Khi vào trang <code>/admin</code>, bạn gặp lỗi <code>403 Forbidden</code> với thông báo "Chỉ cho phép IP nội bộ (Localhost) truy cập". Bạn nên thử thêm Header nào để đánh lừa Server?**
> <details>
> <summary>Xem đáp án</summary>
> Thêm header <code>X-Forwarded-For: 127.0.0.1</code> (hoặc các header tương tự như <code>X-Real-IP: 127.0.0.1</code>) vào gói tin Request để giả mạo rằng yêu cầu đang xuất phát từ chính máy chủ nội bộ.
> </details>
>
> **2. Công cụ quét lỗ hổng viết bằng Python của bạn bị chặn do gửi kèm <code>User-Agent: python-urllib/3.10</code>. Cách khắc phục nhanh nhất là gì?**
> <details>
> <summary>Xem đáp án</summary>
> Thay đổi giá trị của header <code>User-Agent</code> thành chuỗi định danh của một trình duyệt web thông thường (như Google Chrome hoặc Firefox) để ngụy trang thành người dùng thật.
> </details>
>
> **3. Tại sao Pentester lại thích nhìn thấy các header như <code>Server: Apache/2.4.49</code> hay <code>X-Powered-By: PHP/7.4.3</code> trong gói tin trả về?**
> <details>
> <summary>Xem đáp án</summary>
> Vì những header này làm lộ chính xác <b>tên và phiên bản công nghệ</b> mà mục tiêu đang sử dụng. Từ đó Pentester có thể tra cứu các lỗ hổng bảo mật đã công bố (CVE) dành riêng cho đúng phiên bản đó.
> </details>


---

## 6. Cookies & Session (Cơ chế duy trì đăng nhập)

Giao thức HTTP vốn có tính chất **Stateless (Không lưu trạng thái)** — nghĩa là Server không tự nhớ được bạn là ai giữa các lần tải trang. Để người dùng không phải đăng nhập lại mỗi khi chuyển trang, web sử dụng cặp đôi **Session** và **Cookie**.

### 🎟️ Cơ chế hoạt động (Ví dụ "Vé gửi xe")

1. **Đăng nhập:** Bạn gửi Username + Password lên Server.
2. **Tạo Session (Lưu ở Server):** Server kiểm tra đúng thông tin, lưu hồ sơ phiên làm việc của bạn vào bộ nhớ máy chủ (ví dụ: *Mã `ABC_999` = Tài khoản Nam, quyền User*).
3. **Cấp Cookie (Lưu ở Client):** Server gửi về cho trình duyệt một "chiếc vé" thông qua header `Set-Cookie: session_id=ABC_999`. Trình duyệt tự động lưu vé này lại.
4. **Các lần truy cập sau:** Mỗi khi bạn bấm sang trang mới, trình duyệt tự động đính kèm header `Cookie: session_id=ABC_999` vào Request. Server đối chiếu thấy khớp mã là cho phép truy cập ngay.

| Tiêu chí | Cookie | Session |
| :--- | :--- | :--- |
| **Vị trí lưu trữ** | Trên trình duyệt của người dùng (**Client**) | Trên máy chủ của trang web (**Server**) |
| **Nội dung chứa** | Thường chỉ chứa mã định danh (`Session ID`) | Chứa dữ liệu thực sự (User ID, vai trò, giỏ hàng...) |
| **Khả năng chỉnh sửa** | Người dùng/Hacker có thể tự xem và sửa được | Người dùng không thể truy cập trực tiếp |

---

### 🛡️ Các cờ bảo vệ Cookie & Góc nhìn Pentest

Với Pentester, nếu đánh cắp được `Session ID` đang hoạt động của nạn nhân (**Session Hijacking**), hacker có thể chiếm quyền điều khiển tài khoản mà **không cần mật khẩu hay mã xác thực 2 bước (2FA)**.

| Lỗ hổng / Cấu hình sai | Ý nghĩa & Rủi ro bảo mật | Cách phòng chống chuẩn |
| :--- | :--- | :--- |
| **Thiếu cờ `HttpOnly`** | Mã JavaScript độc hại (từ lỗ hổng **XSS**) có thể đọc trộm Cookie qua lệnh `document.cookie`. | Thêm thuộc tính `HttpOnly` vào header `Set-Cookie` để cấm JavaScript truy cập. |
| **Thiếu cờ `Secure`** | Trình duyệt vẫn gửi Cookie qua kết nối **HTTP** thường (không mã hóa), dễ bị nghe lén (Sniffing) trên Wifi công cộng. | Thêm thuộc tính `Secure` để ép trình duyệt chỉ gửi Cookie qua **HTTPS**. |
| **Thiếu cờ `SameSite`** | Cookie tự động được gửi kèm khi người dùng bấm vào link từ một trang web khác, dẫn đến lỗi **CSRF** (giả mạo hành động người dùng). | Cấu hình `SameSite=Strict` hoặc `SameSite=Lax`. |
| **Không hủy Session khi Logout** | Khi bấm Đăng xuất, web chỉ xóa Cookie ở trình duyệt nhưng trên Server mã Session cũ vẫn còn hiệu lực. | Server bắt buộc phải xóa/vô hiệu hóa Session ngay khi người dùng bấm Logout. |

---

> [!IMPORTANT]
> ### Câu hỏi tự kiểm tra (Phần 6)
>
> **1. Khi kiểm tra gói tin phản hồi đăng nhập, bạn thấy: <code>Set-Cookie: session_id=xyz123; Path=/; Secure</code>. Dòng này đang thiếu cờ bảo vệ quan trọng nào và dẫn tới rủi ro gì?**
> <details>
> <summary>Xem đáp án</summary>
> Đang thiếu cờ <b><code>HttpOnly</code></b>. Nếu trang web tồn tại lỗ hổng <b>XSS</b>, kẻ tấn công có thể chèn mã JavaScript (<code>document.cookie</code>) để đánh cắp chuỗi <code>session_id</code> của người dùng.
> </details>
>
> **2. Tại sao sau khi người dùng đã bấm Đăng xuất (Logout), nếu dùng lại chuỗi Cookie cũ vẫn có thể truy cập vào tài khoản?**
> <details>
> <summary>Xem đáp án</summary>
> Do lập trình viên mới chỉ xóa Cookie ở phía trình duyệt (Client) mà quên <b>hủy (vô hiệu hóa) Session</b> tương ứng ở phía Server. Đây là lỗi quản lý phiên đăng nhập không an toàn.
> </details>
>
> **3. Sự khác biệt cốt lõi về nơi lưu trữ giữa Cookie và Session là gì?**
> <details>
> <summary>Xem đáp án</summary>
> <b>Cookie</b> được lưu ở phía <b>Client</b> (trình duyệt của người dùng), còn <b>Session</b> được lưu trữ và quản lý ở phía <b>Server</b>.
> </details>
