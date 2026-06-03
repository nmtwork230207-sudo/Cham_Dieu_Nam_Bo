# Chạm Điệu Nam Bộ — Bản web tĩnh để deploy

Đây là website tĩnh (HTML/CSS/JS thuần), không cần build, không cần Node.

## Cách đưa lên GitHub + Vercel

### 1. Tạo repo trên GitHub
- Vào https://github.com/new → đặt tên repo (vd: `cham-dieu-nam-bo`) → **Create repository**.
- Ở trang repo trống, bấm **uploading an existing file**.
- Kéo-thả TẤT CẢ nội dung trong thư mục này (index.html, css/, js/, assets/, pages/...) vào → **Commit changes**.

### 2. Deploy bằng Vercel
- Vào https://vercel.com → đăng nhập bằng GitHub.
- **Add New… → Project** → chọn repo vừa tạo → **Import**.
- Framework Preset để **Other** (không cần chỉnh gì) → **Deploy**.
- Đợi ~30 giây là có link `https://ten-repo.vercel.app`.

## Lưu ý
- `index.html` là trang chủ (Vercel tự mở khi vào URL gốc).
- Giữ nguyên cấu trúc thư mục để css/js/ảnh load đúng.
- Phông chữ tải từ Google Fonts nên cần có mạng khi xem.

## Mẹo nhanh (không qua GitHub)
Nếu muốn deploy trong 1 phút: vào https://app.netlify.com/drop và kéo-thả nguyên thư mục này vào trang — có link ngay.
