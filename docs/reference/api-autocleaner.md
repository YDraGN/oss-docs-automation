# AutoCleaner API

```python
class pydataclean.AutoCleaner(null_values=None, numeric_strategy="median",
                              text_fill="unknown")
```

## Tham số khởi tạo

| Tham số | Kiểu | Mặc định | Mô tả |
| --- | --- | --- | --- |
| `null_values` | `list` hoặc `None` | `None` | Các giá trị được coi là Null |
| `numeric_strategy` | `str` | `"median"` | Cách điền cột số: `"mean"`, `"median"`, `"zero"` |
| `text_fill` | `str` | `"unknown"` | Giá trị điền cho cột chữ |

## Phương thức

### `fit_transform(data_frame)`

| Thành phần | Mô tả |
| --- | --- |
| Tham số | `data_frame` (`pandas.DataFrame`): dữ liệu đầu vào |
| Trả về | `pandas.DataFrame`: bản sao đã được làm sạch |
| Ngoại lệ | `TypeError`: đầu vào không phải DataFrame |
| Ngoại lệ | `ValueError`: `numeric_strategy` không hợp lệ |
