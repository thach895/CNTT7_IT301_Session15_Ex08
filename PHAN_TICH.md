# Phân tích lỗi: chọn cách xếp

## 1. Chạy tay count_out_of_order

Chạy tay mã hiện tại trên `prices = [75, 99, 99, 129, 149]` (`len(prices) = 5`, vòng lặp chạy `k = 0, 1, 2, 3, 4`):

| k | Cặp `(prices[k], prices[k + 1])` | Kết quả so sánh `prices[k] >= prices[k + 1]` |
|---:|---|---|
| 0 | `(75, 99)` | `75 >= 99` -> `False` (`count = 0`) |
| 1 | `(99, 99)` | `99 >= 99` -> `True` (`count = 1`) — đếm sai vì hai giá bằng nhau |
| 2 | `(99, 129)` | `99 >= 129` -> `False` (`count = 1`) |
| 3 | `(129, 149)` | `129 >= 149` -> `False` (`count = 1`) |
| 4 | `(149, prices[5])` | **Lỗi `IndexError: list index out of range`** (chỉ số `5` vượt ngoài list có chỉ số `0..4`) |

Lỗi xảy ra ngay tại **`k = 4`** (`k = len(prices) - 1`).

## 2. Lỗi với giá bằng nhau

Nếu chỉ sửa phạm vi vòng lặp thành `range(len(prices) - 1)` mà giữ nguyên điều kiện so sánh:
- Trên `[75, 99, 99, 129, 149]`, cặp `k = 1` là `(99, 99)` thỏa `99 >= 99`, nên `count_out_of_order` đếm ra **`1` cặp lệch**.
- `choose_algorithm` nhận `bad = 1` (khác `0`, khác `4`, nhỏ hơn hoặc bằng `2`) nên trả về gợi ý sai: **`"Gần xếp xong: Insertion sort"`** thay vì `"Đã xếp: không cần xếp"`.
- Nguyên nhân do **dòng 5**: `if prices[k] >= prices[k + 1]:` dùng `>=` thay vì `>`.

## 3. Lỗi với list một phần tử

Với `prices = [120]`:
- `bad = count_out_of_order([120]) = 0`.
- `len(prices) - 1 = 1 - 1 = 0`.
- Trong `choose_algorithm`, nhánh `if bad == len(prices) - 1:` được đặt **trước** `if bad == 0:`. Vì `0 == 0` đúng ngay lập tức, hàm trả về **`"Xếp ngược: đảo list"`**.
- **Cách sửa không cần thêm nhánh riêng cho list 1 phần tử**: đưa `if bad == 0:` lên kiểm tra **trước** `if bad == len(prices) - 1:` (đúng theo thứ tự ưu tiên trong đặc tả). Khi đó cả `[]` và `[120]` đều có `bad == 0` nên đi thẳng vào nhánh `"Đã xếp: không cần xếp"`.

## 4. Danh sách lỗi và dữ liệu làm lộ

Có **3 lỗi** tất cả:

| Lỗi | Dòng | Dữ liệu nhỏ nhất làm lộ |
|---|---:|---|
| Phạm vi vòng lặp thừa 1 bước (`range(len(prices))` thay vì `range(len(prices) - 1)`) gây `IndexError` | 4 | `[120]` (1 phần tử — truy cập `prices[1]` bị lỗi ngay) |
| Dùng `>=` thay vì `>` nên tính nhầm cặp giá bằng nhau là sai thứ tự | 5 | `[5, 5]` (2 phần tử bằng nhau — đếm ra `1` thay vì `0`) |
| Đặt nhánh `bad == len(prices) - 1` trước `bad == 0` trong `choose_algorithm` | 13–16 | `[120]` (1 phần tử — `bad = 0 = len - 1`, gợi ý nhầm `"Xếp ngược: đảo list"`) |

## 5. List xếp ngược

