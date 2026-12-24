### Họ và tên: Nguyễn Ngọc Duy Anh
### Lớp: HCM-KS26-CNTT1
#### Bảng hộp linh hoạt
|Hộp cha | Phần tử linh hoạt | Trục chính | Trục phụ | Thuộc tính đã đặt | Lý do|
|---|---|---|---|---|---|
|`.main-nav ul`| Các phần tử `li` (không phải phần tử `a`) | Ngang | Dọc | `display: flex;` `list-style: none;` `padding-left: 0;` `gap: 1rem;` `flex-wrap: wrap;` | Để cho các nút nằm cùng 1 hàng, màn hình hẹp thì xuống dòng. |
|`.quick-links` | Các phần tử `li` (không phải phần tử `a`) | Ngang | Dọc | `display: flex;` `list-style: none;` `padding-left: 0;` `gap: 1rem;` `flex-wrap: wrap;` | Để cho các nút nằm cùng 1 hàng, màn hình hẹp thì xuống dòng. |
|`.footer-links` | Các phần tử `li` (không phải phần tử `a`) | Ngang | Dọc | `display: flex;` `list-style: none;` `padding-left: 0;` `gap: 1rem;` `flex-wrap: wrap;` | Để cho các nút nằm cùng 1 hàng, màn hình hẹp thì xuống dòng. |
#### Bảng tự kiểm
|Điều cần kiểm|Công cụ|Kết quả|
|---|---|---|
|Ở 390px có phải cuộn ngang không?|Chế độ thiết bị 390 px ở trong Dev Tools|Không bị cuộn ngang|
|Ở 390px có phần tử nào vượt mép phải và mỗi nút không?|Chế độ thiết bị 390 px ở trong DevTools|Không có phần tử nào vượt mép phải và mỗi nút|
|Bấm Tab, thứ tự có đi đúng như mắt nhìn không?|Trong giao diện của web|Có, bấm Tab thứ tự đi đúng như mắt nhìn từ trái qua phải|
|Ở ba danh sách liên kết còn vùng đệm trái không?|Tab element.style trong DevTools|Các phần đệm trái ở ba danh sách liên kết đều không còn|