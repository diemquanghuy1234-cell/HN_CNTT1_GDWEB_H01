# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 12
- **Họ tên:** Diêm Quang Huy
- **Lớp:** CNTT1
- **Link repository:** (dán link GitHub của bạn vào đây)
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** (dán link Share cuộc trò chuyện này vào đây)

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file banhxe/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [x] Cột bên xếp dưới/trên nội dung dưới 1024px, cùng hàng từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | Dòng 2–5 (`img { width: 100%; height: 300px; }`) | Ở mọi bề rộng màn hình (rõ nhất khi thẻ hẹp hơn hoặc rộng hơn tỉ lệ gốc 3:2), ảnh bị ép cao 300px nên bị kéo giãn/méo hình. | Thay `height: 300px;` bằng `max-width: 100%; height: auto;` (hoặc thêm `object-fit: cover;`). |
| 2 | Dòng 15–33 (`@media (min-width: 1024px)` đặt trước `@media (min-width: 768px)`) | Ở bề rộng từ 1024px trở lên (ví dụ 1280px), `flex-basis: 48%` viết sau ghi đè `flex-basis: 33.33%`, nên chỉ hiện 2 thẻ/hàng thay vì 3 thẻ/hàng. | Đảo thứ tự: đặt `@media (min-width: 768px)` trước `@media (min-width: 1024px)`. |
| 3 | Dòng 24–26 (`.card { flex-basis: 33.33%; }`) | Ở bề rộng từ 1024px trở lên (ví dụ 1280px), khi có `gap: 1rem` thì 3 thẻ + 2 khoảng trống vượt quá 100% nên thẻ thứ 3 bị rớt dòng (còn 2 thẻ/hàng). | Dùng `flex-basis: calc((100% - 2rem) / 3);` để trừ đi phần `gap`. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 358px | Không |
| 768px | 2 | 360px | Không |
| 1280px | 3 | 291px | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Tất cả số đo đều khớp với yêu cầu Mục 4.7.