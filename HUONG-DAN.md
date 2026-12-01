# Cách lấy file APK (không cần Android Studio)

1. Tạo tài khoản miễn phí tại github.com (nếu chưa có).
2. Bấm dấu + góc trên phải > New repository. Đặt tên tùy ý (ví dụ: kimlong-luong), chọn Private, bấm Create.
3. Trong repository mới, bấm "uploading an existing file". Giải nén file ZIP này, kéo TOÀN BỘ nội dung thư mục
   (gồm www, .github, package.json, capacitor.config.json, .gitignore) vào. Lưu ý thư mục ".github" là thư mục ẩn:
   nếu không thấy, bật "hiện tệp ẩn" trên máy tính, hoặc tạo file .github/workflows/build-apk.yml thủ công và dán nội dung.
4. Bấm Commit changes.
5. Vào tab Actions. Quy trình "Build APK" tự chạy (khoảng 5–10 phút). Nếu không tự chạy: chọn "Build APK" > Run workflow.
6. Khi có dấu tick xanh, bấm vào lần chạy đó, kéo xuống mục Artifacts, tải "KimLong-TinhLuong-APK" (file .zip).
7. Giải nén ra app-debug.apk, chuyển vào điện thoại, mở file để cài. Android sẽ hỏi cho phép "cài từ nguồn không xác định": chọn Cho phép.

Ghi chú
- Dữ liệu lưu trong app trên điện thoại. Hãy dùng Lịch sử lương > Sao lưu để chia sẻ file sao lưu ra Zalo/Drive.
- Xuất Excel và Sao lưu sẽ mở bảng chia sẻ của Android để bạn chọn nơi lưu.
- Nút "In A4" không dùng được trong app; hãy xuất Excel.
- Gỡ app sẽ mất dữ liệu nếu chưa sao lưu.
