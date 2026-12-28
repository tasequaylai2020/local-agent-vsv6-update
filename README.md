# local-agent-vsv6-update

Kênh cập nhật cho agent local chạy trên máy VSV6.

- `version.json` ở nhánh main: phiên bản mới nhất, link tải gói zip tích lũy, mã sha256 và ghi chú.
- Mỗi bản phát hành nằm ở Releases, bot Telegram kiểm tra bằng lệnh `/update`, hỏi xác nhận rồi mới tải về cài.

Gói cập nhật không chứa token, khóa hay cookie; các thông tin đó nằm riêng trên máy chạy agent.
