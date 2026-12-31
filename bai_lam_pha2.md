# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 02
- **Họ tên:*Hoàng Xuân Nam*
- **Lớp:*CNTT3*
- **Link repository:*https://github.com/namdday208-ops/HN_KS26_CNTT3_GDWeb_H01*
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):*gemini*
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:*https://share.gemini.google/xkaBaAftMgIl*

4.7. Responsive mobile-first

Chấm trực tiếp trên file luami/css/style.css.

[x] Ảnh co giãn (max-width: 100%, height: auto)

[x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng (< 768px: 1 thẻ, >= 768px: flex-basis: 48%, >= 1024px: flex-basis: 31%)

[x] Header xếp dọc dưới 768px (align-items: stretch), một hàng từ 768px

4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

(Lưu ý: Do chưa có nội dung file ai_goi_y.css, bạn hãy đối chiếu với file thực tế và điền đúng số dòng tương ứng)

Lỗi

Dòng mã gây lỗi

Hậu quả (ở bề rộng nào, thấy gì)

Cách sửa

1

(Ghi số dòng trong ai_goi_y.css)

(Ví dụ: Dưới 768px, header bị dồn ngang / tràn khung do chưa đổi flex-direction: column và align-items)

Đặt mặc định .header-inner là flex-direction: column; align-items: stretch; cho mobile, chỉ đổi sang row trong @media (min-width: 768px).

2

(Ghi số dòng trong ai_goi_y.css)

(Ví dụ: Ở màn hình điện thoại 320px–767px, ảnh bị méo hoặc tràn ngang khung chứa)

Thêm max-width: 100%; height: auto; cho thẻ img.

3

(Ghi số dòng trong ai_goi_y.css)

(Ví dụ: Sai thứ tự media query / dùng max-width ngược mobile-first khiến khối thẻ không hiển thị đúng 1/2/3 cột)

Sửa thành mobile-first: gốc 1 cột (100%), @media (min-width: 768px) đặt flex-basis: 48%, @media (min-width: 1024px) đặt flex-basis: 31%.

4.9. Kiểm chứng bằng DevTools

Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

Bề rộng

Số thẻ trên hàng đầu

Chiều rộng thẻ đầu tiên (px)

Trang có cuộn ngang không

390px

1

(Đo thực tế trong tab Computed, khoảng ~350–358px)

Không

768px

2

(Đo thực tế trong tab Computed, khoảng ~350–360px)

Không

1280px

3

(Đo thực tế trong tab Computed, khoảng ~360–390px)

Không

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:
