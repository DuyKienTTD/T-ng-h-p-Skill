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
