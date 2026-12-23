# Cài Flowxis trong Claude

Chọn hướng dẫn theo ứng dụng Claude bạn đang dùng.

## Claude Code (terminal)

```bash
claude plugin marketplace add https://github.com/venom-vu/flowxis-plugins --scope user --sparse .claude-plugin plugins
claude plugin install flowxis@flowxis --scope user
```

1. Chạy `claude plugin list`, kiểm `flowxis@flowxis` đã bật.
2. Mở Claude Code, gõ `/mcp`, chọn `flowxis`, chọn đăng nhập. Trình duyệt mở trang Flowxis: đăng nhập rồi bấm **Cho phép**.
3. Mở phiên mới và thử một yêu cầu miễn phí: "Liệt kê phim Flowxis của tôi".

Cập nhật: `claude plugin marketplace update flowxis` rồi `claude plugin update flowxis@flowxis`.

## Claude Desktop hoặc Cowork

Theo [claude-desktop.md](claude-desktop.md). Ứng dụng Desktop không chạy được các lệnh trên.

## claude.ai trên web

Thêm custom connector bằng URL `https://api.flowxis.app/mcp` (phần Connectors trong cài đặt), bấm Connect, đăng nhập Flowxis và bấm **Cho phép**. Connector thêm bằng URL không mang skill, nhưng máy chủ vẫn gửi kèm quy tắc báo giá và xin duyệt cho Claude. Ảnh nhân vật làm bằng cách tạo từ prompt, hoặc tải lên và khóa trên trang Flowxis qua link Claude đưa.

Thu hồi quyền bất cứ lúc nào ở https://flowxis.app/connect.
