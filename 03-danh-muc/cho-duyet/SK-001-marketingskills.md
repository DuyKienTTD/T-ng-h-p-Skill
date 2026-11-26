# SK-001 — Marketing Skills (coreyhaines31/marketingskills)

Liên quan: [T-004](../../02-tasks/T-004-marketingskills.md) · [TC-001](../../04-tieu-chi/TC-001-tieu-chi.md) · [DM-000](../DM-000-danh-muc.md)

- Link nguồn: https://github.com/coreyhaines31/marketingskills
- Tác giả: Corey Haines
- Giấy phép: MIT
- Nền tảng: Claude.ai (zip từng skill), Claude Code (CLI/plugin), các agent khác
- Số skill: 53
- Số sao: khoảng 60,2 nghìn (kiểm tra 26/11/2026)
- Cập nhật gần nhất: bản phát hành v2.14.13, ngày 18/11 (trang Releases)
- Cách cài:
  - Claude.ai: tải `<tên>-claude-web.zip` ở Releases → Customize → Skills → Create skill → Upload a skill (mỗi zip một skill).
  - Claude Code: `npx skills add coreyhaines31/marketingskills`, hoặc `/plugin marketplace add coreyhaines31/marketingskills` rồi `/plugin install marketing-skills`.
- Cần: tài khoản cho phép skill và code execution. Zip không tự cấu hình CLI, MCP hay khóa API.
- Lưu ý: nhiều skill đọc file bối cảnh `.agents/product-marketing.md` (do skill product-marketing tạo); trên claude.ai không có file này giữa các cuộc chat → chạy product-marketing trước hoặc dán bối cảnh sản phẩm. Các skill tham chiếu lẫn nhau → nên cài theo cụm.

## Danh sách skill (53)
ab-testing, ad-creative, ads, ai-seo, analytics, aso, attribution, churn-prevention, co-marketing, cold-email, community-marketing, competitor-profiling, competitors, content-strategy, conversion-tracking, copy-editing, copywriting, cro, customer-research, directory-submissions, emails, events, free-tools, image, influencer-marketing, launch, lead-magnets, link-building, marketing-council, marketing-ideas, marketing-loops, marketing-plan, marketing-psychology, offers, onboarding, paywalls, popups, pricing, product-marketing, programmatic-seo, prospecting, public-relations, referrals, reverse-engineer-marketing, revops, sales-enablement, schema, seo-audit, signup, site-architecture, sms, social, video

Link từng skill: `https://github.com/coreyhaines31/marketingskills/tree/main/skills/<tên>`

## Đã đọc kỹ
- marketing-ideas: 139 ý tưởng chia 17 nhóm (không phải 140 như một số bài giới thiệu).
- marketing-council: mô phỏng 12 cố vấn marketing nổi tiếng; chế độ nhanh (1), chuẩn (3–5, luôn có người phản biện), đầy đủ (12); không cần subagent hay code.

## Phân loại theo nhu cầu
(ChatGPT bổ sung theo T-004)

## Người lập & ngày kiểm tra
Claude, 26/11/2026

## Đánh giá (Claude điền)
Sơ bộ: đạt điều kiện bắt buộc; dự kiến 13/15 (hữu ích 2–3, hướng dẫn 3, dễ cài 3, bảo trì 3, tin cậy 2–3). Chốt sau T-004.
