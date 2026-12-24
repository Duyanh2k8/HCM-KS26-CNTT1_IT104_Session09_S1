## S1. Ba hàng liên kết cho trang của câu lạc bộ cờ vây

- Mức: Sáng tạo (nâng cao, tùy chọn)
- Mức AI: AI-0
- Kiến thức: hộp linh hoạt và phần tử linh hoạt, trục chính, trục phụ, thuộc tính của cha và của con (Lesson 01)

**Bối cảnh.** Câu lạc bộ cờ vây Đá Trắng có ba danh sách liên kết cần nằm trên một hàng: điều hướng ở đầu trang, ba nút "đường dẫn nhanh" dưới lời chào và liên kết ở chân trang. Danh sách bốn cấp độ ở giữa trang thì phải giữ xếp dọc để đọc từ cấp thấp lên cao.

**Giao diện tham khảo.** Một cách làm đạt yêu cầu, bạn không cần làm giống; chép lại thiết kế trong ảnh không được tính là bài của bạn. Thanh trên cùng của ảnh là tên tab.

Ở điện thoại (390 px):

![Giao diện tham khảo S1, 390 px](mau/tham_khao_390.png)

Ở máy tính (1280 px):

![Giao diện tham khảo S1, 1280 px](mau/tham_khao_1280.png)

**Yêu cầu.** Tự thiết kế phần Flexbox cho `starter/index.html` (nội dung, màu, hộp có sẵn giữ nguyên). Trước khi viết mã, ghi kế hoạch vào `thiet_ke.md`. Ràng buộc tối thiểu:

- Ba danh sách liên kết là hộp linh hoạt đặt đúng phần tử cha; bỏ vùng đệm trái và dấu đầu dòng; ở 1280 px mỗi danh sách một hàng.
- Khoảng cách giữa hai liên kết đặt bằng `gap`, từ 0.5rem; không dùng lề.
- Ở 390 px không phần tử nào vượt mép phải và mỗi nút, mỗi liên kết nằm trọn trên một dòng chữ.
- Danh sách cấp độ giữ nguyên xếp dọc.

Tệp phát: `S1.zip` (link sẽ gắn trên LMS).

**Đầu vào.** `starter/index.html`, `starter/css/style.css`.

**Đầu ra.** `css/style.css` đã sửa và `thiet_ke.md` gồm: bảng hộp linh hoạt (hộp cha, phần tử linh hoạt, trục chính, trục phụ, thuộc tính đã đặt, lý do); bảng tự kiểm ít nhất 4 dòng. Ví dụ một dòng tự kiểm:

| Điều cần kiểm | Công cụ | Kết quả |
|---|---|---|
| Ba nút đường dẫn nhanh ở 390 px không bị gãy chữ | Chế độ thiết bị 390 px, xem số dòng chữ mỗi nút | Mỗi nút một dòng, ba nút nằm trên hai hàng |

**Cách chấm.** Tiêu chí ở cuối đề chung; giảng viên chạy thêm bộ kiểm không công bố.
