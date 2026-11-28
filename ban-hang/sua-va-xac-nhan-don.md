# Sửa và xác nhận đơn

> Sửa dòng sản phẩm khi khách đổi ý, chuyển đơn tới «Đã xác nhận», và sửa nhanh ô ngay trên danh sách đơn. Dành cho tư vấn viên, trưởng nhóm và quản trị.

__Khi nào dùng:__ khách đổi sản phẩm, sự kiện hoặc số lượng trước khi trả tiền; hoặc khách đã chốt và đơn cần khoá lại để xuất hoá đơn.

__Trước khi bắt đầu:__

- Bạn cần quyền sửa đơn hàng. Theo bảng quyền hiện tại, Tư vấn viên, Trưởng nhóm và Quản trị đều có. Bạn chỉ thấy đơn trong phạm vi xem của mình.
- Đơn còn «Báo giá» hoặc «Đã gửi» và chưa thu đồng nào: sửa tự do.
- Đơn «Đã xác nhận», hoặc đã thu tiền dù chỉ một phần: đơn bị khoá. Chỉ Quản trị sửa được; người khác chỉ còn cách huỷ, xem [Huỷ đơn, hoặc xoá đơn nháp](./huy-hoac-xoa-don.md).
- Sửa «Tổng tiền» trên danh sách cần quyền Sửa giá trị tiền. Theo bảng quyền hiện tại, Trưởng nhóm và Quản trị có.

## Đọc chi tiết đơn

Bấm một dòng ở màn «Đơn hàng», hoặc «Xem đơn hàng» trên cơ hội. Chi tiết đơn cho biết:

- con dấu trạng thái, cạnh đó là «Chưa thu», «Thu 1 phần» hoặc «Thu đủ»;
- ba ô số «Tổng tiền đơn», «Đã thu» và «Còn nợ» (hoặc «Thu thừa», «Giá trị đã tặng»);
- «Sản phẩm đã mua»: từng dòng, sự kiện, ngày khai giảng;
- khối «Dòng tiền»: hoá đơn và phiếu thanh toán của đơn, mới nhất trên cùng. Dòng cuối tóm tắt, vd "Còn nợ {số} / {tổng}" hay "Chưa thu — chờ thanh toán".

## Sửa đơn còn «Báo giá» hoặc «Đã gửi»

1. Trong chi tiết đơn, bấm «Sửa».
   → *Kết quả:* hộp «Sửa đơn hàng» mở ra, giống form tạo đơn.
2. Sửa dòng sản phẩm, «Sự kiện», «SL», «CK (%)» như khi [tạo đơn](./tao-don-tu-co-hoi.md). Số thứ tự đầu dòng là thứ tự tiền rót vào hoá đơn: dòng trên được trả trước.
3. Bấm «Lưu thay đổi».
   → *Kết quả:* báo "Đã cập nhật đơn hàng".

## Chuyển đơn tới «Đã xác nhận»

Đơn đi theo thứ tự «Báo giá», «Đã gửi», «Đã xác nhận». «Báo giá» và «Đã gửi» đổi qua lại được; đã sang «Đã xác nhận» thì không quay lại, trừ Quản trị sửa đè khi xử lý dữ liệu lỗi.

1. Kiểm kỹ dòng sản phẩm và sự kiện. Sau bước này dòng sản phẩm bị khoá.
2. Trong «Sửa đơn hàng», ở ô «Trạng thái», bấm «Đã xác nhận».
   → *Kết quả:* hộp «Xác nhận» hỏi "Đổi trạng thái đơn sang "Đã xác nhận"?". Bấm «Xác nhận».
3. Bấm «Lưu thay đổi». Đơn có dòng sự kiện chưa chọn sự kiện, hoặc dòng sự kiện SL lớn hơn 1, thì hộp «Xác nhận đơn {mã}» hiện ra. Bấm «Quay lại sửa» để chọn tiếp, hoặc «Xác nhận và lưu».
   → *Kết quả:* đơn ở «Đã xác nhận», chi tiết đơn có thêm nút «Xuất hoá đơn».

