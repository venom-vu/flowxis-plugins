# Thử plugin với máy chủ Flowxis chạy trên máy

Dành cho người phát triển Flowxis. Nguồn của repo này nằm ở thư mục `plugin/` trong monorepo Flowxis; sửa ở đó rồi phát hành sang repo công khai (mục "Phát hành"). Plugin công khai luôn trỏ tới `https://api.flowxis.app/mcp`; khi thử cục bộ, thêm một máy chủ MCP riêng tên `flowxis-local` trỏ tới `http://localhost:8000/mcp`. Skill chỉ dựa vào tên tool (`list_films`, `render_scene`...), nên dùng được với cả hai máy chủ.

## 1. Chạy API và web

Trong monorepo, `apps/api/.env`:

```dotenv
PORT=8000
FRONTEND_URL=http://localhost:3000
MCP_OAUTH_ENABLED=true
OAUTH_ISSUER=http://localhost:8000
OAUTH_COOKIE_KEYS=<khóa 1>,<khóa 2>   # mỗi khóa >= 32 ký tự: openssl rand -base64 48
MCP_ALLOWED_USER_IDS=                 # rỗng = mọi tài khoản
```

`apps/web/.env`: `NUXT_PUBLIC_API_BASE_URL=http://localhost:8000`. Không trộn `localhost` với `127.0.0.1` giữa web và API (cookie đăng nhập không đi qua).

```bash
pnpm install --frozen-lockfile
pnpm --filter @flowxis/api run build && pnpm --filter @flowxis/api run start
pnpm --filter @flowxis/web run dev
curl -si -X POST http://localhost:8000/mcp | grep -i '^www-authenticate'   # mong đợi 401 kèm WWW-Authenticate
```

Chi tiết biến môi trường và lỗi hay gặp ở `docs/mcp/DEV.md` của monorepo.

## 2. Claude Code

```bash
claude mcp add --transport http flowxis-local http://localhost:8000/mcp
claude --plugin-dir ./plugin/plugins/flowxis
```

Trong phiên đó gõ `/mcp`, đăng nhập `flowxis-local` (trình duyệt mở `http://localhost:3000/connect/authorize`, bấm **Cho phép**). Máy chủ `flowxis` của plugin trỏ production; khi production chưa bật MCP thì tắt nó trong `/mcp` để khỏi báo lỗi. Gỡ: `claude mcp remove flowxis-local`.

Thử marketplace từ thư mục cục bộ: `claude plugin marketplace add ./plugin` rồi `claude plugin install flowxis@flowxis`.

## 3. Codex

Thêm vào `~/.codex/config.toml`:

```toml
[mcp_servers.flowxis-local]
url = "http://localhost:8000/mcp"
oauth_resource = "http://localhost:8000/mcp"
scopes = ["studio:read", "studio:write", "credits:spend", "account:read"]
```

```bash
codex mcp login flowxis-local
codex mcp list
codex plugin marketplace add ./plugin     # skill từ thư mục cục bộ
codex plugin add flowxis@flowxis
```

Khởi động lại Codex và mở tác vụ mới. Tên khóa cấu hình của Codex có thể đổi giữa các bản; lệnh lỗi thì kiểm `codex mcp --help`.

## 4. Kiểm trước khi phát hành

Từ gốc monorepo:

```bash
pnpm run plugin:check                         # JSON, phiên bản, URL MCP, tên tool và tham số trong skill, giới hạn Studio
claude plugin validate plugin/plugins/flowxis
claude plugin validate plugin
```

`plugin:check` đọc tên tool và tham số từ `apps/api/src/modules/mcp/mcp-tools.service.ts` và giới hạn từ `packages/contracts/src/studio.ts`. Đổi tool hay giới hạn ở đó thì sửa skill cho khớp. Khi tăng phiên bản, sửa đồng thời `.codex-plugin/plugin.json` và `.claude-plugin/plugin.json`.

## 5. Phát hành

```bash
pnpm run plugin:release -- --remote https://github.com/venom-vu/flowxis-plugins.git          # chỉ in các bước (dry-run)
pnpm run plugin:release -- --remote https://github.com/venom-vu/flowxis-plugins.git --push   # tách plugin/ và đẩy lên nhánh main
```

Script chạy `git subtree split --prefix plugin` trên commit hiện tại và chỉ đẩy khi có `--push`. Repo công khai phải được tạo trước và người phát hành cần quyền ghi.
