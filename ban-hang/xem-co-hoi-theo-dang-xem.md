# Xem cơ hội theo Kanban, Danh sách, Phễu, Pivot

> Trang này giúp bạn chọn dạng xem hợp với việc đang làm, và dùng bộ lọc dựng sẵn, «Lọc nhanh», «Nhóm theo» để ra đúng nhóm cơ hội cần chăm. Dành cho tư vấn viên và trưởng nhóm.

__Khi nào dùng:__ đầu ngày tìm cơ hội cần gọi lại; trưởng nhóm xem đội đang dồn ở level nào.

__Trước khi bắt đầu:__ bạn chỉ thấy cơ hội nằm trong phạm vi xem của mình. Xem [Quyền theo vai và phạm vi xem](../bat-dau/tra-cuu-quyen-theo-vai.md). Cách gõ tìm, thêm điều kiện, chọn cột dùng chung cho nhiều màn ở [Tìm, lọc, chọn cột và sửa ngay trên bảng](../bat-dau/thao-tac-chung-tren-bang.md).

## Lúc mới mở màn «Cơ hội»

Màn mở ở dạng «Danh sách», bật sẵn bộ lọc «Cơ hội của tôi» và chip ngày "Thời điểm tạo: Tháng này". Cơ hội cập nhật gần nhất nằm trên cùng, mỗi trang 100 dòng.

Không thấy cơ hội tạo tháng trước: đổi mốc ở chip ngày (vd «Tháng trước», «90 ngày qua»), hoặc bấm x «Xoá tất cả bộ lọc» ở cuối ô tìm. Nút này bỏ cả «Cơ hội của tôi» và đưa ngày về «Tất cả».

## Bốn dạng xem

| Dạng | Dùng để | Điều cần biết |
|---|---|---|
| «Danh sách» | Làm việc hằng ngày: lọc, sửa ô, nhóm | Trên bảng có hai thẻ phễu «KÊNH SALE» và «KÊNH RESALE», tính theo bộ lọc đang áp (trừ lọc Level và Loại). Bấm một dòng bậc để lọc cơ hội đang dừng ở bậc đó; bấm lại để bỏ. |
| «Kanban» | Nhìn cơ hội theo bảy bậc, kéo thẻ để đổi level | Mỗi cột là một bậc (L0 tới L6), gập sẵn; bấm đầu cột để bung từng level. Theo mọi bộ lọc. Mỗi cột tải 40 thẻ. Kéo thẻ xem [Đổi level](./doi-level.md). |
| «Phễu» | Xem nhanh số cơ hội và tiền ở từng level | Tính trên mọi cơ hội bạn xem được, không theo bộ lọc. |
| «Pivot» | Bảng hai chiều, vd Level × Người phụ trách | Theo bộ lọc như Danh sách. Chọn «Dòng», «Cột», «Số đo». Bấm một ô để mở «Cơ hội trong ô này», rồi «Mở trong màn Danh sách →» nếu cần làm tiếp. |

## Lọc dựng sẵn

Bấm vào ô tìm (chưa gõ gì), cột «Bộ lọc» có các lọc dựng sẵn. Bấm để bật, bấm lại để tắt.

| Bộ lọc | Ra những cơ hội |
|---|---|
| «Cơ hội của tôi» | Bạn là người phụ trách |
| «Chưa phân công» | Chưa có người phụ trách. Chỉ người xem «Toàn hệ thống» thấy kết quả. |
| «Trùng SĐT» | Số điện thoại có ở từ hai cơ hội trở lên |
| «Việc quá hạn» · «Việc hôm nay» · «Việc sắp tới» | Có công việc chưa xong, hạn trước hôm nay / trong hôm nay / từ mai |
| «Won chưa thực thu» | Đang ở L6 mà chưa có hoá đơn, hoặc hoá đơn còn thu thiếu |
| «Chỉ vượt ngưỡng» | Nằm ở level hiện tại lâu hơn số ngày cảnh báo của level đó |
| «Lâu chưa cập nhật» | Lần cập nhật cuối đã quá số ngày Quản trị đặt ở «Cài đặt › Giai đoạn pipeline» |

## Lọc nhanh

1. Ở dạng «Danh sách», bấm chip «Lọc nhanh».
   → *Kết quả:* cột «Lọc nhanh» mở bên trái, gồm các nhóm Level, Người phụ trách, Sản phẩm quan tâm, Thẻ, Vấn đề / Mong muốn, Đội nhóm KD, Loại cơ hội, Khoá học nguồn, Sản phẩm nguồn, Sự kiện nguồn, Tái bán — truy nguyên, Chiến dịch, Nguồn, Phương tiện, Hình thức, Tên kênh.
2. Bấm một mục để lọc. Số cạnh mục là số cơ hội khớp, tính theo các bộ lọc khác đang bật.
3. Bấm «✕ Xoá» ở đầu cột để bỏ các lọc nhanh.

## Nhóm theo

1. Ở dạng «Danh sách», bấm vào ô tìm, cột «Nhóm theo», chọn «Level», «Người phụ trách», «Nguồn», «Chiến dịch», «Loại cơ hội» hoặc «Đội nhóm KD».
   → *Kết quả:* mỗi nhóm một dòng, ghi số cơ hội và tổng tiền. Bấm một nhóm để mở, tối đa 100 dòng mỗi nhóm.
2. Chọn «Không nhóm» để về bảng thường.

Bộ lọc hay dùng thì lưu ở cột «Yêu thích»: bấm «＋ Lưu bộ lọc hiện tại», đặt tên, bấm «Lưu». Lần sau bấm tên bộ lọc để áp lại.

> **Phần mềm hiện tại:**
> - Dạng «Phễu» không theo bộ lọc. Khi bạn gõ tìm hoặc lọc sản phẩm, «Phễu» chỉ đếm trong phần cơ hội đã tải sẵn. Cần phễu đúng bộ lọc thì xem hai thẻ phễu trên dạng «Danh sách».
> - Đặt «MĐ» (mặc định) cho một bộ lọc yêu thích gần như không có tác dụng, vì màn luôn mở với «Cơ hội của tôi» và «Tháng này». Bấm tên bộ lọc trong «Yêu thích» để áp.
> - Bấm lại mục «Cơ hội» ở menu, đổi sang màn khác bằng menu, hoặc tải lại trang (F5) thì mọi bộ lọc về mặc định. Mở một cơ hội rồi quay lại thì bộ lọc vẫn giữ.
> - Ở «Kanban», số cơ hội từng level và tiền đầu cột chỉ hiện khi không lọc gì.

__Liên quan:__ [Level của cơ hội và hành trình tới L6](./level-va-hanh-trinh-co-hoi.md) · [Đổi level](./doi-level.md) · [Sửa thông tin cơ hội](./sua-thong-tin-co-hoi.md) · [Tạo, dời và hoàn thành công việc](./cong-viec.md)
