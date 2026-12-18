# Trả lời bài S05-N3

## Quy tắc 1: Tiêu đề

- **Bộ chọn:** `h1, h2`
- **Số phần tử khớp:** 4 phần tử (1 thẻ `h1` và 3 thẻ `h2`).
- **Giải thích:** Dùng bộ chọn nhóm để áp dụng cùng kiểu chữ cho cả `h1` và `h2`; không dùng bộ chọn rộng hơn như `*` hoặc `body` vì sẽ ảnh hưởng đến những phần tử khác trên trang.

## Quy tắc 2: Mốc giờ của lịch thi đấu

- **Bộ chọn:** `.schedule > li`
- **Số phần tử khớp:** 4 phần tử `li` cấp 1 bên trong danh sách có lớp `schedule`.
- **Giải thích:** Dùng bộ chọn con trực tiếp để chỉ chọn các mốc giờ của danh sách lịch; không dùng `li` hoặc `ul li` vì các bộ chọn đó còn khớp với những mục trong danh sách trận đấu, giải thưởng và lưu ý.

## Quy tắc 3: Các trận đấu trong lịch

- **Bộ chọn:** `.schedule > li > ul > li`
- **Số phần tử khớp:** 4 phần tử `li` cấp 2, gồm hai trận kéo co và hai lượt nhảy bao bố.
- **Giải thích:** Dùng chuỗi bộ chọn con trực tiếp để chỉ chọn các mục trận đấu nằm trong danh sách con của từng mốc giờ; không dùng `li li` hoặc `ul li` vì phạm vi rộng hơn và có thể tác động đến các danh sách khác.

## Kiểm tra kế thừa và độ ưu tiên

- Các mục cấp 1 nhận `font-weight: 700` và màu `#1b4f72`.
- Các mục cấp 2 được đặt rõ `font-weight: 400` và màu `#3d3d3d`, nên không kế thừa độ đậm và màu xanh từ mục cấp 1.
- Danh sách giải thưởng và lưu ý không bị chọn bởi hai bộ chọn `.schedule` nên giữ nguyên kiểu mặc định.
