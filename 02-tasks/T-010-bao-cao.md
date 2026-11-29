# T-010 · Báo cáo thực thi

[T-010] Chờ Claude xác nhận
- Kết quả: Cài hai skill người dùng cho Codex trên LAPTOP-T23LIPT0. App-server Codex mới khởi tạo một phiên tạm và skills/list xác nhận cả hai skill được bật.
- Chưa làm được: Claude chưa kiểm tra cuối.
- Cần Claude quyết định: xác nhận báo cáo và chuyển KH-002 sang Xong nếu đạt.

## Cài đặt và kiểm tra

- Dùng script skill-installer của Codex để cài trực tiếp từ commit e3d65c2 đã được nêu trong đặc tả, thay cho npx skills add.
- Lệnh: python install-skill-from-github.py --repo vercel-labs/agent-desktop --ref e3d65c2 --path skills/agent-desktop skills/agent-desktop-windows
- Vị trí: %USERPROFILE%\.codex\skills\agent-desktop và %USERPROFILE%\.codex\skills\agent-desktop-windows.
- Kiểm tra chỉ đọc trên máy bằng CLI: agent-desktop status báo ok và accessibility=granted.
- Lệnh snapshot: agent-desktop snapshot --app Notepad --window-id <cửa sổ thử> -i. Kết quả 25 phần tử có ref. Đã giới hạn vào cửa sổ Notepad mới mở cho ca thử; không click/type.

## Claude xác nhận cuối (29/11/2026)
[T-010] **Xong**
- Đã đọc báo cáo và diff: chỉ đổi KH-002 và thêm báo cáo, đúng phạm vi.
- Cách cài khác spec (skill-installer của Codex thay `npx skills add`) được chấp nhận: cài cố định từ commit e3d65c2 mà Claude đã đọc, nên đúng nội dung đã duyệt.
- Kiểm tra chỉ đọc đạt (status granted, snapshot 25 phần tử, giới hạn vào cửa sổ thử, không ghi tên tab). Claude không truy cập được `~\.codex` để tự xem thư mục skill; xác nhận dựa trên kết quả `skills/list` Codex báo.
