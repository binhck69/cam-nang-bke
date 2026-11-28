# Khi không đổi được level

> Tra lời báo khi đổi level, kéo thẻ Kanban hoặc chuyển cơ hội vào L6. Lời báo từ máy chủ thường hiện sau chữ "Lỗi: ".

## Không lên được L6

Hộp «Chưa chuyển sang L6 được» (tư vấn viên) hoặc «Cơ hội chưa đủ điều kiện L6» (trưởng nhóm, quản trị) ghi một trong các câu sau.

| Bạn thấy | Vì sao | Làm gì |
|---|---|---|
| "Cơ hội này chưa có đơn hàng nào. Hãy lập đơn và thu đủ phí — hệ thống sẽ tự chuyển sang L6 khi đơn Hoàn tất." | Cơ hội chưa có đơn | [Lập đơn](./tao-don-tu-co-hoi.md), gửi mã thanh toán; tiền về đủ thì tự lên L6 |
| "Đơn {mã} đang ở trạng thái {trạng thái}, chưa thu đủ. L6 nghĩa là đã thu đủ phí. Thu đủ xong hệ thống tự chuyển." | Có đơn nhưng tiền chưa về đủ | Nhắc khách trả nốt. Khách đã chuyển mà đơn chưa lên: [Khi khách đã chuyển tiền mà đơn chưa lên](./su-co-tien-chua-len.md) |
| "Đơn {mã} không có hàng (giá gốc 0đ) nên không tính là đơn bán. Hãy thêm sản phẩm vào đơn và thu đủ phí." | Đơn không có sản phẩm, không phải vé tặng | Thêm sản phẩm vào đơn rồi thu tiền |
| "Đơn {mã} đã huỷ. Hãy lập đơn mới." | Chỉ còn đơn đã huỷ | Lập đơn mới |
| "Cơ hội mới chưa có đơn hàng nào. Hãy tạo ở giai đoạn trước, lập đơn và thu đủ phí — hệ thống sẽ tự chuyển sang L6 khi đơn Hoàn tất." | Chọn L6 ngay trong form tạo cơ hội | Tạo ở level trước rồi lập đơn |
| "{n}/{m} cơ hội chưa có đơn Hoàn tất (thu đủ phí). Ví dụ: …" | Đổi nhiều dòng một lượt, có cơ hội chưa đủ điều kiện | Tư vấn viên: bỏ tích các cơ hội đó rồi đổi lại. Trưởng nhóm, quản trị: ghi lý do để vượt cho cả lô |

Tư vấn viên không vượt được cổng này. Khách chuyển khoản thẳng mà kế toán chưa ghi tiền thì nhờ trưởng nhóm, hoặc đợi tiền vào đơn.

## Báo về lý do vượt

| Bạn thấy | Vì sao | Làm gì |
|---|---|---|
| "Lý do phải từ 10 ký tự — ghi rõ vì sao vẫn chuyển L6 khi chưa có đơn Hoàn tất." | Lý do ngắn quá | Ghi rõ hơn, từ 10 ký tự trở lên |
| "Lý do vượt phải từ 10 ký tự trở lên." | Như trên, máy chủ báo | Như trên |
| "Chỉ Trưởng nhóm hoặc Quản trị được đặt L6 khi chưa có đơn Hoàn tất. {câu thiếu gì}" | Máy chủ thấy tài khoản không có quyền vượt, vd quyền vừa bị đổi mà màn chưa nạp lại | Bấm F5 rồi thử lại; vẫn bị thì nhờ trưởng nhóm |
| Không có hộp hỏi, chỉ có "Lỗi: {câu thiếu gì}" và thẻ trở về chỗ cũ | Màn không kiểm trước được (mạng chập chờn); máy chủ vẫn chặn | Đọc câu thiếu gì ở bảng trên; trưởng nhóm thử lại để có hộp ghi lý do |

## Kéo thẻ Kanban, sửa ô trên bảng

