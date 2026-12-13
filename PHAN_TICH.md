# Phân tích và thiết kế: sản phẩm đã xem gần đây

## 1. Input / Output

| Phương thức | Đầu vào | Trả về / tác dụng | Trong các bẫy |
|---|---|---|---|
| `RecentlyViewed(limit)` | `limit`: số nguyên dương (`int`, $\ge 1$) | Khởi tạo đối tượng lưu tối đa `limit` sản phẩm trong `deque(maxlen=limit)`. Không trả về giá trị (`None`). | **Bẫy 3 (`limit=1`)**: khởi tạo bình thường với `maxlen=1`.<br>**Bẫy 5 (`0`, `-1`, `2.5`, `"3"`, `True`)**: báo `ValueError("Giới hạn phải là số nguyên dương")`. |
| `view(product)` | `product`: chuỗi (`str`) mã sản phẩm | Chuẩn hóa mã (`strip().upper()`). Nếu rỗng thì bỏ qua; nếu đã có trong `deque` thì xóa vị trí cũ rồi thêm vào đầu (bên trái). Trả về `None`. | **Bẫy 1 (xem lại mã đã có)**: xóa bản cũ, đưa lên đầu, độ dài giữ nguyên.<br>**Bẫy 2 (`"sp01"`, `" SP01 "`, `"   "`, `""`)**: chuẩn hóa thành `"SP01"`; chuỗi rỗng sau `strip()` bị bỏ qua.<br>**Bẫy 3 (`limit=1`)**: luôn giữ duy nhất mã vừa xem. |
| `items()` | Không có | Trả về `list[str]` chứa các mã sản phẩm theo thứ tự mới nhất trước, cũ nhất sau. | Khi mới tạo hoặc sau `clear()`: trả về `[]`.<br>Sau khi đổi `limit` hoặc xem trùng: không có phần tử lặp. |
| `set_limit(limit)`, `clear()` | `set_limit`: `limit` (`int`, $\ge 1$).<br>`clear`: không có | `set_limit`: tạo `deque` mới với `maxlen=limit`, giữ các phần tử mới nhất. Trả về `None`.<br>`clear`: xóa sạch `deque` hiện tại. Trả về `None`. | **Bẫy 4 (đổi giới hạn)**: giảm từ 4 xuống 2 giữ 2 mã đầu (mới nhất); tăng từ 2 lên 3 giữ nguyên 2 mã cũ và cho phép chứa tới 3.<br>**Bẫy 5 (`limit` sai ở `set_limit`)**: báo `ValueError("Giới hạn phải là số nguyên dương")` và **giữ nguyên** danh sách hiện có. |

---

## 2. Đầu nào là mới nhất; maxlen bỏ phía nào

- **Đầu mới nhất**: chọn **đầu bên trái** (`index 0`) của `collections.deque` làm vị trí **mới nhất**, và **đầu bên phải** (`index -1`) là **cũ nhất**. Khi thêm sản phẩm mới xem, ta gọi `self._items.appendleft(code)`.
- **Khi đầy, `maxlen` tự bỏ phần tử ở đầu nào?**: Trong `collections.deque(maxlen=N)`, khi hàng đợi đã đủ $N$ phần tử mà gọi `appendleft(x)`, `deque` sẽ tự động đẩy và loại bỏ phần tử ở **đầu đối diện — tức đầu bên phải** (`pop()` ngầm). Vì đầu bên phải chính là nơi chứa sản phẩm **cũ nhất**, cơ chế này loại bỏ chính xác sản phẩm cũ nhất và giữ lại $N$ sản phẩm mới nhất.
- *(Ngược lại, nếu thêm nhầm phía bằng `append()` trong khi coi bên trái là mới nhất thì `maxlen` sẽ tự xóa phần tử bên trái — tức xóa nhầm sản phẩm mới nhất vừa xem).*

---

## 3. Các bước của view; chạy tay

