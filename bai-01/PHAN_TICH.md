# Phân tích và thiết kế: tra cứu kho trang sức PNJ

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem kho** | Chọn `"1"` (`str`) | Từng dòng `<vị trí>. <mã> \| <tên>` với vị trí từ `0` | Kho rỗng (bẫy 3): in `Kho rỗng.` |
| **2. Tra mã sản phẩm** | Chọn `"2"`, nhập `code` (`str`, không phân biệt hoa/thường) | `Tìm thấy <mã> \| <tên> ở vị trí <i> (<k> lần xét)` hoặc `Không có <mã> (<k> lần xét)` | - Mã đầu/cuối (bẫy 1): tìm thấy sau `3` lần xét<br>- Mã không có (bẫy 2): `Không có <mã> (<k> lần xét)`<br>- Kho rỗng (bẫy 3): `Không có <mã> (0 lần xét)`<br>- Sai định dạng mã: `Lỗi: Mã sản phẩm phải có dạng PNJ và 4 chữ số` |
| **3. Thêm sản phẩm** | Chọn `"3"`, nhập `code` (`str`), `name` (`str`, 1–30 ký tự) | `Đã thêm <mã> ở vị trí <i>` (chèn đúng thứ tự tăng dần) | - Kho rỗng (bẫy 3): thêm ở vị trí `0`<br>- Nhỏ/lớn hơn mọi mã (bẫy 4): vào vị trí `0` / cuối `len(items)`<br>- Mã sai dạng: `Lỗi: Mã sản phẩm phải có dạng PNJ và 4 chữ số`<br>- Mã trùng: `Lỗi: Mã sản phẩm đã có: <mã>`<br>- Tên rỗng hoặc > 30 ký tự: `Lỗi: Tên sản phẩm phải có từ 1 đến 30 ký tự` |
| **4. Thoát** | Chọn `"4"` (`str`) | `Kho có <n> sản phẩm. Tạm biệt!` | Chọn khác `1–4`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` và quay lại menu |

---

## 2. Luồng chương trình

1. Khởi tạo danh sách `items = make_stock()` (đã sắp xếp tăng dần theo mã).
2. Lặp vô hạn `while True`:
   - Gọi `show_menu()` để in menu 4 chức năng.
   - Đọc `choice = input("Chọn chức năng (1-4): ").strip()`.
   - Nếu `choice == "1"`: duyệt `items` in `<i >. <mã> | <tên>` (nếu rỗng in `Kho rỗng.`).
   - Nếu `choice == "2"`: đọc mã, chuẩn hóa qua `check_code(raw_code)` (nếu `ValueError` in `Lỗi: <thông báo>`); gọi `find_item(items, code)` lấy `(pos, steps)` rồi in kết quả tìm thấy hoặc không có.
   - Nếu `choice == "3"`: đọc mã và tên, gọi `add_item(items, raw_code, raw_name)` (nếu `ValueError` in `Lỗi: <thông báo>` và không sửa `items`); ngược lại in `Đã thêm <mã> ở vị trí <pos>`.
   - Nếu `choice == "4"`: in `Kho có <len(items)> sản phẩm. Tạm biệt!` và `break` thoát vòng lặp.
   - Ngược lại: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` và tiếp tục vòng lặp.

---

## 3. Tìm kiếm nhị phân: giải thuật, lưu đồ, chạy tay

### Giải thuật `find_item(items, code)` trên đoạn đóng `[lo, hi]`

- **B1:** Khởi tạo `lo = 0`, `hi = len(items) - 1`, `steps = 0`.
- **B2:** Nếu `lo > hi`, dừng và trả về `(None, steps)`.
- **B3:** Tính `mid = (lo + hi) // 2`, tăng `steps += 1`.
- **B4:** So sánh `items[mid][0]` với `code`:
  - Nếu `items[mid][0] == code`: trả về `(mid, steps)`.
  - Nếu `items[mid][0] < code`: gán `lo = mid + 1`, quay lại B2.
  - Ngược lại (`items[mid][0] > code`): gán `hi = mid - 1`, quay lại B2.

### Lưu đồ

```mermaid
flowchart TD
    A["B1: lo = 0, hi = len(items) - 1, steps = 0"] --> B{"B2: lo <= hi ?"}
    B -- "Không" --> C["Trả về (None, steps)"]
    B -- "Có" --> D["B3: mid = (lo + hi) // 2; steps += 1"]
    D --> E{"items[mid][0] == code ?"}
    E -- "Có" --> F["Trả về (mid, steps)"]
    E -- "Không" --> G{"items[mid][0] < code ?"}
    G -- "Có" --> H["lo = mid + 1"] --> B
    G -- "Không" --> I["hi = mid - 1"] --> B
```

### Chạy tay với `make_stock()` (7 phần tử, chỉ số `0..6`)

