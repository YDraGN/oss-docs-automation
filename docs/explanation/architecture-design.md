# Kiến trúc & Thuật toán

Trang này giải thích lý do đằng sau các quyết định thiết kế của PyDataClean.

## Vì sao mặc định dùng trung vị (median) thay vì trung bình (mean)?

Trung bình bị ảnh hưởng mạnh bởi giá trị ngoại lai. Ví dụ, cột thu nhập có một
giá trị rất lớn sẽ kéo trung bình lên cao, khiến các ô được điền không phản ánh
đúng phần lớn dữ liệu. Trung vị ổn định hơn trong trường hợp này.

Đổi lại, trung vị tốn chi phí tính toán hơn do cần sắp xếp dữ liệu. Với dữ liệu
rất lớn, người dùng có thể chọn `numeric_strategy="mean"` để tăng tốc.

## Vì sao trả về bản sao thay vì sửa trực tiếp?

`fit_transform` không thay đổi DataFrame gốc để tránh tác dụng phụ ngoài ý muốn,
giúp người dùng luôn so sánh được dữ liệu trước và sau khi làm sạch. Đánh đổi là
tốn thêm bộ nhớ cho bản sao.

## Vì sao dùng thuật toán IQR để phát hiện Outliers?

IQR (khoảng tứ phân vị) không giả định dữ liệu tuân theo phân phối chuẩn, nên phù
hợp với dữ liệu thực tế thường bị lệch, hơn so với phương pháp Z-score.
