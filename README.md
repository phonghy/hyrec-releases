# hyREC — Tự Động Chụp Slide & Quay Màn Hình Thông Minh cho Windows

**hyREC** là công cụ chuyên dụng giúp bạn **tự động chụp ảnh mỗi khi slide hoặc nội dung màn hình thay đổi**, kết hợp **quay video MP4 đồng bộ 4 chế độ âm thanh**, **cắt vùng tương tác khóa tỷ lệ chuẩn** (`16:9`, `9:16`, `4:3`, `1:1`, `16:10`, `Tự do`) và **xuất PDF gắn mốc thời gian khoa học**.

Phát triển bởi **Phong hy** ([phonghy.com](https://phonghy.com)).

---

## Tính năng nổi bật (v1.0.0)

- **3 chế độ chọn nguồn màn hình linh hoạt**:
  - **Toàn bộ**: Ghi trọn tất cả màn hình đang kết nối.
  - **Từng màn**: Chọn nhanh từng màn hình riêng lẻ (Màn chính / Màn phụ).
  - **Cắt vùng tương tác**: Kéo dịch chuyển khắp đa màn hình, kéo 4 góc/cạnh phóng to thu nhỏ với thanh chọn tỷ lệ nổi (`Tự do`, `16:9`, `9:16`, `4:3`, `1:1`, `16:10`), nhích tinh từng pixel bằng phím mũi tên, kèm tùy chọn **hiển thị viền mảnh ngoài vùng đang quay**.
- **Tự động chụp Slide không trùng lặp**:
  - Chống nhiễu nén video của Zoom, Google Meet, Microsoft Teams.
  - Tự chờ hết hiệu ứng chuyển slide mới chụp, xem trước trực tiếp và xóa nhanh ảnh thừa trước khi xuất PDF.
- **Quay Video MP4 (H.264) với 3 mức FPS (`15 / 30 / 60 FPS`) & 4 chế độ âm thanh**:
  - Chỉ **tiếng máy tính / video** (WASAPI Loopback — mặc định, sạch tạp âm).
  - Chỉ **tiếng Micro ngoài**.
  - **Gộp cả 2** nguồn tiếng đồng bộ vào 1 file MP4.
  - **Video không tiếng** (khi bỏ tích cả 2 ô).
- **Xuất PDF khoa học kèm mốc thời gian**:
  - Tự thêm thanh chân trang ở mép dưới mỗi slide (`hyREC • Slide 03/15 • Mốc video: 00:08:21`), không đè che nội dung slide.
- **Chống mất điện & Tự phục hồi thông minh (chuẩn OBS Studio)**:
  - Ghi video tạm dạng MKV (`zerolatency` + flush liên tục từng giây) và âm thanh RAW PCM, giúp bảo toàn dữ liệu ngay cả khi máy tính mất điện đột ngột hoặc treo máy.
  - Tự động chốt & lưu nếu Windows tắt/khởi động lại, và tự phát hiện khôi phục phiên dang dở thành MP4 + Slide khi mở lại `HyREC.exe`.
- **Sẵn sàng Auto-Update & Quản lý bản quyền theo Mã máy (HWID)**:
  - Tự động kiểm tra bản mới qua `phonghy.com` hoặc GitHub Releases và tự cập nhật 1 click.
  - Tích hợp sẵn định danh Mã máy (`HYREC-XXXX-XXXX-XXXX`) và cơ chế Remote Policy (`free_all` / `freemium` / `key_required`).

---

## Tải chính thức cho Windows 10/11

- **Microsoft Store (Khuyên dùng — có chữ ký số Microsoft, không cảnh báo Smart App Control, tự động cập nhật)**: [Tải hyREC trên Microsoft Store](https://apps.microsoft.com/detail/9MTS7RMJV27S)
- **Bản Portable `.exe` chạy ngay (không cần cài đặt)**: Tải file `HyREC.exe` tại mục **[GitHub Releases](https://github.com/phonghy/hyrec-releases/releases/latest)** — đã đóng gói sẵn FFmpeg, không cần cài Python.

## Liên hệ & Hỗ trợ

- Tác giả: **Phong hy** — [phonghy.com](https://phonghy.com)
- Hotline / Zalo: **0987.454.321** ([zalo.me/0987454321](https://zalo.me/0987454321))

## Chạy từ mã nguồn hoặc tự đóng gói `.exe`

```bash
pip install -r requirements.txt
python main.py
```

Đóng gói ra file chạy độc lập `dist/HyREC.exe` (đã tích hợp sẵn FFmpeg):
```bash
pip install pyinstaller
python make_assets.py
pyinstaller --clean --noconfirm HyREC.spec
```
