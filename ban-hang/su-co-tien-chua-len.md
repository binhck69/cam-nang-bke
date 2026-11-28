# Khi khách đã chuyển tiền mà đơn chưa lên

> Tra theo điều bạn thấy khi khách báo đã trả mà đơn vẫn «Chưa thu», thu thiếu, thu dư, hoặc trả thẻ không lên. Dành cho tư vấn viên và kế toán.

Bình thường, chuyển khoản ghi đúng mã DH… và tiền thẻ qua Payoo tự ghi lên đơn, không ai phải làm gì. Các ca dưới đây cần người xử lý. Gán tiền là việc của kế toán, xem [Ghi thanh toán tay và gán sao kê ngân hàng](./ghi-thanh-toan-va-gan-sao-ke.md).

## Khách chuyển khoản

| Bạn thấy | Vì sao | Làm gì |
|---|---|---|
| Khách báo đã chuyển, đơn vẫn «Chưa thu»; sao kê có dòng «Chưa khớp đơn» đúng số tiền | Nội dung chuyển khoản thiếu mã DH…, ghi sai mã, hoặc chèn dấu cách giữa các số | Báo kế toán kèm tên khách, số tiền, giờ chuyển. Kế toán bấm «Gán hoá đơn» vào hoá đơn của đơn. Đơn chưa có hoá đơn thì xác nhận đơn và xuất hoá đơn trước |
| Sao kê không có dòng nào khớp | Ngân hàng chưa báo về, hoặc tiền vào tài khoản khác tài khoản đang lọc | Kế toán bỏ lọc «Số tài khoản», bấm «Đồng bộ SePay». Vẫn không có thì xin khách ảnh biên lai, báo Quản trị |
| Đơn «Thanh toán 1 phần»; chi tiết đơn ghi "Còn nợ {số} / {tổng}" | Khách chuyển ít hơn số còn lại | Gửi lại link hoặc QR cho khách trả nốt: QR luôn ghi số còn lại. Cơ hội đã tự lên L5.1-Cọc phí, hoặc L6 nếu đã có dòng trả đủ ra vé |
| Chi tiết đơn ghi "Thu thừa {số} — đang ở quỹ tiền thừa của khách; …" | Khách chuyển nhiều hơn số còn lại | Phần dư đã tự trừ vào hoá đơn khác khách đang nợ; còn lại nằm ở quỹ, dùng bằng «Cấn trừ» cho đơn sau. Khách muốn lấy lại thì báo kế toán |
| Khách chuyển thêm cho đơn đã «Hoàn tất»; sao kê «Chưa khớp đơn» | Đơn đã thu đủ nên hệ thống không tự áp thêm | Hỏi khách khoản này trả cho việc gì, rồi báo kế toán xử lý |
| Khách chuyển cho đơn đã huỷ, kể cả đơn tự huỷ sau 14 ngày (mặc định); sao kê «Chưa khớp đơn» | Hệ thống không ghi tiền vào đơn đã huỷ | Khách vẫn mua thì lập đơn mới, báo kế toán gán khoản tiền vào hoá đơn của đơn mới. Khách không mua nữa thì báo kế toán |
| Trang thanh toán của khách báo "Đơn hàng đã huỷ" | Đơn đã bị huỷ, tay hoặc tự huỷ | Lập đơn mới, gửi link mới |
| Trang báo "Không tìm thấy đơn thanh toán" | Mã sai, đơn chưa có giá trị, hoặc mạng chập chờn | Kiểm đơn có sản phẩm và tổng lớn hơn 0, gửi lại link; bảo khách tải lại trang |

## Khách trả thẻ qua Payoo

