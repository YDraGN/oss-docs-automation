# Hướng dẫn đóng góp cho PyDataClean

Cảm ơn bạn đã quan tâm đóng góp cho dự án! Tài liệu này mô tả quy trình từ lúc
thiết lập môi trường đến khi gửi Pull Request (PR).

## 1. Thiết lập môi trường local

Yêu cầu: Python 3.10+ và Git.

```bash
# Fork repo trên GitHub, sau đó clone bản fork về máy
git clone https://github.com/<your-username>/oss-docs-automation.git
cd oss-docs-automation

# Tạo và kích hoạt môi trường ảo
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate

# Cài đặt thư viện phát triển
pip install -r requirements-dev.txt
```

## 2. Quy trình làm việc

1. Tạo nhánh mới từ `main`, đặt tên theo loại thay đổi:
   `feat/<tên-tính-năng>`, `fix/<tên-lỗi>`, `docs/<nội-dung>`.
2. Thực hiện thay đổi và commit theo quy ước bên dưới.
3. Chạy kiểm thử trước khi đẩy code lên.
4. Mở Pull Request vào nhánh `main` và mô tả rõ thay đổi.

## 3. Quy ước commit (Conventional Commits)

Định dạng: `<type>(<scope>): <mô tả ngắn>`

| Type | Ý nghĩa | Ví dụ |
| --- | --- | --- |
| `feat` | Thêm tính năng mới | `feat: add IQR outlier detection` |
| `fix` | Sửa lỗi | `fix: resolve memory leak on large CSV` |
| `docs` | Thay đổi tài liệu | `docs: update quickstart example` |
| `test` | Thêm/sửa kiểm thử | `test: add cases for AutoCleaner` |
| `refactor` | Tái cấu trúc, không đổi hành vi | `refactor: simplify null handler` |
| `ci` | Thay đổi CI/CD | `ci: add lychee link check` |

Thay đổi phá vỡ tương thích (breaking change) thêm dấu `!`, ví dụ
`feat!: rename df_input to data_frame`.

Tham khảo: [Conventional Commits](https://www.conventionalcommits.org/vi/v1.0.0/).

## 4. Kiểm thử trước khi gửi PR

```bash
pytest                 # Chạy toàn bộ unit test
mkdocs build --strict  # Kiểm tra tài liệu build không lỗi
```

## 5. Checklist Pull Request

- [ ] Test pass trên máy local
- [ ] Đã cập nhật README.md và `docs/` nếu thay đổi API
- [ ] Đã thêm mục vào `CHANGELOG.md` (phần `[Unreleased]`)
- [ ] CI (markdownlint, lychee) hiển thị xanh

## 6. Báo cáo lỗi bảo mật

Không mở Issue công khai cho lỗ hổng bảo mật. Vui lòng xem [SECURITY.md](SECURITY.md).
