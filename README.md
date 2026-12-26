# MinsunTVOs-Scenes

Kho cảnh nền đa lớp công khai cho **MinsunTVOs** (tối ưu cho máy chiếu `1280×720`, nạp trực tiếp vào RAM, không lưu trữ lên bộ nhớ máy).

## Cấu trúc thư mục
- `scenes.json`: Danh mục toàn bộ cảnh nền và tọa độ đồng hồ.
- `template/template_1280x720.svg`: Khung canh chỉnh chuẩn `1280×720` để mở trên Figma / Photoshop / Canva.
- `scenes/<id>/bg.webp`: Ảnh nền `1280×720` (~80–150 KB).
- `scenes/<id>/fg.webp`: Ảnh tiền cảnh tách nền (PNG/WebP nền trong suốt, `1280×720` hoặc `960×540`) để cắt ngang đồng hồ.

## Quy đổi tọa độ trong `scenes.json`
Launcher dùng lưới thiết kế `960 × 540` đơn vị (`u`). Với ảnh `1280 × 720 px`: `1u = 1.333 px` (hay `u = px × 0.75`).

| Trường | Ý nghĩa | Giá trị gợi ý |
| :--- | :--- | :--- |
| `clockTopU` | Khoảng cách từ mép trên tới đỉnh đồng hồ | `62` (`~83 px`) |
| `clockSizeU` | Cỡ chữ đồng hồ | `178` (`~237 px`) |
| `clockLeftU` | Căn lề trái nếu muốn lệch trái (`0` = căn giữa) | `0` |
| `dateTopU` | Vị trí dòng Ngày & Thời tiết | `42` (`~56 px`) |
| `darkClock` | `true` nếu nền quá sáng cần kính tối; `false` cho nền tối | `false` |
| `waterSplit` | `true` để bật hiệu ứng cắt ngang mặt nước ở 55% màn hình | `false` |
