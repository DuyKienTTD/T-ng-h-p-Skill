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

### Bổ sung của ChatGPT — 26/11/2026 (UTC+7)

**Phạm vi:** đọc phần mô tả và đoạn hướng dẫn bối cảnh của đủ 53 SKILL.md; phân loại theo kinh doanh nội thất, ngoại thất, vật liệu xây dựng và nhu cầu CSKH qua Zalo. Dự án Hosting được xem là dự án kỹ thuật; chưa có cơ sở coi đó là dịch vụ SaaS bán thuê bao. Phân loại là đề xuất nghiên cứu để Claude duyệt, chưa phải quyết định cài hoặc ghi vào danh mục chính thức.

**Cập nhật nguồn, giữ nguyên phần Claude đã viết:** lần kiểm tra này chốt commit [8fd2fca](https://github.com/coreyhaines31/marketingskills/tree/8fd2fcade2fd6629026e9dfe6d133b55b36968b9), tương ứng [v2.14.28](https://github.com/coreyhaines31/marketingskills/releases/tag/v2.14.28), phát hành **24/11/2026, 04:01 UTC+7** (API: 23/11, 21:01 UTC). API repo ghi **62.730 sao** lúc kiểm tra; vẫn có **53** đường dẫn `skills/<tên>/SKILL.md`, tree không bị cắt. Các số v2.14.13/60,2 nghìn ở phần đầu được giữ làm nội dung gốc, không dùng làm phiên bản mới nhất cho phần phân loại này. [T4-R1][T4-R2][T4-R3]

### Cách hiểu ba nhóm

- **Nên cài ngay:** phù hợp công việc đang có, nên đưa vào nhóm ưu tiên để Claude duyệt; khi triển khai vẫn chọn theo từng việc, không bật cả nhóm cho mọi phiên.
- **Dùng khi cần:** có ứng dụng cụ thể nhưng cần chiến dịch, dữ liệu, công cụ hoặc điều chỉnh từ mô hình phần mềm sang sản phẩm vật lý.
- **Không hợp:** không phục vụ bối cảnh hiện tại; có thể đánh giá lại nếu chủ dự án bổ sung sản phẩm hoặc kênh mới.

**Tổng:** 18 Nên cài ngay + 29 Dùng khi cần + 6 Không hợp = **53**.

### Phụ thuộc file bối cảnh product-marketing

- **Đọc nếu có — 51 skill:** yêu cầu đọc `.agents/product-marketing.md` trước khi hỏi lại khi file tồn tại; nhiều skill còn nhận đường dẫn/tên cũ. Đây là phụ thuộc thông tin có điều kiện, không phải lỗi cài đặt nếu chưa có file. Bằng chứng nằm trong SKILL.md được liên kết ở từng hàng.
- **PM trước — riêng [marketing-plan](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/marketing-plan/SKILL.md):** yêu cầu làm product-marketing trước và đọc nền định vị/khách hàng/giọng thương hiệu; là thứ tự của workflow, chưa phải kiểm tra runtime bắt buộc.
- **Tạo PM — riêng [product-marketing](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/product-marketing/SKILL.md):** tạo/cập nhật file chuẩn, có version, ngày sửa và changelog; cung cấp đầu vào cho 52 skill còn lại.

Đề xuất áp dụng: dùng một bản bối cảnh TTD đã duyệt với sản phẩm, đơn vị, phân khúc thợ/nhà thầu/đại lý, thông điệp và bằng chứng thật. Nếu Hosting có mục tiêu sản phẩm riêng, chuẩn bị bối cảnh riêng cho mục tiêu đó. Không suy việc tải ZIP lên chat web sẽ tự tạo hoặc chia sẻ file `.agents/product-marketing.md` giữa các cuộc chat; cần cung cấp lại bản phù hợp hoặc trỏ đến nơi lưu mà host thực sự đọc được. Đây là phương án triển khai đề xuất, chưa kiểm thử. [T4-PM][T4-PKG]

### Bảng phân loại đủ 53 skill

Mỗi lý do dưới đây là nhận định ứng dụng của ChatGPT dựa trên mô tả nguồn; tên skill liên kết thẳng đến SKILL.md tại commit đã chốt.

| # | Skill / nguồn SKILL.md | Phân loại | Lý do gắn với nhu cầu chủ dự án (1 câu) | Bối cảnh product-marketing |
|---:|---|---|---|---|
| 1 | [ab-testing](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/ab-testing/SKILL.md) | Dùng khi cần | Chỉ nên thiết kế A/B test trang báo giá hoặc quảng cáo khi TTD có đủ lưu lượng và số chuyển đổi để tránh kết luận từ mẫu quá nhỏ. | Đọc nếu có |
| 2 | [ad-creative](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/ad-creative/SKILL.md) | Nên cài ngay | Giúp TTD viết và đánh giá góc quảng cáo, tiêu đề và biến thể nội dung cho nẹp, phụ kiện và lan can đang quảng bá. | Đọc nếu có |
| 3 | [ads](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/ads/SKILL.md) | Nên cài ngay | Phù hợp lập kế hoạch và rà soát Google/Meta Ads cho sản phẩm xây dựng của TTD theo chi phí lead và dữ liệu tài khoản thực tế. | Đọc nếu có |
| 4 | [ai-seo](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/ai-seo/SKILL.md) | Dùng khi cần | Hữu ích khi TTD đã có nội dung sản phẩm đáng tin và muốn nghiên cứu khả năng được công cụ AI dẫn nguồn, sau nền tảng SEO thông thường. | Đọc nếu có |
| 5 | [analytics](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/analytics/SKILL.md) | Nên cài ngay | Chuẩn hóa GA4, UTM và số liệu lead giúp TTD đo đúng yêu cầu báo giá từ website trước khi đánh giá hiệu quả quảng cáo. | Đọc nếu có |
| 6 | [aso](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/aso/SKILL.md) | Không hợp | Bối cảnh được giao chưa có nhu cầu phát hành ứng dụng trên App Store/Google Play nên tối ưu trang tải ứng dụng chưa phục vụ website và CSKH Zalo. | Đọc nếu có |
| 7 | [attribution](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/attribution/SKILL.md) | Dùng khi cần | Dùng để đối soát website, quảng cáo và nguồn khách tự khai khi TTD đã có dữ liệu doanh thu, tránh gán mọi đơn từ Zalo cho một kênh. | Đọc nếu có |
| 8 | [churn-prevention](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/churn-prevention/SKILL.md) | Không hợp | Workflow hủy thuê bao và thu hồi thanh toán SaaS không khớp bán nẹp/phụ kiện theo đơn; chưa có dữ kiện dự án Hosting kinh doanh thuê bao. | Đọc nếu có |
| 9 | [co-marketing](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/co-marketing/SKILL.md) | Dùng khi cần | Có ích khi TTD phối hợp đại lý, kiến trúc sư hoặc nhà thầu làm nội dung, hội thảo và chia sẻ lead theo thỏa thuận cụ thể. | Đọc nếu có |
| 10 | [cold-email](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/cold-email/SKILL.md) | Dùng khi cần | Chỉ phù hợp khi TTD chủ động mở kênh email B2B tới đại lý/nhà thầu với danh sách được kiểm tra và quy trình đồng ý, dừng liên hệ rõ ràng. | Đọc nếu có |
| 11 | [community-marketing](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/community-marketing/SKILL.md) | Dùng khi cần | Có thể chuyển nguyên tắc nội dung và vận hành cộng đồng sang nhóm thợ/đại lý TTD, còn việc thao tác nhóm Zalo cần công cụ và quyền riêng. | Đọc nếu có |
| 12 | [competitor-profiling](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/competitor-profiling/SKILL.md) | Dùng khi cần | Giúp TTD đối chiếu giá, vật liệu, chính sách và thông điệp của nhà cung cấp nẹp/phụ kiện bằng hồ sơ có nguồn và ngày kiểm tra. | Đọc nếu có |
| 13 | [competitors](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/competitors/SKILL.md) | Dùng khi cần | Dùng khi TTD có đối thủ cụ thể và bằng chứng đủ để xuất bản trang so sánh sản phẩm hoặc nhà cung cấp công bằng. | Đọc nếu có |
| 14 | [content-strategy](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/content-strategy/SKILL.md) | Nên cài ngay | Giúp TTD chọn chủ đề vật liệu, kích thước, lắp đặt và công trình theo nhu cầu thợ/nhà thầu để tạo bài và FAQ có khả năng mang lead. | Đọc nếu có |
| 15 | [conversion-tracking](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/conversion-tracking/SKILL.md) | Nên cài ngay | Phù hợp kiểm tra generate_lead và chuyển đổi quảng cáo của TTD chỉ ghi sau khi gửi form thành công, tránh thiếu hoặc đếm trùng. | Đọc nếu có |
| 16 | [copy-editing](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/copy-editing/SKILL.md) | Nên cài ngay | Hữu ích để chỉnh nội dung sản phẩm và landing page TTD đang có, giữ đúng thông số, giá và giọng tiếng Việt thay vì viết lại không cần thiết. | Đọc nếu có |
| 17 | [copywriting](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/copywriting/SKILL.md) | Nên cài ngay | Giúp TTD viết trang sản phẩm và landing page với lợi ích, bằng chứng và lời mời yêu cầu báo giá rõ ràng. | Đọc nếu có |
| 18 | [cro](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/cro/SKILL.md) | Nên cài ngay | Trực tiếp hỗ trợ tối ưu form và luồng chọn mẫu/số lượng để khách TTD gửi yêu cầu báo giá thuận tiện trên điện thoại. | Đọc nếu có |
| 19 | [customer-research](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/customer-research/SKILL.md) | Nên cài ngay | Giúp tổng hợp phản hồi khách, thợ và nhà thầu thành nhu cầu, câu hỏi và ngôn ngữ thật để cải thiện nội dung và kịch bản CSKH TTD. | Đọc nếu có |
| 20 | [directory-submissions](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/directory-submissions/SKILL.md) | Không hợp | Danh bạ trong skill tập trung SaaS/AI/MCP và chưa phù hợp kinh doanh vật liệu của TTD khi dự án Hosting chưa được xác định là sản phẩm phần mềm công khai. | Đọc nếu có |
| 21 | [emails](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/emails/SKILL.md) | Dùng khi cần | Có thể soạn chuỗi nuôi dưỡng và chăm sóc sau báo giá khi TTD triển khai email, nhưng không phải bộ gửi tin hoặc tích hợp Zalo. | Đọc nếu có |
| 22 | [events](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/events/SKILL.md) | Dùng khi cần | Phù hợp khi TTD dự hội chợ xây dựng, tổ chức trình diễn lắp đặt hoặc gặp đại lý và cần đo lead đủ tiêu chuẩn sau sự kiện. | Đọc nếu có |
| 23 | [free-tools](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/free-tools/SKILL.md) | Dùng khi cần | Đáng cân nhắc cho công cụ tính số thanh nẹp hoặc dự toán sơ bộ sau khi TTD đã chốt dữ liệu và quy tắc tính. | Đọc nếu có |
| 24 | [image](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/image/SKILL.md) | Dùng khi cần | Hỗ trợ chọn cách chụp, thiết kế hoặc tạo hình quảng bá TTD theo từng chiến dịch, với ảnh sản phẩm thật làm chuẩn và công cụ tạo ảnh phù hợp. | Đọc nếu có |
| 25 | [influencer-marketing](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/influencer-marketing/SKILL.md) | Dùng khi cần | Hữu ích khi TTD hợp tác thợ, kiến trúc sư hoặc người làm nội dung công trình để có UGC và quyền sử dụng nội dung rõ ràng. | Đọc nếu có |
| 26 | [launch](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/launch/SKILL.md) | Dùng khi cần | Dùng khi ra bộ sưu tập lan can hoặc nhóm phụ kiện mới; cần đổi playbook ra mắt SaaS/Product Hunt thành kênh thợ, đại lý và công trình. | Đọc nếu có |
| 27 | [lead-magnets](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/lead-magnets/SKILL.md) | Dùng khi cần | Có thể xây checklist chọn nẹp hoặc catalogue kỹ thuật để thu lead phù hợp khi đã có tài liệu đáng đổi lấy thông tin liên hệ. | Đọc nếu có |
| 28 | [link-building](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/link-building/SKILL.md) | Dùng khi cần | Phù hợp tìm liên kết từ đối tác nội thất và công trình sau khi website đã xử lý nền tảng SEO, không ưu tiên mua liên kết. | Đọc nếu có |
| 29 | [marketing-council](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/marketing-council/SKILL.md) | Dùng khi cần | Hữu ích phản biện một quyết định ngân sách hoặc thông điệp; góc nhìn mô phỏng không thay dữ liệu khách hàng hay quyết định của Claude điều phối. | Đọc nếu có |
| 30 | [marketing-ideas](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/marketing-ideas/SKILL.md) | Dùng khi cần | Có thể chọn ý tưởng ít tốn nguồn lực cho xưởng, nhưng thư viện lấy SaaS làm trọng tâm nên phải lọc bỏ chiến thuật không phù hợp hàng vật lý. | Đọc nếu có |
| 31 | [marketing-loops](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/marketing-loops/SKILL.md) | Dùng khi cần | Hữu ích thiết kế vòng rà soát SEO/quảng cáo định kỳ trong dự án agent khi đã có dữ liệu đo lường và công cụ lịch, không tự tạo sẵn kết nối Zalo. | Đọc nếu có |
| 32 | [marketing-plan](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/marketing-plan/SKILL.md) | Nên cài ngay | Giúp gom website, nội dung, quảng cáo và chăm sóc lead của xưởng thành kế hoạch có ngân sách, người phụ trách và thứ tự ưu tiên thực hiện. | PM trước |
| 33 | [marketing-psychology](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/marketing-psychology/SKILL.md) | Dùng khi cần | Dùng để giải thích giá trị vật liệu, bằng chứng công trình và phản đối của khách một cách trung thực khi sửa nội dung bán hàng. | Đọc nếu có |
| 34 | [offers](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/offers/SKILL.md) | Nên cài ngay | Phù hợp thiết kế gói nẹp/phụ kiện, hỗ trợ chọn mẫu và ưu đãi đại lý dựa trên giá vốn, tồn kho và chính sách thực tế đã duyệt. | Đọc nếu có |
| 35 | [onboarding](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/onboarding/SKILL.md) | Dùng khi cần | Có thể chuyển các nguyên tắc lần dùng đầu sang hướng dẫn nhân viên dùng công cụ CSKH Zalo nội bộ và hoàn thành việc đầu tiên. | Đọc nếu có |
| 36 | [paywalls](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/paywalls/SKILL.md) | Không hợp | Chưa có yêu cầu bán phần mềm freemium hoặc khóa tính năng trả phí trong bối cảnh xưởng và dự án Hosting được giao. | Đọc nếu có |
| 37 | [popups](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/popups/SKILL.md) | Dùng khi cần | Dùng khi cần banner hoặc hộp nhận catalogue trên website, phải kiểm tra khả năng gây gián đoạn luồng chọn mẫu và gửi yêu cầu báo giá. | Đọc nếu có |
| 38 | [pricing](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/pricing/SKILL.md) | Dùng khi cần | Có ích cho nghiên cứu mức sẵn sàng trả và gói đại lý, nhưng cấu trúc SaaS/per-seat cần đổi sang đơn vị vật liệu, số lượng và biên lợi nhuận xưởng. | Đọc nếu có |
| 39 | [product-marketing](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/product-marketing/SKILL.md) | Nên cài ngay | Tạo hồ sơ chung về nẹp, lan can, phụ kiện, nhóm thợ/nhà thầu/đại lý và thông điệp để các skill sau dùng cùng một nền thông tin. | Tạo PM |
| 40 | [programmatic-seo](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/programmatic-seo/SKILL.md) | Dùng khi cần | Chỉ phù hợp mở rộng trang theo vật liệu, kích thước và ứng dụng khi có dữ liệu sản phẩm riêng đủ tốt để mỗi trang hữu ích. | Đọc nếu có |
| 41 | [prospecting](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/prospecting/SKILL.md) | Dùng khi cần | Dùng khi TTD mở chương trình tìm đại lý/nhà thầu B2B chủ động, sau khi chốt hồ sơ khách và nguồn dữ liệu liên hệ hợp lệ. | Đọc nếu có |
| 42 | [public-relations](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/public-relations/SKILL.md) | Dùng khi cần | Dùng khi có công trình, thành tựu sản xuất hay câu chuyện xuất khẩu đáng đưa tin; cần đổi khung earned media phần mềm sang báo ngành. | Đọc nếu có |
| 43 | [referrals](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/referrals/SKILL.md) | Dùng khi cần | Phù hợp xây chương trình giới thiệu của thợ và đại lý sau khi xác định được hoa hồng, điều kiện ghi nhận và cách theo dõi đơn. | Đọc nếu có |
| 44 | [reverse-engineer-marketing](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/reverse-engineer-marketing/SKILL.md) | Dùng khi cần | Hữu ích khảo sát đối thủ ngành nẹp/phụ kiện theo dấu vết công khai khi cần chọn kênh, nhưng phụ thuộc dữ liệu lịch sử và ngân sách nghiên cứu. | Đọc nếu có |
| 45 | [revops](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/revops/SKILL.md) | Nên cài ngay | Giúp định nghĩa trạng thái lead, giao trách nhiệm tư vấn, hạn phản hồi và theo dõi báo giá trong hệ thống CSKH Zalo; tích hợp kỹ thuật vẫn cần xây riêng. | Đọc nếu có |
| 46 | [sales-enablement](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/sales-enablement/SKILL.md) | Nên cài ngay | Có thể chuẩn hóa catalogue một trang, giải thích khác biệt vật liệu, tài liệu báo giá và cách trả lời phản đối để nhân viên tư vấn nhất quán. | Đọc nếu có |
| 47 | [schema](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/schema/SKILL.md) | Dùng khi cần | Phù hợp rà Product, Organization và Breadcrumb của WooCommerce khi có lỗi hoặc thay đổi nội dung, dựa trên giá và tồn kho có thật. | Đọc nếu có |
| 48 | [seo-audit](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/seo-audit/SKILL.md) | Nên cài ngay | Phù hợp kiểm tra website sản phẩm và bài tư vấn của xưởng về lập chỉ mục, ngôn ngữ, cấu trúc, hiệu suất và cơ hội tìm kiếm. | Đọc nếu có |
| 49 | [signup](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/signup/SKILL.md) | Không hợp | Nhu cầu đang xét là nhận báo giá và tư vấn qua Zalo; tối ưu đăng ký/trial chưa phù hợp, còn form không tạo tài khoản đã có cro. | Đọc nếu có |
| 50 | [site-architecture](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/site-architecture/SKILL.md) | Nên cài ngay | Giúp tổ chức danh mục nẹp, lan can, phụ kiện và bài hướng dẫn để khách tìm đúng nhóm hàng và tới yêu cầu báo giá. | Đọc nếu có |
| 51 | [sms](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/sms/SKILL.md) | Không hợp | Nhu cầu hiện tại là Zalo OA/nick, trong khi skill tập trung SMS/MMS/WhatsApp và quy tắc nhà mạng/US; không thể dùng nguyên quy tắc đó cho Zalo tại Việt Nam. | Đọc nếu có |
| 52 | [social](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/social/SKILL.md) | Nên cài ngay | Phù hợp lập lịch và viết nội dung Facebook, TikTok, Instagram từ ảnh công trình, xưởng sản xuất và sản phẩm; đăng bài cần công cụ và quyền riêng. | Đọc nếu có |
| 53 | [video](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/video/SKILL.md) | Nên cài ngay | Phù hợp quy trình video giới thiệu lan can/phụ kiện và xưởng bằng HeyGen hoặc công cụ sinh/dựng video, với tài sản, công cụ và chi phí được xác định. | Đọc nếu có |

## Tương thích

**Ngày kiểm chứng: 26/11/2026.** “Nguyên bản” xác nhận định dạng/cơ chế nạp được tài liệu nền tảng hỗ trợ; không đồng nghĩa mọi script và tích hợp đã chạy được. “Chuyển đổi được” chỉ phần quy trình/tài nguyên có thể chuyển. Bảng này là **đối chiếu tài liệu**, chưa có kiểm thử upload, kích hoạt hoặc kết quả đầu cuối trên tài khoản. Không cài/chạy kho nguồn theo QD-001.

### Ba gói phát hành không thay thế lẫn nhau

Đã đối chiếu danh sách assets của v2.14.28: **53 ZIP source, 53 ZIP Claude web, 53 ZIP Perplexity và 3 manifest**; release ghi không có web omission. Đây là kiểm tra danh sách phát hành, chưa giải nén hoặc kiểm SHA-256 của từng ZIP. Tác giả cũng ghi chưa kiểm thử live client. [T4-R1]

| Gói | Cấu trúc / khác biệt do tác giả mô tả | Dùng cho |
|---|---|---|
| `<tên>-source.zip` | Giữ metadata và tài nguyên gốc, có thư mục skill bao ngoài. | Nguồn tham khảo hoặc chuẩn bị cài cho agent; không tự coi là gói Claude web. |
| `<tên>-claude-web.zip` | Một thư mục skill; description được rút gọn qua bản đã review, còn thân hướng dẫn/tài nguyên được giữ. | Đường upload Claude.ai đã ghi ở phần đầu. |
| `<tên>-perplexity.zip` | SKILL.md và tài nguyên nằm ngay gốc archive. | Upload Perplexity Computer; không dùng nguyên ZIP có lớp thư mục bao ngoài. |

Nguồn cấu trúc: [tài liệu đóng gói của tác giả][T4-PKG]. ZIP riêng không cài theo các skill được tham chiếu, CLI, MCP, credential hoặc file bối cảnh.

### Ma trận nền tảng

| Nền tảng | Mức độ (Nguyên bản / Chuyển đổi được / Không) | Cách dùng hoặc cách chuyển | Nguồn kiểm chứng |
|---|---|---|---|
| Claude.ai | Nguyên bản theo gói web | Dùng `<tên>-claude-web.zip`; tài khoản cho phép Skills/thực thi mã; xem cách cài phía trên. | [T4-C1][T4-PKG] |
| Claude Code | Nguyên bản | Plugin của kho hoặc thư mục `.claude/skills/<tên>/`; giữ tài nguyên và context. `npx skills` phải chọn đúng agent. | [T4-README][T4-C2] |
| ChatGPT (skills / Work) | Nguyên bản về định dạng; thực thi có điều kiện | Đóng gói skills thành plugin, gọi bằng `@`; workflow có mã cần host/công cụ phù hợp. Chat chuẩn chưa chạy bundled plugin scripts. | [T4-O1][T4-O3] |
| ChatGPT (GPTs) | Chuyển đổi được phần hướng dẫn | Nếu GPT còn sửa được: Instructions cho quy trình, Knowledge cho tài liệu. GPTs đang chuyển sang plugins; không coi upload ZIP là cài skill vào GPT. | [T4-O2][T4-O3] |
| Codex | Nguyên bản | `.agents/skills/<tên>/` hoặc marketplace chính thức của repo; có thể khóa nguồn bằng `--ref`. Context và công cụ live cần riêng. | [T4-O1][T4-O4][T4-README] |
| Cursor | Nguyên bản | `.agents/skills/<tên>/` hoặc `.cursor/skills/<tên>/`, gọi `/tên`; không mặc định thư mục cá nhân cục bộ tự có trên cloud. | [T4-CURSOR] |
| Gemini (Gems) | Chuyển đổi được phần hướng dẫn ở tài khoản còn hỗ trợ | Chuyển quy trình/tài liệu sang Instructions/Knowledge; với tài khoản cá nhân từ 18 tuổi, Gems đã chuyển sang chỉ đọc từ 17/11, dùng Skills. | [T4-G1][T4-G2] |
| Gemini Apps (Skills) | Nguyên bản về định dạng, cần chuẩn bị gói | Nhập từng skill với SKILL.md ở gốc; xử lý tệp không hỗ trợ. Scripts cần Internet/API ngoài bị chặn. | [T4-G3] |
| Gemini CLI | Nguyên bản | `.gemini/skills/<tên>/` hoặc `.agents/skills/<tên>/`; giữ context/tài nguyên và cung cấp runtime phù hợp. | [T4-G4] |
| Perplexity Computer | Nguyên bản theo gói riêng; workflow chưa kiểm thử | Chọn `*-perplexity.zip`; Plugins → Add custom → Upload plugin or skill. SKILL.md ở gốc, tối đa 100 tệp và 20 MB cả nén/giải nén. | [T4-P1][T4-PKG] |

Đường cài Codex dưới đây đã đối chiếu cú pháp OpenAI và README, **chưa chạy**; chỉ chọn khi Claude duyệt gói cần cài: [T4-O4][T4-README]

```text
codex plugin marketplace add coreyhaines31/marketingskills --ref 8fd2fcade2fd6629026e9dfe6d133b55b36968b9
```

Sau đó mở `/plugins` trong phiên Codex để chọn `marketing-skills`. Với phạm vi chỉ vài skill, dùng cách đặt riêng thư mục theo bảng thay vì cài toàn bộ plugin.

### Giới hạn vận hành cần giữ khi chuyển nền tảng

- Đọc hướng dẫn, lập kế hoạch và viết nội dung từ dữ liệu sẵn có không mặc nhiên cần API key. Nhánh lấy dữ liệu thật phụ thuộc công cụ/kết nối của host; CLI của kho cần Node và credential đúng dịch vụ, không được cấu hình bởi ZIP. [T4-TOOLS]
- Perplexity giữ raw credential ngoài sandbox và chèn vào request qua proxy. **Suy luận kỹ thuật:** không thể mặc định CLI đọc token từ biến môi trường dùng được nguyên trạng với Credential Vault; cần connector hoặc cách gọi API được host hỗ trợ, rồi kiểm thử riêng. [T4-P2][T4-TOOLS]
- Các ví dụ áp dụng cho Zalo trong bảng là chuyển quy trình nội dung/CRM sang nhu cầu của xưởng. Việc vận hành Zalo cần tích hợp riêng; skill `sms` không phải bằng chứng hỗ trợ Zalo. [Nguồn sms](https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/sms/SKILL.md)

### Nguồn bổ sung T-004

Mọi nguồn dưới đây được đọc ngày **26/11/2026 (UTC+7)**; link SKILL.md từng hàng khóa cùng commit. Nội dung Claude phía trên và phần đánh giá phía dưới được giữ nguyên.

- Nguồn tác giả và kiểm đếm: [T4-R1] · [T4-R2] · [T4-R3] · [T4-README] · [T4-PKG] · [T4-PM] · [T4-TOOLS].
- Anthropic: [T4-C1] · [T4-C2].
- OpenAI: [T4-O1] · [T4-O2] · [T4-O3] · [T4-O4].
- Cursor: [T4-CURSOR].
- Google: [T4-G1] · [T4-G2] · [T4-G3] · [T4-G4].
- Perplexity: [T4-P1] · [T4-P2].

## Người lập & ngày kiểm tra
Claude, 26/11/2026

Bổ sung T-004: ChatGPT, 26/11/2026 (UTC+7) — 53 dòng phân loại, phụ thuộc bối cảnh và ma trận tương thích; chưa cài/chạy, chưa thay quyết định duyệt của Claude.

## Đánh giá (Claude điền)
Sơ bộ: đạt điều kiện bắt buộc. Chốt điểm theo TC-001 (thang 18) sau khi T-004 điền phần ứng dụng và tương thích.

[T4-R1]: https://github.com/coreyhaines31/marketingskills/releases/tag/v2.14.28
[T4-R2]: https://api.github.com/repos/coreyhaines31/marketingskills
[T4-R3]: https://api.github.com/repos/coreyhaines31/marketingskills/git/trees/7bfa838de8b78874cdeea23f6a22a0ce5d1a4032?recursive=1
[T4-README]: https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/README.md
[T4-PKG]: https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/docs/skill-release-packaging.md
[T4-PM]: https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/skills/product-marketing/SKILL.md
[T4-TOOLS]: https://github.com/coreyhaines31/marketingskills/blob/8fd2fcade2fd6629026e9dfe6d133b55b36968b9/tools/SETUP.md
[T4-C1]: https://support.claude.com/en/articles/12512180-use-skills-in-claude
[T4-C2]: https://code.claude.com/docs/en/skills
[T4-O1]: https://learn.chatgpt.com/docs/build-skills
[T4-O2]: https://help.openai.com/en/articles/8554397-creating-and-editing-gpts
[T4-O3]: https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq
[T4-O4]: https://learn.chatgpt.com/docs/developer-commands?surface=cli
[T4-CURSOR]: https://cursor.com/docs/skills
[T4-G1]: https://support.google.com/gemini/answer/15146780?hl=en
[T4-G2]: https://support.google.com/gemini/answer/18560919
[T4-G3]: https://support.google.com/gemini/answer/18977944?hl=en
[T4-G4]: https://geminicli.com/docs/cli/skills/
[T4-P1]: https://www.perplexity.ai/help-center/en/articles/13914413-how-to-use-computer-skills
[T4-P2]: https://www.perplexity.ai/help-center/en/articles/20260716-using-custom-api-credentials-in-computer