- Một list xếp ngược (giảm dần nghiêm ngặt) gồm `n` phần tử có đúng **`n - 1` cặp kề nhau lệch** (mọi cặp kề nhau đều thỏa `prices[k] > prices[k + 1]`).
- Chỉ cần đảo list (`O(n)`, đổi chỗ `n // 2` cặp và **0** phép so sánh phần tử) thay vì chạy Bubble sort vì Bubble sort trên list xếp ngược rơi vào trường hợp xấu nhất `O(n^2)`:
  - Với `n = 1.000`, Bubble sort phải thực hiện `n(n - 1) / 2 = 1000 * 999 / 2 = 499.500` phép so sánh (và `499.500` lần đổi chỗ).
  - Trong khi đảo list chỉ tốn `500` lần hoán đổi, nhanh hơn gần 1.000 lần.

## 6. Chi phí đo trước

- Chi phí của `count_out_of_order(prices)` là **`n - 1` phép so sánh** (với `n >= 1`, tức độ phức tạp tuyến tính `O(n)`).
- Trên list gần xếp xong, Insertion sort cũng tốn cỡ `O(n)` phép so sánh (từ `n - 1` đến khoảng `n + vài lượt dịch`). Việc đo trước chỉ thêm một lượt duyệt tuyến tính `n - 1` (tổng vẫn là `O(n)`), nhưng đổi lại mang lại lợi ích lớn cho toàn hệ thống:
  - Bỏ qua hoàn toàn việc sắp xếp nếu list đã xếp (`0` chi phí sắp xếp).
  - Phát hiện list xếp ngược để đảo trong `O(n)` thay vì chạy `O(n^2)`.
  - Chuyển list xáo trộn sang `sorted()` (`O(n log n)`) thay vì để Insertion sort chạy chậm `O(n^2)`.
- Vì vậy việc "đo trước" là **rất đáng**.

## 7. Một cặp lệch mà vẫn tốn nhiều

Ví dụ với `n = 6` (đặt phần tử nhỏ nhất ở cuối): **`[20, 30, 40, 50, 60, 10]`**.
- Số cặp kề nhau sai thứ tự: chỉ đúng **1 cặp** là `(60, 10)`.
- Số phép so sánh khi chạy Insertion sort trên `[20, 30, 40, 50, 60, 10]`:
  - `i = 1 (30)`: so `20 > 30` (sai) -> `1` phép.
  - `i = 2 (40)`: so `30 > 40` (sai) -> `1` phép.
  - `i = 3 (50)`: so `40 > 50` (sai) -> `1` phép.
  - `i = 4 (60)`: so `50 > 60` (sai) -> `1` phép.
  - `i = 5 (10)`: so lần lượt với `60, 50, 40, 30, 20` (cả 5 đều đúng, dịch 5 lần tới đầu mảng) -> `5` phép.
  - **Tổng: `1 + 1 + 1 + 1 + 5 = 9` phép so sánh** (và 5 lần dịch), nhiều hơn đáng kể so với `5` phép của list đã xếp (tổng quát là `2n - 3` phép).
- (Mở rộng: nếu xoay nửa mảng như `[40, 50, 60, 10, 20, 30]`, cũng chỉ có đúng **1 cặp kề lệch** là `(60, 10)` nhưng Insertion sort phải tốn tới `1 + 1 + 3 + 4 + 4 = 13` phép so sánh — tiệm cận `O(n^2)` khi `n` lớn.)

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `[]` (rỗng) | `0 \| Đã xếp: không cần xếp` | `0 \| Đã xếp: không cần xếp` |
| `[120]` (một phần tử) | `0 \| Đã xếp: không cần xếp` | `0 \| Đã xếp: không cần xếp` |
| `[20, 20]` (hai phần tử bằng nhau) | `0 \| Đã xếp: không cần xếp` | `0 \| Đã xếp: không cần xếp` |
| `[20, 10]` (hai phần tử giảm dần) | `1 \| Xếp ngược: đảo list` | `1 \| Xếp ngược: đảo list` |
| `[75, 99, 99, 129, 149]` (có giá trùng đã xếp) | `0 \| Đã xếp: không cần xếp` | `0 \| Đã xếp: không cần xếp` |
| `[259, 99, 389, 149, 459, 129]` (xáo trộn) | `3 \| Xáo trộn: sorted()` | `3 \| Xáo trộn: sorted()` |
