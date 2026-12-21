# Báo cáo

Thư mục này lưu báo cáo tóm tắt và Report template đã được phê duyệt. Chỉ lưu
output đã vệ sinh và có thể review.

## Template có sẵn

- [Report template](report-template.md)

## Report lifecycle

```text
Draft -> Reviewed -> Shared -> Archived
```

Mỗi báo cáo có owner và Evidence link. Không xuất bản chỉ vì Automation đều
trả kết quả xanh.

## Nội dung bắt buộc

- Objective và in-scope behavior.
- Build hoặc commit và environment.
- Thời gian thực thi.
- Tổng số `Passed`, `Failed`, `Blocked`.
- Finding tác động cao.
- Residual và Untested risk.
- Evidence reference.
- Reviewer và approval status.

## Nội dung cần loại bỏ

- Password, token hoặc private key.
- Raw personal data.
- Internal URL cần giới hạn truy cập.
- Kết luận không có Evidence.
- Screenshot duy nhất không có context.

## Naming

Dùng tên ổn định và mô tả:

```text
2026-12-21-invoice-release-qa.md
2026-12-authentication-sprint-summary.md
```

Giữ report identifier hoặc date trong tài liệu ngay cả khi filename cũng có date.

## Evidence

Báo cáo có thể liên kết Evidence trong hệ thống được phê duyệt. Link phải truy
cập được cho reviewer và còn hợp lệ trong retention period.

Nếu Evidence không thể chia sẻ:

- Ghi rõ giới hạn.
- Lưu tại vị trí restricted được phê duyệt.
- Chỉ tóm tắt finding đã vệ sinh.

Quy tắc Evidence và Human Review nằm tại
[nền tảng Agentic QA](../docs/agentic-qa-foundations.md).

## Số lượng status

- `Passed`: Expected result khớp và Evidence đã review.
- `Failed`: Kết quả quan sát khác Expected result.
- `Blocked`: Không thể thực thi vì dependency đã biết.
- Không cộng Test Case chưa chạy vào `Passed`.
