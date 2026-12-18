
## 1. Tệp phông thẻ Network tải về (lọc Font, tắt bộ nhớ đệm)
- index.html: 2 tệp —Lexend (bảng chữ vietnamese, phủ độ đậm 400–500) và Literata (bảng chữ vietnamese, phủ độ đậm 700) 
- dat-lich.html: 2 tệp — Lexend (bảng chữ vietnamese, phủ độ đậm 400–500) và Literata (bảng chữ vietnamese, phủ độ đậm 700) 

## 2. Rendered Fonts (Computed)
| Phần tử | Rendered Fonts | Giải thích |
|---|---|---|
| h1 của hai trang (index.html, dat-lich.html) | Literata | Đúng theo yêu cầu (độ đậm 700) |
| Liên kết "Đặt lịch đo" | Lexend | Đúng theo yêu cầu (độ đậm 500) |
| Ô "Kiểu áo" (th trên index.html) | Lexend | Đúng theo yêu cầu (độ đậm 500) |
| Nhãn "Họ tên" (label trên dat-lich.html) | Lexend | Đúng theo yêu cầu (độ đậm 500) |
| Ô nhập "Họ tên" (input#ho-ten, không phải nhãn) | Phông riêng của trình duyệt / hệ thống  | Khác nhãn vì input, select, textarea và button không tự kế thừa font-family từ body theo mặc định của trình duyệt. |