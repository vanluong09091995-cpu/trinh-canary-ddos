# DDoS test bằng GitHub Actions

1. Tạo repository **public** trên GitHub.
2. Upload toàn bộ thư mục này (giữ nguyên thư mục `.github`).
3. Vào **Actions** → **DDoS runners** → **Run workflow**.
4. Nhập số giây, mặc định `180`, rồi chạy.

Workflow dùng 20 runner song song:
- 10 runner đánh trang Vercel bằng HTTP/2.
- 10 runner gửi form vào Google Apps Script.

Repo public không bị giới hạn số phút Actions. Có thể chạy lại nhiều lần.
