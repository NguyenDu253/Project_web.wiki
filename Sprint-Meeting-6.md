# User Story 13:
## Session
### Lý thuyết
* Session lưu trạng thái đăng nhập và dữ liệu tạm theo người dùng.
* Nên bật cookie Secure (chỉ gửi qua HTTPS), HttpOnly (JS không đọc được), SameSite (giảm CSRF).
* Driver “database” lưu session trong DB, phù hợp môi trường multi-instance.
### Trong dự án của bạn
* Cấu hình: session.php (driver, same_site, secure, http_only, lifetime…).
* Bảng session: tạo trong 0001_01_01_000000_create_users_table.php (có create 'sessions').
* HTTPS/proxy: AppServiceProvider.php (force https nếu có X-Forwarded-Proto: https).
* Lưu ý: sessions.user_id là integer, còn PK người dùng là string users.usergmail. Dùng được như store thuần; nếu muốn FK nghiêm ngặt ở MySQL, cân nhắc đổi mô hình (không bắt buộc).
## CSRF
### Lý thuyết
**CSRF token bảo vệ form POST/PUT/DELETE qua cookie/sessions. Form Blade phải có @csrf. Requests AJAX cần header X-CSRF-TOKEN.**
**Form có @csrf:**
* Đăng nhập: login.blade.php
* Đăng ký: logout.blade.php
* Endpoint refresh token (nếu cần AJAX lâu): web.php tuyến /refresh-csrf.
* CSRF middleware là mặc định của Laravel trong nhóm web (không cần chỉnh nếu không có ngoại lệ).
**Demo code**
```
<form method="POST" action="{{ route('login.post') }}">
        @csrf
        <div class="form-group">
            <label for="login-usergmail">Email hoặc tên đăng nhập</label>
            <input type="text" id="login-usergmail" name="usergmail" placeholder="Nhập email hoặc tên đăng nhập" value="{{ old('usergmail') }}" required>
        </div>
        <div class="form-group" style="position:relative;">
            <label for="login-password">Mật khẩu</label>
            <input type="password" id="login-password" name="password" placeholder="Nhập mật khẩu" required>
            <button type="button" class="password-toggle" onclick="togglePassword('login-password')">Hiện</button>
        </div>
        <label style="display:flex;gap:8px;align-items:center;margin:6px 0 12px;">
            <input type="checkbox" name="remember" value="1"> Ghi nhớ đăng nhập
        </label>
    <button type="submit" class="login-btn" style="color: #ffffff;">Đăng nhập</button>
    </form>
```
## Validation
### Lý thuyết
* Kiểm tra dữ liệu đầu vào (bắt buộc, định dạng, độ dài, unique, xác nhận mật khẩu…).
* Trả lỗi thân thiện, không lộ thông tin nhạy cảm (vd. “tài khoản/mật khẩu sai” chung chung).
### Trong dự án của tôi
* Đăng nhập: AuthController.php
* login() dùng $request->validate([...]), xác định đăng nhập bằng email hay username, Auth::attempt(...), session()->regenerate() (chống fixation).
* Đăng ký: RegisterController.php
* register() validate fullName, email unique theo users.usergmail, password + confirmed, agreeTerms + hash mật khẩu qua Hash::make.
* Nơi hiển thị lỗi/flash:
* login.blade.php và logout.blade.php đọc $errors và session('ok').
## Liên kết data với Aiven
* Aiven cung cấp Database managed (MySQL/PostgreSQL/Redis…) cùng API. Bạn dùng Aiven API token để lấy “service connection info” (service_uri, host, user, password, port) và CA certificate, rồi đổ vào cấu hình Laravel.
* Laravel 12 hỗ trợ DATABASE_URL, nên chỉ cần set 1 biến này là đủ (cộng thêm DB_SSL_CA để bật SSL).