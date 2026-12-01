# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét

- Với 4 đơn, `len(orders) - 1` bằng 3 nên điều kiện `i < 3` chỉ cho `i` chạy qua 0, 1, 2.
- Đơn cuối không bao giờ được xét, vì khi `i = 3` thì `3 < 3` sai và vòng lặp kết thúc.

## 2. Bảng chạy tay lần tra DH0903

Danh sách `week` có 3 đơn, điều kiện lặp hiện tại là `i < 2`. Trước vòng lặp: `i = 0`, `checked = 0`.

| Lượt | i (sau lượt) | checked (sau lượt) | Đơn đang xét                  | Ghi chú                                                         |
| ---- | ------------ | ------------------ | ----------------------------- | --------------------------------------------------------------- |
| 1    | 1            | 1                  | orders[0]: DH0901 ("Đã giao") | Không hủy, khác mã DH0903, tăng `checked` và `i`.               |
| 2    | 1            | 1                  | orders[1]: DH0902 ("Đã hủy")  | `continue` chạy ngay, bỏ qua `checked += 1` và `i += 1`.        |
| 3    | 1            | 1                  | orders[1]: DH0902 ("Đã hủy")  | Xét lại orders[1], `continue` lại chạy; các lượt sau lặp y hệt. |

- Từ lượt 2 trở đi, `i` luôn bằng 1.
- Vòng lặp không dừng vì `continue` nhảy về đầu vòng lặp mà không qua `i += 1`, nên `i < 2` luôn đúng.

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp

- Dòng gây lỗi là `continue` trong nhánh `if orders[i]["status"] == "Đã hủy":`.
- Cách viết lại: bỏ `continue`, bỏ qua đơn "Đã hủy" bằng điều kiện kết hợp, để mọi đơn được đọc đều tăng `checked` và mọi lượt chưa trả về kết quả đều tăng `i`:

```python
"""Tra cứu đơn hàng theo mã trên Shopee."""


def find_order(orders, code):
    # Trả về (vị trí của đơn có mã code, số đơn đã xét).
    # Đơn "Đã hủy" coi như không có. Không tìm thấy thì trả về (None, số đơn đã xét).
    i = 0
    checked = 0
    while i < len(orders):
        checked += 1
        if orders[i]["status"] != "Đã hủy" and orders[i]["code"] == code:
            return i, checked
        i += 1
    return None, checked


if __name__ == "__main__":
    today = [
        {"code": "DH1001", "status": "Đang giao"},
        {"code": "DH1002", "status": "Đã giao"},
        {"code": "DH1003", "status": "Chờ lấy hàng"},
        {"code": "DH1004", "status": "Đang giao"},
    ]
    print("Tra DH1002:", find_order(today, "DH1002"))
    print("Tra DH1004:", find_order(today, "DH1004"))
    print("Tra DH9999:", find_order(today, "DH9999"))
    print("Danh sách rỗng:", find_order([], "DH1001"))

    week = [
        {"code": "DH0901", "status": "Đã giao"},
        {"code": "DH0902", "status": "Đã hủy"},
        {"code": "DH0903", "status": "Đang giao"},
    ]
    print("Tra DH0903:", find_order(week, "DH0903"))
    print("Tra DH0902:", find_order(week, "DH0902"))
```

## 4. Đơn đã hủy có được cộng vào checked không

- Trong mã hiện tại, không.
- Lý do: `continue` nằm trước `checked += 1`, nên gặp đơn hủy là nhảy sang lượt sau ngay.

## 5. Tra mã DH0902 phải trả về gì

- Tra DH0902 trên `week` (3 đơn) phải trả về `(None, 3)`.
- Đơn "Đã hủy" coi như không tồn tại, nên hàm bỏ qua nó, xét nốt DH0903 (đã xét 3 đơn) rồi trả về `None`.

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất

Khi khách có n đơn:

- Tốt nhất: xét 1 đơn, khi đơn cần tìm ở vị trí đầu (`i = 0`) và không bị hủy.
- Xấu nhất: xét n đơn, khi hàm phải duyệt hết danh sách:
  1. Đơn hợp lệ cần tìm ở vị trí cuối (`i = n - 1`).
  2. Mã cần tìm không có trong danh sách.
  3. Mã cần tìm chỉ thuộc về đơn "Đã hủy".

## 7. Ba bộ dữ liệu thử

Dùng `today` (4 đơn hoạt động: DH1001..DH1004), `week` (3 đơn, DH0902 ở vị trí 1 là "Đã hủy", sau đó là DH0903) và danh sách rỗng `[]`:

| Bộ             | Dữ liệu                                                                                | Kết quả mong đợi       | Kết quả sau khi sửa    |
| -------------- | -------------------------------------------------------------------------------------- | ---------------------- | ---------------------- |
| Mã có          | `find_order(today, "DH1004")` (đơn cuối) và `find_order(week, "DH0903")` (sau đơn hủy) | (3, 4) và (2, 3)       | (3, 4) và (2, 3)       |
| Mã không có    | `find_order(today, "DH9999")` (mã lạ) và `find_order(week, "DH0902")` (đơn hủy)        | (None, 4) và (None, 3) | (None, 4) và (None, 3) |
| Danh sách rỗng | `find_order([], "DH1001")`                                                             | (None, 0)              | (None, 0)              |