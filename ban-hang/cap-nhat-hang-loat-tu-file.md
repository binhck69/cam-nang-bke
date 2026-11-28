# Cập nhật cơ hội hàng loạt từ file, sửa UTM hàng loạt

> Trang này hướng dẫn sửa nhiều cơ hội một lượt: xuất ra file, sửa trong Excel, nạp lại; hoàn tác một lần cập nhật; và sửa UTM cho nhiều cơ hội đang chọn. Dành cho trưởng nhóm và quản trị.

__Khi nào dùng:__ cần đổi level, người phụ trách, giá trị, ngày dự kiến chốt hay ghi chú nội bộ cho hàng chục, hàng trăm cơ hội; hoặc Marketing gắn nhầm UTM cho một nhóm cơ hội.

__Trước khi bắt đầu:__ theo bảng quyền hiện tại:

| Việc | Ai làm được |
|---|---|
| «Xuất để cập nhật», «Cập nhật từ file» | Trưởng nhóm, Quản trị (cần quyền xuất cơ hội) |
| «Lịch sử» và hoàn tác một lần cập nhật | Chỉ Quản trị |
| «Sửa UTM» cho nhiều cơ hội | Mọi người dùng sửa được cơ hội |

File chỉ cập nhật được cơ hội trong phạm vi xem của bạn.

## Cập nhật từ file

1. Ở màn «Cơ hội», dạng «Danh sách», lọc đúng nhóm cơ hội cần sửa.
2. Bấm «Xuất để cập nhật».
   → *Kết quả:* tải file `co-hoi-cap-nhat.csv` theo bộ lọc đang áp, tối đa 5.000 dòng; báo "Đã xuất {N} cơ hội".
3. Mở file, sửa các cột cần đổi. Cập nhật được: «Tên cơ hội», «Level», «Cấp độ», «Người phụ trách», «Nhóm KD», «Loại cơ hội», «Giá trị dự kiến», «Ngày dự kiến chốt», «Ghi chú nội bộ».
   - **Không đổi, không xoá cột «id».** Hệ thống khớp từng dòng theo cột này.
   - Ô để trống là giữ nguyên giá trị cũ.
   - «Level» ghi đúng tên level, vd "L3.0-Tiềm năng". «Nhóm KD» và «Loại cơ hội» ghi SALE hoặc RESALE.
   - «Ngày dự kiến chốt» ghi dạng năm-tháng-ngày, vd 2026-12-15. Excel hay tự đổi định dạng ngày; kiểm lại trước khi lưu.
4. Lưu lại dạng CSV.
5. Bấm «Cập nhật từ file», chọn file vừa lưu.
   → *Kết quả:* hộp «Cập nhật Cơ hội từ file» hiện bản xem trước: số dòng «sẽ cập nhật», «không đổi», «bỏ qua (id sai)», «lỗi»; từng dòng ghi «cũ → mới».
6. Đọc các dòng lỗi (bảng dưới). Dòng lỗi sẽ không được ghi, các dòng khác vẫn ghi.
7. Bấm «Xác nhận cập nhật {N} cơ hội».
   → *Kết quả:* "Đã cập nhật {N} cơ hội · {M} trường · bỏ qua {x} · lỗi {y}". Bấm «Xong».

| Dòng báo | Vì sao | Làm gì |
|---|---|---|
| "Không tìm thấy cơ hội id={id}" | id sai, hoặc cơ hội ngoài phạm vi xem của bạn | Kiểm cột «id»; xuất lại file |
| "Level không khớp (hoặc trùng tên): {…}" | Tên level gõ sai | Chép đúng tên level từ file xuất |
| "Chưa đủ điều kiện L6: {…}" | Chuyển vào L6 khi cơ hội chưa có đơn thu đủ | Thu đủ tiền trước, hoặc trưởng nhóm đổi tay trên màn kèm lý do |
| "NVKD không khớp (hoặc trùng tên): {…}" | Tên người phụ trách sai hoặc có hai người trùng tên | Gõ đúng tên hoặc mã sale |
| "Nhóm KD phải là SALE/RESALE: {…}" · "Loại cơ hội phải là SALE/RESALE: {…}" | Gõ giá trị khác | Ghi SALE hoặc RESALE |
| "Ngày dự kiến chốt không hợp lệ (yyyy-MM-dd): {…}" | Ngày sai dạng | Sửa về dạng 2026-12-15 |
| "Giá trị không hợp lệ: {…}" | Ô giá trị có chữ hoặc số âm | Chỉ ghi số |

