# Dùng Flowxis trong ChatGPT

Flowxis chưa có trong thư mục ứng dụng của ChatGPT. Hiện dùng được bằng custom connector ở chế độ nhà phát triển (developer mode), nếu tài khoản ChatGPT của bạn có tính năng này.

1. Trong ChatGPT, mở **Settings → Apps & Connectors → Advanced settings** và bật **Developer mode**.
2. Tạo connector mới:
   - Tên: `Flowxis`
   - URL máy chủ MCP: `https://api.flowxis.app/mcp`
   - Xác thực: OAuth
3. Bấm Connect, đăng nhập Flowxis và bấm **Cho phép**.
4. Mở cuộc trò chuyện mới, bật connector Flowxis và hỏi "Liệt kê phim Flowxis của tôi".

Giao diện ChatGPT đổi thường xuyên; nếu tên mục khác ở trên, làm theo hướng dẫn hiện hành của OpenAI về custom connector.

Lưu ý:
- ChatGPT không tải được ảnh đính kèm lên Flowxis. Ảnh nhân vật làm bằng cách tạo từ prompt ngay trong chat, hoặc tải lên và khóa trên trang Flowxis qua link ChatGPT đưa.
- Render cảnh tiêu credit Flowxis. ChatGPT sẽ báo giá và hỏi trước; ChatGPT cũng có thể hỏi xác nhận trước mỗi lần gọi tool tiêu credit.
- Thu hồi quyền bất cứ lúc nào ở https://flowxis.app/connect.
