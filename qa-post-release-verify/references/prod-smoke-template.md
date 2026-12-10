# Mẫu: intake, deploy facts, smoke, hotfix, file kết quả

Ghi tiếng Việt, giữ nguyên text UI gốc. Ô chưa biết ghi `Chưa rõ`, không đoán.

## 1. Intake và khóa an toàn

| Mục | Giá trị | Nguồn |
|---|---|---|
| Release / hotfix | ID, ticket, loại (release / hotfix) | |
| Bản kỳ vọng | version / tag / commit | |
| Thời điểm deploy | ngày giờ + múi giờ | |
| Feature được phép kiểm tra | | lời người dùng |
| Site được phép kiểm tra | | lời người dùng |
| Môi trường | PROD | |
| Cửa sổ kiểm tra | từ giờ đến giờ | |
| Tài khoản / role | tên phiên, role (không ghi mật khẩu) | |
| Thao tác ghi được duyệt | không có / liệt kê từng thao tác + dữ liệu test + cách dọn | |
| Baseline | nguồn, khoảng thời gian | |
| Người nhận báo cáo | tên, kênh, được gửi trực tiếp: có/không | |
| Người quyết rollback | tên / vai trò | |

Xác nhận bằng chữ trước khi chạy: `Kiểm tra PROD, feature <...>, site <...>, thao tác ghi: <không có | ...>.` Chưa có xác nhận thì chưa chạm PROD.

## 2. Deploy facts

Chỉ ghi điều quan sát được kèm nguồn. Không quan sát được: `Chưa xác nhận được`.

| ID | Điều cần xác nhận | Cách quan sát (đọc) | Kết quả quan sát | Khớp kỳ vọng? | Ghi chú |
|---|---|---|---|---|---|
| D1 | Version đang chạy | trang footer / `/health` / API version / release record | | Có / Không / Chưa xác nhận | |
| D2 | Migration hoặc job của release đã chạy | log job, bảng trạng thái, màn quản trị | | | |
| D3 | Cấu hình / feature flag đúng giá trị | màn cấu hình (chỉ xem) | | | |
| D4 | Kết nối bên thứ ba còn hoạt động | màn trạng thái tích hợp, log gọi ngoài | | | Không kích hoạt gọi thật |
| D5 | Không có lỗi khởi động | log ứng dụng quanh giờ deploy | | | |

Khớp kỳ vọng so với bản kỳ vọng (mục 1). D1 không khớp: dừng và báo ngay.

## 3. Checklist smoke

Nhóm **S1**: luồng bị đụng tới. Nhóm **S2**: vài luồng lõi (đăng nhập, trang chính, một luồng đọc dữ liệu quan trọng). Chỉ liệt kê luồng có lý do.

| ID | Nhóm | Luồng | Bước (chỉ đọc) | Expected | Nguồn Expected | Loại | Kết quả | Evidence | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| S1-01 | S1 | | | | REQ/AC/release note | Đọc | | | |
| S1-02 | S1 | | | | | Ghi (cần duyệt) | Not Run | | `Cần duyệt thao tác ghi` |
| S2-01 | S2 | Đăng nhập bằng phiên sẵn có | Mở trang chính | Hiển thị đúng role | | Đọc | | | |

Quy tắc:

- Kết quả: `Pass` / `Fail` / `Blocked` / `Not Run`. Thiếu nguồn Expected: `Blocked`, lý do `Need confirmation`.
- Loại `Ghi (cần duyệt)` chỉ chạy khi mục 1 liệt kê đúng thao tác đó.
- Evidence che PII: ảnh cắt hoặc che vùng dữ liệu khách, ID rút gọn.
- Chọn S2 từ luồng nghiệp vụ quan trọng của dự án. Không thêm luồng chỉ vì "tiện".

## 4. Hotfix

Chỉ điền khi là hotfix.

### 4.1 Bug gốc

| Mục | Giá trị |
|---|---|
| Bug ID / mô tả | |
| Bước tái hiện gốc | (trích từ bug report) |
| Dạng chỉ đọc trên PROD | bước xem kết quả của luồng đã sửa; nếu không có dạng chỉ đọc: `Cần duyệt thao tác ghi` |
| Expected sau sửa | (kèm nguồn: bug report, AC, ghi chú fix) |
| Kết quả | Pass / Fail / Blocked / Not Run |
| Evidence | |

### 4.2 Regression liên quan

| TC ID | Nguồn chọn (qa-bug P0/P1 / qa-regression-planning) | Loại | Kết quả trên PROD | Bằng chứng STG trước deploy | Ghi chú |
|---|---|---|---|---|---|
| | | Đọc | | link kết quả | |
| | | Ghi | Không chạy trên PROD | link kết quả | Chỉ có bằng chứng STG |

Cột "Bằng chứng STG" dẫn tham chiếu, không sao chép kết quả như thể đã chạy trên PROD.

### 4.3 Phạm vi xác nhận

| Phần | Xác nhận trên PROD | Chỉ có bằng chứng STG | Chưa xác nhận |
|---|---|---|---|
| Bug gốc | | | |
| Regression | | | |

## 5. File kết quả

```
# Kết quả kiểm tra sau release - <feature> - <ticket> - <YYMMDD>

Môi trường: PROD · site <...> · feature <...>
Release/hotfix: <ID> · bản kỳ vọng: <...> · bản quan sát: <... | Chưa xác nhận được>
Thời điểm deploy: <...> · bắt đầu kiểm tra: <...> · tester: <tên>
Thao tác ghi được duyệt: <không có | liệt kê>

## Deploy facts
<bảng mục 2>

## Smoke
<bảng mục 3> · Tổng: Pass <n> · Fail <n> · Blocked <n> · Not Run <n>

## Hotfix
<mục 4 hoặc "Không áp dụng">

## Theo dõi theo mốc
<bảng mốc trong observation-and-escalation.md>

## Bất thường và báo cáo
<danh sách: mô tả quan sát, mức, đã gửi / chưa gửi, evidence đã che PII>

## Tiêu chí rollback (đề xuất, chờ <người quyết> duyệt)
<tóm tắt hoặc "chưa soạn">

## Chưa kết luận
- Đã kiểm: <liệt kê ID>
- Chưa kiểm: <liệt kê ID + lý do>
- Chờ quyết: <việc, người quyết>
File này chỉ ghi điều quan sát được; không kết luận release ổn, nên rollback hay Go/No-go.
```
