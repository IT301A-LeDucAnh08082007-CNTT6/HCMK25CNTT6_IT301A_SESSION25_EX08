# Phân tích lỗi: công cụ phát hiện hàm sửa dữ liệu đầu vào

## 1. Chạy tay với ai_cheapest

| Thời điểm                  | before[0] | args[0] | Cùng một danh sách? |
| ----------------------------- | --------- | ------- | ---------------------- |
| Sau dòng before = list(args) | `[30, 10, 20]` | `[30, 10, 20]` | Có (cùng tham chiếu) |
| Sau lời gọi hàm            | `[10, 20, 30]` | `[10, 20, 30]` | Có (cùng tham chiếu) |

## 2. Lỗi bản chụp không phải bản sao

- Phép so `old != new` luôn cho `False` vì `before = list(args)` chỉ tạo một `list` mới bên ngoài, còn các phần tử bên trong (như `list`, `dict`) vẫn trỏ tới **cùng đối tượng** với `args`. Khi `func(*args)` sửa `args[0]`, `before[0]` cũng bị biến đổi theo.
- Cần chụp từng tham số bằng bản sao thực sự: nếu là `list` thì dùng `list(arg)`, nếu là `dict` thì dùng `dict(arg)`, các kiểu khác giữ nguyên.

## 3. Lỗi chỉ xét tham số thứ nhất

- Lệnh `return "giữ nguyên dữ liệu"` đang thụt lề **bên trong** vòng lặp `for` (cùng mức với `if old != new:`).
- Hậu quả: ngay ở vòng lặp đầu tiên (`position = 0`), nếu tham số thứ nhất không bị sửa thì hàm `return "giữ nguyên dữ liệu"` luôn, không bao giờ kiểm tra tham số thứ hai trở đi.
- Phải đặt `return "giữ nguyên dữ liệu"` (kèm hậu tố lỗi nếu có) **ra ngoài** vòng lặp `for` (cùng mức thụt lề với `for`).

## 4. Lỗi đánh số

- Số thứ tự tham số đang đếm từ `0` vì `enumerate(zip(before, args))` mặc định `start=0`.
- Sửa thành `enumerate(zip(before, args), start=1)` để đếm từ `1`.

## 5. Hàm báo lỗi

- `ai_first([])` làm công cụ dừng vì `func(*args)` không được bọc trong `try ... except`, nên `IndexError` văng ra ngoài.
- Sau khi sửa, công cụ trả về: `"giữ nguyên dữ liệu (hàm báo IndexError)"`.
- Ví dụ hàm vừa sửa dữ liệu vừa báo lỗi:
  ```python
  def mutate_then_fail(lst):
      lst.append(1)
      raise ValueError("lỗi")
  ```
  Với `check_input(mutate_then_fail, ([],))`, kết quả mong đợi là: `"sửa tham số thứ 1: [] → [1] (hàm báo ValueError)"`.

## 6. Bốn hàm do AI viết

| Hàm | Có tác dụng phụ? | Dòng viết lại |
| ---- | -------------------- | ---------------- |
| `ai_cheapest(prices, k)` | Có (`prices.sort()` sửa `prices`) | `return sorted(prices)[:k]` |
| `ai_merge(day_orders, night_orders)` | Có (`day_orders.append(...)` sửa `day_orders`) | `return day_orders + night_orders` |
| `ai_restock(stock, code, quantity)` | Có (`stock[code] = ...` sửa `stock`) | `return {**stock, code: stock.get(code, 0) + quantity}` |
| `ai_first(prices)` | Không | Không cần sửa (`return prices[0]`) |

## 7. ai_merge với ca đêm rỗng

- `ai_merge([101, 102], [])` được báo `"giữ nguyên dữ liệu"` vì `night_orders` rỗng, vòng lặp `for order in night_orders:` không chạy lần nào nên `day_orders` không bị thay đổi.
- Điều này cho thấy việc chọn dữ liệu thử rất quan trọng: một bộ dữ liệu biên rỗng có thể **che giấu** tác dụng phụ của hàm; cần thử thêm dữ liệu có phần tử (`[201]`) để kích hoạt nhánh sửa dữ liệu.

## 8. Bộ dữ liệu thử

| Lời gọi | Kết quả mong đợi | Kết quả sau khi sửa |
| --------- | -------------------- | ---------------------- |
| `check_input(lambda a, b: b.append(1), ([1], [2]))` (sửa tham số thứ 2) | `'sửa tham số thứ 2: [2] → [2, 1]'` | `'sửa tham số thứ 2: [2] → [2, 1]'` |
| `check_input(lambda a, b: (a.append(1), b.append(2)), ([0], [0]))` (sửa cả 2 tham số) | `'sửa tham số thứ 1: [0] → [0, 1]'` | `'sửa tham số thứ 1: [0] → [0, 1]'` |
| `check_input(lambda x: x + 1, (5,))` (tham số không phải list) | `'giữ nguyên dữ liệu'` | `'giữ nguyên dữ liệu'` |
| `check_input(lambda: 42, ())` (hàm không có tham số) | `'giữ nguyên dữ liệu'` | `'giữ nguyên dữ liệu'` |
| `check_input(lambda a: (a.append(1), a.pop()), ([10],))` (sửa rồi trả lại như cũ) | `'giữ nguyên dữ liệu'` | `'giữ nguyên dữ liệu'` |
