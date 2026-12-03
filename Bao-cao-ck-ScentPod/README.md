# 📂 Thư Mục Báo Cáo Cuối Kỳ & Nộp Bài — Dự Án ScentPod

Thư mục này tổng hợp gọn gàng toàn bộ tài liệu báo cáo học thuật, dashboard dữ liệu thực tế và mã nguồn đóng gói của dự án **ScentPod** để Giảng viên dễ dàng tìm kiếm, xem trực tiếp trên GitHub hoặc tải về chạy thử.

---

## 📋 Danh Mục Tệp Trong Thư Mục Nộp Bài

| Tên Tệp | Định Dạng | Nội Dung Chính | Mục Đích Sử Dụng |
| :--- | :---: | :--- | :--- |
| [`Dashboard_ScentPod_Facebook_Threads_va_AI.pdf`](./Dashboard_ScentPod_Facebook_Threads_va_AI.pdf) | **PDF** | Dashboard trực quan số liệu Facebook Insights (Tháng 10 & 01–23/11/2026), Threads Insights `@scentpodok` (Tháng 10 & 90 ngày), kết quả 25/25 tests và benchmark 150 mẫu đo. | Xem nhanh bức tranh số liệu thực tế & đối chiếu KPI |
| [`Bao_cao_AI_Prompt_Engineering_va_AI_Skills_ScentPod.pdf`](./Bao_cao_AI_Prompt_Engineering_va_AI_Skills_ScentPod.pdf) | **PDF** | Báo cáo chuyên đề chính thức về **AI Prompt Engineering** (xây website & AI Agents) và **Bộ AI Skills ứng dụng trong BTL** (14 kỹ năng website + 4 kỹ năng Antigravity + đối chiếu số liệu Facebook/Threads). | Tài liệu đọc & chấm điểm chính của BTL |
| [`Bao_cao_Hoc_Thuat_Toan_Dien_v3.0_ScentPod.pdf`](./Bao_cao_Hoc_Thuat_Toan_Dien_v3.0_ScentPod.pdf) | **PDF** | Báo cáo học thuật chuyên sâu phiên bản 3.0 (11 phần, bảng đính chính thuật ngữ, trích xuất prompt gốc từ Transcript, phân cấp Unit/Integration/E2E tests, kịch bản bảo vệ 5–7 phút). | Phụ lục kỹ thuật chuyên sâu & bảo vệ đồ án |
| [`Du_lieu_Truyen_thong_Facebook_Threads_ScentPod.json`](./Du_lieu_Truyen_thong_Facebook_Threads_ScentPod.json) | **JSON** | Bộ dữ liệu số liệu sạch trích xuất từ Meta Business Suite và Threads Insights (`data/social_insights.json`). | Dữ liệu thô chuẩn hóa phục vụ kiểm tra chéo |
| [`Danh_muc_San_pham_ScentPod_SSOT.json`](./Danh_muc_San_pham_ScentPod_SSOT.json) | **JSON** | Dữ liệu danh mục 4 SKU nến thơm 50g đồng giá 85.000đ (`data/catalog.json` — Single Source of Truth chống ảo giác). | Đối chiếu ground truth sản phẩm & giá bán |
| [`skill-ai-shopping-assistant.zip`](./skill-ai-shopping-assistant.zip) | **ZIP** | Đóng gói mã nguồn AI Shopping Assistant, 14 AI Skills tích hợp trên website (`ai_shopping_assistant.js`, `api/chat.js`, `js/ai-chat.js`, `js/cart.js`, `email_service.js`, `server.js`, `trac-nghiem.html`) kèm `SKILL_MANIFEST.md`. | Tải nhanh toàn bộ mã nguồn AI & Skills của website |
| [`skill-prompt-engineering-va-qa.zip`](./skill-prompt-engineering-va-qa.zip) | **ZIP** | Đóng gói báo cáo Markdown, bộ kiểm thử tự động (`test_ai_shopping_assistant.js`, `test_purchase_request.js`, `test_webhook.js`), log kiểm thử, dữ liệu benchmark 150 mẫu và ảnh chụp giao diện thực tế. | Tải nhanh bộ bằng chứng Prompt & QA Automation |

---

## ⚡ Hướng Dẫn Giảng Viên Chạy Thử Nhanh (30 Giây)

Dự án chạy **Zero-config** hoàn toàn trên máy (không cần API key bên thứ ba):

```bash
git clone https://github.com/nghthdat/ScentPod.git
cd ScentPod
npm install
npm test     # Chạy tự động 25/25 ca kiểm thử (17 AI Agent + 8 Purchase Request)
npm start    # Khởi chạy website tại http://localhost:3100
```

> **Ghi chú:** Bản gốc định dạng Markdown (`.md`) và Word (`.docx`) vẫn được lưu đầy đủ tại thư mục gốc và `docs/ai-report/` để phục vụ chỉnh sửa khi cần.

