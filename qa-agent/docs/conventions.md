# QA Conventions

Convention này là source of truth cho tên file, ID, Markdown, status và báo cáo.
Quy tắc Human Review, Evidence và Security được duy trì trong
[nền tảng Agentic QA](agentic-qa-foundations.md).

## Tên file và ID

Tên file dùng lowercase, English và hyphen-separated:

```text
login-with-valid-password.md
invoice-total-calculation.md
api-customer-search.md
```

ID Test Case phải ổn định:

```text
TC-AUTH-001
TC-INVOICE-014
TC-API-003
```

Không tái sử dụng ID đã xóa hoặc đã Deprecated. Cập nhật title và nội dung thay
vì thay đổi ý nghĩa của ID cũ.

## Cấu trúc Test Case

Mỗi Test Case chi tiết cần:

- ID và title.
- Source hoặc requirement reference.
- Precondition.
- Test Data reference.
- Bước thực thi có thứ tự.
- Expected result.
- Cleanup.
- Status và owner.

Xem ví dụ [login](../test-cases/example-login.md).

## Execution status

Chỉ dùng các status sau khi mô tả trạng thái Test Case hoặc kết quả thực thi:

| Status | Ý nghĩa |
| --- | --- |
| Draft | Chưa được Human Review |
| Ready | Đã được phê duyệt để thực thi |
| Blocked | Không thể thực thi vì dependency |
| Passed | Expected result khớp và Evidence đã review |
| Failed | Kết quả quan sát khác expected result |
| Deprecated | Không còn áp dụng, chỉ giữ cho lịch sử |

Không dùng tên status ngoài danh sách trên hoặc alias không được quy định.

## Defect reference

Defect tool là system of record. Khi báo cáo liên kết Defect, ghi:

- Defect ID hoặc URL.
- Tóm tắt.
- Severity và priority.
- Build và môi trường.
- Bước tái tạo.
- Expected và actual behavior.

Không chép secret hoặc personal data vào Defect.

## Markdown và source reference

- Mỗi tài liệu chỉ có một H1.
- Dùng heading sentence case.
- Dùng bảng cho dữ liệu cấu trúc.
- Ghi rõ ngôn ngữ code fence khi có thể.
- Dùng relative link trong Repository.
- Không dùng timestamp động hoặc screenshot duy nhất làm Evidence.

Source reference nên ổn định và có scope rõ ràng:

```text
REQ-AUTH-001
API:/orders/{id} - GET
Contract: customer-response.json
Design: password-reset-v2
```

Khi source thay đổi, tìm reference liên quan và review Test Case bị ảnh hưởng.
