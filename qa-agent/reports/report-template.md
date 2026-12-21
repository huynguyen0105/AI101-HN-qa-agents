# Báo cáo chu kỳ QA

## Thông tin báo cáo

| Field | Giá trị |
| --- | --- |
| Objective | <mục tiêu kiểm thử một câu> |
| Environment | <QA, staging hoặc test environment> |
| Build hoặc commit | <build identifier chính xác> |
| Execution period | <bắt đầu - kết thúc> |
| Test owner | <tên hoặc team> |
| Reviewer | <tên hoặc team> |
| Status | Draft / Reviewed / Shared |

## Scope

### In scope

- <behavior hoặc requirement>
- <integration hoặc boundary>

### Out of scope

- <excluded behavior và lý do>
- <excluded environment và lý do>

## Source of truth

- <requirement hoặc design reference>
- [Test plan](../docs/workflow.md)
- [Test Case](../test-cases/README.md)

## Tóm tắt thực thi

| Status | Số lượng |
| --- | ---: |
| Passed | 0 |
| Failed | 0 |
| Blocked | 0 |

## Finding chính

### [Finding ID hoặc title]

- **Impact:** <confirmed impact>
- **Severity:** <đề xuất hoặc severity đã duyệt>
- **Reproducibility:** <confirmed, intermittent hoặc unconfirmed>
- **Build:** <exact build>
- **Evidence:** <sanitized reference>
- **Related case:** <Test Case ID>

Lặp lại phần này cho từng finding quan trọng.

## Rủi ro và giới hạn

- <verified risk>
- <assumed risk>
- <untested behavior và lý do>
- <environment hoặc data limitation>
- <evidence access limitation>

Không biến giới hạn thành `Passed` không có bằng chứng.

## Residual risk

Nêu failure hoặc khu vực còn rủi ro sau coverage đã thực thi. Chỉ định business
owner hoặc engineering decision maker cho rủi ro được chấp nhận.

## Exit decision

Chọn một:

- **Ready:** Critical coverage đã Passed và residual risk được chấp nhận.
- **Not ready:** Critical defect hoặc blocker vẫn còn.
- **Needs decision:** Chưa đủ thông tin hoặc Evidence.

Ghi lý do, approver và ngày quyết định.

## Evidence index

| Evidence | Location | Nội dung |
| --- | --- | --- |
| Execution summary | <approved location> | Count và run identifier |
| Failure evidence | <approved location> | Sanitized reproduction artifact |
| Trace hoặc log | <approved location> | Timestamp và trace ID |
