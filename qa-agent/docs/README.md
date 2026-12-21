# Tài liệu

Thư mục này chứa hướng dẫn chi tiết hỗ trợ root README ngắn gọn. Đọc theo thứ
tự bên dưới, sau đó dùng từng tài liệu làm tài liệu tham chiếu trong công việc.

## Trình tự đọc

1. [Nền tảng Agentic QA](agentic-qa-foundations.md): trách nhiệm, ranh giới,
   quy tắc Security và Human Review.
2. [Workflow](workflow.md): quy trình từ tiếp nhận đến báo cáo.
3. [Conventions](conventions.md): tên file, ID, Evidence, trạng thái và Markdown.
4. [Risk-based testing](risk-based-testing.md): ưu tiên kiểm thử theo rủi ro.

## Quy tắc tài liệu

- Giữ văn bản ngắn, trực tiếp và tự nhiên.
- Liên kết sang tài liệu nguồn thay vì lặp lại quy tắc.
- Nêu rõ giả định và phần chưa xác định.
- Cập nhật tài liệu liên quan khi Workflow hoặc convention thay đổi.
- Dùng Human Review làm cổng phê duyệt cho nội dung do Agent tạo ra.

## Phân biệt trách nhiệm

Agent có thể phân tích, đề xuất phạm vi, tạo Test Case và tóm tắt Evidence.
Human tester phê duyệt phạm vi, dữ liệu, cách thực thi và kết luận phát hành.

Giá trị `Passed` chỉ được ghi sau khi Evidence đã được review. Automation chỉ
giúp thực hiện kiểm tra nhanh và lặp lại; con người vẫn phán đoán thay đổi
phức tạp, tác động và phần Automation không thể chứng minh.

## Khi thiếu thông tin

Tạo một mục **Unknown** thay vì tự suy ra acceptance criteria, credential,
production data hoặc hành vi môi trường. Ghi rõ người quyết định, hạn xử lý và
cách tiếp tục các phần kiểm thử an toàn.

## Thư mục liên quan

- [Prompt tái sử dụng](../prompts/README.md)
- [Test specification](../test-cases/README.md)
- [Test Data đã vệ sinh](../test-data/README.md)
- [Báo cáo kiểm thử](../reports/README.md)
