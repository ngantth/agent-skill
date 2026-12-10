# Mẫu Đối Soát Số Liệu

## 1. Bảng định nghĩa metric

| # | Metric (tên hiển thị) | Nơi hiển thị | Công thức | Nguồn dữ liệu đối chứng | Kỳ / bộ lọc | Làm tròn / đơn vị | Sai số | Nguồn của công thức |
|---|---|---|---|---|---|---|---|---|
| M1 | | UI / export / API | | | | | `Need confirmation` nếu chưa có | [REQ-..] hoặc `Need confirmation` |

Cột "Nguồn của công thức" không được trống. Không điền công thức suy từ code hay từ số đang hiển thị.

## 2. Snapshot đầu vào

```text
Thời điểm lấy số hệ thống : <ngày giờ, múi giờ>
Thời điểm lấy dữ liệu nguồn: <ngày giờ, múi giờ>
Build / môi trường        : <version, STG>
Tài khoản / phạm vi dữ liệu: <tài khoản test, site/tenant>
Kỳ, bộ lọc                : <...>
Nguồn đối chứng           : <tên hệ thống nguồn / truy vấn chỉ đọc / file / bảng tính>
Múi giờ                   : hệ thống <..>, người dùng <..>, nguồn <..>
```

## 3. Kết quả đối soát

| Metric | Chiều (site / kỳ / bộ lọc) | Hệ thống | Đối chứng | Lệch tuyệt đối | Lệch % | Sai số | Kết luận |
|---|---|---|---|---|---|---|---|
| M1 | | | | | | | Match / Within tolerance / Mismatch / Cannot verify |

Kết luận:
- `Match`: bằng nhau theo cách làm tròn đã định nghĩa.
- `Within tolerance`: lệch nhưng trong sai số **có nguồn**.
- `Mismatch`: lệch ngoài sai số, hoặc chưa có sai số thì mọi độ lệch ngoài làm tròn.
- `Cannot verify`: thiếu công thức, thiếu nguồn đối chứng hoặc thiếu quyền; nêu lý do.

## 4. Phân tích Mismatch

| Metric | Nguyên nhân đã loại trừ (đánh dấu bằng chứng) | Nguyên nhân còn lại | Phân loại (Defect / Definition gap / Source drift / Tolerance) | Hành động |
|---|---|---|---|---|

Checklist nguyên nhân ở [mismatch-causes.md](mismatch-causes.md).

## 5. Phủ tình huống biên

| Tình huống | Đã kiểm | Kết quả / ghi chú |
|---|---|---|
| Ngày đầu và cuối kỳ (00:00 và 23:59:59) | | |
| Cắt múi giờ (UTC so với giờ địa phương) | | |
| Kỳ so sánh (kỳ trước, cùng kỳ năm trước), kỳ thiếu dữ liệu | | |
| Chia cho 0, mẫu số rỗng | | |
| `null` so với `0`, giá trị âm | | |
| Làm tròn từng dòng rồi cộng so với cộng rồi làm tròn | | |
| Dữ liệu trùng (dedupe) | | |
| Bộ lọc kết hợp, bộ lọc rỗng | | |
| Số dòng lớn, phân trang, cắt bớt kết quả | | |
| Dữ liệu nguồn thay đổi sau khi đồng bộ | | |
| Đơn vị (%, điểm, tiền tệ) và định dạng số | | |

## 6. Cách lấy đối chứng (gợi ý)

- **Bảng tính:** nhập dữ liệu gốc vào sheet riêng, tính bằng công thức rõ ràng, so từng ô với công thức SUMIFS, COUNTIFS hoặc tương đương. Ghi lại công thức dùng.
- **Truy vấn chỉ đọc:** chỉ `SELECT`, giới hạn theo site/kỳ, không chạy trên PROD trừ khi được chỉ định. Lưu truy vấn và kết quả (đã che PII) làm evidence.
- **Bộ dữ liệu có đáp án biết trước:** 5–20 dòng, đủ các nhánh logic; ghi đáp án tính tay trước khi xem kết quả hệ thống.
- **Nhất quán bề mặt:** so UI với export với API; tổng các dòng chi tiết với số tổng; số khi drill-down với số ở màn cha.

## 7. Mẫu mô tả cho bug draft (chỉ khi phân loại Defect)

```text
Metric: <tên>   Chiều: <site / kỳ / bộ lọc>   Build/Env: <...>
Công thức theo <nguồn>: <công thức>
Đầu vào (snapshot): <dữ liệu hoặc file, truy vấn>
Tính tay / đối chứng: <giá trị>   Hệ thống hiển thị: <giá trị>   Lệch: <..>
Đã loại trừ: múi giờ, thời điểm đồng bộ, định nghĩa metric, làm tròn, bộ lọc (kèm cách loại trừ)
Evidence: <ảnh, file, truy vấn đã che PII>
```

Soạn bug draft đầy đủ bằng `qa-bug-report`; người dùng tạo bug chính thức.
