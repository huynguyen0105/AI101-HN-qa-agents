# TC-INVOICE-014 - Ngăn trùng invoice submission

## Metadata

| Field | Giá trị |
| --- | --- |
| Source | INV-SUBMIT-003 |
| Risk | Critical |
| Status | Ready |
| Owner | QA |

## Preconditions

- Môi trường QA đang chạy build được kiểm thử.
- Accounting integration khả dụng hoặc chỉ dùng mock đã được phê duyệt.
- Có một synthetic account.
- Không có invoice nào dùng synthetic reference đã chọn.

## Test Data

Dùng `invoice_duplicate` trong
[test-data/invoice-submission.json](../test-data/invoice-submission.json).

Invoice reference phải duy nhất cho mỗi lần thực thi và không chứa customer
hoặc payment information thật.

## Steps

1. Mở invoice submission flow đã được phê duyệt.
2. Nhập Test account và invoice details.
3. Gửi invoice lần đầu.
4. Gửi lại cùng request trong vòng 30 giây.
5. Quan sát response và invoice state tạo ra.
6. Làm mới invoice list một lần.

## Expected result

- Lần gửi đầu tạo đúng một invoice.
- Lần gửi thứ hai bị từ chối là duplicate hoặc trả về invoice hiện có mà không
  tạo bản ghi thứ hai.
- Chỉ có đúng một invoice cho synthetic reference.
- Accounting integration nhận tối đa một settlement action.
- UI hiển thị rõ duplicate response.

## Cleanup

1. Xóa hoặc void synthetic invoice bằng Test workflow đã phê duyệt.
2. Xóa temporary integration record.
3. Ghi cleanup failure trong báo cáo.

## Evidence

Thu thập:

- Submission timestamp.
- Response identifier của lần đầu và lần duplicate.
- Kết quả invoice list chỉ có một record.
- Mock hoặc integration confirmation.

## Failure notes

Ghi status `Failed` nếu tạo hơn một invoice hoặc settlement action. Ghi cả hai
submission và invoice ID tạo ra. Không đưa authentication token hoặc customer
data vào Evidence.

## Boundary

Case này giả định duplicate window là 30 giây. Khi requirement thay đổi, cập nhật
source reference, fixture và expected result cùng lúc.

Không đánh giá implementation hợp lệ chỉ vì UI che thông báo duplicate trong khi
vẫn tạo invoice hoặc settlement action thứ hai.
