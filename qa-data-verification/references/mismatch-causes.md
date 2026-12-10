# Checklist Nguyên Nhân Chênh Lệch Số Liệu

Đi từ trên xuống. Mỗi mục: nghi vấn, cách loại trừ. Chỉ khi các mục liên quan đã loại trừ hoặc xác nhận mới gọi là Defect.

| # | Nghi vấn | Cách loại trừ |
|---|---|---|
| 1 | **Múi giờ và ngày cắt kỳ:** hệ thống lưu UTC, hiển thị giờ địa phương, nguồn dùng múi giờ khác (ví dụ ngày theo múi giờ của tài khoản nguồn) | Ghi múi giờ của từng bên; tính lại với đúng múi giờ; thử dữ liệu sát 0h |
| 2 | **Thời điểm đồng bộ và độ trễ dữ liệu:** nguồn bên thứ ba thường cập nhật chậm; số ngày gần nhất chưa ổn định | So lại sau khi nguồn ổn định hoặc dùng kỳ cũ hơn; ghi thời điểm đồng bộ cuối |
| 3 | **Định nghĩa metric khác nhau:** ví dụ người dùng so với phiên, lượt xem so với lượt hiển thị, trung bình theo dòng so với theo tổng | Đối chiếu định nghĩa trong spec và tài liệu của nguồn; nếu chưa rõ thì Definition gap |
| 4 | **Quy tắc riêng của nguồn:** lấy mẫu, ngưỡng ẩn dữ liệu, truy vấn ẩn danh bị lược bỏ, giới hạn số dòng trả về | Xem tài liệu của nguồn; thử phạm vi hẹp hơn để tránh lấy mẫu hoặc cắt bớt |
| 5 | **Làm tròn:** tròn từng dòng rồi cộng khác cộng rồi tròn; tròn xuống, lên hay half-up; số chữ số thập phân | Tính cả hai cách; so với quy tắc trong spec |
| 6 | **Bộ lọc không đồng nhất:** UI mặc định lọc (trạng thái, loại, phạm vi) còn đối chứng thì không | Liệt kê mọi bộ lọc mặc định của UI; áp dụng giống nhau cho đối chứng |
| 7 | **Dữ liệu trùng hoặc bị loại:** dedupe khác nhau, bản ghi đã xóa mềm hoặc lưu trữ | Đếm trùng ở nguồn; kiểm tra trạng thái bản ghi |
| 8 | **null so với 0, thiếu dữ liệu:** thiếu có bị tính là 0 trong trung bình không | Thử dòng có null; so với quy tắc trong spec |
| 9 | **Kỳ so sánh:** cách chọn kỳ trước (số ngày bằng nhau, hay cả tháng trước), tháng ngắn dài khác nhau | Tính tay hai kỳ; so với quy tắc trong spec |
| 10 | **Phân trang, cắt bớt:** tổng trên UI chỉ cộng trang đang xem hoặc bị giới hạn số dòng | Đổi kích thước trang; so tổng với export đầy đủ |
| 11 | **Dữ liệu nguồn đổi sau đồng bộ:** bản ghi được sửa hoặc xóa ở nguồn nhưng hệ thống chưa cập nhật | So thời điểm sửa ở nguồn với thời điểm đồng bộ cuối |
| 12 | **Phân quyền và phạm vi:** tài khoản test thấy tập dữ liệu khác với tài khoản lấy đối chứng | Dùng cùng phạm vi dữ liệu; ghi tài khoản của từng bên |
| 13 | **Đơn vị và định dạng:** %, điểm, tiền tệ, dấu phân cách hàng nghìn và thập phân theo ngôn ngữ | Chuẩn hóa về một định dạng trước khi so |
| 14 | **Dữ liệu seed hoặc dữ liệu cũ:** STG chứa dữ liệu hỗn hợp, không phản ánh logic hiện hành | Dùng bộ dữ liệu có đáp án biết trước để cô lập |

## Phân loại cuối cùng

| Kết quả | Điều kiện | Chuyển tới |
|---|---|---|
| Defect | Công thức có nguồn, đầu vào đã đóng băng, các nguyên nhân liên quan đã loại trừ, vẫn lệch ngoài sai số | `qa-bug-report` |
| Definition gap | Spec không nêu rõ công thức, đơn vị hoặc quy tắc làm tròn | Câu hỏi cho BA/leader (`Need confirmation`) |
| Source drift | Chênh lệch do nguồn đổi hoặc chưa đồng bộ | Ghi nhận, kiểm tra lại sau khi ổn định; nếu hệ thống đáng lẽ phải cập nhật thì chuyển thành Question |
| Tolerance | Lệch nhỏ, chưa có sai số được duyệt | Câu hỏi: sai số chấp nhận là bao nhiêu |

Chưa loại trừ hết nguyên nhân thì kết luận `Cannot verify` kèm danh sách việc còn phải làm; không báo Defect sớm.