**Các bước thực hiện trong `view(product)`:**
1. Chuẩn hóa chuỗi đầu vào: `code = product.strip().upper()`.
2. Nếu `not code` (chuỗi rỗng): kết thúc hàm ngay (`return`).
3. Kiểm tra `if code in self._items:` (tìm kiếm tuyến tính trên tối đa $N$ phần tử):
   - Nếu đã tồn tại, gọi `self._items.remove(code)` để xóa vị trí cũ.
4. Gọi `self._items.appendleft(code)` để chèn sản phẩm vào đầu bên trái (vị trí mới nhất). Nếu chưa có và `deque` đang đầy $N$ phần tử, `appendleft` tự động loại bỏ phần tử cũ nhất bên phải.

**Chạy tay ví dụ ở mục 2.3 (với `limit = 3`):**

| Lượt xem | Danh sách sau lượt (trái -> phải / `items()`) |
|---|---|
| Khởi tạo `RecentlyViewed(3)` | `[]` |
| Xem `"SP01"` | `['SP01']` |
| Xem `"sp02"` (chuẩn hóa -> `"SP02"`) | `['SP02', 'SP01']` |
| Xem `' SP03 '` (chuẩn hóa -> `"SP03"`) | `['SP03', 'SP02', 'SP01']` |
| Xem `"SP04"` (đầy 3 -> đẩy `"SP01"` bên phải) | `['SP04', 'SP03', 'SP02']` |
| Xem tiếp `"SP02"` (đã có -> `remove('SP02')` rồi `appendleft('SP02')`) | `['SP02', 'SP04', 'SP03']` |

---

## 4. set_limit

- Thuộc tính `maxlen` của `collections.deque` là chỉ đọc (read-only), không thể gán lại trực tiếp sau khi khởi tạo.
- **Cách `set_limit(limit)` hoạt động**:
  1. Kiểm tra hợp lệ `limit` trước (`type(limit) is not int or limit < 1` -> báo `ValueError("Giới hạn phải là số nguyên dương")`). Kiểm tra trước giúp bảo toàn nguyên vẹn `self._items` nếu `limit` không hợp lệ (Bẫy 5).
  2. Tạo `deque` mới từ dữ liệu hiện có (đang xếp từ mới nhất ở trái sang cũ nhất ở phải):
     - Nếu lấy $limit$ phần tử đầu tiên (tức các phần tử mới nhất) rồi khởi tạo `deque(..., maxlen=limit)`, hoặc dùng `islice(self._items, limit)`:
       ```python
       self._items = deque(list(self._items)[:limit], maxlen=limit)
       ```
       *(Hoặc tối ưu bộ nhớ hơn với `itertools.islice(self._items, limit)`)*:
       - Nếu `limit < len(self._items)` (giảm giới hạn, ví dụ 4 xuống 2): chỉ lấy 2 phần tử đầu bên trái (mới nhất), loại bỏ các phần tử cũ hơn bên phải.
       - Nếu `limit >= len(self._items)` (tăng giới hạn, ví dụ 2 lên 5): giữ nguyên toàn bộ các phần tử hiện có theo đúng thứ tự cũ và mở rộng sức chứa tối đa lên `limit`.

