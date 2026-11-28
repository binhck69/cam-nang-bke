# Khi không tạo, sửa, huỷ được đơn hoặc hoá đơn

> Tra câu báo khi tạo, sửa, huỷ, xoá đơn hàng và khi xuất, sửa, cấn trừ, huỷ hoá đơn. Câu báo bắt đầu bằng "Lỗi: " thì tra phần chữ phía sau.

## Tạo đơn

| Bạn thấy | Vì sao | Làm gì |
|---|---|---|
| Hộp «Nên tạo đơn từ Cơ hội bán hàng» | Bạn bấm «Tạo đơn hàng» ở màn «Đơn hàng». Đơn nên đi từ cơ hội để gắn đúng nguồn khách | Bấm «Đi tới Cơ hội» rồi tạo đơn từ chi tiết cơ hội, hoặc «Vẫn tạo tại đây» và chọn ô «Cơ hội» |
| "Vui lòng chọn hồ sơ khách hàng" | Chưa chọn khách | Gõ tên hoặc SĐT ở ô «Hồ sơ khách hàng», hoặc bấm «Mới» để tạo hồ sơ |
| "Vui lòng chọn Cơ hội bán hàng cho đơn" | Đơn mới bắt buộc gắn một cơ hội | Gõ mã cơ hội hoặc tên khách ở ô «Cơ hội» |
| "Vui lòng nhập ít nhất 1 sản phẩm/khoá học" | Đơn chưa có dòng nào | Bấm «Thêm khoá học», chọn sản phẩm |
| "Dòng "{tên}" chưa chọn sản phẩm từ danh mục. Hãy chọn đúng sản phẩm ở ô Sản phẩm/Khoá học — gõ tay tên sẽ làm mất mã hàng trên file kế toán." | Dòng được gõ tay tên, không chọn từ danh mục | Xoá chữ đã gõ, chọn sản phẩm trong gợi ý của ô «Sản phẩm / tên trên đơn». Không có sản phẩm cần bán thì nhờ Quản trị thêm |
| "Dòng tặng "{tên}" chưa chọn lý do tặng." · "Dòng tặng "{tên}" phải chiết khấu 100% (thành tiền = 0)." · "Dòng tặng "{tên}" phải có đơn giá là giá bán của sản phẩm — để 0 là mất dấu giá trị đã tặng." | Dòng có tick «🎁 Vé tặng» chưa đủ điều kiện | Chọn lý do tặng, để đơn giá bằng giá bán, «CK (%)» là 100. Xem [Tặng vé cho khách](./tang-ve.md) |
| "Sản phẩm "{tên}" đang có giá bán 0đ nên vốn đã miễn phí — không đánh dấu vé tặng được. …" | Sản phẩm 0 đ thì không cần đánh dấu tặng | Bỏ tick «🎁 Vé tặng». Cần ghi giá trị đã tặng thì nhờ Quản trị nhập giá bán cho sản phẩm |
| "Combo "{tên}" chưa có sản phẩm nào đang bán" | Các sản phẩm trong combo đã ngừng bán | Chọn từng sản phẩm lẻ, hoặc nhờ Quản trị sửa combo |
| "Thiếu sản phẩm CAM-KET — không tách được dòng cam kết. Tạo sản phẩm này trước khi bán." | Sản phẩm có tiền cam kết nhưng hệ thống thiếu sản phẩm cam kết | Báo Quản trị |
| Hộp «Xác nhận đơn hàng trước khi tạo» | Đơn có dòng sự kiện chưa chọn «Sự kiện», hoặc có dòng SL lớn hơn 1 | Bấm «Quay lại sửa» để chọn «Sự kiện». Đúng ý thì «Xác nhận và lưu»; dòng chưa có sự kiện, khi trả đủ, được gán sự kiện của sản phẩm nếu có, không thì vào hàng chờ «Cần xếp lớp» |

## Sửa đơn