| Bạn thấy | Vì sao | Làm gì |
|---|---|---|
| Trang báo "Thanh toán chưa thành công", nhưng khách nói thẻ đã bị trừ | Payoo chưa báo kết quả về kịp | Dặn khách **đừng thanh toán lại**. Hệ thống tự đối soát với Payoo và trang tự cập nhật. Sau khoảng một giờ đơn vẫn chưa lên thì báo kế toán kèm mã thanh toán DH… và giờ trả |
| Trang báo "Không kiểm tra được kết quả thẻ — trang sẽ tự cập nhật khi nhận được tiền." | Lúc khách quay về, trang chưa hỏi được Payoo | Chờ, làm như dòng trên |
| Link thẻ không dùng được nữa | Link thẻ chỉ có hiệu lực 30 phút | Bấm «Link Payoo» tạo link mới, hoặc khách bấm «Thanh toán qua Payoo» trên trang thanh toán |
| "Bạn thao tác quá nhanh — vui lòng dùng link thẻ đã tạo hoặc thử lại sau ít phút" | Đã tạo nhiều link thẻ cho cùng đơn trong vài phút | Dùng link vừa gửi, hoặc chờ vài phút rồi tạo lại |
| "Thanh toán thẻ chưa được bật" | Công ty chưa bật thanh toán thẻ | Gửi QR chuyển khoản cho khách |
| "Đơn không ở trạng thái chờ thanh toán" | Đơn hoặc hoá đơn đã thu đủ, hoặc đã huỷ | Đã thu đủ thì không cần link thẻ. Đã huỷ thì lập đơn mới |
| Đơn đã huỷ mà khách vẫn trả thẻ bằng link cũ còn hạn | Thẻ đã bị trừ nên hệ thống vẫn ghi phiếu thu; tiền nằm ở quỹ tiền thừa của khách | Báo kế toán xử lý |
| Khách vừa trả thẻ vừa chuyển khoản cho cùng đơn | Link thẻ giữ số tiền tại lúc tạo | Phần dư vào quỹ tiền thừa; khách muốn lấy lại thì báo kế toán |

## Khách trả tiền mặt

| Bạn thấy | Vì sao | Làm gì |
|---|---|---|
| Khách đã đưa tiền mặt, đơn vẫn «Chưa thu» | Tiền mặt không tự về | Kế toán ghi phiếu Thu ở «Thanh toán», chọn hoá đơn của đơn. Đơn chưa có hoá đơn thì xuất hoá đơn trước |
| Phiếu hiện «Nháp (chưa gắn khách)» | Phiếu ghi mà không gắn khách | Nhờ Quản trị «Sửa» phiếu, gắn khách |
| "Hoá đơn không ở trạng thái nhận thanh toán (draft/cancelled)" khi ghi phiếu | Hoá đơn đã chọn còn «Nháp» hoặc đã huỷ | Chuyển hoá đơn sang «Đã phát hành» rồi ghi lại, hoặc chọn hoá đơn khác |

## Khi kế toán gán sao kê

| Bạn thấy | Vì sao | Làm gì |
|---|---|---|
| Nút «Gán hoá đơn» có ổ khoá, rê chuột thấy "Sao kê đã chốt sổ — khoá từ {…}. Quản trị mở khoá từng dòng (có lý do) mới gán/gỡ được." | Đã qua 14:00 ngày sau ngày giao dịch | Nhờ Quản trị «Mở khoá» dòng đó, rồi gán |
| "Chỉ khớp được vào hoá đơn Nháp hoặc chưa thu đủ" | Hoá đơn đã chọn đã thu đủ hoặc đã huỷ | Chọn đúng hoá đơn còn nợ |
| "Đơn {mã} đã ghi thu đủ theo các hoá đơn hiện có — kiểm tra 'Rà soát thu ảo' (HĐ đã thu không có phân bổ) hoặc điều chỉnh trước khi gán thêm tiền" | Đơn đã ghi đủ tiền | Kiểm lại đúng đơn chưa; đúng thì báo Quản trị |
| Đã gán nhầm sang hoá đơn khác | Chọn nhầm dòng | «Gỡ» rồi gán lại đúng hoá đơn |

__Liên quan:__ [Gửi mã QR, link thanh toán hoặc link thẻ cho khách](./gui-qr-va-link-thanh-toan.md) · [Ghi thanh toán tay và gán sao kê ngân hàng](./ghi-thanh-toan-va-gan-sao-ke.md) · [Cấn trừ tiền thừa và đánh dấu đã thanh toán](./can-tru-va-danh-dau-da-thanh-toan.md) · [Đơn, hoá đơn và tiền về khớp nhau thế nào](./don-hoa-don-va-tien-ve.md)
