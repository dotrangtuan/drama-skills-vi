<!-- Bản tiếng Anh được đồng bộ với README.md ngày 2026-11-24. -->

<p align="center">
  <img src="https://raw.githubusercontent.com/zenstory-ai/zenstory/main/apps/web/public/brand/zenstory-ai-mark.svg" alt="" width="76" height="76">
</p>

<h1 align="center">Drama Skills</h1>

<p align="center">
  <b>Quy trình làm phim ngắn nhiều tập bằng AI dành cho biên kịch, xưởng truyện tranh động và đạo diễn. Mười hai kỹ năng đưa bạn từ ý tưởng hoặc nguyên tác đến kịch bản từng tập, phân cảnh, prompt tạo ảnh và video, rồi bản dựng hoàn chỉnh.</b>
</p>

<p align="center">
  <a href="https://zenstory.ai/drama-skills"><b>Trang dự án</b></a>
  &nbsp;·&nbsp;
  <a href="#cài-đặt"><b>Cài đặt</b></a>
  &nbsp;·&nbsp;
  <a href="#xem-sản-phẩm-mẫu"><b>Xem sản phẩm mẫu</b></a>
  &nbsp;·&nbsp;
  <a href="README.md"><b>Bản Việt dịch từ tiếng Trung</b></a>
</p>

<p align="center">
  <a href="https://github.com/zenstory-ai/drama-skills/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/zenstory-ai/drama-skills?style=flat-square&color=22D3EE&logo=github&logoColor=white&label=Stars"></a>
  <a href="https://github.com/zenstory-ai/drama-skills/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/zenstory-ai/drama-skills?style=flat-square&color=081431&label=Release"></a>
  <img alt="Skills 12" src="https://img.shields.io/badge/Skills-12-081431?style=flat-square">
  <a href="https://www.python.org/"><img alt="Python 3.9%2B" src="https://img.shields.io/badge/Python-3.9%2B-3776AB?style=flat-square&logo=python&logoColor=white"></a>
  <a href="https://github.com/zenstory-ai/drama-skills/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/zenstory-ai/drama-skills/ci.yml?style=flat-square&label=CI"></a>
  <a href="./LICENSE"><img alt="License MIT" src="https://img.shields.io/badge/License-MIT-1F6FEB?style=flat-square"></a>
</p>

<p align="center">
  <a href="https://t.me/+CZmsmvWIhb4zZTNl"><img alt="Nhóm Telegram" src="https://img.shields.io/badge/Nh%C3%B3m%20Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white"></a>
</p>

https://github.com/user-attachments/assets/640db65d-bd57-4924-83de-9c5852c1db26

Đoạn phim dọc 68 giây ở trên là phần mở đầu tập 1 của *Giao cậu quản lý tài khoản* (《让你管账号》), chuyển thể từ một tiểu thuyết 20 chương. Ê-kíp tạo riêng từng cú máy trong số 20 cú máy rồi dựng lại, thêm phụ đề, giao diện hệ thống và hiệu ứng âm thanh ở khâu hậu kỳ. Chi phí tạo video khoảng 40 nhân dân tệ.

### Xem thêm các trích đoạn võ thuật, cảnh có nhiều nhân vật và truyện tranh động phong cách thủy mặc

https://github.com/user-attachments/assets/f67e2e04-52e7-42a9-a4a0-e2864ff0f51e

## Giới thiệu

Drama Skills bao quát quy trình làm phim ngắn nhiều tập và truyện tranh động bằng AI, từ ý tưởng hoặc nguyên tác đến bản dựng hoàn chỉnh. **Phân tích nguyên tác → viết kịch bản từng tập → thiết kế hình ảnh → viết prompt tạo ảnh và phân cảnh → viết prompt tạo video → xác nhận và sản xuất → dựng phim → thẩm định**. Bạn cài 12 kỹ năng vào trợ lý lập trình AI (agent) đang dùng, chẳng hạn Claude Code, Codex, Antigravity hoặc môi trường hỗ trợ chuẩn Agent Skill. Chính mô hình của trợ lý sẽ đảm nhiệm phần viết.

Bộ kỹ năng ra đời từ công việc hằng ngày tại xưởng sản xuất truyện tranh động của chúng tôi. Từ năm 2025, xưởng đã thực hiện hơn một nghìn dự án phim ngắn và truyện tranh động bằng AI. Khi công cụ đồ họa tích hợp gần 80.000 dòng mã không còn theo kịp tốc độ thay đổi của các mô hình, chúng tôi đúc kết quy trình sản xuất và kinh nghiệm viết prompt thành bộ kỹ năng này. Giờ đây, xưởng quản lý dự án bằng agent dòng lệnh và các tệp văn bản thuần. Công cụ nội bộ chỉ còn đảm nhiệm hàng đợi tạo nội dung.

