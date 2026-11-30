# Chính sách bảo mật (Security Policy)

## Phiên bản được hỗ trợ

Chỉ các phiên bản dưới đây nhận bản vá bảo mật:

| Phiên bản | Hỗ trợ |
| --- | --- |
| 1.2.x | Có |
| 1.1.x | Có (đến 2027-05-28) |
| < 1.1 | Không |

## Báo cáo lỗ hổng bảo mật

**Vui lòng không mở Issue công khai** cho lỗ hổng bảo mật, vì kẻ xấu có thể
khai thác trước khi bản vá được phát hành.

Hãy báo cáo riêng tư qua tính năng Private Vulnerability Reporting của GitHub:

1. Truy cập tab [Security](https://github.com/YDraGN/oss-docs-automation/security)
   của repository.
2. Chọn **Report a vulnerability**.
3. Mô tả lỗ hổng gồm các thông tin sau:
   - Phiên bản bị ảnh hưởng
   - Các bước tái hiện lỗi (kèm đoạn mã mẫu nếu có)
   - Mức độ ảnh hưởng dự kiến

## Quy trình xử lý

| Giai đoạn | Thời hạn |
| --- | --- |
| Xác nhận đã nhận báo cáo | Trong vòng 48 giờ |
| Đánh giá mức độ nghiêm trọng | Trong vòng 7 ngày |
| Phát hành bản vá | Tùy mức độ, tối đa 90 ngày |

Sau khi bản vá được phát hành, lỗ hổng sẽ được công bố qua GitHub Security
Advisory và ghi nhận trong mục `Security` của [CHANGELOG.md](CHANGELOG.md).
Người báo cáo sẽ được ghi công nếu đồng ý.

## Phạm vi

Chính sách áp dụng cho mã nguồn thư viện PyDataClean. Lỗ hổng trong thư viện
phụ thuộc (như pandas, numpy) vui lòng báo cáo trực tiếp cho dự án tương ứng.
