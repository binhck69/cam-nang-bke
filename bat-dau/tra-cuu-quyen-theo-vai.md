# Quyền theo vai và phạm vi xem

> Bảng tra: vai nào làm được việc nào theo bảng quyền đang chạy, và phạm vi xem quyết định bạn thấy dữ liệu của ai. Dành cho mọi người dùng; Quản trị dùng khi cấp quyền.

Vai quyết định bạn **làm được gì**. Phạm vi xem quyết định bạn **thấy dữ liệu của ai**. Hai thứ đặt riêng trên hồ sơ người dùng.

## Vai của bạn

Vai suy từ ô «Vai trò» trên hồ sơ người dùng ở màn «Người dùng»:

| Ô «Vai trò» có chữ | Vai |
|---|---|
| «trưởng phòng» hoặc «quản trị», vd «Trưởng phòng tuyển sinh»; hoặc đúng một chữ «admin» | Quản trị |
| «trưởng nhóm», «quản lý» hoặc «manager» | Trưởng nhóm |
| chữ khác hoặc để trống, vd «Tư vấn viên», «Quan sát», «Kế toán» | Tư vấn viên |

Không có vai Kế toán riêng: tài khoản kế toán mang vai Tư vấn viên. Tài khoản mới mặc định ở phạm vi «Chỉ mình»; Quản trị đổi sang «Toàn hệ thống» để kế toán thấy mọi đơn và hoá đơn. Người có «Vai trò» là «Quan sát» được phân quyền như Tư vấn viên, và không đổi được người phụ trách cơ hội.

## Bảng quyền

Theo bảng quyền hiện tại (cấu hình ngày 28/11/2026), vai có ✓ thì làm được việc đó; để trống là không. Danh sách «Cơ hội», «Đơn hàng», «Hoá đơn» chỉ hiện bản ghi trong phạm vi xem của bạn (xem phần dưới).

### Cơ hội và khách hàng

| Việc | Tư vấn viên | Trưởng nhóm | Quản trị |
|---|---|---|---|
| Xem, tạo, sửa cơ hội; đổi level (trừ lên L6 khi chưa thu đủ) | ✓ | ✓ | ✓ |
| Sửa UTM của cơ hội, kể cả hàng loạt | ✓ | ✓ | ✓ |
| Sửa giá trị tiền: «Doanh thu dự kiến» của cơ hội, «Tổng tiền» của đơn | | ✓ | ✓ |
| Lên L6 khi chưa có đơn thu đủ (ghi lý do) | | ✓ | ✓ |
| Rà cơ hội L6 thiếu đơn | | ✓ | ✓ |
| Xoá cơ hội; gộp cơ hội trùng (màn «Cơ hội trùng») | | ✓ | ✓ |
| Chuyển giao cơ hội cho sale khác | | ✓ | ✓ |
| «Xuất để cập nhật», «Cập nhật từ file» | | ✓ | ✓ |
| Hoàn tác một lần cập nhật từ file | | | ✓ |
| Xem, thêm, sửa hồ sơ khách hàng | ✓ | ✓ | ✓ |
| Gộp hồ sơ khách trùng; xoá hồ sơ khách | | | ✓ |
| Nhắn Zalo trong «Hộp thư» (page được gán cho bạn) | ✓ | ✓ | ✓ |

### Chăm sóc

| Việc | Tư vấn viên | Trưởng nhóm | Quản trị |
|---|---|---|---|
| Ghi chú, ghi hoạt động; tạo, sửa, hoàn thành công việc | ✓ | ✓ | ✓ |
| Xoá công việc | | ✓ | ✓ |
| Dùng mẫu trả lời nhanh khi chat | ✓ | ✓ | ✓ |
| Khai báo mẫu trả lời nhanh cho cả công ty | | | ✓ |

### Đơn hàng

