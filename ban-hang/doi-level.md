# Đổi level, và lên L6 khi chưa có đơn thu đủ

> Trang này hướng dẫn đổi level cho cơ hội theo tiến trình chăm sóc, và cách chuyển tay vào L6 khi khách chưa có đơn thu đủ. Dành cho tư vấn viên, trưởng nhóm, quản trị.

__Khi nào dùng:__ sau mỗi lần trao đổi làm khách tiến hoặc lùi một bước: gọi được, khách quan tâm, hẹn ngày đăng ký, khách từ chối. L5 và L6 thường tự đổi theo tiền, xem [Level của cơ hội và hành trình tới L6](./level-va-hanh-trinh-co-hoi.md).

__Trước khi bắt đầu:__ theo bảng quyền hiện tại, tư vấn viên, trưởng nhóm và quản trị đều đổi được level của cơ hội trong phạm vi xem của mình. Riêng chuyển tay vào L6 khi cơ hội chưa có đơn thu đủ thì chỉ trưởng nhóm và quản trị làm được; máy chủ kiểm lại lần nữa.

## Đổi level

Có ba chỗ đổi, chọn chỗ tiện nhất.

**Ở chi tiết cơ hội**

1. Mở cơ hội. Ở khối Level (nhãn «Level sale»), bấm ô level hiện tại (gợi ý «Đổi Level»).
2. Gõ vài chữ vào ô «Tìm Level…», vd "L3" hoặc "Bận", rồi bấm level cần chọn.
   → *Kết quả:* thẻ level đổi ngay, thời gian ở level đếm lại từ đầu. Chọn level L6 thì xác suất thành 100%.

**Ở Kanban**

1. Ở màn «Cơ hội», chọn dạng xem «Kanban». Mỗi cột là một bậc, từ «L0 (Mới)» tới «L6 (Full phí)».
2. Kéo thẻ sang cột của bậc mới.
   - Bậc có nhiều level con: hộp "Chuyển sang «{bậc}»" hiện ra. Chọn level ở «Chọn giai đoạn:», bấm «Chuyển» (hoặc Enter).
   - Đổi sang level khác trong cùng bậc: bấm chip level trên thẻ, chọn level.
   → *Kết quả:* thẻ sang cột mới.

**Ở bảng Danh sách**

1. Tích ô đầu dòng của cơ hội để mở sửa dòng đó.
2. Bấm ô «Level», chọn level mới.
   → *Kết quả:* báo "Đã đổi thành "{level}"" kèm nút «Hoàn tác» trong 8 giây.

Tích nhiều dòng rồi đổi ô «Level» ở một dòng thì mọi dòng đã tích nhận cùng level, báo "Đã sửa {n} cơ hội đã chọn".

Mỗi lần đổi được ghi ở tab «Lịch sử» của cơ hội. Người khác đổi level cơ hội bạn phụ trách thì chuông báo "Cơ hội {tên} chuyển giai đoạn {cũ} → {mới}"; bạn tự đổi thì không có tin.

## Lên L6 khi chưa có đơn thu đủ

L6 nghĩa là đã thu đủ phí. Khi bạn chuyển tay cơ hội vào L6A-Sale full phí hoặc L6B-Tự động full phí, hệ thống kiểm cơ hội đã có đơn chưa huỷ, có sản phẩm với giá gốc trên 0 đ và đã thu đủ số phải trả chưa. Đơn được giảm hết về 0 đ, như đơn vé tặng, cũng tính là đủ. Có rồi thì chuyển bình thường. Chưa có thì:

**Tư vấn viên:** hộp «Chưa chuyển sang L6 được» nói còn thiếu gì, vd "Cơ hội này chưa có đơn hàng nào. Hãy lập đơn và thu đủ phí — hệ thống sẽ tự chuyển sang L6 khi đơn Hoàn tất." Bấm «Đã hiểu»; level giữ nguyên. Lập đơn và gửi mã thanh toán cho khách, tiền về đủ thì cơ hội tự lên L6.

**Trưởng nhóm, Quản trị:**

1. Chuyển level như mục trên.
   → *Kết quả:* hộp «Cơ hội chưa đủ điều kiện L6» nói còn thiếu gì.
2. Gõ vào ô «Lý do vượt (bắt buộc, ≥ 10 ký tự)», ghi rõ vì sao, vd "Khách chuyển khoản thẳng, kế toán đang đối soát".
3. Bấm «Vẫn chuyển — ghi lý do».
   → *Kết quả:* cơ hội lên L6. Lý do được ghi vào sổ vết cùng tên bạn.

- Cơ hội chưa có đơn nào thì khi vào L6 hệ thống tự tạo một đơn «Báo giá», mỗi sản phẩm quan tâm một dòng. Mở đơn kiểm lại, rồi thu tiền như bình thường.
- Đổi nhiều cơ hội một lượt mà có cơ hội chưa đủ điều kiện: hộp ghi "{n}/{m} cơ hội chưa có đơn Hoàn tất (thu đủ phí). Ví dụ: …". Một lý do dùng cho cả lô.
- Đưa cơ hội ra khỏi L6: ngày chốt bị xoá. Kéo thẻ trên Kanban thì xác suất về 50%; đổi ở chi tiết cơ hội thì xác suất vẫn 100%, sửa lại tay.
- Rà các cơ hội đang ở L6 mà chưa đủ đơn: [Rà cơ hội L6 thiếu đơn](./ra-co-hoi-l6-thieu-don.md).

> **Phần mềm hiện tại:**
> - Thả thẻ Kanban vào chính bậc của nó khi bậc đang gập thì không đổi gì. Đổi trong cùng bậc thì bấm chip level trên thẻ, hoặc mở bậc ra rồi thả vào đúng dải level.
> - Chỉ đổi một dòng trên bảng mới có «Hoàn tác». Đổi ở chi tiết, ở Kanban hay nhiều dòng một lúc thì muốn trả lại phải đổi tay.
> - Đổi level trên chi tiết cơ hội mở từ «Hộp thư» không được lưu. Đổi ở màn «Cơ hội».
> - Đổi level qua «Cập nhật từ file» không ghi được lý do vượt, nên dòng chuyển vào L6 khi chưa có đơn thu đủ luôn báo lỗi, kể cả với trưởng nhóm, quản trị.
> - Cơ hội chỉ còn đơn đã huỷ thì khi vào L6 không có đơn «Báo giá» mới. Lập đơn mới tay.

__Xử lý khi lỗi:__ [Khi không đổi được level](./su-co-doi-level.md)

__Liên quan:__ [Level của cơ hội và hành trình tới L6](./level-va-hanh-trinh-co-hoi.md) · [Các level và nhóm level](./tra-cuu-level.md) · [Tạo đơn từ cơ hội](./tao-don-tu-co-hoi.md) · [Xem cơ hội theo Kanban, Danh sách, Phễu, Pivot](./xem-co-hoi-theo-dang-xem.md)
