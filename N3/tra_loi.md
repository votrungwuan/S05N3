# Trả lời CSS

| Quy tắc | Bộ chọn | Số phần tử khớp | Vì sao không dùng bộ chọn rộng hơn |
|---|---|---:|---|
| Phông và màu tiêu đề | `h1, h2` | 4 | Nhóm đúng h1/h2 theo đề; không dùng `header *` hay `*` để tránh đổi các phần tử ngoài tiêu đề. |
| Mốc giờ cấp 1 | `.schedule > li` | 4 | Con trực tiếp của `.schedule` chỉ lấy các mốc giờ, không ảnh hưởng danh sách giải thưởng, lưu ý hoặc các trận. |
| Trận cấp 2 | `.schedule > li > ul > li` | 4 | Chỉ lấy mục con trực tiếp của danh sách con nằm trong mục cấp 1; không dùng `li`/`ul li` vì nó sẽ đổi các danh sách khác. |
