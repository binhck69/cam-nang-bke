# Huỷ đơn, hoặc xoá đơn nháp

> Huỷ đơn khách không mua nữa mà vẫn giữ lý do và lịch sử; chỉ xoá hẳn đơn nháp tạo nhầm. Dành cho tư vấn viên, trưởng nhóm và quản trị.

__Khi nào dùng:__

- **Huỷ:** khách đổi ý, trùng đơn, sai thông tin, chuyển khoá. Đơn huỷ vẫn nằm trong danh sách, kèm lý do, người huỷ và giờ huỷ.
- **Xoá:** chỉ cho đơn nháp tạo nhầm, chưa thu đồng nào và chưa có hoá đơn. Đơn đã thu tiền, đã có hoá đơn hay vé thì dùng Huỷ, không dùng Xoá.

__Trước khi bắt đầu:__ ai làm được tuỳ đơn đang ở đâu.

| Việc | Đơn | Cần quyền | Ai làm được |
|---|---|---|---|
| Huỷ | «Báo giá» hoặc «Đã gửi», chưa thu đồng nào | Sửa đơn hàng | Tư vấn viên, Trưởng nhóm, Quản trị (theo bảng quyền hiện tại) |
| Huỷ | «Đã xác nhận», đã thu một phần hay đủ, «Vé tặng» | Huỷ đơn hàng | Người được Quản trị cấp quyền «Huỷ» ở hàng «Đơn hàng» trong «Cài đặt › Phân quyền». Không thấy lựa chọn «Đã huỷ» thì nhờ Quản trị. |
| Xoá | Đơn nháp | Xoá đơn hàng | Trưởng nhóm, Quản trị (theo bảng quyền hiện tại) |

Đơn còn hoá đơn chưa huỷ thì phải huỷ hoá đơn trước. Việc này cần quyền sửa hoá đơn (theo bảng quyền hiện tại: Trưởng nhóm, Quản trị), xem [Điều chỉnh hoặc huỷ hoá đơn](./dieu-chinh-hoac-huy-hoa-don.md). Đơn đã thu tiền luôn có hoá đơn, vì tiền chỉ vào đơn qua hoá đơn.

## Huỷ đơn

1. Mở chi tiết đơn, bấm «Sửa», rồi ở ô «Trạng thái» bấm «Đã huỷ». Không thấy nút «Đã huỷ» nghĩa là bạn chưa có quyền huỷ đơn này.
   Cách khác: ở danh sách «Đơn hàng», tích ô đầu dòng, bấm ô «Trạng thái», chọn «Đã huỷ», rồi xác nhận câu "Huỷ đơn {mã}? Bước sau chọn lý do huỷ. …". Đơn đã thu tiền không có nút «Sửa» (trừ với Quản trị), nên huỷ bằng cách này.
   → *Kết quả:* hộp «Huỷ đơn {mã}» mở ra.
2. Chọn một lý do: «Khách đổi ý», «Trùng đơn», «Sai thông tin», «Chuyển khoá học», «Hoàn tiền», «Khác». Chọn «Khác» thì phải gõ lý do cụ thể; lý do khác thì ô ghi chú là tuỳ chọn.
3. Đơn đã thu tiền thì hộp ghi "Tiền đã thu {số} sẽ chuyển thành tiền thừa của khách." Đọc kỹ con số.
4. Bấm «Huỷ đơn». Đổi ý thì bấm «Không huỷ».
   → *Kết quả:* báo "Đã huỷ đơn {mã} — lý do: {lý do}". Đơn ở «Đã huỷ»; chi tiết đơn ghi "Lý do huỷ: {lý do}".

Khi đơn bị huỷ: vé của đơn bị huỷ theo, tiền đã thu về quỹ tiền thừa của khách, người phụ trách đơn nhận chuông báo nếu người huỷ là người khác. Đơn đã huỷ không mở lại được; khách mua lại thì lập đơn mới.

## Xoá đơn nháp

1. Kiểm đơn: đang «Báo giá» hoặc «Đã gửi», «Đã thu» bằng 0, khối «Dòng tiền» ghi "Chưa có hoá đơn — tiền về sẽ tự tạo biên nhận".
2. Ở chân chi tiết đơn, bấm «Xoá».
   → *Kết quả:* hộp «Xoá đơn hàng {mã}?».
3. Bấm «Xoá đơn hàng».
   → *Kết quả:* báo "Đã xoá đơn {mã}". Đơn biến mất khỏi danh sách và không khôi phục được.

Nút «Xoá» hiện cho mọi người, nhưng máy chủ chỉ nhận lệnh của người có quyền xoá đơn. Tư vấn viên muốn bỏ đơn nháp thì dùng Huỷ.

## Đơn tự huỷ

Đơn «Báo giá» chưa thu đồng nào, và đơn khách tự đăng ký trên trang đăng ký đã «Đã xác nhận» mà chưa thu, tự huỷ sau 14 ngày (mặc định) kể từ lúc tạo. «Ghi chú» của đơn có thêm "Tự huỷ — quá 14 ngày không thanh toán". Đơn «Đã gửi» và đơn đã có tiền không bị tự huỷ. Xem [Đơn, hoá đơn và tiền về khớp nhau thế nào](./don-hoa-don-va-tien-ve.md).

## Những chỗ dễ vướng

| Bạn thấy | Làm gì |
|---|---|
| "Đơn còn hoá đơn chưa huỷ — huỷ các hoá đơn của đơn trước khi huỷ đơn" | Huỷ hoá đơn của đơn ở màn «Hoá đơn» trước, rồi huỷ đơn |
| "Đơn đã xác nhận/đã thu — cần quyền Huỷ đơn …" | Đơn đã chốt hoặc đã có tiền. Báo Quản trị |
| "Bạn không có quyền huỷ đơn hàng" | Bạn thiếu quyền sửa đơn. Nhờ trưởng nhóm |
| "Cần chọn lý do huỷ đơn" | Chọn một lý do trong hộp |
| "Đơn đã hoàn tất — không thể xoá (chỉ có thể huỷ)" | Dùng Huỷ, không dùng Xoá |

> **Phần mềm hiện tại:**
> - Form sửa đơn luôn ghi "Chỉ admin được huỷ đơn" với người không phải Quản trị, kể cả khi bạn huỷ được đơn «Báo giá» hay «Đã gửi».
> - Tích nhiều dòng rồi chọn «Đã huỷ» chỉ huỷ đúng đơn bạn bấm; chưa huỷ hàng loạt được.
> - Đơn tự huỷ không có lý do huỷ và không báo chuông.
> - Lý do «Hoàn tiền» chỉ là lý do ghi lại; CRM không trả tiền ra ngoài. Tiền nằm ở quỹ tiền thừa của khách; trả lại tiền thì báo kế toán.

__Xử lý khi lỗi:__ [Khi không tạo, sửa, huỷ được đơn hoặc hoá đơn](./su-co-don-va-hoa-don.md).

__Liên quan:__ [Điều chỉnh hoặc huỷ hoá đơn](./dieu-chinh-hoac-huy-hoa-don.md) · [Sửa và xác nhận đơn](./sua-va-xac-nhan-don.md) · [Quyền theo vai và phạm vi xem](../bat-dau/tra-cuu-quyen-theo-vai.md) · [Đơn, hoá đơn và tiền về khớp nhau thế nào](./don-hoa-don-va-tien-ve.md)
