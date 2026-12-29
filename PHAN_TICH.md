# Phân tích lỗi: máy gom đơn đứng yên khi tra mã tuyến

## 1. Chạy tay find_route(routes, "TD-11"), giới hạn 5 vòng

Với `routes = ["BT-02", "Q1-01", "Q1-07", "Q3-02", "TD-05", "TD-11"]` (chỉ số `0` đến `5`) và `route = "TD-11"`, chạy mã hiện tại (`lo = mid`, `hi = mid`):

| Vòng | lo | hi | mid | routes[mid] | Quyết định | Độ dài đoạn (`hi - lo + 1`) |
|---|---|---|---|---|---|---|
| 1 | 0 | 5 | 2 | `"Q1-07"` | `"Q1-07" < "TD-11"` → gán `lo = mid = 2` | 6 (sau cập nhật: 4) |
| 2 | 2 | 5 | 3 | `"Q3-02"` | `"Q3-02" < "TD-11"` → gán `lo = mid = 3` | 4 (sau cập nhật: 3) |
| 3 | 3 | 5 | 4 | `"TD-05"` | `"TD-05" < "TD-11"` → gán `lo = mid = 4` | 3 (sau cập nhật: 2) |
| 4 | 4 | 5 | 4 | `"TD-05"` | `"TD-05" < "TD-11"` → gán `lo = mid = 4` | 2 (sau cập nhật: 2 — không giảm) |
| 5 | 4 | 5 | 4 | `"TD-05"` | `"TD-05" < "TD-11"` → gán `lo = mid = 4` | 2 (sau cập nhật: 2 — lặp vô hạn) |

## 2. Câu hỏi soát lỗi trả lời "không"

- **Câu hỏi soát lỗi trả lời "không"**: Câu hỏi 3 — *"Đoạn tìm kiếm từ `lo` đến `hi` có ngắn đi ít nhất một phần tử sau mỗi vòng lặp không?"*
- **Từ vòng nào**: Từ **vòng 4** (`lo = 4`, `hi = 5`, độ dài đoạn bằng 2). Khi đó `mid = (4 + 5) // 2 = 4 == lo`, sau khi cập nhật `lo = mid` thì `lo` vẫn là `4` và `hi` vẫn là `5`, độ dài đoạn vẫn là `2`, nên vòng lặp chạy mãi không dừng.
- **Dòng lệnh gây ra**: Dòng 10 (`lo = mid`) — đáng lẽ phải là `lo = mid + 1` vì `routes[mid]` đã được kiểm tra và nhỏ hơn `route`, cần loại bỏ cả phần tử tại `mid`.

## 3. Lỗi thứ hai (tra AA-00)

Nếu chỉ sửa dòng 10 thành `lo = mid + 1` và vẫn giữ dòng 12 là `hi = mid`, chạy tay `find_route(routes, "AA-00")`:

| Vòng | lo | hi | mid | routes[mid] | Quyết định | Độ dài đoạn (`hi - lo + 1`) |
|---|---|---|---|---|---|---|
| 1 | 0 | 5 | 2 | `"Q1-07"` | `"Q1-07" > "AA-00"` → gán `hi = mid = 2` | 6 (sau cập nhật: 3) |
| 2 | 0 | 2 | 1 | `"Q1-01"` | `"Q1-01" > "AA-00"` → gán `hi = mid = 1` | 3 (sau cập nhật: 2) |
| 3 | 0 | 1 | 0 | `"BT-02"` | `"BT-02" > "AA-00"` → gán `hi = mid = 0` | 2 (sau cập nhật: 1) |
| 4 | 0 | 0 | 0 | `"BT-02"` | `"BT-02" > "AA-00"` → gán `hi = mid = 0` | 1 (sau cập nhật: 1 — không giảm) |
| 5 | 0 | 0 | 0 | `"BT-02"` | `"BT-02" > "AA-00"` → gán `hi = mid = 0` | 1 (sau cập nhật: 1 — lặp vô hạn) |

- **Hàm có dừng không?**: **Không**. Khi đoạn chỉ còn 1 phần tử (`lo == hi == 0`), ta có `mid == 0 == hi`. Vì `"BT-02" > "AA-00"`, nhánh `else` gán lại `hi = mid = 0`, khiến `lo <= hi` luôn đúng và hàm treo vô hạn.
- **Dòng lỗi thứ hai**: Dòng 12 (`hi = mid`) — phải sửa thành `hi = mid - 1` để loại bỏ `mid` đã xét và giúp `hi` nhỏ hơn `lo` khi không tìm thấy.

## 4. Vì sao Q1-07, BT-02, Q1-01 không bị treo

Cả ba mã tuyến này đều có mặt trong `routes` và nằm ở vị trí trùng đúng `mid` trước khi đoạn tìm kiếm rơi vào trạng thái đứng yên (`lo == mid` khi rẽ phải với đoạn 2 phần tử, hoặc `hi == mid` khi rẽ trái với đoạn 1 phần tử):

