# Test Cases

Thư mục này chứa Test specification dạng Markdown, có thể review mà không cần
proprietary tooling hoặc script sinh ra trước.

## Khi nào viết Test Case

Viết Test Case chi tiết khi flow:

- Có tác động phát hành đáng kể.
- Có nhiều bước phụ thuộc thứ tự.
- Cần Test Data hoặc cleanup có kiểm soát.
- Đã phát hiện Defect.
- Cần Traceability tới requirement.

Dùng checklist hoặc exploratory charter cho khu vực rủi ro thấp thay vì mở rộng
library không cần thiết.

## Ví dụ

- [Login case](example-login.md)
- [Invoice duplicate case](example-invoice-submission.md)

## Test Case lifecycle

```text
Draft -> Ready -> Passed
Draft -> Ready -> Failed
Draft -> Ready -> Blocked
Ready -> Deprecated
```

Evidence thực thi thuộc báo cáo chu kỳ hoặc Defect record. Danh mục Test Case
giữ expected result ổn định; không ghi evidence cuối cùng làm thay đổi nội dung
spec trừ khi quy trình yêu cầu lịch sử.

## Naming

Dùng ID ổn định và filename mô tả:

```text
TC-AUTH-001-valid-password.md
TC-INVOICE-014-duplicate-submission.md
```

Tên file và ID có thể chưa final ở trạng thái Draft nhưng phải ổn định trước khi
Human Review.

## Nội dung bắt buộc

Mỗi case có:

- ID và title.
- Requirement hoặc source reference.
- Precondition.
- Test Data reference.
- Numbered steps.
- Expected result.
- Cleanup.
- Status và owner.

Status và convention chung nằm tại [conventions.md](../docs/conventions.md).

## Viết expected result

Expected result nêu:

- UI hoặc API response có thể quan sát.
- State change liên quan.
- Side effect có hoặc không xảy ra.
- Điều kiện thành công hoặc thất bại.

Tránh cụm mơ hồ như "works correctly", "looks normal" hoặc "does not error" nếu
không đi kèm điều kiện đo được.

## Checklist review

- [ ] Source reference hợp lệ.
- [ ] Bước thực thi có thể tái tạo.
- [ ] Test Data an toàn và được xác định.
- [ ] Expected behavior có thể quan sát.
- [ ] Cleanup đầy đủ.
- [ ] Requirement và rủi ro rõ ràng.
- [ ] Không trùng coverage hiện có.
