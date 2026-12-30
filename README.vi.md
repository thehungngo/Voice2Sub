# Voice2Sub — Tạo và chỉnh sửa phụ đề AI trực tiếp trên máy tính

**Tạo phụ đề, chuyển giọng nói thành văn bản và chỉnh sửa thời gian hiển thị trên cùng một ứng dụng.** Voice2Sub sử dụng nhận diện giọng nói dựa trên Whisper, hỗ trợ xử lý hàng loạt và trình biên tập phụ đề cho Windows, macOS và Linux.

[Tải Voice2Sub](https://voice2sub.pro.vn/vi/download) · [Có gì mới](https://voice2sub.pro.vn/vi/whats-new) · [English](README.md)

## Phiên bản mới nhất: v1.1.5

Phát hành ngày 30/12/2026. Bản cập nhật bảo trì nâng cấp thư viện giao diện desktop và bộ chạy .NET 10 đi kèm, đồng thời cải thiện cách phân biệt lần cài đặt đầu tiên và lần nâng cấp trong thống kê sử dụng tùy chọn. Quy trình tạo, chỉnh sửa và xuất phụ đề vẫn không thay đổi.

[Ghi chú phát hành](https://github.com/thehungngo/Voice2Sub/releases/latest) · [Lịch sử phiên bản](CHANGELOG.md)

## Tính năng chính

- **Nhận diện giọng nói ngay trên máy:** tạo phụ đề và bản ghi từ video hoặc âm thanh mà không cần tải tệp nguồn lên dịch vụ nhận diện trực tuyến; hỗ trợ tới 99 ngôn ngữ nhận diện.
- **Xử lý hàng loạt:** tạo phụ đề cho nhiều tệp trong một lần chạy, theo dõi tiến độ và mở lại kết quả trong lịch sử.
- **Phụ đề tiếng Anh:** chọn phụ đề ngôn ngữ gốc, chỉ tiếng Anh hoặc hai bộ riêng biệt khi được hỗ trợ.
- **Trình biên tập phụ đề:** nhập phụ đề có sẵn hoặc mở kết quả đã tạo, nghe trước âm thanh, sửa nội dung và mốc thời gian, chia/gộp dòng, tìm kiếm/thay thế, hoàn tác/làm lại, lưu bản nháp và xuất bản chỉnh sửa riêng.
- **Đa dạng định dạng:** SRT, VTT, TXT, LRC, CSV và JSON.
- **Tăng tốc phần cứng:** CUDA trên GPU NVIDIA tương thích với Windows/Linux, Metal trên Apple Silicon tương thích; sử dụng CPU khi không có tăng tốc GPU.

## Tải về và yêu cầu hệ thống

| Nền tảng | Gói tải | Yêu cầu |
| --- | --- | --- |
| Windows | [MSI x64](https://voice2sub.pro.vn/vi/download) | Windows 10 hoặc Windows 11, 64-bit |
| macOS | [Universal DMG](https://voice2sub.pro.vn/vi/download) | macOS 15.6+, Apple Silicon hoặc Intel |
| Linux | [x64 .deb / portable .tar.gz](https://voice2sub.pro.vn/download/linux) | glibc 2.35+ và thư viện hệ thống tương thích, ví dụ Ubuntu 22.04+ |

Ứng dụng miễn phí tải về; một số chức năng áp dụng điều khoản giấy phép. Bản macOS chưa được Apple notarize, hãy thực hiện theo hướng dẫn cài đặt trong DMG. [Microsoft Store](https://apps.microsoft.com/detail/9NW09XDK5420) sử dụng quy trình kiểm duyệt và phát hành riêng nên phiên bản mới có thể xuất hiện muộn hơn bản tải trực tiếp.

Cập nhật trong ứng dụng lên 1.1.5 cần phiên bản 1.1.4. Nếu đang sử dụng bản cũ hơn, tải trình cài đặt chính thức để nâng cấp thủ công.

## Xử lý cục bộ và quyền riêng tư

Voice2Sub xử lý nhận diện và biên tập phụ đề ngay trên thiết bị. Tải mô hình/thành phần lần đầu, cập nhật và dịch vụ giấy phép trực tuyến có thể cần kết nối Internet. Thống kê cài đặt tùy chọn mặc định được bật; để tắt, đặt biến môi trường `VOICE2SUB_DISABLE_TELEMETRY=1` trước khi mở ứng dụng. Chi tiết tại [chính sách quyền riêng tư](https://voice2sub.pro.vn/privacy).

## Hỗ trợ và bản quyền

- [Báo lỗi hoặc đề xuất tính năng](https://github.com/thehungngo/Voice2Sub/issues)
- [Hướng dẫn hỗ trợ](SUPPORT.md) · [Chính sách bảo mật](SECURITY.md)
- [GitHub Releases](https://github.com/thehungngo/Voice2Sub/releases) · [Lịch sử phiên bản](CHANGELOG.md)

Voice2Sub là phần mềm thương mại mã nguồn đóng. Repository công khai này cung cấp thông tin sản phẩm, ghi chú phát hành và tiếp nhận phản hồi; không chứa mã nguồn ứng dụng. Bảo lưu mọi quyền.
