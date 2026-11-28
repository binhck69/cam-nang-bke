# Đơn, hoá đơn và tiền về khớp nhau thế nào

> Trang này giải thích vì sao đơn tự đổi trạng thái, vì sao có hoá đơn bạn không tạo, và tiền thừa của khách nằm ở đâu. Dành cho tư vấn viên, trưởng nhóm, kế toán.

Trong trường hợp bình thường bạn chỉ lập đơn và gửi mã thanh toán. Ghi tiền, lập hoá đơn, đổi trạng thái đơn và nâng level cơ hội là việc hệ thống tự làm khi tiền về.

## Từ đơn tới tiền

1. **Lập đơn** từ cơ hội. Đơn ở «Báo giá», có mã đơn (S…) và mã thanh toán (DH…).
2. **Khách trả** bằng một trong ba cách:
   - quét mã QR hoặc chuyển khoản ghi đúng nội dung là mã DH;
   - trả thẻ qua link Payoo;
   - trả tiền mặt: đơn ở «Đã xác nhận», kế toán xuất hoá đơn rồi ghi phiếu thu vào hoá đơn đó ở màn «Thanh toán».
3. **Tiền về.** Chuyển khoản đúng mã và thẻ: hệ thống tự lập hoá đơn cho lần thu đó và trừ tiền vào; đơn đang «Báo giá» hoặc «Đã gửi» tự chuyển «Đã xác nhận». Tiền mặt: tiền vào hoá đơn kế toán đã chọn.
4. **Trả một phần.** Đơn hiện «Thanh toán 1 phần», cơ hội lên L5.1-Cọc phí. Dòng nào đã trả đủ thì ra vé ngay, không chờ cả đơn. Lần đầu đơn có vé, cơ hội lên luôn L6 và khách nhận tin báo thanh toán thành công, dù đơn còn nợ.
5. **Trả đủ.** Đơn thành «Hoàn tất», cơ hội lên L6, khách nhận tin báo thanh toán thành công, các dòng có sự kiện ra đủ vé.

## Trạng thái của đơn

| Trạng thái | Nghĩa | Ai đặt |
|---|---|---|
| «Báo giá» | Đơn mới lập, còn sửa tự do | Mặc định khi tạo |
| «Đã gửi» | Đã gửi báo giá cho khách, còn sửa tự do | Bạn chọn |
| «Đã xác nhận» | Đơn đã chốt. Dòng sản phẩm bị khoá, chỉ Quản trị sửa. Xuất được hoá đơn. | Bạn chọn, hoặc tự chuyển khi tiền về |
| «Thanh toán 1 phần» | Đã thu một phần | Hệ thống, theo tiền |
| «Hoàn tất» | Đã thu đủ. Không xuất thêm hoá đơn. | Hệ thống, không đặt tay được |
| «Vé tặng» | Đơn chỉ có vé tặng, tổng 0 đ | Hệ thống, khi lưu đơn tặng |
| «Đã huỷ» | Đơn vô hiệu. Vé của đơn bị huỷ, tiền đã thu về quỹ tiền thừa của khách. | Người có quyền huỷ, hoặc tự huỷ (dưới đây) |

Bảng đủ trạng thái của đơn, hoá đơn và phiếu thanh toán ở [Trạng thái của đơn, hoá đơn, thanh toán](./trang-thai-don-hoa-don-thanh-toan.md).

**Đơn tự huỷ:** hai loại đơn chưa thu đồng nào sẽ tự huỷ sau 14 ngày (mặc định); «Ghi chú» của đơn được thêm dòng "Tự huỷ — quá 14 ngày không thanh toán":

- đơn ở «Báo giá»;
- đơn khách đăng ký trên trang đăng ký (landing) đã ở «Đã xác nhận».

Đơn đã thu dù chỉ một phần thì không bao giờ bị tự huỷ. Với đơn landing chưa thu, hệ thống còn tự tạo việc "Gọi nhắc thanh toán" cho sale phụ trách.

## Tiền thừa của khách

Khách trả dư, đơn bị huỷ sau khi đã thu, hoặc hoá đơn bị hạ: phần tiền đó vào **quỹ tiền thừa** của khách, không mất đi.

- Lúc tiền về, phần dư tự trừ vào hoá đơn khác của cùng khách đang còn nợ, hoá đơn cũ trước.
- Còn dư nữa thì nằm ở quỹ. Dùng lại bằng nút «Cấn trừ» ở màn «Hoá đơn», hoặc chọn cấn trừ khi xuất hoá đơn mới. Xem [Cấn trừ tiền thừa và đánh dấu đã thanh toán](./can-tru-va-danh-dau-da-thanh-toan.md).
- Chi tiết đơn ghi rõ: khối «Dòng tiền» hiện "Thu thừa {số} — đang ở quỹ tiền thừa của khách…".

> **Phần mềm hiện tại:**
> - Trang thanh toán của khách báo "phần dư sẽ được ghi vào ví và tự động trừ cho lần mua tiếp theo". Thực tế phần dư chỉ tự trừ vào hoá đơn đang nợ lúc tiền về; đơn khách mua sau phải có người bấm «Cấn trừ».
> - Chưa có thao tác hoàn tiền ra ngoài. Cần trả lại tiền cho khách thì báo kế toán.

__Liên quan:__ [Gửi mã QR, link thanh toán hoặc link thẻ cho khách](./gui-qr-va-link-thanh-toan.md) · [Khi khách đã chuyển tiền mà đơn chưa lên](./su-co-tien-chua-len.md) · [Level của cơ hội và hành trình tới L6](./level-va-hanh-trinh-co-hoi.md)
