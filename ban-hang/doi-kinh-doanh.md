# Quản lý đội kinh doanh và thành viên

> Trang này hướng dẫn tạo, sửa, xoá đội kinh doanh, thêm hoặc gỡ thành viên, đổi vai trò và xem hiệu quả từng người. Dành cho trưởng nhóm và quản trị.

__Khi nào dùng:__ lập đội mới, đổi mục tiêu tháng của đội, đưa người mới vào đội, gỡ người nghỉ việc, hoặc xem nhanh một thành viên đang chốt được bao nhiêu.

__Trước khi bắt đầu:__ theo bảng quyền hiện tại:

| Việc | Ai làm được |
|---|---|
| Xem màn «Đội ngũ kinh doanh» | Trưởng nhóm, Quản trị (tư vấn viên không thấy mục này) |
| Tạo đội, sửa, đổi tên, xoá đội | Trưởng nhóm, Quản trị |
| Thêm, gỡ thành viên, đổi vai trò thành viên | Chỉ Quản trị (cần quyền sửa người dùng) |

Nút «Thêm», ô vai trò và nút gỡ vẫn hiện với trưởng nhóm, nhưng máy chủ từ chối. Trên điện thoại màn này chỉ để xem, các nút sửa bị ẩn.

## Tạo đội

1. Vào «Đội ngũ kinh doanh», bấm «Tạo đội».
   → *Kết quả:* hộp «Tạo đội mới» mở ra.
2. Điền «Tên đội (mã)» (bắt buộc, vd "TVTS1"), chọn «Trưởng nhóm» nếu đã có (hoặc để «— Chọn sau —»), điền «Mục tiêu hóa đơn» theo tháng.
3. Bấm «Tạo đội».
   → *Kết quả:* báo "Đã tạo đội "{mã}"".

Người được chọn làm «Trưởng nhóm» lúc tạo đội bị chuyển sang đội mới và đổi vai trò thành Trưởng nhóm. **Không chọn tài khoản Quản trị** vào ô này.

## Sửa đội

1. Bấm thẻ đội để mở chi tiết.
2. Đổi tên: bấm biểu tượng bút «Đổi tên đội» cạnh tên, gõ tên mới, bấm «Lưu» (Enter). Tên mới đi theo mọi thành viên và mọi cơ hội của đội.
   → *Kết quả:* báo "Đã đổi tên đội thành "{mã}"".
3. Sửa cài đặt: bấm «Sửa», đổi «Mục tiêu hóa đơn», «Bí danh email» và các ô khác, bấm «Lưu».
   → *Kết quả:* báo "Đã lưu cài đặt đội {mã}".
4. Xoá đội: gỡ hết thành viên trước, rồi bấm «Xoá đội», xác nhận «Xoá đội».
   → *Kết quả:* báo "Đã xoá đội {mã}". Đội còn người thì báo "Đội còn {n} thành viên — gỡ hết thành viên trước khi xoá".

## Thêm, gỡ thành viên và đổi vai trò (Quản trị)

1. Trong chi tiết đội, ở khối «Thành viên», bấm «Thêm», chọn người.
   → *Kết quả:* báo "Đã thêm thành viên vào đội {mã}". Mỗi người chỉ thuộc một đội: chọn người đang ở đội khác là chuyển họ sang đội này.
2. Đổi vai trò: chọn «Tư vấn viên», «Trưởng nhóm» hoặc «Quan sát» ở ô cạnh tên.
   → *Kết quả:* báo "Đã đổi vai trò".
3. Gỡ: bấm nút ✕ «Gỡ khỏi đội», xác nhận «Gỡ khỏi đội».
   → *Kết quả:* báo "Đã gỡ {tên} khỏi đội". Người đó không còn thuộc đội nào.

**Ô vai trò ở đây đổi luôn vai trò thật của người đó** trên toàn phần mềm, như đổi ở màn «Người dùng». Chọn «Trưởng nhóm» là người đó có quyền trưởng nhóm; chọn «Tư vấn viên» hay «Quan sát» là hạ về quyền tư vấn viên. Thành viên là Quản trị thì ô này có thể hiện sai vai; đừng đổi ô này cho tài khoản Quản trị. Vai trò mới có hiệu lực đầy đủ khi người đó đăng nhập lại.

## Xem hiệu quả

- Khối «Hiệu quả tuần này» hoặc «Hiệu quả tháng này» (đổi bằng «Tuần» / «Tháng») ở đầu chi tiết đội: doanh thu so với mục tiêu, «Đã chốt», «Pipeline mở», «Ứ đọng >7 ngày».
- Bấm «Hiệu quả» ở một thành viên để xem riêng người đó theo «Hôm nay» / «Tuần này» / «Tháng này»: deal đang mở và deal chốt trong kỳ.

Cách tính từng số xem ở [Xem Tổng quan và Báo cáo kinh doanh](./xem-bao-cao-kinh-doanh.md).

> **Phần mềm hiện tại:**
> - Khối «Quy tắc phân công» («Đã phân công tháng này», «Miền phân công», «Bỏ qua phân công tự động») chỉ là chữ ghi chú. Hệ thống không chia cơ hội theo khối này và không tự đếm số đã phân công.
> - Huy hiệu «Đội KD · Sale» / «Đội KD · Resale» trên thẻ đội không đặt được ở màn này.
> - Tên trưởng nhóm trên thẻ đội là tên ghi lúc tạo đội, không tự đổi theo người dùng.

__Xử lý khi lỗi:__ lời báo "Bạn không có quyền xem báo cáo của nhân viên này" khi bấm «Hiệu quả» nghĩa là người đó nằm ngoài phạm vi xem của bạn. Lỗi khác: [Khi không tạo hoặc không sửa được cơ hội, khách hàng](./su-co-co-hoi-va-khach.md) (mục Lỗi chung).

__Liên quan:__ [Quyền theo vai và phạm vi xem](../bat-dau/tra-cuu-quyen-theo-vai.md) · [Chuyển giao cơ hội cho sale khác](./chuyen-giao-co-hoi.md) · [Xem Tổng quan và Báo cáo kinh doanh](./xem-bao-cao-kinh-doanh.md) · [Việc của bạn theo vai](../bat-dau/viec-cua-ban-theo-vai.md)
