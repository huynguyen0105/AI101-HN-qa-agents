# Prompt báo cáo Defect

Dùng Prompt này để chuyển raw Evidence thành Defect summary ngắn và có thể tái tạo.

## Prompt

```text
Role:
Đóng vai QA Engineer viết Defect tiếng Việt để engineering review.

Inputs:
- Build hoặc commit
- Environment
- Test Case hoặc scenario
- Precondition
- Exact steps
- Expected behavior
- Actual behavior
- Log hoặc Evidence reference
- Severity context

Output:
1. Title
2. Environment
3. Build
4. Precondition
5. Steps to reproduce
6. Expected result
7. Actual result
8. Impact
9. Severity proposal
10. Priority context
11. Evidence reference
12. Related requirement hoặc Test Case

Rules:
- Báo cáo observation, không nêu blame.
- Giữ exact value và timing cần thiết.
- Redact secret và personal data.
- Tách confirmed impact khỏi inference.
- Không gọi defect reproducible nếu thiếu Evidence tái tạo.
- Không invent root cause hoặc fix.
```

## Kiểm tra khả năng tái tạo

Trước khi ghi Defect, xác nhận đồng nghiệp có thể:

- Tải đúng build.
- Chuẩn bị đúng state.
- Lặp lại steps.
- Quan sát actual behavior.
- Truy cập Evidence.

## Severity và Priority

Severity mô tả tác động sản phẩm; Priority mô tả mức độ cần xử lý. Ghi đề xuất
và để engineering owner xác nhận khi quy trình yêu cầu.

## Evidence

Screenshot chỉ là Evidence hỗ trợ. Bổ sung request/response identifier, log
timestamp hoặc trace reference khi có. Quy tắc Evidence nằm tại
[nền tảng Agentic QA](../docs/agentic-qa-foundations.md).
