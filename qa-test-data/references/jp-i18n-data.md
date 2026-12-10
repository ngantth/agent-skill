# Dữ Liệu Tiếng Nhật, Unicode, Thời Gian Và File

Chọn dòng liên quan TC. Mã điểm Unicode (code point) ghi kèm để copy đúng ký tự. Expected vẫn lấy từ spec: dữ liệu chỉ để lộ lỗi.

## 1. Ký tự tiếng Nhật và Unicode

| Giá trị | Code point | Mục đích |
|---|---|---|
| `ＡＢＣ１２３` | U+FF21..U+FF23, U+FF11..U+FF13 | 全角 chữ và số: validation số, tìm kiếm, so khớp với bản 半角 |
| `ｶﾀｶﾅ` | U+FF76 U+FF80 U+FF76 U+FF85 | 半角カナ: validation, CSV, so khớp, sắp xếp |
| `山田　太郎` | U+3000 giữa họ và tên | Khoảng trắng 全角: trim, tách họ tên, khớp với khoảng trắng thường |
| ` abc ` và `　abc　` | U+0020, U+3000 | Khoảng trắng đầu/cuối: trim, so khớp, trùng lặp |
| `が` so với `か` + U+3099 | U+304C so với U+304B U+3099 | Dạng chuẩn hóa NFC và NFD: trùng lặp, tìm kiếm, sắp xếp (file từ macOS hay ở dạng NFD) |
| `ー` `－` `―` `-` `−` | U+30FC, U+FF0D, U+2015, U+002D, U+2212 | Trường âm và các loại gạch: validation tên, mã, so khớp |
| `〜` so với `～` | U+301C so với U+FF5E | Wave dash và fullwidth tilde: lỗi chuyển đổi Shift_JIS/CP932 |
| `①` `㈱` `ℓ` `㎜` | U+2460, U+3231, U+2113, U+339C | 機種依存文字: lỗi khi chuyển encoding, hiển thị |
| `髙` `﨑` | U+9AD9, U+FA11 | Kanji biến thể trong tên người: lưu, hiển thị, tìm kiếm |
| `𠮷野家` | U+20BB7 | Ký tự ngoài BMP (surrogate pair, 4 byte UTF-8): độ dài, lưu DB, cắt chuỗi |
| `😀` | U+1F600 | Emoji (4 byte UTF-8): DB không hỗ trợ utf8mb4, cắt chuỗi giữa ký tự |
| `👨‍👩‍👧` | U+1F468 U+200D U+1F469 U+200D U+1F467 | Chuỗi ZWJ: một ký tự nhìn thấy nhưng nhiều code point, đếm độ dài |
| `🇯🇵` | U+1F1EF U+1F1F5 | Cờ (cặp regional indicator) |
| ký tự ẩn | U+200B (ZWSP), U+FEFF (BOM), U+00A0 (NBSP) | Khoảng trắng vô hình: trùng lặp, validation, so khớp |
| `مرحبا abc` | chữ Ả Rập lẫn ASCII | Chữ viết phải sang trái: hiển thị, căn lề |
| `<b>x</b>`, `&amp;`, `'`, `"`, `\`, `%`, `_` | ASCII | Hiển thị và escape: HTML, tham số truy vấn, ký tự đại diện của LIKE (`%`, `_`) |

Dùng chuỗi vô hại để kiểm tra hiển thị và escape; không dùng payload khai thác.

### Độ dài theo ký tự, byte và đơn vị UTF-16

Giới hạn 255 có thể đếm theo ký tự, theo byte hoặc theo đơn vị UTF-16. Với mỗi trường có giới hạn, thử cùng độ dài bằng:

| Bộ chữ | Mỗi ký tự chiếm (UTF-8) | Phát hiện lỗi gì |
|---|---|---|
| ASCII `a` | 1 byte | Cơ sở so sánh |
| Hiragana/kanji `あ` | 3 byte | Giới hạn đếm theo byte |
| `𠮷`, emoji | 4 byte | Giới hạn theo byte, cột DB không đủ rộng, cắt giữa ký tự |
| Chuỗi ZWJ | nhiều code point | Đếm độ dài, cắt chuỗi |

Giới hạn đúng (ký tự hay byte) phải do spec nêu; chưa nêu thì ghi `Need confirmation`.

## 2. Số, điện thoại, địa chỉ, tên

| Giá trị | Mục đích |
|---|---|
| `０３－１２３４－５６７８`, `03-1234-5678`, `0312345678`, `+81-3-1234-5678` | Biến thể số điện thoại: 全角, có và không có gạch, mã quốc gia |
| `〒100-0001`, `1000001`, `１００-０００１` | Mã bưu điện: ký hiệu 〒, 全角, không gạch |
| `山田　太郎`, `山田 太郎`, `山田太郎` | Họ tên có khoảng trắng 全角, thường, không có |
| Tên kana dài, tên chỉ một phần | Giới hạn độ dài, trường furigana |
| Số `1,234.5`, `1.234,5`, `１２３４` | Dấu phân cách theo locale và số 全角 |

## 3. Thời gian và múi giờ

| Tình huống | Gợi ý dữ liệu |
|---|---|
| JST là UTC+9, không có giờ mùa hè | 0:00 JST là 15:00 UTC của ngày trước; 23:59:59 JST là 14:59:59 UTC cùng ngày. Thử bản ghi sát 0h |
| Cuối tháng | Ngày 28, 29, 30, 31; hôm sau là ngày 1 |
| Năm nhuận | Ngày 29/2 của năm nhuận (ví dụ 2028) và 29/2 của năm không nhuận (ngày không tồn tại) |
| Cuối và đầu năm | 31/12 sang 1/1; năm tài chính tháng 4 đến tháng 3 nếu hệ thống dùng |
| Niên hiệu | `令和8年` so với 2026; ngày sát thời điểm đổi niên hiệu nếu hệ thống hỗ trợ 和暦 |
| Ngày làm việc | Ngày nghỉ lễ Nhật, thứ Bảy, Chủ Nhật nếu logic dùng ngày làm việc |
| Tenant ngoài Nhật | Múi giờ có giờ mùa hè: thời điểm không tồn tại hoặc xảy ra hai lần khi chuyển giờ |
| Giờ máy chủ so với giờ người dùng | Người dùng múi giờ khác nhau xem cùng bản ghi |

## 4. File CSV và Excel

| Khía cạnh | Dữ liệu cần thử |
|---|---|
| Encoding | UTF-8, UTF-8 có BOM, Shift_JIS (CP932), UTF-16 |
| Dấu phân cách và trích dẫn | Dấu phẩy, tab; giá trị có dấu phẩy; ô có dấu nháy kép; ô có xuống dòng |
| Cấu trúc | Thiếu cột, thừa cột, đổi thứ tự cột, hàng tiêu đề trùng, dòng trống, dòng cuối không có xuống dòng |
| Kích thước | Tệp rỗng (0 byte), chỉ tiêu đề, một dòng, đúng và vượt giới hạn số dòng hoặc dung lượng |
| Xuống dòng | CRLF và LF |
| Tự chuyển kiểu khi mở bằng Excel | `0123` (mất số 0 đầu), `1-2` (thành ngày), `1E5` (thành số mũ), số dài hơn 15 chữ số |
| Ô bắt đầu bằng `=`, `+`, `-`, `@` | Ví dụ giá trị `=1+1` trong dữ liệu nhập; kiểm tra file xuất ra có được xử lý để không bị Excel hiểu là công thức (nếu spec yêu cầu) |
| Tên file | Tên tiếng Nhật, có khoảng trắng, rất dài, ký tự đặc biệt |

Tạo file mẫu bằng trình soạn thảo cho phép chọn encoding; xác nhận encoding thực tế của file (không đoán từ phần mở rộng).
