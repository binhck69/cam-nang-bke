# Xuất bảng kê MISA

> Trang này giúp bạn xuất chứng từ bán hàng từ màn «Hoá đơn» ra file theo mẫu nhập của MISA. Dành cho kế toán.

__Khi nào dùng:__ cuối kỳ cần đưa hoá đơn sang MISA, hoặc cần gửi một nhóm hoá đơn cho kế toán.

__Trước khi bắt đầu:__
- Ai vào được màn «Hoá đơn» đều xuất được. Theo bảng quyền hiện tại, cả ba vai có quyền xem hoá đơn.
- File chỉ gồm hoá đơn trong phạm vi xem của bạn, tính theo người phụ trách hoá đơn. Muốn xuất đủ cả công ty, tài khoản cần phạm vi «Toàn hệ thống».
- File bỏ hoá đơn «Nháp» và «Đã huỷ».

## Xuất theo kỳ

1. Vào «Hoá đơn».
2. Bấm vào ô tìm để mở bộ lọc, chọn «Ngày». Ở «Trường ngày» chọn «Ngày phát hành», rồi chọn mốc («Tháng trước», «Quý này»…) hoặc «Tuỳ chọn» để điền từ ngày, đến ngày.
   → *Kết quả:* ô tìm có chip «Ngày phát hành: …», danh sách chỉ còn hoá đơn phát hành trong kỳ.
3. Thu hẹp thêm nếu cần: «Trạng thái», «Người phụ trách», «Đội nhóm KD», «Thuế GTGT», hoặc «Thanh toán» («Còn nợ», «Đã thu đủ») ở «Lọc nhanh».
4. Bấm «MISA CSV» (file .csv) hoặc «MISA Excel» (file .xls) ở đầu màn. Hai nút cho cùng nội dung.
   → *Kết quả:* trình duyệt tải file «chung-tu-ban-hang-misa-{ngày}». Lời báo "Đã xuất {n} hoá đơn ({m} dòng) theo mẫu MISA", kèm " — loại {k} HĐ nháp/huỷ" khi có hoá đơn bị bỏ.

## Xuất vài hoá đơn đã chọn

1. Tích ô đầu dòng các hoá đơn cần xuất.
2. Bấm «MISA CSV» hoặc «MISA Excel» trên thanh hàng loạt.
   → *Kết quả:* tải file có chữ «chon» trong tên; báo "Đã xuất {n} hoá đơn đã chọn ({m} dòng) theo mẫu MISA".

Chỉ tích được các dòng của trang đang xem (100 dòng một trang). Nhiều hơn thì xuất theo bộ lọc.

## File có gì

- Mỗi dòng là một sản phẩm của hoá đơn. Thông tin hoá đơn lặp lại trên từng dòng, gom theo «Số chứng từ» (mã hoá đơn). «Ngày chứng từ» và «Ngày hạch toán» lấy theo «Ngày phát hành».
- Thông tin khách: tên, «Địa chỉ», «Mã số thuế» lấy từ hoá đơn. Hoá đơn cho đơn vị thì điền «Mã số thuế người mua» trước khi xuất.
- Trạng thái: «Trạng thái hoá đơn», «Trạng thái đơn hàng», «Trạng thái thu (đơn)», «Trạng thái thanh toán (HĐ)».
- Tiền cấp hoá đơn, chỉ ghi ở dòng đầu của mỗi hoá đơn: «Tổng tiền hoá đơn», «Đã thu (HĐ)», «Còn nợ (HĐ)», «Ngày thanh toán đủ».
- Tiền cấp dòng: SL, đơn giá, chiết khấu, «Thành tiền sau CK (dòng đơn)» là thành tiền cả dòng trên đơn, «Số tiền thuộc chứng từ này» là phần của dòng nằm trong hoá đơn này. Hoá đơn thu từng đợt thì hai số này khác nhau, và «Diễn giải» của dòng ghi "· thu {x} trong {y}".
- «Mã hàng» là mã sản phẩm. Dòng không có mã sản phẩm ra «HOCPHI»; vì vậy khi lập đơn luôn chọn sản phẩm từ danh mục.
- Hai cột cuối «Mã thanh toán ĐH» (DH…) và «Mã thanh toán HĐ» (HD…) là mã khách ghi khi chuyển khoản, dùng để đối soát sao kê.

## Những chỗ dễ vướng

- File theo đúng bộ lọc đang bật, không theo ba thẻ số đầu màn. Ba thẻ chỉ theo phạm vi, người phụ trách và ngày phát hành, nên số tiền trên thẻ có thể khác tổng trong file.
- Chọn một nhóm ở dải «Nhóm theo» không thu hẹp file. Muốn thu hẹp thì dùng bộ lọc.
- Hoá đơn tự lập khi tiền về có ngày phát hành là ngày tiền về. Lọc theo «Ngày phát hành» là lọc theo ngày đó.
- File không có dòng đảo cho hoá đơn bị huỷ. Hoá đơn đã lên MISA rồi mới huỷ thì kế toán xử lý tay bên MISA.
- Một lần xuất tối đa 50.000 hoá đơn.
- Chứng từ thu tiền xuất riêng ở màn «Thanh toán», nút «Thu tiền MISA CSV» / «Thu tiền MISA Excel».

__Liên quan:__ [Xuất hoá đơn cho đơn đã xác nhận](./xuat-hoa-don.md) · [Điều chỉnh hoặc huỷ hoá đơn](./dieu-chinh-hoac-huy-hoa-don.md) · [Tìm, lọc, chọn cột và sửa ngay trên bảng](../bat-dau/thao-tac-chung-tren-bang.md) · [Quyền theo vai và phạm vi xem](../bat-dau/tra-cuu-quyen-theo-vai.md)
