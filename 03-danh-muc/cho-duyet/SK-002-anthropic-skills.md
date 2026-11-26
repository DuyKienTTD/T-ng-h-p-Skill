# SK-002 — Kho skill chính thức của Anthropic

Liên quan: [T-003](../../02-tasks/T-003-anthropic-skills.md) · [MAU-001](../../05-mau/MAU-001-phieu-skill.md) · [TC-001](../../04-tieu-chi/TC-001-tieu-chi.md) · [T-006](../../02-tasks/T-006-duyet-danh-muc.md) · [DM-000](../DM-000-danh-muc.md)

**Trạng thái: Hoàn tất nghiên cứu, chờ Claude đánh giá. Ngày kiểm tra: 26/11/2026 (UTC+7).**

## Thông tin nguồn

- **Link nguồn:** [anthropics/skills](https://github.com/anthropics/skills); [snapshot cố định](https://github.com/anthropics/skills/tree/e4bb5d960d87126ff3b3a8af1a104b7db67560ba). Các đường dẫn SKILL.md dưới đây đều khóa ở commit này.
- **Tác giả / tổ chức:** Anthropic, tài khoản GitHub `anthropics`; đây là kho ví dụ do tổ chức công bố, không phải cam kết mọi triển khai trên sản phẩm giống hệt mã trong kho. [A1]
- **Giấy phép:** 18/19 thư mục skill có `LICENSE.txt` ghi Apache-2.0, gồm cả `docx`, `pdf`, `pptx`, `xlsx`. Cây Git có ba blob giấy phép khác nhau; đã đọc cả ba nội dung đại diện. **Ngoại lệ: `doc-coauthoring` không có LICENSE.txt, không có trường license trong SKILL.md; repo cũng không có giấy phép gốc. Chưa đủ bằng chứng xác nhận giấy phép riêng cho skill này.** Không suy quyền sử dụng từ các thư mục bên cạnh. Phụ thuộc bên thứ ba có thông báo riêng. [A2][L1][L2][L3][L4]
- **Nền tảng:** Claude.ai, Claude Code; ChatGPT skills/Work, Codex, Gemini CLI hỗ trợ định dạng Agent Skills nhưng phụ thuộc môi trường thực thi; GPTs/Gems là các bề mặt cần phân biệt riêng. Xem ma trận bên dưới.
- **Số skill:** **19**, đếm các đường dẫn `skills/<tên>/SKILL.md` trong tree không bị cắt (`truncated=false`). Không tính `template/SKILL.md`, tài liệu đặc tả, các theme hoặc ví dụ con. Manifest khớp 19: 4 document + 12 example + 3 plugin đơn. [A2][A3]
- **Cập nhật gần nhất:** **16/11/2026, 14:22:47 UTC** theo trường committer.date của [commit e4bb5d9](https://github.com/anthropics/skills/commit/e4bb5d960d87126ff3b3a8af1a104b7db67560ba), là HEAD main quan sát khi bắt đầu nghiên cứu. Đây là ngày cập nhật kho, không phải ngày từng skill. [A4]
- **Cách cài:** xem hai quy trình Claude.ai/Claude Code và cột gói ở bảng kiểm kê; đây là hướng dẫn để dùng sau khi Claude duyệt, chưa thực hiện cài đặt.
- **Cần code execution / kết nối / API key?:** Claude.ai yêu cầu bật khả năng thực thi mã/tạo tệp để dùng Skills; nhu cầu chạy mã của từng workflow được tách riêng ở bảng phụ thuộc. Đọc hướng dẫn không cần API key riêng. Gọi Claude API, dịch vụ MCP hoặc nguồn dữ liệu thật cần credential/quyền tương ứng. [C1] và các SKILL.md tương ứng.
- **Rủi ro bảo mật thấy được:** cài dependency từ registry; ghi/xóa tệp trong thư mục làm việc; gọi API/connector; dữ liệu trong đầu vào/eval; helper chưa audit đầy đủ. Chi tiết và giới hạn rà soát ở mục cuối.

## Cách cài trên Claude.ai và Claude Code

### Claude.ai

1. Bật Code execution and file creation theo quyền tài khoản/tổ chức, rồi vào **Customize → Skills**. Bốn năng lực tài liệu tích hợp được Claude chọn khi phù hợp. [C1]
2. Với bản từ GitHub: lấy **một thư mục skill** đã được duyệt, giữ `SKILL.md` cùng scripts/references/assets và giấy phép. Nén để ZIP chứa thư mục `<tên-skill>/` ở tầng đầu; không tải cả kho 19 skill thành một skill. [C2]
3. Chọn **+ → Create skill → Upload a skill**, tải ZIP, bật skill và thử một yêu cầu phù hợp. Nếu skill không có trong danh sách sẵn, dùng đường tải lên; không coi câu README nói có sẵn là bằng chứng tài khoản cụ thể đã được cấp đủ 19 skill. [C1][A1]

### Claude Code

Đăng ký marketplace rồi cài gói cần dùng theo README và manifest: [A1][A3]

```text
/plugin marketplace add anthropics/skills
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills
/plugin install claude-api@anthropic-agent-skills
/plugin install academy-guide@anthropic-agent-skills
/plugin install discernment-nudge@anthropic-agent-skills
```

Các dòng trên là các lựa chọn, không phải yêu cầu cài tất cả. Gói `example-skills` chứa cả `doc-coauthoring`; cần giải quyết ngoại lệ giấy phép trước khi chọn cả gói. Nếu chỉ duyệt một số skill, chép từng thư mục vào `.claude/skills/<tên>/` của dự án hoặc `~/.claude/skills/<tên>/` cho cá nhân. Giữ tài nguyên và cài dependency đúng workflow. Claude Code có thể tự nhận diện hoặc gọi `/tên-skill`; skill qua plugin có namespace. [C3]

## Tương thích

**Quy ước:** “Nguyên bản” chỉ xác nhận host nạp định dạng `SKILL.md`; không đồng nghĩa mọi script, đường dẫn hoặc công cụ riêng của Claude chạy nguyên trạng. “Chuyển đổi được” là khả năng chuyển quy trình/tài nguyên có điều kiện. Toàn bộ ma trận là đối chiếu tài liệu và suy luận kỹ thuật, **chưa kiểm thử cài/chạy trên từng host**. [S0]

| Nền tảng | Mức độ (Nguyên bản / Chuyển đổi được / Không) | Cách dùng hoặc cách chuyển | Nguồn kiểm chứng |
|---|---|---|---|
| Claude.ai | Nguyên bản; thực thi tùy môi trường | Bật Skills/code execution; dùng bản tích hợp hoặc ZIP riêng theo hướng dẫn trên. Kiểm tra dependency của từng skill. | [C1][C2][A1] |
| Claude Code | Nguyên bản | Marketplace/plugin hoặc `.claude/skills/<tên>/`; shell, thư viện, browser và mạng phải sẵn cho workflow tương ứng. | [C3][A3] |
| ChatGPT (skills / Work) | Nguyên bản về định dạng; thực thi có điều kiện | Giữ thư mục skill; đóng gói plugin để phân phối, gọi bằng `@`. Standard Chat hiện không chạy script đi kèm plugin; workflow có mã cần môi trường Work và công cụ phù hợp. | [O1][O3] |
| ChatGPT (GPTs) | Chuyển đổi được phần hướng dẫn; không phải cài nguyên gói | Nếu GPT còn sửa được: đưa quy trình vào Instructions, tài liệu vào Knowledge, cấu hình công cụ riêng. Đang chuyển sang plugins; không chọn GPT mới làm đường cài mặc định. | [O2][O3] |
| Codex | Nguyên bản về định dạng; thực thi có điều kiện | Đặt từng thư mục ở `.agents/skills/<tên>/` hoặc `~/.agents/skills/<tên>/`; có thể dùng `$skill-installer`. Giữ tài nguyên, sửa đường dẫn/tool riêng của Claude khi cần; gọi `$tên` hoặc `/skills`. | [O1] |
| Gemini (Gems) | Chuyển đổi được phần hướng dẫn ở tài khoản còn hỗ trợ | Đưa quy trình vào Instructions, tài liệu vào Knowledge. Gems cá nhân từ 18 tuổi đã chuyển sang chỉ đọc từ 17/11/2026; dùng Skills thay thế. Workspace có lịch khác. | [G1][G2] |
| Gemini Apps (Skills, bổ sung theo hiện trạng) | Nguyên bản về SKILL.md; có thể phải chuyển gói/tính năng | Import một skill mỗi lần; SKILL.md nằm ở gốc phần tải lên. Loại hoặc chuyển tệp không được hỗ trợ; scripts cần Internet/API ngoài bị chặn. Không thể hứa chạy nguyên trạng gói web/SDK. | [G3] |
| Gemini CLI | Nguyên bản về định dạng; thực thi có điều kiện | Dùng `.gemini/skills/<tên>/` hoặc `.agents/skills/<tên>/`, có scope user tương ứng. CLI hỗ trợ cài repo với `--path`; runtime, dependency và quyền vẫn phải phù hợp. | [G4] |

Ví dụ cú pháp Gemini CLI cho **sau khi duyệt**, suy ra từ tài liệu chính thức và chưa chạy: [G4]

```text
gemini skills install https://github.com/anthropics/skills.git --path skills/pdf
```

Điểm cần chuyển cụ thể: giữ nguyên cấu trúc tài nguyên; thay đường dẫn sandbox và tên tool của Claude bằng cơ chế host đích. `skill-creator` có phần tối ưu dùng Claude CLI/subagent; `webapp-testing` cần Playwright/browser; `web-artifacts-builder` cần Bash/Node và tải dependency. Chỉ chuyển phần văn bản sang GPTs/Gems sẽ không tái tạo những khả năng này.

Gemini Apps không nhận một số tệp như `.ts`, `.jsx`, `.tsx`, `.sql` hoặc archive lồng; giới hạn 100 MB/100 tệp mỗi skill và SKILL.md 10 MB. Không xóa dependency thiết yếu rồi coi workflow còn tương đương: phải thay cách làm hoặc giữ workflow ở CLI. [G3]

## Danh sách skill

Các ví dụ TTD là đề xuất ứng dụng của người nghiên cứu, chưa phải sản phẩm đã triển khai. Mọi hàng dùng quy trình Claude.ai ở trên; cột “Gói Claude Code” ánh xạ cách cài cụ thể theo manifest. [A3]

| Tên | Công dụng (1 câu) | Ứng dụng thực tế (ví dụ cụ thể) | Link SKILL.md | Gói Claude Code |
|---|---|---|---|---|
| academy-guide | Tìm và đề xuất tài liệu học Claude Academy phù hợp đúng ý định học của người dùng. | Lập lộ trình cho nhân viên TTD học dùng Claude để soạn báo giá; chỉ gợi ý khóa có trong catalog hiện hành. | [SKILL.md](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/academy-guide/SKILL.md) | academy-guide |
| algorithmic-art | Tạo nghệ thuật thuật toán bằng p5.js với seed tái lập và thanh điều chỉnh tương tác. | Phác thảo họa tiết hình học lấy cảm hứng từ lan can cho banner; kết quả là minh họa, không bản vẽ chế tạo. | [SKILL.md](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/algorithmic-art/SKILL.md) | example-skills |
| brand-guidelines | Áp bảng màu và kiểu chữ chính thức của Anthropic lên tài liệu hoặc hình ảnh. | Dùng cấu trúc hướng dẫn làm mẫu, thay bằng logo, màu và font tiếng Việt của TTD trước khi tạo bộ nhận diện báo giá. | [SKILL.md](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/brand-guidelines/SKILL.md) | example-skills |
| canvas-design | Tạo bố cục nghệ thuật tĩnh, poster hoặc thiết kế một trang xuất PNG/PDF. | Làm poster trưng bày bộ sưu tập nẹp đồng với ảnh sản phẩm và ít chữ. | [SKILL.md](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/canvas-design/SKILL.md) | example-skills |
| claude-api | Hướng dẫn xây, sửa và vận hành ứng dụng Claude API/SDK, gồm tool use, agent, streaming, caching và eval. | Viết bộ soạn nháp trả lời khách Zalo dựa trên bảng sản phẩm có nguồn của TTD; đo trên dữ liệu giả lập trước tích hợp. | [SKILL.md](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/claude-api/SKILL.md) | claude-api |
| discernment-nudge | Thêm tối đa một lần mỗi hội thoại các câu hỏi ngắn giúp người dùng kiểm chứng giả định và lập luận. | Sau bản kế hoạch quảng cáo, gợi ý kiểm tra giả định tỷ lệ chốt và ngân sách bằng số liệu thật của TTD. | [SKILL.md](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/discernment-nudge/SKILL.md) | discernment-nudge |
| doc-coauthoring | Đồng biên soạn tài liệu qua thu thập bối cảnh, soạn từng phần và kiểm tra bằng người đọc mới. | Soạn quy trình tiếp nhận yêu cầu báo giá hoặc đặc tả hệ thống CSKH TTD, rồi thử xem nhân viên mới hiểu được không. | [SKILL.md](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/doc-coauthoring/SKILL.md) | example-skills |
| docx | Tạo, đọc, sửa và redline tài liệu Word DOCX/DOTX, kèm render và kiểm tra cấu trúc. | Tạo báo giá Word cho nẹp/phụ kiện hoặc chỉnh điều khoản hợp đồng với tracked changes. | [SKILL.md](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/docx/SKILL.md) | document-skills |
| frontend-design | Thiết kế giao diện web có phong cách phù hợp ngành, typography và hệ thống nội dung rõ ràng. | Thiết kế landing page nẹp đồng của TTD hoặc hộp thư CSKH, đảm bảo tiếng Việt và CTA dễ hiểu. | [SKILL.md](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/frontend-design/SKILL.md) | example-skills |
| internal-comms | Soạn cập nhật tiến độ, FAQ, bản tin và báo cáo sự cố theo mẫu giao tiếp nội bộ. | Viết cập nhật tuần cho xưởng: đơn đang gia công, việc tuần tới và vấn đề cần chủ dự án xử lý. | [SKILL.md](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/internal-comms/SKILL.md) | example-skills |
| mcp-builder | Hướng dẫn xây MCP server từ API, gồm thiết kế tool, triển khai, kiểm thử và bộ đánh giá. | Xây MCP chỉ đọc tồn kho hoặc bảng giá đã duyệt cho agent tư vấn TTD. | [SKILL.md](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/mcp-builder/SKILL.md) | example-skills |
| pdf | Đọc, tạo, ghép/tách, OCR, điền biểu mẫu và xử lý bảo vệ PDF. | Trích bảng kích thước từ catalog nhà cung cấp hoặc tạo báo giá PDF từ dữ liệu TTD đã duyệt. | [SKILL.md](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/pdf/SKILL.md) | document-skills |
| pptx | Tạo, đọc, chỉnh PowerPoint/POTX với theme/layout, biểu đồ và kiểm tra nội dung, XML, hình ảnh. | Làm bộ slide giới thiệu năng lực nhà máy TTD cho đại lý hoặc nhà thầu. | [SKILL.md](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/pptx/SKILL.md) | document-skills |
| skill-creator | Tạo, cải tiến và đánh giá skill bằng thử nghiệm có đối chứng, phản hồi người dùng và tối ưu kích hoạt. | Chuẩn hóa skill báo giá nẹp đồng; thử ca thiếu kích thước, thiếu giá, sai đơn vị và so sánh có/không dùng skill. | [SKILL.md](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/skill-creator/SKILL.md) | example-skills |
| slack-gif-creator | Tạo GIF động có kích thước, màu và tốc độ khung hình tối ưu để dùng trên Slack. | Tạo GIF 'đã kiểm tra chất lượng' cho nhóm nội bộ nếu TTD dùng Slack; dùng ở kênh khác phải kiểm tra giới hạn riêng. | [SKILL.md](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/slack-gif-creator/SKILL.md) | example-skills |
| theme-factory | Áp một trong 10 theme màu/font có sẵn hoặc tạo theme mới cho slide, tài liệu và HTML. | Chọn một bảng màu đồng-vàng phù hợp TTD và áp nhất quán cho báo giá, slide, landing page. | [SKILL.md](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/theme-factory/SKILL.md) | example-skills |
| web-artifacts-builder | Dựng ứng dụng React nhiều thành phần và đóng gói thành một HTML Artifact. | Làm công cụ tính báo giá mẫu theo số lượng để thử UX trước khi nối backend TTD. | [SKILL.md](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/web-artifacts-builder/SKILL.md) | example-skills |
| webapp-testing | Kiểm thử web cục bộ bằng Playwright, quan sát DOM, screenshot và console log. | Kiểm tra form báo giá ở 390px, chọn mẫu/số lượng và hiển thị lỗi trên bản staging TTD. | [SKILL.md](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/webapp-testing/SKILL.md) | example-skills |
| xlsx | Tạo/chỉnh/phân tích spreadsheet, tính công thức, định dạng và kiểm tra kết quả tính lại. | Làm bảng báo giá nhiều mức số lượng, biên lợi nhuận hoặc đối soát đơn nẹp đồng từ CSV. | [SKILL.md](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/xlsx/SKILL.md) | document-skills |

## Code execution, kết nối và phụ thuộc theo skill

“Không cần” dưới đây nói về nội dung workflow; điều kiện bật code execution của Claude.ai vẫn áp dụng. Dependency là những thành phần được SKILL.md nêu, không phải danh sách khóa phiên bản đã cài. Mỗi tên là link nguồn cho chính hàng đó.

| Skill | Cần code execution? | Dependency / kết nối / API key |
|---|---|---|
| [academy-guide](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/academy-guide/SKILL.md) | Không cần chạy mã cho nội dung; cần khả năng đọc URL để kiểm tra catalog khi nêu khóa cụ thể. | Web fetch HTTPS tới academy.claude.com/assets/data/catalog.json; khóa học gated cần đăng nhập Academy; không API key cho việc tra catalog công khai. |
| [algorithmic-art](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/algorithmic-art/SKILL.md) | Cần JavaScript trong trình duyệt/Artifact để xem và thao tác; không bắt buộc shell để viết HTML. | p5.js 1.7.0 qua cdnjs; templates/viewer.html, generator_template.js; trình duyệt có JavaScript; không API key. |
| [brand-guidelines](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/brand-guidelines/SKILL.md) | Không cần cho việc tham khảo/hướng dẫn; tùy chọn chạy mã để áp vào tệp (ví dụ python-pptx). | Poppins/Lora với fallback Arial/Georgia; python-pptx nếu áp mã màu lên slide; không API key. |
| [canvas-design](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/canvas-design/SKILL.md) | Cần môi trường tạo/render tệp PNG/PDF để làm đầy đủ workflow; chỉ viết ý tưởng thì không. | Quyền ghi tệp, công cụ vẽ/render phù hợp; thư mục canvas-fonts; có thể tải font; SKILL.md không ấn định một thư viện duy nhất. |
| [claude-api](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/claude-api/SKILL.md) | Không bắt buộc khi tư vấn/viết mã; cần để build/run/test/eval. Công cụ server code_execution là tùy chức năng API. | SDK Anthropic chính thức hoặc HTTP, runtime/compiler theo ngôn ngữ; gọi API cần mạng và credential phù hợp (API key, OAuth/CLI profile hoặc WIF/cloud credential). |
| [discernment-nudge](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/discernment-nudge/SKILL.md) | Không; quy trình văn bản thuần. | Không cần runtime bổ sung, kết nối hoặc API key. |
| [doc-coauthoring](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/doc-coauthoring/SKILL.md) | Không bắt buộc cho nội dung; ghi/sửa tệp, connector và subagent là tùy môi trường. | Nguồn bối cảnh do người dùng cung cấp; connector tài liệu/chat tùy chọn; fresh session/subagent cho reader test. |
| [docx](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/docx/SKILL.md) | Có cho tạo/chỉnh/render/xác thực tệp. | Node docx; Python/helper; pandoc; LibreOffice; Poppler pdftoppm; không yêu cầu API key riêng. |
| [frontend-design](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/frontend-design/SKILL.md) | Không bắt buộc để viết kế hoạch/mã; cần trình duyệt/runtime phù hợp để chạy và chụp kiểm tra UI. | Stack web theo dự án; khả năng sửa HTML/CSS/JS; screenshot nếu môi trường hỗ trợ; không API key mặc định. |
| [internal-comms](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/internal-comms/SKILL.md) | Không; văn bản là chính. | Đọc các mẫu examples/; dữ liệu do người dùng cung cấp; connector nếu cần lấy nguồn, không phải yêu cầu cứng. |
| [mcp-builder](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/mcp-builder/SKILL.md) | Có để build/run/test server; không bắt buộc nếu chỉ lập thiết kế. | TypeScript/Node hoặc Python, MCP SDK, Zod/Pydantic, MCP Inspector; API key/token chỉ khi dịch vụ tích hợp yêu cầu; có mạng khi gọi API/tải docs/packages. |
| [pdf](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/pdf/SKILL.md) | Có để thao tác tệp, OCR và render. | Python pypdf/pdfplumber/reportlab; Poppler/qpdf; OCR pytesseract/pdf2image và Tesseract; pdf-lib tùy thao tác; không API key mặc định. |
| [pptx](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/pptx/SKILL.md) | Có để tạo/chỉnh/render/xác thực tệp. | Node pptxgenjs; Python python-pptx/Pillow/defusedxml/lxml; LibreOffice; Poppler; react-icons/react/react-dom/sharp khi dùng icon. |
| [skill-creator](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/skill-creator/SKILL.md) | Không bắt buộc để viết SKILL.md; cần cho benchmark/viewer/đóng gói/tối ưu tự động. | Python, filesystem, subagent tùy bề mặt; Claude CLI/claude -p cho tối ưu mô tả; phiên/credential runtime, có thể phát sinh quota/chi phí. |
| [slack-gif-creator](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/slack-gif-creator/SKILL.md) | Có để tạo khung hình, ghép và tối ưu GIF. | Python Pillow/imageio/numpy; core.gif_builder, validators, easing; không cần Slack API để chỉ tạo tệp. |
| [theme-factory](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/theme-factory/SKILL.md) | Không bắt buộc để chọn/định nghĩa theme; cần renderer hoặc code khi chỉnh tệp tương ứng. | theme-showcase.pdf và các tệp themes/; công cụ xử lý loại artifact đích; không API key. |
| [web-artifacts-builder](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/web-artifacts-builder/SKILL.md) | Có cho init/build/bundle; trình duyệt JavaScript để chạy đầu ra. | Bash, Node 18+, React 18/TypeScript/Vite, Tailwind/shadcn/ui/Radix, Parcel/html-inline; mạng tải dependency; không API key mặc định. |
| [webapp-testing](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/webapp-testing/SKILL.md) | Có; chạy Python Playwright và có thể khởi động server dev. | Python, Playwright Chromium headless, helper with_server.py, server web cục bộ; không API key mặc định. |
| [xlsx](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/xlsx/SKILL.md) | Có để thao tác và tính lại file. | Python openpyxl/pandas/markitdown; LibreOffice và recalc.py; không API key mặc định. |

## Rủi ro và giới hạn rà soát

1. **Dependency và ghi/xóa tệp:** đã đọc trực tiếp [init-artifact.sh](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/web-artifacts-builder/scripts/init-artifact.sh) và [bundle-artifact.sh](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/web-artifacts-builder/scripts/bundle-artifact.sh). Script có cài pnpm toàn cục nếu thiếu, tải gói npm/pnpm chưa khóa đầy đủ phiên bản, giải nén tài nguyên và ghi cấu hình; bước bundle dọn `dist` và `bundle.html` theo thư mục hiện hành. Đây là thao tác chủ định có rủi ro quyền ghi và chuỗi phụ thuộc; chưa phát hiện từ hai file này bằng chứng gửi bí mật ra ngoài. Chưa kiểm tra tarball hoặc dependency bắc cầu.
2. **Mạng, credential, chi phí:** [claude-api](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/claude-api/SKILL.md) hướng dẫn gọi dịch vụ thật; [mcp-builder](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/mcp-builder/SKILL.md) tạo kết nối/tool theo API đích; [academy-guide](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/academy-guide/SKILL.md) tải catalog công khai. Phải phân biệt những kết nối được mô tả này với hành vi lấy cắp dữ liệu; phiếu không kết luận chỉ vì có API là mã đáng ngờ. Không đưa key vào Git, ví dụ hoặc log; dùng dữ liệu giả khi thử.
3. **Tác động ngoài ý muốn:** [webapp-testing](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/webapp-testing/SKILL.md) có browser automation có thể bấm vào ứng dụng thật; dùng staging/fixture. Chỉ dẫn chạy helper trước khi đọc mã trong skill không thay quy định QD-001 của dự án. [skill-creator](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/skill-creator/SKILL.md) có nhiều lượt eval và lưu prompt/đầu ra, nên rà dữ liệu và ngân sách trước khi chạy.
4. **Thương hiệu và nội dung:** [brand-guidelines](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/brand-guidelines/SKILL.md) là bộ nhận diện Anthropic; [algorithmic-art](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/algorithmic-art/SKILL.md) dùng template có nhận diện Anthropic và JavaScript từ CDN. Ứng dụng cho TTD phải thay logo/màu/font có chủ đích. Đây không phải bộ mẫu thương hiệu TTD có sẵn.
5. **Giấy phép và thành phần đi kèm:** tách `doc-coauthoring` khỏi kết luận Apache-2.0 của 18 skill còn lại. THIRD_PARTY_NOTICES có các giấy phép khác cho thành phần phụ thuộc; không gán toàn bộ dependency cùng giấy phép với SKILL.md. [A2][L1][L2][L3][L4]
6. **Giới hạn bằng chứng:** đã đọc đủ 19 SKILL.md, README, manifest, cây Git, ba nội dung giấy phép đại diện và hai script nêu trên; xem phần mở đầu THIRD_PARTY_NOTICES. Chưa audit hết helpers/assets/dependencies; chưa cài hoặc chạy. Do đó chưa xác nhận điều kiện an toàn toàn kho theo TC-001 và không tự duyệt skill.

## Nguồn kiểm chứng

Tất cả nguồn dưới đây được xem ngày **26/11/2026 (UTC+7)**. Các file GitHub khóa commit để tái kiểm tra; tài liệu nền tảng là trạng thái quan sát ngày xem.

- [A1 — README](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/README.md).
- [A2 — Git tree đầy đủ](https://api.github.com/repos/anthropics/skills/git/trees/d495c40fdd16cfe817a71aa05ecc1969ba98e925?recursive=1).
- [A3 — Marketplace manifest](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/.claude-plugin/marketplace.json).
- [A4 — Metadata commit](https://api.github.com/repos/anthropics/skills/git/commits/e4bb5d960d87126ff3b3a8af1a104b7db67560ba).
- [L1 — Apache-2.0, blob đại diện nhóm ví dụ](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/academy-guide/LICENSE.txt).
- [L2 — Apache-2.0, blob đại diện nhóm tài liệu](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/docx/LICENSE.txt).
- [L3 — Apache-2.0, frontend-design](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/frontend-design/LICENSE.txt).
- [L4 — THIRD_PARTY_NOTICES](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/THIRD_PARTY_NOTICES.md).
- [C1 — Anthropic: Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).
- [C2 — Anthropic: How to create custom skills](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills).
- [C3 — Anthropic: Extend Claude with skills](https://code.claude.com/docs/en/skills).
- [S0 — Agent Skills specification](https://agentskills.io/specification).
- [O1 — OpenAI: Build skills](https://learn.chatgpt.com/docs/build-skills).
- [O2 — OpenAI: Creating and editing GPTs](https://help.openai.com/en/articles/8554397-creating-and-editing-gpts).
- [O3 — OpenAI: Custom GPT retirement and migration FAQ](https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq).
- [G1 — Google: Use Gems in Gemini Apps](https://support.google.com/gemini/answer/15146780?hl=en).
- [G2 — Google: About the transition from Gems to skills](https://support.google.com/gemini/answer/18560919).
- [G3 — Google: Transfer skills from other platforms to Gemini Apps](https://support.google.com/gemini/answer/18977944?hl=en).
- [G4 — Google: Gemini CLI Agent Skills](https://geminicli.com/docs/cli/skills/).

## Người lập & ngày kiểm tra

ChatGPT — người thực thi nghiên cứu. Kiểm tra ngày **26/11/2026 (UTC+7)**. Không cài skill hoặc chạy script của kho nguồn; không gọi API trả phí trong nhiệm vụ.

## Đánh giá (Claude điền)

**Chưa đánh giá.** Dành cho Claude chấm theo TC-001 và quyết định trong T-006. Các điểm cần xem khi duyệt: ngoại lệ giấy phép `doc-coauthoring`, phạm vi audit còn thiếu, skill nào phù hợp nhu cầu thực tế và host nào sẽ dùng để thử.

[A1]: https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/README.md
[A2]: https://api.github.com/repos/anthropics/skills/git/trees/d495c40fdd16cfe817a71aa05ecc1969ba98e925?recursive=1
[A3]: https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/.claude-plugin/marketplace.json
[A4]: https://api.github.com/repos/anthropics/skills/git/commits/e4bb5d960d87126ff3b3a8af1a104b7db67560ba
[L1]: https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/academy-guide/LICENSE.txt
[L2]: https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/docx/LICENSE.txt
[L3]: https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/frontend-design/LICENSE.txt
[L4]: https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/THIRD_PARTY_NOTICES.md
[C1]: https://support.claude.com/en/articles/12512180-use-skills-in-claude
[C2]: https://support.claude.com/en/articles/12512198-how-to-create-custom-skills
[C3]: https://code.claude.com/docs/en/skills
[S0]: https://agentskills.io/specification
[O1]: https://learn.chatgpt.com/docs/build-skills
[O2]: https://help.openai.com/en/articles/8554397-creating-and-editing-gpts
[O3]: https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq
[G1]: https://support.google.com/gemini/answer/15146780?hl=en
[G2]: https://support.google.com/gemini/answer/18560919
[G3]: https://support.google.com/gemini/answer/18977944?hl=en
[G4]: https://geminicli.com/docs/cli/skills/
