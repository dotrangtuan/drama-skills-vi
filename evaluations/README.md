# Đánh giá

Thư mục `examples/` dành cho người muốn xem sản phẩm mẫu. Ở đây, chúng tôi kiểm tra quy trình bằng một lần chạy trọn vẹn trên nguyên tác cố định và đánh giá chất lượng kịch bản bằng một phép thử mù độc lập trên nhiều thể loại. Lần chạy trọn vẹn nhằm trả lời câu hỏi sau.

> Nếu giao cho bộ kỹ năng một cuốn tiểu thuyết dài và làm lần lượt từ đầu theo tài liệu, liệu quy trình có đi hết được không?

Ví dụ viết tay chỉ bao quát những tình huống người viết đã nghĩ đến. Cả ba lỗi được sửa sau v0.4.2 đều xuất hiện ở dạng đầu vào mà bộ mẫu chưa có.

| Lỗi | Vì sao bộ mẫu không phát hiện được? |
|---|---|
| Công cụ ước tính ghi nhận lời ngoài hình có thời lượng 0 giây. | Cả tám tập không có lần nào dùng `[VO]` hoặc `[OS]`. |
| Cấu trúc kịch bản thu âm không có chỗ cho lời ngoài hình. | Bộ mẫu không có kịch bản thu âm. |
| Việc xây dựng lại chỉ mục âm thầm đánh lại số các khối kịch bản. | Không có kịch bản nào từng qua chỉnh sửa. |

## Giao cậu quản lý tài khoản (让你管账号)

Đầu vào cố định là `让你管账号/reference-run/输入/长篇-让你管账号，你高燃混剪炸全网.txt` (147.010 byte, 52.552 chữ, 20 chương). Bản quyền thuộc về chủ sở hữu repo. Tác phẩm được đưa vào đây chỉ để làm chuẩn đánh giá và ví dụ cho quy trình.

`reference-run/` lưu bộ dữ liệu hồi quy có cấu trúc của v0.4.2. Cả 21 sản phẩm đều có trạng thái `accepted`. Tập EP001 được ước tính dài 86,2 giây so với mục tiêu 90 giây. Bộ này dùng làm **mốc so sánh khi kiểm thử hồi quy**, không phải kịch bản mẫu để học theo lối viết.

| Công đoạn | Quy mô |
|---|---|
| novel-analyze S0–S5 | 437 tình tiết, 14 đơn vị cốt truyện, 24 phương án tập dự kiến. |
| develop | Sơ đồ diễn biến các tập EP001–EP003, 13 mục đối chiếu bản chuyển thể với chính xác đoạn tương ứng trong nguyên tác. |
| write | EP001 có 44 khối kịch bản, 18 câu cần thu âm và một kịch bản thu âm hoàn chỉnh. |
| assets · image-prompts | 2 nhân vật, 2 địa điểm, 2 đạo cụ và 7 đặc tả prompt tạo ảnh. |
| storyboard · video-prompts | 20 cú máy, 20 khung hình chính, 20 đặc tả chuyển động, 2 đơn vị đóng gói và 2 mục nhạc nền. |

Bộ dữ liệu có đủ ba trường hợp thiếu trong bảng đầu tiên, gồm tám câu ngoài hình, một kịch bản thu âm bao quát đủ 18 câu và một chỉ mục kịch bản có lịch sử chỉnh sửa thực tế.

`reference-run/RUN-LOG.md` ghi những lần cần người can thiệp và thông báo lỗi của công cụ kiểm tra trong lần chạy đó. Khi chạy lại, hãy đối chiếu nhật ký này để phân biệt vấn đề cũ với vấn đề mới.

## Sản phẩm của những lần chạy mới

