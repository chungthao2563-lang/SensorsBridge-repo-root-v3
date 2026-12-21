Cách lấy file APK miễn phí bằng GitHub Actions (không cần cài Android Studio):

1. Giải nén file ZIP này -> sẽ thấy ngay app/, gradle/, build.gradle.kts, gradlew, settings.gradle.kts, .github/ (không bị lồng thêm thư mục).
2. Upload toàn bộ nội dung BÊN TRONG thư mục giải nén lên thư mục gốc của repo GitHub (hoặc dùng lệnh git push).
3. Vào tab Actions -> đợi workflow "Build Debug APK" chạy xong (dấu tích xanh).
4. Bấm vào bản chạy đó -> mục Artifacts -> tải SensorsBridge-debug-apk -> giải nén lấy app-debug.apk cài lên điện thoại.
