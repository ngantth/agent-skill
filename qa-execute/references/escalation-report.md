# Báo cáo cho leader

## Vấn đề cần báo ngay

| Tình huống | Phân loại sơ bộ (giả thuyết) |
|---|---|
| Actual khác Expected | Product defect |
| Không chạy tiếp được (precondition, test data, account, quyền không dùng được) | Test data issue / Environment issue |
| TC hoặc checklist thiếu step, thiếu Expected, mâu thuẫn, step không thực thi được | Test case issue |
| Expected không có nguồn hoặc mơ hồ | Requirement chưa rõ |
| Môi trường sai, sập, chậm bất thường, lỗi hạ tầng | Environment issue |
| Kết quả đổi giữa các lần chạy khi không có thay đổi gì | Flaky (rerun tối đa 2 lần rồi gửi Update) |
| Lỗi nằm ngoài TC đang chạy nhưng quan sát được | Product defect (ngoài phạm vi TC, ghi rõ) |
| Bước sắp chạm PROD, lộ secret/PII, hoặc thao tác phá hủy ngoài ý muốn | An toàn (dừng run) |

Ngoài các dòng trên, nếu người chạy thấy bất thường mà chưa biết xếp vào đâu thì vẫn báo, ghi rõ là chưa phân loại được.

## Mức độ

Dùng thang của `qa-bug-report`. Chỉ ghi Priority khi có thông tin về mức khẩn cấp nghiệp vụ.

| Mức | Khi nào | Hành động với run |
|---|---|---|
| Blocker | Không thể tiếp tục luồng quan trọng, không có workaround; môi trường sập; sắp chạm PROD | Dừng run, chờ leader |
| Critical | Mất hoặc lộ dữ liệu, security nghiêm trọng, crash diện rộng, core flow hỏng | Dừng run, chờ leader |
| Major | Chức năng chính sai, workaround khó; một TC lỗi chặn nhiều TC khác | Báo ngay, chạy tiếp TC độc lập, TC phụ thuộc → Blocked |
| Minor | Ảnh hưởng giới hạn, có workaround; lỗi TC/checklist; Expected mơ hồ | Báo ngay, chạy tiếp |
| Trivial | Cosmetic, wording | Báo ngay (tin ngắn), chạy tiếp |

Nhiều vấn đề Minor/Trivial cùng một nguyên nhân thì gộp thành một tin, nhưng vẫn gửi ngay khi gặp vấn đề đầu tiên.

Vấn đề không phải defect (Test case issue, Environment issue, Requirement chưa rõ): ghi `Mức: n/a (không phải defect)` và nêu hành động với run theo ảnh hưởng thực tế (chặn TC nào).

## Mẫu tin gửi leader

Viết tiếng Việt, ngắn, không emoji, dùng được cả khi dán vào Slack hoặc chat. Giữ nguyên text UI gốc.

```
[QA ALERT][<Mức>] <Dự án/Feature> - <TC ID>: <tiêu đề một dòng, chỉ nêu điều quan sát>
Run: <môi trường> · build <version> · <ngày giờ> · tester <tên>
Actual: <điều quan sát được, 1-2 câu, có giá trị cụ thể>
Expected: <Expected> (nguồn: <REQ/AC/Qx>)
Vị trí: <TC ID> step <n> · Tái hiện: <x/y | chưa thử | không thử vì có tác dụng phụ>
Ảnh hưởng quan sát: <phạm vi đã thấy; không suy đoán rộng hơn>
Phân loại sơ bộ (giả thuyết): <Product defect | Test case issue | Test data issue | Requirement chưa rõ | Environment issue | Flaky | Chưa phân loại>
Evidence: <đường dẫn/link ảnh, log, response đã che secret>
Trạng thái run: <Đã dừng | Đang chạy tiếp TC độc lập> · TC bị chặn: <danh sách hoặc không>
Cần leader quyết: <một câu hỏi cụ thể, ví dụ: có dừng run không / xác nhận Expected / xử lý môi trường>
```

### Tin Update

```
[QA UPDATE] <TC ID> - <tiêu đề gốc>
Thay đổi: <tái hiện x/y | phân loại đổi từ ... sang ... | mức đổi từ ... sang ... | leader đã quyết ...>
Trạng thái run: <...>
```

### Tin tổng kết run

```
[QA RUN SUMMARY] <Dự án/Feature> - <môi trường> · build <version>
Kết quả: Pass <n> · Fail <n> · Blocked <n> · Not Run <n> (tổng <n> TC)
Vấn đề đã báo: <số lượng> (mở: <n>, leader chưa phản hồi: <n>)
TC chưa chạy: <danh sách + lý do>
Rủi ro còn lại: <...>
```

## Quy tắc khi viết tin

- Không đặt tên người gây lỗi, không nêu root cause khi chưa có log/bằng chứng kỹ thuật.
- Không dán mật khẩu, token, dữ liệu cá nhân; che trong ảnh, URL và payload.
- Một vấn đề một tin. Không gộp lỗi độc lập khác nhau.
- Chưa gửi thì ghi rõ `Chưa gửi (đang chờ người dùng)` trong log, không để người dùng tưởng leader đã biết.
