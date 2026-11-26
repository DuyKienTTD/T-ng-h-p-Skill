# QD-001 — Phân công & quy trình

Liên quan: [IDX-000](../README.md) · [QD-002](QD-002-quy-tac-tai-lieu.md) · [CV-001](CV-001-agents.md) · [KH-002](../01-ke-hoach/KH-002-ma-tran-task.md)

## 1. Phân vai

| Agent | Kết nối Git | Giao loại việc |
|---|---|---|
| **Claude** (Điều phối chính) | Có | Quyết định quan trọng, chọn tiêu chí, duyệt/loại skill, ghi danh mục chính thức DM-xxx, kiểm tra cuối |
| **ChatGPT** | Có | Việc phức tạp cần lưu trữ: nghiên cứu sâu một nguồn skill, viết phiếu SK-xxx, so sánh, thử nghiệm, commit kết quả |
| **Gemini** | Không | Việc đơn giản không cần lưu: tìm nhanh, liệt kê, dịch, tóm tắt, kiểm tra chéo một thông tin. Kết quả trả bằng văn bản, ChatGPT hoặc Claude chép vào Git |

Nguyên tắc: không agent nào tự đưa skill vào danh mục chính thức — chỉ Claude duyệt.

## 2. Luồng một task

1. Claude tạo task trong [KH-002](../01-ke-hoach/KH-002-ma-tran-task.md) + file spec ngắn trong `02-tasks/`.
2. Agent được giao đọc spec (và chỉ các file spec liên kết tới), làm việc.
3. ChatGPT: commit kết quả vào `03-danh-muc/cho-duyet/`, cập nhật spec, báo cáo theo [MAU-002](../05-mau/MAU-002-bao-cao.md).
   Gemini: trả kết quả dạng văn bản cho chủ dự án dán lại cho Claude/ChatGPT.
4. Claude đánh giá theo [TC-001](../04-tieu-chi/TC-001-tieu-chi.md) → chuyển vào `03-danh-muc/` (duyệt) hoặc ghi lý do loại.
5. Cập nhật trạng thái trong KH-002.

## 3. Quy tắc làm việc

- Làm hết việc trong spec rồi mới dừng; nếu bị chặn, ghi rõ chặn ở đâu.
- Mọi thông tin về skill phải có link nguồn kiểm chứng được. Không bịa số sao, số skill.
- Không cài, chạy script lạ từ repo skill khi chưa được Claude duyệt.
- Commit message: `[T-xxx] mô tả ngắn`.
