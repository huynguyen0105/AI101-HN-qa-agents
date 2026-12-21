# Test Data

Thư mục này chứa dữ liệu mẫu đã vệ sinh và fixture xác định cho Test Case và
Prompt. Test Data phải an toàn cho môi trường mục tiêu và đúng chính sách dữ liệu.

## Dữ liệu có sẵn

| File | Mục đích |
| --- | --- |
| [users.json](users.json) | Synthetic account identity và nhãn không bí mật |
| [invoice-submission.json](invoice-submission.json) | Fixture cho invoice submission |
| [.env.example](.env.example) | Tên biến cấu hình Test |

## Quy tắc dữ liệu

- Không commit credential, API key, private certificate hoặc session cookie.
- Không sao chép customer identifier hoặc personal information thật.
- Dùng reserved domain và synthetic name.
- Ghi rõ giá trị dành cho từng môi trường.
- Định nghĩa reset và cleanup.
- Dùng reference duy nhất để lần thực thi không ảnh hưởng nhau.

## Tham chiếu từ Test Case

Liên kết tới fixture ổn định thay vì lặp lại giá trị:

```text
Test Data: users.json -> valid_user
Test Data: invoice-submission.json -> invoice_duplicate
```

## Environment value

Chỉ copy `.env.example` thành `.env` trong môi trường local. `.env` đã được Git
ignore. Lưu secret thật trong approved secret manager và ghi reference thay vì giá trị.

Ví dụ tên biến:

```text
QA_BASE_URL
QA_API_TOKEN
QA_TEST_ACCOUNT
```

## Data lifecycle

Với mỗi fixture, ghi rõ:

- Owner.
- Thời hạn hợp lệ.
- Permission bắt buộc.
- Reset method.
- Cleanup method.
- Isolation boundary.

## Shared state

Ưu tiên record độc lập và ID duy nhất. Nếu fixture dùng chung:

- Dùng lock hoặc cơ chế booking.
- Tránh mutation song song.
- Reset sau thực thi.
- Ghi Test run sở hữu fixture.

## Bảo vệ báo cáo

Trước khi xuất Evidence, xóa:

- Authorization và refresh token.
- Email address và phone number.
- Internal hostname bị hạn chế.
- Số thẻ, tài khoản ngân hàng hoặc identity đầy đủ.
- Request body chưa vệ sinh.
