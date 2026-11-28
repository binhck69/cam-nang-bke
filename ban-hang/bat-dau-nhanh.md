# Bắt đầu nhanh: từ khách mới để lại số tới đơn thu đủ

> Đi một lượt từ đầu tới cuối với một khách mới: tạo cơ hội, ghi lần gọi, đổi level, lập đơn, gửi mã QR. Dành cho tư vấn viên, mất khoảng 5 phút.

__Tình huống:__ một khách gọi hotline lần đầu, số điện thoại chưa có trong CRM, muốn mua một khoá học và sẽ chuyển khoản.

## Bước 1. Tạo cơ hội

1. Vào «Cơ hội», bấm «Cơ hội mới».
   → *Kết quả:* hộp «Tạo cơ hội mới» mở ra.
2. Gõ số của khách vào «Số điện thoại», rồi bấm ra ngoài ô.
   - Khách đã có hồ sơ: form hiện "Đã gán KH: {tên}". Kiểm lại đúng người.
   - Không hiện gì: khách mới. Gõ tên khách vào «Tên cơ hội / Khách hàng». Khi lưu, hệ thống tự lập hồ sơ khách theo số điện thoại.
3. Chọn «Sản phẩm quan tâm». «Doanh thu dự kiến» tự bằng giá sản phẩm.
4. Kiểm «Level pipeline» là L0-Lead mới, chọn «Kênh» đúng nơi khách tới. «Người phụ trách» mặc định là bạn.
5. Bấm «Tạo cơ hội».
   → *Kết quả:* báo "Đã tạo cơ hội “{tên}”"; hộp đóng lại. Cơ hội mới nằm đầu danh sách «Cơ hội của tôi». Bấm vào để mở chi tiết.

## Bước 2. Ghi lại cuộc gọi vừa xong

1. Trong chi tiết cơ hội, chọn tab «Hoạt động».
2. Gõ ngắn nhu cầu của khách vào ô "Ghi chú nhanh về cuộc trao đổi…", bấm «Lưu».
   → *Kết quả:* báo "Đã lưu ghi chú"; dòng mới hiện trong tab.

## Bước 3. Đổi level sang Quan tâm

1. Ở khối Level, bấm nút «Đổi Level».
2. Gõ "L2" vào ô «Tìm Level…», chọn «L2.0-Quan tâm».
   → *Kết quả:* thẻ level của cơ hội đổi sang L2.0-Quan tâm.

## Bước 4. Lập đơn khi khách đồng ý mua

1. Trên thanh thao tác của chi tiết cơ hội, bấm «Tạo đơn hàng».
   → *Kết quả:* hộp «Tạo đơn hàng» mở ra, đã điền sẵn cơ hội, khách, người phụ trách và sản phẩm quan tâm.
2. Kiểm dòng sản phẩm: «Đơn giá (₫)», «SL», «CK (%)». Sản phẩm có nhiều sự kiện thì chọn đúng sự kiện ở ô «Sự kiện».
3. Để «Trạng thái» là «Báo giá», bấm «Tạo đơn».
   → *Kết quả:* báo "Đã tạo đơn hàng cho "{khách}""; chi tiết đơn mở ra.

Có dòng chưa chọn sự kiện thì hệ thống hỏi lại bằng hộp «Xác nhận đơn hàng trước khi tạo». Bấm «Quay lại sửa» để chọn sự kiện.

## Bước 5. Gửi mã QR cho khách

1. Trong chi tiết đơn, bấm «Thanh toán QR».
   → *Kết quả:* hộp «Thanh toán QR (SePay)» hiện mã QR với số tiền còn phải trả.
2. Bấm «Copy link», gửi link cho khách qua Zalo hoặc email.
   → *Kết quả:* báo "Đã copy link thanh toán — gửi cho khách qua Zalo/email".

Khách mở link thấy trang «Thanh toán học phí»: mã QR, số tiền và nội dung chuyển khoản đã điền sẵn.

## Bước 6. Kiểm tiền đã về

1. Khách chuyển xong thì hộp QR, nếu còn mở, tự chuyển sang "Đã nhận đủ thanh toán".
2. Mở lại đơn: đơn ở «Hoàn tất», khối «Dòng tiền» ghi "Đơn đã hoàn tất — đã thu đủ {số}".
3. Mở lại cơ hội: level đã tự lên L6A-Sale full phí.

Bạn đã đưa một khách mới từ cuộc gọi đầu tiên tới lúc thu đủ tiền.

__Đọc thêm từng bước:__ [Tạo cơ hội cho khách mới](./tao-co-hoi-khach-moi.md) · [Ghi chú nhanh và ghi hoạt động](./ghi-chu-va-hoat-dong.md) · [Đổi level](./doi-level.md) · [Tạo đơn từ cơ hội](./tao-don-tu-co-hoi.md) · [Gửi mã QR, link thanh toán hoặc link thẻ](./gui-qr-va-link-thanh-toan.md)

__Gặp báo lỗi:__ [Khi không tạo hoặc không sửa được cơ hội, khách hàng](./su-co-co-hoi-va-khach.md) · [Khi khách đã chuyển tiền mà đơn chưa lên](./su-co-tien-chua-len.md)
