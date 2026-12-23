# Giới hạn của Film Studio

"Trần Studio" là giới hạn server kiểm (vượt thì `import_film`, `submit_episode_script` hay `update_*` báo lỗi). "Mức skill dùng" là mức thấp hơn mà các khuôn trong skill nhắm tới để không bao giờ chạm trần; "-" nghĩa là không đặt mức riêng. Số ký tự đếm cả dấu cách.

## Văn bản

| Mục | Trần Studio | Hằng số | Mức skill dùng |
|---|---|---|---|
| Tên phim | 120 | `STUDIO_PROJECT_NAME_MAX_LENGTH` | 100 |
| Phong cách (tiếng Anh) | 500 | `STUDIO_STYLE_MAX_LENGTH` | 200 |
| Ràng buộc render | 1.000 | `STUDIO_CONSTRAINTS_MAX_LENGTH` | - |
| Tên nhân vật | 60 | `STUDIO_CHARACTER_NAME_MAX_LENGTH` | 40 |
| Ngoại hình (tiếng Anh) | 1.000 | `STUDIO_CHARACTER_DESCRIPTION_MAX_LENGTH` | 600 |
| Tính cách | 1.000 | `STUDIO_CHARACTER_PERSONALITY_MAX_LENGTH` | 600 |
| Giọng nói (tiếng Anh) | 300 | `STUDIO_CHARACTER_VOICE_MAX_LENGTH` | 300 |
| Nhãn quan hệ | 60 | `STUDIO_RELATIONSHIP_LABEL_MAX_LENGTH` | 40 |
| Trạng thái quan hệ | 1.000 | `STUDIO_RELATIONSHIP_NOTE_MAX_LENGTH` | 400 |
| Tiêu đề tập | 200 | `STUDIO_EPISODE_TITLE_MAX_LENGTH` | 100 |
| Kế hoạch một tập | 3.000 | `STUDIO_EPISODE_PLAN_MAX_LENGTH` | 1.500 |
| Cả văn bản gửi `import_film` | 60.000 | `STUDIO_IMPORT_MAX_LENGTH` | - |
| Kịch bản một tập (`script_text`) | 60.000 | `STUDIO_SCRIPT_MAX_LENGTH` | - |
| Tiêu đề cảnh | 200 | `STUDIO_SCENE_TITLE_MAX_LENGTH` | - |
| Nội dung một cảnh (mọi dòng dưới tiêu đề cảnh) | 16.000 | `STUDIO_VIDEO_PROMPT_MAX_LENGTH` | 12.000 |
| Prompt ảnh nhân vật (`generate_character_image`) | 4.000 | `STUDIO_CHARACTER_IMAGE_PROMPT_MAX_LENGTH` | 4.000 |

## Số lượng

| Mục | Trần Studio | Hằng số | Mức skill dùng |
|---|---|---|---|
| Nhân vật mỗi lần `import_film` | 8 | `STUDIO_IMPORT_MAX_CHARACTERS` | 5 |
| Tập mỗi lần `import_film` | 30 | `STUDIO_IMPORT_MAX_EPISODES` | 8 |
| Cảnh mỗi tập | 100 | `STUDIO_MAX_SCENES_PER_EPISODE` | - |
| Ảnh tham chiếu mỗi cảnh (nhân vật cộng ảnh bối cảnh) | 6 | `STUDIO_MAX_REFERENCES` | 3 nhân vật |

## Thời lượng và giá

| Mục | Trần Studio | Hằng số | Mức skill dùng |
|---|---|---|---|
| Số giây ít nhất của một cảnh | 10 | `STUDIO_VIDEO_MIN_SECONDS` | 10 |
| Số giây nhiều nhất của một cảnh | 25 | `STUDIO_VIDEO_MAX_SECONDS` | 25 (ưu tiên 10–15) |
| Số giây ít nhất của một tập | 10 | `STUDIO_EPISODE_MIN_SECONDS` | - |
| Số giây nhiều nhất của một tập | 90 | `STUDIO_EPISODE_MAX_SECONDS` | 90 |
| Giá render mặc định (credit mỗi giây) | 18 | `STUDIO_CREDITS_PER_SECOND` | - |

Cảnh nên dài 10 đến 15 giây; 16 đến 25 giây chỉ dùng khi thật cần (cảnh cảm xúc, một đoạn đối thoại liền ở cùng nơi), như [episode-script.md](episode-script.md). Giá thật luôn lấy từ tool vì server có thể chỉnh; con số 18 chỉ để ước lượng sơ bộ khi lên kế hoạch.

Khung hình của phim: `1:1`, `2:3`, `3:2`, `3:4`, `4:3`, `9:16`, `16:9`, `21:9` (mặc định `9:16`). Khung ảnh nhân vật: `2:3` (mặc định), `3:4`, `4:5`, `9:16`. Ngôn ngữ thoại: `vi`, `zh`, `en`, `none`.
