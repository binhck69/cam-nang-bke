# Đặt Resale và gắn vé nguồn

> Trang này giúp bạn đánh dấu một cơ hội là bán lại cho khách cũ (Resale) và chỉ ra vé cũ mà lần bán này nối tiếp, để báo cáo biết khách quay lại từ sự kiện nào. Dành cho tư vấn viên và trưởng nhóm.

Mỗi cơ hội có «Loại cơ hội»: **Sale** là khách mới, **Resale** là bán lại hoặc ghi danh lại cho khách cũ. **Vé nguồn** là vé cũ của khách (hoặc của học viên mà khách đã mua vé cho). Từ vé nguồn, CRM suy ra «Sự kiện nguồn», «Khoá học nguồn», «Sản phẩm nguồn».

__Khi nào dùng:__ khách đã có vé, đã đi sự kiện, quay lại mua tiếp.

__Trước khi bắt đầu:__ theo bảng quyền hiện tại, ai sửa được cơ hội (Tư vấn viên, Trưởng nhóm, Quản trị) đều đặt được Resale. Cơ hội phải đã gắn khách, và khách có ít nhất một vé chưa huỷ, tạo trước ngày tạo cơ hội.

## Tạo cơ hội Resale từ vé cũ (nhanh nhất)

1. Mở chi tiết vé cũ của khách, ví dụ trên chi tiết cơ hội cũ, khối «Vé sự kiện · ghi danh của khách», bấm biểu tượng kính lúp "Xem chi tiết vé (UTM, đơn, check-in)".
2. Bấm «Tái bán».
   → *Kết quả:* hộp «Tạo cơ hội mới» mở ra, đã điền tên "Tái bán · {tên}", khách, «Loại cơ hội» là Resale, «Vé nguồn» là vé này (không đổi được). «Người phụ trách» là người đồng hành của vé; đổi được.
3. Chọn «Sản phẩm quan tâm», kiểm các ô còn lại, bấm «Tạo cơ hội».
   → *Kết quả:* chi tiết cơ hội mới mở ra. Bấm «Lưu & tạo tiếp» thì chi tiết không mở, chỉ có câu báo "Đã tạo cơ hội tái bán" (vé có người đồng hành thì kèm "— người phụ trách = người đồng hành").

## Đặt Resale ngay lúc tạo cơ hội

1. Trong hộp «Tạo cơ hội mới», gắn khách trước: gõ «Số điện thoại» hoặc chọn ở ô «Khách hàng».
2. Ở «Loại cơ hội», chọn «Resale». Khách chưa có vé nào thì lựa chọn này mờ, ghi "Resale (khách chưa có vé)".
3. Ô «Vé nguồn» hiện ra, ghi "(bắt buộc với Tái bán)". Chọn một vé trong "— Chọn vé nguồn —". Mỗi vé ghi mã lớp · tên lớp · ngày khai giảng · tên học viên.
4. Bấm «Tạo cơ hội».
   → *Kết quả:* báo "Đã tạo cơ hội “{tên}”". Chưa chọn vé thì form báo "Tái bán phải chọn vé nguồn".

## Đổi một cơ hội đang có sang Resale

1. Mở cơ hội, tab «Tổng quan», mục «Điểm & nguồn», bấm ô «Loại cơ hội», chọn «Resale».
   → *Kết quả:* chưa lưu gì; ô chọn «Vé nguồn» mở ra.
2. Chọn vé, bấm «Lưu Resale». Bấm «Huỷ» để thôi.
   → *Kết quả:* báo "Đã gắn vé nguồn tái bán". Mục hiện «Vé nguồn», «Sự kiện nguồn», «Khoá học nguồn», «Sản phẩm nguồn».

«Sản phẩm nguồn» có dấu "~ " phía trước nghĩa là vé không có đơn, sản phẩm được suy qua sự kiện; một sự kiện có thể bán bằng nhiều sản phẩm nên kiểm lại.

Chọn «Sale» thì lưu ngay và gỡ vé nguồn.

## Gắn vé nguồn cho cơ hội Resale do hệ thống đặt

Hệ thống tự chọn Resale khi gắn khách đã từng trả tiền, nhưng không tự chọn vé nguồn. Ô «Vé nguồn» khi đó ghi "Chưa truy nguyên được — chưa có vé nguồn".

1. Bấm «Gắn vé nguồn» cạnh dòng đó (chỉ hiện khi cơ hội đã gắn khách).
2. Chọn vé, bấm «Lưu Resale».

Để rà các cơ hội còn thiếu vé nguồn: ở «Cơ hội», mở «Lọc nhanh», nhóm «Tái bán — truy nguyên», chọn «Chưa truy nguyên được».

## Những chỗ dễ vướng

| Bạn thấy | Vì sao | Làm gì |
|---|---|---|
| "— Chưa có khách hàng —", "Chọn khách hàng trước để hiện danh sách vé" | Cơ hội chưa gắn khách | Gắn khách ở ô «Khách hàng» trước |
| "Khách này chưa có vé nào — không đặt được Tái bán" | Khách chưa từng có vé | Để «Sale». Vé có thể nằm ở hồ sơ trùng của khách; kiểm và [gộp hồ sơ](./gop-khach-va-co-hoi-trung.md) |
| "Tái bán phải chọn vé nguồn" | Chọn Resale mà chưa chọn vé | Chọn vé rồi lưu lại |
| "Vé nguồn {mã} đã huỷ — không dùng làm nguồn tái bán được" | Vé đã huỷ | Chọn vé khác |
| "Vé nguồn {mã} không thuộc khách hàng của cơ hội (không phải vé khách mua, cũng không phải vé của học viên cùng SĐT)" | Vé của người khác, hoặc bạn vừa đổi khách của cơ hội | Chọn vé của đúng khách |
| "Vé nguồn {mã} tạo ngày {ngày}, không trước ngày tạo cơ hội {ngày} — vé nguồn phải có trước" | Vé mới hơn cơ hội | Chọn vé cũ hơn; vé mua sau là kết quả của cơ hội, không phải nguồn |

## Đội nhóm kinh doanh

Ở hộp tạo, «Đội nhóm kinh doanh» để «— Theo loại cơ hội —» thì hệ thống chọn đội theo Sale hoặc Resale. Bạn chọn đội khác được. Trên chi tiết, ô «Đội nhóm KD» đổi độc lập với «Loại cơ hội».

> **Phần mềm hiện tại:**
> - Đổi «Loại cơ hội» trên chi tiết không tự đổi «Đội nhóm KD». Đổi loại xong thì kiểm lại đội.
> - Tạo cơ hội để «Sale» cho khách đã từng trả tiền: hệ thống vẫn tự đổi sang Resale ngay khi lưu, chưa có vé nguồn. Mở cơ hội và bấm «Gắn vé nguồn».

__Xử lý khi lỗi:__ xem [Khi không tạo hoặc không sửa được cơ hội, khách hàng](./su-co-co-hoi-va-khach.md).

__Liên quan:__ [Level của cơ hội và hành trình tới L6](./level-va-hanh-trinh-co-hoi.md) · [Tạo cơ hội cho khách mới](./tao-co-hoi-khach-moi.md) · [Sửa thông tin cơ hội](./sua-thong-tin-co-hoi.md) · [Xem cơ hội theo Kanban, Danh sách, Phễu, Pivot](./xem-co-hoi-theo-dang-xem.md)