| Bạn thấy | Vì sao | Làm gì |
|---|---|---|
| Thả thẻ mà thẻ đứng yên | Thả vào chính bậc của thẻ khi bậc đang gập; hoặc bấm «Huỷ» ở hộp "Chuyển sang «{bậc}»"; hoặc cổng L6 chặn | Đổi trong cùng bậc: bấm chip level trên thẻ. Sang bậc khác: thả vào cột khác và bấm «Chuyển» |
| Thẻ sang cột mới rồi nhảy về chỗ cũ, kèm "Lỗi: …" hoặc "Lỗi: không chuyển được giai đoạn" | Máy chủ từ chối | Đọc phần sau chữ "Lỗi:" và tra trang này |
| Ô «Level» trên bảng mờ, bấm vào lại mở chi tiết | Chưa tích ô đầu dòng | Tích ô đầu dòng rồi sửa |
| Đổi một ô «Level» mà nhiều cơ hội đổi theo | Các dòng đã tích nhận cùng level | Bỏ tích dòng không muốn trước khi sửa; đổi lại tay các dòng đổi nhầm |
| Không thấy nút «Hoàn tác» sau khi đổi | Chỉ đổi một dòng trên bảng mới có «Hoàn tác» trong 8 giây | Đổi lại level tay |

## Level không như mong đợi

| Bạn thấy | Vì sao | Làm gì |
|---|---|---|
| Đổi level trên chi tiết mở từ «Hộp thư», mở lại vẫn level cũ | Chi tiết mở từ Hộp thư chỉ để xem | Đổi ở màn «Cơ hội» |
| Cơ hội tự lên L5.1-Cọc phí hoặc L6A-Sale full phí | Tiền về một phần hoặc đủ; một dòng có sự kiện trả đủ và ra vé cũng đưa cơ hội lên L6 | Bình thường, không cần làm gì |
| Đưa ra khỏi L6 thì xác suất còn 50%, ngày chốt trống | Hệ thống tự đặt lại khi cơ hội rời L6 | Chỉnh lại xác suất nếu cần |
| Vào L6 xong có thêm một đơn «Báo giá» | Cơ hội chưa có đơn nào; hệ thống tự tạo đơn theo sản phẩm quan tâm | Mở đơn kiểm sản phẩm, giá rồi thu tiền như bình thường |
| Cơ hội Resale ghi "Chưa truy nguyên được — chưa có vé nguồn" | Cơ hội Resale chưa gắn vé cũ của khách | Không chặn đổi level. Bấm «Gắn vé nguồn» để bổ sung, xem [Đặt Resale và gắn vé nguồn](./dat-resale-va-ve-nguon.md) |
| "Tái bán phải chọn vé nguồn" | Đang đổi «Loại cơ hội» sang Resale mà chưa chọn vé; việc này lưu riêng, không phải do đổi level | Chọn vé rồi bấm «Lưu Resale», hoặc «Huỷ» để giữ Sale; đổi level sau |

## Khi đổi level qua file

| Bạn thấy | Vì sao | Làm gì |
|---|---|---|
| "Level không khớp (hoặc trùng tên): {…}" | Tên level trong file gõ sai | Chép đúng tên level từ file xuất |
| "Chưa đủ điều kiện L6: {câu thiếu gì}" | Qua file không ghi được lý do vượt | Thu đủ tiền trước, hoặc trưởng nhóm đổi tay trên màn kèm lý do |

__Liên quan:__ [Đổi level, và lên L6 khi chưa có đơn thu đủ](./doi-level.md) · [Rà cơ hội L6 thiếu đơn](./ra-co-hoi-l6-thieu-don.md) · [Level của cơ hội và hành trình tới L6](./level-va-hanh-trinh-co-hoi.md) · [Cập nhật cơ hội hàng loạt từ file, sửa UTM hàng loạt](./cap-nhat-hang-loat-tu-file.md)
