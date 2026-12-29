# Phân tích lỗi `find_rooms`

`prices = [450, 520, 610, 700, 780, 890, 950]`

## 1. Chạy tay mã cũ, ngân sách 1040

`steps` là giá trị sau khi xử lý xong vòng đó.

| Vòng | lo | hi | Tổng | steps | Quyết định |
|---|---|---|---|---|---|
| 1 | 0 | 6 | 450 + 950 = 1400 | 1 | lớn hơn, `hi` còn 5 |
| 2 | 0 | 5 | 450 + 890 = 1340 | 2 | lớn hơn, `hi` còn 4 |
| 3 | 0 | 4 | 450 + 780 = 1230 | 3 | lớn hơn, `hi` còn 3 |
| 4 | 0 | 3 | 450 + 700 = 1150 | 4 | lớn hơn, `hi` còn 2 |
| 5 | 0 | 2 | 450 + 610 = 1060 | 5 | lớn hơn, `hi` còn 1 |
| 6 | 0 | 1 | 450 + 520 = 970 | 6 | nhỏ hơn, `lo` lên 1 |
| 7 | 1 | 1 | 520 + 520 = 1040 | 6 | bằng, trả `(1, 1)` |

**Vòng 7 đáng lẽ không được chạy** vì hai con trỏ đã gặp nhau.

## 2. Ghép phòng với chính nó

Dòng `while lo <= hi:` cho phép tính tổng khi `lo == hi`. Lỗi này trái với **B2** (hai con trỏ gặp nhau thì báo không có). Sửa thành `while lo < hi:`.

Ngân sách 1310 không lộ lỗi vì cặp được tìm thấy tại `lo = 2`, `hi = 3`, tức là trước khi hai con trỏ gặp nhau.

## 3. Thiếu bước khi tìm thấy

Dòng `return (lo, hi), steps` đứng trước `steps += 1`, nên lần tính tổng thành công không được đếm. Lỗi này trái với **B3** (tính tổng, tăng số bước, rồi mới xét bằng). Sửa bằng cách đưa `steps += 1` lên trước lệnh `if`.

## 4. Vì sao không có cặp lại ghi 7 bước

Lỗi gây thừa bước là điều kiện `<=` (mục 2), không phải vị trí lệnh đếm (mục 3). Sau 6 lần dịch, `lo == hi` nhưng vòng lặp vẫn chạy thêm một lần, tính tổng một phòng với chính nó và đếm thành bước thứ 7.

Ở ngân sách 1040, lần thứ 7 lại "tìm thấy" nên lỗi mục 3 bỏ qua việc đếm. Hai lỗi bù nhau và số bước hiện ra là 6.

## 5. Chạy tay sau khi sửa, ngân sách 1310

| Bước | lo | hi | Tổng | Quyết định |
|---|---|---|---|---|
| 1 | 0 | 6 | 1400 | lớn hơn, `hi` còn 5 |
| 2 | 0 | 5 | 1340 | lớn hơn, `hi` còn 4 |
| 3 | 0 | 4 | 1230 | nhỏ hơn, `lo` lên 1 |
| 4 | 1 | 4 | 1300 | nhỏ hơn, `lo` lên 2 |
| 5 | 2 | 4 | 1390 | lớn hơn, `hi` còn 3 |
| 6 | 2 | 3 | 1310 | bằng, dừng |

Kết quả: `((2, 3), 6)`, tức phòng 2 và 3 (610 + 700).

## 6. List 5.000 phòng

- Hai con trỏ: nhiều nhất n - 1 = **4.999 bước**.
- Vét cạn: nhiều nhất n(n - 1)/2 = **12.497.500 cặp**.

## 7. Độ phức tạp và điều kiện đã xếp

Thời gian O(n), bộ nhớ phụ O(1).

Hàm **không còn đảm bảo đúng** nếu list chưa xếp, vì việc loại một phần tử dựa trên thứ tự giá. Ví dụ `[700, 610, 450]`, ngân sách 1310: hàm trả `(None, 2)`, trong khi cặp `(0, 1)` có tổng 700 + 610 = 1310.

## 8. Dữ liệu thử (chạy trên mã đã sửa)

| Trường hợp | prices | Ngân sách | Mong đợi | Chạy thật |
|---|---|---|---|---|
| List rỗng | `[]` | 1400 | `(None, 0)` | `(None, 0)` |
| Một phòng | `[700]` | 1400 | `(None, 0)` | `(None, 0)` |
| Hai phòng cùng giá | `[520, 520]` | 1040 | `((0, 1), 1)` | `((0, 1), 1)` |
| Bằng hai lần một giá | list 7 phòng | 1040 | `(None, 6)` | `(None, 6)` |
| Nhỏ hơn mọi tổng | list 7 phòng | 800 | `(None, 6)` | `(None, 6)` |
