# Điều chỉnh hoặc huỷ hoá đơn

> Trang này giúp bạn hạ hoá đơn về số đã thu, chia lại tiền giữa các sản phẩm, sửa thông tin và huỷ hoá đơn mà tiền của khách không bị lệch. Dành cho kế toán, trưởng nhóm, quản trị.

__Khi nào dùng:__

| Tình huống | Dùng | Theo bảng quyền hiện tại, ai làm được |
|---|---|---|
| Khách mới trả một phần; phần còn lại không thu trên hoá đơn này | «Hạ về số đã thu» | Quản trị |
| Số tiền đúng nhưng ghi vào sai sản phẩm | Chia lại phân bổ trong «Sửa» | Quản trị |
| Sai mã số thuế, địa chỉ, hạn thanh toán, % thuế, ghi chú, người phụ trách | «Sửa» | Trưởng nhóm, Quản trị |
| Hoá đơn lập nhầm, bỏ hẳn | Huỷ | Trưởng nhóm, Quản trị |

__Trước khi bắt đầu:__
- Hạ và chia lại cần quyền «Điều chỉnh hoá đơn», luôn bật cho Quản trị. Tư vấn viên thấy nút «Sửa», «Xoá» nhưng máy chủ từ chối.
- Hoá đơn «Đã thanh toán» bị khoá với người không phải Quản trị: dòng ghi «Đã khoá», chi tiết ghi "Đã thanh toán — hoá đơn đã khoá".
- Hoá đơn đã lên MISA thì báo kế toán trước khi hạ hoặc huỷ.

## Hạ về số đã thu

Nút chỉ hiện khi hoá đơn đã thu một phần, không ở «Nháp», «Đã huỷ», «Đã thanh toán», và đơn chưa «Hoàn tất».

1. Mở chi tiết hoá đơn, bấm «Hạ về số đã thu».
   → *Kết quả:* hộp «Hạ về số đã thu» hiện bảng «Trước» / «Sau» cho «Giá trị», «Đã thu», «Còn nợ», «Trạng thái», «Ngày thanh toán đủ», «Phân bổ từng dòng». Dòng bị cắt về 0 ghi "rời hoá đơn".
2. Hệ thống cắt từ dòng cuối lên. Muốn giữ dòng khác, bấm «Chia khác» để sang form «Sửa» chia tay.
3. Gõ «Lý do điều chỉnh» (ít nhất 5 ký tự), bấm «Hạ về {số}».
   → *Kết quả:* báo "Đã hạ hoá đơn {mã} về {số} — Đã thanh toán". Phần bị cắt thành công nợ của đơn.

Sau khi hạ, gửi khách link thanh toán **của đơn** (mã DH…) cho phần còn lại; khách trả tiếp thì hệ thống tự lập hoá đơn đợt sau. Chuyển khoản ghi mã HD của hoá đơn vừa hạ sẽ thành "Chưa khớp".

## Chia lại phân bổ giữa các sản phẩm

1. Mở chi tiết hoá đơn, bấm «Sửa».
2. Ở khối «Phân bổ vào hoá đơn này», sửa số từng dòng; mỗi dòng không quá «Còn được xuất». Dòng của đơn chưa có trên hoá đơn cũng hiện ở đây, gõ số để thêm vào.
   → *Kết quả:* dưới bảng báo trước hệ quả, vd "Tổng bằng số đã thu {số}: giữ nguyên tiền đã thu, chỉ chia lại sản phẩm — hoá đơn Đã thanh toán." hoặc "Tổng thấp hơn số đã thu: {số} trả về quỹ tiền thừa của khách (từ đúng phiếu đã thu)."
3. Gõ lý do vào ô "Lý do chia lại phân bổ (bắt buộc, ít nhất 5 ký tự)", bấm «Lưu thay đổi».
   → *Kết quả:* báo "Đã cập nhật hoá đơn". Chi tiết hoá đơn có thêm khối «Lịch sử điều chỉnh»: loại, số trước và sau, «Về quỹ khách», «Lý do», lúc nào, ai làm.

## Sửa thông tin hoá đơn

