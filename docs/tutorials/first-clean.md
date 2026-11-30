# Bài học đầu tiên: Làm sạch DataFrame trong 5 phút

Trong bài này, bạn sẽ cài đặt PyDataClean và làm sạch một bảng dữ liệu nhỏ.
Không cần kiến thức trước về xử lý dữ liệu.

## Bước 1: Cài đặt thư viện

```bash
pip install pydataclean
```

## Bước 2: Tạo dữ liệu mẫu có giá trị thiếu

```python
import pandas as pd

df = pd.DataFrame({"name": ["Alice", "Bob", None], "age": [25, None, 30]})
print(df)
```

Bạn sẽ thấy hai ô hiển thị `None` và `NaN`.

## Bước 3: Làm sạch dữ liệu

```python
from pydataclean import AutoCleaner

clean_df = AutoCleaner().fit_transform(df)
print(clean_df)
```

## Kết quả

Các ô trống đã được điền tự động: cột số dùng giá trị trung vị, cột chữ dùng
giá trị `"unknown"`.

Chúc mừng, bạn đã hoàn thành bài học đầu tiên! Tiếp theo, hãy xem
[cách tùy chỉnh giá trị Null](../how-to/handle-custom-null.md).