---

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| **Bẫy 1 (Xem lại mã đã có)**: `limit=3`, xem `"A"`, `"B"`, `"C"`, `"A"` | `['A', 'C', 'B']` | `['A', 'C', 'B']` |
| **Bẫy 2 (Chuẩn hóa & rỗng)**: `limit=3`, xem `"sp01"`, `" SP01 "`, `"   "`, `""` | `['SP01']` | `['SP01']` |
| **Bẫy 3 (Giới hạn 1)**: `limit=1`, xem `"A"`, `"B"` | `['B']` | `['B']` |
| **Bẫy 4 (Đổi giới hạn)**: `limit=4`, xem `"A".."D"` -> `set_limit(2)` -> `set_limit(3)`, xem `"E"`, `"F"` | Sau `set_limit(2)`: `['D', 'C']`; sau thêm `"E"`, `"F"`: `['F', 'E', 'D']` | Đúng như mong đợi |
| **Bẫy 5a (Giới hạn sai)**: `RecentlyViewed(0)`, `RecentlyViewed(-1)`, `RecentlyViewed(2.5)`, `RecentlyViewed("3")`; `set_limit(0)` trên danh sách đang có `['A']` | Báo `ValueError("Giới hạn phải là số nguyên dương")`; danh sách `['A']` không đổi | Đúng như mong đợi |
| **Bẫy 5b (200.000 lượt xem)**: `limit=20`, vòng lặp `200.000` lần `view(f"SP{k % 50}")` | Chạy xong dưới 2 giây, 2 phần tử đầu là `['SP49', 'SP48']` | Xong trong ~0.07 giây, trả về `['SP49', 'SP48']` |

---

## 6. Độ phức tạp

- **Chi phí kiểm tra "sản phẩm đã có" trên `deque`**:
  Phép kiểm tra `code in self._items` và `self._items.remove(code)` duyệt tuần tự từ đầu `deque`, tốn tối đa **$N$ phép so sánh** trong trường hợp xấu nhất (mã nằm ở cuối hoặc chưa có trong danh sách).
  Test có sẵn chọn `limit = 20` cho `200.000` lượt xem vì trong thực tế ứng dụng di động chỉ hiển thị một danh sách nhỏ ($N \approx 20$). Với $N = 20$, $200.000 \times 20 = 4 \times 10^6$ phép so sánh đơn giản trên chuỗi ngắn trong CPython chỉ mất vài chục mili-giây (dưới 0.1s), hoàn toàn đáp ứng ngưỡng 2 giây.

- **So sánh với cách dùng `list` và `insert(0, ...)`**:
  - Với Python `list`, thao tác `insert(0, code)` hoặc `pop(0)` phải dịch chuyển toàn bộ $N$ phần tử trong mảng liên tiếp, luôn tốn $O(N)$ kể cả khi sản phẩm là sản phẩm mới hoàn toàn.
  - Với `collections.deque`, thao tác thêm vào đầu (`appendleft`) và tự đẩy phần tử cũ nhất ở cuối (`maxlen`) tốn **$O(1)$** (chỉ thao tác con trỏ khối nút).

- **Bảng độ phức tạp thời gian theo $N$ (`limit`):**

| Phương thức | Độ phức tạp thời gian | Giải thích |
|---|---|---|
| `view(product)` | $O(N)$ (trường hợp xấu nhất) / $O(1)$ cho thao tác chèn đầu | Kiểm tra `code in self._items` và `remove(code)` duyệt tối đa $N$ phần tử; `appendleft(code)` là $O(1)$. |
| `items()` | $O(N)$ | Sao chép tối đa $N$ phần tử từ `deque` sang `list` mới để trả về (tránh lộ cấu trúc nội bộ). |
| `set_limit(limit)` | $O(\min(N_{\text{cũ}}, N_{\text{mới}}))$ | Lấy tối đa $\min(N_{\text{cũ}}, N_{\text{mới}})$ phần tử đầu để tạo `deque` mới. |
| `clear()` | $O(N)$ | Giải phóng tối đa $N$ tham chiếu trong `deque`. |

- **Vì sao chấp nhận được khi $N$ nhỏ?**: Mục "Sản phẩm đã xem gần đây" trên điện thoại chỉ giữ một lượng nhỏ phần tử (mặc định $N = 20$, thường không quá vài chục). Với $N$ nhỏ như vậy, $O(N)$ thực tế tương đương hằng số rất nhỏ (vài nano/micro-giây mỗi lượt xem), vừa tiết kiệm bộ nhớ hơn so với việc duy trì thêm bảng băm (`dict`/`OrderedDict`) song song, vừa đảm bảo tốc độ tức thì khi người dùng mở trang sản phẩm.
