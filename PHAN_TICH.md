# Phân tích lỗi: hàng chờ đóng gói cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần enqueue (mã hiện tại)

- Sau `enqueue("TK101")`: `head -> TK101 -> None`, `tail -> TK101`.
- Sau `enqueue("TK102")`: nhánh `else:` gắn `TK101.next = TK102` nhưng **quên dời `tail`**, nên `head -> TK101 -> TK102 -> None`, còn `tail` vẫn trỏ ở **`TK101`**.
- Sau `enqueue("TK103")`: nhánh `else:` tiếp tục chạy `self.tail.next = node`, tức ghi đè `TK101.next = TK103`.
  - Chuỗi nút lúc này: `head -> TK101 -> TK103 -> None`, `tail -> TK101`.
  - Nút **`TK102`** bị trôi tự do (không còn nút nào trỏ tới) và biến mất khỏi chuỗi, trong khi `_size` vẫn bằng `3`. Khi lấy đơn thứ 3, `head` đã thành `None` nên gây `IndexError("hàng đợi rỗng")`.

## 2. Sửa enqueue; vì sao peek lộ lỗi; sửa peek

- **Sửa `enqueue`:** thêm `self.tail = node` trong nhánh `else:` để `tail` luôn tiến theo nút cuối vừa thêm:

```python
        else:
            self.tail.next = node
            self.tail = node
```

- **Vì sao sau khi sửa `enqueue`, `peek()` lại trả sai đơn:** Trong mã gốc, `peek()` trả về `self.tail.value` (đơn ở cuối hàng) thay vì `self.head.value`. Trước đây do `tail` bị kẹt ở `TK101` nên `peek()` tình cờ trả ra đúng `TK101`; khi `enqueue` đã dời `tail` đúng sang `TK103` thì `peek()` lại trả nhầm `TK103` (đơn mới vào) thay vì `TK101` (đơn đầu hàng).
- **Sửa `peek`:** trả về giá trị ở đầu hàng `self.head.value`.

## 3. Hàng rỗng rồi thêm 2 đơn

Nếu đã sửa `enqueue` và `peek` nhưng **chưa sửa `dequeue`** (`self.head = self.head.next` mà chưa đặt lại `self.tail`):

| Bước | head | tail | Chuỗi nút |
|---|---|---|---|
| Ban đầu (3 đơn) | `TK101` | `TK103` | `TK101 -> TK102 -> TK103 -> None` |
| `dequeue()` -> `TK101` | `TK102` | `TK103` | `TK102 -> TK103 -> None` |
| `dequeue()` -> `TK102` | `TK103` | `TK103` | `TK103 -> None` |
| `dequeue()` -> `TK103` | `None` | `TK103` (treo ở nút cũ!) | `(head là None)` |
| `enqueue("TK104")` | `None` | `TK104` | `TK103 -> TK104 -> None` (tách khỏi `head`) |
| `enqueue("TK105")` | `None` | `TK105` | `TK103 -> TK104 -> TK105 -> None` (`head` vẫn `None`) |

Vì `head` vẫn là `None`, lần `dequeue()` tiếp theo báo `IndexError("hàng đợi rỗng")` dù vừa thêm `TK104`, `TK105`.

## 4. Sửa dequeue; tail is None

- Trong `dequeue()`, ngay sau `self.head = self.head.next`, nếu `self.head is None` thì phải đưa `self.tail` về `None`:

```python
        self.head = self.head.next
        if self.head is None:
            self.tail = None
```

- **Vì sao `enqueue` dựa vào `self.tail is None` để nhận biết hàng rỗng:** Hàng rỗng hợp lệ luôn thỏa bất biến `self.head is None` và `self.tail is None` đồng thời. Khi `dequeue()` đưa `head` về `None` cũng đồng bộ đưa `tail` về `None`, nên `if self.tail is None:` trong `enqueue` luôn nhận diện chính xác trạng thái rỗng để gán cả `head` và `tail` cho nút mới.

## 5. Big-O; nếu không có tail

| Thao tác | Big-O (có `head` và `tail`) |
|---|---|
| `enqueue` | `O(1)` |
| `dequeue` | `O(1)` |
| `peek` | `O(1)` |
| `size` | `O(1)` |

- **Nếu không có `tail`:** Mỗi lần `enqueue` phải duyệt từ `head` đi qua hết toàn bộ `n` nút để tìm nút cuối rồi mới nối nút mới, nên `enqueue` tốn **`O(n)`**.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hàng 1 đơn: `enqueue("D1")`, `peek()`, `dequeue()`, `size()` | `'D1'`, `'D1'`, `0`, `head is None`, `tail is None` | `'D1'`, `'D1'`, `0`, `None`, `None` |
| Lấy hết rồi thêm lại: `enqueue("A")`, `dequeue()`, `enqueue("B")`, `enqueue("C")`, `dequeue()`, `dequeue()` | `'B'`, `'C'`, `size() == 0` | `'B'`, `'C'`, `0` |
| `peek` khi rỗng: `PackingQueue().peek()` | Báo `IndexError("hàng đợi rỗng")` | Báo `IndexError("hàng đợi rỗng")` |
| Thêm xen kẽ lấy: `enqueue("1")`, `enqueue("2")`, `dequeue()`, `enqueue("3")`, `dequeue()`, `dequeue()` | `'1'`, `'2'`, `'3'`, `size() == 0` | `'1'`, `'2'`, `'3'`, `0` |

## 7. Vì sao test kiểm tra q.tail is None ngay sau khi lấy hết

Khi vừa lấy nút cuối cùng ra khỏi hàng, bản thân giá trị trả về của `dequeue()` lúc đó vẫn đúng, nhưng nếu quên đưa `tail` về `None` thì con trỏ `tail` bị treo ở nút cũ đã bị gỡ (phá vỡ bất biến hàng rỗng). Hậu quả chỉ phát sinh ở lần `enqueue` tiếp theo khi `enqueue` tưởng hàng chưa rỗng và nối nút mới vào nút treo đó trong khi `head` vẫn là `None`. Vì vậy kiểm tra `q.tail is None` ngay sau khi lấy hết giúp bắt trực tiếp lỗi bất biến con trỏ ở trường hợp biên.
