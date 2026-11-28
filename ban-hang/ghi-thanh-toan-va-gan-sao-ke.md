# Ghi thanh toán tay và gán sao kê ngân hàng

> Ghi phiếu thu cho tiền mặt, và gán khoản chuyển khoản hệ thống chưa tự khớp vào đúng hoá đơn của khách. Dành cho kế toán.

__Khi nào dùng:__

- Khách trả tiền mặt.
- Sao kê ngân hàng có dòng «Chưa khớp đơn»: khách chuyển khoản thiếu mã, ghi sai mã.

Chuyển khoản ghi đúng mã DH… và trả thẻ qua Payoo thì hệ thống tự ghi, không cần làm gì.

__Trước khi bắt đầu:__

- Ghi phiếu và «Gán hoá đơn» cần quyền thêm giao dịch thu/chi. Theo bảng quyền hiện tại, Tư vấn viên, Trưởng nhóm và Quản trị đều có; việc này nên để kế toán làm.
- Thao tác trên phiếu đã ghi (phân bổ lại, thu hồi phân bổ, sửa, huỷ, xoá, mở khoá) chỉ Quản trị thấy nút.
- Phiếu và sao kê tự khoá sau 14:00 ngày hôm sau, xem mục Chốt sổ bên dưới.
- Ghi tiền khách trả bằng phiếu **Thu**. Trả lại tiền cho khách: báo kế toán, không tự ghi phiếu Chi gắn khách.

## Ghi phiếu thu tay

1. Vào «Thanh toán», bấm «Ghi nhận thanh toán».
   → *Kết quả:* hộp «Ghi nhận thanh toán» mở ra.
2. Ở «Loại», để «Thu». Nhập «Số tiền» (₫).
3. Chọn «Hình thức»: «Tiền mặt», «Chuyển khoản» hoặc «Thẻ». Mặc định là «Chuyển khoản».
4. Ở «Khách hàng», gõ tên hoặc SĐT rồi chọn đúng khách.
5. Ở «Phân bổ vào hoá đơn», chọn hoá đơn khách đang trả. Danh sách chỉ có hoá đơn còn nợ; chọn hoá đơn là tự gắn khách của hoá đơn đó. Để trống thì tiền tự trừ vào các hoá đơn khách đang nợ, hoá đơn cũ trước; phần còn lại là tiền thừa của khách. Đơn chưa có hoá đơn thì [xuất hoá đơn](./xuat-hoa-don.md) trước rồi mới ghi.
6. Ghi «Ghi chú», vd "Học phí đợt 1 – đơn {mã}", rồi bấm «Ghi nhận».
   → *Kết quả:* một trong ba câu: "Đã ghi nhận + phân bổ thanh toán" (có chọn hoá đơn), "Đã ghi nhận thanh toán cho khách (sẵn sàng cấn trừ vào hoá đơn)" (có khách, không chọn hoá đơn), "Đã ghi nhận thanh toán" (không gắn khách). Phiếu có mã PT/….

Phần tiền còn dư sau đó tự trừ vào các hoá đơn khác đang nợ của cùng khách, hoá đơn cũ trước. Hoá đơn nhận tiền thì đơn tự tính lại; đủ tiền là đơn «Hoàn tất».

Phiếu không gắn khách và chưa trừ vào hoá đơn nào thành «Nháp (chưa gắn khách)». Nhờ Quản trị «Sửa» gắn khách, phiếu tự chuyển «Đã xác nhận».

Đơn chưa có hoá đơn nào thì phiếu gắn khách nằm ở quỹ tiền thừa, đơn chưa ghi «Đã thu». Xuất hoá đơn cho đơn và chọn cấn trừ tiền thừa, xem [Xuất hoá đơn cho đơn đã xác nhận](./xuat-hoa-don.md).

## Gán khoản chuyển khoản chưa khớp

1. Ở «Thanh toán», bấm «Ngân hàng (SePay)».
   → *Kết quả:* màn "Giao dịch ngân hàng (SePay)", mặc định lọc «Chưa khớp đơn». Dòng chưa khớp tô vàng.
2. Đọc «Nội dung CK», «Số tiền», «Thời gian» để biết tiền của khách nào. Hỏi tư vấn viên phụ trách khi chưa chắc.
3. Ở dòng đó, bấm «Gán hoá đơn».
   → *Kết quả:* hộp «Gán giao dịch vào hoá đơn».
4. Gõ tên khách, mã hoá đơn hoặc mã đơn, rồi bấm vào đúng hoá đơn. Bấm là gán ngay, không hỏi lại.
   → *Kết quả:* báo "Đã gán giao dịch {số} vào hoá đơn {mã}". Dòng thành «Đã khớp», cột «Hoá đơn» và «Đơn hàng» có mã. Hệ thống ghi phiếu thu chuyển khoản; đơn và cơ hội tự cập nhật như khi tiền tự về.

