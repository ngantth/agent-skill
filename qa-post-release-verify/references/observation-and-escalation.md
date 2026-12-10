# Theo dõi sau deploy, tiêu chí rollback, tin báo động

## 1. Theo dõi theo mốc

Đọc cùng một bộ tín hiệu tại mỗi mốc. Mốc mặc định T+15 phút, T+1 giờ, T+24 giờ tính từ thời điểm deploy; đổi theo yêu cầu người dùng.

### Bộ tín hiệu (chọn theo hệ thống, chỉ lấy cái có quyền đọc)

| Tín hiệu | Nguồn đọc | Baseline | Ghi chú |
|---|---|---|---|
| Tỷ lệ lỗi 5xx / 4xx bất thường | log gateway, APM, dashboard | cùng khung giờ trước release (cùng thứ trong tuần nếu có tính chu kỳ) | |
| Lỗi ứng dụng mới (loại lỗi chưa từng thấy) | log ứng dụng, công cụ theo dõi lỗi | danh sách lỗi đã biết trước release | Ghi loại và số lần, không suy nguyên nhân |
| Thời gian phản hồi của luồng chính | APM, dashboard | cùng khung giờ trước release | |
| Job nền, queue, đồng bộ | màn quản trị, log job | lịch chạy bình thường | Tồn đọng, thất bại, chậm |
| Số liệu nghiệp vụ chính (số bản ghi tạo mới, số lượt dùng chức năng) | dashboard nghiệp vụ | cùng khung giờ trước release | Chỉ đọc |
| Kết nối bên thứ ba | màn trạng thái tích hợp, log gọi ngoài | trạng thái trước release | Không kích hoạt gọi thật |
| Phản hồi từ người dùng/CS | kênh hỗ trợ người dùng đã chỉ định | không có | Chỉ ghi số lượng và chủ đề, che PII |

### Bảng ghi mốc

| Mốc | Giờ đọc | Tín hiệu | Giá trị quan sát | Baseline | Nguồn | Nhận xét (chỉ nêu khác biệt có số) |
|---|---|---|---|---|---|---|
| T+15 phút | | | | | | |
| T+1 giờ | | | | | | |
| T+24 giờ | | | | | | |

Quy tắc ghi:

- Mỗi số có nguồn và giờ đọc. Không có baseline: ghi `Không có baseline, chỉ tham khảo`, không viết "bình thường" hay "bất thường".
- Có baseline: ghi chênh lệch bằng số (ví dụ `5xx: 12 → 40 / 15 phút`), không dùng tính từ mơ hồ.
- Không đọc được tín hiệu nào: `Chưa theo dõi được` và nêu người có quyền cần cung cấp. Không bịa số, không nội suy.
- Nguyên nhân của chênh lệch là giả thuyết, ghi rõ như vậy; QA không chốt root cause khi chưa có log.

## 2. Tiêu chí rollback (đề xuất)

QA **đề xuất ngưỡng**; người có thẩm quyền duyệt và quyết. Nên thống nhất trước khi theo dõi, không đặt ngưỡng sau khi đã thấy số.

| Điều kiện kích hoạt (ví dụ, chỉnh theo hệ thống) | Cách xác định | Mức đề xuất |
|---|---|---|
| Version quan sát khác bản kỳ vọng | D1 trong template | Blocker: báo ngay |
| Luồng lõi (S2) Fail, không có workaround | smoke | Blocker |
| Lộ dữ liệu người khác, quyền sai, dữ liệu bị đổi ngoài ý muốn | quan sát trực tiếp, log | Critical |
| Lỗi 5xx vượt ngưỡng đã thống nhất liên tục trong N phút | dashboard, log | Critical hoặc Major theo mức |
| Job/đồng bộ thất bại làm kẹt dữ liệu | màn quản trị, log job | Major trở lên |
| Chức năng của release Fail nhưng luồng lõi vẫn chạy | smoke S1 | Major: đề xuất sửa tiếp, rollback là lựa chọn |

Mỗi dòng ghi: ngưỡng cụ thể (số, khung thời gian), ai đo, ai quyết. Ngưỡng chưa thống nhất thì ghi `Chưa thống nhất`, không tự đặt thay người quyết.

Trình bày cho người quyết dạng lựa chọn kèm hệ quả đã biết, không đưa khuyến nghị cuối: `rollback` (mất gì, cần ai), `sửa tiếp (hotfix)`, `tiếp tục theo dõi`. Hệ quả chưa biết thì ghi `Chưa rõ`.

## 3. Tin báo động (nháp)

Dùng thang mức và nguyên tắc của [qa-execute](../../qa-execute/references/escalation-report.md): chỉ ghi điều quan sát, nguyên nhân là giả thuyết, một vấn đề một tin, che PII, không đặt tên người gây lỗi. Ghi `Chưa gửi` cho tới khi người dùng nêu rõ người nhận, kênh và cho phép gửi.

```
[QA ALERT PROD][<Mức>] <Feature> - <ID mục smoke hoặc tín hiệu>: <một dòng, chỉ nêu điều quan sát>
Release: <ID> · bản kỳ vọng <...> · bản quan sát <...> · deploy lúc <giờ>
Quan sát lúc: <giờ, múi giờ> · tester <tên>
Actual: <giá trị cụ thể, 1-2 câu>
Baseline / Expected: <giá trị + nguồn | Không có baseline>
Ảnh hưởng đã thấy: <phạm vi quan sát được; không suy đoán rộng hơn>
Phân loại sơ bộ (giả thuyết): <Product defect | Environment issue | Deploy issue | Config issue | Third-party | Chưa phân loại>
Evidence: <đường dẫn/link đã che PII>
Trạng thái kiểm tra: <Đã dừng | Đang chạy tiếp mục độc lập>
Cần người quyết: <một câu hỏi cụ thể, ví dụ: có kích hoạt rollback theo tiêu chí đã thống nhất không / xác nhận cấu hình / cấp quyền đọc log>
Trạng thái gửi: Chưa gửi
```

### Tin cập nhật theo mốc

```
[QA UPDATE PROD] <Feature> - <mốc T+...>
Đã kiểm: <ID> · Pass <n> · Fail <n> · Blocked <n> · Not Run <n>
Tín hiệu: <khác biệt có số so với baseline | không có baseline | chưa theo dõi được>
Mở: <vấn đề đang chờ quyết>
Trạng thái gửi: Chưa gửi
```

## 4. Điều kiện dừng phiên

Dừng thao tác trên PROD và báo ngay khi:

- Version quan sát khác bản kỳ vọng.
- Thấy dữ liệu người khác, thông tin nhạy cảm không đáng thấy, hoặc dữ liệu thay đổi mà không do thao tác đã duyệt.
- Bước kế tiếp sẽ ghi, gửi thông báo thật hoặc gọi dịch vụ ngoài mà chưa được duyệt.
- Không chắc đang ở PROD hay môi trường khác, hoặc site khác với site được phép.
- Hệ thống phản hồi lỗi diện rộng.

Sau khi dừng: thu evidence tối thiểu (ảnh, log đã che), không tìm cách "thử lại cho chắc" nếu thao tác có tác dụng phụ, và chờ người quyết trả lời.
