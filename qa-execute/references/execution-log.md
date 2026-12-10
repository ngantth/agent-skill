# Execution log

Lưu cạnh file TC nguồn với tên `EXEC_<tên file TC>_<YYMMDD>.md`, trừ khi dự án có quy ước khác (xem `projects/<tên>.md` nếu có). Nếu dự án yêu cầu header artifact, thêm đúng header của dự án phía trên (ví dụ Role: tester, Project, Ticket, Status: Draft, Sources).

```markdown
# Execution log: <feature / ticket>

- Run: <ngày giờ bắt đầu> · Chế độ: guided | driven
- Môi trường: <STG/local/...> · Build/version: <...> · Account test: <tên tài khoản, không ghi mật khẩu>
- Tester: <tên>
- Leader: <tên> · Kênh: <Slack channel/DM/...> · Gửi trực tiếp: Có | Không (soạn để người dùng gửi)
- Nguồn TC: <đường dẫn> · Status của nguồn: <Draft | Reviewed | Approved | không có header>
- Phạm vi: <toàn bộ | theo Priority | danh sách TC>

## Kết quả theo TC

| TC ID | Priority | Kết quả | Actual (khi Fail/Blocked) | Evidence | Báo leader (giờ, kênh, Đã gửi/Chưa gửi) |
|---|---|---|---|---|---|

Kết quả: `Pass`, `Fail`, `Blocked` (ghi lý do), `Not Run` (ghi lý do).

## Vấn đề đã báo

| # | Giờ | TC | Mức | Phân loại sơ bộ | Đã gửi | Leader phản hồi | Quyết định / hành động tiếp |
|---|---|---|---|---|---|---|---|

## Tổng kết

- Pass <n> · Fail <n> · Blocked <n> · Not Run <n>
- TC chưa chạy và lý do:
- Rủi ro còn lại:
- Việc cần người quyết (Go/No-go không thuộc phần này):
```
