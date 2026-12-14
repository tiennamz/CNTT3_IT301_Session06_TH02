# Phân tích và thiết kế: sơ đồ ghế CGV

## 1. Biểu diễn dữ liệu

Phòng chiếu được biểu diễn bằng list hai chiều hall. Mỗi hàng là một list riêng; mỗi phần tử là "." nếu ghế còn trống hoặc "X" nếu ghế đã được đặt. Hàng được đánh số từ A, cột được đánh số từ 1. Vì vậy, ghế C5 nằm tại hall[2][4].

Phòng mẫu có 5 hàng và 10 ghế mỗi hàng. Sáu ghế A3, A4, C5, C6, C7 và E1 đã được đặt, nên có 44 ghế trống trên tổng số 50 ghế.

## 2. Input / Output

| Chức năng | Input | Output khi thành công | Trường hợp lỗi |
|---|---|---|---|
| Tạo phòng | Số hàng rows từ 1 đến 26; số ghế mỗi hàng cols từ 1 đến 30 | Phòng gồm rows hàng độc lập, mỗi ghế ban đầu là "." | Nếu một kích thước không phải số nguyên hoặc nằm ngoài giới hạn: Kích thước phòng không hợp lệ |
| Xem sơ đồ | Không có | In sơ đồ từng hàng, dòng màn hình và số ghế trống trên tổng số ghế | Không có |
| Đọc tên ghế | Chuỗi tên ghế, ví dụ C5 hoặc c5 | Cặp chỉ số hàng và ghế tính từ 0; ví dụ C5 cho (2, 4) | Sai định dạng như 5B, CC5, chuỗi rỗng: Ghế không hợp lệ. Hàng hoặc số ghế ngoài phòng như F1, A11, A0: Ghế ngoài phòng chiếu |
| Đặt ghế | Tên ghế | Đánh dấu ghế là "X" và trả về tên chuẩn hóa, ví dụ a5 thành A5 | Ghế đã đặt: Ghế <ghế> đã có người đặt; tên ghế sai dùng lỗi của chức năng đọc tên ghế |
| Hủy ghế | Tên ghế | Đánh dấu ghế là "." và trả về tên chuẩn hóa | Ghế đang trống: Ghế <ghế> chưa được đặt; tên ghế sai dùng lỗi của chức năng đọc tên ghế |
| Đếm ghế trống | Phòng hiện tại | Cặp (số ghế trống, tổng số ghế) | Không có |
| Tìm ghế liền nhau | Số nguyên k từ 1 đến số ghế mỗi hàng | Cặp tên ghế đầu và cuối của khối trống đầu tiên, ưu tiên hàng trước rồi từ trái sang phải | Không có khối phù hợp: None. CLI báo Không còn đủ ghế liền nhau. |
| Menu đặt, hủy, tìm | Lựa chọn menu; chức năng đặt/hủy nhận thêm tên ghế; chức năng tìm nhận thêm số người | In thông báo thao tác thành công hoặc gợi ý ghế | Đầu vào tên ghế sai in Lỗi: <thông báo lỗi>. Số người không phải số nguyên trong khoảng 1 đến 10 in Lỗi: Số người phải là số nguyên từ 1 đến 10 |
| Menu không hợp lệ | Lựa chọn khác 1–5 | Tiếp tục vòng lặp và hiện menu lại | In Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |
| Thoát | Lựa chọn 5 | In Chúc quý khách xem phim vui vẻ! rồi kết thúc chương trình | Không có |

## 3. Luồng chương trình

1. Tạo phòng mẫu độc lập và đánh dấu sáu ghế đã đặt.
2. Hiện menu, đọc lựa chọn và xử lý một chức năng.
3. Với lựa chọn xem sơ đồ, in sơ đồ và đếm ghế trống.
4. Với lựa chọn đặt hoặc hủy, đọc tên ghế, gọi hàm nghiệp vụ tương ứng; nếu có ValueError, in thông báo lỗi và tiếp tục.
5. Với lựa chọn tìm, kiểm tra số người nằm trong khoảng hợp lệ rồi tìm khối ghế trống. In gợi ý nếu tìm thấy, nếu không thì in thông báo không đủ ghế liền nhau.
6. Nếu lựa chọn không thuộc 1–5, in thông báo lựa chọn không hợp lệ rồi hiện menu lại.
7. Chỉ kết thúc vòng lặp khi người dùng chọn 5.

## 4. Sơ đồ tham chiếu và kiểm chứng bằng is

### Cách tạo sai: nhân list

Với biểu thức [["."] * 3] * 2, phép nhân ngoài sao chép tham chiếu đến cùng một list hàng:

    hall ──> hàng 0 ──┐
                      ├──> [".", ".", "."]
           hàng 1 ────┘

Do đó hall[0] is hall[1] cho kết quả True. Thay đổi một ô ở hàng 0 cũng làm hàng 1 thay đổi.

### Cách tạo đúng: tạo list riêng cho từng hàng

Cách dùng list comprehension tạo một list hàng mới ở mỗi lượt:

    hall ──> hàng 0 ──> [".", ".", "."]
           hàng 1 ──> [".", ".", "."]

Khi đó hall[0] is hall[1] cho kết quả False. Có thể kiểm chứng bằng cách gán hall[0][1] = "X": giá trị hall[1][1] vẫn là ".". Hàm make_hall dùng cách tạo này.

## 5. Đổi tên ghế thành chỉ số

Tên ghế có một chữ cái hàng theo sau bởi số cột. Sau khi bỏ khoảng trắng hai đầu và đổi chữ cái thành chữ hoa:

- Chỉ số hàng r = ord(chữ_cái) - ord("A").
- Chỉ số cột c = số_cột - 1.
- Ghế chỉ hợp lệ nếu 0 <= r < số_hàng và 0 <= c < số_cột.

Ví dụ C5: r = 2, c = 4, nên truy cập hall[2][4]. Tên ghế đầu vào phải có đúng một chữ cái rồi đến một hoặc nhiều chữ số; định dạng không đúng được phân biệt với chỉ số nằm ngoài phòng.

## 6. Độ phức tạp

Gọi R là số hàng và C là số ghế mỗi hàng.

| Thao tác | Big-O | Lý do |
|---|---|---|
| Tạo phòng | O(R × C) | Khởi tạo từng ô trong tất cả các hàng |
| Đọc tên ghế và truy cập một ghế | O(1) | Chuỗi tên có độ dài giới hạn bởi số chữ số cột; sau khi phân tích, truy cập list theo chỉ số |
| Đặt hoặc hủy ghế | O(1) | Kiểm tra và cập nhật đúng một ô |
| Đếm ghế trống | O(R × C) | Duyệt các ô để đếm ghế trống |
| Tìm khối k ghế | O(R × C) | Mỗi hàng được duyệt tối đa một lượt; tổng cộng tối đa R × C ô |
| Hiển thị sơ đồ | O(R × C) | Tạo chuỗi biểu diễn từng ô trong phòng |

Các thao tác duyệt phòng dùng thêm bộ nhớ O(1), không tính chuỗi kết quả hiển thị. Việc tạo phòng cần O(R × C) bộ nhớ để lưu các ô.
