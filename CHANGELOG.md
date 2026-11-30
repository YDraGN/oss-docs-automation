# Changelog

Tất cả các thay đổi đáng chú ý của dự án này sẽ được ghi nhận tại đây.

Định dạng dựa trên [Keep a Changelog](https://keepachangelog.com/vi/1.0.0/),
và dự án tuân thủ [Semantic Versioning](https://semver.org/lang/vi/).

## [Unreleased]

### Added

- Thêm tính năng tự động phát hiện Outliers bằng thuật toán IQR (#42).

### Changed

- Đổi tên tham số `df_input` thành `data_frame` trong `AutoCleaner`.

### Deprecated

- Tham số `df_input` sẽ bị loại bỏ ở phiên bản 2.0.0.

### Removed

- Ngừng hỗ trợ Python 3.8.

## [1.2.0] - 2026-11-28

### Added

- Bổ sung module AutoCleaner hỗ trợ Pandas 2.0.

### Fixed

- Sửa lỗi Memory Leak khi xử lý tệp CSV > 1GB (#38).

### Security

- Cập nhật thư viện phụ thuộc numpy lên 1.26.4 phòng tránh lỗi tràn bộ nhớ đệm.

## [1.1.0] - 2026-10-15

### Added

- Hỗ trợ chuẩn hóa kiểu dữ liệu ngày tháng tự động.
