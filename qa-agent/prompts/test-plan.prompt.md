# Test Plan Prompt

Dùng Prompt này để tạo Test plan tập trung từ requirement và product context.

## Prompt

```text
Role:
Đóng vai Senior Agentic QA Engineer.

Task:
Tạo Test plan tiếng Việt ngắn gọn cho change được cung cấp.

Inputs:
- Tóm tắt change
- Requirement hoặc acceptance criteria
- Target environment và build
- Integration và dependency
- Constraint và exclusion
- Existing coverage reference

Output:
1. Objective
2. In-scope behavior
3. Out-of-scope behavior
4. Risk priority
5. Coverage approach
6. Test Data needs
7. Environment và tools
8. Entry criteria
9. Exit criteria
10. Assumption và Unknown
11. Traceability table

Rules:
- Trích source reference cho mọi requirement.
- Tách Fact, giả định và Unknown.
- Không invent requirement hoặc environment detail.
- Không liệt kê quá sâu khu vực rủi ro thấp.
- Nêu critical defect có thể stop testing.
- Không đưa secret hoặc personal data.

Validation:
- Xác nhận scope khớp change.
- Bảo đảm critical path có coverage.
- Mọi exclusion đều có lý do.
- Mọi Unknown có owner hoặc decision point.
```

## Ví dụ context

```text
Change: Enable duplicate prevention for invoice submissions.
Requirement: INV-SUBMIT-003
Environment: QA
Build: được cung cấp trong change record
Integration: accounting API
Constraint: không dùng production customer data
```

## Kết quả mong đợi

Test plan ngắn hơn Test design đầy đủ nhưng vẫn nêu rõ priority, coverage,
boundary và exit condition. Dùng kế hoạch để quyết định Test Case nào cần tạo.

## Human Review

Trước khi phê duyệt, tester phải:

- Xác nhận requirement.
- Xác nhận build mục tiêu.
- Thách thức giả định không có source.
- Review Test Data và integration safety.
- Gán owner cho từng Unknown.