- **`"Q1-07"` (chỉ số 2)**: Ngay vòng 1, `lo = 0, hi = 5` ⇒ `mid = 2`, `routes[2] == "Q1-07"` → hàm trả về `2` ngay lập tức, chưa chạy vào nhánh `elif` hay `else`.
- **`"BT-02"` (chỉ số 0)**:
  - Vòng 1: `lo = 0, hi = 5, mid = 2` (`"Q1-07" > "BT-02"`) → `hi = 2` (độ dài giảm từ 6 xuống 3).
  - Vòng 2: `lo = 0, hi = 2, mid = 1` (`"Q1-01" > "BT-02"`) → `hi = 1` (độ dài giảm từ 3 xuống 2).
  - Vòng 3: `lo = 0, hi = 1, mid = 0` (`"BT-02" == "BT-02"`) → trả về `0`. Nhờ phép chia nguyên làm tròn xuống (`(0 + 1) // 2 == 0`), `mid` chạm đúng chỉ số `0` và tìm thấy trước khi phải rẽ trái thêm lần nữa.
- **`"Q1-01"` (chỉ số 1)**:
  - Vòng 1: `lo = 0, hi = 5, mid = 2` (`"Q1-07" > "Q1-01"`) → `hi = 2`.
  - Vòng 2: `lo = 0, hi = 2, mid = 1` (`"Q1-01" == "Q1-01"`) → trả về `1` ngay ở vòng 2.

## 5. Vì sao hàm sau khi sửa luôn dừng

Sau khi sửa thành `lo = mid + 1` và `hi = mid - 1`:

- Tại mỗi vòng lặp, điều kiện `lo <= hi` đảm bảo độ dài đoạn hiện tại là $L = hi - lo + 1 \ge 1$.
- Với `mid = (lo + hi) // 2`, ta luôn có $lo \le mid \le hi$.
- Nếu `routes[mid] == route`, hàm dừng ngay và trả về `mid`.
- Nếu chưa tìm thấy:
  - Khi `routes[mid] < route`: cập nhật `lo_mới = mid + 1`, giữ nguyên `hi`. Độ dài đoạn mới là $L_{\text{mới}} = hi - (mid + 1) + 1 = hi - mid \le hi - lo = L - 1$.
  - Khi `routes[mid] > route`: giữ nguyên `lo`, cập nhật `hi_mới = mid - 1`. Độ dài đoạn mới là $L_{\text{mới}} = (mid - 1) - lo + 1 = mid - lo \le hi - lo = L - 1$.
- Như vậy, sau mỗi vòng chưa tìm thấy, độ dài đoạn tìm kiếm là một số nguyên luôn **giảm đi ít nhất 1 phần tử** (thực tế giảm ít nhất một nửa). Vì độ dài ban đầu `len(routes)` là hữu hạn, sau hữu hạn vòng chắc chắn sẽ xảy ra một trong hai khả năng: tìm thấy `route` và trả về `mid`, hoặc độ dài đoạn giảm về $\le 0$ (tức `lo > hi`), kết thúc vòng `while` và trả về `None`. Do đó hàm luôn dừng.

## 6. Số vòng nhiều nhất với 500 tuyến

- Với danh sách có $n = 500$ tuyến, sau khi sửa hàm cần nhiều nhất **9 vòng**.
- **Giải thích**: Mỗi vòng chưa tìm thấy sẽ loại bỏ `mid` và toàn bộ một nửa còn lại, nên kích thước đoạn tối đa còn lại sau mỗi vòng là $\lfloor L / 2 \rfloor$. Số vòng tối đa trong trường hợp xấu nhất là $\lfloor \log_2 n \rfloor + 1$:
  - Do $2^8 = 256 \le 500 < 512 = 2^9$, ta có $\lfloor \log_2 500 \rfloor + 1 = 8 + 1 = 9$ vòng.
  - Theo dõi kích thước đoạn tối đa qua từng vòng: `500 → 250 → 125 → 62 → 31 → 15 → 7 → 3 → 1 → 0` (đúng 9 lần so sánh để thu đoạn từ 500 phần tử về rỗng).

## 7. Độ phức tạp

- **Độ phức tạp thời gian**:
  - Trường hợp xấu nhất và trung bình: $O(\log n)$, với $n = \text{len}(\text{routes})$, vì mỗi vòng lặp giảm kích thước đoạn tìm kiếm đi ít nhất một nửa.
  - Trường hợp tốt nhất: $O(1)$ khi mã cần tìm nằm đúng tại vị trí `mid` ngay ở vòng đầu tiên.
- **Độ phức tạp bộ nhớ phụ**: $O(1)$, vì hàm chỉ dùng số lượng biến cố định (`lo`, `hi`, `mid`), không dùng đệ quy và không cấp phát thêm danh sách mới.

## 8. Bộ dữ liệu thử

(Với `routes = ["BT-02", "Q1-01", "Q1-07", "Q3-02", "TD-05", "TD-11"]`)

| Bộ dữ liệu | Dữ liệu gọi hàm | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| 1. List rỗng | `find_route([], "Q1-01")` | `None` | `None` |
| 2. Một tuyến (nhỏ hơn, lớn hơn) | `find_route(["Q1-01"], "AA-00")`, `find_route(["Q1-01"], "ZZ-99")` | `None`, `None` | `None`, `None` |
| 3. Hai tuyến (tìm từng tuyến) | `find_route(["Q1-01", "Q1-07"], "Q1-01")`, `find_route(["Q1-01", "Q1-07"], "Q1-07")` | `0`, `1` | `0`, `1` |
| 4. Tuyến đầu | `find_route(routes, "BT-02")` | `0` | `0` |
| 5. Tuyến cuối | `find_route(routes, "TD-11")` | `5` | `5` |
| 6. Mã không có | `find_route(routes, "Q2-04")`, `find_route(routes, "AA-00")` | `None`, `None` | `None`, `None` |
