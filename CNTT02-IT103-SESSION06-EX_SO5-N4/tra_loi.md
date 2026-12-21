# Báo cáo kiểm tra phông chữ — Tiệm may áo dài Lụa Mây

---

## 1. Số tệp phông tải về ở thẻ Network (lọc Font, tắt bộ nhớ đệm)

Cả hai trang `index.html` và `dat-lich.html` đều khai báo cùng một bộ Google Fonts:
- `Lexend:wght@400;500`
- `Literata:wght@700`

### 1.1. Trang `index.html` (Bảng giá may)
- **Số tệp phông tải về (mẫu tham chiếu — điền số đo thực tế):** `4` tệp (có thể thay đổi theo cập nhật Google Fonts)
- **Danh sách tệp (điền/đối chiếu theo DevTools Network):**
  - `Lexend` (subset `vietnamese`, weights `400;500` — ví dụ: `...-vietnamese.woff2`)
  - `Lexend` (subset `latin-ext` hoặc `latin`, nếu trang có ký tự khớp)
  - `Literata` (subset `vietnamese`, weight `700` — ví dụ: `...-vietnamese.woff2`)
  - `Literata` (subset `latin`, nếu có)

### 1.2. Trang `dat-lich.html` (Đặt lịch đo)
- **Số tệp phông tải về (mẫu tham chiếu — điền số đo thực tế):** `4` tệp (có thể thay đổi theo cập nhật Google Fonts)
- **Danh sách tệp (điền/đối chiếu theo DevTools Network):**
  - `Lexend` (subset `vietnamese`, weights `400;500` — ví dụ: `...-vietnamese.woff2`)
  - `Literata` (subset `vietnamese`, weight `700` — ví dụ: `...-vietnamese.woff2`)
  - *(Đối chiếu thêm các tệp `.woff2` thực tế xuất hiện trong tab Network của bạn)*

### Vì sao số tệp không bằng số độ đậm?
- Google Fonts chia mỗi phông thành nhiều tệp theo **bảng chữ (unicode-range / subset)** như `latin`, `latin-ext`, `vietnamese`... và trình duyệt chỉ tải các bảng chữ mà nội dung trang thực sự dùng.
- **Lexend** và **Literata** có thể gộp/phủ nhiều độ đậm trong cùng một tệp (variable font hoặc cách đóng gói của Google Fonts), nên số tệp tải về **không nhất thiết bằng** tổng số `wght` khai báo (`400`, `500`, `700`).
- Số tệp bạn đo được có thể đổi khi Google cập nhật.

---

## 2. Rendered Fonts (DevTools → Elements / Computed hoặc Font Editor)

| Phần tử / Khu vực | Bộ chọn / Vị trí | Phông kỳ vọng (CSS) | Rendered Fonts (đối chiếu thực tế) | Ghi chú |
| :--- | :--- | :--- | :--- | :--- |
| Tên tiệm | `.site-name` (`Lụa Mây`) | `"Literata", Georgia, serif` (700) | `Literata` *(kiểm tra thực tế)* | Kế thừa `font-weight: 700` từ `h1, h2, .site-name` |
| Tiêu đề chính | `h1` | `"Literata", Georgia, serif` (700) | `Literata` *(kiểm tra thực tế)* | — |
| Tiêu đề phụ | `h2` (`index.html`) | `"Literata", Georgia, serif` (700) | `Literata` *(kiểm tra thực tế)* | — |
| Liên kết điều hướng | `nav a` | Kế thừa `Lexend` (500) | `Lexend` *(kiểm tra thực tế)* | `text-decoration: none` |
| Tiêu đề bảng | `th` (`index.html`) | Kế thừa `Lexend` (500) | `Lexend` *(kiểm tra thực tế)* | `text-align: left` |
| Giá may | `.price` (`index.html`) | Kế thừa `Lexend` (500) | `Lexend` *(kiểm tra thực tế)* | `color: #8a4b08` |
| Nhãn "Họ tên" | `label[for="ho-ten"]` | Kế thừa `Lexend` (500) | `Lexend` *(kiểm tra thực tế)* | — |
| **Ô nhập "Họ tên" (không phải nhãn)** | `input#ho-ten` | *(Không khai báo riêng trong CSS)* | **Phông hệ thống / UA default** (ví dụ: `Arial` / `Segoe UI` / sans-serif mặc định của trình duyệt — **cần ghi phông đo được thực tế**) | **Vì sao khác nhãn:** Trong `css/style.css`, `input` không được gán `font-family: inherit`, nên nhiều trình duyệt dùng phông mặc định riêng cho điều khiển form (hoặc khác `label` nếu UA stylesheet ghi đè). |
| Chân trang | `footer`, `footer p` | Kế thừa `Lexend` (14px) | `Lexend` *(kiểm tra thực tế)* | `text-align: center` |