Các dự án hoàn chỉnh về sau, nội dung đa phương tiện đã tạo, phản hồi của nhà cung cấp và trạng thái chạy được lưu ngoài repo hoặc trong thư mục `evaluations/local-runs/` mà Git bỏ qua. Giữ lại bộ dữ liệu hồi quy đã có ở trên. Khi cần thêm dữ liệu kiểm thử công khai, hãy dựng đầu vào tổng hợp nhỏ nhất có thể và dùng nó trong một bài kiểm thử thực sự. Đối với thử nghiệm hành vi mô hình, chỉ ghi kết quả đã loại bỏ thông tin nhận diện và phạm vi áp dụng vào [bản tóm tắt quan sát](model-behavior-probes.md).

## Tiêu chí nghiệm thu chất lượng kịch bản qua nhiều thể loại

`content-quality-corpus.json` v3 cố định 16 tình huống tổng hợp thuộc 16 thể loại. Mười hai tình huống từng được dùng để chỉnh sửa hoặc đã có người xem kết quả đều thuộc tập phát triển (`development`). Sau khi chốt hướng dẫn viết của bản ứng viên, thang chấm, prompt, ngưỡng đạt và kế hoạch chạy lặp, nhóm mới tạo bốn tình huống giữ riêng (`holdout`). Mỗi tình huống giữ riêng chỉ được dùng một lần. Trong bốn đối chứng âm có những đề bài bình thường, không gợi ý trực tiếp mục tiêu đánh giá. Chúng giúp phát hiện khi kỹ năng tự biến một thủ pháp phù hợp với một tình huống thành khuôn mẫu cho mọi tình huống. Ngay khi một kết quả `holdout` dẫn đến thay đổi bất kỳ đầu vào nào kể trên, tình huống đó phải chuyển sang `development`. Muốn rút ra kết luận mới, phải tạo tình huống chưa từng chạy. Không được chỉnh đi chỉnh lại trên cùng bộ đề cho đến khi đạt.

Bản ứng viên và bản đối chứng dùng cùng mô hình sáng tác, cùng đề bài, cùng mẫu yêu cầu trung tính và các phiên làm việc độc lập. Mỗi lần gọi công cụ sáng tác diễn ra trong một thư mục gốc tạm đã làm sạch, không có `.git` hoặc `evaluations/`. Trong đó chỉ đặt gói `skills/short-drama-write/` của nhánh thử nghiệm đang xét, đúng như bản xác nhận cố định (`seal`) đã ghi. Prompt được truyền qua đầu vào chuẩn. Không chạy công cụ sáng tác trong hai worktree chứa toàn bộ repo. Bản ghi của lần gọi phải khai báo `workspace_policy: source-bundle-only` và `workspace_bundle_sha256` phải khớp với gói nguồn của nhánh đó. Nếu thiếu một trong hai điều kiện, quá trình nghiệm thu dừng và báo không đạt. Cách bố trí này bảo đảm bản ứng viên không có lợi thế do nhìn thấy đề mới, thang chấm hay báo cáo cũ mà bản đối chứng không được xem.

Với từng tình huống và từng nhánh thử nghiệm, ấn định trước ba lượt sáng tác độc lập (`replicate`). Mọi lượt có trọng số bằng nhau. Không chọn bài tốt nhất trong số nhiều bài, cũng không chạy lại riêng những bài có điểm thấp. Ở mỗi lượt, Codex và Kimi chấm mù độc lập, mỗi mô hình chấm cả hai thứ tự A/B và B/A, cho tổng cộng bốn báo cáo. Một vòng đầy đủ có 96 tác phẩm và 192 báo cáo chấm mù. Kimi CLI không có tùy chọn riêng để chỉnh mức suy luận, nên cấu hình và bản ghi đều ghi đúng `provider-default`.

