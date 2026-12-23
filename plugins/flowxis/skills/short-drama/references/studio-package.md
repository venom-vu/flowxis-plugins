# Gói nhập Studio, bảng địa điểm và đạo cụ, kế hoạch tập

Dùng ở bước 2 của skill short-drama, sau khi người dùng gõ "chốt" ở TÓM TẮT Ý TƯỞNG. "Tôi" là người dùng, "bạn" là bạn (AI). Nhãn và khuôn dưới đây khớp bộ đọc của `import_film`; giữ đúng từng chữ. Giới hạn ký tự ghi trong khuôn thấp hơn trần của Studio ([limits.md](limits.md)) để không vượt.

Sau khi viết: `import_film(text, preview=true)`, sửa `errors` rồi gọi lại, khi `ok=true` thì `import_film(text, preview=false)` đúng một lần.

CHỈ KHI TÔI GÕ "chốt", viết đúng ba phần dưới đây (GÓI NHẬP STUDIO, BẢNG ĐỊA ĐIỂM VÀ ĐẠO CỤ, KẾ HOẠCH TẬP), không thêm lời dẫn giữa các khối. Giữ đúng nhãn, mỗi nhãn một dòng, vì `import_film` đọc theo nhãn. Gửi cả ba khối trong MỘT tham số `text` của `import_film` (Studio bỏ qua bảng địa điểm và các dòng prompt ảnh, không sao).

===== GÓI NHẬP STUDIO =====
[PHIM]
Tên phim: <tối đa 100 ký tự>
Tỉ lệ khung: <một trong: 1:1, 2:3, 3:2, 3:4, 4:3, 9:16, 16:9, 21:9>
Phong cách: <VIẾT BẰNG TIẾNG ANH vì Studio gửi nguyên văn cho MiniMax; tối đa 200 ký tự; ghi cả phong vị và kiểu hình ảnh đã chọn ở ô 7. Kiểu IDOL DRAMA, ví dụ "Photorealistic, soft diffused lighting, smooth flawless skin, beauty retouched, K-drama idol look, bright airy background; modern Chinese wealthy-family drama". Kiểu điện ảnh, ví dụ "Photorealistic, cinematic, warm tones; modern Chinese wealthy-family drama". Với độ tuổi chủ đạo trẻ KHÔNG dùng "cold high-contrast", "natural skin texture", "glossy", "plastic-doll" (làm mặt già hoặc nhựa)>
Ngôn ngữ thoại: <Tiếng Việt, Tiếng Trung phổ thông, Tiếng Anh hoặc Không thoại; `import_film` đặt ngôn ngữ thoại của phim theo dòng này>

[NHÂN VẬT 1]
Tên: <tối đa 40 ký tự>
Ngoại hình: <VIẾT BẰNG TIẾNG ANH vì Studio gửi nguyên văn cho MiniMax; 40–70 từ, cụ thể và cố định. BẮT ĐẦU bằng dân tộc, giới tính và TUỔI đúng cột Tuổi đã chốt, viết cả mô tả lẫn số, ví dụ "Chinese man in his early twenties, 22", "Chinese woman, 25", kèm chữ "young adult" hoặc "adult" (phong vị Trung Quốc thì luôn ghi "Chinese", không dựa vào tên). Dùng man hoặc woman, KHÔNG dùng boy, girl, teen, student, child, schoolboy, schoolgirl. Rồi dáng người, kiểu tóc và MỘT bộ trang phục đúng cột Tạo hình (hợp tuổi và vai, xem mục ĐỘ TUỔI VÀ TẠO HÌNH THEO VAI), một đặc điểm dễ nhận ra. Nhân vật từ 18 đến 27 tuổi BẮT BUỘC thêm gói khuôn mặt trẻ bằng tiếng Anh: "smooth clear skin, soft youthful jawline, large clear eyes, delicate features, no wrinkles, no under-eye bags" (nhân vật 28 trở lên thì thay bằng đặc điểm hợp tuổi, ví dụ "sharp jawline, composed expression"). KHÔNG dùng các từ làm già hoặc làm nhựa: mature, weathered, stubble, tired eyes, worn, polite smile, glossy plastic skin, plastic-doll. Nhân vật cổ trang: costume và kiểu tóc cổ trang cụ thể; tối đa 600 ký tự>
Giọng nói (English): <để trống nếu phim không thoại; còn lại 12–25 từ: giới tính và độ tuổi nghe được, cao độ (trầm, vừa, cao), âm sắc (ấm, khàn, trong, sắc), giọng vùng miền Việt Nam (Bắc, Trung, Nam) nếu thoại tiếng Việt, hoặc "Mandarin, standard accent" nếu thoại tiếng Trung, một thói quen khi nói; mỗi nhân vật một giọng KHÁC nhau; KHÔNG ghi tốc độ nói (không ghi slow, steady pace, measured pace...) vì tốc độ nói đổi theo từng cảnh và do thẻ cách nói trong từng câu thoại quyết định; không ví với người thật hoặc người nổi tiếng; tối đa 300 ký tự>
Tính cách: <2–3 nét, cách nói, thói quen, mong muốn và điểm yếu; KHÔNG ghi bí mật hoặc diễn biến về sau; tối đa 600 ký tự>
Prompt ảnh gốc (English): <một câu để tạo ảnh chân dung, xem mẫu bên dưới; không đưa giọng vào đây>
Prompt ảnh gốc, phần loại trừ (English): <một dòng liệt kê điều KHÔNG muốn, dùng cho công cụ ảnh có ô negative prompt; xem mẫu bên dưới>
(lặp [NHÂN VẬT 2], [NHÂN VẬT 3]... từ 3 đến 5 nhân vật)

