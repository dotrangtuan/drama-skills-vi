# Một cảnh qua bốn công đoạn, từ kịch bản đến prompt tạo video

Bốn trích đoạn lưu trữ trong thư mục này minh họa cách bàn giao cùng một cảnh phim đô thị có tình tiết đảo chiều, từ kịch bản qua thiết kế nhân vật và bối cảnh, đến phân cảnh và prompt tạo video. Tình tiết, nhân vật và địa danh đều là hư cấu.

> **Lưu ý khi dùng làm mẫu.** Ba tài liệu ở các công đoạn sau (`EP001-资产设定.md`, `EP001-分镜.md`, `EP001-视频提示词.md`) giữ tên tệp và tên trường của phiên bản cũ nên **không tương thích** với công cụ kiểm tra `creator_markdown_check.py` hiện hành. Để sao chép mẫu và điền đúng các trường của bộ năm tài liệu hiện tại, hãy xem [examples/creator-first/EP001/](../creator-first/EP001/). Dữ liệu mẫu để tự kiểm thử các script xử lý dữ liệu có cấu trúc nằm trong [golden-project/](../golden-project/).

| Tệp | Công đoạn | Kỹ năng tương ứng |
|---|---|---|
| [EP001-剧本.md](EP001-剧本.md) | Kịch bản từng tập theo định dạng dùng tại trường quay. | `short-drama-write` |
| [EP001-资产设定.md](EP001-资产设定.md) | Hình nhân vật nhìn từ ba hướng, sơ đồ bố trí bối cảnh và ảnh vật dụng trên nền trắng. Tên tệp và các trường thuộc định dạng cũ. | `short-drama-assets` + `short-drama-image-prompts` |
| [EP001-分镜.md](EP001-分镜.md) | Chia kịch bản thành từng cú máy, xác định mục đích của cú máy và thông tin khán giả thực sự nhìn thấy. Tên tệp và các trường thuộc định dạng cũ. | `short-drama-storyboard` |
| [EP001-视频提示词.md](EP001-视频提示词.md) | Quy ước viết prompt video cho cú máy chính và các cảnh quay bổ sung từng chi tiết. Tên tệp và các trường thuộc định dạng cũ. | `short-drama-video-prompts` |

Đọc theo thứ tự trong bảng để theo dõi cách các công đoạn bàn giao cho nhau. Khi tạo dự án mới hoặc viết tài liệu cho tập phim theo phiên bản hiện hành, hãy dùng [ví dụ EP001 hiện tại](../creator-first/EP001/) làm chuẩn.

## Định dạng kịch bản

[EP001-剧本.md](EP001-剧本.md) minh họa kiểu bản thảo mà người sáng tác thường gửi đến, viết theo **định dạng kịch bản dùng tại trường quay** phổ biến trong ngành phim ngắn Trung Quốc, với các ký hiệu `【场景】`, `△`, `▲`, `【人物】`. Hướng dẫn chuẩn hóa kịch bản cũ và quy cách trình bày chuẩn nằm trong [screenplay-format.md](../../skills/short-drama-write/references/screenplay-format.md). Phiên bản hiện tại của `short-drama-write` ghi kịch bản đã xác nhận vào tệp `剧本.md`.