Việc chấm mù cũng phải diễn ra ngoài repo và ngoài thư mục lưu kết quả chạy. Mỗi lần gọi mô hình chấm dùng một thư mục gốc tạm rỗng, không có `.git` hay bất kỳ tệp nào. Toàn bộ đề bài, hai tác phẩm A/B, thang chấm và mẫu JSON cố định chỉ được đưa vào prompt của lần gọi đó. Bản ghi phải khai báo `workspace_policy: prompt-only` và dùng giá trị SHA cố định của gói tương ứng với thư mục rỗng. Codex có thể đọc prompt từ đầu vào chuẩn, còn Kimi dùng tham số không tương tác `--prompt`. Cả hai đều không được ghi prompt hay tệp đánh giá vào thư mục làm việc. Nhờ đó, mô hình chấm không thể suy ra danh tính phiên bản qua danh mục tệp, tên tệp, báo cáo khác hay kết quả cũ. Báo cáo thiếu thông tin xác nhận môi trường chấm sẽ bị loại khỏi phép tổng hợp chính thức, kể cả khi có đủ JSON và điểm.

[Thang đánh giá chất lượng](content-quality-rubric.md) chỉ chấm kịch bản. `content_quality_gate.py` v5 tính trung bình trong từng lượt lặp trước, sau đó gộp các lượt với trọng số bằng nhau cho từng tình huống. Cuối cùng, công cụ tính trung bình vĩ mô cho `development`, `holdout` và toàn bộ tập dữ liệu, trong đó mỗi tình huống có trọng số như nhau. Lượt lặp bị thiếu, trùng, thừa hoặc được chọn đưa vào có chủ đích đều khiến phép kiểm tra thất bại. Công cụ đối chiếu thể loại và cách chia tập của từng tình huống với bộ dữ liệu công khai, thay vì chỉ tin phần tự khai trong bản kê lần chạy (`manifest`). Nó ràng buộc kết quả với commit đối chứng, gói kỹ năng ứng viên, các mẫu sáng tác và chấm, thang điểm, cấu hình mô hình, gói gồm JSON của bộ dữ liệu và toàn văn các đề, từng tác phẩm, từng báo cáo, bản ghi của mỗi lần gọi và danh sách từ khóa riêng bên ngoài. Báo cáo tách riêng biến động theo họ mô hình, vị trí A/B, tiêu chí chấm và từng tình huống. Công cụ cũng loại đề trùng hoặc tác phẩm được tái sử dụng giữa các tình huống, các nhánh hay các lượt lặp.

Tác phẩm thực tế, bản ghi từng lần gọi, báo cáo, danh sách từ khóa riêng và bản `seal` đáng tin cậy nằm trong `.omx/`, thư mục được Git bỏ qua. Bản `seal` đi kèm `manifest` chỉ là bản sao. Từng trường phải khớp với bản đáng tin cậy mà người bảo trì đã lưu riêng khi chốt cấu hình và không được để script chạy đánh giá tái tạo bản này. Khi chạy, phải cung cấp rõ danh sách từ khóa và bản `seal` do người bảo trì kiểm soát.

```bash
python3 evaluations/content_quality_gate.py path/to/manifest.json \
  --trusted-leakage-terms path/to/maintainer-terms.txt \
  --trusted-seal path/to/maintainer-seal.json
```

Các định dạng `manifest` v5, bộ dữ liệu v3, cấu hình v3 và bản ghi lần gọi v2 đều không tương thích với định dạng cũ. Đây là thay đổi có chủ đích để công cụ từ chối dữ liệu không đủ điều kiện. Những lần chạy trước đây thiếu bằng chứng về môi trường làm việc đã làm sạch chỉ dùng để định hướng chẩn đoán. Không thể công nhận hồi tố các kết quả ấy làm bằng chứng nghiệm thu chính thức.

Không thể thay phép đánh giá này bằng kiểm thử chỉ xác nhận tài liệu có chứa một câu nhất định. Muốn biết hướng dẫn viết có áp dụng tốt cho nhiều thể loại hay không, phải xét tác phẩm thực tế, bài kiểm tra giữ riêng dùng một lần, đối chứng âm và kết quả chấm mù. Kiểm thử đơn vị chỉ xác minh cách công cụ xử lý đầu vào tổng hợp, dữ liệu bị sửa, lượt lặp thiếu hoặc bị tái sử dụng và siêu dữ liệu giả mạo.