Bạn không bắt buộc tự xác nhận đơn trước khi khách trả: tiền về qua QR hoặc thẻ thì đơn «Báo giá», «Đã gửi» tự chuyển «Đã xác nhận». «Hoàn tất» do hệ thống đặt khi thu đủ, không chọn tay được.

## Sửa nhanh trên danh sách

1. Ở màn «Đơn hàng», tích ô đầu dòng để mở sửa dòng đó. Ô sửa được có khung xanh.
2. Bấm ô «Trạng thái», «Kênh», «Người phụ trách» hoặc «Tổng tiền», chọn hoặc gõ giá trị mới.
   - Tích nhiều dòng rồi sửa một ô thì mọi dòng đã tích nhận cùng giá trị; báo "Đã sửa {n} đơn đã chọn".
   - Đổi «Tổng tiền» hỏi lại bằng hộp «Đổi tổng tiền đơn {mã}?», ghi rõ hệ quả: hoá đơn bị hạ theo, phần tăng thành công nợ, dòng sản phẩm của đơn không đổi theo. Bấm «Đổi tổng tiền» nếu đúng ý.
   - Muốn đổi giá từng sản phẩm thì sửa trong «Sửa đơn hàng», để dòng sản phẩm và tổng đơn khớp nhau.

## Quản trị sửa đơn đã khoá

Quản trị thấy nút «Sửa» cả ở đơn đã thu; form có băng "🛡️ Chế độ quản trị — đơn đang KHOÁ…". Bấm «Lưu thay đổi» thì hộp «Xác nhận điều chỉnh đơn {mã}» liệt kê trước mọi hệ quả: giá trị đơn mới, hoá đơn nào bị hạ hay huỷ, bao nhiêu tiền trả về quỹ tiền thừa của khách. Bấm «Xác nhận điều chỉnh» để lưu, «Huỷ» để thôi.

Form của đơn đã thu còn có khung vé: dòng nào đã ra vé, dòng nào «Chờ xếp lớp», «Chưa tạo vé» hay «Còn thiếu {số}». Dòng thiếu vé đã có sự kiện thì bấm «Tạo vé bổ sung».
→ *Kết quả:* "Đã tạo {n} vé bổ sung.", hoặc "Không có vé nào tạo bù được — các dòng còn thiếu đang chờ xếp lớp."

> **Phần mềm hiện tại:**
> - Sửa hàng loạt không nguyên khối: một đơn lỗi thì các đơn khác vẫn đã đổi. Gặp lời báo lỗi thì kiểm lại từng đơn đã tích.
> - Ở đơn «Đã xác nhận» chưa thu, ô «Kênh», «Người phụ trách», «Tổng tiền» trên danh sách vẫn mở, nhưng lưu sẽ báo "Đơn đã xác nhận — đã khoá, không thể sửa (chỉ có thể huỷ; Quản trị viên được sửa trực tiếp)". Cần đổi người phụ trách đơn đã xác nhận thì nhờ Quản trị.
> - Đơn cũ có tên học viên trên dòng thì «SL» khoá ở 1; form chưa có ô sửa tên học viên. Cần thêm suất thì thêm dòng mới.
> - Tăng «Tổng tiền» không tăng hoá đơn đã xuất. Muốn thu phần tăng thì xuất thêm hoá đơn.

__Xử lý khi lỗi:__ [Khi không tạo, sửa, huỷ được đơn hoặc hoá đơn](./su-co-don-va-hoa-don.md).

__Liên quan:__ [Tạo đơn từ cơ hội](./tao-don-tu-co-hoi.md) · [Xuất hoá đơn cho đơn đã xác nhận](./xuat-hoa-don.md) · [Huỷ đơn, hoặc xoá đơn nháp](./huy-hoac-xoa-don.md) · [Trạng thái của đơn, hoá đơn, thanh toán](./trang-thai-don-hoa-don-thanh-toan.md)
