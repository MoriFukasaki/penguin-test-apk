# Penguin Mania — Build APK miễn phí bằng GitHub Actions

Thư mục này đóng gói bản web game `PenguinMania` thành app **Android (.apk)** bằng **Capacitor** — không tốn tiền sub GDevelop, không giới hạn lượt build, và **chạy cảm biến nghiêng máy gốc** (vì Capacitor chạy trên `https://localhost`, không bị chặn bởi iframe web).

## Cách tạo file `.apk` (chỉ mất ~3 phút)

### Bước 1: Tạo repo mới trên GitHub
1. Đăng nhập https://github.com → nhấn dấu **`+`** góc phải → **New repository**.
2. Đặt tên (ví dụ `penguin-mania-apk`), chọn **Private** hoặc **Public** đều được → nhấn **Create repository**.

### Bước 2: Đẩy thư mục `PenguinMania_apk` lên GitHub
Mở **PowerShell / Terminal** tại thư mục `PenguinMania_apk` và chạy:

```powershell
git init
git add .
git commit -m "Initial Penguin Mania APK"
git branch -M main
git remote add origin https://github.com/<TEN_GITHUB_CUA_BAN>/penguin-mania-apk.git
git push -u origin main
```

*(Thay `<TEN_GITHUB_CUA_BAN>` bằng tên tài khoản GitHub của bạn.)*

### Bước 3: Tải file `.apk` về máy
1. Vào repo trên GitHub → chọn tab **Actions**.
2. Bạn sẽ thấy workflow **Build Android APK** đang chạy (chờ ~2–3 phút cho đến khi hiện dấu tích xanh ✅).
3. Bấm vào lượt chạy đó → kéo xuống mục **Artifacts** → tải **`PenguinMania-debug-apk`**.
4. Giải nén file `.zip` vừa tải → bạn sẽ có file **`app-debug.apk`**.

### Bước 4: Gửi cho bạn bè cài trên Android
- Gửi thẳng file `app-debug.apk` qua Zalo / Discord / Telegram.
- Bạn bè mở file trên điện thoại Android → bấm **Cài đặt** (nếu máy hỏi thì bật *Cho phép cài ứng dụng không rõ nguồn gốc*).

## Cập nhật lại APK sau này
Mỗi lần sửa game trong `PenguinMania`, chỉ cần chép `index.html`, `style.css`, `game.js` (và asset nếu có thay đổi) vào `PenguinMania_apk/www/` rồi `git push` lại — GitHub sẽ tự build ra file `.apk` mới!