1. Mở chi tiết hoá đơn, bấm «Sửa».
2. Sửa «Khách hàng», «Người phụ trách», «Đội nhóm kinh doanh», «Ngày phát hành», «Hạn thanh toán», «% Thuế GTGT», «Mã số thuế người mua», «Địa chỉ người mua», «Ghi chú». Hoá đơn có dòng sản phẩm thì «Giá trị» chỉ đọc; đổi tiền bằng hạ hoặc chia lại.
3. Bấm «Lưu thay đổi».
   → *Kết quả:* báo "Đã cập nhật hoá đơn". Ngày phát hành, hạn thanh toán, người phụ trách còn sửa được ngay trên dòng của danh sách.

## Huỷ hoá đơn

Hoá đơn huỷ không còn hiệu lực; tiền đã thu của nó về quỹ tiền thừa của khách. Nên huỷ bằng thanh hàng loạt, vì có hộp hỏi lại:

1. Ở danh sách «Hoá đơn», tích ô đầu dòng của hoá đơn cần huỷ.
2. Bấm «Huỷ HĐ».
   → *Kết quả:* hộp «Huỷ hàng loạt» hỏi "Huỷ {n} hoá đơn đã chọn? HĐ đã có tiền sẽ tự đảo phân bổ về quỹ tiền thừa của khách."
3. Bấm «Xác nhận».
   → *Kết quả:* báo "Đã huỷ {n} hoá đơn đã chọn". Có dòng không huỷ được: "huỷ: {a}/{n} thành công — dòng lỗi giữ nguyên (HĐ khoá/không quyền)".

Chọn «Đã huỷ» ở ô «Trạng thái» cũng huỷ, nhưng lưu ngay, không hỏi lại. Chọn nhầm thì bấm «Hoàn tác» trên lời báo "Đã đổi thành "Đã huỷ"" trong 8 giây, rồi mở hoá đơn kiểm «Đã thu». Hoá đơn trước đó có tiền mà «Đã thu» chưa về như cũ thì báo Quản trị gắn lại tiền từ phiếu thu.

## Những chỗ dễ vướng

- Đừng chuyển tay hoá đơn đã có tiền («Đã thu» lớn hơn 0) về «Nháp» hay «Quá hạn», dù ô «Trạng thái» vẫn cho chọn. «Nháp» chỉ dành cho hoá đơn chưa nhận đồng nào. «Quá hạn» do hệ thống tự đặt mỗi sáng cho hoá đơn quá hạn thanh toán mà còn nợ.
- Hoá đơn có tiền thì Huỷ, không Xoá.
- Huỷ hoá đơn không huỷ vé, không huỷ đơn. Khách bỏ hẳn thì huỷ hết hoá đơn của đơn rồi huỷ đơn, xem [Huỷ đơn, hoặc xoá đơn nháp](./huy-hoac-xoa-don.md).

> **Phần mềm hiện tại:**
> - Ô «Trạng thái» trên danh sách lưu ngay khi chọn, không có hộp hỏi; lời báo có nút «Hoàn tác» trong 8 giây.
> - Hoá đơn «Quá hạn» mang con dấu «Nháp» trên form «Sửa hoá đơn», trên trang hoá đơn khách xem và trong khối «Dòng tiền» của đơn. Trạng thái đúng xem ở cột «Trạng thái» của danh sách.
> - Con dấu ở đầu chi tiết hoá đơn ghi trạng thái thu của cả đơn (vd «Thanh toán 1 phần», «Hoàn tất»), không phải của riêng hoá đơn.

__Xử lý khi lỗi:__ xem [Khi không tạo, sửa, huỷ được đơn hoặc hoá đơn](./su-co-don-va-hoa-don.md).

__Liên quan:__ [Cấn trừ tiền thừa và đánh dấu đã thanh toán](./can-tru-va-danh-dau-da-thanh-toan.md) · [Xuất hoá đơn cho đơn đã xác nhận](./xuat-hoa-don.md) · [Xuất bảng kê MISA](./xuat-bang-ke-misa.md) · [Trạng thái của đơn, hoá đơn, thanh toán](./trang-thai-don-hoa-don-thanh-toan.md)
