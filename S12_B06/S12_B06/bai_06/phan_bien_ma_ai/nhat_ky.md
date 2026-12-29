# Nhật ký giữ – sửa – loại bỏ: Mũ Xinh Đi Học

Họ tên:Bùi Nhật Minh  
Lớp: CNTT04

|Đoạn mã (tệp, dòng)|Quyết định|Lý do|Bằng chứng|
|-|-|-|-|
|css/style.css, dòng 28–31, img|Giữ|Giới hạn ảnh theo hộp chứa và giữ tỷ lệ|Edge ở 390 px đo ảnh khoảng 333 × 250 px, gần tỷ lệ 4:3. Script báo ảnh co giãn đạt|
|css/style.css, dòng 103–107, .product-grid|Giữ|Flexbox có xuống dòng và gap 16 px|Edge ở 390 px có 1 thẻ mỗi hàng, 768 px có 2, 1024 và 1280 px có 3|
|css/style.css, dòng 5–21 và 63–80|Giữ|Màu nền, chữ và menu theo bảng thiết kế|Tỷ lệ màu xanh #2e6b3f trên #eaf3ec tính được khoảng 5,63:1. Styles cho thấy h2 dùng màu #2e6b3f|
|index.html, dòng 15 bản gốc; css/style.css, dòng 50–61|Loại bỏ và sửa|Bỏ nút Menu type="button" không có chức năng mở menu khi không dùng JavaScript. Hiện bốn liên kết trên điện thoại. Giữ nút Lọc type="submit" trong biểu mẫu|Trước sửa nav có display: none ở 390 px. Sau sửa nav là block, ul xếp cột. Script đạt 43/43|
|css/style.css, dòng 129–141|Sửa|Tăng vùng chạm Thêm vào giỏ|Ở 390 px, chiều cao trước sửa khoảng 30 px, sau sửa khoảng 46 px|
|css/style.css, dòng 93–98 và 201–213|Sửa|Chỉ hiện khung lọc từ 1024 px|Styles ở 1024 px cho thấy @media (min-width: 1024px) đặt display: block. Computed ở 768 và 1023 px là none, ở 1024 px là block|
|css/style.css, dòng 109–116|Sửa|Cho phép thẻ co theo phần không gian được chia trong flex|Edge đo 390 px có 1 thẻ mỗi hàng, 768 px có 2 và 1024 px có 3. Bề rộng cuộn lần lượt là 390, 768 và 1024 px|
|css/style.css, dòng 219–222|Sửa|Cho mục sản phẩm co trong phần còn lại cạnh khung lọc|Ở 1024 px, khung lọc hiện, lưới có 3 thẻ mỗi hàng và scrollWidth bằng 1024 px|
|css/style.css, dòng 150–157|Sửa|Giữ ba cột chân trang và cho cột co từ cơ sở 200 px|Edge đo ở 320 px ba cột đều khoảng 80 px, scrollWidth bằng 320 px. Ở 1400 px mỗi cột khoảng 440 px|
|index.html, dòng 5–10|Giữ|Giữ viewport, phông Nunito Sans và CSS ngoài|Script báo viewport, liên kết CSS và phông web đạt|
|css/style.css, dòng 187–204|Giữ|Giữ mốc 1024 px để chuyển đầu trang và menu sang hàng ngang|Ở 1023 px, header và menu còn xếp dọc. Ở 1024 px, cả hai chuyển sang hàng ngang|

## Công cụ nào thấy vấn đề nào

|Vấn đề|Script|W3C|DevTools|So với yêu cầu|
|-|-|-|-|-|
|Menu ẩn ở 390 px|Không phát hiện nav ẩn trong mã ban đầu|Chưa kiểm được|Có, computed display: none|Có, menu phải luôn hiện|
|Vùng chạm Thêm vào giỏ thấp|Không|Chưa kiểm được|Có, khoảng 30 px trước sửa|Có, cần ít nhất 44 px|
|Khung lọc hiện từ 768 px trong mã cũ|Không|Chưa kiểm được|Có, đối chiếu Styles với quy tắc cũ và đo lại sau sửa|Có, chỉ hiện từ 1024 px|
|Chân trang xuống thành một cột ở 320 px trong mã cũ|Không|Chưa kiểm được|Có, sau sửa đo ba cột khoảng 80 px|Có, thiết kế yêu cầu ba cột|
|Bố cục theo các mốc|Chỉ kiểm quy tắc chung|Chưa kiểm được|Có, đo số thẻ, chiều rộng cuộn và kiểu tính toán|Có, so từng dòng bản thiết kế|

Không vào được trình kiểm W3C HTML và CSS. Cả hai chuyển tới trang thông báo dịch vụ tạm ngừng. Chưa gửi được tệp nên chưa xác nhận 0 lỗi, 0 cảnh báo bằng W3C. Script sau sửa báo 43/43 mục đạt.

## Kiểm tra bố cục

|Bề rộng|Kết quả đo trong Edge|
|-|-|
|320 px|scrollWidth 320 px, 1 thẻ mỗi hàng, 3 cột chân trang|
|390 px|scrollWidth 390 px, 1 thẻ mỗi hàng, vùng chạm menu và nút khoảng 46 px cao|
|767 px|scrollWidth 767 px, 1 thẻ mỗi hàng, khung lọc ẩn|
|768 px|scrollWidth 768 px, 2 thẻ mỗi hàng, khung lọc ẩn|
|1023 px|scrollWidth 1023 px, 2 thẻ mỗi hàng, đầu trang xếp dọc|
|1024 px|scrollWidth 1024 px, 3 thẻ mỗi hàng, khung lọc hiện|
|1280 px|scrollWidth 1280 px, 3 thẻ mỗi hàng|
|1400 px|scrollWidth 1400 px, 3 thẻ mỗi hàng|

## Việc dùng AI

* Giữ đề xuất hiển thị menu bằng flex theo cột trên điện thoại, dùng media query từ 1024 px cho khung lọc. Đã đối chiếu bằng script, Styles, Computed và số đo trong Edge.



