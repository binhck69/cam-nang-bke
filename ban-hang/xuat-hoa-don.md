# Xuất hoá đơn cho đơn đã xác nhận

> Trang này giúp bạn tự lập hoá đơn cho một đơn đã chốt: xuất trọn phần còn lại hoặc một khoản trả trước, và cấn trừ tiền thừa của khách ngay lúc xuất. Dành cho kế toán, trưởng nhóm, quản trị.

__Khi nào dùng:__ khách cần hoá đơn trước khi chuyển tiền (vd công ty cần hoá đơn có mã số thuế), cần thu theo đợt định trước, hoặc muốn dùng tiền thừa sẵn có cho đơn này. Khách trả bằng mã QR, chuyển khoản ghi đúng mã DH hay link thẻ thì **không cần** xuất: tiền về là hệ thống tự lập hoá đơn cho lần thu đó. Khách trả tiền mặt thì xuất hoá đơn trước, rồi kế toán ghi phiếu thu vào hoá đơn đó.

__Trước khi bắt đầu:__
- Theo bảng quyền hiện tại, Tư vấn viên, Trưởng nhóm và Quản trị đều xuất được hoá đơn. Sửa hay huỷ hoá đơn đã xuất thì cần Trưởng nhóm hoặc Quản trị, nên kiểm kỹ trước khi bấm «Tạo hoá đơn».
- Đơn phải ở «Đã xác nhận» (kể cả đơn đang hiện «Thanh toán 1 phần») và có giá trị lớn hơn 0. Đơn «Báo giá», «Đã gửi» thì xác nhận trước, xem [Sửa và xác nhận đơn](./sua-va-xac-nhan-don.md). Đơn «Hoàn tất» không xuất thêm.
- Màn «Hoá đơn» không có nút tạo hoá đơn. Hoá đơn chỉ xuất từ màn «Đơn hàng».

## Các bước

1. Vào «Đơn hàng», mở chi tiết đơn, bấm «Xuất hoá đơn».
   → *Kết quả:* hộp «Xuất hoá đơn cho đơn {mã}» mở ra với ba ô «Giá trị đơn», «Đã xuất hoá đơn», «Còn lại chưa xuất».
2. Chọn một kiểu:
   - «Hoá đơn thông thường»: xuất toàn bộ phần còn lại.
   - «Khoản trả trước»: gõ «Số tiền trả trước (VNĐ)». Dưới ô hiện "Còn lại sau hoá đơn này: {số}".
3. Bấm «Tiếp tục».
   → *Kết quả:* form «Tạo hoá đơn» mở ra, dòng phụ "Phát hành cho đơn {mã}". Khách, người phụ trách, mã số thuế và địa chỉ đã điền sẵn từ đơn và hồ sơ khách.
4. Kiểm bảng «Sản phẩm xuất hoá đơn». Số tiền được rót từ dòng trên xuống. Sửa từng dòng ở cột «Phân bổ vào hoá đơn này», mỗi dòng không quá «Còn được xuất». Muốn đổi tổng, gõ tổng dưới bảng rồi bấm «Rót lại từ trên xuống».
5. Điền phần còn lại:
   - «Trạng thái»: chọn «Đã phát hành» khi gửi hoá đơn cho khách trả. Mặc định là «Nháp».
   - «Hạn thanh toán»: để trống thì hệ thống đặt bằng ngày phát hành cộng 7 ngày.
   - «% Thuế GTGT» (0, 5, 8, 10%): dùng cho bảng kê MISA, không đổi số tiền khách phải trả.
   - «Mã số thuế người mua», «Địa chỉ người mua»: sửa nếu khách cần ghi khác hồ sơ.
6. Khách có tiền thừa thì form hiện thêm ô «Cấn trừ tiền thừa của khách» kèm số quỹ khả dụng. Chọn khoản thu cần dùng, hoặc để "Tự động — cấn từ khoản cũ → mới", rồi gõ số tiền cấn. Để trống là không cấn.
7. Bấm «Tạo hoá đơn».
   → *Kết quả:* báo "Đã tạo hoá đơn cho "{khách}"", hoặc "Đã xuất hoá đơn + cấn trừ {số} tiền thừa" khi có cấn trừ. Chi tiết hoá đơn vừa tạo mở ra. Có cấn trừ thì hoá đơn được phát hành và trừ tiền ngay; cấn đủ giá trị thì hoá đơn thành «Đã thanh toán».

## Gửi hoá đơn cho khách

- Trong chi tiết hoá đơn, bấm «Thanh toán QR» rồi «Copy link». Đây là link thanh toán riêng của hoá đơn, nội dung chuyển khoản là mã HD… của hoá đơn, nên tiền về đúng hoá đơn này.
- Bấm «Trang public» để mở trang hoá đơn cho khách xem, có mã QR và nút «In / Lưu PDF»; link tự được copy. Theo bảng quyền hiện tại, Trưởng nhóm và Quản trị làm được.
- Đã xuất hoá đơn thì gửi khách mã HD… của hoá đơn, **không** gửi mã thanh toán của đơn (DH…) hay «Thanh toán QR» của đơn cho phần đã xuất.

## Hoá đơn tự lập khi tiền về khác hoá đơn bạn xuất

| | Tự lập khi tiền về | Bạn xuất từ đơn |
|---|---|---|
| Lúc nào | Mỗi lần tiền về theo mã đơn (DH…) | Khi bạn bấm «Xuất hoá đơn» |
| Số tiền | Bằng số vừa về, tối đa phần đơn chưa xuất hoá đơn, rót từ dòng trên xuống. Đơn đã xuất đủ thì không lập thêm | Phần bạn chọn |
| Trạng thái lúc tạo | «Đã phát hành», trừ tiền ngay | «Nháp», trừ khi bạn chọn khác |
| Hạn thanh toán | Bằng ngày phát hành | Ngày phát hành cộng 7 ngày nếu để trống |
| Mã số thuế, địa chỉ, % thuế | Trống, 0% | Lấy từ hồ sơ khách, % do bạn chọn |

Cả hai loại đều tính vào «Đã xuất hoá đơn». Khối «Dòng tiền» của đơn liệt kê đủ các hoá đơn của đơn.

## Những chỗ dễ vướng

- «Còn lại chưa xuất» là phần chưa có hoá đơn, không phải phần chưa thu. Hoá đơn đã xuất mà khách chưa trả vẫn tính là đã xuất.
- Hoá đơn «Nháp» không nhận tiền khách chuyển theo mã đơn (DH…) và không cấn trừ được. Lập nhầm thì nhờ Trưởng nhóm hoặc Quản trị huỷ, đừng để «Nháp» nằm đó: nó vẫn chiếm phần «Còn lại chưa xuất» của đơn.
- Hoá đơn quá «Hạn thanh toán» mà còn nợ thì hệ thống tự chuyển sang «Quá hạn».

__Xử lý khi lỗi:__ không thấy nút «Xuất hoá đơn», báo vượt phần còn lại, hoặc báo đơn chưa xác nhận: xem [Khi không tạo, sửa, huỷ được đơn hoặc hoá đơn](./su-co-don-va-hoa-don.md).

__Liên quan:__ [Đơn, hoá đơn và tiền về khớp nhau thế nào](./don-hoa-don-va-tien-ve.md) · [Cấn trừ tiền thừa và đánh dấu đã thanh toán](./can-tru-va-danh-dau-da-thanh-toan.md) · [Điều chỉnh hoặc huỷ hoá đơn](./dieu-chinh-hoac-huy-hoa-don.md) · [Xuất bảng kê MISA](./xuat-bang-ke-misa.md)
