# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét
Danh sách có 4 đơn nên điều kiện `i < len(orders) - 1` là `i < 3`. Biến `i` chỉ chạy qua `0, 1, 2`. Đơn ở vị trí 3, mã `DH1004`, không được xét.
## 2. Bảng chạy tay lần tra DH0903

| Lượt | i | checked | Đơn đang xét    | Ghi chú                        |
|------|---|---------|-----------------|--------------------------------|
| 1    |0  |1        |`DH0901`, Đã giao|Không khớp; `i` tăng lên 1      |
| 2    |1  |1        |`DH0902`, Đã hủy | `continue` ngay; `i` vẫn bằng 1|
| 3    |1  |1        |`DH0902`, Đã hủy | Lặp lại mãi                    |

Vì sao vòng lặp không dừng: Từ lượt 2, `i` không thay đổi vì gặp đơn đã hủy và vòng lặp bị lặp vô hạn

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp
Lệnh `continue` làm bỏ qua `i += 1`. Cách sửa là luôn tăng `i` ở cuối mỗi lượt:

```python
checked += 1
if orders[i]["status"] != "Đã hủy" and orders[i]["code"] == code:
    return i, checked
i += 1
```
## 4. Đơn đã hủy có được cộng vào checked không
Trong mã cũ, đơn đã hủy không được cộng vào `checked` vì `continue` nằm trước lệnh `checked += 1`. Đây là sai quy định. Đơn đã hủy cũng phải được tính là 1 đơn đã xét.
## 5. Tra mã DH0902 phải trả về gì
Tra `DH0902` phải trả về:

```python
(None, 3)
```

Vì đơn có trạng thái `Đã hủy` được coi như không có, nên không được trả về vị trí 1.
## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất
Với `n` đơn:

- Tốt nhất là `1`, khi mã cần tìm ở đơn hợp lệ đầu tiên.
- Xấu nhất là `n`, khi mã không có hoặc ở cuối danh sách.
## 7. Ba bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có | | | |
| Mã không có | | | |
| Danh sách rỗng | | | |