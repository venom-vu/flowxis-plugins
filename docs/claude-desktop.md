# Cài Flowxis trong Claude Desktop hoặc Cowork

Sẽ có file `.plugin` ở GitHub Release của repo này (https://github.com/venom-vu/flowxis-plugins/releases). Bản đầu tiên chưa phát hành.

Khi đã có file:

1. Tải `flowxis-<phiên bản>.plugin` từ trang Release mới nhất. Chỉ dùng file từ trang Release của repo này.
2. Trong Claude, mở **Customize → Plugins → Add → Upload plugin**, chọn file vừa tải. Kiểm tên plugin là `flowxis`.
3. Mở **Customize → Connectors → flowxis**, bấm **Connect**, đăng nhập Flowxis và bấm **Cho phép**.
4. Mở cuộc trò chuyện mới và hỏi "Liệt kê phim Flowxis của tôi". Không render gì chỉ để thử cài đặt.

## Trong lúc chưa có file `.plugin`

Thêm custom connector bằng URL `https://api.flowxis.app/mcp` (phần Connectors), bấm Connect, đăng nhập Flowxis và bấm **Cho phép**. Cách này có đủ tool Film Studio; máy chủ gửi kèm quy tắc báo giá và xin duyệt, chỉ thiếu skill hướng dẫn phỏng vấn chi tiết.

Thu hồi quyền bất cứ lúc nào ở https://flowxis.app/connect.
