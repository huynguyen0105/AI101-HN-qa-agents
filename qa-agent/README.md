# qa-agent

`qa-agent` là Repository nền tảng cho công việc QA có hỗ trợ Agent. Repository
giúp lập kế hoạch, tạo Prompt, quản lý Test Case và Test Data, thực thi kiểm
thử có kiểm soát, lưu Evidence và báo cáo kết quả.

## Mục đích và phạm vi

Repository tập trung vào nền tảng Agentic QA: trách nhiệm của con người,
Workflow có kiểm soát, đánh giá rủi ro, Traceability và xử lý Evidence. Nội dung
áp dụng cho ứng dụng web, API, mobile hoặc dịch vụ.

Agent có thể hỗ trợ phân tích và tạo tài liệu, nhưng người kiểm thử chịu trách
nhiệm phê duyệt phạm vi, dữ liệu, cách thực thi và kết luận phát hành.

## Thiết lập cơ bản

Repository không yêu cầu Framework hoặc dependency. Có thể bắt đầu bằng:

1. Đọc [nền tảng Agentic QA](docs/agentic-qa-foundations.md).
2. Chọn Prompt phù hợp trong [prompts/](prompts/README.md).
3. Viết hoặc xem Test Case trong [test-cases/](test-cases/README.md).
4. Sử dụng dữ liệu đã vệ sinh trong [test-data/](test-data/README.md).
5. Xem mẫu báo cáo trong [reports/](reports/README.md).

## Cấu trúc Repository

| Thư mục | Nội dung |
| --- | --- |
| [docs/](docs/README.md) | Nguyên tắc, Workflow, convention và đánh giá rủi ro |
| [prompts/](prompts/README.md) | Prompt tái sử dụng cho các hoạt động QA |
| [test-cases/](test-cases/README.md) | Test Case có thể review và truy xuất |
| [test-data/](test-data/README.md) | Test Data đã vệ sinh và fixture mẫu |
| [reports/](reports/README.md) | Mẫu và báo cáo kiểm thử |

## Điều hướng

Bắt đầu từ [tài liệu chi tiết](docs/README.md) để xem trình tự đọc và quy tắc
điều phối. Các quy tắc chung được duy trì tại các tài liệu tham chiếu thay vì
lặp lại trong README này.
