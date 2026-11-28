# Tặng vé cho khách

> Tặng vé sự kiện miễn phí mà vẫn ghi lại giá trị đã tặng và lý do tặng. Dành cho tư vấn viên và trưởng nhóm.

__Khi nào dùng:__ khách được mời dự miễn phí: học viên cũ, khách mời, đối tác, học bù… Sản phẩm vốn có giá bán 0 đ thì không cần đánh dấu tặng, cứ lập đơn bình thường.

__Trước khi bắt đầu:__ bạn cần quyền thêm hoặc sửa đơn hàng. Theo bảng quyền hiện tại, Tư vấn viên, Trưởng nhóm và Quản trị đều có. Sản phẩm phải có giá bán lớn hơn 0 và đã gắn sự kiện. Đơn tặng lưu ở «Đã xác nhận» là chạy ngay những việc không hoàn tác được, nên kiểm kỹ khách, sự kiện và số vé trước khi lưu.

## Các bước

1. Mở form «Tạo đơn hàng» từ cơ hội của khách, chọn sản phẩm và «Sự kiện» như ở [Tạo đơn từ cơ hội](./tao-don-tu-co-hoi.md). Mỗi suất là một vé: SL 2 là tặng 2 vé.
2. Ở dòng cần tặng, tích «🎁 Vé tặng».
   → *Kết quả:* «Đơn giá (₫)» giữ giá bán của sản phẩm, «CK (%)» thành 100 và bị khoá, «Thành tiền» về 0. «Trạng thái» đang «Báo giá» tự chuyển «Đã xác nhận».
3. Chọn lý do ở ô «— Chọn lý do tặng (bắt buộc) —». Danh sách mặc định: «Tặng học viên cũ», «Khách mời», «Đối tác / hợp tác», «Học lại / bù buổi», «Nội bộ / nhân sự», «Chính sách đặc biệt». Dòng tặng thêm sau tự lấy lý do của dòng tặng trước.
   → *Kết quả:* cạnh ô lý do hiện "Giá trị tặng {số}".
4. Đọc băng tím đầu khối sản phẩm, "🎁 Đơn có {n} vé tặng · giá trị quy đổi {số}", kèm một trong hai câu:
   - cả đơn 0 đ: "— lưu ở trạng thái Đã xác nhận là đơn tự Hoàn tất, xuất hoá đơn 0đ và sinh vé; trưởng nhóm nhận thông báo."
   - đơn còn dòng có phí: "— đơn còn phần có phí, vé tặng ra cùng lúc khi thu đủ." Thực tế vé tặng ra ngay khi một dòng có phí được trả đủ, không chờ cả đơn.
5. Bấm «Tạo đơn» (hoặc «Lưu thay đổi» khi sửa đơn).
6. Đơn 0 đ ở «Đã xác nhận» thì hộp «Xác nhận tặng {n} vé» hiện ra, ghi giá trị quy đổi và ba việc chạy ngay, không hoàn tác được:
   - sinh {n} vé thật và ghi danh học viên vào lớp;
   - gửi tin nhắn cho người nhận, đã gửi thì không thu hồi được;
   - đóng dấu Ngày chốt cho cơ hội, không gỡ được.

   Bấm «Tôi hiểu, tạo vé tặng» nếu mọi thứ đúng, hoặc «Quay lại» để sửa.
   → *Kết quả:* đơn ở «Vé tặng», có hoá đơn 0 đ và vé. Trưởng nhóm cùng đội nhận chuông "🎁 {người tặng} vừa tặng {n} vé — {khoá} · giá trị {số} đ · lý do {lý do}".

Chưa muốn chốt ngay thì bấm lại «Báo giá» ở ô «Trạng thái» trước khi lưu. Đơn chỉ chốt và ra vé khi bạn chuyển sang «Đã xác nhận». Đơn «Báo giá» bỏ đó quá 14 ngày (mặc định) sẽ tự huỷ.

## Những chỗ dễ vướng

| Bạn thấy | Làm gì |
|---|---|
| "Dòng tặng "{tên}" chưa chọn lý do tặng." | Chọn lý do ở ô ngay dưới dòng |
| "Dòng tặng "{tên}" phải có đơn giá là giá bán của sản phẩm — để 0 là mất dấu giá trị đã tặng." | Nhập lại «Đơn giá (₫)» bằng giá bán của sản phẩm |
| "Sản phẩm "{tên}" đang có giá bán 0đ nên vốn đã miễn phí — không đánh dấu vé tặng được. Cần ghi nhận giá trị thì nhập giá bán cho sản phẩm trước." | Bỏ tích «🎁 Vé tặng» và lập đơn thường, hoặc nhờ Quản trị nhập giá bán cho sản phẩm |
| "⚠ Khác giá bán SP ({giá})" cạnh dòng tặng | Đơn giá đang khác giá bán hiện hành. Giá trị tặng ghi theo đơn giá bạn nhập; sửa lại nếu nhập nhầm |
| Muốn đổi CK của dòng tặng | Bỏ tích «🎁 Vé tặng». CK về 0 và lý do của dòng bị xoá |

## Tạo nhầm đơn tặng

Đơn tặng đã chốt bị khoá như đơn đã thu: chi tiết đơn ghi «Đơn tặng — khoá sửa». Tạo nhầm thì nhờ Quản trị huỷ hoá đơn 0 đ, rồi huỷ đơn; huỷ đơn cần quyền «Huỷ» ở hàng «Đơn hàng». Vé của đơn bị huỷ theo. Tin nhắn đã gửi và Ngày chốt của cơ hội thì không gỡ được. Xem [Huỷ đơn, hoặc xoá đơn nháp](./huy-hoac-xoa-don.md).

> **Phần mềm hiện tại:**
> - Lý do tặng do Quản trị cấu hình ở «Cài đặt › Lý do tặng vé». Danh sách ở bước 3 là mặc định; máy của bạn có thể khác.
> - Tích «🎁 Vé tặng» đẩy «Trạng thái» từ «Báo giá» lên «Đã xác nhận» ngay trên form, không hỏi.

__Liên quan:__ [Tạo đơn từ cơ hội](./tao-don-tu-co-hoi.md) · [Huỷ đơn, hoặc xoá đơn nháp](./huy-hoac-xoa-don.md) · [Đơn, hoá đơn và tiền về khớp nhau thế nào](./don-hoa-don-va-tien-ve.md)
