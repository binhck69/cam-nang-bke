# Các level và nhóm level

> Bảng tra đủ 28 level đang chạy, mỗi level thuộc bậc nào, level nào tự đổi theo tiền; và mục «Cài đặt › Giai đoạn pipeline» để Quản trị cấu hình. Dành cho tư vấn viên, trưởng nhóm, quản trị.

Bộ level theo cấu hình ngày 28/11/2026. Quản trị đổi được tên, thứ tự, nhóm của level; danh sách trên phần mềm là danh sách đúng nhất. Level nào bạn tự đổi, level nào đi theo tiền: xem [Level của cơ hội và hành trình tới L6](./level-va-hanh-trinh-co-hoi.md).

## Bảng level

| Level | Bậc | Ghi chú |
|---|---|---|
| L0-Lead mới | L0 (Mới) | Level đầu, mặc định khi tạo cơ hội. Luôn đứng đầu danh sách. |
| L1.0-Chưa gọi | L1 (Chưa kết nối được) | Level của cơ hội từ trang đăng ký (landing) chưa ai tác động. |
| L1.1-KNM | L1 (Chưa kết nối được) | |
| L1.2-GLS | L1 (Chưa kết nối được) | |
| L1.3-Sai SĐT | L1 (Chưa kết nối được) | |
| L1.4-KNC | L1 (Chưa kết nối được) | |
| C3-Trùng lead | L1 (Chưa kết nối được) | |
| C3-Test lead | L1 (Chưa kết nối được) | |
| L2.0-Quan tâm | L2 (Quan tâm) | |
| L2.1-Đã tư vấn Zalo | L2 (Quan tâm) | |
| L2.2-Gọi lại KNM | L2 (Quan tâm) | |
| L2.3-Từ chối quan tâm | L2 (Quan tâm) | Không thành |
| L3.0-Tiềm năng | L3 (Tiềm năng) | |
| L3.1-Bận | L3 (Tiềm năng) | |
| L3.2-Vướng học phí | L3 (Tiềm năng) | |
| L3.3-Gọi lại KNM | L3 (Tiềm năng) | |
| L3.4-Từ chối mua hàng | L3 (Tiềm năng) | Không thành |
| L4.0-Có lịch hẹn ĐK/CK | L4 (Hẹn ĐK/CK) | |
| L4.1-Chờ sắp xếp | L4 (Hẹn ĐK/CK) | |
| L4.2-Cần cân nhắc | L4 (Hẹn ĐK/CK) | |
| L4.3-Cân nhắc tài chính | L4 (Hẹn ĐK/CK) | |
| L4.4-Từ chối đăng ký | L4 (Hẹn ĐK/CK) | Không thành |
| L5.1-Cọc phí | L5 (Cọc) | Tự lên khi đơn của cơ hội thu một phần, nếu cơ hội đang ở bậc thấp hơn. |
| L5.2-Hẹn full phí | L5 (Cọc) | |
| L5.3-Chuyển cọc | L5 (Cọc) | |
| L5.4-Huỷ cọc | L5 (Cọc) | Không thành |
| L6A-Sale full phí | L6 (Full phí) | Won. Tự lên khi đơn của cơ hội thu đủ, hoặc khi một dòng có sự kiện đã trả đủ và ra vé đầu tiên. Không xoá được khỏi bộ level. |
| L6B-Tự động full phí | L6 (Full phí) | Won. Tự lên thay cho L6A khi khách tự đăng ký trên trang đăng ký và tự trả đủ trong 5 phút, lúc cơ hội còn ở L1.0-Chưa gọi. |

- **Không thành:** cơ hội ở level này tính là mất trong báo cáo.
- **Won:** cơ hội ở level này tính là đã chốt. Chuyển tay vào L6A hoặc L6B khi cơ hội chưa có đơn thu đủ thì bị chặn; Trưởng nhóm và Quản trị vượt được khi ghi lý do. Xem [Đổi level, và lên L6 khi chưa có đơn thu đủ](./doi-level.md).
- Kanban xếp cột theo bậc, không theo từng level. Kéo thẻ sang một cột có nhiều level thì hệ thống hỏi chọn level nào.

## «Cài đặt › Giai đoạn pipeline»

Chỉ Quản trị thấy mục này. Màn có ba khối.

**«Lâu chưa cập nhật»:** một ngưỡng chung cho cột «Từ lần cập nhật» và lọc nhanh «Lâu chưa cập nhật» ở «Cơ hội» và «Chăm sóc vé». Quá số ngày này thì con số tô đỏ; để trống là tắt. Bấm «Lưu ngưỡng»; báo "Đã lưu: quá {n} ngày không cập nhật thì tô đỏ" hoặc "Đã tắt cảnh báo lâu chưa cập nhật".

