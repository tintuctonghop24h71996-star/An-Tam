# An Tâm — Tự động tạo file APK ngay trên điện thoại (không cần máy tính)

Gói này đã tích hợp sẵn **GitHub Actions** (`.github/workflows/build-android.yml`) để máy chủ GitHub tự biên dịch file `.apk` miễn phí cho bạn.

## Các bước làm trên điện thoại
1. **Giải nén** file `an_tam_capacitor.zip` trên điện thoại.
2. Mở trình duyệt **Chrome** (chọn chế độ *Trang web cho máy tính* nếu cần) hoặc app **GitHub**, đăng nhập tài khoản GitHub (chưa có thì tạo miễn phí).
3. Tạo một kho mã nguồn mới (**New repository**), đặt tên ví dụ: `an-tam-app` → bấm **Create repository**.
4. Bấm **uploading an existing file** và tải toàn bộ các file/thư mục bên trong `an_tam_capacitor` lên kho này:
   - `package.json`
   - `capacitor.config.json`
   - `README.md`
   - thư mục `www/` (chứa `index.html`)
   - thư mục `.github/workflows/build-android.yml`
   > Lưu ý: Một số trình quản lý file trên điện thoại ẩn thư mục bắt đầu bằng dấu chấm (`.github`). Nếu không thấy, hãy bật **Hiện tệp ẩn** trong app Quản lý tệp, hoặc tạo trực tiếp trên GitHub bằng nút **Add file → Create new file** rồi đặt đường dẫn là `.github/workflows/build-android.yml` và dán nội dung file vào.
5. Bấm **Commit changes** để lưu.
6. Vào tab **Actions** trên GitHub → chọn luồng **Build Android APK** → đợi khoảng 3–5 phút đến khi hiện dấu tick xanh.
7. Chạm vào lần chạy đó → cuộn xuống mục **Artifacts** → tải **AnTam-Android-APK** về máy.
8. Giải nén file tải về để lấy `app-debug.apk` → chạm vào để cài đặt lên điện thoại Android (bật *Cài đặt ứng dụng không xác định* khi máy hỏi).