| Việc | Tư vấn viên | Trưởng nhóm | Quản trị |
|---|---|---|---|
| Tạo đơn; sửa đơn «Báo giá», «Đã gửi»; xác nhận đơn | ✓ | ✓ | ✓ |
| Tặng vé trên đơn | ✓ | ✓ | ✓ |
| Gửi mã QR, link thanh toán, link thẻ | ✓ | ✓ | ✓ |
| Huỷ đơn «Báo giá», «Đã gửi» chưa thu tiền | ✓ | ✓ | ✓ |
| Xoá đơn nháp | | ✓ | ✓ |
| Sửa đơn đã xác nhận hoặc đã thu | | | ✓ |
| Huỷ đơn đã xác nhận hoặc đã thu | Khi được cấp | Khi được cấp | Khi được cấp |

Huỷ đơn đã xác nhận hoặc đã thu cần ô «Huỷ» ở hàng «Đơn hàng»; Quản trị bật ô này cho vai cần huỷ, kể cả vai Quản trị. Trên màn Phân quyền, hàng này ghi "· Huỷ = đơn đã xác nhận/đã thu (nháp chỉ cần Sửa)".

### Hoá đơn

| Việc | Tư vấn viên | Trưởng nhóm | Quản trị |
|---|---|---|---|
| Xem hoá đơn; xuất hoá đơn cho đơn đã xác nhận | ✓ | ✓ | ✓ |
| Xuất bảng kê MISA | ✓ | ✓ | ✓ |
| Cấn trừ tiền thừa; đánh dấu đã thanh toán | | ✓ | ✓ |
| Sửa ngày, người phụ trách, trạng thái hoá đơn; huỷ hoá đơn | | ✓ | ✓ |
| Mở trang hoá đơn cho khách; copy link thanh toán của hoá đơn | | ✓ | ✓ |
| Điều chỉnh hoá đơn: hạ về số đã thu, chia lại phân bổ | | | ✓ |
| Xoá hoá đơn | | | ✓ |

### Thanh toán

| Việc | Tư vấn viên | Trưởng nhóm | Quản trị |
|---|---|---|---|
| Xem phiếu thanh toán và sao kê ngân hàng | ✓ | ✓ | ✓ |
| Ghi thanh toán tay (phiếu Thu) | ✓ | ✓ | ✓ |
| Gán sao kê vào hoá đơn; gỡ sao kê gán nhầm; «Đồng bộ SePay» | ✓ | ✓ | ✓ |
| Phân bổ, thu hồi phân bổ, sửa, xoá phiếu thanh toán | | | ✓ |
| Thêm sao kê tay; mở khoá phiếu hoặc sao kê đã chốt sổ | | | ✓ |

### Đội, người dùng, báo cáo, cài đặt

| Việc | Tư vấn viên | Trưởng nhóm | Quản trị |
|---|---|---|---|
| Xem «Báo cáo»: tab «Cá nhân», «Người đồng hành», «Vé tặng» | ✓ | ✓ | ✓ |
| Tab «Đội nhóm» của «Báo cáo» | | ✓ | ✓ |
| Tab «Toàn công ty» của «Báo cáo» | | | ✓ |
| Xem «Đội ngũ kinh doanh»; tạo, đổi tên, xoá đội | | ✓ | ✓ |
| Thêm, gỡ thành viên đội | | | ✓ |
| Xem màn «Người dùng» | | ✓ | ✓ |
| Thêm, sửa, khoá người dùng; đặt lại mật khẩu; đổi phạm vi xem | | | ✓ |
| «Cài đặt › Thẻ phân loại», «Vấn đề / Mong muốn» | | ✓ | ✓ |
| Các mục cài đặt khác: «Phân quyền», «Giai đoạn pipeline», «Kênh», «Page Pancake»… | | | ✓ |

Ai cũng vào được «Cài đặt › Tài khoản» để đổi họ tên, mật khẩu và chọn loại thông báo.

## Việc đi theo vai, không theo bảng quyền

Các việc sau gắn với vai. Quản trị đổi bảng quyền cũng không mở chúng cho vai khác:

- Chuyển giao cơ hội: Trưởng nhóm, Quản trị.
- Sửa đơn đã xác nhận hoặc đã thu: Quản trị.
- Phân bổ, thu hồi phân bổ, sửa, xoá, mở khoá phiếu thanh toán: Quản trị.
- Hoàn tác một lần cập nhật từ file: Quản trị.
- Tab «Đội nhóm» (Trưởng nhóm, Quản trị) và «Toàn công ty» (Quản trị) ở «Báo cáo».

