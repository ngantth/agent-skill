# Mẫu Ma Trận Phân Quyền Và Test Case

## Chú giải ô

| Ký hiệu | Nghĩa |
|---|---|
| `A` | Allow: được phép (có nguồn) |
| `D` | Deny: bị chặn (có nguồn) |
| `P` | Partial: theo field hoặc bản ghi, ghi rõ phần nào |
| `?` | Need confirmation: chưa có nguồn, đưa vào câu hỏi |

Mỗi ô ghi kèm nguồn ngắn, ví dụ `A [REQ-12]`. Ô không có nguồn chỉ được là `?`.

## Ma trận

Hàng: role × quan hệ với dữ liệu. Cột: tài nguyên × hành động.

Ví dụ minh họa (giá trị chỉ để mẫu, không phải rule thật):

| Role / quan hệ | Danh sách bản ghi: xem | Bản ghi: sửa | Bản ghi: xóa | Export | Quản lý người dùng |
|---|---|---|---|---|---|
| Admin, tenant của mình | A [REQ-1] | A [REQ-1] | A [REQ-1] | A [REQ-4] | A [REQ-6] |
| Admin, tenant khác | D [REQ-2] | D [REQ-2] | D [REQ-2] | D [REQ-2] | D [REQ-2] |
| Member, tenant của mình | A [REQ-1] | P: chỉ bản ghi do mình tạo [REQ-3] | ? | ? | D [REQ-6] |
| Member, tenant khác | D [REQ-2] | D [REQ-2] | D [REQ-2] | D [REQ-2] | D [REQ-2] |
| Viewer, tenant của mình | A [REQ-1] | D [REQ-3] | D [REQ-3] | ? | D [REQ-6] |
| Chưa đăng nhập | D [REQ-5] | D [REQ-5] | D [REQ-5] | D [REQ-5] | D [REQ-5] |
| Tài khoản bị vô hiệu hóa | D [REQ-5] | D [REQ-5] | D [REQ-5] | D [REQ-5] | D [REQ-5] |

Hàng cần có: mọi role, quan hệ own và other, chưa đăng nhập, tài khoản bị vô hiệu hóa hoặc hết hạn. Role có phạm vi nhiều tenant thì thêm hàng cho từng kiểu gán.

## Thống kê bao phủ

```text
Tổng ô: __   Có TC: __   Need confirmation: __   Chưa phủ (lý do): __
```

## Mẫu test case

Cột theo template TC của dự án (nếu khác thì theo dự án):

| TC ID | REQ | Test objective | Type | Priority | Preconditions | Test data | Steps | Expected result |
|---|---|---|---|---|---|---|---|---|

Ví dụ:

| TC ID | REQ | Test objective | Type | Priority | Preconditions | Test data | Steps | Expected result |
|---|---|---|---|---|---|---|---|---|
| PM-001 | REQ-2 | Member của tenant A không đọc được bản ghi của tenant B qua URL trực tiếp | Negative | P0 | Có tenant A, B; user `member_a`; bản ghi `rec_b` thuộc B | `member_a`, `rec_b` | 1. Đăng nhập `member_a`<br>2. Mở URL chi tiết của `rec_b` | Phản hồi theo Deny của REQ-2 hoặc `Need confirmation (Q1)` nếu chưa chốt kiểu phản hồi; trang không hiển thị nội dung `rec_b`; dữ liệu `rec_b` không đổi |
| PM-002 | REQ-2 | Cùng yêu cầu bằng API | Negative | P0 | Như PM-001, có token của `member_a` | `member_a`, `rec_b` | 1. Gọi API đọc `rec_b` bằng token `member_a` | Bị từ chối theo REQ-2; body không chứa dữ liệu của `rec_b` |
| PM-010 | REQ-3 | Viewer không sửa được bản ghi dù gọi API trực tiếp | Negative | P1 | User `viewer_a`; bản ghi `rec_a` | `viewer_a`, `rec_a` | 1. Gọi API sửa `rec_a` bằng token `viewer_a` | Bị từ chối theo REQ-3; `rec_a` không đổi |

Expected của Deny luôn gồm ba phần: phản hồi, không rò dữ liệu, không đổi trạng thái.

## Câu hỏi cần xác nhận

| # | Ô ma trận | Câu hỏi | Tác động nếu hiểu sai | Ai chốt |
|---|---|---|---|---|
| Q1 | Mọi ô Deny | Khi bị chặn, trả 403, 404 hay chuyển hướng? | Expected của toàn bộ TC Deny | BA / khách |
| Q2 | Member, xóa | Member có được xóa bản ghi do mình tạo không? | TC xóa của Member | BA / khách |

## Thứ tự thực hiện gợi ý

1. TC chéo tenant P0, qua cả UI và API.
2. TC dọc cho thao tác phá hủy và quản trị.
3. TC trạng thái: đổi role, thu hồi, vô hiệu hóa rồi thao tác tiếp bằng phiên cũ.
4. TC kênh gián tiếp: export, tìm kiếm, tổng số, link email, thao tác hàng loạt.
5. TC chỉ khác biệt UI.
