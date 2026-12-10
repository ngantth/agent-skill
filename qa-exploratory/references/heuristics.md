# Heuristic Cho Exploratory Testing

Chọn 2–4 cái hợp charter. Heuristic gợi hướng đi, không phải oracle: phát hiện từ heuristic mà không có nguồn thì là Question.

## Khung bao phủ: SFDIPOT

| Chữ | Hỏi | Gợi ý cho web app |
|---|---|---|
| **S**tructure | Sản phẩm gồm những gì? | Màn hình, API, job nền, cấu hình, tích hợp bên thứ ba |
| **F**unction | Làm được gì? | Mọi hành động, kể cả hiếm (hủy, hoàn tác, import/export) |
| **D**ata | Xử lý dữ liệu nào? | Biên, rỗng, rất dài, ký tự lạ, tiếng Nhật, trùng lặp, số lượng lớn |
| **I**nterfaces | Giao tiếp với ai? | UI, API, file, email, webhook, OAuth, hệ thống nguồn |
| **P**latform | Chạy trên gì? | Trình duyệt, kích thước màn hình, múi giờ, ngôn ngữ, phiên bản |
| **O**perations | Dùng thế nào thật? | Role khác nhau, nhiều người cùng lúc, dữ liệu thật hay lệch |
| **T**ime | Phụ thuộc thời gian? | Cuối tháng/năm, múi giờ, phiên hết hạn, job định kỳ, thứ tự sự kiện |

## Tour (cách đi)

| Tour | Cách làm |
|---|---|
| Landmark | Đi qua các tính năng chính theo luồng chuẩn, rồi đổi thứ tự |
| Money | Tập trung tính năng tạo giá trị hoặc gây hậu quả lớn nếu sai (tính toán, thanh toán, báo cáo gửi khách) |
| Back-alley | Tính năng ít dùng, cấu hình sâu, màn hình cũ |
| Saboteur | Chủ động phá: ngắt giữa chừng, double submit, đóng tab, mất mạng, hết phiên |
| Garbage collector | Đi hết mọi mục (từng dòng, từng tab, từng link) để tìm chỗ hỏng |
| All-nighter | Để chạy lâu: phiên dài, job nền, tích lũy dữ liệu |
| Supermodel | Chỉ nhìn giao diện: căn chỉnh, chữ tràn, văn bản bị cắt, nhất quán |
| Antisocial | Dùng sai cách: nhập sai kiểu, bỏ trống, thứ tự ngược |

## Gợi ý riêng cho web app

- **Trạng thái và phiên:** nút Back/Refresh giữa luồng nhiều bước, mở nhiều tab, hết phiên giữa lúc nhập, đăng xuất ở tab khác.
- **Gửi lặp và đồng thời:** double click Submit, hai người sửa cùng bản ghi, thao tác khi đang tải.
- **Dữ liệu biên:** rỗng, khoảng trắng, một ký tự, đúng giới hạn, vượt giới hạn, ký tự đặc biệt, 全角/半角, emoji.
- **Thời gian:** ngày cuối tháng, 0h JST/UTC, năm nhuận, kỳ so sánh thiếu dữ liệu.
- **Lọc, tìm kiếm, phân trang:** kết hợp nhiều bộ lọc, trang cuối, đổi bộ lọc khi đang ở trang 3, sắp xếp sau khi lọc, tổng số so với số dòng hiển thị.
- **Phân quyền:** cùng thao tác bằng role thấp hơn; link của người khác; chuyển role rồi thao tác tiếp. Cần kiểm tra có hệ thống thì dùng `qa-permission-matrix`.
- **Tích hợp:** dịch vụ bên thứ ba chậm, lỗi, hết token, hủy liên kết rồi liên kết lại.
- **Import/export:** file rỗng, thiếu cột, encoding khác, số dòng lớn, công thức trong ô. Cần dữ liệu cụ thể thì dùng `qa-test-data`.
- **Thông báo và lỗi:** thông báo lỗi có hiểu được và đúng ngôn ngữ không; lỗi có để lại dữ liệu nửa chừng không.
- **Giao diện:** chữ tiếng Nhật dài tràn nút, bảng nhiều cột trên màn nhỏ, trạng thái loading/empty/error.

## Oracle (căn cứ để kết luận "sai")

Xếp từ mạnh đến yếu; chỉ hai nhóm đầu đủ để gọi là Bug.

| Nhóm | Ví dụ |
|---|---|
| Nguồn xác nhận | Spec, AC, REQ đã chốt, design đã duyệt, rule nghiệp vụ hiện hành, câu trả lời của khách |
| Ràng buộc khách quan | Dữ liệu mất hoặc sai không thể chấp nhận, lỗi hệ thống (5xx, màn hình trắng, exception hiển thị ra), vi phạm tiêu chuẩn đã cam kết |
| Heuristic (mức Question) | Nhất quán với màn hình hoặc tính năng khác, nhất quán với phiên bản trước, tên và nhãn khớp hành vi, hợp lý theo người dùng thông thường |

Gặp lỗi mà chỉ có heuristic: ghi là Question kèm lý do heuristic, nhờ BA/leader xác nhận.