**«Nhóm giai đoạn»:** mỗi nhóm là một cột Kanban và một dòng phễu, theo đúng thứ tự trong danh sách; đây là bảy bậc ở bảng trên. Mỗi nhóm có mã, tên và mô tả (hiện khi rê chuột lên đầu cột). Dùng «Thêm nhóm», mũi tên lên, xuống và nút xoá.

**«Giai đoạn Sale pipeline»:** mỗi dòng là một level.

| Ô trên dòng | Dùng để |
|---|---|
| Màu | Màu của level |
| Mã | Mã ngắn, hiện trên thanh giai đoạn |
| Tên | Tên đầy đủ, vd «L2.0-Quan tâm» |
| Nhãn ngắn | Chữ hiện ở cột Kanban |
| Nhóm | Bậc chứa level. Để trống thì suy theo mã: C3… vào L1, Lx… vào Lx |
| «Cảnh báo sau (ngày)» | Cơ hội nằm ở level quá số ngày này thì con số thời gian trên thẻ tô đỏ. Trống là tắt. Level Won không cảnh báo. |
| «Won» / «Lost» | Won: tính là đã chốt (tính doanh thu Won, ghi ngày chốt). Lost: tính là mất. Một level không vừa Won vừa Lost. |
| Lên, Xuống, «Xoá giai đoạn» | Đổi thứ tự, xoá level |

- Level đầu (L0-Lead mới) ghi «Đầu phễu»: không đổi chỗ, không xoá được.
- L6A ghi «Won ✓»: luôn là Won, không xoá được.
- «Thêm giai đoạn» thêm một dòng ở cuối danh sách.
- Bấm «Lưu giai đoạn» để lưu cả nhóm lẫn level. Báo "Đã lưu cấu hình giai đoạn pipeline".
- Cơ hội giữ level theo từng dòng, nên đổi tên, màu, nhóm hay thứ tự không làm cơ hội đổi level.

## Câu báo khi lưu

| Bạn thấy | Vì sao | Làm gì |
|---|---|---|
| "Tên giai đoạn không được để trống" | Có dòng chưa có tên | Điền tên rồi lưu lại |
| "Lỗi: Pipeline cần ít nhất 3 giai đoạn" | Xoá tới mức còn dưới 3 level | Giữ ít nhất 3 level |
| "Lỗi: Không thể xoá "{tên}" — còn {n} cơ hội ở giai đoạn này. Chuyển chúng sang giai đoạn khác trước." | Level định xoá vẫn còn cơ hội | Lọc cơ hội ở level đó, đổi sang level khác (sửa hàng loạt trên bảng hoặc cập nhật từ file), rồi xoá |
| "Lỗi: Giai đoạn "{tên}" không thể vừa Won vừa Lost" | Một dòng bật cả hai | Tắt một trong hai |
| "Lỗi: Giai đoạn đầu tiên (id s1) phải giữ nguyên vị trí" | Level đầu bị đổi chỗ | Tải lại trang, làm lại mà không đụng dòng «Đầu phễu» |
| "Lỗi: Phải có giai đoạn Won (id s8)" | L6A bị bỏ khỏi danh sách | Tải lại trang, giữ dòng «Won ✓» |
| "Không xoá được nhóm «{tên}» — còn {n} giai đoạn đang khai: {…}. Đổi nhóm cho các giai đoạn này trước." | Nhóm còn level đang dùng | Đổi ô «Nhóm» của các level đó rồi xoá nhóm |
| "Lỗi: Mã nhóm không hợp lệ (chỉ chữ, số, _): {mã}" | Mã nhóm có dấu cách, dấu tiếng Việt hoặc ký tự lạ | Sửa mã chỉ còn chữ, số, dấu gạch dưới |
| "Lỗi: Trùng mã nhóm: {mã}" | Hai nhóm cùng mã | Đổi một mã |
| "Lỗi: Nhóm {mã} thiếu tên" | Nhóm chưa có tên | Điền tên nhóm |

__Liên quan:__ [Level của cơ hội và hành trình tới L6](./level-va-hanh-trinh-co-hoi.md) · [Đổi level, và lên L6 khi chưa có đơn thu đủ](./doi-level.md) · [Khi không đổi được level](./su-co-doi-level.md) · [Thuật ngữ](../bat-dau/thuat-ngu.md)