| Bạn thấy | Vì sao | Làm gì |
|---|---|---|
| Chữ «Đã hoàn tất — khoá sửa», «Đã thu 1 phần — khoá sửa» hoặc «Đơn tặng — khoá sửa» thay cho nút «Sửa» | Đơn đã thu tiền hoặc đơn tặng đã chốt. Chỉ Quản trị sửa được | Nhờ Quản trị. Khách bỏ thì huỷ đơn |
| "🔒 Đơn đã xác nhận — đã khoá chỉnh sửa. Chỉ có thể huỷ đơn." · "Đơn đã xác nhận — đã khoá, chỉ có thể huỷ" | Đơn «Đã xác nhận» bị khoá với người không phải Quản trị | Như trên |
| "Đơn đã xác nhận — đã khoá, không thể sửa (chỉ có thể huỷ; Quản trị viên được sửa trực tiếp)" | Bạn đổi «Kênh», «Người phụ trách» hay «Tổng tiền» trên dòng của đơn đã xác nhận. Đơn đã khoá mọi ô | Nhờ Quản trị |
| "Bạn không có quyền sửa giá trị tiền — vui lòng nhờ Trưởng nhóm hoặc Quản trị viên." | Sửa thẳng ô «Tổng tiền» cần quyền «Sửa giá trị tiền». Theo bảng quyền hiện tại, Trưởng nhóm và Quản trị có | Đơn còn «Báo giá», «Đã gửi»: sửa «Đơn giá (₫)», «CK (%)» trong form «Sửa đơn hàng», tổng tự tính lại. Hoặc nhờ Trưởng nhóm, Quản trị |
| "Trạng thái "Hoàn tất" do hệ thống tự đặt theo hoá đơn — không đặt tay" | «Hoàn tất» chỉ đến khi thu đủ | Ghi tiền khách đã trả, xem [Ghi thanh toán tay và gán sao kê ngân hàng](./ghi-thanh-toan-va-gan-sao-ke.md) |
| "Không thể chuyển trạng thái đơn từ "{cũ}" sang "{mới}"" | Bước chuyển không được phép. «Báo giá», «Đã gửi» đổi qua lại và lên «Đã xác nhận»; «Đã xác nhận» chỉ còn sang «Đã huỷ», trừ Quản trị sửa đè khi xử lý dữ liệu lỗi | Chọn đúng bước kế tiếp |
| "Đơn đã huỷ — không đổi được trạng thái. Tạo đơn mới nếu cần dùng lại." | Đơn huỷ không mở lại được | Tạo đơn mới từ cơ hội |

## Huỷ, xoá đơn

| Bạn thấy | Vì sao | Làm gì |
|---|---|---|
| "Đơn còn hoá đơn chưa huỷ — huỷ các hoá đơn của đơn trước khi huỷ đơn" · "… trước khi xoá" | Đơn còn hoá đơn đang hiệu lực | Huỷ hết hoá đơn của đơn ở màn «Hoá đơn» (tiền đã thu về quỹ tiền thừa của khách), rồi huỷ đơn. Xem [Điều chỉnh hoặc huỷ hoá đơn](./dieu-chinh-hoac-huy-hoa-don.md) |
| Đơn «Đã xác nhận» không có lựa chọn «Đã huỷ» · "Đơn đã xác nhận/đã thu — cần quyền Huỷ đơn (mặc định Quản trị viên; …)" | Huỷ đơn đã xác nhận hoặc đã thu cần quyền «Huỷ» ở hàng «Đơn hàng», và vai của bạn chưa được cấp | Nhờ Quản trị bật quyền «Huỷ» ở «Cài đặt › Phân quyền» cho vai cần dùng, tải lại trang rồi huỷ lại |
| "Bạn không có quyền huỷ đơn hàng" | Huỷ đơn «Báo giá», «Đã gửi» chưa thu cần quyền «Sửa» đơn hàng | Nhờ người phụ trách đơn hoặc Trưởng nhóm |
| "Cần chọn lý do huỷ đơn" | Chưa chọn lý do | Chọn một lý do; chọn «Khác» thì ghi lý do cụ thể |
| Chữ "Chỉ admin được huỷ đơn" trên form sửa đơn | Chữ này hiện cho mọi người không phải Quản trị | Đơn «Báo giá», «Đã gửi» chưa thu vẫn huỷ được nếu bạn sửa được đơn |
| "Đơn đã hoàn tất — không thể xoá (chỉ có thể huỷ)" | Đơn đã thu đủ không xoá được. Riêng Quản trị xoá được sau khi huỷ hết hoá đơn của đơn, chỉ để dọn dữ liệu lỗi | Dùng huỷ |
| Bấm «Xoá» rồi báo lỗi, đơn vẫn còn | Xoá đơn cần quyền «Xoá» ở hàng «Đơn hàng». Theo bảng quyền hiện tại, Trưởng nhóm và Quản trị có | Đơn nháp chưa thu: nhờ Trưởng nhóm. Đơn đã thu tiền thì dùng Huỷ, không dùng Xoá. Xem [Huỷ đơn, hoặc xoá đơn nháp](./huy-hoac-xoa-don.md) |