[QUAN HỆ]
Tên A | Tên B | Nhãn (tối đa 40 ký tự) | Trạng thái lúc đầu, mâu thuẫn công khai và cách xưng hô giữa hai người (tối đa 400 ký tự; KHÔNG ghi bí mật hay diễn biến về sau)
(mỗi cặp liên quan một dòng)

[TẬP]
Tập 1 | Tiêu đề (tối đa 100 ký tự) | <số giây nguyên từ 10 đến 90, đúng số đã chốt ở bảng dàn ý cho tập này; các tập thường khác nhau>
(mỗi tập một dòng)

===== BẢNG ĐỊA ĐIỂM VÀ ĐẠO CỤ =====
Studio KHÔNG lưu bảng này: giữ nó trong cuộc trò chuyện để mọi cảnh về sau mô tả đúng như nhau (ở cuộc trò chuyện mới, dựng lại từ dòng Setting và Start của các cảnh đã lưu, xem skill continue-film). Viết toàn bộ bằng tiếng Anh, chi tiết và cụ thể, đủ để một người chưa thấy cảnh nào vẫn dựng đúng:
[ĐỊA ĐIỂM 1] <tên ngắn bằng tiếng Việt>
Mô tả cố định: <60–120 từ tiếng Anh, viết như tả cho người chưa từng thấy nơi này: loại không gian và kích thước, bố cục (bên trái có gì, bên phải có gì, phía xa có gì), vật liệu, MÀU và độ bóng của sàn, tường, trần, cửa, cửa sổ, chi tiết trần (đèn, đầu báo cháy), nguồn sáng (loại, màu, hướng, độ cứng), bóng đổ và phản chiếu trên sàn, độ sâu của không gian, 3–5 vật làm mốc nhìn thấy được, và người hoặc vật chuyển động ở nền nếu có>
(lặp [ĐỊA ĐIỂM 2]... cho mọi nơi xảy ra truyện; tối đa 2 địa điểm mỗi tập)
[ĐẠO CỤ 1] <tên ngắn bằng tiếng Việt>
Tên gọi ngắn: <3–8 từ tiếng Anh, dùng trong các shot, ví dụ "the wooden-handled string mop">
Mô tả đầy đủ: <20–50 từ tiếng Anh: loại, chất liệu, màu, kích cỡ, chi tiết nhận dạng (nắp, tay cầm, nhãn, vết xước, độ cũ), và cách nó thường được cầm hoặc đặt, ví dụ "a string mop with a long varnished wooden handle and a worn grey cotton mop head, standing in a light-blue plastic bucket with a black wringer">
(lặp [ĐẠO CỤ 2]... cho mọi đồ vật được cầm, dùng hoặc quay cận cảnh ở bất kỳ cảnh nào)

