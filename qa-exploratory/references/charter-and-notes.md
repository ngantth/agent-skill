# Mẫu Charter, Session Notes và Debrief

## Charter

```text
Charter ID: EX-<feature>-<nn>
Khám phá : <khu vực / luồng>
Bằng     : <tài nguyên: dữ liệu, role, thiết bị, công cụ>
Để tìm   : <rủi ro hoặc thông tin cần biết>
Oracle   : <spec / AC / design / REQ đã chốt; hoặc "chưa có oracle">
Môi trường / build : <STG ..., version ...>
Tài khoản / role   : <tài khoản test, không ghi mật khẩu>
Time-box : <45–90 phút>
Ngoài phạm vi : <điều không chạm trong session này>
```

Ví dụ: "Khám phá màn nhập point bằng dữ liệu biên cuối tháng và hai role khác nhau để tìm lỗi tính toán và lỗi phân quyền ở các nút thao tác."

Charter tốt: hẹp đủ xong trong time-box, nêu được rủi ro, không liệt kê từng bước thao tác.
Charter kém: "Test màn hình X" (không có rủi ro), hoặc "Test toàn bộ module Y" (quá rộng).

## Session notes

```text
Session: <Charter ID>   Người test: <tên>   Bắt đầu: <giờ>   Kết thúc: <giờ>
Build: <version>   Env: <STG>   Role: <...>
Thời gian (ước lượng %): Task __  Bug-investigation __  Setup __

[giờ] hành động ngắn → quan sát
[giờ] ... → ...  [BUG] BUG-n
[giờ] ... → ...  [Q] Q-n
[giờ] ... → ...  [IDEA] I-n
[giờ] ... → ...  [RISK] R-n

Parking lot (ngoài charter, để charter sau):
- ...
```

Mỗi mục `[BUG]` có chi tiết:

```text
BUG-n | Charter | Steps (ngắn) | Actual | Oracle (kèm nguồn) | Env/Build | Evidence | Tái hiện x/y | Mức độ sơ bộ
```

Mức độ và loại vấn đề (product defect, test issue, environment...) chỉ là giả thuyết sơ bộ. Soạn bug draft đầy đủ bằng `qa-bug-report`.

## Debrief (PROOF rút gọn)

```text
Past      : đã làm gì, trong bao lâu (khớp charter không, lệch ở đâu)
Results   : đã chạm (luồng, dữ liệu, role) / chưa chạm
Obstacles : điều cản trở (môi trường, dữ liệu, thiếu spec, thiếu quyền)
Outlook   : charter đề xuất tiếp theo (từ Parking lot và vùng chưa chạm)
Feelings  : vùng thấy "mong manh" dù chưa chứng minh được (ghi như giả thuyết)

Phát hiện:
| ID | Loại (Bug / Question / Idea / Risk) | Tóm tắt | Oracle / nguồn | Chuyển tới | Trạng thái |
```

Tóm tắt không quá một trang. Không viết "feature ổn", chỉ viết đã tìm thấy gì trong phạm vi đã chạm.

## Chuyển `[IDEA]` thành test case

Mỗi idea nêu: mục tiêu, điều kiện đầu, dữ liệu, kết quả kỳ vọng (kèm nguồn hoặc `Need confirmation`), mức ưu tiên đề xuất. Chuyển cho `qa-testcase-design` để chuẩn hóa theo template dự án.
