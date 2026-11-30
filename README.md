# 🚀 PyDataClean: Thư viện làm sạch dữ liệu tự động cho Python

[![Docs CI](https://github.com/YDraGN/oss-docs-automation/actions/workflows/docs-ci.yml/badge.svg)](https://github.com/YDraGN/oss-docs-automation/actions/workflows/docs-ci.yml)
![Coverage](https://img.shields.io/badge/coverage-95%25-brightgreen)
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
![PyPI Version](https://img.shields.io/badge/pypi-v1.2.0-orange)

PyDataClean là thư viện Python siêu nhẹ giúp tự động xử lý giá trị khuyết thiếu
(Missing Values) và chuẩn hóa kiểu dữ liệu cho Pandas DataFrame chỉ với 1 dòng lệnh.

## ⚡ QuickStart (Minimal Working Example)

```python
from pydataclean import AutoCleaner
import pandas as pd

# 1. Khởi tạo dữ liệu mẫu
df = pd.DataFrame({"name": ["Alice", "Bob", None], "age": [25, None, 30]})

# 2. Làm sạch tự động trong 1 dòng lệnh
clean_df = AutoCleaner().fit_transform(df)
print(clean_df)
```

## 📦 Cài đặt

```bash
pip install pydataclean
```

## 📚 Tài liệu chi tiết

Đọc tài liệu đầy đủ tại: <https://ydragn.github.io/oss-docs-automation/>

## 🤝 Đóng góp

Vui lòng đọc [CONTRIBUTING.md](CONTRIBUTING.md) trước khi gửi Pull Request.

## 📜 Giấy phép

Dự án được phát hành theo giấy phép [MIT License](LICENSE).
