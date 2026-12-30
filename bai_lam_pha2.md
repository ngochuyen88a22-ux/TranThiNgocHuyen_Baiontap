# BÀI LÀM PHA 2 – HACKATHON 01 (ĐỀ ÔN TẬP)

- **Mã đề:** Ôn tập
- **Họ tên:** Trần Thị Ngọc Huyền
- **Lớp:** D26TXCN02-N / N26DTCN012 (PTIT – Rikkeisoft)
- **Link repository:** 
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**
  *(Dán link Share cuộc trò chuyện Gemini tại đây trước khi nộp)*

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file cinesao/css/style.css.

- [x] Ảnh co giãn
- [x] Thẻ phim 1 / 2 / 3 mỗi hàng
- [x] Header, hero, chân trang xếp dọc dưới 768px
- [x] Sidebar dưới nội dung dưới 1024px, bên phải từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | Cuối khối @media (min-width: 1024px) thiếu dấu `}` đóng (sau .movie-card { flex-basis: 33.33%; }) | Media query không đóng hợp lệ, dễ làm hỏng CSS | Thêm `}` đóng khối @media (min-width: 1024px) |
| 2 | .movie-card { flex-basis: 33.33%; } trong @media (min-width: 1024px) | Từ 1024px trở lên : kết hợp gap: 1.5rem trên .movie-list dễ làm thẻ phim tràn khung, sai tỉ lệ đề | Đổi thành flex-basis: 30%; |
| 3 | Thiếu quy tắc mobile-first ở gốc cho .hero-img, .layout, .sidebar (chưa đặt align-items: stretch, width: 100%, position: static) | Ở 390px và 768px: .layout còn giữ align-items: flex-start nên sidebar không giãn hết khung; ảnh chưa đổi trạng thái rõ ràng dưới 1024px | Đặt .hero-img { width: 100%; }, .layout { flex-direction: column; align-items: stretch; }, .sidebar { position: static; width: 100%; } ở gốc và khôi phục position: sticky; top: 5.5rem; từ 1024px |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ phim trên hàng đầu | Chiều rộng thẻ phim đầu tiên (px) | Sidebar nằm bên phải hay bên dưới | Trang có cuộn ngang không |
|---|---|---|---|---|
| 390px | 1 | 351 px | Bên dưới | Không |
| 768px | 2 | 331.77 px | Bên dưới | Không |
| 1280px | 3 | 246 px | Bên phải | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Nếu ở 768px hoặc 1280px thẻ phim rớt hàng dù đã đặt `flex-basis: 48%` / `30%`, nguyên nhân là do `gap: 1.5rem` cộng dồn vượt bề ngang khung flex; cần đối chiếu lại số `width` thực tế trong Computed sau khi chạy Live Server.