# Prompt tạo Test Case

Dùng Prompt này để tạo một nhóm Test specification có kiểm soát.

## Prompt

```text
Role:
Đóng vai Senior QA Engineer đang review source material.

Task:
Tạo Test Case tiếng Việt cho requirement hoặc behavior được cung cấp.

Inputs:
- Source reference
- Acceptance criteria
- Risk level
- Target environment
- Test Data reference
- Existing Test Case ID

Output:
Với mỗi case, cung cấp:
- Stable ID
- Title
- Source reference
- Precondition
- Test Data
- Numbered steps
- Expected result
- Cleanup
- Status: Draft
- Duplicate hoặc overlap

Rules:
- Một case chỉ kiểm tra một observable outcome.
- Làm expected result xác định.
- Tái sử dụng Test Case khi behavior đã được cover.
- Chỉ thêm boundary và negative case khi rủi ro liên quan.
- Không đưa credential hoặc personal data thật.
- Gắn nhãn giả định rõ ràng.
- Dừng nếu source mơ hồ hoặc mâu thuẫn.

Validation:
- Mọi source statement phải có coverage hoặc được exclusion rõ ràng.
- Mỗi bước phải thực thi được.
- Cleanup phải khôi phục test state.
- Loại bỏ duplicate và case không thể kiểm thử.
- Trả final Unknown list.
```

## Ví dụ input

```text
Source: INV-SUBMIT-003
Behavior: Same invoice cannot be submitted twice within 30 seconds.
Risk: Critical
Environment: QA
Data: invoice reference INV-TST-1001
Existing coverage: TC-INVOICE-014
```

## Tiêu chí review

Một draft hợp lệ:

- Nêu chính xác behavior ngăn trùng lặp có thể quan sát.
- Dùng thời gian theo cách được kiểm soát hoặc ghi rõ.
- Có setup và cleanup có thể lặp lại.
- Không ngụ ý rằng thao tác database là hợp lệ.
- Map tới source reference.

Nếu trùng coverage có nghĩa, cập nhật Test Case hiện có thay vì tạo mới. Chỉ tạo
Test Case mới khi Risk hoặc state thực sự khác biệt.
