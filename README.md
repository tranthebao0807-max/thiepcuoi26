# Thiệp chỉ mời Bữa cơm thân mật ngày 26/12/2026

Đây là **mã nguồn độc lập**, có thể mở và deploy riêng. Không cần thư mục hoặc project của thiệp còn lại.

## Nội dung
- `index.html`: giao diện thiệp của phiên bản này.
- `images/`: ảnh gốc của thiệp.
- `api/schedule.js`: API lịch trình.
- `dashboard.html`: trang quản trị từ mã nguồn gốc.
- `vercel.json`: cấu hình deploy Vercel.
- `lich-26.ics`: lịch tương ứng để thêm vào lịch cá nhân.

## Chạy thử local
Yêu cầu Python 3. Chạy tại thư mục chứa file `index.html`:

```bash
python3 -m http.server 8080
```

Mở http://localhost:8080

## Deploy riêng lên Vercel
1. Tạo một project/repository riêng cho phiên bản này.
2. Đưa toàn bộ nội dung thư mục này lên root của project.
3. Import project đó vào Vercel và deploy.
4. Mỗi phiên bản có thể có domain riêng hoặc subdomain riêng.

## Khác biệt nội dung
- Chỉ hiển thị Bữa cơm thân mật ngày 26/12/2026 lúc 17:00.
- Không hiển thị sự kiện ngày 27/12.
- Đồng hồ và lịch hướng đến ngày 26/12.

## Lưu ý
Đây là bản tách độc lập từ cùng mã nguồn gốc. Các thay đổi sau này trên một thư mục không tự động ảnh hưởng thư mục còn lại.
