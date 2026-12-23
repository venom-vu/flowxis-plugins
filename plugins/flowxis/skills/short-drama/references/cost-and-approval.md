# Báo giá và xin duyệt

Điều người dùng nói trong cuộc trò chuyện thắng mặc định ở đây, kể cả hạn mức họ đã đặt ("tối đa 500 credit"). Không có trần chi tiêu tự động phía server: chính bạn phải giữ đúng phạm vi đã được duyệt.

## Chỉ hai tool tiêu credit

| Tool | Giá lấy ở đâu |
|---|---|
| `render_scene` | `price_credits` của `preview_scene_render(scene_id)` cho đúng cảnh đó; tổng cả tập là `render_estimate.total_price_credits` của `get_episode(episode_id)` (chỉ cộng cảnh có `included_in_total=true`) |
| `generate_character_image` | `prices` của `get_film(film_id)`: `character_image_from_prompt.banana_image`, `character_image_from_prompt.gpt_image`, `character_image_from_upload` |

Mọi tool khác (đọc, nhập phim, sửa kịch bản, khóa ảnh, tải ảnh lên) miễn phí. Giá do server tính và có thể đổi: không tự nhân số giây, không dùng giá nhớ từ trước. Tool chưa trả giá thì nói "chưa có giá" và lấy giá trước khi hỏi.

## Trước lần tiêu credit đầu tiên

1. Lấy giá cho đúng phạm vi người dùng muốn (một cảnh, vài cảnh, cả tập, hay ảnh cho từng nhân vật).
2. `get_balance()`: so `balance_credits` với tổng. `held_credits` là credit đang bị giữ cho tác vụ đang chạy.
3. Cảnh có `render_blocked_reason` (chưa khóa ảnh, quá nhiều nhân vật, nội dung quá dài...) không nằm trong tổng: nói cảnh nào và vì sao, sửa trước nếu người dùng muốn.

## Xin đồng ý một lần

- Gửi một đoạn ngắn: phạm vi, số cảnh, tổng số giây, tổng credit, số dư hiện có. Ví dụ: "Render cảnh 1 (12 giây): 216 credit. Bạn đang có 1.500 credit. Mình render nhé?"
- Hỏi MỘT lần cho cả phạm vi đó; không hỏi lại từng cảnh trong phạm vi đã duyệt. Vượt tổng đã duyệt (giá đổi, thêm cảnh) thì hỏi lại.
- Chỉ coi là đồng ý khi người dùng nói rõ có cho đúng phạm vi và giá vừa báo. Chọn phương án trong form, gõ "ok" ở bảng nháp, hay "chốt" ý tưởng KHÔNG phải là đồng ý tiêu credit.
- "Cứ làm đi", "render hết đi" chỉ có hiệu lực trong phạm vi và giá đã báo ngay trước đó.
- Lời duyệt chỉ có hiệu lực trong cuộc trò chuyện này. Ở cuộc trò chuyện mới (skill continue-film), báo giá và xin duyệt lại dù người dùng từng đồng ý trước đó.
- Lần đầu với một phim, gợi ý render một cảnh để thử chất lượng trước khi render cả tập.
- Ảnh nhân vật: người dùng chọn model; báo giá mỗi lần tạo, nhân với số nhân vật nếu hỏi cho cả phim một lần.

## Trong khi làm

Mỗi cảnh render mất vài phút tới khoảng 20 phút, và bạn không ngồi chờ được. Phạm vi nhiều cảnh vì thế đi qua nhiều lượt:

1. Gọi `render_scene` cho MỘT cảnh, báo người dùng đã bắt đầu (cảnh nào, `charged_credits`, còn bao nhiêu cảnh trong phạm vi đã duyệt), rồi **dừng lượt**. Nói họ quay lại sau vài phút hoặc hỏi "cảnh xong chưa". Không gọi `get_episode` hay `get_task` dồn dập để chờ.
2. Khi người dùng quay lại hoặc hỏi, đọc `get_episode(episode_id)`. Cảnh trước còn `rendering` thì nói vậy và dừng lượt, không bắt đầu cảnh kế.
3. Cảnh trước đã xong (`review`) hoặc lỗi (`failed`, đã hoàn): báo kết quả, rồi với cảnh kế trong phạm vi đã duyệt gọi lại `preview_scene_render(scene_id)`. Giá bằng đúng giá đã báo và tổng chưa vượt thì `render_scene` mà không hỏi lại; giá khác thì báo giá mới và xin đồng ý lại. Rồi lại dừng lượt như bước 1.
4. Luôn chỉ một cảnh đang render, kể cả khi `get_balance()` cho `max_active_tasks` lớn hơn 1. Không render song song nhiều cảnh trong cùng phạm vi.

- `PRICE_CHANGED`: dừng, báo giá mới, xin đồng ý lại.
- `TASK_LIMIT`: còn tác vụ khác đang chạy; nói người dùng và dừng lượt, không đổi phạm vi.

## Thiếu credit

Nói MỘT lần: cần bao nhiêu, đang có bao nhiêu, thiếu bao nhiêu, rồi đề xuất phạm vi nhỏ hơn vừa số dư (ví dụ chỉ cảnh 1). Không tự thu nhỏ yêu cầu mà không nói. **Không gửi link trang nạp tiền, không nhắc gói, không gợi ý nâng hạng.**

## Lỗi

- Cảnh hay ảnh lỗi được hoàn 100% tự động (`get_task` có `refunded=true`). Báo là lỗi, kèm `reason_code` nếu có.
- Không thử lại khi chưa hỏi. Muốn thử lại thì báo giá lại và xin đồng ý như lần đầu.
- Kết quả không chắc (mất phản hồi giữa chừng): đọc lại bằng `get_episode` hoặc `get_task` trước, không gọi `render_scene` lần nữa để "thử".

## Sau khi xong

Báo số credit thực trừ, không phải số dự kiến: `charged_credits` của `render_scene` hay `generate_character_image`, hoặc `credit_cost` của `get_task`. Cảnh lỗi ghi là đã hoàn. Muốn báo số dư mới thì đọc lại `get_balance()`; không đoán.
