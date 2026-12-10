# Checklist Bề Mặt Kiểm Tra Authorization

Dùng để sinh TC. Mỗi mục ghi ý tưởng test; Expected lấy từ ô ma trận có nguồn. Chỉ làm trên tenant và tài khoản test.

## 1. Chéo tenant (ngang)

Cùng role, đối tượng thuộc tenant/site khác.

| Kênh | Ý tưởng test |
|---|---|
| URL có ID | Đổi ID trong đường dẫn sang ID của tenant khác (xem, sửa, xóa) |
| Query/body API | Đổi `id`, `site_id`, `org_id`, `owner_id` trong request |
| Danh sách | Danh sách có lẫn bản ghi tenant khác không; đổi tham số phạm vi trong request |
| Tìm kiếm, gợi ý, autocomplete | Kết quả hoặc gợi ý có chứa dữ liệu tenant khác không |
| Tổng số, thống kê | Tổng và biểu đồ có tính cả dữ liệu tenant khác không |
| Export, báo cáo | File xuất có dòng của tenant khác không; xuất theo tham số phạm vi bị đổi |
| File, ảnh, tài liệu | Tải bằng đường dẫn hoặc ID của tenant khác |
| Thao tác hàng loạt | Danh sách ID trộn bản ghi của mình và của tenant khác: cả lô bị từ chối, hay chỉ phần của mình được xử lý (theo nguồn) |
| Liên kết dịch vụ bên thứ ba | Dùng kết nối/token đã liên kết của tenant khác |
| Link trong email, thông báo | Mở link do tenant khác nhận bằng tài khoản của mình |

## 2. Leo thang (dọc)

Role thấp thực hiện thao tác của role cao.

- Thao tác chỉ role cao thấy nút: gọi thẳng URL hoặc API.
- Thao tác quản trị: mời, đổi role, xóa người dùng, đổi cấu hình, đổi tenant.
- Tự nâng quyền: sửa trường role/permission của chính mình qua API hoặc form.
- Đổi trường không có trên UI (thêm field `role`, `owner`, `status` vào request).
- Thao tác thay mặt người khác (đặt `user_id` khác trong request).

## 3. Nhất quán UI và API

- Nút ẩn hoặc khóa ở UI nhưng API vẫn nhận.
- UI cho phép nhưng API từ chối (thông báo lỗi có dễ hiểu và đúng không).
- Quyền ở màn danh sách khác quyền ở màn chi tiết.
- Quyền theo field: field bị ẩn ở UI nhưng vẫn có trong response hoặc export.

## 4. Thay đổi trạng thái quyền

- Đổi role giữa phiên: phiên đang mở có hiệu lực mới ngay, sau đăng nhập lại, hoặc sau bao lâu (theo nguồn).
- Thu hồi quyền vào tenant: truy cập tiếp bằng phiên và token cũ.
- Vô hiệu hóa hoặc xóa người dùng: phiên cũ, token, link đã gửi, job định kỳ do người đó tạo.
- Chuyển quyền sở hữu bản ghi: chủ cũ còn truy cập được không.
- Hết phiên: thao tác với trang cũ chưa tải lại.
- Cache: sau đổi quyền, dữ liệu cũ có còn hiện từ cache hoặc tab khác không.

## 5. Chưa đăng nhập và trạng thái đặc biệt

- Truy cập trực tiếp URL và API nội bộ khi chưa đăng nhập.
- Tài khoản chưa xác nhận, bị khóa, hết hạn.
- Tenant bị tạm ngưng hoặc hết gói.
- Sau khi đăng xuất: nút Back, token cũ.

## 6. Kênh gián tiếp

- Email, thông báo, webhook chứa dữ liệu: người nhận có được phép xem không.
- Báo cáo định kỳ gửi cho người đã mất quyền.
- Log, trang lỗi, thông báo lỗi có lộ tên, ID hoặc dữ liệu của tenant khác không.
- Phân biệt "không tồn tại" với "không có quyền" có làm lộ sự tồn tại của bản ghi không (chỉ ghi nhận như Question nếu spec chưa nêu).

## Cách viết Expected cho Deny

```text
1. Phản hồi: <403 / 404 / chuyển hướng / thông báo> theo <nguồn>; chưa có nguồn: Need confirmation (Qx)
2. Không rò dữ liệu: nội dung, tên, ID, số lượng của đối tượng bị chặn không xuất hiện trong response
3. Không đổi trạng thái: đối tượng bị chặn giữ nguyên (kiểm tra qua UI hoặc API)
```

## Ghi chú an toàn

- Không brute force ID hàng loạt: dùng vài ID cụ thể do mình tạo.
- Gặp rò dữ liệu thật của người khác: dừng, không đọc thêm, báo riêng leader.
- Không dùng thông tin đăng nhập thật của người dùng; không ghi mật khẩu hay token vào evidence.