- **Năm tệp Markdown ghi lại các quyết định sáng tạo.** Mỗi tập có `剧本.md` (kịch bản), `视觉设定.md` (thiết kế hình ảnh), `分镜.md` (phân cảnh), `图片提示词.md` (prompt tạo ảnh) và `视频提示词.md` (prompt tạo video). Khi dựng phim, thêm `剪辑单.md` (bảng dựng). Nếu chỉ thực hiện một số công đoạn, bạn chỉ cần bàn giao tài liệu tương ứng.
- **Giữ tạo hình nhất quán giữa các cú máy.** Trang phục và diện mạo cần giữ nguyên được ghi thành cụm từ cố định để chép nguyên văn vào từng prompt. Mỗi khung hình đầu ghi rõ nhân vật, bối cảnh và đạo cụ xuất hiện. Script kiểm tra sẽ đối chiếu các tham chiếu giữa tài liệu.
- **Xem trước và xác nhận tác vụ trước khi phát sinh chi phí.** Bạn có thể xem trước cả lô tác vụ tạo ảnh, video (từng cú máy hoặc nhiều cú máy trong một nhóm `GROUP-*`), giọng thoại và nhạc nền. Tệp xem trước liệt kê số lượng, nội dung, ảnh tham chiếu và tham số. Chỉ sau khi bạn xác nhận, bộ công cụ mới gọi API bên ngoài. Khóa API nằm ngoài thư mục dự án. Các tài liệu và kỹ năng ở những bước trước dùng được với nhiều nhà cung cấp.
- **Dựng bản phim hoàn chỉnh.** Kỹ năng dựng phim ghi lý do chọn điểm vào và điểm ra cho từng đoạn, lấy nguyên văn lời thoại trong kịch bản làm phụ đề, chuẩn hóa độ lớn âm thanh rồi xuất phim. Các script cung cấp kết quả kiểm tra và số liệu đo để người dựng tự quyết định về mặt sáng tạo.

> **Ngôn ngữ và cấu trúc dự án.** Bạn có thể áp dụng phương pháp viết kịch bản, phân cảnh, viết prompt và thẩm định cho bất kỳ ngôn ngữ, tỷ lệ khung hình hay cấu trúc thư mục nào. Riêng các script tự động chạy trên máy (kiểm tra chéo tài liệu, bàn làm việc, bàn giao sản xuất và kết xuất phim) hiện yêu cầu đúng tên tiếng Trung của năm tệp nêu trên, tệp `剪辑单.md` và các trường Markdown bằng tiếng Trung.

## Cài đặt

Bạn cần một trợ lý lập trình hỗ trợ chuẩn Agent Skill, chẳng hạn Claude Code, Codex hoặc Antigravity, và có thể chạy `npx` (Node.js) trong terminal.

```bash
npx skills add zenstory-ai/drama-skills -y -g
```

Tham số `-g` cài kỹ năng cho toàn bộ tài khoản người dùng. Bỏ tham số này nếu chỉ muốn cài vào thư mục hiện tại. **Để cập nhật, chạy lại lệnh trên.** Bảy kỹ năng có script yêu cầu **Python 3.9 trở lên**. Năm kỹ năng còn lại chỉ gồm tài liệu. Hai kỹ năng `short-drama-edit` (dựng phim) và `short-drama-breakdown` (đo và phân tích ngược video tham chiếu) còn cần `ffmpeg` và `ffprobe` trong `PATH`. Nếu dùng Remotion để tạo bảng chữ phức tạp hoặc phụ đề động, bạn cần thêm `Node.js`, `npm` và `npx`. Với thẻ chữ đơn giản, có thể dùng `--screen-text-mode` để xuất trực tiếp bằng `ffmpeg` mà không cần Node.js hay Remotion.

