# TC-AUTH-001 - Login bằng password hợp lệ

## Metadata

| Field | Giá trị |
| --- | --- |
| Source | AUTH-REQ-001 |
| Risk | High |
| Status | Ready |
| Owner | QA |

## Preconditions

- Môi trường QA đã sẵn sàng.
- Test account tồn tại và đang ở trạng thái enabled.
- Password được lấy qua cơ chế secret đã được phê duyệt.
- Account không bị lockout hoặc bắt buộc đổi password.

## Test Data

Dùng record `valid_user` trong
[test-data/users.json](../test-data/users.json).

Không nhập password trực tiếp vào Prompt hoặc báo cáo.

## Steps

1. Mở login page đã được phê duyệt.
2. Nhập username của Test account.
3. Nhập password của Test account.
4. Gửi login form.
5. Chờ điều hướng hoặc authenticated response.
6. Quan sát account identity và protected navigation.

## Expected result

- Credential được chấp nhận.
- Người dùng được xác thực trong Test session đã phê duyệt.
- Account identifier hiển thị là Test account.
- Protected page có thể truy cập.
- Password hoặc secret không xuất hiện trên page, URL hoặc báo cáo.

## Cleanup

1. Đăng xuất.
2. Kết thúc Test session.
3. Xác nhận không còn persistent state.

## Evidence

Thu thập:

- Build hoặc commit.
- Environment.
- Timestamp.
- Navigation thành công hoặc API response identifier.
- Không có sensitive header, URL hoặc body value.

## Failure notes

Ghi:

- HTTP status hoặc UI failure state.
- Account bị lock hoặc chưa xác minh.
- Trace hoặc log reference đã vệ sinh.
- Khả năng tái tạo sau hai lần thử.

## Boundary

Test Case này chỉ xác minh authentication thành công. Password policy,
lockout threshold và account recovery có requirement và case riêng.

Không lặp login đủ số lần để thay đổi trạng thái lockout khi chưa có
Authorization rõ ràng.
