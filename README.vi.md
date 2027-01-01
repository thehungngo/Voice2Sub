# Voice2Sub - Tạo và chỉnh sửa phụ đề AI trực tiếp trên máy tính

**Chuyển video và âm thanh thành phụ đề, văn bản, rồi chỉnh sửa ngay trên máy tính.** Voice2Sub hỗ trợ Windows, macOS và Linux với hai bộ nhận dạng giọng nói cục bộ, xử lý hàng loạt và trình biên tập phụ đề. Tệp nguồn được xử lý ngay trên thiết bị của bạn.

[Tải Voice2Sub](https://voice2sub.pro.vn/vi/download) · [Có gì mới](https://voice2sub.pro.vn/vi/whats-new) · [English](README.md)

## Phiên bản mới nhất: v1.2.0

Chọn TinyASR hoặc Whisper để tạo phụ đề, nhận dạng lại từng dòng trong trình biên tập và quản lý các gói ngôn ngữ tải theo nhu cầu. Bản miễn phí có hạn mức linh hoạt hơn, hỗ trợ đầy đủ năm định dạng xuất và các tùy chọn lọc âm thanh.

[Ghi chú phát hành](https://github.com/thehungngo/Voice2Sub/releases/latest) · [Lịch sử phiên bản](CHANGELOG.md)

## Hai bộ nhận dạng giọng nói cục bộ

| Bộ nhận dạng | Thế mạnh |
| --- | --- |
| **TinyASR** | Nhận dạng nhẹ trên CPU, 94 lựa chọn ngôn ngữ, hệ chữ viết và phương ngữ từ 38 gói dùng chung, tự nhận diện ngôn ngữ hoặc lựa chọn thủ công. Mỗi phiên nhận dạng sử dụng một ngôn ngữ đã chọn. |
| **Whisper** | Các model cục bộ từ Tiny đến Large, tự chọn model, tạo phụ đề tiếng Anh bằng model tương thích và tăng tốc GPU trên phần cứng được hỗ trợ. |

Cả hai đều tạo phụ đề trực tiếp từ tệp nguồn. Chọn bộ nhận dạng và mô hình phù hợp ngôn ngữ, nội dung và phần cứng; tải model hoặc gói ngôn ngữ cần thiết rồi xử lý ngoại tuyến.

[Tìm hiểu TinyASR](https://voice2sub.pro.vn/vi/tinyasr-transcription) · [Hướng dẫn kiểm tra lại bằng AI](https://voice2sub.pro.vn/vi/ai-subtitle-recheck).

## Một quy trình tạo và chỉnh sửa phụ đề

- **Xử lý hàng loạt:** tạo phụ đề nhiều tệp trong một lần, theo dõi tiến độ và mở lại kết quả trong lịch sử.
- **Phụ đề tiếng Anh với Whisper:** tạo phụ đề ngôn ngữ gốc, chỉ tiếng Anh hoặc hai bộ riêng biệt Original + English khi dùng model Whisper tương thích.
- **Trình biên tập phụ đề:** nhập SRT có sẵn hoặc mở phụ đề đã tạo, nghe trước và xem dạng sóng âm thanh, chỉnh sửa nội dung và thời gian, chia/gộp dòng, tìm/thay thế, hoàn tác/làm lại và mở tiếp bản nháp đã lưu.
- **Kiểm tra lại bằng AI:** dùng TinyASR nhận dạng lại âm thanh của từng dòng phụ đề, so sánh kết quả đề xuất với nội dung hiện tại và chỉ áp dụng khi bạn chọn.
- **Xuất tệp:** SRT, VTT, TXT, LRC và CSV cho cả bản miễn phí lẫn Pro. Các tùy chọn cải thiện âm thanh và lọc tạp âm cũng có sẵn ở cả hai phiên bản.
- **Thông báo:** tùy chỉnh thông báo hoàn tất tác vụ theo khả năng và quyền của hệ điều hành.
- **Giao diện đa ngôn ngữ:** Anh, Việt, Trung giản thể, Nhật, Hàn, Nga, Pháp, Đức, Hindi và Thái.

## Miễn phí và Pro

Bản miễn phí xử lý mỗi tệp tối đa 40 phút. TinyASR có 10 lượt tạo thành công mỗi chu kỳ 24 giờ; Whisper Tiny và Base không giới hạn số tệp, còn Small, Medium và Large dùng chung 3 lượt mỗi chu kỳ. Kiểm tra lại bằng AI có hạn mức riêng 10 lượt mỗi 24 giờ.

Giấy phép Pro hợp lệ loại bỏ các giới hạn thời lượng và số lượt này. Hiện chưa thể mua mới Pro; giấy phép hiện có tiếp tục có hiệu lực theo điều khoản đã cấp. Xem [thông tin Pro chính thức](https://voice2sub.pro.vn/upgrade).

## Tải về và yêu cầu hệ thống

| Nền tảng | Gói tải | Yêu cầu |
| --- | --- | --- |
| Windows | [MSI x64](https://voice2sub.pro.vn/vi/download) | Windows 10 hoặc Windows 11, 64-bit |
| macOS | [Universal DMG](https://voice2sub.pro.vn/vi/download) | macOS 15.6+, Apple Silicon hoặc Intel |
| Linux | [x64 .deb / portable .tar.gz](https://voice2sub.pro.vn/download/linux) | glibc 2.35+ và thư viện hệ thống tương thích, ví dụ Ubuntu 22.04+ |

Whisper hỗ trợ CUDA trên GPU NVIDIA tương thích với Windows/Linux, Metal trên Apple Silicon tương thích và xử lý CPU. TinyASR chạy cục bộ trên CPU. Bản macOS chưa được Apple notarize; làm theo hướng dẫn cài đặt trong DMG.

**Nâng cấp:** người dùng bản tải trực tiếp 1.1.4 hoặc 1.1.5 hiện có thể nâng cấp thẳng lên 1.2.0 ngay trong ứng dụng. Nếu đang dùng bản cũ hơn, tải trình cài chính thức để nâng cấp thủ công. Bản cập nhật 1.2.0 cho [Microsoft Store](https://apps.microsoft.com/detail/9NW09XDK5420) đã được gửi ngày 01/01/2027, đang chờ xét duyệt và phát hành.

## Xử lý cục bộ và quyền riêng tư

Voice2Sub nhận dạng giọng nói và biên tập phụ đề trên thiết bị, không gửi video, âm thanh nguồn hoặc bản ghi lên dịch vụ nhận dạng trực tuyến. Việc tải model/gói ngôn ngữ lần đầu, cập nhật ứng dụng và xác thực giấy phép trực tuyến có thể cần Internet. Xem [chính sách quyền riêng tư](https://voice2sub.pro.vn/privacy).

## Hỗ trợ và bản quyền

- [Báo lỗi hoặc đề xuất tính năng](https://github.com/thehungngo/Voice2Sub/issues)
- [Hướng dẫn hỗ trợ](SUPPORT.md) · [Chính sách bảo mật](SECURITY.md)
- [GitHub Releases](https://github.com/thehungngo/Voice2Sub/releases) · [Lịch sử phiên bản](CHANGELOG.md)

Voice2Sub là phần mềm thương mại mã nguồn đóng. Repository công khai này cung cấp tài liệu sản phẩm, ghi chú phát hành và tiếp nhận phản hồi; không chứa mã nguồn ứng dụng. Bảo lưu mọi quyền.