Trên nền tảng cho phép nhập kỹ năng từ URL GitHub, chẳng hạn WorkBuddy, bạn có thể gửi yêu cầu sau cho trợ lý ([hướng dẫn của cộng đồng, bằng tiếng Trung](https://zhuanlan.zhihu.com/p/2088046501696222384)).

```text
Cài bộ kỹ năng tại https://github.com/zenstory-ai/drama-skills
```

<details>
<summary>Cài thủ công bằng liên kết tượng trưng cho toàn bộ kỹ năng hoặc chỉ những kỹ năng cần dùng</summary>

```bash
git clone https://github.com/zenstory-ai/drama-skills.git && cd drama-skills

# Claude Code
mkdir -p "$HOME/.claude/skills"
for skill in skills/*; do
  ln -s "$PWD/$skill" "$HOME/.claude/skills/$(basename "$skill")"
done

# Codex
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
for skill in skills/*; do
  ln -s "$PWD/$skill" "${CODEX_HOME:-$HOME/.codex}/skills/$(basename "$skill")"
done

# Antigravity (CLI / IDE / ứng dụng, cài cho toàn bộ tài khoản)
mkdir -p "$HOME/.gemini/config/skills"
for skill in skills/*; do
  ln -s "$PWD/$skill" "$HOME/.gemini/config/skills/$(basename "$skill")"
done
```

Mỗi thư mục kỹ năng đều có thể cài độc lập. Nếu chỉ cần một kỹ năng, hãy tạo liên kết đến đúng thư mục đó. `short-drama` phụ trách khởi tạo dự án, điều phối các công đoạn và mở bàn làm việc trên máy. Để dùng kỹ năng riêng cho một dự án trong Antigravity, tạo liên kết trong thư mục `.agents/skills/` ở gốc dự án. Khi mở trực tiếp bản clone của repo bằng Antigravity, tệp `.agents/skills.json` tự nạp cả 12 kỹ năng. Trong Antigravity CLI (`agy`), chạy `/skills reload` sau khi thêm liên kết.

</details>

Bạn cũng có thể cài kỹ năng từ [ClawHub](https://clawhub.ai/). Danh sách kỹ năng nằm trong [`.clawhub/publish.json`](.clawhub/publish.json). Tên kỹ năng dùng chung cho mọi môi trường, chẳng hạn `short-drama` và `short-drama-write`. Claude Code và Antigravity gọi bằng `/short-drama`, Codex dùng `$short-drama`. Các môi trường hỗ trợ Agent Skill khác có thể nhận tên kỹ năng hoặc yêu cầu bằng ngôn ngữ tự nhiên. Các ví dụ bên dưới dùng tiền tố `$`. Hãy đổi hoặc bỏ tiền tố theo môi trường bạn dùng.

> Xem thay đổi theo phiên bản trong [CHANGELOG.md](CHANGELOG.md) và [các bản phát hành](https://github.com/zenstory-ai/drama-skills/releases). Với dự án cũ, xem [Cần làm gì sau khi nâng cấp?](#cần-làm-gì-sau-khi-nâng-cấp).

## Bắt đầu nhanh

Chỉnh các yêu cầu mẫu cho phù hợp với dự án của bạn rồi gửi cho trợ lý.

```text
# 0. Nếu có nguyên tác, hãy đọc thử một số đoạn trước khi quyết định phân tích cả cuốn (tùy chọn)
Dùng $short-drama-novel-analyze để đọc thử 输入/novel.txt và cho tôi biết cuốn này có đáng phân tích để chuyển thể không.

# Nếu có phim đối chiếu hoặc video tham khảo (tùy chọn)
Dùng $short-drama-breakdown để phân tích phim mẫu trong 输入/对标/ và so sánh nhịp phim với dự án này. Cũng có thể phân tích ngược video thành tệp kịch bản chuẩn 剧本.md.

# Nếu đã có kịch bản hoàn chỉnh gồm nhiều tập (tùy chọn)
Dùng $short-drama-develop để lập đề cương từng tập từ 输入/full-screenplay.txt. Trước tiên, xác định ranh giới giữa các tập, sau đó đọc và lập đề cương từng tập. Đừng nạp cả bản thảo vào ngữ cảnh một lúc.

# 1. Tạo dự án
Dùng $short-drama để khởi tạo một dự án phim ngắn nhiều tập, khung dọc 9:16, bối cảnh đô thị, xoay quanh màn lật ngược thế cờ của nhân vật bị coi thường.

# 2. Viết tập đầu
Dùng $short-drama-write để viết tập 1. Một người giao đồ ăn bị quản lý nhà hàng sang trọng làm nhục, rồi tiết lộ mình là thành viên hội đồng quản trị của tập đoàn.

# 3. Lập hồ sơ thiết kế hình ảnh, viết prompt và phân cảnh (có thể gộp vào một yêu cầu)
Dùng $short-drama-assets để lập hồ sơ nhân vật, bối cảnh và đạo cụ của tập 1.
Nếu cần thống nhất phong cách hình ảnh cho cả phim, dùng thêm $short-drama để định hình phong cách (look development).
Dùng $short-drama-image-prompts để viết prompt tạo ảnh tham chiếu cho các nhân vật, bối cảnh và đạo cụ đã chốt.
Dùng $short-drama-storyboard để chia tập 1 thành các cú máy và viết prompt cho khung hình đầu của từng cú máy.
Dùng $short-drama-video-prompts để viết prompt tạo video cho từng cú máy. Khi cần, hãy gộp các cú máy ngắn liền nhau trong cùng một cảnh thành nhóm GROUP-* để tạo cùng lượt.
# Khi yêu cầu một mô hình cụ thể và cần duy trì tính liên tục, hãy nêu cách gắn ảnh tham chiếu
Dùng $short-drama-video-prompts để viết prompt video cho tập 1 theo MiniMax H3. Tìm ảnh nhân vật, bối cảnh, đạo cụ và khung hình đầu của từng cú máy trong dự án để gắn làm tham chiếu. Liệt kê ảnh còn thiếu và giữ chế độ tạo video từ ảnh.
# Nếu tự tạo và gắn ảnh bằng công cụ bên ngoài, hãy yêu cầu kế hoạch cho từng cú máy
Dùng $short-drama-video-prompts để viết prompt video cho tập 1 theo MiniMax H3. Tôi sẽ tự gắn ảnh. Hãy ghi rõ từng cú máy cần những ảnh nào, thứ tự gắn và mỗi ảnh dùng để cố định chi tiết gì.

# 4. Xác nhận rồi mới sản xuất (từng tác vụ hoặc cả lô, có thể tiếp tục sau khi gián đoạn)
Dùng $short-drama-produce để cho tôi xem trước cả lô tác vụ đã chốt của tập 1, gồm ảnh, video (kể cả các nhóm GROUP-*), giọng thoại hoặc nhạc nền. Chờ tôi xác nhận rồi mới chạy.

# 5. Dựng phim
Dùng $short-drama-edit để dựng các cú máy đã tạo của tập 1 thành phim và ghi rõ lý do chọn điểm vào, điểm ra của từng đoạn.

# 6. Thẩm định khi cần
Dùng $short-drama-review để thẩm định kịch bản và các prompt của tập 1.
```

Nếu xuất phát từ tiểu thuyết và ở lượt đầu bạn chỉ cần bản thảo văn bản, có thể yêu cầu như sau.

> Đọc `输入/story.txt`, chỉ ra những thiết lập cốt lõi phải giữ nguyên, động cơ nhân vật và các bí mật cần giữ lại ở phần đầu. Sau đó đề xuất cách chia tập phù hợp với diễn biến câu chuyện, đừng mặc định mỗi chương là một tập. Lượt này chỉ viết kịch bản tập 1. Chọn ba cú máy quan trọng rồi mô tả động tác đầu và cuối, tư thế bàn tay, vật nhân vật đang cầm và hướng nhìn. Chỉ giao bản thảo văn bản, chưa tạo ảnh, video hay giọng thoại.

## Xem sản phẩm mẫu

Các đoạn trích dưới đây lấy từ ví dụ trong repo và những lần chạy thực tế. Dấu “…” đánh dấu phần lược bỏ. Phần [trích đoạn kết quả thực tế](docs/real-outputs_EN.md) có bảng đối chiếu giữa nhận định ban đầu và kết quả đọc toàn bộ nguyên tác, bảng kiểm cách các thiết lập được phát huy trong truyện, số liệu đo khi dựng phim và ghi chép thử nghiệm mô hình.

### Một tập phim được thể hiện qua các tài liệu ra sao?

Trong [tập 1 của *Giao cậu quản lý tài khoản*](examples/creator-first/EP001/), bốn tài liệu mô tả cùng một cú máy ở bốn góc độ. Kịch bản chỉ ghi hành động kịch và lời thoại.

```markdown
[OS] Một người ở đơn vị khác: Quân chủng Tên lửa à? Bốn tài khoản cộng lại chắc được bốn người theo dõi nhỉ?

Tiếng cười rộ lên từ loa máy tính xách tay. Sau bàn, Chu Bạc Sâm ngồi thẳng người nhìn màn hình, mặt đanh lại. Phía trước bàn, Giang Thần chống hai tay lên mép bàn, chợt bừng tỉnh.
```

Trong `视觉设定.md`, mỗi bộ trang phục cần nhất quán giữa các cú máy đều có một mục ghi những chi tiết tạo hình phải giữ nguyên giữa các cú máy. Mục này chỉ rõ cụm từ phải chép nguyên văn vào prompt.

```markdown
- Khóa tạo hình: LOCK-JIANGCHEN-DRESS «Quân phục thường ngày màu xanh thông của Giang Thần»
  (các cú máy: SHOT-EP001-002, SHOT-EP001-003, SHOT-EP001-007, …; mục prompt tạo ảnh: IMG-JIANGCHEN-SHEET).
  Cụm từ cố định: pine-green lapel service jacket
```

Tệp `分镜.md` mô tả hình ảnh đầu và cuối cú máy, cách máy quay di chuyển và lý do chọn chuyển động đó. Prompt khung hình đầu chỉ mô tả khoảnh khắc mở màn và giữ nguyên cụm từ cố định. Dưới đây là phần mô tả đã dịch, kèm nguyên văn prompt tiếng Anh để sao chép.

```markdown
## SHOT-EP001-002 · Bốn tài khoản, bốn người theo dõi
- Máy quay: Tiến chậm khi tiếng cười lên đến đỉnh điểm, lướt qua mặt sau máy tính về phía sau bàn và dừng ở gương mặt đanh lại của Chu Bạc Sâm. Mọi người đang cười nhạo ông.
- Đầu cú máy: Chu Bạc Sâm ngồi thẳng trước máy tính, tay phải cạnh cốc trà. Giang Thần chống hai tay lên mép bàn kính, lòng bàn tay úp xuống, ánh mắt lơ đãng.
- Cuối cú máy: Khung hình dừng ở gương mặt căng cứng của Chu Bạc Sâm trong ánh sáng lạnh từ màn hình. Giang Thần vẫn chống tay lên mép bàn, ở rìa phải khung hình.

### Prompt khung hình đầu
> 9:16 vertical two-person medium shot in a present-day army arts-troupe office, framed at chest height: Jiangchen, a lean
> young man in a pine-green lapel service jacket, stands mid-ground on frame right … with both palms flat on the glass and a
> dazed, unfocused look; Zhoubosen, a broad square-faced middle-aged officer, sits bolt upright behind the desk … facing a
> thin silver laptop whose lid faces the camera, … his right hand beside a double-walled glass tea tumbler on a dark round
> coaster; … no text, no logo.
```

*Nghĩa của prompt trên:* Trung cảnh dọc 9:16 có hai người trong văn phòng một đoàn văn công quân đội thời nay, máy đặt ngang ngực. Giang Thần, một thanh niên gầy mặc áo quân phục cổ bẻ màu xanh thông, đứng ở trung cảnh, bên phải khung hình… hai lòng bàn tay áp trên mặt kính, ánh mắt ngơ ngác, vô định. Chu Bạc Sâm, sĩ quan trung niên mặt vuông, bè ngang, ngồi thẳng lưng sau bàn… trước chiếc máy tính xách tay mỏng màu bạc, mặt ngoài nắp máy hướng về máy quay… tay phải để cạnh cốc trà thủy tinh hai lớp đặt trên đế tròn sẫm màu… Không chữ, không logo.

Tệp `视频提示词.md` chỉ mô tả diễn biến hành động và chuyển động máy quay giữa hai thời điểm đó. Có thể sao chép nguyên đoạn prompt vào giao diện tạo video.

```markdown
## MOTION-EP001-002 · Bốn tài khoản, bốn người theo dõi
### Prompt để sao chép
> … Laughter keeps pouring out of the laptop's small speaker. The seated officer's jaw tightens and his back straightens a
> little more. The young man blinks once and his eyes snap into focus. At the loudest point of the laughter, the camera moves
> steadily forward past the back of the laptop and stops when the seated officer's tight face fills the middle of the frame,
> the young man remaining at the right edge. …
```

*Nghĩa của prompt trên:* … Tiếng cười vẫn dội ra từ chiếc loa nhỏ của máy tính. Viên sĩ quan ngồi siết hàm, lưng lại thẳng thêm một chút. Chàng trai chớp mắt một lần, ánh nhìn chợt tỉnh táo. Khi tiếng cười lên đến đỉnh điểm, máy quay tiến đều qua mặt sau máy tính rồi dừng khi gương mặt căng cứng của viên sĩ quan chiếm giữa khung hình. Chàng trai vẫn ở rìa phải…

Đối chiếu bốn tệp gốc của ví dụ: [kịch bản](examples/creator-first/EP001/剧本.md) · [thiết kế hình ảnh](examples/creator-first/EP001/视觉设定.md) · [phân cảnh](examples/creator-first/EP001/分镜.md) · [prompt tạo video](examples/creator-first/EP001/视频提示词.md).

### Phát hiện mục còn thiếu và dữ liệu không khớp

`creator_markdown_check.py` phân biệt lỗi chắc chắn với dấu hiệu cần xem lại. Script chỉ trả về `ERROR` và chặn quy trình khi xác định được lỗi, chẳng hạn mã tham chiếu không tồn tại, thiếu tệp, thời lượng không khớp hoặc sai cú pháp trường giữ chỗ. Các kiểm tra mang tính suy đoán chỉ tạo `WARNING` để trợ lý rà soát. Thử đổi tên nhân vật `周薄森` thành `周博森` trong trường `出场设定` (các thiết lập xuất hiện trong khung hình) của SHOT-002 và sửa thời lượng MOTION-003 từ 2 thành 3 giây. Script chỉ ra chính xác hai vị trí cần sửa.

```text
ERROR: SHOT-EP001-002: 出场设定指向不存在的《视觉设定.md》条目: 人物「周博森」
ERROR: SHOT-EP001-003: 分镜时长 2 秒与视频提示词 3 秒不一致；视频提示词时长必须与分镜一致
```

Dòng đầu cho biết tên `周博森` không khớp với nhân vật nào trong `视觉设定.md`. Dòng sau báo cú máy dài 2 giây trong phân cảnh nhưng lại dài 3 giây trong prompt video. Hai thời lượng phải khớp nhau.

## Mười hai kỹ năng

Chỉ gọi những công đoạn bạn cần. Nếu bàn giao văn bản, có thể dừng ở bất kỳ công đoạn nào. Bản thảo có sẵn có thể được thẩm định riêng. Với truyện tranh động dạng ảnh tĩnh, bạn có thể chuyển thẳng từ ảnh khung hình đầu và giọng thoại sang sản xuất, dựng phim.

```mermaid
flowchart LR
    classDef phase fill:#e8f4fd,color:#1a1a2e,stroke:#4a9be8,stroke-width:1px
    classDef final fill:#fce4ec,color:#333,stroke:#e57373,stroke-width:1px

    nva["Phân tích nguyên tác<br/>$short-drama-novel-analyze"]:::phase
    brk["Phân tích phim đối chiếu<br/>$short-drama-breakdown"]:::phase
    dev["Phát triển câu chuyện<br/>$short-drama-develop"]:::phase
    write["Kịch bản từng tập<br/>$short-drama-write"]:::phase
    assets["Thiết kế hình ảnh<br/>$short-drama-assets"]:::phase
    img["Prompt tạo ảnh<br/>$short-drama-image-prompts"]:::phase
    sb["Phân cảnh và khung hình đầu<br/>$short-drama-storyboard"]:::phase
    vid["Prompt tạo video<br/>$short-drama-video-prompts"]:::phase
    prod["Xác nhận và sản xuất<br/>$short-drama-produce"]:::phase
    cut["Dựng phim<br/>$short-drama-edit"]:::phase
    rev["Thẩm định<br/>$short-drama-review"]:::final
    pkg["Bản phim và gói bàn giao"]:::final

    nva -.khi có nguyên tác.-> dev
    brk -.khi có phim mẫu.-> dev
    cut -.đối chiếu bản dựng.-> brk
    dev -.tùy chọn.-> write --> assets
    assets --> img
    assets --> sb --> vid
    img --> prod
    vid --> prod
    prod --> cut --> rev --> pkg
```

| Kỹ năng | Nhiệm vụ |
|---|---|
| `short-drama` | Khởi tạo dự án, điều phối công đoạn, định hình phong cách hình ảnh (look development) và mở bàn làm việc trên máy. |
| `short-drama-novel-analyze` | Đọc mẫu để đánh giá nhanh tiềm năng chuyển thể của tác phẩm dài, lập chỉ mục chương, phân tích từng chương, mạch truyện và nhịp kể, rồi đề xuất cách chia tập. |
| `short-drama-develop` | Chuyển thể nguyên tác, tách kịch bản nhiều tập và tiếp tục từ phần đang làm, xác lập xung đột chính, lập đề cương tập, viết thuyết minh ý đồ đạo diễn và hướng dẫn tạo điểm thu hút theo thể loại. |
| `short-drama-write` | Xác định mục tiêu kịch tính của mỗi tập, xây dựng các nhịp hành động theo quan hệ nhân quả và viết kịch bản có thể quay theo định dạng dùng tại trường quay. |
| `short-drama-assets` | Thiết kế nhân vật và các bộ trang phục, bối cảnh và hướng đặt máy. Theo dõi thay đổi trạng thái đạo cụ, chất giọng nhân vật và chi tiết cần giữ liên tục giữa các cú máy. |
| `short-drama-image-prompts` | Tạo khung hình mẫu để xác định phong cách, viết prompt tạo ảnh tham chiếu cho nhân vật, bối cảnh, đạo cụ và hướng dẫn chỉnh sửa từng vùng ảnh. |
| `short-drama-storyboard` | Bố trí nhân vật trong cảnh, so sánh các vị trí đặt máy, đưa từng câu trong kịch bản vào cú máy, mô tả và viết prompt cho khung hình đầu và cuối. |
| `short-drama-video-prompts` | Viết diễn biến hành động trong từng cú máy, cách phối hợp nhiều nhân vật, chuyển hướng nhìn, chuyển động máy và âm thanh. Lập nhóm nhiều cú máy `GROUP-*`, ghi chú cảnh quay bổ sung và lập bảng nhạc nền xuyên suốt các cú máy. |
| `short-drama-produce` | Xem trước từng tác vụ hoặc cả lô ảnh, video (kể cả nhóm `GROUP-*`), giọng thoại và nhạc. Gọi API sau khi người dùng xác nhận, có thể tiếp tục từ chỗ gián đoạn và lưu kết quả. Hỗ trợ sẵn Seedance, OpenAI GPT Image và MiniMax H3 / Speech / Music. |
| `short-drama-edit` | Chọn phần dùng được trong một cú máy hoặc clip nhóm `GROUP-*`, ghi lý do chọn điểm vào và ra, đối chiếu lời thoại, ghi phụ đề trực tiếp lên hình, chuẩn hóa độ lớn âm thanh, lập bảng dựng và xuất phim. |
| `short-drama-breakdown` | So sánh phim mẫu với dự án theo độ dài tập, độ dài cú máy, mật độ thoại, cách mở đầu và tình tiết níu người xem ở cuối tập. Có thể phân tích ngược tập phim tham chiếu thành kịch bản, hồ sơ thiết kế và prompt. |
| `short-drama-review` | Thẩm định cấu trúc và diễn biến kịch. Đối chiếu hình ảnh, video đã tạo với thiết kế và prompt để tìm sai lệch và đề xuất chỉnh sửa. |

## Bàn làm việc trên máy

Trong Claude Code hoặc Antigravity, nhập lệnh bên dưới. Với Codex, dùng `$short-drama dashboard`.

```text
/short-drama dashboard
```

<img src="docs/assets/dashboard-zh.png" alt="Chế độ phân cảnh với thanh công đoạn, bốn chỉ số so với nhịp mục tiêu, dải nhịp thể hiện thời lượng và cỡ cảnh bằng chiều dài và màu sắc, cùng thẻ của từng cú máy" width="680">

Bàn làm việc chạy trực tiếp trên macOS, Linux, WSL và Windows. Mặc định, máy chủ chạy nền độc lập (`--detach`) để đường dẫn có hiệu lực suốt phiên làm việc. Dùng `--status` để xem địa chỉ đang hoạt động và `--stop` để tắt. Máy chủ chỉ nhận kết nối từ chính máy của bạn. Nội dung dự án được giữ trên máy.

Khi bàn giao, dùng `project_tool.py export <project> --out <dir-outside-project>` để gom năm tài liệu sáng tạo hiện có của mỗi tập, bảng dựng `剪辑单.md` và thư mục sản phẩm `制作成果/` vào một thư mục kèm danh mục tệp và mã kiểm tra toàn vẹn. Thêm `--no-media` nếu chỉ bàn giao văn bản. Dùng `project_tool.py verify <export-dir>` để đối chiếu lại danh mục và mã kiểm tra của từng tệp.

## Câu hỏi thường gặp

### Có thể viết prompt tạo video từ ảnh nếu ảnh tham chiếu được tạo bằng công cụ bên ngoài không?

Có. Đây là cách làm mặc định. Khi dự án chưa có ảnh, tài liệu phân cảnh sẽ liệt kê cho từng cú máy các ảnh nhân vật, bối cảnh, đạo cụ và khung hình đầu cần gắn. Prompt video vẫn được viết theo chế độ tạo video từ ảnh, có ghi thứ tự gắn và chi tiết mà mỗi ảnh tham chiếu quyết định. Bạn chỉ cần đưa tệp ảnh vào dự án khi yêu cầu bộ kỹ năng gọi trực tiếp API để tạo nội dung. Xem [hướng dẫn làm truyện tranh động](docs/comic-drama-workflow.md).

### Tác vụ bị gián đoạn sau khi gửi yêu cầu tạo video. Có cần gửi lại không?

Hãy khôi phục tác vụ cũ trước để tránh bị tính phí hai lần. Bộ công cụ lưu mã tác vụ xuống máy ngay khi nền tảng trả về mã. Yêu cầu `$short-drama-produce` chạy `audit` để tìm các tác vụ còn dang dở, sau đó chạy `collect` để lấy kết quả đã có. Chỉ xem trước và xác nhận gửi lại sau khi đã kiểm tra rằng tác vụ cũ thực sự thất bại ở phía nhà cung cấp và không có kết quả để thu hồi. Xem [sản xuất sau khi xác nhận](skills/short-drama-produce/SKILL.md).

### Có cần GPU trên máy không? Phí tạo ảnh và video được tính thế nào?

Bạn không cần GPU. Mô hình của trợ lý lập trình đảm nhiệm việc viết kịch bản, phân cảnh và prompt. Các script trên máy lo việc lập chỉ mục, kiểm tra, bàn giao tác vụ sản xuất và kết xuất bản dựng (cần `ffmpeg` và `ffprobe`). Dịch vụ tạo nội dung dùng khóa API bạn cấu hình bên ngoài dự án và tính phí theo bảng giá của nhà cung cấp. Mỗi lô chỉ chạy sau khi bạn đã xem trước và xác nhận.

### Truyện tranh động dùng ảnh tĩnh chuyển theo khung hình chính và có giọng đọc có cần prompt video không?

Không cần. Bạn có thể dùng prompt khung hình đầu trong phân cảnh và prompt ảnh để chuyển thẳng sang xem trước tác vụ sản xuất, làm giọng thoại và dựng phim. Xem [hướng dẫn làm truyện tranh động](docs/comic-drama-workflow.md).

<a name="what-do-i-do-after-upgrading"></a>

### Cần làm gì sau khi nâng cấp?

Chạy lại lệnh cài đặt để cập nhật bộ kỹ năng. Nếu bản mới thay đổi các trường hoặc quy tắc kiểm tra mà dự án cũ đang dùng, hãy sửa tài liệu theo [hướng dẫn nâng cấp trong CHANGELOG.md](CHANGELOG.md). Sau đó chạy `creator_markdown_check.py` cho từng tập. Với những tập đã dựng, chạy thêm `edit_tool.py check`.

## Lời cảm ơn

<https://linux.do>

## Các dự án của ZenStory AI

[ZenStory AI](https://zenstory.ai) duy trì dự án này và phát triển các công cụ mã nguồn mở để sáng tác, chuyển thể và sản xuất tác phẩm kể chuyện bằng AI. Các dự án cùng thuộc [tổ chức zenstory-ai trên GitHub](https://github.com/zenstory-ai).

| Dự án | Công dụng |
|---|---|
| [oh-story-claudecode](https://github.com/zenstory-ai/oh-story-claudecode) | Bộ kỹ năng viết truyện mạng. Khảo sát bảng xếp hạng, phân tích tác phẩm, lập đề cương tổng thể và chi tiết, viết truyện dài hoặc ngắn, theo dõi các chi tiết cài cắm, biên tập lối văn mang dấu vết AI và tạo ảnh bìa. |
| [drama-skills](https://github.com/zenstory-ai/drama-skills) | Bộ kỹ năng của repo gốc để sản xuất phim ngắn và truyện tranh động bằng AI, từ phân tích nguyên tác và phim mẫu đến viết kịch bản, thiết kế hình ảnh, phân cảnh, tạo prompt ảnh và video, xác nhận sản xuất rồi dựng phim. |
| [novel-to-game](https://github.com/zenstory-ai/novel-to-game) | Chuyển thể tiểu thuyết thành trò chơi. Đọc và phân tích tác phẩm, thiết kế lối chơi và mỹ thuật, xây dựng trò chơi bằng mã và nghiệm thu qua chơi thử không có hướng dẫn trước. Hỗ trợ trò chơi web, phim tương tác và trò chơi nhỏ trên WeChat, Douyin, TapTap. |
| [video-recap-skills](https://github.com/zenstory-ai/video-recap-skills) | Làm video thuyết minh bằng AI. Tự động tách cảnh, viết lời theo hình, tạo giọng đọc, trộn âm và xuất phim có phụ đề ghi trực tiếp lên hình. Có thể xuất bản nháp để sửa trong JianYing hoặc CapCut. |
| [oh-story-dsh](https://github.com/zenstory-ai/oh-story-dsh) | Tiện ích cộng đồng cho DeepSeek Harness, tích hợp bốn bàn làm việc trực quan dành cho viết truyện mạng, sản xuất phim ngắn và truyện tranh động, chuyển thể tiểu thuyết thành trò chơi và làm video thuyết minh. |
| [zenstory](https://github.com/zenstory-ai/zenstory) | Bàn làm việc AI trên web để viết tiểu thuyết và làm phim ngắn qua hội thoại tại [app.zenstory.ai](https://app.zenstory.ai). |
