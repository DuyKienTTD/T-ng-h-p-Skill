# T-009 — Cài agent-desktop và nối vào Claude Desktop (MCP) trên máy Windows

Liên quan: [KH-002](../01-ke-hoach/KH-002-ma-tran-task.md) · [CV-001](../00-dieu-phoi/CV-001-agents.md) · [MAU-002](../05-mau/MAU-002-bao-cao.md)

- Giao: **Codex** (chạy CLI trên máy Windows `laptop-t23lipt0` của chủ dự án) · Kiểm tra cuối: Claude
- Mục đích: Claude trong ứng dụng Claude Desktop dùng được agent-desktop (Vercel Labs) để đọc và thao tác ứng dụng trên máy qua cây trợ năng (UI Automation), phục vụ vận hành các dự án.
- Nguồn: https://github.com/vercel-labs/agent-desktop (README, mục "Running agent-desktop as an MCP server").

## Phạm vi
Làm: cài agent-desktop, thêm khối MCP vào cấu hình Claude Desktop, kiểm tra, báo cáo.
**Không làm:** sửa hay xóa các MCP server khác đã có; khởi động lại hoặc tắt Claude Desktop (chủ dự án tự làm); cài thêm skill vào Codex/Gemini/Copilot; chạy `agent-desktop click/type` hay bất kỳ thao tác nào lên ứng dụng khác.

## Các bước
0. **Nhận việc:** trong `01-ke-hoach/KH-002-ma-tran-task.md`, đổi trạng thái dòng T-009 thành `Đang làm`, commit `[T-009] Nhận việc`. Không sửa dòng nào khác.
1. **Kiểm tra môi trường** (PowerShell):
   - `node -v` (cần Node 18 trở lên) và `npm -v`. Thiếu thì dừng, báo "Bị chặn: cần cài Node.js LTS".
   - `[System.Environment]::OSVersion.Version` (cần Windows 10 bản 1809 trở lên).
2. **Cài đặt:** `npm install -g agent-desktop`, rồi chạy `agent-desktop status` và `agent-desktop --version`. Ghi lại toàn bộ kết quả.
3. **Lấy đường dẫn tuyệt đối** của lệnh: `(Get-Command agent-desktop).Source`. Thường là `C:\Users\<user>\AppData\Roaming\npm\agent-desktop.cmd`.
4. **Tìm file cấu hình Claude Desktop**, theo thứ tự:
   - **Đã xác định trên máy này (29/11):** `C:\Users\thanh\AppData\Local\Claude-Data\claude_pzs8sxrjxfjjc\claude_desktop_config.json` (file đã có nội dung, ~6 KB — bắt buộc gộp, không ghi đè).
   - `%APPDATA%\Claude\claude_desktop_config.json`
   - Nếu Claude cài từ Microsoft Store: `%LOCALAPPDATA%\Packages\Claude_*\LocalCache\Roaming\Claude\claude_desktop_config.json`
   - Không thấy file nào: **không tự tạo thư mục**. Dừng và nhờ chủ dự án mở Claude Desktop → Settings → Developer → **Edit Config** (nút này tạo file và mở đúng thư mục ứng dụng đang đọc), rồi dùng đường dẫn chủ dự án báo lại.
5. **Sao lưu** trước khi sửa: chép file thành `claude_desktop_config.backup-YYYYMMDD-HHmm.json` cùng thư mục.
6. **Gộp cấu hình (không ghi đè):** đọc JSON, giữ nguyên mọi khóa đang có, chỉ thêm hoặc cập nhật `mcpServers."agent-desktop"`:
   ```json
   "agent-desktop": {
     "command": "cmd",
     "args": ["/c", "<đường dẫn tuyệt đối từ bước 3>", "mcp"]
   }
   ```
   Ghi lại file dạng UTF-8 **không BOM**. Sau khi ghi, đọc lại và parse JSON để chắc chắn hợp lệ (`Get-Content ... -Raw | ConvertFrom-Json`). Lỗi thì khôi phục từ bản sao lưu.
7. **Thử server độc lập:** chạy `agent-desktop mcp` khoảng 5 giây, xác nhận tiến trình khởi động không báo lỗi, rồi dừng (Ctrl+C / `Stop-Process`). Không gửi lệnh thao tác nào.
8. **Báo cáo** theo MAU-002, ghi vào `02-tasks/T-009-bao-cao.md` và commit lên kho. Nội dung gồm: phiên bản Node, agent-desktop; kết quả `status`; đường dẫn file cấu hình đã sửa và bản sao lưu; khối JSON cuối cùng (chỉ khối `agent-desktop`); lỗi nếu có. Cuối báo cáo nhắc chủ dự án: **thoát hẳn Claude Desktop (kể cả biểu tượng ở khay hệ thống) rồi mở lại.**

## Xong khi
- `agent-desktop status` chạy được và không báo lỗi quyền.
- File cấu hình là JSON hợp lệ, có khối `agent-desktop`, các server cũ còn nguyên, có bản sao lưu.
- Dòng T-009 trong KH-002 đúng trạng thái và có file báo cáo T-009-bao-cao.md trên GitHub.
- Sau khi chủ dự án mở lại Claude Desktop, **Claude xác nhận** agent-desktop hiện trạng thái đang chạy và gọi thử được `desktop_snapshot` lên một ứng dụng vô hại (ví dụ Notepad). Đến bước này mới chuyển trạng thái sang Xong.

## Xử lý sự cố thường gặp
- Claude báo server lỗi hoặc không khởi động: thử đổi sang `"command": "<đường dẫn tuyệt đối>.cmd", "args": ["mcp"]`; ghi cả hai cách đã thử vào báo cáo.
- `npm install -g` lỗi quyền: không chạy PowerShell với quyền Admin; báo "Bị chặn" để chủ dự án quyết định.
