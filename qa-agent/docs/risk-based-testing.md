# Risk-Based Testing

Risk-based testing điều phối nỗ lực kiểm thử đến khu vực dễ xảy ra hoặc có tác
động lớn. Cách tiếp cận này không đảm bảo coverage toàn diện.

## Yếu tố đánh giá rủi ro

| Yếu tố | Câu hỏi đánh giá |
| --- | --- |
| Impact | Hậu quả của failure là gì? |
| Likelihood | Chức năng có khả năng lỗi cao không? |
| Exposure | Bao nhiêu người dùng hoặc giao dịch bị ảnh hưởng? |
| Change | Phần thay đổi lớn đến mức nào? |
| Uncertainty | Requirement có rõ ràng và nhất quán không? |
| Detection | Người dùng phát hiện lỗi sớm hay muộn? |
| Recovery | Dễ rollback hoặc khắc phục không? |

## Priority

- **Critical:** tác động chặn, lan rộng hoặc có rủi ro an toàn.
- **High:** ảnh hưởng đáng kể người dùng hoặc flow thường xuyên sử dụng.
- **Medium:** tác động giới hạn hoặc mức uncertain vừa phải.
- **Low:** thay đổi cục bộ hoặc ảnh hưởng thẩm mỹ, dễ recovery.

Ưu tiên dựa trên cả Impact và Likelihood. Rủi ro hiếm nhưng nghiêm trọng có thể
cao hơn rủi ro phổ biến nhưng ít ảnh hưởng.

## Mức độ coverage

| Priority | Cách tiếp cận |
| --- | --- |
| Critical | Test trực tiếp, negative case, Evidence rõ ràng và Human Review |
| High | Happy path, negative path và integration boundary |
| Medium | Representative test và exploratory check tập trung |
| Low | Checklist, sampling hoặc observation sau phát hành |

Tăng độ sâu khi source không rõ hoặc có mâu thuẫn.

## Ví dụ

### Thanh toán hóa đơn

`Amount validation` là Critical vì sai số tiền có thể gây tổn thất tài chính.
Cần kiểm tra currency, precision, rounding, duplicate submission và partial
failure.

### Nickname người dùng

Nickname thường có Impact thấp đến trung bình. Chỉ dùng representative validation
trừ khi accessibility hoặc localization làm tăng rủi ro.

### Đặt lại mật khẩu

Reset token là Critical khi có nguy cơ chiếm tài khoản. Cần kiểm tra expiry,
reuse, one-time use, malformed input và account mismatch.

## Unknown risk

Unknown không được xem là rủi ro thấp. Ghi rõ người quyết định, hạn xử lý và
phần kiểm thử bảo thủ nếu có thể thực hiện an toàn.

## Stop condition

Dừng và escalate khi:

- Môi trường không còn biểu diễn build mục tiêu.
- Test Data trở thành dữ liệu thật.
- Không thu được Evidence bắt buộc.
- Finding làm thay đổi priority.
- Critical defect chặn phần còn lại.

## Báo cáo rủi ro

Báo cáo phải phân biệt:

- Verified risk.
- Assumed risk.
- Untested risk.
- Accepted residual risk.
- Rủi ro do giới hạn môi trường hoặc dữ liệu.
