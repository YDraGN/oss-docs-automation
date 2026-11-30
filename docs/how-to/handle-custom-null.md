# Cách xử lý các giá trị Null tùy chỉnh

Hướng dẫn này dành cho trường hợp dữ liệu dùng ký hiệu riêng để biểu thị giá trị
thiếu, ví dụ `"N/A"`, `"-"` hoặc `-999`.

## Yêu cầu

Đã cài đặt PyDataClean và biết cách dùng `AutoCleaner` cơ bản.

## Các bước

1. Khai báo danh sách ký hiệu cần coi là Null qua tham số `null_values`:

    ```python
    from pydataclean import AutoCleaner

    cleaner = AutoCleaner(null_values=["N/A", "-", -999])
    ```

2. Chọn chiến lược điền giá trị cho cột số:

    ```python
    cleaner = AutoCleaner(null_values=["N/A", "-", -999], numeric_strategy="mean")
    ```

3. Áp dụng lên DataFrame:

    ```python
    clean_df = cleaner.fit_transform(df)
    ```

## Xem thêm

Danh sách đầy đủ tham số tại [AutoCleaner API](../reference/api-autocleaner.md).
