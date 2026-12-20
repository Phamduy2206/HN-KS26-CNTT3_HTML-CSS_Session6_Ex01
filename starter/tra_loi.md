
## 1. Tệp phông thẻ Network tải về (lọc Font, tắt bộ nhớ đệm)
- index.html: 5 tệp gồm có :
+ "https://fonts.gstatic.com/s/lexend/v26/wlpwgwvFAVdoq2_v9aQU82RHaBBX.woff2"
+ "https://fonts.gstatic.com/s/lexend/v26/wlpwgwvFAVdoq2_v9KQU82RHaBBX.woff2"
+ "https://fonts.gstatic.com/s/literata/v40/or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J_7WTEKVt8m1ow.woff2"
+ "https://fonts.gstatic.com/s/lexend/v26/wlpwgwvFAVdoq2_v-6QU82RHaA.woff2"
+ "https://fonts.gstatic.com/s/literata/v40/or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J_HWTEKVt8k.woff2"
 và 
- dat-lich.html: 6 tệp gồm có :
+ "https://fonts.gstatic.com/s/literata/v40/or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J_HWTEKVt8k.woff2"
+ "https://fonts.gstatic.com/s/lexend/v26/wlpwgwvFAVdoq2_v-6QU82RHaA.woff2"
+ "https://fonts.gstatic.com/s/literata/v40/or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J_7WTEKVt8m1ow.woff2"
+ "https://fonts.gstatic.com/s/lexend/v26/wlpwgwvFAVdoq2_v9KQU82RHaBBX.woff2"
+ "https://fonts.gstatic.com/s/lexend/v26/wlpwgwvFAVdoq2_v9aQU82RHaBBX.woff2"
+ "https://fonts.gstatic.com/s/literata/v40/or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J__WTEKVt8m1ow.woff2"

## 2. Rendered Fonts (Computed)
| Phần tử | Rendered Fonts | Giải thích |
|---|---|---|
| h1 của hai trang (index.html, dat-lich.html) | Literata | Đúng theo yêu cầu (độ đậm 700) |
| Liên kết "Đặt lịch đo" | Lexend | Đúng theo yêu cầu (độ đậm 500) |
| Ô "Kiểu áo" (th trên index.html) | Lexend | Đúng theo yêu cầu (độ đậm 500) |
| Nhãn "Họ tên" (label trên dat-lich.html) | Lexend | Đúng theo yêu cầu (độ đậm 500) |
| Ô nhập "Họ tên" (input#ho-ten, không phải nhãn) | Lexend | Khác nhãn vì input, select, textarea và button không tự kế thừa font-family từ body theo mặc định của trình duyệt. |