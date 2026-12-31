# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 03
- **Họ tên:**Nguyễn Thế Huy
- **Lớp:**CNTT3
- **Link repository:**https://github.com/mrwe08/CNTT3_GDWeb_H01
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**https://share.gemini.google/p7HXhHebCPsm

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file meomap/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 1 / 2 thẻ mỗi hàng
- [x] .hero xếp dọc dưới 768px, cùng hàng từ 768px
- [x] Thẻ dọc dưới 768px, nằm ngang từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | @media (min-width: 768) (thiếu đơn vị) | Từ 768px trở lên, media query không khớp nên .hero, .hero-img, .card giữ nguyên layout mobile (column, width: 100%) | Đổi thành @media (min-width: 768px) |
| 2 | img { height: 300px; } (không có object-fit) | Mọi màn hình: ảnh bị kéo dãn/bóp méo tỉ lệ khi chiều rộng thay đổi | Thêm object-fit: cover; (hoặc contain) |
| 3 | .card { flex-basis: 50%; } (thiếu display: flex hoặc gap/tính toán) | Từ 1024px trở lên: flex-basis: 50% chỉ có tác dụng nếu .card là flex item (nếu là flex container thì không đổi), dễ tràn hoặc xếp lệch nếu thiếu flex-shrink / gap | Đảm bảo container có display: flex; flex-wrap: wrap; và dùng flex: 0 0 calc(50% - ...) nếu cần |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 390px | không |
| 768px | 1 | 768px | không |
| 1280px | 1 | 1280px | không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
