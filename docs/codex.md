# Cài Flowxis trong Codex

Tài liệu này viết cho Codex (agent) đọc và tự làm. Người dùng chỉ phải làm hai việc: đăng nhập Flowxis và bấm **Cho phép** trên trình duyệt, rồi khởi động lại Codex khi cài xong.

## Codex làm

Chạy lần lượt, dừng ở lệnh đầu tiên báo lỗi:

```bash
codex plugin marketplace add https://github.com/venom-vu/flowxis-plugins --ref main
codex plugin add flowxis@flowxis
codex mcp login flowxis
```

- Lệnh 1 thêm marketplace `flowxis` từ repo GitHub. Đã có rồi thì chạy `codex plugin marketplace upgrade flowxis` thay cho lệnh 1.
- Lệnh 2 cài plugin `flowxis` (skill `short-drama`, `continue-film` và MCP server `flowxis` tại `https://api.flowxis.app/mcp`).
- Lệnh 3 mở trình duyệt để đăng nhập OAuth. Không có trình duyệt thì thêm `--no-browser`, đưa người dùng URL được in ra và dán lại URL callback họ gửi.
- Kiểm: `codex plugin list --marketplace flowxis` thấy `flowxis`; `codex mcp list` thấy `flowxis`.

Không sửa `~/.codex/config.toml` bằng tay, không thêm token hay khóa API: plugin đã khai báo sẵn URL, `oauth_resource` và scope (`studio:read`, `studio:write`, `credits:spend`, `account:read`).

## Người dùng làm

Khi lệnh 3 mở trình duyệt, nói người dùng:

1. Đăng nhập tài khoản Flowxis (chưa có thì đăng ký ở https://flowxis.app).
2. Xem quyền ứng dụng xin, kiểm địa chỉ chuyển hướng là máy của họ, rồi bấm **Cho phép**. Quyền `credits:spend` cho phép render cảnh bằng credit; skill luôn báo giá và hỏi trước khi tiêu.

## Sau khi cài

Codex chỉ nạp skill và MCP mới khi khởi động lại, ở tác vụ mới. Bạn (agent) không tự khởi động lại Codex hay mở tác vụ mới được; việc đó là của người dùng.

- Khi lệnh 3 xong và hai lệnh kiểm ở trên đạt, báo người dùng: "Đã cài plugin Flowxis và đăng nhập. Hãy khởi động lại Codex, mở tác vụ mới rồi hỏi: Liệt kê phim Flowxis của tôi." Dừng ở đó. Không nói là đã cài xong hoàn toàn, không thử gọi tool Flowxis trong tác vụ hiện tại.
- Ở tác vụ mới, câu đó gọi `list_films`: chỉ đọc, miễn phí. Gọi được là cài xong. Không render gì chỉ để thử cài đặt.
- Thu hồi quyền bất cứ lúc nào ở https://flowxis.app/connect.

## Khi lỗi

| Lỗi | Làm gì |
|---|---|
| `codex: command not found`, hoặc không có lệnh `plugin` | Báo người dùng cập nhật Codex CLI rồi chạy lại |
| `codex mcp login` báo 404 hoặc không tìm thấy máy chủ OAuth | Máy chủ MCP Flowxis chưa bật; dừng và báo đúng thông báo lỗi |
| Trình duyệt báo `MCP_NOT_ENABLED_FOR_ACCOUNT` | Tài khoản chưa được mở MCP; báo người dùng liên hệ Flowxis |
| Tool trả `MCP_SCOPE_MISSING` | Chạy lại `codex mcp login flowxis` và bấm Cho phép đủ quyền |
