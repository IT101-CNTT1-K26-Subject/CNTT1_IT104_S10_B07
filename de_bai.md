# S10-B07 [Giỏi] Giá cùng nhãn tình trạng một hàng và dòng cuối chân trang cho Ô Mưa Phùn

- Mức độ: Giỏi (GOOD) · Thời gian dự kiến: 45 phút, chia 2 lượt · Mức AI: AI-0 (tự làm, không nhờ AI viết mã, không nhờ AI tìm lỗi)
- Kiến thức: thêm phần tử HTML có lớp; hộp linh hoạt `justify-content: space-between`, `align-items: center`; bộ chọn hậu duệ; liên kết trong trang tới một `id` (Session 03; Session 05 Lesson 03; Session 09 Lesson 01, 02, 03)

Tệp phát: `S10_B07.zip`, giải nén rồi mở thư mục `S10_B07/bai_07` (link tải gắn trên LMS)

## 1. Bối cảnh

Ô Mưa Phùn là cửa hàng trực tuyến nhỏ bán ô, áo mưa và đồ đi mưa cho sinh viên ở ký túc xá. Trang chủ đã hoàn chỉnh: phần đầu trang, lưới tám sản phẩm, chân trang bốn cột. Chủ cửa hàng muốn thêm hai chi tiết: mỗi thẻ có nhãn tình trạng hàng nằm cùng hàng với giá, và cuối chân trang có liên kết "Về đầu trang". Cửa hàng và mọi tên trong bài là hư cấu.

## 2. Bạn nhận được

- `starter/index.html`: trang đủ nội dung và tên lớp, đã nhúng phông và nối `css/style.css`.
- `starter/css/style.css`: đã có toàn bộ kiểu của trang (bộ nhận diện, phần đầu trang, thẻ, lưới, chân trang). Giữ nguyên, viết thêm.
- `starter/images/`: 8 ảnh sản phẩm.
- `ban_giao_thiet_ke/thiet_ke.md`: bản bàn giao; bài này dùng mục 5 "Phần Nâng cao". Chỉ đọc.
- `kiem_tra.py`: script tự kiểm (cần thư mục `cong_cu` nằm cạnh `bai_07`).
- `mau/nang_cao_390.png`, `mau/nang_cao_1280.png`: ảnh mẫu kết quả.

## 3. Việc cần làm

**Chia lượt làm.** Bài dài nên làm thành 2 lượt, mỗi lượt không quá 30 phút; xong lượt nào lưu lại lượt đó, nghỉ rồi làm tiếp.

| Lượt | Phút | Làm | Dừng được khi |
|---|---|---|---|
| 1 | 25 | Bước 1, 3: giá và nhãn tình trạng trong tám thẻ | Giá sát trái, nhãn sát phải trong mọi thẻ |
| 2 | 20 | Bước 2, 4: dòng cuối chân trang, tự kiểm | `python kiem_tra.py nang-cao` đạt hết |

Mục tiêu: trong mỗi thẻ, giá sát trái, nhãn tình trạng sát phải, cùng một hàng; cuối chân trang là một dòng có câu bản quyền bên trái, liên kết "Về đầu trang" bên phải.

1. Trong mỗi thẻ của `index.html`, bọc đoạn giá bằng một `div` mang lớp `product-meta`, thêm sau giá một đoạn văn mang lớp `stock`: "Còn hàng" cho sáu thẻ, "Còn 3 bộ" cho Bộ áo quần mưa, "Sắp về" cho Túi chống nước điện thoại.
2. Thêm `id="dau-trang"` cho `header`. Ở chân trang, bọc đoạn bản quyền bằng một `div` mang lớp `footer-bottom`, thêm sau nó liên kết "Về đầu trang" (lớp `back-to-top`, địa chỉ `#dau-trang`).
3. Viết các quy tắc `.product-meta`, `.stock` theo mục 5 của `thiet_ke.md`, kèm bộ chọn hậu duệ `.product-meta .product-price` bỏ lề của giá chỉ ở vị trí mới.
4. Viết các quy tắc `.footer-bottom`, `.back-to-top` theo mục 5, kèm bộ chọn hậu duệ `.footer-bottom .copyright` bỏ lề của câu bản quyền chỉ ở vị trí mới.

## 4. Kết quả mong đợi

- Ở mọi bề rộng, giá và nhãn tình trạng cùng hàng, cùng tâm theo chiều dọc.
- Dòng cuối chân trang ở 1280 px có câu bản quyền sát trái, "Về đầu trang" sát phải; bấm "Về đầu trang" thì trang cuộn lên phần đầu.
- `python kiem_tra.py nang-cao` báo mọi mục đạt.

Ở điện thoại (390 px):

![Giao diện mẫu, 390 px](mau/nang_cao_390.png)

Ở máy tính (1280 px):

![Giao diện mẫu, 1280 px](mau/nang_cao_1280.png)

## 5. Tự kiểm trước khi nộp

1. Chạy `python kiem_tra.py nang-cao`. Lệnh này kiểm cả phần trang đã có và phần mới.
2. Trình kiểm W3C cho `index.html` (`https://validator.w3.org/nu/`, "file upload") và trình kiểm CSS cho `css/style.css` (`https://jigsaw.w3.org/css-validator/`, "by file upload"): không lỗi.
3. Chế độ thiết bị ở 390, 768, 1280 px: nhãn tình trạng không rơi ra ngoài thẻ, không cuộn ngang.

Cách mở Terminal để chạy script:

1. VS Code: File > Open Folder, chọn thư mục `bai_07`.
2. Chọn Terminal > New Terminal.
3. Gõ lệnh rồi Enter. Windows báo không có `python` thì thử `py kiem_tra.py nang-cao`; macOS thử `python3 kiem_tra.py nang-cao`.

Lỗi thường gặp:

- Đẩy "Về đầu trang" sang phải bằng `margin-left: auto` thay cho `justify-content: space-between`: trông giống, nhưng bản vẽ ghi cách xếp của hộp cha, và hai khối không còn cùng một cơ chế với các hàng khác của trang.
- Viết `.product-price { margin: 0; }` thay cho bộ chọn hậu duệ: đổi lề của giá ở mọi chỗ, không chỉ trong hàng mới.

## 6. Nộp bài

Đẩy thư mục bài lên kho GitHub tên `[Tên lớp]_IT104_S10_B07` (ví dụ `CNTT1_IT104_S10_B07`). Ở gốc kho có thư mục `starter` gồm `index.html`, `css/style.css`, `images/`. Dán link kho vào ô nộp bài trên LMS. Mở kho công khai hoặc cấp quyền xem cho giảng viên.
