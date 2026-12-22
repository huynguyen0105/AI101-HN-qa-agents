# AI101-HN QA Agents

Dự án thực hành kiểm thử phần mềm với Playwright, TypeScript và Agentic QA.

Repository kết hợp tài liệu quy trình QA, prompt hỗ trợ tạo tài liệu kiểm thử và môi trường Playwright dùng để xây dựng automation test.

## Nội dung

| Thư mục | Mô tả |
|---|---|
| [qa-agent/](qa-agent/) | Tài liệu và mẫu tài nguyên cho Agentic QA |
| [qa-agent/docs/](qa-agent/docs/) | Nền tảng QA, quy trình và conventions |
| [qa-agent/prompts/](qa-agent/prompts/) | Prompt tạo test plan, test case và defect report |
| [qa-agent/test-cases/](qa-agent/test-cases/) | Mẫu và ví dụ test case |
| [qa-agent/test-data/](qa-agent/test-data/) | Dữ liệu kiểm thử dạng JSON và mẫu môi trường |
| [qa-agent/reports/](qa-agent/reports/) | Mẫu báo cáo kiểm thử |

## Yêu cầu

- Node.js 20 hoặc mới hơn
- npm
- Trình duyệt Chrome/Chromium

## Cài đặt

```bash
npm install
npx playwright install chromium
```

## Chạy Playwright

Sau khi tạo test trong thư mục `tests`, chạy toàn bộ test:

```bash
npx playwright test
```

Mở giao diện test tương tác:

```bash
npx playwright test --ui
```

Xem báo cáo test:

```bash
npx playwright show-report
```

## Lưu ý

- Không commit thư mục `node_modules/`.
- Duyệt qua [qa-agent/README.md](qa-agent/README.md) để bắt đầu với tài liệu Agentic QA.
- Mọi kết luận kiểm thử cần được người kiểm thử đánh giá trước khi sử dụng.
