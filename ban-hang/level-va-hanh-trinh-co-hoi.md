# Level của cơ hội và hành trình tới L6

> Trang này giải thích level cho biết điều gì, level nào bạn tự đổi, level nào đi theo tiền, và Sale khác Resale ra sao. Dành cho tư vấn viên và trưởng nhóm.

Level cho biết khách đang ở đâu trên đường tới lúc trả đủ phí. Có bảy bậc lớn; mỗi bậc gồm vài level con, và Kanban xếp cột theo bảy bậc này.

## Bảy bậc và các level con

| Bậc | Level con trên phần mềm | Ý nghĩa của bậc |
|---|---|---|
| L0 (Mới) | L0-Lead mới | Cơ hội vừa vào, chưa ai tác động |
| L1 (Chưa kết nối được) | L1.0-Chưa gọi · L1.1-KNM · L1.2-GLS · L1.3-Sai SĐT · L1.4-KNC · C3-Trùng lead · C3-Test lead | Chưa nói chuyện được với khách, hoặc cơ hội không dùng được |
| L2 (Quan tâm) | L2.0-Quan tâm · L2.1-Đã tư vấn Zalo · L2.2-Gọi lại KNM · L2.3-Từ chối quan tâm | Đã nói chuyện, khách có quan tâm |
| L3 (Tiềm năng) | L3.0-Tiềm năng · L3.1-Bận · L3.2-Vướng học phí · L3.3-Gọi lại KNM · L3.4-Từ chối mua hàng | Khách có nhu cầu rõ, đang cân nhắc |
| L4 (Hẹn ĐK/CK) | L4.0-Có lịch hẹn ĐK/CK · L4.1-Chờ sắp xếp · L4.2-Cần cân nhắc · L4.3-Cân nhắc tài chính · L4.4-Từ chối đăng ký | Khách đã hẹn ngày đăng ký hoặc chuyển khoản |
| L5 (Cọc) | L5.1-Cọc phí · L5.2-Hẹn full phí · L5.3-Chuyển cọc · L5.4-Huỷ cọc | Khách đã trả một phần |
| L6 (Full phí) | L6A-Sale full phí · L6B-Tự động full phí | Khách đã trả đủ |

Bộ level do Quản trị cấu hình ở «Cài đặt › Giai đoạn pipeline»; bảng trên theo cấu hình ngày 28/11/2026. Các level «Từ chối…» và «Huỷ cọc» được đánh dấu là cơ hội không thành.

## Level nào bạn tự đổi, level nào đi theo tiền

| Ai đổi | Khi nào |
|---|---|
| Bạn | Từ L0 tới L4, và các level «Từ chối…», theo tiến trình chăm sóc. Đổi ở chi tiết cơ hội, kéo thẻ ở Kanban, hoặc sửa ô trên bảng. Xem [Đổi level](./doi-level.md). |
| Hệ thống, khi khách trả một phần | Cơ hội tự lên L5.1-Cọc phí. Chỉ nâng lên: cơ hội đang ở bậc cao hơn thì giữ nguyên. Một dòng có sự kiện đã trả đủ và ra vé đầu tiên thì cơ hội lên luôn L6, dù đơn còn nợ. |
| Hệ thống, khi khách trả đủ | Cơ hội tự lên L6A-Sale full phí. Riêng khách tự đăng ký trên trang đăng ký và tự trả đủ trong vòng 5 phút, khi cơ hội còn ở L1.0-Chưa gọi, thì lên L6B-Tự động full phí. |

**L6 nghĩa là đã thu đủ phí.** Vì vậy:

- Tư vấn viên chuyển tay sang L6 khi cơ hội chưa có đơn thu đủ thì bị chặn, hộp «Chưa chuyển sang L6 được» cho biết còn thiếu gì.
- Trưởng nhóm và Quản trị chuyển được, nhưng phải ghi lý do từ 10 ký tự trở lên. Lý do ghi vào sổ vết cùng tên người chuyển.
- Chuyển vào L6 mà cơ hội chưa có đơn nào thì hệ thống tự tạo một đơn «Báo giá» theo sản phẩm quan tâm.
- Kéo cơ hội ra khỏi L6 thì xác suất chốt về 50 và ngày chốt bị xoá.

## Sale và Resale

Mỗi cơ hội có «Loại cơ hội»:

- **Sale**: khách mới.
- **Resale**: bán lại hoặc ghi danh lại cho khách cũ.

Hệ thống tự chọn khi gắn khách vào cơ hội: khách đã từng trả tiền thì là Resale, chưa thì là Sale. Bạn chọn tay một lần thì hệ thống không tự đổi nữa. Cơ hội Resale phải chọn **vé nguồn**, tức vé cũ của khách mà lần bán này nối tiếp. Xem [Đặt Resale và gắn vé nguồn](./dat-resale-va-ve-nguon.md).

## Xem cơ hội đã đi qua những level nào

Khối Level trên chi tiết cơ hội có một dải lịch sử: rê chuột lên một ô để xem cơ hội đã ở level đó bao lâu và mấy lần. Mọi lần đổi level đều ghi ở tab «Lịch sử».

__Liên quan:__ [Đổi level, và lên L6 khi chưa có đơn thu đủ](./doi-level.md) · [Các level và nhóm level](./tra-cuu-level.md) · [Đơn, hoá đơn và tiền về khớp nhau thế nào](./don-hoa-don-va-tien-ve.md)