## Xuất hoá đơn

| Bạn thấy | Vì sao | Làm gì |
|---|---|---|
| Không thấy nút «Xuất hoá đơn» | Đơn chưa ở «Đã xác nhận», đã «Hoàn tất», hoặc tổng 0 đ | Xác nhận đơn trước. Đơn «Hoàn tất» không xuất thêm |
| "Đơn đã xuất hoá đơn đủ giá trị — không còn phần nào để xuất." | Mọi phần của đơn đã có hoá đơn, kể cả hoá đơn tự lập khi tiền về | Xem các hoá đơn ở khối «Dòng tiền» của đơn. Cần lập lại thì nhờ Trưởng nhóm, Quản trị huỷ hoá đơn sai trước |
| "Vượt quá phần còn lại chưa xuất hoá đơn ({số})" | Số trả trước lớn hơn «Còn lại chưa xuất» | Gõ số nhỏ hơn, hoặc chọn «Hoá đơn thông thường» |
| "Không tải được hoá đơn đã xuất của đơn" | Lỗi tải dữ liệu | Đóng hộp, mở lại |
| "Dòng "{tên}": {số} vượt mức còn được xuất {trần}." | Số ở cột «Phân bổ vào hoá đơn này» lớn hơn «Còn được xuất» | Giảm số của dòng đó |
| "Tổng phân bổ phải lớn hơn 0 — muốn bỏ hẳn hoá đơn thì dùng Huỷ hoá đơn." · "Chọn ít nhất 1 sản phẩm để xuất hoá đơn" · "Số tiền hoá đơn phải lớn hơn 0" | Mọi dòng đang là 0 | Gõ số tiền cho ít nhất một dòng |
| "Vui lòng nhập tên khách hàng" | Ô «Khách hàng» trống | Gõ tên khách |
| "Chỉ xuất hoá đơn khi đơn ở trạng thái Đã xác nhận (đơn Hoàn tất không xuất thêm)" | Đơn vừa đổi trạng thái trong lúc bạn mở form, vd tiền về đủ nên đơn sang «Hoàn tất» | Mở lại đơn, kiểm trạng thái và khối «Dòng tiền» |
| "Nguồn quỹ tiền thừa không hợp lệ cho khách hàng này" | Khoản thu chọn để cấn không còn dư, hoặc không thuộc khách này | Chọn khoản khác, hoặc để "Tự động — cấn từ khoản cũ → mới" |

## Sửa, huỷ hoá đơn

