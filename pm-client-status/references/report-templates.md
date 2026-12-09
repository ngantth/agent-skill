# Mẫu báo cáo PM

Điền từ artifact thật. Giữ `<...>` là chỗ cần thay. Ngày `YYYY/MM/DD`.

## 1. Báo cáo tiến độ — bản VN (nội bộ)

```
# Status <feature> (<ticket>) — <ngày>

## Tiến độ
| Bước | Artifact | Status | QA review |
|---|---|---|---|
| Brse | <file> | Approved/Reviewed/Draft | PASS/... |
| BA | <file> | | |
| Tester | <file> | | |
| PM | <file> | | |

Tổng: <x>/<4> bước Approved.

## Bug
| Severity | Mở | Đóng |
|---|---|---|
| P0 | | |
| P1 | | |

## Blocker
- <blocker + đang chờ ai>

## Câu hỏi khách quá SLA
- <CL-xx, gửi ngày, quá hạn, owner>
```

## 2. Báo cáo cho khách — bản JP (kính ngữ, đã lọc nội bộ)

Khung 日次/週次報告. Chỉ nêu tiến độ, hạng mục, điểm cần khách xác nhận. Không nêu tên người nội bộ, lỗi nội bộ, lý do chậm đổ lỗi.

```
<会社名> ご担当者様

お世話になっております。<ticket>（<機能名>）の進捗をご報告いたします。

■ 進捗状況
・<項目>：<完了 / 対応中 / 確認待ち>

■ ご確認をお願いしたい点（期限：<日付>）
・<質問1>
・<質問2>

■ 今後の予定
・<次のステップ>

ご確認のほど、よろしくお願いいたします。
```

Kèm bản VN đối chiếu từng dòng để người PM kiểm nghĩa trước khi gửi.

## 3. Risk & Issue register

```
| ID | Loại | Nội dung | Mức | Owner | Cách giảm | Trạng thái |
|---|---|---|---|---|---|---|
| RK-01 | Risk | | Cao/TB/Thấp | | | Open/Closed |
| IS-01 | Issue | | | | | |
```

## 4. SLA tracker (câu hỏi khách)

```
| CL | Nội dung | Mức | Gửi ngày | Hạn | Trạng thái | Quá hạn? |
|---|---|---|---|---|---|---|
| CL-01 | | Blocking | | +2 ngày làm việc | Open/Answered | Có/Không |
| CL-02 | | Important | | +5 ngày làm việc | | |
```

Blocking: 2 ngày làm việc. Important: 5 ngày làm việc. Quá hạn → đưa lên Blocker + escalate.

## 5. Gói Go/No-go (dữ liệu cho người quyết)

Không kết luận. Chỉ bày dữ liệu:

```
## Go/No-go data — <feature> (<ngày>)
- Coverage: <mỗi REQ có TC? vùng High Risk đủ?>
- Bug mở: P0 <n>, P1 <n>, P2 <n>
- Câu hỏi Open còn chặn: <danh sách CL>
- TC chưa chạy / Blocked: <n>
- Exit criteria dự án: <đạt/chưa, dẫn nguồn>

→ Quyết định: (để trống cho người)
```

Nối tiếp bằng skill `qa-go-no-go` nếu cần bộ checklist quyết định đầy đủ.
