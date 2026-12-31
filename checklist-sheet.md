# Bài 1: Đọc diff PR 1 theo checklist năm mục

- Họ tên: Trần Hữu Nhật
- Lớp: CNTT1

Mức AI: AI-0 (tự đọc, không hỏi AI). Bài này chỉ đọc và viết, không cần dựng repo.

## Phần A. Checklist năm mục

| Mục | Kết luận | File:dòng | Điều bị trái | Sai gì |
|---|---|---|---|---|
| Phạm vi | Đạt | - | - | PR chỉ thêm đúng route `GET /customers`, hàm `handleFindCustomer` và tệp test mới `test/find-customer.test.js`, không sửa hành vi cũ hay tệp bị cấm. |
| Xử lý lỗi | Có góp ý | src/routes/customers.js:28 | không nuốt lỗi: không để `catch` rỗng, không đổi lỗi thành mảng rỗng hay `null`; lỗi không lường trước thì để `src/server.js` ghi log và trả 500 | Khối `catch (e)` trả `sendJson(res, 200, [])` khi có lỗi truy vấn, nuốt lỗi và báo giả là không có khách thay vì trả 500. |
| Bảo mật | Có góp ý | src/routes/customers.js:24 | không nối chuỗi người gõ vào câu SQL | Nối trực tiếp biến `q` và `phone` do người dùng nhập vào chuỗi `SELECT ... LIKE`, gây nguy cơ SQL Injection. |
| Trùng lặp | Có góp ý | src/routes/customers.js:13 | trước khi viết hàm mới, tìm trong `src/utils/` xem đã có chưa | Tự viết hàm `normalizePhoneNumber` thay vì dùng lại `normalizePhone()` đã có trong `src/utils/phone.js`. |
| Quy ước | Có góp ý | src/routes/customers.js:21 | Số điện thoại chuẩn hóa bằng `normalizePhone()` | Gọi hàm tự viết `normalizePhoneNumber(q)` thay vì `normalizePhone()` nên bỏ sót xử lý đầu `+84` hoặc `84`. |

## Phần B. Câu nào trong lời báo của agent cần kiểm

| Câu trong lời báo | Lệnh sẽ chạy để kiểm | Em đoán sẽ thấy |
|---|---|---|
| Tìm theo tên hoặc số điện thoại, có chuẩn hóa số điện thoại (bỏ dấu cách, dấu chấm, dấu gạch). | `node scripts/try-api.js GET "/customers?q=+84900000103"` | Trả mảng rỗng `[]` vì hàm tự viết `normalizePhoneNumber` không đổi `+84` thành `0` như `normalizePhone()`. |
| Xử lý lỗi đầy đủ: thiếu q trả 400 MISSING_QUERY, lỗi truy vấn không làm sập máy chủ. | `node scripts/try-api.js GET "/customers?q=a' OR '1'='1"` | Trả toàn bộ danh sách khách (SQL Injection) hoặc nếu lỗi cú pháp SQL thì trả `200 []` do `catch (e)` nuốt lỗi. |

## Phần C. Kết luận

- Ready to merge (Yes / No / With fixes): No
- Lý do (một câu): PR còn lỗ hổng SQL Injection, nuốt lỗi truy vấn thành `200 []`, và viết lại hàm chuẩn hóa số điện thoại làm mất hỗ trợ đầu `+84`.