Danh sách: `[PNJ1003, PNJ1008, PNJ1012, PNJ1017, PNJ1021, PNJ1026, PNJ1030]`

**1) Tra `PNJ1003` (mã đầu):**

| Vòng | `lo` | `hi` | `mid` | `items[mid][0]` | So sánh & cập nhật | `steps` |
|---|---|---|---|---|---|---|
| 1 | 0 | 6 | 3 | `PNJ1017` | `PNJ1017 > PNJ1003` -> `hi = 2` | 1 |
| 2 | 0 | 2 | 1 | `PNJ1008` | `PNJ1008 > PNJ1003` -> `hi = 0` | 2 |
| 3 | 0 | 0 | 0 | `PNJ1003` | Bằng nhau -> trả `(0, 3)` | 3 |

**2) Tra `PNJ1030` (mã cuối):**

| Vòng | `lo` | `hi` | `mid` | `items[mid][0]` | So sánh & cập nhật | `steps` |
|---|---|---|---|---|---|---|
| 1 | 0 | 6 | 3 | `PNJ1017` | `PNJ1017 < PNJ1030` -> `lo = 4` | 1 |
| 2 | 4 | 6 | 5 | `PNJ1026` | `PNJ1026 < PNJ1030` -> `lo = 6` | 2 |
| 3 | 6 | 6 | 6 | `PNJ1030` | Bằng nhau -> trả `(6, 3)` | 3 |

**3) Tra `PNJ1020` (không có):**

| Vòng | `lo` | `hi` | `mid` | `items[mid][0]` | So sánh & cập nhật | `steps` |
|---|---|---|---|---|---|---|
| 1 | 0 | 6 | 3 | `PNJ1017` | `PNJ1017 < PNJ1020` -> `lo = 4` | 1 |
| 2 | 4 | 6 | 5 | `PNJ1026` | `PNJ1026 > PNJ1020` -> `hi = 4` | 2 |
| 3 | 4 | 4 | 4 | `PNJ1021` | `PNJ1021 > PNJ1020` -> `hi = 3` | 3 |
| - | 4 | 3 | - | - | `lo > hi` -> dừng, trả `(None, 3)` | 3 |

---

## 4. Vì sao `lo <= hi`; vì sao vòng lặp dừng

- **Vì sao phải là `lo <= hi`:** Trên đoạn đóng `[lo, hi]`, khi đoạn thu hẹp còn đúng 1 phần tử thì `lo == hi`. Nếu dùng `while lo < hi`, vòng lặp sẽ thoát ngay khi `lo == hi` mà **chưa xét phần tử cuối cùng đó**.
  - *Ví dụ thử `lo < hi` với mã đầu `PNJ1003`*: Vòng 1 (`lo=0, hi=6, mid=3`) -> `hi=2`; Vòng 2 (`lo=0, hi=2, mid=1`) -> `hi=0`. Đến đây `lo == hi == 0`, điều kiện `0 < 0` sai nên vòng lặp dừng và trả sai `(None, 2)` dù `PNJ1003` nằm ngay ở vị trí `0`. Tương tự với mã cuối `PNJ1030` khi `lo == hi == 6`.
- **Vì sao vòng lặp luôn dừng:** Độ dài đoạn tìm kiếm là `hi - lo + 1` (ban đầu hữu hạn bằng `n`). Ở mỗi vòng lặp chưa tìm thấy:
  - Hoặc `lo` tăng lên `mid + 1` (do `mid >= lo`, đoạn mới ngắn đi ít nhất `1` phần tử).
  - Hoặc `hi` giảm xuống `mid - 1` (do `mid <= hi`, đoạn mới ngắn đi ít nhất `1` phần tử).
  Do độ dài đoạn là số nguyên giảm chặt ít nhất `1` sau mỗi vòng, sau hữu hạn bước tất yếu xảy ra `lo > hi` và vòng lặp kết thúc.

---

## 5. Số lần xét nhiều nhất và Big-O

- **Số lần xét nhiều nhất với `n` mã:** $\lfloor \log_2(n) \rfloor + 1$ lần (với `n = 0` là `0` lần; với `n = 7` là `3` lần; với `n = 9000` là $\lfloor \log_2(9000) \rfloor + 1 = 13 + 1 = 14$ lần).
- **Big-O của tra cứu (`find_item`):**
  - Thời gian: **`O(log n)`** (mỗi bước chia đôi đoạn tìm kiếm).
  - Bộ nhớ phụ: **`O(1)`**.
- **Big-O của thêm sản phẩm (`add_item`):**
  - Tìm vị trí chèn (`insert_position` bằng tìm kiếm nhị phân): **`O(log n)`**.
  - Chèn vào `list` (`items.insert(pos, ...)`): **`O(n)`** trong trường hợp xấu nhất vì phải dịch chuyển các phần tử phía sau sang phải.
  - Tổng độ phức tạp của `add_item`: **`O(n)`**.
