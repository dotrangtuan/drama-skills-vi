# Bộ mẫu chuẩn — *Lòng tốt không tính tiền* (善意不结账)

Bộ phim ngắn tám tập mang màu sắc đời thường, ấm áp này là dữ liệu hồi quy có cấu trúc từ phiên bản cũ của repo. Người bảo trì dùng bộ mẫu để kiểm tra tham chiếu giữa tài liệu phát triển dự án, chỉ mục kịch bản, hồ sơ thiết kế, prompt, phân cảnh và hồ sơ thẩm định. Để xem năm tài liệu dùng trong công việc sáng tác hiện nay, hãy bắt đầu từ [creator-first/](../creator-first/).

## Thứ tự đọc

1. `short-drama.json` và `输入/premise.md`.
2. Các tệp `creative-brief.md`, `story-engine.md` và `episode-map.jsonl` trong `项目开发/`.
3. Kịch bản cùng các thư mục tư liệu thiết kế và phân cảnh của các tập từ `剧集/EP001` đến `EP008`.
4. Thư mục `设定集` ghi thông tin nhận diện nhân vật, các góc nhìn bối cảnh và trạng thái đạo cụ xuyên suốt nhiều tập.
5. Thư mục `创作者决策` lưu các quyết định xác nhận tư liệu và từng tập phim.
6. Hai tệp thẩm định `审查/findings.jsonl` và `审查/verdict.json`.

## Phạm vi của bộ mẫu

- Toàn bộ tình tiết và nhân vật được dựng riêng làm ví dụ công khai. Dữ liệu không chứa mã nhận diện dự án khách hàng hoặc các trường của tác vụ từ xa.
- Repo chỉ lưu văn bản UTF-8 và JSON. Ảnh, âm thanh, video và tệp trả về từ nhà cung cấp đều nằm ngoài phạm vi này.
- Bàn làm việc chỉ dùng để duyệt và xem dữ liệu. Các công cụ kiểm tra bản ghi theo cấu trúc cũ đã chuyển vào `tests/legacy/` và không còn được phân phối cùng kỹ năng.
- Mỗi tham chiếu chỉ ghi sản phẩm ở công đoạn trước thuộc về đâu và nằm ở đường dẫn nào. Tham chiếu không gắn với mã băm của nội dung tệp. Bản ghi xác nhận của dự án quyết định sản phẩm còn hiệu lực hay không.
- Giá trị `candidate` trong đặc tả có nghĩa là bản nháp đang chờ xác nhận. Muốn biết bản nào đã được duyệt chính thức, hãy tra bản ghi độc lập trong `创作者决策`.

## Kiểm tra riêng bộ mẫu

Chỉ các công cụ kiểm tra định dạng cũ mới xác thực được những bản ghi JSON này. Chúng được giữ trong `tests/legacy/` để kiểm thử hồi quy và không còn đi kèm bản phân phối kỹ năng. Có thể chạy các lệnh sau từ thư mục gốc của repo.

```bash
python3 tests/legacy/short-drama-assets/scripts/asset_check.py --characters examples/golden-project/设定集/characters.jsonl --looks examples/golden-project/设定集/looks.jsonl
python3 tests/legacy/short-drama-image-prompts/scripts/image_prompt_check.py examples/golden-project/剧集/EP001/assets/image-prompt-specs.jsonl
python3 tests/legacy/short-drama-storyboard/scripts/storyboard_check.py examples/golden-project/剧集/EP001/storyboard/coverage.json --shots examples/golden-project/剧集/EP001/storyboard/shots.jsonl --keyframes examples/golden-project/剧集/EP001/storyboard/keyframes.jsonl --project examples/golden-project/short-drama.json
python3 tests/legacy/short-drama-video-prompts/scripts/motion_timing_check.py examples/golden-project/剧集/EP001/storyboard/motion-specs.jsonl --shots examples/golden-project/剧集/EP001/storyboard/shots.jsonl
python3 tests/legacy/short-drama-review/scripts/review_check.py --findings examples/golden-project/审查/findings.jsonl --verdict examples/golden-project/审查/verdict.json
```

`tests/test_golden_project.py` kiểm tra đầy đủ khả năng sử dụng bộ mẫu ở môi trường khác, tính toàn vẹn của tham chiếu, khả năng tái tạo chỉ mục và diễn tiến của toàn bộ vòng đời dự án.
