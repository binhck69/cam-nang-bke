# Gửi mã QR, link thanh toán hoặc link thẻ cho khách

> Gửi cho khách cách trả tiền: mã QR chuyển khoản, link trang thanh toán, hoặc link trả thẻ qua Payoo. Dành cho tư vấn viên.

__Khi nào dùng:__ đơn đã lập và khách sẵn sàng trả. Nên dùng QR hoặc link: tiền về là hệ thống tự ghi lên đơn, kế toán không phải gán tay.

__Trước khi bắt đầu:__ ai xem được đơn đều gửi được. Hai nút «Thanh toán QR» và «Link Payoo» chỉ hiện khi đơn có «Mã thanh toán» DH…, chưa huỷ và «Tổng tiền đơn» lớn hơn 0. Đơn 0 đ thì chân chi tiết đơn ghi "Thêm khoá học để mở thanh toán". Kiểm dòng sản phẩm và sự kiện trước khi gửi: tiền về là đơn tự «Đã xác nhận» và khoá sửa.

## Gửi mã QR hoặc link thanh toán

1. Mở chi tiết đơn, bấm «Thanh toán QR».
   → *Kết quả:* hộp «Thanh toán QR (SePay)», dòng phụ "Mã thanh toán {mã}", các số «Tổng», «Đã thu», «Còn» và mã QR.
2. Khách ở cạnh bạn: cho khách quét QR bằng app ngân hàng. Số tiền và nội dung tự điền.
3. Khách ở xa: bấm «Copy link», dán vào Zalo hoặc email gửi khách.
   → *Kết quả:* báo "Đã copy link thanh toán — gửi cho khách qua Zalo/email".
4. Muốn chờ tiền về thì để hộp mở. Hộp tự cập nhật vài giây một lần; khách trả đủ thì hiện "Đã nhận đủ thanh toán".

QR luôn ghi số **còn lại**, không phải tổng đơn. Khách trả một phần rồi mở lại link thì thấy số còn phải trả.

## Gửi link trả thẻ (Payoo)

1. Trong chi tiết đơn, bấm «Link Payoo».
   → *Kết quả:* báo "Đã copy link thanh toán THẺ — hiệu lực 30 phút, gửi ngay cho khách".
2. Dán link gửi khách ngay. Khách trả bằng thẻ Visa/Mastercard, tài khoản ngân hàng, Apple Pay, Samsung Pay hoặc Google Pay.
3. Quá 30 phút khách chưa trả: bấm «Link Payoo» lần nữa để có link mới.

Link thẻ giữ đúng số còn lại tại lúc bạn bấm. Đã gửi link thẻ thì dặn khách chỉ trả một cách; trả thêm bằng chuyển khoản thì phần dư vào quỹ tiền thừa của khách.

Khách mở link trang thanh toán (bước «Copy link» ở trên) cũng thấy nút «Thanh toán qua Payoo» khi công ty bật thanh toán thẻ.

## Khách thấy gì trên trang thanh toán

| Trang hiện | Nghĩa | Bạn làm gì |
|---|---|---|
| "Thanh toán học phí", với «Tổng học phí», «Đã thanh toán», «Cần thanh toán» và mã QR | Đơn còn phải trả. Cuối trang ghi "Đang chờ thanh toán — trang tự cập nhật khi nhận được tiền" | Chờ khách trả |
| "Đã nhận thanh toán" | Khách đã trả đủ | Không cần làm gì; đơn thành «Hoàn tất» |
| "Đơn hàng đã huỷ" | Đơn đã bị huỷ, kể cả tự huỷ sau 14 ngày (mặc định) | Lập đơn mới, gửi link mới |
| "Thanh toán chưa thành công" | Khách huỷ, hoặc thẻ bị từ chối ở Payoo | Khách bấm «Thử thanh toán lại qua Payoo» hoặc «Chọn cách khác (quét QR chuyển khoản)». Khách báo đã bị trừ tiền thì dặn đừng trả lại, xem [Khi khách đã chuyển tiền mà đơn chưa lên](./su-co-tien-chua-len.md) |
| "Không tìm thấy đơn thanh toán" | Mã sai, đơn chưa có giá trị, hoặc mạng chập chờn | Kiểm đơn có sản phẩm và tổng lớn hơn 0 rồi gửi lại link; bảo khách tải lại trang |

## Khách tự chuyển khoản, không quét QR

Dặn khách ghi **đúng mã thanh toán DH…** vào nội dung chuyển khoản, viết liền, không chèn dấu cách giữa các số. Trang thanh toán cũng nhắc "Nếu chuyển khoản thủ công, ghi đúng nội dung: {mã}", kèm nút «Copy». Thiếu hoặc sai mã thì tiền nằm chờ ở sao kê, kế toán phải gán tay.

> **Phần mềm hiện tại:**
> - Link trang thanh toán không hết hạn. Nó chỉ chuyển sang "Đơn hàng đã huỷ" khi đơn bị huỷ.
> - Số trên QR đọc theo giá trị đơn lúc khách mở trang: sửa giá trị đơn thì số trên QR đổi theo, mã thanh toán giữ nguyên.
> - Trang báo "Không tìm thấy đơn thanh toán", kèm câu "…không hợp lệ hoặc đơn đã bị xoá", cả khi đơn chưa có giá trị hoặc mạng chập chờn. Khách dễ tưởng đơn bị xoá; hãy giải thích và gửi lại link.
> - Khách chuyển dư thì trang báo phần dư "sẽ được ghi vào ví"; thực tế phần dư vào quỹ tiền thừa của khách, xem [Đơn, hoá đơn và tiền về khớp nhau thế nào](./don-hoa-don-va-tien-ve.md).

__Xử lý khi lỗi:__ [Khi khách đã chuyển tiền mà đơn chưa lên](./su-co-tien-chua-len.md).

__Liên quan:__ [Tạo đơn từ cơ hội](./tao-don-tu-co-hoi.md) · [Ghi thanh toán tay và gán sao kê ngân hàng](./ghi-thanh-toan-va-gan-sao-ke.md) · [Đơn, hoá đơn và tiền về khớp nhau thế nào](./don-hoa-don-va-tien-ve.md)
