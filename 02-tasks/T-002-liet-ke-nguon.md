# T-002 — Liệt kê ứng viên nguồn skill

Liên quan: [KH-002](../01-ke-hoach/KH-002-ma-tran-task.md) · [T-005](T-005-phieu-ung-vien.md) · [TC-001](../04-tieu-chi/TC-001-tieu-chi.md)

- Giao: Gemini (#1) · ChatGPT (#2)
- Việc: tìm 15–25 nguồn skill/plugin cho AI agent đang hoạt động (cập nhật trong 6 tháng gần đây): kho GitHub dạng SKILL.md, marketplace plugin Claude, bộ skill cho Codex/ChatGPT, Gems Gemini đáng chú ý.
- Ưu tiên chủ đề: marketing & bán hàng, chăm sóc khách hàng/chatbot, quản lý dự án, tài liệu văn phòng (Word/Excel/PDF/slide), lập trình & vận hành server/hosting, thiết kế.
- Mỗi dòng: Tên · Link · Nền tảng chạy được (Claude / ChatGPT / Codex / Gemini / khác) · Số skill (nếu có) · Giấy phép · Cập nhật gần nhất · 1 câu mô tả · 1 ví dụ ứng dụng thực tế.
- Không bịa: thông tin nào không thấy trên trang nguồn thì ghi "không rõ".
- Đầu ra: bảng văn bản, chủ dự án dán cho Claude. Không cần lưu Git.
- Xong khi: có ≥15 dòng đủ link.

## Kết quả (26/11/2026)
- Gemini trả 20 nguồn (lần thứ 3 mới trả lời; 2 lần đầu từ chối ở chế độ "Trợ giúp hàng ngày", trả lời được ở chế độ "Tự động").
- Claude kiểm chứng bằng cách clone từng repo: cả 20 tồn tại; số SKILL.md và giấy phép dưới đây là số Claude đếm được, không phải số Gemini báo.

| # | Repo | Nền tảng (theo Gemini) | SKILL.md đếm được | Giấy phép (file gốc) | Commit gần nhất | Quyết định |
|---|---|---|---|---|---|---|
| 1 | anthropics/skills | Claude | 20 | không có file gốc (ghi theo từng skill) | 2026-11-16 | Đã có T-003 |
| 2 | obra/superpowers | Claude Code, Codex, Gemini CLI, Cursor | 15 | MIT | 2026-11-03 | Viết phiếu |
| 3 | vercel-labs/agent-skills | Claude Code, Codex, Gemini CLI | 9 | không có file gốc | 2026-11-20 | Viết phiếu (gộp với #4) |
| 4 | vercel-labs/skills | công cụ `npx skills`, 75+ agent | 5 | MIT | 2026-11-17 | Gộp với #3 |
| 5 | google/skills | Gemini / Google Cloud | 226 | Apache-2.0 | 2026-11-25 | Viết phiếu |
| 6 | googleworkspace/cli | Agent hỗ trợ SKILL.md, Google Workspace | 95 | Apache-2.0 | 2026-11-24 | Viết phiếu |
| 7 | VoltAgent/awesome-agent-skills | danh sách link | 0 | MIT | 2026-11-15 | Nguồn tìm kiếm, không viết phiếu |
| 8 | sickn33/agentic-awesome-skills | nhiều agent | 10.040 | MIT | 2026-11-24 | Không cài cả kho: gom hàng loạt, chưa kiểm duyệt; chỉ dùng tra cứu |
| 9 | LeoYeAI/agent-master-skills | nhiều agent | 3.451 | MIT | 2026-11-22 | Như #8 |
| 10 | heilcheng/awesome-agent-skills | danh sách link | 0 | MIT | 2026-11-24 | Nguồn tìm kiếm |
| 11 | appssemble/awesome-skill-md | danh sách link | 0 | không có | 2026-10-27 | Nguồn tìm kiếm |
| 12 | mattpocock/skills | Claude Code, Codex, Cursor | 39 | MIT | 2026-11-25 | Viết phiếu |
| 13 | emilkowalski/skills | Claude Code, Codex, Cursor | 20 | MIT | 2026-11-15 | Viết phiếu |
| 14 | obsidianmd/obsidian-skills | Claude, ChatGPT, Codex, Gemini CLI… | 7 | MIT | 2026-11-25 | Viết phiếu (ưu tiên thấp) |
| 15 | K-Dense-AI/scientific-agent-skills | Claude Code, Codex, Cursor | 177 | MIT | 2026-11-23 | Loại: ngoài nhu cầu (khoa học) |
| 16 | cloudflare/security-audit-skill | Claude Code, Codex, Cursor | 1 | MIT | 2026-09-14 | Viết phiếu (liên quan Hosting) |
| 17 | mvanhorn/last30days-skill | Claude Code, Codex, Gemini CLI | 1 | MIT | 2026-11-25 | Viết phiếu |
| 18 | phuryn/pm-skills | Claude Code, Codex | 72 | MIT | 2026-11-08 | Viết phiếu (ưu tiên cao) |
| 19 | OthmanAdi/planning-with-files | Claude Code, Codex, Cursor | 18 | MIT | 2026-11-25 | Viết phiếu |
| 20 | JimLiu/baoyu-skills | Claude Code, Codex | 23 | MIT | 2026-11-19 | Viết phiếu |

- Thiếu so với ưu tiên: chưa có nguồn riêng cho chăm sóc khách hàng/chatbot và vận hành server/hosting → vòng tìm kiếm bổ sung T-008.
