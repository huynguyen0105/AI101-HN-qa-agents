# Nền tảng Agentic QA

Agentic QA dùng AI Agent hỗ trợ công việc QA trong phạm vi rõ ràng. Nó không thay
thế phán đoán chuyên môn của tester hoặc trách nhiệm của người phê duyệt phát hành.

## Nguyên tắc chung

1. **Dựa trên nguồn:** mỗi kế hoạch hoặc Test Case phải truy xuất requirement,
   design, API contract, code hoặc hành vi quan sát được.
2. **Đặt ranh giới:** xác định phạm vi, công cụ, môi trường, hành động cấm và
   output mong đợi cho Agent.
3. **Tách tạo và kiểm tra:** Agent tạo nội dung không được tự phê duyệt Evidence
   hoặc kết luận phát hành.
4. **Duy trì Evidence:** ghi build, commit, môi trường, bước thực thi, kết quả,
   timestamp và trace hoặc log identifier.
5. **Áp dụng least privilege:** dùng test identity tối thiểu quyền và không đưa
   secret hoặc personal data vào Prompt.
6. **Ưu tiên rủi ro:** tập trung Evidence vào khu vực tác động cao, dễ thay đổi
   hoặc chưa hiểu rõ.

## Quy tắc Human Review

Human Review bắt buộc tại các cổng sau:

| Cổng | Nội dung review |
| --- | --- |
| Scope | Mục tiêu, exclusion và acceptance criteria |
| Test Data | Safety, giá trị duy nhất và cleanup |
| Test Case | Requirement mapping và expected result |
| Execution | Authorization, môi trường và hành động |
| Finding | Severity, reproducibility và tác động |
| Release | Residual risk và ngoại lệ được chấp nhận |

Human Review là nguồn duy nhất xác nhận Test Case `Ready`, kết quả `Passed` và
trách nhiệm release. Các tài liệu khác chỉ tham chiếu quy tắc này.

## Quy tắc Evidence

Một Evidence hợp lệ cho phép người khác tái tạo kết quả. Evidence phải có:

- Build hoặc commit chính xác.
- Tên môi trường và cấu hình liên quan.
- Input, bước thực thi và kết quả quan sát.
- Timestamp hoặc trace identifier.
- Liên kết đến Test Case hoặc requirement.
- Nội dung đã xóa secret và personal data.

Screenshot là Evidence hỗ trợ, không thay thế trạng thái, response hoặc trace.
Không ghi `Passed` khi Evidence chưa được review.

## Quy tắc Security

- Dùng secret manager hoặc reference thay cho secret thật trong repository.
- Không commit credential, API key, token hoặc private key.
- Không dùng production data cho Test Data.
- Vệ sinh request, response, log và báo cáo trước khi chia sẻ.
- Dừng và báo cáo khi Agent yêu cầu hành động destructive hoặc ngoài phạm vi.

## Quy tắc Workflow

Vòng lặp chuẩn: `Understand -> Plan -> Generate -> Verify -> Execute -> Report`.
Chi tiết từng bước nằm trong [workflow.md](workflow.md). Test Case và báo cáo
không được vượt qua Human Review hoặc thiếu Evidence.

## Xử lý khi Agent sai

Dừng và escalate khi Agent:

- Tự tạo requirement hoặc hành vi sản phẩm.
- Tiết lộ secret hoặc personal data.
- Thực hiện hành động destructive chưa được phê duyệt.
- Trộn Fact với giả định.
- Gợi ý kiểm thử production mà không có Authorization.

## Chỉ báo chất lượng

Thiết lập mature có:

- Source reference ổn định.
- Expected result rõ ràng.
- Coverage không trùng lặp.
- Untested area được công khai.
- Defect có thể tái tạo.
- False positive và false negative được ghi nhận.
- Quyết định rủi ro có người chịu trách nhiệm.

## Tài liệu liên quan

- Quy trình chi tiết: [workflow.md](workflow.md).
- Convention chung: [conventions.md](conventions.md).
- Ưu tiên rủi ro: [risk-based-testing.md](risk-based-testing.md).
