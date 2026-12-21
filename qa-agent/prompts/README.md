# Prompts

Thư mục này lưu Prompt tái sử dụng cho các hoạt động QA có ranh giới rõ ràng.
Prompt là hướng dẫn tạo nội dung, không thay thế quy trình Human Review.

## Prompt có sẵn

| Prompt | Sử dụng khi |
| --- | --- |
| [Test plan](test-plan.prompt.md) | Chuyển source thành scope, rủi ro và coverage |
| [Test case](test-case.prompt.md) | Tạo Test specification dễ đọc |
| [Defect report](defect.prompt.md) | Cấu trúc Defect có thể tái tạo |

## Cấu trúc Prompt

Mỗi Prompt nên có:

1. Vai trò hoặc mục tiêu.
2. Input bắt buộc.
3. Scope và exclusion.
4. Output format.
5. Quality check.
6. Safe-stop condition.

Giữ Prompt không phụ thuộc model trừ khi giới hạn công cụ thực sự ảnh hưởng.

## Kỷ luật input

Trước khi gửi source:

- Xóa password, token, personal data và private URL.
- Thay customer name và identifier bằng synthetic value.
- Gắn nhãn Fact, giả định và Unknown.
- Trích source reference cho từng requirement.
- Ghi rõ build và môi trường mục tiêu.

Nếu source thiếu hoặc mâu thuẫn, yêu cầu làm rõ thay vì tự invent hành vi.

## Mẫu Prompt

```text
Context:
  <requirements hoặc observed behavior>

Task:
  <QA deliverable cụ thể>

Constraints:
  <scope, security, format, exclusions>

Output:
  <structured result>

Validation:
  <quality checks trước khi hoàn tất>
```

## Human Review output

Xác minh mọi item do Agent tạo:

- Được hỗ trợ bởi source đã cung cấp.
- Có thể thực thi trong môi trường đã nêu.
- Precondition và cleanup đầy đủ.
- Expected result có thể quan sát.
- Test Data an toàn và được phép dùng.
- Thêm coverage thay vì trùng lặp.

Quy tắc Human Review, Evidence và Security nằm tại
[nền tảng Agentic QA](../docs/agentic-qa-foundations.md). Convention định dạng
Test Case nằm tại [conventions.md](../docs/conventions.md).
