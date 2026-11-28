# Tạo cơ hội cho khách mới

> Trang này giúp bạn tạo cơ hội khi một khách liên hệ mà CRM chưa có cơ hội nào cho nhu cầu đó, và gắn đúng hồ sơ khách ngay lúc tạo. Dành cho tư vấn viên và trưởng nhóm.

__Khi nào dùng:__ khách gọi hotline, nhắn trực tiếp hoặc được giới thiệu, và chưa có cơ hội cho sản phẩm khách hỏi. Khách cũ đã có vé quay lại mua tiếp thì xem thêm [Đặt Resale và gắn vé nguồn](./dat-resale-va-ve-nguon.md).

__Trước khi bắt đầu:__ theo bảng quyền hiện tại, Tư vấn viên, Trưởng nhóm và Quản trị đều tạo được cơ hội. Bạn cần ít nhất số điện thoại hoặc email của khách để hệ thống gắn hồ sơ khách.

## Kiểm trước: khách đã có cơ hội chưa

Nhiều cơ hội tự sinh, bạn không cần tạo tay:

- **Trang đăng ký (landing):** mỗi lượt khách đăng ký thành một cơ hội, người phụ trách theo cài đặt của trang. Khách đăng ký lại cùng sự kiện, cùng ngày thì hệ thống dùng lại cơ hội cũ.
- **«Hộp thư»:** nút «Tạo cơ hội & gán hội thoại» tạo cơ hội từ hội thoại Zalo. Xem [Nhắn Zalo với khách trong Hộp thư](./nhan-zalo-trong-hop-thu.md).
- **Đơn Pancake POS:** đơn gửi sang tự thành cơ hội ở level đầu; người phụ trách có thể để trống chờ phân công.

Vì vậy, trước khi tạo:

1. Ở màn «Cơ hội», bấm x «Xoá tất cả bộ lọc» trong ô tìm, rồi gõ số điện thoại của khách.
   → *Kết quả:* danh sách hiện các cơ hội có số đó mà bạn xem được.
2. Có băng vàng "Có {N} cơ hội trùng SĐT này đang được tư vấn viên khác phụ trách — sản phẩm: {tên sản phẩm}. Liên hệ quản lý nếu cần bàn giao — đừng tạo cơ hội mới trùng số." thì **không tạo**. Báo trưởng nhóm để [chuyển giao](./chuyen-giao-co-hoi.md).

## Các bước

1. Bấm «Cơ hội mới».
   → *Kết quả:* hộp «Tạo cơ hội mới» mở ra.
2. Gõ số vào «Số điện thoại», rồi bấm ra ngoài ô.
   - **Khách đã có hồ sơ:** form hiện "Đã gán KH: {tên}", và điền sẵn số, email theo hồ sơ. Kiểm đúng người. Hồ sơ sai tên hoặc số thì bấm «Sửa» cạnh dòng đó.
   - **Không hiện gì:** khách chưa có hồ sơ. Làm một trong hai cách ở bước 3.
3. Với khách mới:
   - **Cách nhanh:** gõ tên khách vào «Tên cơ hội / Khách hàng». Khi lưu, hệ thống tự lập hồ sơ khách từ tên, số điện thoại và email của cơ hội.
   - **Cách đủ thông tin:** ở ô «Khách hàng», bấm «Mới». Hộp «Thêm khách hàng» mở ra với tên, số, email đã điền; bổ sung khu vực, ngành nghề rồi bấm «Thêm khách hàng». Hồ sơ được gắn ngay vào form.
4. Chọn «Sản phẩm quan tâm». «Doanh thu dự kiến» tự bằng tổng giá các sản phẩm đã chọn.
5. Kiểm «Level pipeline» (mặc định L0-Lead mới), chọn «Kênh» đúng nơi khách tới. «Loại cơ hội» để «Sale». «Người phụ trách» mặc định là bạn.
6. Bấm «Tạo cơ hội».
   → *Kết quả:* báo "Đã tạo cơ hội “{tên}”"; hộp đóng lại, cơ hội mới nằm đầu danh sách.

Để trống «Tên cơ hội / Khách hàng» mà đã gắn khách thì tên tự đặt "Cơ hội của {tên khách}". Chưa gắn khách mà để trống tên thì form báo "Nhập tên cơ hội, hoặc gán Khách hàng để hệ thống tự đặt tên".

## Những chỗ dễ vướng

| Tình huống | Làm gì |
|---|---|
| Chọn level L6 ngay lúc tạo | Không được: cơ hội mới chưa có đơn. Tạo ở level trước, lập đơn và thu đủ phí; hệ thống tự lên L6. |
| Email khách trùng với nhiều hồ sơ | Hệ thống không đoán hồ sơ nào. Gắn tay ở ô «Khách hàng». |
| Không có cả số điện thoại lẫn email | Hệ thống không lập hồ sơ khách. Bổ sung số hoặc email, hoặc bấm «Mới» ở ô «Khách hàng». |

> **Phần mềm hiện tại:**
> - «Lưu & tạo tiếp» cũng đóng hộp như «Tạo cơ hội». Muốn tạo cơ hội kế tiếp, bấm lại «Cơ hội mới».
> - Đã có cơ hội cùng số điện thoại, cùng sự kiện của sản phẩm quan tâm và cùng ngày (ngày khai giảng, hoặc ngày tạo nếu sản phẩm chưa gắn sự kiện), hệ thống dùng lại cơ hội cũ mà vẫn báo "Đã tạo cơ hội “{tên}”" với tên cơ hội cũ. Thông tin bạn vừa điền không ghi đè cơ hội cũ; mở cơ hội đó để sửa tiếp.
> - Bấm «Tạo cơ hội» hai lần liền chỉ ra một cơ hội.

__Xử lý khi lỗi:__ xem [Khi không tạo hoặc không sửa được cơ hội, khách hàng](./su-co-co-hoi-va-khach.md).

__Liên quan:__ [Bắt đầu nhanh](./bat-dau-nhanh.md) · [Tìm, thêm và sửa hồ sơ khách hàng](./tim-them-sua-ho-so-khach.md) · [Gộp hồ sơ khách trùng và cơ hội trùng](./gop-khach-va-co-hoi-trung.md) · [Đặt Resale và gắn vé nguồn](./dat-resale-va-ve-nguon.md)
