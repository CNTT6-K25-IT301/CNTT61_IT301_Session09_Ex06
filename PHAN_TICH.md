# Phân tích lỗi: Hàng chờ đóng gói Tiki cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần enqueue

Sau ba lần enqueue TK101, TK102, TK103, chuỗi nút của code hiện tại thực tế là:

```text
head
 |
 v
[TK101 | next] -> [TK103 | None]
   ^
   |
 tail

TK102: bị mất liên kết
```

Nguyên nhân:

Trong `enqueue()`, code có lệnh:

```python
self.tail.next = node
```

Nhưng lại thiếu lệnh:

```python
self.tail = node
```

Vì vậy, `tail` luôn trỏ đến TK101. Khi thêm TK103, chương trình ghi đè `next` của TK101 từ TK102 thành TK103.

Nút TK102 không còn được liên kết với hàng đợi nên bị mất khỏi chuỗi.

## 2. Sửa enqueue; vì sao peek trả sai đơn?

Code `enqueue()` sau khi sửa:

```python
def enqueue(self, order):
    node = Node(order)

    if self.tail is None:
        self.head = node
        self.tail = node
    else:
        self.tail.next = node
        self.tail = node

    self._size += 1
```

Sau mỗi lần thêm đơn, phải cập nhật `tail` để trỏ đến nút mới nhất.

Sau khi sửa enqueue, chuỗi nút sẽ là:

```text
head                              tail
 |                                  |
 v                                  v
[TK101] -> [TK102] -> [TK103] -> None
```

Lỗi trong `peek()`:

Code cũ:

```python
return self.tail.value
```

Hàng đợi hoạt động theo nguyên tắc FIFO (First In, First Out), nghĩa là đơn vào trước được xử lý trước.

Do đó, `peek()` phải xem đơn ở đầu hàng, không phải đơn cuối hàng.

Code sửa:

```python
def peek(self):
    if self.head is None:
        raise IndexError("hàng đợi rỗng")
    return self.head.value
```

## 3. Hàng rỗng rồi thêm 2 đơn

Sau khi sửa enqueue và peek, xét hàng đợi có TK101, TK102, TK103.

Thực hiện ba lần dequeue để lấy hết đơn.

Sau lần dequeue cuối cùng lấy TK103:

```text
head = None
tail = TK103
```

Lúc này `head` đã bằng `None` nhưng `tail` vẫn trỏ đến nút TK103 nếu chưa sửa dequeue.

Khi enqueue TK104, chương trình có thể nối TK104 vào nút cũ nhưng `head` vẫn là `None`. Vì vậy hàng đợi không hoạt động đúng.

Cần sửa `dequeue()`:

```python
def dequeue(self):
    if self.head is None:
        raise IndexError("hàng đợi rỗng")

    value = self.head.value
    self.head = self.head.next
    self._size -= 1

    if self.head is None:
        self.tail = None

    return value
```

Sau khi sửa, khi lấy hết đơn:

```text
head = None
tail = None
_size = 0
```

Tiếp theo enqueue TK104:

```text
head
 |
 v
[TK104 | None]
 ^
 |
tail
```

Enqueue TK105:

```text
head                       tail
 |                           |
 v                           v
[TK104] -> [TK105] -> None
```

Khi đó hai đơn mới được thêm đúng vị trí và xử lý theo thứ tự TK104, TK105.

## 4. Sửa dequeue; vì sao enqueue dựa vào tail is None?

Khi dequeue lấy hết đơn, phải cập nhật cả `head` và `tail` về `None`.

Lý do:

- `head` là đầu hàng đợi.
- `tail` là cuối hàng đợi.
- Khi không còn đơn nào, cả hai phải cùng bằng `None`.

`enqueue()` dựa vào `tail is None` để nhận biết hàng đợi đang rỗng.

Nếu `tail is None`, nút mới sẽ đồng thời trở thành `head` và `tail`.

Nếu `tail` vẫn còn trỏ đến nút cũ sau khi lấy hết đơn, chương trình sẽ nối đơn mới vào vị trí không còn thuộc hàng đợi và có thể làm mất đơn mới.

## 5. Big-O của bốn thao tác

| Phương thức | Big-O | Giải thích |
|---|---|---|
| `enqueue()` | O(1) | Thêm nút mới trực tiếp vào cuối bằng tail. |
| `dequeue()` | O(1) | Lấy nút đầu và chuyển head sang nút tiếp theo. |
| `peek()` | O(1) | Đọc giá trị tại head. |
| `size()` | O(1) | Trả về biến _size. |

Nếu không có `tail`, mỗi lần enqueue phải duyệt từ `head` đến nút cuối cùng để nối nút mới.

Do đó, enqueue sẽ có độ phức tạp O(n) thay vì O(1).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hàng có 1 đơn TK101, thực hiện dequeue | Trả về TK101, hàng rỗng, size = 0, head = None, tail = None. | Đạt |
| Thêm TK101, lấy hết rồi thêm TK104 | TK104 trở thành đơn đầu và cuối hàng, dequeue trả về TK104. | Đạt |
| Hàng rỗng, thực hiện peek | Báo IndexError("hàng đợi rỗng"). | Đạt |
| Thêm TK101, TK102, lấy TK101, thêm TK103 | Hàng còn TK102, TK103; dequeue lần lượt trả về TK102 rồi TK103. | Đạt |

### Vì sao test kiểm tra q.tail is None ngay sau khi lấy hết?

Vì khi lấy hết đơn, cả `head` và `tail` đều phải bằng `None`.

Mặc dù dequeue có thể trả về đúng mã đơn cuối cùng nhưng nếu không cập nhật `tail`, cấu trúc hàng đợi vẫn sai.

Test kiểm tra `q.tail is None` để đảm bảo trạng thái hàng đợi thực sự rỗng và có thể enqueue đơn mới bình thường.

## 7. Kết luận

Nguyên nhân chính của lỗi là enqueue không cập nhật tail sau khi thêm nút mới, khiến các nút trước đó bị mất liên kết.

Ngoài ra, peek đọc sai vị trí vì sử dụng tail thay vì head. Dequeue cũng cần cập nhật tail về None khi lấy hết đơn.

Sau khi sửa ba phương thức, hàng đợi hoạt động đúng nguyên tắc FIFO (First In, First Out), đảm bảo đơn vào trước được đóng gói trước.