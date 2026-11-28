# Sửa thông tin cơ hội

> Trang này giúp bạn sửa tên, số điện thoại, khách hàng, sản phẩm và các ô khác của cơ hội, trên khung chi tiết hoặc ngay trên bảng, và xoá cơ hội tạo nhầm. Dành cho tư vấn viên và trưởng nhóm.

__Khi nào dùng:__ thông tin trên cơ hội sai, hoặc khách vừa cho thêm thông tin. Đổi level xem [Đổi level](./doi-level.md); đổi người phụ trách xem [Chuyển giao cơ hội cho sale khác](./chuyen-giao-co-hoi.md); ghi chú xem [Ghi chú nhanh và ghi hoạt động](./ghi-chu-va-hoat-dong.md).

__Trước khi bắt đầu:__ theo bảng quyền hiện tại, Tư vấn viên, Trưởng nhóm và Quản trị đều sửa được cơ hội. Riêng ô tiền («Doanh thu dự kiến» trên chi tiết, «Giá trị» trên bảng) cần quyền Sửa giá trị tiền: Trưởng nhóm và Quản trị. Xoá cơ hội: Trưởng nhóm và Quản trị.

## Sửa trên khung chi tiết

1. Ở «Cơ hội», bấm một dòng để mở chi tiết, chọn tab «Tổng quan».
2. Bấm vào ô cần sửa (rê chuột thấy "Bấm để sửa"), gõ giá trị mới.
3. Bấm Enter hoặc bấm ra ngoài ô để lưu. Bấm Esc để thôi.
   → *Kết quả:* ô hiện giá trị mới. Máy chủ từ chối thì báo "Lỗi: {lý do}" và ô trở về giá trị thật.

| Sửa được | Ở đâu trên chi tiết |
|---|---|
| Tên cơ hội | Dòng tên ở đầu khung |
| «Doanh thu dự kiến», «Xác suất» | Dải số dưới tên (ô tiền cần quyền Sửa giá trị tiền) |
| «Sản phẩm quan tâm», «Mức ưu tiên», «Thẻ phân loại», «Vấn đề / Mong muốn» | Khối dưới thanh thao tác, tự lưu khi chọn |
| «Số điện thoại», «Email», «Khách hàng», «Sự kiện / khóa», «Dự kiến chốt» | Mục «Thông tin liên hệ» |
| «Kênh», «Loại cơ hội», «Đội nhóm KD», UTM | Mục «Điểm & nguồn» |

Chỉ đọc: «Ngày tạo», «Ngày chốt», «Ngày thực thu», «Điểm tiềm năng», «Ghi chú landing».

Đổi «Sản phẩm quan tâm» thì «Doanh thu dự kiến» tự tính lại bằng tổng giá sản phẩm, kể cả khi bạn không có quyền sửa tiền. Đổi «Loại cơ hội» bằng tay một lần thì hệ thống không tự đổi loại theo khách nữa; chọn Resale xem [Đặt Resale và gắn vé nguồn](./dat-resale-va-ve-nguon.md).

## Gắn hoặc đổi khách hàng

1. Ở ô «Khách hàng», bấm «Gán KH» (chưa có khách) hoặc bấm tên khách đang gắn.
2. Gõ vào "Tìm tên, SĐT hoặc email…", chọn đúng hồ sơ. Không có thì bấm «Tạo khách hàng mới»: hộp «Thêm khách hàng» mở ra, đã điền tên, số, email của cơ hội. Chọn «— Bỏ gắn —» để gỡ khách.
   → *Kết quả:* tên khách hiện ở ô. «Xem hồ sơ» mở hồ sơ khách; «Sửa» sửa nhanh tên, số, email của hồ sơ, báo "Đã cập nhật KH: {tên}".

Cơ hội chưa gắn khách mà bạn sửa «Số điện thoại»: hệ thống dò hồ sơ theo số, có thì gắn luôn và báo "Đã tự gán KH: {tên}".

## Sửa ngay trên bảng Danh sách

1. Tích ô đầu dòng (tooltip "Tích để cho phép sửa trực tiếp dòng này"). Dòng chưa tích thì bấm vào ô là mở chi tiết.
2. Bấm ô cần sửa, sửa, bấm Enter.
   → *Kết quả:* ô chọn lưu ngay và báo "Đã đổi thành "{giá trị}"" kèm nút «Hoàn tác». Ô «Giá trị», «% chốt», «SĐT» hỏi lại trước khi lưu.

Tích nhiều dòng rồi sửa một ô thì **mọi dòng đã tích nhận cùng giá trị**, báo "Đã sửa {N} cơ hội đã chọn". Kiểm số dòng đã tích trước khi sửa. Ô «Thẻ» không sửa trên bảng; ô «Ghi chú NB» sửa được mà không cần tích dòng.

Đổi «Giá trị» trên bảng hiện hộp «Đổi giá trị cơ hội?». Đọc kỹ trước khi bấm «Đổi giá trị»:

- "{N} đơn đã tạo từ cơ hội này KHÔNG đổi theo."
- "Lần sau đổi sản phẩm, giá trị sẽ tính lại theo giá sản phẩm — ghi đè số nhập tay này."
- "Cơ hội đã chốt: báo cáo Hiệu suất sẽ tính nó vào doanh thu của kỳ HIỆN TẠI."

## Xem ai đã sửa gì

Tab «Lịch sử» ghi từng lần sửa: người sửa, giờ, ô nào, giá trị cũ và mới. Cơ hội chưa có lần sửa nào kể từ khi bật lịch sử thì hiện "Chưa có thay đổi nào kể từ khi bật lịch sử. Những lần sửa trước đó không được ghi lại."

## Xoá cơ hội

**Xoá là xoá hẳn**, không có thùng rác, không khôi phục được. Chỉ xoá cơ hội tạo nhầm và chưa có đơn. Cơ hội trùng thì [gộp](./gop-khach-va-co-hoi-trung.md); khách không mua thì đổi sang level «Từ chối…». Cơ hội đã có đơn thì không xoá.

1. Ở chân khung chi tiết, bấm «Xóa».
   → *Kết quả:* hỏi "Xoá cơ hội này?".
2. Bấm «Xoá cơ hội».
   → *Kết quả:* báo "Đã xóa cơ hội", cơ hội biến khỏi danh sách.

> **Phần mềm hiện tại:**
> - Trên khung chi tiết, sửa «Doanh thu dự kiến» là lưu ngay, không hỏi lại như trên bảng.
> - Nút «Xóa» hiện với mọi người. Người không có quyền xoá bấm thì vẫn thấy "Đã xóa cơ hội", sau đó có thêm báo lỗi và cơ hội vẫn còn; mở lại màn «Cơ hội» để thấy nó.
> - Khung chi tiết cơ hội mở từ «Hộp thư» chỉ lưu UTM, vé nguồn, «Chuyển giao» và các tab «Hoạt động», «Công việc», «Chat Zalo». Sửa ô khác ở đó không được lưu dù màn hiện giá trị mới. Muốn sửa thì mở cơ hội từ màn «Cơ hội».

__Xử lý khi lỗi:__ xem [Khi không tạo hoặc không sửa được cơ hội, khách hàng](./su-co-co-hoi-va-khach.md).

__Liên quan:__ [Tìm, lọc, chọn cột và sửa ngay trên bảng](../bat-dau/thao-tac-chung-tren-bang.md) · [Đổi level](./doi-level.md) · [Chuyển giao cơ hội cho sale khác](./chuyen-giao-co-hoi.md) · [Cập nhật cơ hội hàng loạt từ file, sửa UTM hàng loạt](./cap-nhat-hang-loat-tu-file.md)
