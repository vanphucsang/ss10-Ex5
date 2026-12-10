# Phân tích lỗi: chồng phiếu xuất kho cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần push; head sau lần pop đầu

Sau ba lần `push("PX01")`, `push("PX02")`, `push("PX03")`, mỗi lần đều gắn nút mới vào trước `head` nên chuỗi nút là:

```text
head
 |
[PX03] -> [PX02] -> [PX01] -> None    (_size = 3)
```

- **Sau lần `pop()` đầu tiên của mã hiện tại**: hàm chỉ đọc `value = self.head.value` rồi `return value`, **không chuyển `self.head`** sang `self.head.next` và **không giảm `self._size`**. Do đó `head` **vẫn trỏ tới nút `PX03`** và `_size` vẫn là `3`.
- **Vì sao lần `pop()` tiếp theo vẫn ra `PX03`**: vì `self.head` không hề thay đổi, mọi lần gọi `pop()` hay `peek()` sau đó đều tiếp tục đọc `self.head.value` là `"PX03"`; `PX02` và `PX01` không bao giờ lên đỉnh để được xử lý.

## 2. Sửa pop; thứ tự các dòng

Trong `pop()`, cần thêm 2 dòng ngay sau khi đọc `value` và trước `return value`:

```python
def pop(self):
    if self.head is None:
        raise IndexError("ngăn xếp rỗng")
    value = self.head.value      # Bước 1: lưu lại giá trị nút đỉnh
    self.head = self.head.next   # Bước 2: chuyển head sang nút thứ hai
    self._size -= 1              # Bước 3: giảm số lượng phần tử
    return value
```

**Nếu đổi thứ tự "đọc giá trị" và "chuyển `head`"** (`self.head = self.head.next` trước `value = self.head.value`):
- Khi chồng có từ 2 phiếu trở lên: `self.head` đã trỏ sang nút thứ hai (`PX02`), nên đọc nhầm giá trị của nút đứng sau thay vì nút đỉnh (`PX03`) và làm mất luôn giá trị `PX03`.
- Khi chồng chỉ còn 1 phiếu: `self.head` bị đổi thành `None`, đến dòng `value = self.head.value` sẽ phát sinh lỗi `AttributeError: 'NoneType' object has no attribute 'value'`.

## 3. Nút PX03 cũ sau khi sửa

Sau khi `self.head = self.head.next` (chuyển `head` sang `PX02`) và `pop()` trả về chuỗi `"PX03"`:
- **Nút `Node("PX03")` cũ không còn bất kỳ biến hay nút nào tham chiếu tới** (bộ đếm tham chiếu — reference count — về `0`).
- **Python sẽ tự động thu hồi bộ nhớ** của đối tượng nút `Node("PX03")` thông qua cơ chế **Reference Counting / Garbage Collection** (chỉ chuỗi giá trị `"PX03"` được trả về cho nơi gọi `pop()`).

## 4. peek trả None

- **Sai đặc tả**: Đặc tả yêu cầu khi ngăn xếp rỗng, cả `pop()` và `peek()` đều phải báo `IndexError("ngăn xếp rỗng")`. Việc `peek()` trả về `None` vi phạm hợp đồng giao diện và không phân biệt được "chồng rỗng" với "phiếu có giá trị `None`".
- **Tình huống gây lỗi ở màn hình quầy**: Màn hình quầy hiển thị `"Phiếu tiếp theo: " + slips.peek()` hoặc gửi mã phiếu lên hệ thống in/cập nhật trạng thái đơn hàng `api.print_slip(slips.peek())`. Khi chồng rỗng mà `peek()` trả `None`, màn hình sẽ bị crash `TypeError: can only concatenate str (not "NoneType") to str` hoặc gửi yêu cầu in mã `None` gây lỗi dây chuyền thay vì bắt `IndexError` để hiện trạng thái "Hết phiếu".

## 5. Big-O; vì sao cần _size

| Thao tác | Độ phức tạp (Big-O) | Giải thích |
|---|---|---|
| `push(slip)` | $O(1)$ | Tạo 1 `Node` trỏ vào `head` cũ, cập nhật `head` và `_size += 1` |
| `pop()` | $O(1)$ | Đọc `head.value`, chuyển `head = head.next`, `_size -= 1` |
| `peek()` | $O(1)$ | Đọc trực tiếp `head.value` |
| `size()` | $O(1)$ | Trả về trực tiếp thuộc tính `self._size` |

**Vì sao cần `_size` thay vì đếm nút**: Nếu mỗi lần gọi `size()` phải duyệt từ `head` đến `None` để đếm, độ phức tạp sẽ là $O(n)$. Màn hình quầy cập nhật liên tục số phiếu còn lại; dùng biến `_size` (cộng 1 khi `push`, trừ 1 khi `pop`) giữ `size()` luôn là $O(1)$ chỉ với chi phí 1 số nguyên trong bộ nhớ.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Chồng 1 phiếu: `push("PX01")` → `peek()`, `pop()`, `is_empty()`, `size()` | `peek() == "PX01"`, `pop() == "PX01"`, `is_empty() == True`, `size() == 0` | Đúng như mong đợi |
| `pop()` trên chồng rỗng: `SlipStack().pop()` | Báo `IndexError("ngăn xếp rỗng")` | Đúng như mong đợi |
| `push` sau khi `pop` hết: `push("PX01")` → `pop()` → `push("PX02")` → `peek()`, `size()`, `pop()` | `peek() == "PX02"`, `size() == 1`, `pop() == "PX02"`, `is_empty() == True` | Đúng như mong đợi |
| `peek()` hai lần liên tiếp: `push("PX01")`, `push("PX02")` → `peek()`, `peek()`, `size()` | Cả hai lần đều trả `"PX02"`, `size() == 2` (không làm thay đổi chồng) | Đúng như mong đợi |

## 7. So sánh SlipStack và ArrayStack (list, đỉnh ở cuối)

| Tiêu chí | `SlipStack` (chuỗi nút, đỉnh ở `head`) | `ArrayStack` (`list` Python, đỉnh ở cuối) |
|---|---|---|
| `push` | $O(1)$ worst-case | $O(1)$ amortized (đôi khi $O(n)$ khi list đầy cần cấp phát mảng mới và sao chép) |
| `pop` | $O(1)$ worst-case | $O(1)$ amortized |
| `peek` | $O(1)$ | $O(1)$ |
| `size` | $O(1)$ (nhờ `_size`) | $O(1)$ (`len(list)`) |
| Bộ nhớ thêm | Mỗi phiếu cần cấp phát thêm 1 đối tượng `Node` chứa 1 con trỏ `next` (tốn bộ nhớ overhead theo từng phần tử, phân tán trên heap) | Lưu mảng con trỏ liên tiếp nên ít overhead trên mỗi phần tử và tận dụng cache CPU tốt hơn, nhưng có thể dư một phần dung lượng cấp phát sẵn (over-allocation) khi tăng kích thước |
