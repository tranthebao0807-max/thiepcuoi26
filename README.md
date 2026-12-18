# Thiệp mời – Chỉ ngày 26/12/2026

Đây là một project độc lập được dựng từ ZIP mã nguồn mới nhất `Thi-p-c-i-main.zip` do chủ dự án cung cấp ngày 18/12/2026.

## Nội dung phiên bản
- Chỉ mời khách đến **Bữa cơm thân mật** lúc **17:00, Thứ Bảy 26/12/2026** (18/11 năm Bính Ngọ).
- Không hiển thị sự kiện Tiệc cưới / Lễ Vu quy ngày 27/12 trong phần Địa điểm.
- Lịch trình chỉ hiện mốc bữa cơm thân mật ngày 26; không tải lịch trình ngày 27 từ API.
- Đồng hồ đếm ngược, lịch tháng, Google Calendar, Outlook và file ICS đều hướng đến 17:00 ngày 26/12/2026.
- Vẫn giữ bộ chuyển Nhà trai / Nhà gái để xem đúng địa chỉ và Google Maps tương ứng cho buổi ngày 26.

## Giữ nguyên từ mã nguồn mới nhất
- Ảnh WebP trong `images/optimized/` (hero và thumbnail).
- Trình phát nhạc, manifest và 8 file MP3 trong `musics/`.
- Hai giao diện Ban đêm / Ban ngày, menu nổi, phong thư, cánh hoa, album, trò chơi.
- Dashboard và API có sẵn được giữ trong project; bản thiệp ngày 26 không đọc lịch trình API ngày 27.

## Chạy thử
Tại thư mục project:

```bash
python3 -m http.server 8080
```

Mở http://localhost:8080/ .

## Deploy Vercel
Import riêng thư mục project này vào một Vercel project. Không đặt chung với project thiệp ngày 26–27 nếu muốn hai bản có cấu hình/deploy độc lập.

## Cấu hình
Thông tin cô dâu chú rể, địa chỉ, tọa độ bản đồ, ảnh và nhạc nằm trong `index.html` và các thư mục tương ứng. Ngày mời 26/12 được đặt trong `weddingConfig.date` là `2026-12-26T17:00:00+07:00`.
