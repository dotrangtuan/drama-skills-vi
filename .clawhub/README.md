# Phân phối kỹ năng qua ClawHub

Thư mục này chứa cấu hình chính thức để phát hành các kỹ năng của repo lên ClawHub. Tệp `publish.json` liệt kê từng kỹ năng được phân phối. Mọi quy trình phát hành phải lấy danh sách từ tệp này, không được quét thư mục để tự suy ra kỹ năng nào được phép phát hành.

## Quyền phân phối

Ngày 3 tháng 10 năm 2026, người sáng lập tổ chức zenstory ghi nhận rằng chính họ lập tổ chức và các thành viên đóng góp khác đã đồng ý phân phối các gói kỹ năng này theo giấy phép MIT-0. Giấy phép của kho mã nguồn vẫn giữ nguyên. Công cụ đóng gói phải bảo lưu các thông báo bản quyền và giấy phép áp dụng. Nếu một kỹ năng chưa có tệp giấy phép riêng, công cụ phải sao chép `LICENSE` từ thư mục gốc của repo vào gói và giữ tên `LICENSE`. Việc xác nhận quyền đóng gói không cấp quyền đổi chủ sở hữu trên ClawHub hay tạo danh tính mới để thay thế một mục đang tồn tại.

## Phạm vi gói và dấu vân tay nội dung

Mỗi mẫu `include` được tính tương đối với `path` của kỹ năng đó. Đường dẫn phải nằm trong thư mục kỹ năng. Công cụ đóng gói không được đi theo liên kết tượng trưng hay đưa script phục vụ phát triển repo vào gói chạy thực tế. Mẫu `**/*` chủ ý bao gồm `SKILL.md`, tài liệu tham khảo, script, cấu hình agent, biểu mẫu và các tài nguyên chạy khác trong thư mục kỹ năng.

Công cụ đóng gói chuẩn chỉ thêm giấy phép ở thư mục gốc khi cần. Để kiểm tra tính toàn vẹn giữa các nền tảng, công cụ lập danh mục tệp theo đúng bộ ba `{path, sha256, size}` từ các byte gốc. ClawHub v0.23.3 sắp xếp đường dẫn bằng `path.localeCompare()` của JavaScript để tính dấu vân tay. Vì vậy, lượt chạy thử và lượt ghi thật bằng CLI đã cố định phiên bản phải chạy trong cùng một môi trường thực thi. Cả hai giá trị băm đều không bao gồm chế độ phát hành. `packageDigest` cố định các bản ghi JSON chuẩn hóa `{path, sha256, size}` đã sắp theo đường dẫn. Khi nội dung gói thay đổi dù chỉ ở cấp byte, hoặc phiên bản chính xác của gói đi kèm thay đổi, hãy cập nhật số phiên bản khai báo và tạo lại bản khóa bằng lệnh `clawhub_release.py lock` của bộ công cụ trung tâm đã cố định phiên bản.

## Phát hành lần đầu và vận hành định kỳ

`bootstrapSha` cố định bản chụp mã nguồn đầu tiên được phép phát hành, để lần tải lên đầu tiên có thể diễn ra ngay. Ba quy trình dùng chung thành phần trung tâm thực hiện thao tác ghi gồm khởi tạo thủ công, phát hành bản ổn định và đối soát hằng tuần vào thứ Hai (`17 3 * * 1`, khớp với `publish-clawhub.yml`). Nếu chủ sở hữu, slug, phiên bản và dấu vân tay đều trùng khớp, quy trình không cần ghi thêm. Nếu cùng phiên bản nhưng khác dấu vân tay, quy trình phải báo lỗi và dừng trước khi ghi đè.

Mục mới bắt đầu ở phiên bản SemVer `1.0.0` được khai báo tường minh. Mục đã tồn tại giữ phiên bản hiện tại và phiên bản đích gắn với đúng chủ sở hữu. Trước lần ghi đầu tiên, lượt chạy thử ở cấp tổ chức đối chiếu từng phiên bản với danh tính hiện có trên ClawHub. Khai báo `publisher: worldwonderer` cũng phải được đối chiếu theo chủ sở hữu trước khi ghi.

`supportedRuntimes` để trống cho đến khi chính gói đó đã được chạy thử trong môi trường được nêu. Việc phát hành gói chưa đủ để xác nhận khả năng chạy. `runtimeDependsOn` ghi các yêu cầu về môi trường chủ và chương trình thực thi theo khai báo, không xác nhận rằng các yêu cầu ấy đã được kiểm chứng.
