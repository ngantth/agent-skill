# Catalog Dataset, Partition Và Kế Hoạch Seed

## 1. Bảng ràng buộc trường

| Trường | Kiểu | Độ dài / miền | Định dạng | Bắt buộc | Duy nhất | Nguồn |
|---|---|---|---|---|---|---|
| | | `L` = ? (`Need confirmation`) | | | | [REQ-..] |

## 2. Partition và biên mặc định

Áp dụng theo kiểu trường; bỏ dòng không liên quan.

| Kiểu | Giá trị nên có |
|---|---|
| Chuỗi | Hợp lệ điển hình; rỗng; chỉ khoảng trắng; khoảng trắng đầu/cuối; 1 ký tự; `L-1`, `L`, `L+1` ký tự; chuỗi có ký tự đặc biệt; chuỗi nhiều dòng; trùng với bản ghi có sẵn (khác hoa/thường, khác 全角/半角) |
| Số nguyên / thập phân | 0; âm; `min-1`, `min`, `max`, `max+1`; số thập phân vượt số chữ số cho phép; số dạng chữ; số rất lớn; dấu phân cách (`1,000`, `1.000`) |
| Ngày giờ | Ngày hợp lệ; ngày không tồn tại (30/2); đầu và cuối kỳ; trước và sau mốc cho phép; định dạng sai; rỗng |
| Enum / chọn | Từng giá trị; giá trị không có trong danh sách (qua API); rỗng |
| Email, URL, điện thoại | Hợp lệ; thiếu phần bắt buộc; ký tự đặc biệt cho phép; độ dài biên; có khoảng trắng; ký tự 全角 |
| File | Hợp lệ; rỗng (0 byte); đúng và vượt giới hạn dung lượng; sai định dạng; đuôi và nội dung không khớp; tên file tiếng Nhật, có khoảng trắng |
| Quan hệ | Có đủ; thiếu cha; nhiều con; con ở trạng thái khác nhau; tenant/site khác |
| Số lượng | 0 bản ghi; 1; vừa đủ một trang; trang đầy + 1; số lượng lớn (theo khả năng môi trường) |
| Trạng thái | Từng trạng thái; chuyển trạng thái hợp lệ và không hợp lệ; bản ghi đã xóa mềm |

Biên `L-1/L/L+1` chỉ cụ thể hóa khi `L` có nguồn. Chưa có thì giữ ký hiệu và ghi vào danh sách cần xác nhận.

## 3. Catalog dataset

| ID | Mục đích (partition / biên) | Trường | Giá trị | Cách tạo (UI / API / SQL / import) | Tiền điều kiện | TC liên quan | Cách dọn |
|---|---|---|---|---|---|---|---|
| DS-001 | Biên trên độ dài tên | name | 255 ký tự `あ` nếu `L`=255 (cần xác nhận `L`) | UI | Có site test | TC-012 | Xóa bản ghi có nhãn `QA_` |

Giá trị lớn có thể ghi dưới dạng quy tắc sinh ("lặp `あ` 255 lần") thay vì chép nguyên.

## 4. Nhãn nhận diện

```text
Tiền tố: QA_<ticket>_<yymmdd>_<mục đích ngắn>
Ví dụ  : QA_PRJ-123_261210_boundary
```

Áp cho tên, mã, email giả (`qa_<...>@example.com`) và mọi trường chuỗi có thể gắn nhãn. Trường bị giới hạn định dạng thì ghi nhãn vào bảng đối chiếu riêng.

## 5. Kế hoạch seed

1. Xác nhận môi trường là STG/local và ghi build.
2. Kiểm tra dữ liệu có sẵn: dữ liệu cũ, hỏng hoặc của người khác có ảnh hưởng TC không.
3. Tạo theo thứ tự phụ thuộc: tenant/site → người dùng và role → thực thể cha → thực thể con → trạng thái.
4. Tạo lặp lại được: chạy hai lần không sinh trùng hay lỗi (kiểm tra tồn tại trước khi tạo, hoặc dùng nhãn duy nhất).
5. Ghi lại ID dữ liệu đã tạo để dọn chính xác.
6. Xác nhận dữ liệu đúng trạng thái bằng một truy vấn hoặc màn hình xem.

## 6. Kế hoạch dọn dẹp

1. Chỉ dọn bản ghi có nhãn của mình và có trong danh sách ID đã tạo.
2. Dọn theo thứ tự ngược với seed (con trước, cha sau).
3. Khôi phục trạng thái ban đầu (cấu hình, role, số lượng) nếu TC đã đổi.
4. Xác nhận sau dọn bằng truy vấn đếm theo nhãn.
5. Không xóa hàng loạt theo điều kiện rộng; không chạy thao tác xóa trên PROD.
6. Dữ liệu thất bại giữa chừng: ghi lại để dọn thủ công, không bỏ lại.

## 7. Che PII

| Loại | Thay bằng |
|---|---|
| Họ tên | Tên giả rõ ràng (ví dụ `山田 テスト`, `Test User 01`) |
| Email | `qa_<mã>@example.com` (miền dành riêng cho ví dụ) |
| Điện thoại | Số giả theo định dạng hợp lệ, không thuộc người thật |
| Địa chỉ | Địa chỉ giả, mã bưu điện hợp lệ về định dạng |
| ID, token, khóa | Không dùng giá trị thật; tạo giả hoặc dùng khóa test do dự án cấp |

Cần dữ liệu thật từ PROD thì phải được cho phép bằng lời và ẩn danh trước, không đưa nguyên bản vào tài liệu hay báo cáo.
