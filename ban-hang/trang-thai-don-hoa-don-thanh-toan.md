# Trạng thái của đơn, hoá đơn, thanh toán

> Bảng tra nghĩa từng trạng thái của đơn hàng, hoá đơn, phiếu thanh toán và sao kê ngân hàng, và ai hoặc cái gì đặt trạng thái đó. Dành cho tư vấn viên, trưởng nhóm, kế toán.

Đường đi của tiền qua các trạng thái này: xem [Đơn, hoá đơn và tiền về khớp nhau thế nào](./don-hoa-don-va-tien-ve.md).

## Đơn hàng

| Trạng thái | Nghĩa | Ai hoặc cái gì đặt |
|---|---|---|
| «Báo giá» | Đơn mới lập, còn sửa tự do | Mặc định khi tạo đơn; hệ thống khi tự tạo đơn lúc cơ hội chuyển vào L6 mà chưa có đơn |
| «Đã gửi» | Đã gửi báo giá cho khách, còn sửa tự do | Bạn chọn |
| «Đã xác nhận» | Đơn đã chốt. Dòng sản phẩm bị khoá, chỉ Quản trị sửa. Xuất được hoá đơn. Dòng nào đã trả đủ thì ra vé. | Bạn chọn; hoặc tự chuyển khi tiền chuyển khoản hay thẻ về cho đơn «Báo giá», «Đã gửi» |
| «Thanh toán 1 phần» | Đã thu một phần, còn nợ | Hệ thống, theo tiền đã thu |
| «Hoàn tất» | Đã thu đủ, các dòng có sự kiện ra đủ vé. Không xuất thêm hoá đơn. | Hệ thống khi thu đủ; không đặt tay được |
| «Vé tặng» | Đơn chỉ có dòng tặng, tổng 0 đ. Không có gì phải thu. | Hệ thống, khi lưu đơn tặng ở «Đã xác nhận» |
| «Đã huỷ» | Đơn vô hiệu, không mở lại được. Vé của đơn bị huỷ; tiền đã thu về quỹ tiền thừa của khách. | Người có quyền huỷ; hoặc hệ thống tự huỷ đơn chưa thu đồng nào sau 14 ngày (mặc định): đơn «Báo giá», và đơn khách đăng ký trên trang đăng ký |

Ai huỷ được đơn nào: xem [Quyền theo vai và phạm vi xem](../bat-dau/tra-cuu-quyen-theo-vai.md).

**Nhãn thu tiền trên đơn:**

- Trong chi tiết đơn: «Chưa thu» · «Thu 1 phần» · «Thu đủ». Đơn tặng và đơn đã huỷ không có nhãn này.
- Cột «Đã thu»: «Thiếu» khi đã thu một phần, «Đủ» khi thu đúng bằng tổng tiền.
- Cột «Còn lại», chữ nhỏ bên dưới: «công nợ» (đã xuất hoá đơn mà chưa thu), «chưa xuất HĐ» (phần chưa có hoá đơn), «thu thừa» (khách trả dư).

**Vé theo từng dòng** (hiện khi sửa đơn đã xác nhận):

| Nhãn | Nghĩa |
|---|---|
| «✓ {n} vé» | Dòng đã trả đủ, đã ra vé |
| «Còn thiếu {số}» | Dòng chưa trả đủ |
| «Chờ đơn thu đủ» | Chưa hoá đơn nào thu tiền cho dòng này; dòng ra vé khi cả đơn thu đủ |
| «Chờ dòng có tiền trả đủ» | Dòng 0 đ, ra vé cùng lượt với dòng có tiền đầu tiên được trả đủ |
| «Chờ xếp lớp» | Dòng đã trả đủ nhưng chưa gắn sự kiện; xếp ở màn «Cần xếp lớp» |
| «Chưa tạo vé» | Dòng đã trả đủ, đã gắn sự kiện mà chưa có vé; bấm «Tạo vé bổ sung» |
| «Không sinh vé» | Sản phẩm của dòng không ra vé |

> **Phần mềm hiện tại:** bộ lọc «Trạng thái» ở màn «Đơn hàng» lọc theo trạng thái đã lưu. Chọn «Đã xác nhận» ra cả những đơn đang hiện «Thanh toán 1 phần»; bộ lọc không có lựa chọn «Thanh toán 1 phần» hay «Vé tặng».

## Hoá đơn

| Trạng thái | Nghĩa | Ai hoặc cái gì đặt |
|---|---|---|
| «Nháp» | Chưa phát hành, chưa nhận tiền. Chưa cấn trừ hay đánh dấu đã thanh toán được. | Mặc định khi «Xuất hoá đơn» từ đơn |
| «Đã phát hành» | Đã phát hành, còn phải thu | Hệ thống khi tiền về (biên nhận lập ra ở trạng thái này) hoặc khi cấn trừ lúc xuất; người có quyền sửa hoá đơn chọn |
| «Đã thanh toán» | Không còn gì phải thu, kể cả hoá đơn 0 đ của đơn tặng | Hệ thống khi số còn lại về 0; «Đánh dấu Đã thanh toán»; «Hạ về số đã thu» |
| «Quá hạn» | Đã quá «Hạn thanh toán» mà còn nợ | Hệ thống đánh dấu mỗi sáng lúc 07:30 |
| «Đã huỷ» | Vô hiệu; tiền đã thu của hoá đơn về quỹ tiền thừa của khách | Người có quyền sửa hoá đơn; hoặc hệ thống khi giá trị đơn bị hạ làm hoá đơn về 0 |
| Dữ liệu cũ | Hoá đơn nhập từ hệ thống cũ có thể hiện chữ tiếng Anh ở ô «Trạng thái», hoặc con dấu «Thanh toán 1 phần». Phần mềm không còn sinh các trạng thái này. | Dữ liệu nhập cũ |