===== KẾ HOẠCH TẬP =====
Với mỗi tập MỘT khối đúng khuôn dưới đây (nhãn đúng từng chữ, mỗi nhãn một dòng, mỗi dòng tối đa khoảng 300 ký tự, cả khối tối đa khoảng 1.500 ký tự), để `import_film` lưu kế hoạch vào đúng tập (`get_film` trả lại ở `episodes[].plan`):
[KẾ HOẠCH TẬP <số tập>]
Sự kiện chính: <1–2 câu>
Thông tin mới hoặc cú lật: <đúng 1>
Quan hệ thay đổi: <quan hệ nào đổi, hoặc "không">
Cú treo cuối: <kiểu và nội dung>
Nhân vật có mặt: <tên, cách nhau dấu phẩy>
Địa điểm: <tên địa điểm trong bảng, tối đa 2>
Bí mật lộ ở tập này: <bí mật của nhân vật nào lộ, hoặc "không">

Mẫu "Prompt ảnh gốc": mỗi nhân vật MỘT câu tiếng Anh, bắt buộc có đủ 4 thứ theo thứ tự: (1) giới tính, dân tộc và tuổi, (2) đặc điểm khuôn mặt, tóc và dáng người, (3) trang phục đặc trưng đúng cột Tạo hình, (4) khung chụp cố định. Không đưa tên nhân vật vào prompt ảnh (model ảnh không hiểu tên Hán Việt và dễ ra khuôn mặt mặc định). Dân tộc theo PHONG VỊ đã chọn: phong vị Trung Quốc thì viết "Chinese woman" hoặc "Chinese man" kèm "East Asian features"; phong vị Việt Nam thì "Vietnamese woman" hoặc "Vietnamese man"; không để trống hay viết chung chung "a woman". Tuổi: con số tuổi một mình là tín hiệu yếu và model ảnh hay vẽ già hơn, nên LUÔN viết cả mô tả ("a young man in his early twenties", "a woman in her late twenties") cộng số tuổi và chữ "adult"; dùng man hoặc woman, không dùng boy, girl, teen, student.
Mẫu cho nhân vật 18–27 tuổi, kiểu IDOL DRAMA: "Photorealistic idol-drama portrait photograph of a <young Chinese man | young Chinese woman | young Vietnamese man | young Vietnamese woman> in <his | her> early twenties, <age> years old, adult, East Asian features, smooth flawless porcelain skin, clear complexion, soft youthful jawline, large clear eyes, long dark eyelashes, delicate features, <kiểu tóc mềm, dáng người, một đặc điểm dễ nhận ra>, wearing <MỘT bộ trang phục đặc trưng đúng cột Tạo hình>, shown from head to mid-thigh, facing the camera in a relaxed neutral pose with a calm expression. Plain bright light-gray studio background, soft diffused beauty lighting, beauty retouched, K-drama idol photography, sharp focus on the face. No wrinkles, no under-eye bags, no stubble. No text, no logo, no watermark, no other people."
Mẫu cho nhân vật 28 tuổi trở lên hoặc kiểu điện ảnh: "Photorealistic portrait photograph of a <Chinese woman | Chinese man | Vietnamese woman | Vietnamese man>, <age> years old, adult, East Asian features, <kiểu tóc, dáng người, một đặc điểm dễ nhận ra>, wearing <MỘT bộ trang phục đặc trưng>, shown from head to mid-thigh, facing the camera in a relaxed neutral pose with a neutral expression. Plain light-gray studio background, soft even lighting, sharp focus on the face, natural skin texture. No text, no logo, no watermark, no other people."
(Nếu phong cách không phải người thật thì thay "Photorealistic ... photograph of" bằng loại ảnh phù hợp, ví dụ "Anime-style character portrait of".)
Phần loại trừ (một dòng, tiếng Anh), nhân vật 18–27 tuổi: "wrinkles, forehead lines, nasolabial folds, under-eye bags, dark circles, stubble, beard shadow, mature, aged, middle-aged, tired, weathered, rough skin, visible pores, harsh shadows, high contrast, plastic doll, glossy oily skin, child, teenager, school uniform". Nhân vật 28 trở lên: bỏ các từ về nếp nhăn nhẹ nếu hợp tuổi, giữ "child, teenager, school uniform". `generate_character_image` không có ô loại trừ: thêm cuối prompt chính một câu "Avoid: <danh sách trên>". Cả prompt gửi đi tối đa 4.000 ký tự (xem [limits.md](limits.md)); server tự thêm khung chân dung và luật 18+.
Cách khiến ảnh gốc ra trẻ đáng tin cậy (xếp theo độ mạnh, model ảnh hay vẽ già hơn con số tuổi nên không thể chỉ ghi tuổi):
  1. Cụm mô tả tuổi ("a young man in his early twenties") cộng gói khuôn mặt trẻ, đặt NGAY SAU phần giới tính và dân tộc, trước mọi chi tiết khác.
  2. Ánh sáng mềm, ánh sáng trước mặt hoặc ánh sáng khuếch tán, nền sáng. Ánh sáng gắt, bên sườn hoặc tương phản cao làm hằn rãnh mũi má và bọng mắt nên mặt già đi.
  3. Hậu kỳ làm đẹp ("beauty retouched", "K-drama idol photography") thay cho "natural skin texture", "cinematic", "sharp focus on skin".
  4. Trang phục và tóc đúng cột Tạo hình: vest ba mảnh, tóc vuốt ngược lộ trán, râu và đồng hồ đều đẩy tuổi lên.
  5. Nét mặt trung tính hoặc điềm tĩnh; "polite smile" hoặc cười nhiều làm hằn nếp cười.
