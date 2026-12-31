# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 07
- **Họ tên:** Nguyễn Hồng Quân
- **Lớp:** CNTT2
- **Link repository:** https://github.com/hcuanne/HN-K26-CNTT2_GDWeb_H01
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** ChatGPT
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://chatgpt.com/share/e/6b35c2d0-3fd4-83ec-8b2c-42bd378c7266

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file tochanh/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [x] .hero xếp dọc dưới 768px, cùng hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | Dòng 3–4: `width: 100%; height: 300px;` | Mọi kích thước, ví dụ 390px: ảnh bị ép cao 300px, sai tỷ lệ gốc. | `max-width: 100%; height: auto;` |
| 2 | Dòng 17: `flex-basis: 33.33%;` | Từ 1024px, nếu quy tắc này thắng, ba thẻ chiếm gần 100% chưa tính gap nên thẻ thứ ba xuống hàng. | `flex-basis: 31%;` |
| 3 | Dòng 15 và 21, cùng dòng 31: `flex-basis: 48%;` | Từ 1024px, cả hai media query khớp; quy tắc 768px nằm sau ghi đè quy tắc 1024px, chỉ còn 2 thẻ/hàng. | Đặt media query 768px trước 1024px. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 351 | Không |
| 768px | 2 | 331.77 | Không |
| 1280px | 3 | 357.11 | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Số thẻ đúng yêu cầu tại cả ba mốc. Đo bằng Chromium/Playwright với HTML, CSS và ảnh gốc được nạp trực tiếp vào trang kiểm thử do môi trường chặn truy cập file và localhost; chiều rộng lấy bằng getBoundingClientRect(), gồm padding và viền. Kiểm tra từng bề rộng nguyên từ 320 đến 1400px trên cả hai trang không thấy cuộn ngang. Pha 1 gốc chưa hoàn thành; chỉ bổ sung nền tảng cần thiết cho responsive, chưa hoàn thiện bảng và biểu mẫu Pha 1.