Trạng thái từng dòng hoá đơn: «Đã hoàn tất» (dòng đã thu đủ) · «Thanh toán 1 phần» · «Chưa thu».

> **Phần mềm hiện tại:**
> - Hoá đơn «Quá hạn» hiện con dấu «Nháp» ở trang hoá đơn khách xem, ở form sửa hoá đơn và ở khối «Dòng tiền» của đơn. Trạng thái đúng là chữ ở cột «Trạng thái» của màn «Hoá đơn».
> - Con dấu ở đầu khung chi tiết hoá đơn là trạng thái thu của **cả đơn**, không phải của riêng hoá đơn đó. Vd hoá đơn đã huỷ của một đơn đã thu đủ vẫn mang dấu «Hoàn tất».

## Phiếu thanh toán

| Trạng thái | Nghĩa | Ai hoặc cái gì đặt |
|---|---|---|
| «Đã xác nhận» | Tiền đã ghi nhận. Chỉ phiếu ở trạng thái này mới trừ được vào hoá đơn. | Hệ thống khi tiền chuyển khoản hay thẻ về; người ghi tay có gắn khách |
| «Nháp» («Nháp (chưa gắn khách)» trong chi tiết) | Phiếu ghi tay chưa gắn khách và chưa trừ vào hoá đơn nào | Hệ thống, khi ghi tay mà không chọn khách. Gắn khách cho phiếu thì phiếu tự thành «Đã xác nhận». |
| «Đã huỷ» | Phiếu vô hiệu, không tính vào tổng | Quản trị, qua «Sửa»; phải thu hồi hết phân bổ trước |

| Nhãn khác trên phiếu | Nghĩa | Ai hoặc cái gì đặt |
|---|---|---|
| «Thu» / «Chi» | Tiền vào, mã PT/{năm}/{số} / tiền ra, mã PC/{năm}/{số} | Người ghi chọn; chuyển khoản và thẻ luôn là «Thu» |
| «Còn dư {số}» | Phần tiền của phiếu Thu chưa trừ vào hoá đơn nào; nằm ở quỹ tiền thừa của khách | Hệ thống tính |
| «Đã cấn trừ hết» | Toàn bộ tiền của phiếu đã trừ vào hoá đơn | Hệ thống tính |
| «🔒 Đã chốt sổ {giờ ngày}» | Phiếu đã khoá sổ: không phân bổ, thu hồi phân bổ, sửa, huỷ, xoá được | Hệ thống, lúc 14:00 ngày hôm sau ngày thu (phiếu Thứ Bảy khoá lúc 14:00 Thứ Hai) |
| «Mở khoá đến 23:59 · {người}» | Phiếu đã được mở khoá tới hết ngày hôm nay | Quản trị, kèm lý do từ 10 ký tự |

Bộ lọc của màn «Thanh toán» có «Chưa phân bổ» / «Đã phân bổ đủ» và «Đã khoá» / «Còn mở» theo đúng các nhãn trên.

## Sao kê ngân hàng

Xem ở «Thanh toán › Ngân hàng (SePay)».

| Trạng thái | Nghĩa | Ai hoặc cái gì đặt |
|---|---|---|
| «Đã khớp» | Đã tạo phiếu Thu và trừ vào hoá đơn | Hệ thống, khi nội dung chuyển khoản có mã thanh toán khớp; hoặc người bấm «Gán hoá đơn» |
| «Chưa khớp đơn» | Tiền vào chưa trừ được vào đâu, chờ «Gán hoá đơn» | Hệ thống, khi nội dung không có mã khớp, hoặc đơn, hoá đơn của mã đó đã huỷ hay đã thu đủ; hoặc sau khi «Gỡ» một giao dịch gán nhầm |
| «Bỏ qua» | Tiền ra khỏi tài khoản; chỉ lưu để tra cứu | Hệ thống |

Sao kê cũng chốt sổ lúc 14:00 ngày hôm sau như phiếu thanh toán. Đã chốt thì không gán, không gỡ được; Quản trị mở khoá từng dòng, kèm lý do.

## Trang thanh toán của khách

| Khách thấy | Khi |
|---|---|
| «Thanh toán học phí»: mã QR, số tiền, nội dung chuyển khoản | Đơn hoặc hoá đơn còn phải trả |
| "Đã nhận thanh toán" | Đã trả đủ |
| "Đơn hàng đã huỷ" | Đơn hoặc hoá đơn đã huỷ |

__Liên quan:__ [Đơn, hoá đơn và tiền về khớp nhau thế nào](./don-hoa-don-va-tien-ve.md) · [Ghi thanh toán tay và gán sao kê ngân hàng](./ghi-thanh-toan-va-gan-sao-ke.md) · [Khi khách đã chuyển tiền mà đơn chưa lên](./su-co-tien-chua-len.md) · [Khi không tạo, sửa, huỷ được đơn hoặc hoá đơn](./su-co-don-va-hoa-don.md)
