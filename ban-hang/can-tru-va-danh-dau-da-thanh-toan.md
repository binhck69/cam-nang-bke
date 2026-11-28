# Cấn trừ tiền thừa và đánh dấu đã thanh toán

> Trang này giúp bạn dùng tiền thừa của khách để trả hoá đơn còn nợ, và chuyển hoá đơn sang «Đã thanh toán» đúng cách. Dành cho kế toán, trưởng nhóm, quản trị.

__Khi nào dùng:__ khách có tiền thừa (trả dư, đơn bị huỷ sau khi đã thu, hoá đơn bị hạ) và tiền đó cần trả cho một hoá đơn đang nợ của chính khách đó. Tiền khách vừa chuyển thì không cần làm gì: hệ thống tự trừ vào hoá đơn.

__Trước khi bắt đầu:__
- Theo bảng quyền hiện tại, Trưởng nhóm và Quản trị làm được (quyền «Sửa» ở hàng «Hoá đơn»). Tư vấn viên, kể cả tài khoản kế toán mang vai này, vẫn thấy nút nhưng máy chủ từ chối. Cần làm thì nhờ Trưởng nhóm, Quản trị, hoặc nhờ Quản trị cấp quyền ở «Cài đặt › Phân quyền» (quyền cấp theo vai, áp cho mọi Tư vấn viên).
- Hoá đơn phải ở «Đã phát hành» hoặc «Quá hạn». Hoá đơn «Nháp» thì chuyển «Đã phát hành» trước.
- Tiền thừa chỉ dùng được cho hoá đơn của cùng khách.

Xem khách có tiền thừa không: chi tiết hoá đơn hiện băng "Khách có {số} tiền thừa khả dụng — dùng để cấn trừ hoá đơn này?"; khối «Dòng tiền» của đơn ghi "Thu thừa {số} — đang ở quỹ tiền thừa của khách…".

## Cấn trừ vào một hoá đơn

1. Vào «Hoá đơn», bật bộ lọc «Còn nợ», bấm mã hoặc tên khách để mở chi tiết hoá đơn.
2. Ở băng tiền thừa, bấm «Cấn trừ».
   → *Kết quả:* báo "Đã cấn trừ tiền thừa vào hoá đơn {mã}"; khung chi tiết đóng, danh sách tải lại. Quỹ đủ thì hoá đơn thành «Đã thanh toán»; không đủ thì hoá đơn còn nợ phần thiếu.

Nút «Cấn trừ» lấy từ khoản thừa cũ nhất trước, tới khi hết nợ hoặc hết quỹ. Nút này không cho chọn số tiền hay khoản nguồn; cần chọn nguồn thì dùng cách dưới đây.

## Đánh dấu Đã thanh toán

1. Ở danh sách «Hoá đơn», bấm ô «Trạng thái» của hoá đơn, chọn «Đã thanh toán».
   - Hoá đơn đã thu đủ: lưu ngay, báo "Đã đổi thành "Đã thanh toán"".
   - Còn thiếu: hộp «Đánh dấu Đã thanh toán» mở ra, ghi "Hoá đơn còn thiếu {số} — chọn khoản Thanh toán thừa của khách để cấn trừ:".
2. Ở ô «Cấn trừ vào Thanh toán», chọn một khoản thu thừa, hoặc để "Tự động — cấn từ khoản cũ → mới ({số})".
3. Bấm «Đã thanh toán». Nút mờ khi khoản đã chọn không đủ phủ phần thiếu.
   → *Kết quả:* báo "Đã chuyển hoá đơn {mã} sang Đã thanh toán". Đơn thu đủ thì tự «Hoàn tất» và ra vé.

«Đánh dấu Đã thanh toán» chỉ cấn từ quỹ tiền thừa, không tạo ra tiền. Khách không có quỹ thì hộp báo "Khách không có quỹ tiền thừa — hãy tạo Thanh toán để cấn trừ trước.": ghi phiếu thu cho số tiền khách thật sự đã trả, xem [Ghi thanh toán tay và gán sao kê ngân hàng](./ghi-thanh-toan-va-gan-sao-ke.md).

## Cấn trừ khi xuất hoá đơn mới

Lúc xuất hoá đơn từ đơn, form có ô «Cấn trừ tiền thừa của khách» khi khách còn quỹ. Gõ số tiền cấn ngay ở đó. Xem [Xuất hoá đơn cho đơn đã xác nhận](./xuat-hoa-don.md).

## Cấn nhầm thì gỡ thế nào

Màn «Hoá đơn» không có nút gỡ cấn trừ. Báo Quản trị:
1. Quản trị vào «Thanh toán», mở phiếu thu nguồn, bấm «Thu hồi phân bổ». Lệnh này gỡ **toàn bộ** phân bổ của phiếu đó, tiền về quỹ, các hoá đơn liên quan tự tính lại số đã thu.
2. Trên cùng phiếu, bấm «Phân bổ vào hoá đơn», chọn «Hoá đơn còn nợ», gõ «Số tiền phân bổ», bấm «Phân bổ». Làm lại cho từng hoá đơn đúng.

Phiếu thu bị khoá từ 14 giờ ngày hôm sau ngày thu (phiếu thứ Bảy khoá 14 giờ thứ Hai). Phiếu đã khoá thì Quản trị bấm «Mở khoá» trên phiếu, ghi lý do, rồi mới gỡ được.

> **Phần mềm hiện tại:**
> - Băng tiền thừa hiện cả trên hoá đơn «Nháp», nhưng bấm «Cấn trừ» sẽ báo "Hoá đơn không ở trạng thái nhận thanh toán". Chuyển hoá đơn sang «Đã phát hành» rồi bấm lại.
> - Trên điện thoại, ô «Trạng thái» của danh sách chỉ để xem. Đánh dấu «Đã thanh toán» trên máy tính.

__Xử lý khi lỗi:__ xem [Khi không tạo, sửa, huỷ được đơn hoặc hoá đơn](./su-co-don-va-hoa-don.md).

__Liên quan:__ [Đơn, hoá đơn và tiền về khớp nhau thế nào](./don-hoa-don-va-tien-ve.md) · [Xuất hoá đơn cho đơn đã xác nhận](./xuat-hoa-don.md) · [Điều chỉnh hoặc huỷ hoá đơn](./dieu-chinh-hoac-huy-hoa-don.md) · [Ghi thanh toán tay và gán sao kê ngân hàng](./ghi-thanh-toan-va-gan-sao-ke.md)
