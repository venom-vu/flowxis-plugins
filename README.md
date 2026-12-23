# Flowxis

Plugin chính thức của [Flowxis](https://flowxis.app) cho Codex, Claude và các ứng dụng AI hỗ trợ MCP. Plugin mở **Flowxis Film Studio** ngay trong cuộc trò chuyện: AI cùng bạn lên ý tưởng phim ngắn dọc nhiều tập, viết kịch bản từng tập, tạo và khóa ảnh nhân vật, báo giá rồi render từng cảnh bằng credit Flowxis khi bạn đồng ý.

- Tên hiển thị **Flowxis**, mã plugin và máy chủ MCP `flowxis`.
- Máy chủ MCP: `https://api.flowxis.app/mcp` (Streamable HTTP, đăng nhập OAuth). Không cần khóa API.
- Phiên bản: 0.1.0.

## Cài theo nền tảng

| Nền tảng | Cách cài | Hướng dẫn |
|---|---|---|
| Codex | `codex plugin marketplace add https://github.com/venom-vu/flowxis-plugins --ref main`, `codex plugin add flowxis@flowxis`, `codex mcp login flowxis` | [docs/codex.md](docs/codex.md) |
| Claude Code | `claude plugin marketplace add https://github.com/venom-vu/flowxis-plugins --scope user --sparse .claude-plugin plugins`, `claude plugin install flowxis@flowxis --scope user`, rồi `/mcp` để đăng nhập | [docs/claude.md](docs/claude.md) |
| Claude Desktop, Cowork | Tải file `.plugin` ở GitHub Release (sắp có) hoặc thêm custom connector bằng URL | [docs/claude-desktop.md](docs/claude-desktop.md) |
| claude.ai | Thêm custom connector bằng URL `https://api.flowxis.app/mcp` | [docs/claude.md](docs/claude.md) |
| ChatGPT | Custom connector ở chế độ nhà phát triển | [docs/chatgpt.md](docs/chatgpt.md) |

### Cài Codex bằng một câu lệnh

Dán vào Codex:

```text
Đọc https://raw.githubusercontent.com/venom-vu/flowxis-plugins/main/docs/codex.md và làm theo để cài plugin Flowxis. Chờ tôi đăng nhập và bấm Cho phép trên trình duyệt. Xong thì nhắc tôi khởi động lại Codex và thử trong tác vụ mới; không làm việc tốn credit.
```

Codex không tự khởi động lại được: sau khi cài và đăng nhập, bạn khởi động lại Codex, mở tác vụ mới rồi hỏi "Liệt kê phim Flowxis của tôi".

### Dùng máy chủ MCP khác

Plugin luôn trỏ tới `https://api.flowxis.app/mcp`. Muốn dùng một máy chủ Flowxis khác (ví dụ bản thử nghiệm), thêm một máy chủ MCP riêng bằng URL của nó trong ứng dụng AI, ví dụ `claude mcp add --transport http flowxis-dev <URL>`. Skill chỉ dựa vào tên tool nên dùng được với cả hai.

## Có gì trong plugin

- Skill `short-drama`: phỏng vấn theo form từng giai đoạn (thể loại, nhân vật, quan hệ, dàn ý tập), viết gói nhập Studio, tạo phim, khóa ảnh nhân vật, viết kịch bản tập theo cảnh, báo giá, render và duyệt.
- Skill `continue-film`: mở lại phim đã có, xem cảnh render xong chưa, duyệt, viết tiếp tập sau trong cuộc trò chuyện mới mà không phỏng vấn lại.
- Máy chủ MCP `flowxis` với các tool Film Studio (đọc phim và tập, nhập phim, sửa kịch bản và cảnh, ảnh nhân vật, báo giá, render, duyệt, số dư).

## Credit và quyền

- Chỉ render cảnh và tạo ảnh nhân vật tiêu credit. AI luôn báo giá và hỏi một lần cho đúng phạm vi trước khi tiêu; cảnh lỗi được hoàn 100%.
- Khi kết nối, bạn cấp bốn quyền: `studio:read`, `studio:write`, `credits:spend`, `account:read`. Xem và thu hồi ở https://flowxis.app/connect.
- Mọi nhân vật phải là người trưởng thành từ 18 tuổi. Không dùng hình ảnh người thật khi không có quyền.
- [Điều khoản](https://flowxis.app/terms) · [Quyền riêng tư](https://flowxis.app/privacy)

## English summary

Official Flowxis plugin for Codex, Claude and other MCP clients. It brings **Flowxis Film Studio** into the chat: plan a multi-episode vertical short drama through short forms, write episode scripts, create and lock character images, quote the price in Flowxis credits, and render scenes only after you approve. The MCP server is `https://api.flowxis.app/mcp` (Streamable HTTP with OAuth, no API key).

| Platform | Install |
|---|---|
| Codex | `codex plugin marketplace add https://github.com/venom-vu/flowxis-plugins --ref main`, then `codex plugin add flowxis@flowxis` and `codex mcp login flowxis` ([docs/codex.md](docs/codex.md)) |
| Claude Code | `claude plugin marketplace add https://github.com/venom-vu/flowxis-plugins --scope user --sparse .claude-plugin plugins`, then `claude plugin install flowxis@flowxis --scope user` and sign in with `/mcp` ([docs/claude.md](docs/claude.md)) |
| Claude Desktop, Cowork | `.plugin` file from GitHub Releases (coming soon) or a custom connector by URL ([docs/claude-desktop.md](docs/claude-desktop.md)) |
| claude.ai, ChatGPT | Custom connector with `https://api.flowxis.app/mcp` ([docs/claude.md](docs/claude.md), [docs/chatgpt.md](docs/chatgpt.md)) |

Rendering and character images spend credits; the skills always quote and ask first, and failed renders are refunded in full. The skills are written in Vietnamese and answer in the user's language. Licensed under MIT.
