# QA Workflow

Workflow này mô tả vòng đời có hỗ trợ Agent, từ tiếp nhận đến báo cáo. Quy trình
giữ đủ Evidence và Human Review mà không phụ thuộc Framework cụ thể.

## 1. Understand

Ghi nhận:

- Mục tiêu và người dùng hoặc hệ thống chịu tác động.
- Requirement, design, API contract hoặc change description.
- Build hoặc commit được kiểm thử.
- Môi trường và ranh giới dữ liệu.
- Thời gian, exclusion và người phê duyệt.

Tạo kế hoạch ngắn trước khi tạo Test Case chi tiết.

## 2. Plan

Xác định:

- Failure mode và tác động dự kiến.
- Độ likely, khả năng phát hiện và coverage hiện có.
- Priority theo [risk-based-testing.md](risk-based-testing.md).
- Entry criteria, exit criteria và stop condition.

Phân loại hành vi thành happy path, alternate path, boundary, negative case,
permission, integration và state transition khi phù hợp.

## 3. Generate

Dùng Prompt trong [../prompts/README.md](../prompts/README.md). Cung cấp nguồn
đã vệ sinh và yêu cầu Agent nêu Fact, giả định và Unknown. Không chấp nhận
acceptance criteria do Agent tự tạo.

## 4. Verify

Thực hiện Human Review theo
[nền tảng Agentic QA](agentic-qa-foundations.md). Kiểm tra source reference,
expected result, Test Data, cleanup, rủi ro và duplicate.

Chỉ đổi trạng thái Test Case sang `Ready` sau Human Review. Trạng thái có thể
dùng: `Draft`, `Ready`, `Blocked`, `Passed`, `Failed`, `Deprecated`.

## 5. Execute

Trước khi chạy, xác nhận build, cấu hình, identity, Test Data và khả năng thu
Evidence. Thực thi đúng bước và ghi kết quả quan sát, không chỉnh expected
result để che defect.

- Khớp expected result và Evidence đã review: `Passed`.
- Khác expected result: `Failed`.
- Không thể tiếp tục vì dependency: `Blocked`.

## 6. Report

Tổng hợp:

- Phạm vi, môi trường và build.
- Số lượng `Passed`, `Failed`, `Blocked`.
- Finding tác động cao.
- Residual risk và khu vực chưa kiểm thử.
- Evidence location và reviewer.

Dùng [mẫu báo cáo](../reports/report-template.md). Ghi defect theo convention
chung trong [conventions.md](conventions.md).

## Stop condition

Dừng và escalate khi:

- Môi trường không còn đúng build.
- Test Data trở nên nhạy cảm hoặc không còn an toàn.
- Không thu được Evidence cần thiết.
- Finding làm thay đổi mô hình rủi ro.
- Defect nghiêm trọng chặn phần còn lại.
