# Lớp phủ chữ và đồ họa bằng Remotion (tùy chọn)

Mô-đun này mở rộng khả năng kết xuất đồ họa của `short-drama-edit` trong hai trường hợp. Thứ nhất, bạn muốn dựng lớp `画面文字` (chữ và đồ họa trên hình) đã ghi trong bảng dựng. Lớp này hỗ trợ các kiểu thông dụng như `字卡` (thẻ chữ), `卡片` (thẻ nội dung), `角标` (nhãn góc), cùng hai mẫu tùy chọn cho phim thuộc thể loại “hệ thống” là `系统面板` (bảng hệ thống) và `任务面板` (bảng nhiệm vụ). Thứ hai, bạn muốn dùng cách trình bày phụ đề động thay cho cách ghi phụ đề mặc định bằng `ffmpeg`.

> Các thao tác dựng thông thường, cân màu giữa các cú máy, trộn âm và ghi phụ đề mặc định (`ffmpeg` + `libass`) đều chạy được mà không cần Node.js hay Remotion. Quy chuẩn về cỡ chữ và lề của cả hai cách làm phụ đề nằm trong mục [Âm thanh, phụ đề và độ lớn âm thanh](../../references/editing-guide.md#声音字幕与响度).

## Cách xử lý khi không có Node.js hoặc Remotion

Nếu máy chưa cài Node.js/npm, hoặc môi trường chạy không có giao diện và bị hạn chế đến mức không thể khởi động trình duyệt ở chế độ headless, bạn có thể chọn một trong các cách sau.

1. **Dựng thẻ chữ đơn giản bằng `ffmpeg` hoặc bỏ qua phần chữ trên hình.** Với `--screen-text-mode auto` (mặc định), nếu chưa cài Remotion và toàn bộ phim chỉ có `字卡` không viền, công cụ sẽ thông báo rồi tự dùng `ffmpeg` để ghi chữ định dạng ASS lên hình. Bạn cũng có thể chỉ định `--screen-text-mode ffmpeg`. Nếu bảng dựng có bảng đồ họa phức tạp, dùng `--screen-text-mode off` để bỏ qua toàn bộ lớp `画面文字` mà không phải sửa bảng dựng. Việc cắt ghép, trộn âm và ghi phụ đề vẫn diễn ra bình thường. Thêm `--no-subtitles` nếu muốn tắt cả phụ đề.
2. **Dùng công cụ bên ngoài để kết xuất lớp phủ trong suốt.** Nếu đã có quy trình đồ họa riêng, truyền `--overlay-renderer <cmd>`. Công cụ sẽ ghi tệp `叠层.props.json`, gọi lệnh bên ngoài để tạo video lớp phủ có độ trong suốt rồi dùng `ffmpeg` ghép lên phim.
3. **Chuyển sang phần mềm dựng phim phi tuyến để tinh chỉnh.** Giữ `剧集/<EP>/剪辑单.md` làm bảng quyết định dựng. Dùng `--screen-text-mode off` và thêm `--no-subtitles` nếu cần để xuất bản master sạch cùng các tệp trung gian theo từng đoạn. Chuyển chúng cùng phụ đề SRT/ASS sang JianYing, Premiere, DaVinci Resolve hoặc phần mềm tương đương để thêm thẻ tiêu đề và hiệu ứng động.

## Cài đặt và chạy trên các nền tảng

Thư mục làm việc của Remotion nằm ngoài dự án, mặc định là `.cache/short-drama-edit/remotion` trong thư mục cá nhân. Có thể chỉ định đường dẫn khác bằng `--remotion-workspace <thư-mục-ngoài-dự-án>`. Mỗi lần kết xuất, `edit_tool.py` tự đồng bộ mã nguồn từ thư mục hiện tại. Để đổi kiểu hiển thị, chỉ cần chỉnh `src/` tại đây.

### 1. Cài các gói phụ thuộc

Bước này cần Node.js và npm.

**macOS / Linux**

```bash
mkdir -p ~/.cache/short-drama-edit/remotion && cd ~/.cache/short-drama-edit/remotion && npm install
```

**Windows PowerShell**

```powershell
New-Item -ItemType Directory -Force "$HOME\.cache\short-drama-edit\remotion" | Out-Null
Set-Location "$HOME\.cache\short-drama-edit\remotion"
npm install
```

Nếu đây là lần đầu và `package.json` chưa được đồng bộ, hãy chạy `edit_tool.py render` một lần hoặc tự chép `package.json` từ thư mục này sang thư mục làm việc trước khi chạy `npm install`.

### 2. Kết xuất

Trong lệnh dưới đây, `<SKILL_DIR>` là thư mục của kỹ năng `short-drama-edit`. `<PYTHON>` là trình thông dịch Python 3.9 trở lên. Trên macOS/Linux, dùng `python3`. Trên Windows, dùng `py -3` hoặc `python`.

Tùy chọn `--screen-text-mode auto|remotion|ffmpeg|off` chọn cách dựng `画面文字`. Chế độ mặc định `auto` dùng Remotion khi có bảng đồ họa phức tạp hoặc khi máy đã cài Remotion. Nếu thiếu Remotion và chỉ có thẻ chữ thường, công cụ tự chuyển sang ghi ASS bằng `ffmpeg`. Để buộc dùng Remotion cho chữ trên hình, chọn `--screen-text-mode remotion`. Để dùng phụ đề động, chọn `--subtitles remotion`, như trong ví dụ.

```bash
<PYTHON> "<SKILL_DIR>/scripts/edit_tool.py" render <剧集/EP001> --project-root <project> --screen-text-mode auto --subtitles remotion
```

Remotion kết xuất lớp video có kênh trong suốt (VP8 + alpha). Sau đó `ffmpeg` ghép lớp này lên hình. Nếu dùng cách ghi phụ đề mặc định bằng `ffmpeg`, phụ đề được đặt trên lớp chữ và đồ họa.

## Phông chữ, hiệu năng và giấy phép

- **Các gói phông chữ đi kèm.** `npm install` cài `@fontsource/noto-sans-sc` (độ đậm 700 và 900) cùng `@fontsource/jetbrains-mono` (độ đậm 800, giấy phép SIL OFL 1.1). Trước khi kết xuất, công cụ kiểm tra các độ đậm cần dùng đã được nạp cho chữ Hán thông dụng, chữ cái Latinh và dấu câu. Nếu nạp thất bại, công cụ báo lỗi và dừng. Với emoji và ký hiệu đồ họa đặc biệt, trình duyệt tự dùng phông hệ thống để việc xuất phim tiếp tục.
- **Chi phí xử lý theo khung hình và mức chạy song song.** Trình duyệt headless chụp từng khung hình của toàn bộ phim và mã hóa cả kênh trong suốt. `edit_tool.py` mặc định truyền `--concurrency=2` để hạn chế mức dùng bộ nhớ. Trước khi tăng giá trị này, hãy chạy `npx remotion benchmark` trong thư mục làm việc để đo tải thực tế trên máy.
- **Giấy phép.** Trước khi đưa vào sử dụng chính thức, hãy đối chiếu điều khoản thương mại và cấp phép trong [giấy phép chính thức của Remotion](https://github.com/remotion-dev/remotion/blob/main/LICENSE.md). Giấy phép MIT của bộ kỹ năng không bao gồm Remotion.

## Cấu trúc mã nguồn

| Tệp | Vai trò |
|---|---|
| `src/schema.ts` | Định nghĩa đầu vào của lớp chữ và đồ họa, gồm phụ đề, chữ trên hình, kích thước khung hình và tốc độ khung hình. |
| `src/Overlay.tsx` / `src/Root.tsx` | Kiểm tra phông đã sẵn sàng, sắp xếp thứ tự lớp (chữ trên hình ở dưới, phụ đề ở trên) và đăng ký thành phần kết xuất của dự án. |
| `src/Subtitles.tsx` | Thành phần tự điều chỉnh cách trình bày phụ đề theo tỷ lệ chiều cao khung hình. |
| `src/screen/ScreenText.tsx` / `tokens.ts` / `chrome.tsx` | Chọn lớp chữ theo khoảng thời gian hiển thị, quản lý bảng màu và tham số chuyển động dùng chung, cung cấp khung viền tùy chọn cho các bảng. |
| `src/screen/Caption.tsx` / `Card.tsx` và các tệp liên quan | Thành phần cho các kiểu thông dụng (`字卡`, `卡片`, `角标`) và các mẫu tùy chọn của thể loại hệ thống (`系统面板`, `任务面板`). |
| `src/rules.mjs` / `src/font.ts` | Các hàm thuần để kiểm tra phông, tính tiến độ hiện từng ký tự kiểu máy đánh chữ, thanh tiến trình và đồng hồ đếm ngược theo khung hình. |
| `remotion.config.ts` | Cấu hình đầu ra có kênh alpha trong suốt. |
