# MinsunTVOs-Scenes

Kho cảnh nền đa lớp công khai cho **MinsunTVOs** — tối ưu riêng cho máy chiếu `1280 × 720 px` (`988 MB RAM`), tải trực tiếp vào RAM và **không lưu trữ lên bộ nhớ trong**.

---

## 1. Cấu trúc thư mục

```text
MinsunTVOs-Scenes/
├── README.md
├── scenes.json                 # Danh mục toàn bộ cảnh & thông số tọa độ
├── template/
│   └── template_1280x720.svg   # Khung canh chỉnh chuẩn 1280×720 (mở trên Figma / Photoshop / Canva)
└── scenes/
    ├── night/                  # Cảnh đa lớp (có cả bg + fg)
    │   ├── bg.webp
    │   └── fg.webp
    └── my_single_wall/         # Cảnh ảnh đơn (chỉ cần 1 file bg)
        └── bg.webp
```

---

## 2. Quy chuẩn định dạng, kích thước & dung lượng

| Thành phần | Kích thước chuẩn | Định dạng khuyên dùng | Kênh trong suốt | Dung lượng mục tiêu |
| :--- | :--- | :--- | :--- | :--- |
| **Ảnh nền (`bg`)** | **`1280 × 720 px`** (`16:9`) | `.webp` *(hoặc `.jpg`)* | Không | **80 – 180 KB** |
| **Ảnh tiền cảnh (`fg`)** | **`1280 × 720 px`** *(hoặc `960 × 540 px`)* | `.webp` *(hoặc `.png`)* | **Bắt buộc có (Alpha)** | **80 – 200 KB** |

> **Lưu ý:** Giữ tổng dung lượng 1 bộ cảnh (`bg + fg`) dưới **~350 KB** để máy chiếu tải trong `< 0.3 giây` và không gây giật khi chuyển cảnh.

---

## 3. Hướng dẫn thiết kế & xuất ảnh theo Template

Mở file [`template/template_1280x720.svg`](template/template_1280x720.svg) trong **Figma**, **Photoshop** hoặc **Canva**:

1. **Tạo khung vẽ (Canvas):** `1280 × 720 px`.
2. **Canh bố cục theo 4 vùng hướng dẫn trên Template:**
   * **Vùng Ngày & Thời tiết (`y ≈ 56 px`):** Tránh để chi tiết quá sáng/rối ngay sát mép trên.
   * **Vùng Đồng hồ kính (`y: 83 → 320 px`):** Khu vực hiển thị con số đồng hồ lớn (`9:41`).
   * **Vùng Cắt tiền cảnh (`y: 220 → 480 px`):** Đặt phần đỉnh núi, tán cây, mái nhà... nằm trong khoảng này để **cắt ngang qua nửa dưới đồng hồ** đẹp nhất.
   * **Vùng Dock (`y: 565 → 700 px`):** Thanh ứng dụng Liquid Glass nằm ở đây, không đặt chi tiết quan trọng ở 150 px cuối màn hình.
3. **Cách xuất file:**
   * **Trường hợp 1 — Ảnh đa lớp (`bg + fg`):**
     * Ẩn lớp template, xuất toàn bộ nền thành **`bg.webp`** (hoặc `.jpg`, chất lượng `80–85%`).
     * Ẩn lớp nền + template, chỉ giữ phần chủ thể cần đè lên đồng hồ (nền xung quanh trong suốt), xuất thành **`fg.webp`** (hoặc `.png`).
   * **Trường hợp 2 — Ảnh đơn (không cần cắt đồng hồ):**
     * Chỉ cần xuất 1 file **`bg.webp`** (hoặc `.jpg`), trong `scenes.json` đặt `"fg": null`.
4. **Quy tắc đặt tên:**
   * Tên thư mục và `id` dùng chữ thường không dấu, không khoảng trắng (dùng `_` hoặc `-`), ví dụ: `scenes/da_lat_pine/bg.webp`.

---

## 4. Khai báo trong `scenes.json`

Mở `scenes.json` và thêm một mục mới vào mảng `"scenes"`:

### Mẫu A: Cảnh đa lớp (có ảnh tách nền `fg`)
```json
{
  "id": "mountain_sunset",
  "name": "Hoàng hôn đỉnh núi",
  "bg": "scenes/mountain_sunset/bg.webp",
  "fg": "scenes/mountain_sunset/fg.webp",
  "clockTopU": 62,
  "clockSizeU": 178,
  "clockLeftU": 0,
  "dateTopU": 42,
  "darkClock": false
}
```

### Mẫu B: Cảnh ảnh đơn (chỉ có 1 ảnh, không có `fg`)
```json
{
  "id": "minimal_blue",
  "name": "Minimal Blue",
  "bg": "scenes/minimal_blue/bg.webp",
  "fg": null,
  "clockTopU": 62,
  "clockSizeU": 178,
  "clockLeftU": 0,
  "dateTopU": 42,
  "darkClock": false
}
```

### Mẫu C: Cảnh cắt ngang mặt nước (Waterline)
```json
{
  "id": "lake_mirror",
  "name": "Mặt hồ phản chiếu",
  "bg": "scenes/lake_mirror/bg.webp",
  "fg": null,
  "waterSplit": true,
  "clockTopU": 134,
  "clockSizeU": 210,
  "clockLeftU": 0,
  "dateTopU": 108,
  "darkClock": false
}
```

---

## 5. Bảng thông số tọa độ (`u`) trong `scenes.json`

Launcher dùng hệ lưới `960 × 540` đơn vị (`u`). Khi thiết kế trên ảnh `1280 × 720 px`, quy đổi theo công thức: **`u = px × 0.75`** (ví dụ `100 px` = `75u`).

| Trường | Ý nghĩa | Giá trị gợi ý |
| :--- | :--- | :--- |
| `id` | Mã định danh duy nhất (không dấu, không trùng) | `"night_peak"` |
| `name` | Tên hiển thị mô tả cảnh | `"Đỉnh núi đêm"` |
| `bg` | Đường dẫn tới ảnh nền (bắt buộc) | `"scenes/night_peak/bg.webp"` |
| `fg` | Đường dẫn tới ảnh tiền cảnh tách nền (hoặc `null`) | `"scenes/night_peak/fg.webp"` |
| `clockTopU` | Khoảng cách từ mép trên tới đỉnh đồng hồ | `62` (`~83 px`) |
| `clockSizeU` | Kích thước đồng hồ | `178` (`~237 px`) |
| `clockLeftU` | `0` = căn giữa; `> 0` = căn trái từ `x = clockLeftU` | `0` |
| `dateTopU` | Vị trí dòng Ngày & Thời tiết | `42` (`~56 px`) |
| `darkClock` | `true` nếu ảnh nền rất sáng; `false` cho nền tối/trung tính | `false` |
| `waterSplit` | `true` để bật hiệu ứng cắt ngang mặt nước tại `55%` màn hình | `false` |

---

## 6. Cách cập nhật lên máy chiếu
1. Push ảnh mới và file `scenes.json` lên nhánh `main` của repo này.
2. Máy chiếu sẽ tự động cập nhật theo chu kỳ bạn đã chọn trong **Cài đặt → Giao diện và cảnh → Kho cảnh Online (0 lưu trữ)** (`5 phút`, `15 phút`, `30 phút`, hoặc `Mỗi ngày 1 cảnh`), hoặc bấm **Đổi cảnh Online ngay** để xem tức thì.