- **Không thấy hoá đơn của đơn trong danh sách:** danh sách chỉ hiện hoá đơn «Nháp» và «Đã phát hành», tối đa 50 dòng; gõ thêm mã đơn để thu hẹp. Đơn chưa có hoá đơn thì chuyển đơn sang «Đã xác nhận», [xuất hoá đơn](./xuat-hoa-don.md), rồi gán. Hoá đơn đang «Quá hạn» không hiện ở đây: báo Quản trị.
- **Gán nhầm:** ở dòng «Đã khớp», bấm «Gỡ», đọc hộp "Gỡ giao dịch {số} khỏi hoá đơn {mã}?" rồi bấm «Gỡ giao dịch». Tiền rời hoá đơn, phiếu chuyển khoản bị xoá, dòng về «Chưa khớp đơn» để gán lại.
- **Dòng «Bỏ qua»:** đó là tiền ra, chỉ lưu để tra cứu, không gán.
- **Không thấy khoản tiền khách báo:** bấm «Đồng bộ SePay» để kéo lại giao dịch 7 ngày gần nhất. Vẫn không có thì báo Quản trị.

## Chốt sổ 14 giờ và mở khoá

- Phiếu và sao kê của một ngày khoá lúc 14:00 ngày hôm sau; ngày Thứ Bảy khoá lúc 14:00 Thứ Hai. Ngày lễ không được tính riêng.
- Sao kê đã khoá thì không «Gán hoá đơn», không «Gỡ». Phiếu đã khoá thì không phân bổ, thu hồi, sửa, huỷ, xoá. Dòng sắp khoá có chip "Khoá sau {…}".
- Cần làm trên dòng đã khoá: nhờ Quản trị bấm «Mở khoá», ghi «Lý do mở khoá» từ 10 ký tự trở lên, rồi bấm «Mở khoá dòng này» (sao kê) hoặc «Mở khoá phiếu này» (phiếu). Mở khoá có hiệu lực đến hết hôm nay; mỗi lần mở được ghi lại kèm tên và lý do.

## Huỷ một phiếu ghi sai (Quản trị)

1. Mở phiếu ở danh sách «Thanh toán».
2. Phiếu đã trừ vào hoá đơn: bấm «Thu hồi phân bổ», xác nhận hộp "Thu hồi TOÀN BỘ phân bổ của thanh toán này?". Tiền rời hoá đơn, hoá đơn tự tính lại.
3. Bấm «Sửa», chọn «Trạng thái» là «Đã huỷ», bấm «Lưu thay đổi».

Chưa thu hồi phân bổ mà huỷ thì máy chủ báo "Thanh toán đã có phân bổ — đảo phân bổ trước khi huỷ".

## Đối soát Payoo

Nút «Đối soát Payoo» mở hộp «Đối soát sao kê Payoo»: so phiếu thu thẻ với sao kê của cổng Payoo. Chọn file sao kê (.xlsx) tải từ cổng Payoo, xem trước rồi bấm «Nhập {n} giao dịch». Hệ thống tự gắn phiếu nào khớp đúng một giao dịch theo số tiền và ngày. Bảng bên dưới liệt kê phiếu Payoo chưa có sao kê đối ứng.

## Những chỗ dễ vướng

| Bạn thấy | Làm gì |
|---|---|
| "Hoá đơn không ở trạng thái nhận thanh toán (draft/cancelled)" khi bấm «Ghi nhận» | Hoá đơn đã chọn còn «Nháp» hoặc đã huỷ. Nhờ người có quyền sửa hoá đơn chuyển nó sang «Đã phát hành», hoặc chọn hoá đơn khác |
| "Thanh toán và hoá đơn khác khách hàng — không thể phân bổ" | Khách ở ô «Khách hàng» khác khách của hoá đơn. Chọn lại cho khớp |
| "Chỉ khớp được vào hoá đơn Nháp hoặc chưa thu đủ" | Hoá đơn đã thu đủ hoặc đã huỷ. Chọn hoá đơn khác, hoặc báo Quản trị |
| Gỡ một sao kê cũ thì báo phiếu thu đã chốt sổ | Quản trị mở khoá cả phiếu đó ở danh sách «Thanh toán», rồi gỡ lại |

> **Phần mềm hiện tại:**
> - Form ghi tay không có ô ngày: ngày thu là hôm nay, «Người ghi» để trống. Ghi cho khoản thu ngày trước thì nhờ Quản trị «Sửa» ngày sau khi ghi.
> - Vì «Người ghi» trống, lọc «Của tôi» không ra phiếu bạn ghi tay.
> - Ô tìm khớp mã phiếu và ghi chú, không khớp tên khách đã gắn. Ghi tên khách hoặc mã đơn vào «Ghi chú» để sau dễ tìm.
> - Ba thẻ số đầu màn tính trên mọi phiếu, không theo bộ lọc.
> - Lưu bộ lọc yêu thích ở danh sách «Thanh toán» hiện báo "Không lưu được bộ lọc yêu thích".
> - Màn sao kê mặc định lọc một tài khoản nhận tiền. Không thấy giao dịch thì bỏ lọc «Số tài khoản».

__Xử lý khi lỗi:__ [Khi khách đã chuyển tiền mà đơn chưa lên](./su-co-tien-chua-len.md).

__Liên quan:__ [Cấn trừ tiền thừa và đánh dấu đã thanh toán](./can-tru-va-danh-dau-da-thanh-toan.md) · [Xuất hoá đơn cho đơn đã xác nhận](./xuat-hoa-don.md) · [Đơn, hoá đơn và tiền về khớp nhau thế nào](./don-hoa-don-va-tien-ve.md) · [Trạng thái của đơn, hoá đơn, thanh toán](./trang-thai-don-hoa-don-thanh-toan.md)
