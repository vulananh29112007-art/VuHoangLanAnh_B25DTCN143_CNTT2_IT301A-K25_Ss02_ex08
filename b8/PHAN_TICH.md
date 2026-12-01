# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

Với `7` đơn và `size = 3`, `7 // 3` bằng `2` (chia lấy phần nguyên làm tròn xuống, nên bị thiếu 1 trang cho đơn dư cuối cùng).

| Số đơn | n_orders // size | Số trang đúng |
|---|---|---|
| 6 | 2 | 2 |
| 7 | 2 | 3 |
| 0 | 0 | 0 |

Công thức làm tròn lên: `(n_orders + size - 1) // size` (khi `n_orders > 0` và `size > 0`; nếu `n_orders <= 0` thì trả về `0`).
- Kiểm tra: `(6 + 3 - 1) // 3 = 8 // 3 = 2`; `(7 + 3 - 1) // 3 = 9 // 3 = 3`; `(0 + 3 - 1) // 3 = 2 // 3 = 0`.

## 2. start của trang 1 và công thức đúng

- Với `page = 1` và `size = 3`, mã hiện tại tính `start = 1 * 3 = 3`, nên bị bỏ qua 3 đơn đầu tiên ở vị trí `0, 1, 2` trong `newest_first`.
- Đơn mới nhất nằm ở vị trí **`0`** trong `newest_first`.
- Vì số trang đánh số từ `1`, trang `page` phải bỏ qua `(page - 1) * size` đơn trước đó, nên công thức đúng trên `newest_first` là `start = (page - 1) * size`.

## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra

- Vì với `page = 0`, `start = 0 * 3 = 0`, nên `newest_first[0:3]` lấy đúng 3 đơn mới nhất thay vì báo trang không hợp lệ.
- Cần kiểm tra điều kiện trang hợp lệ trước khi lấy đơn: `page < 1` (trang `0` hoặc số âm), `size <= 0`, danh sách `orders` rỗng, hoặc `page` vượt quá tổng số trang (tức vị trí bắt đầu vượt ra ngoài phạm vi danh sách) thì trả về `[]`.

## 4. Bộ nhớ phụ của orders[::-1]

- Với khách có 50.000 đơn, lát cắt `orders[::-1]` tạo thêm một list mới gồm **50.000 phần tử**.
- Bộ nhớ phụ của `get_page` hiện tại là **O(n)** (với `n` là tổng số đơn hàng).

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2

- Vì `orders` xếp từ cũ đến mới (`len(orders) - 1` là đơn mới nhất), sau khi bỏ qua `(page - 1) * size` đơn mới hơn, đơn mới nhất của trang `page` nằm ở vị trí:
  `start = len(orders) - 1 - (page - 1) * size`
- Ta duyệt ngược chỉ số `i` từ `start` giảm dần tới `max(-1, start - size)` (không lấy `stop`), tối đa `size` phần tử.
- Chạy tay với trang `2` (`orders` có 7 đơn từ `"DH8001"` đến `"DH8007"`, `size = 3`):
  `start = 7 - 1 - (2 - 1) * 3 = 3`, `stop = max(-1, 3 - 3) = 0`.

| Lượt | i | Đơn thêm vào kết quả |
|---|---|---|
| 1 | 3 | `DH8004` |
| 2 | 2 | `DH8003` |
| 3 | 1 | `DH8002` |

Kết quả trả về: `['DH8004', 'DH8003', 'DH8002']`.

## 6. Bảng độ phức tạp

| | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa | O(n) | O(n) |
| Sau khi sửa | O(size) | O(size) |
