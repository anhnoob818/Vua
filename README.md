# VUA — Hệ Điều Hành Tư Duy Chiến Lược, Đọc Tâm Lý & Giao Tiếp EQ Cao

Ứng dụng PWA cá nhân với **10 Giao diện tùy chọn (iOS Liquid Glass · Phong cách Emerald/Titanium · 4 Anime Tu Tiên/Ma Hoàng/Cyberpunk/Hoàng Hôn · 3 Cơ Bản Đỡ Đau Mắt chống chói/Giấy Kindle)**, **6 Đặc Quyền Độc Quyền Đế Vương**, **Thu gọn từng phần**, và tối ưu công thái học cho **iPhone 15 Pro Max (430×932px)**, chạy mượt đồng thời trên cả **GitHub Pages** lẫn mở tệp đơn lẻ trên **HTML Keep**.

## Cấu trúc đóng gói
- `index.html` — Toàn bộ giao diện, kho học liệu 6 tháng, **Trung tâm 100 Năng lực (`100 Lab`)** chia 10 phòng chuyên biệt + Ghim công cụ yêu thích, AI 6 nhân cách (kèm Hội chẩn 4 Cố vấn & Giải phẫu Tầng ngầm) & ảnh chân dung mặc định nhúng sẵn Base64 (đảm bảo mở rời trong HTML Keep không bao giờ lỗi ảnh `?`).
- `icon.png` — Ảnh biểu tượng ứng dụng trích xuất nguyên bản (256×256 PNG).
- `manifest.json` — Cấu hình cài đặt PWA toàn màn hình trên iOS / Android / Desktop.
- `sw.js` — Service Worker hỗ trợ tải nhanh & lưu đệm ngoại tuyến khi chạy qua HTTPS (GitHub Pages).

## Cách sử dụng trên iPhone 15 Pro Max

### Cách 1: Chạy qua GitHub Pages (Khuyên dùng để mở khóa đầy đủ Camera/Mic, Google Sync & PWA)
1. Đưa 4 tệp `index.html`, `icon.png`, `manifest.json`, `sw.js` lên repository GitHub và bật **Settings → Pages**.
2. Mở đường dẫn HTTPS GitHub Pages bằng **Safari** trên iPhone 15 Pro Max.
3. Chạm nút **Chia sẻ (Share ↑)** → chọn **Thêm vào MH chính (Add to Home Screen)** → **Thêm**.

### Cách 2: Mở tệp rời qua HTML Keep / Tệp cục bộ
- Chỉ cần chép riêng tệp `index.html` vào ứng dụng **HTML Keep** trên iPhone và mở trực tiếp. Mọi tính năng lưu trữ `localStorage`, xuất/nhập sao lưu `.json`, lịch nhắc `.ics`, Khóa PIN 4 số và chế độ AI Mô phỏng đều hoạt động độc lập 100%.