| Bạn thấy | Vì sao | Làm gì |
|---|---|---|
| Bấm «Sửa», «Cấn trừ», «Trang public», «Huỷ HĐ» hoặc đổi ô trên dòng rồi báo lỗi, không lưu | Theo bảng quyền hiện tại, Tư vấn viên chỉ xem và xuất hoá đơn. Sửa, cấn trừ, huỷ và gửi trang hoá đơn cần quyền «Sửa» hoá đơn | Nhờ Trưởng nhóm hoặc Quản trị |
| Dòng ghi «Đã khoá»; chi tiết ghi "Đã thanh toán — hoá đơn đã khoá" · "Hoá đơn đã thanh toán — không thể sửa" | Hoá đơn đã thanh toán chỉ Quản trị sửa, huỷ | Nhờ Quản trị |
| "Hoá đơn có dòng sản phẩm — giá trị phải bằng tổng phân bổ các dòng ({số} đ). Đổi số tiền bằng cột Phân bổ hoặc Hạ về số đã thu." | Bạn sửa ô «Giá trị» của hoá đơn lập từ đơn | Nhờ Quản trị hạ về số đã thu hoặc chia lại phân bổ |
| "Hoá đơn không ở trạng thái nhận thanh toán" | Cấn trừ vào hoá đơn «Nháp» hoặc «Đã huỷ» | Chuyển hoá đơn sang «Đã phát hành» rồi cấn |
| "Hoá đơn chưa phát hành — không thể đánh dấu đã thanh toán" | Hoá đơn đang «Nháp» | Chuyển «Đã phát hành» trước |
| "Hoá đơn chưa gắn khách hàng — không có quỹ tiền thừa" | Đơn của hoá đơn chưa gắn hồ sơ khách | Nhờ Quản trị gắn hồ sơ khách cho đơn |
| "Khách không có quỹ tiền thừa — hãy tạo Thanh toán để cấn trừ trước." · "Nguồn đã chọn chỉ cấn được {số} — chưa đủ phần thiếu. Chọn nguồn khác hoặc tạo thêm Thanh toán." · "Hoá đơn {mã} còn thiếu {số}đ và quỹ tiền thừa của khách không đủ để cấn trừ. …" | Quỹ tiền thừa không đủ phần còn thiếu | Khách đã trả thật thì ghi phiếu thu, xem [Ghi thanh toán tay và gán sao kê ngân hàng](./ghi-thanh-toan-va-gan-sao-ke.md). Chưa trả thì để hoá đơn ở «Đã phát hành» |
| "Ghi lý do điều chỉnh (ít nhất 5 ký tự)." · "Ghi lý do chia lại phân bổ (ít nhất 5 ký tự)." | Thiếu lý do | Gõ lý do đủ 5 ký tự |
| "Hoá đơn chưa thu đồng nào — dùng Huỷ hoá đơn." | Hoá đơn chưa có tiền thì không hạ | Huỷ hoá đơn |
| "Σ phân bổ các dòng ({số}) thấp hơn số đã thu ({số}) — dùng Chia lại phân bổ để sửa dòng trước." | Tiền trên các dòng chưa khớp số đã thu | Chia lại phân bổ trước, rồi hạ |
| "Đơn {mã} đã Hoàn tất — không hạ hoá đơn của đơn đã hoàn tất…" | Đơn đã thu đủ thì không hạ hoá đơn | Báo Quản trị xem cách xử lý |
| "Hoá đơn có {n} dòng chưa có số phân bổ riêng…" | Hoá đơn dữ liệu cũ | Báo Quản trị |
| "Hoá đơn {mã} vừa đổi số đã thu (nay {số}) — mở lại hộp xác nhận để xem số mới." · "Hoá đơn {mã} vừa thay đổi (giá trị {số}, đã thu {số}) — mở lại form để xem số mới." | Tiền vừa về hoặc người khác vừa sửa trong lúc bạn mở hộp | Đóng hộp, mở lại, kiểm số mới rồi làm lại |
| "huỷ: {a}/{n} thành công — dòng lỗi giữ nguyên (HĐ khoá/không quyền)" | Có hoá đơn đã thanh toán, hoặc bạn không có quyền | Hoá đơn đã thanh toán thì nhờ Quản trị |
| Lỡ chọn «Đã huỷ» ở ô «Trạng thái» | Ô lưu ngay, không hỏi | Bấm «Hoàn tác» trên lời báo trong 8 giây, rồi kiểm «Đã thu». Chưa về như cũ thì báo Quản trị gắn lại tiền từ phiếu thu |

## Lỗi chung

| Bạn thấy | Vì sao | Làm gì |
|---|---|---|
| "Không tìm thấy đơn hàng {mã}" · "Không tìm thấy hoá đơn {mã}" | Bản ghi nằm ngoài phạm vi xem của bạn, hoặc đã bị xoá | Nhờ người phụ trách hoặc Trưởng nhóm kiểm |
| "Không lưu được bộ lọc yêu thích" ở màn «Hoá đơn» | Lưu bộ lọc ở màn này cần quyền «Sửa» hoá đơn | Chọn lại bộ lọc mỗi lần, hoặc nhờ Quản trị cấp quyền |
| Quản trị vừa cấp quyền mà bạn vẫn bị chặn | Màn nạp quyền lúc mở app; đổi chức danh thì phải đăng nhập lại | Tải lại trang (F5). Vừa đổi chức danh thì đăng xuất rồi đăng nhập lại |
| "Phiên đăng nhập đã hết hạn, vui lòng đăng nhập lại" | Phiên làm việc hết hạn | Đăng nhập lại, làm lại thao tác chưa lưu |
| "Không kết nối được máy chủ" | Mất mạng hoặc máy chủ đang bận | Kiểm mạng rồi thử lại; vẫn lỗi thì báo Quản trị |

__Liên quan:__ [Xuất hoá đơn cho đơn đã xác nhận](./xuat-hoa-don.md) · [Cấn trừ tiền thừa và đánh dấu đã thanh toán](./can-tru-va-danh-dau-da-thanh-toan.md) · [Sửa và xác nhận đơn](./sua-va-xac-nhan-don.md) · [Quyền theo vai và phạm vi xem](../bat-dau/tra-cuu-quyen-theo-vai.md)