## Quản trị đổi bảng quyền

1. Vào «Cài đặt › Phân quyền». Chọn vai cần sửa: «Tư vấn viên», «Trưởng nhóm» hoặc «Quản trị».
2. Tích hoặc bỏ tích ô theo hàng tính năng và cột việc («Xem», «Thêm», «Sửa», «Xoá», «Huỷ», «Xuất»…). Cột «Tất cả» bật hoặc tắt cả hàng.
3. Bấm «Lưu phân quyền».
   → *Kết quả:* báo "Đã lưu phân quyền — áp dụng cho người dùng ở lần đăng nhập kế tiếp".

- Bật một ô cho vai Tư vấn viên là bật cho **mọi** tư vấn viên, gồm cả kế toán và «Quan sát». Không cấp riêng cho một người được.
- Hai hàng «Cài đặt hệ thống» và «Điều chỉnh hoá đơn» của Quản trị luôn bật, không tắt được.
- Sau khi đổi bảng quyền, người dùng tải lại trang (F5) là thấy quyền mới. Đổi «Vai trò» của một người thì người đó đăng xuất rồi đăng nhập lại.
- Mở một màn mà vai chưa có quyền xem, kể cả qua link dán, thì gặp trang «Không có quyền truy cập».

## Phạm vi xem

| Mức (ô «Phạm vi dữ liệu») | Bạn thấy |
|---|---|
| «Chỉ mình» | Bản ghi bạn phụ trách |
| «Đội của mình» | Bản ghi của mọi người cùng đội, kể cả bạn |
| «Đội của mình + đội được chọn thêm» | Như trên, cộng các đội được tích thêm |
| «Toàn hệ thống» | Mọi bản ghi, kể cả bản ghi chưa có người phụ trách |

- **Áp cho:** danh sách «Cơ hội», «Đơn hàng», «Hoá đơn» và số liệu «Báo cáo». Cơ hội và đơn tính theo «Người phụ trách»; hoá đơn tính theo «Người phụ trách» của chính hoá đơn, có thể khác người phụ trách đơn.
- **Không thêm quyền sửa:** gợi ý dưới ô ghi "Xem được mọi dữ liệu — KHÔNG kèm quyền quản trị (sửa/xoá vẫn theo vai trò)."
- **Ai đặt:** Quản trị, ở hồ sơ người dùng (màn «Người dùng»). Không ai tự đổi phạm vi của chính mình; máy chủ báo "Không tự đổi phạm vi dữ liệu của mình — nhờ một Quản trị khác". Người không có quyền thấy ô chỉ đọc, kèm "Chỉ Quản trị đổi được phạm vi, và không ai tự đổi cho chính mình."
- **Mặc định khi tạo người dùng:** Tư vấn viên «Chỉ mình», Trưởng nhóm «Đội của mình», Quản trị «Toàn hệ thống». Quản trị luôn ở «Toàn hệ thống», ô bị khoá kèm "Vai trò Quản trị luôn xem được toàn hệ thống — không thu hẹp được."
- Người chưa có đội (ô «Đội ngũ» ghi «—») ở mức «Đội của mình» thì chỉ thấy bản ghi của mình; ở mức «Đội của mình + đội được chọn thêm» thì thấy thêm bản ghi của các đội được chọn.
- Chọn «Đội của mình + đội được chọn thêm» mà chưa tích đội nào thì màn báo "⚠ Chưa chọn đội nào — hiện chỉ thấy đội của mình, y như mức "Đội của mình"."
- Đổi phạm vi có hiệu lực ngay, không cần đăng nhập lại. Mỗi lần đổi đều ghi nhật ký.

__Liên quan:__ [Việc của bạn theo vai](./viec-cua-ban-theo-vai.md) · [Đăng nhập, chuông thông báo và lời báo](./dang-nhap-va-chuong-thong-bao.md) · [Thuật ngữ](./thuat-ngu.md) · [Câu hỏi thường gặp](../ban-hang/cau-hoi-thuong-gap.md)