Cả file báo "Không thấy cột "id". Hãy dùng file xuất từ nút "Xuất để cập nhật" (đừng đổi/xoá cột id)." thì xuất lại file và sửa trên file đó.

## Hoàn tác một lần cập nhật (Quản trị)

1. Bấm «Lịch sử» ở đầu màn «Cơ hội».
   → *Kết quả:* hộp «Lịch sử cập nhật hàng loạt» liệt kê từng lần: giờ, người làm, số cơ hội, số trường.
2. Bấm «Hoàn tác» ở lần cần trả lại, xác nhận «Hoàn tác lần nhập».
   → *Kết quả:* "Đã hoàn tác {N} cơ hội · {M} trường". Trường nào đã bị sửa sau lần đó thì được giữ, báo thêm "bỏ qua {x} (đã đổi sau đó)".

## Sửa UTM cho nhiều cơ hội

1. Ở dạng «Danh sách», tích ô đầu dòng các cơ hội gắn nhầm (tối đa 500 một lần).
2. Trên thanh chọn, bấm «Sửa UTM».
   → *Kết quả:* hộp «Sửa UTM · {N} cơ hội».
3. Tích ô của trường cần ghi đè (vd «Nguồn», «Chiến dịch») và gõ **mã gốc**, không gõ tên hiển thị. Ô không tích giữ nguyên.
4. Bấm «Ghi đè».
   → *Kết quả:* "Đã sửa {N} cơ hội · {M} ô — xem vết ở Nhật ký thay đổi từng cơ hội".

Tích một ô mà để trống là **xoá trắng** trường đó trên cả lô; hộp có cảnh báo trước. Sai cả một mã trên toàn hệ thống thì dùng «Gộp mã» ở Marketing › Danh mục UTM, không sửa ở đây.

> **Phần mềm hiện tại:**
> - Cột «Nguồn», «Nguồn (mã)», «Thẻ» có trong file nhưng nạp lại không cập nhật; sửa cũng không ăn.
> - Đổi «Loại cơ hội» sang RESALE qua file có thể làm cả lần cập nhật báo "Tái bán phải chọn vé nguồn" và không dòng nào được ghi. Đổi sang Resale ở chi tiết từng cơ hội, nơi chọn được vé nguồn.
> - Qua file không ghi được lý do vượt, nên chuyển vào L6 khi chưa có đơn thu đủ luôn báo lỗi, kể cả với trưởng nhóm, quản trị.
> - Cập nhật qua file và sửa UTM hàng loạt đều tính là "lần sửa cuối" của cơ hội; cơ hội đã Won được sửa sẽ vào số «DT {kỳ}» của kỳ hiện tại trong Báo cáo. Xem [Xem Tổng quan và Báo cáo kinh doanh](./xem-bao-cao-kinh-doanh.md).

__Xử lý khi lỗi:__ [Khi không đổi được level](./su-co-doi-level.md) · [Khi không tạo hoặc không sửa được cơ hội, khách hàng](./su-co-co-hoi-va-khach.md)

__Liên quan:__ [Tìm, lọc, chọn cột và sửa ngay trên bảng](../bat-dau/thao-tac-chung-tren-bang.md) · [Chuyển giao cơ hội cho sale khác](./chuyen-giao-co-hoi.md) · [Sửa thông tin cơ hội](./sua-thong-tin-co-hoi.md)