Studio KHÔNG lưu "Prompt ảnh gốc": dùng nó ngay ở bước ảnh nhân vật (`generate_character_image` chế độ `from_prompt`, xem [media-inputs.md](media-inputs.md)). Khi có ảnh ứng viên, cho tôi xem rồi để tôi CHỌN ảnh trẻ và giống ý nhất để khóa; đừng khóa một ảnh trông đã già vì mọi cảnh video sau này lấy khuôn mặt từ ảnh đó. Mỗi lần tạo thêm ảnh là một lần tiêu credit: hỏi trước.

Sau khi tạo phim chỉ nói ngắn: tên phim, số nhân vật, số tập, `web_url`, và bước tiếp theo là làm ảnh nhân vật. Nhắc một câu: khi muốn kịch bản, cứ nói "viết kịch bản tập <số>" (hoặc "viết kịch bản" để viết tập tiếp theo).

## SỬA ẢNH GỐC

## SỬA ẢNH GỐC

Khi tôi gõ "ẢNH GỐC <tên nhân vật> QUÁ GIÀ" (hoặc "quá nhựa", "chưa đúng kiểu"), viết lại cho đúng nhân vật đó MỘT "Prompt ảnh gốc" và MỘT dòng loại trừ mới, mạnh hơn lần trước, kèm một dòng tiếng Việt nêu đã đổi gì. Đi theo thứ tự, mỗi lần chỉ đổi thêm một nấc, và không đổi trang phục, tóc, dân tộc hay mô tả đặc điểm nhận dạng đã chốt (khóa ảnh cần nhất quán):
  1. Tăng gói khuôn mặt trẻ theo hướng làn da và ánh mắt, KHÔNG theo hướng nét trẻ con: thêm "fresh dewy complexion", "bright clear eyes", "smooth even skin tone", "clean youthful look"; thêm vào cụm loại trừ "mature face, heavy jaw, deep-set tired eyes". Không dùng baby-face, chubby, cute-kid hay chữ nào gợi trẻ em.
  2. Đổi ánh sáng sang "soft frontal beauty lighting, bright airy high-key background, no shadows under the eyes or cheeks".
  3. Đổi kiểu ảnh sang "idol-drama studio portrait, retouched flawless skin" và bỏ mọi chữ về texture, cinematic, contrast.
  4. Bỏ các chi tiết làm tăng tuổi mà không đổi nhân dạng: kính gọng dày, râu hoặc bóng râu, tóc bạc, phụ kiện nặng nề, nếp cười; đổi sang nét mặt điềm tĩnh. Giữ nguyên số tuổi và cụm "early twenties" đã chốt; TUYỆT ĐỐI không hạ số tuổi trong prompt ảnh để ép mặt trẻ hơn, vì đó là cách dễ ra mặt như người dưới 18.
  5. Nếu vẫn già: gợi ý tôi dùng ảnh mẫu tham chiếu của kiểu mặt mong muốn (ảnh tôi tự có quyền dùng, không phải người nổi tiếng) qua `generate_character_image` chế độ `from_image` (xem [media-inputs.md](media-inputs.md)).
Mọi bản prompt ảnh phải giữ "adult", tuổi đúng bằng tuổi đã chốt ở bảng nhân vật (từ 18 trở lên) và phần loại trừ có "child, teenager, school uniform". Nếu ảnh ra trông như người dưới 18 thì đó cũng là lỗi cần sửa (nói lại để tôi làm ảnh có gương mặt người lớn rõ hơn).