## Trước mỗi lần phát hành

Kiểm tra riêng bộ dữ liệu hồi quy đã có và khả năng thực thi của quy trình hiện hành.

**Kiểm thử hồi quy tự động.** Lệnh sau chạy cùng bộ kiểm thử.

```bash
python3 -m unittest tests.test_workflow_evaluation
```

Chín script cũ trong `tests/legacy/` kiểm tra tư liệu thiết kế, prompt ảnh, hồ sơ thẩm định, độ bao phủ của phân cảnh, đơn vị đóng gói bàn giao, thời lượng chuyển động, nhạc nền, chỉ mục kịch bản và kịch bản thu âm. Kết hợp chúng với các script hiện hành dùng để lập chỉ mục chương, ước lượng thời lượng kịch bản và xem trạng thái dự án để kiểm tra lại lần chạy đã lưu. Cần xác nhận rằng tính lại chỉ mục chương từ nguyên tác cho cùng một bảng, xây dựng lại chỉ mục kịch bản giữ nguyên số hiệu từng khối, thời lượng ước tính ổn định và cả 21 sản phẩm vẫn ở trạng thái `accepted`. Phép kiểm tra này phát hiện hồi quy kỹ thuật, không chấm chất lượng viết kịch.

Bộ dữ liệu này không chạy bốn công đoạn. `short-drama-breakdown` chỉ cần khi có phim để đối chiếu. `short-drama-produce` dùng dịch vụ bên ngoài, thông tin xác thực và cần xác nhận rõ ràng. `short-drama-edit` cần tư liệu đa phương tiện đã tạo thật. `short-drama-review` được gọi riêng khi có nhu cầu thẩm định.

**Chạy thực tế quy trình chính.** Một người hoặc một agent thực hiện một lần trên bản ứng viên phát hành. Bài hồi quy kiểm tra lại kết quả đã ghi, còn bước này thực thi quy trình từ đầu. Tạo dự án mới, chỉ cung cấp nguyên tác cố định và làm theo `SKILL.md` của từng kỹ năng đến khi có prompt video cho EP001. Ghi đủ năm tài liệu theo quy cách hiện hành. Dùng `reference-run/` để tra những vướng mắc trước đây. Sản phẩm mới không cần theo định dạng hoặc lặp lại câu chữ cũ. Hãy ghi lại **bước nào cần người can thiệp**, **công cụ nào báo lỗi** và **có thực hiện được từng bước như tài liệu mô tả hay không**.

**Cố định bộ kỹ năng ở một commit trước khi bắt đầu.** Lần chạy có thể kéo dài vài giờ và các tệp kỹ năng phải giữ nguyên suốt thời gian đó.

```bash
git rev-parse HEAD                      # Ghi mã commit này vào báo cáo lần chạy.
git worktree add /tmp/eval-run <commit> # Chạy trên bản cố định này, tách khỏi thư mục đang chỉnh sửa.
```

Ghi commit này vào báo cáo và giữ nguyên bộ kỹ năng trong suốt lần chạy để có thể quy từng vấn đề về đúng phiên bản tài liệu và script.

Điểm thứ ba trong nhật ký đặc biệt quan trọng. Một trong những lỗi nghiêm trọng nhất của vòng trước là cách xây dựng lại chỉ mục trong `SKILL.md` khác với cách script thực sự hoạt động, dù toàn bộ kiểm thử đều đạt. Xử lý vấn đề theo mục nhật ký thay đổi trong `CONTRIBUTING.md`. Với lỗi sửa trước khi phát hành, ghi vào đúng mục của `CHANGELOG.md`. Với lỗi chưa thể sửa, mở một issue.

Ví dụ *Giao cậu quản lý tài khoản* chỉ cho biết quy trình chính có vận hành thông suốt hay không. Để so sánh chất lượng nội dung A/B, hãy dùng bộ đề độc lập gồm nhiều thể loại mô tả ở trên.
