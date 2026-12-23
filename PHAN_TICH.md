# Phân tích lỗi: thứ tự gọi khách lên xe

## 1. Chạy tay mã hiện tại

Ban đầu:
- `app = [("07:05", "V512"), ("07:20", "V430"), ("08:00", "V601")]`
- `counter = [("07:05", "V108"), ("07:40", "V220"), ("09:10", "V305")]`

*(Mỗi dòng ghi trạng thái `app`, `counter` còn lại và `result` ngay sau khi thực hiện xong vòng lặp đó.)*

| Vòng | app còn lại | counter còn lại | Cặp so sánh | result |
|---|---|---|---|---|
| 1 | `[("07:05", "V512"), ("07:20", "V430"), ("08:00", "V601")]` | `[("07:40", "V220"), ("09:10", "V305")]` | `("07:05", "V512") <= ("07:05", "V108")` → `False` | `["V108"]` |
| 2 | `[("07:20", "V430"), ("08:00", "V601")]` | `[("07:40", "V220"), ("09:10", "V305")]` | `("07:05", "V512") <= ("07:40", "V220")` → `True` | `["V108", "V512"]` |
| 3 | `[("08:00", "V601")]` | `[("07:40", "V220"), ("09:10", "V305")]` | `("07:20", "V430") <= ("07:40", "V220")` → `True` | `["V108", "V512", "V430"]` |
| 4 | `[("08:00", "V601")]` | `[("09:10", "V305")]` | `("08:00", "V601") <= ("07:40", "V220")` → `False` | `["V108", "V512", "V430", "V220"]` |
| 5 | `[]` | `[("09:10", "V305")]` | `("08:00", "V601") <= ("09:10", "V305")` → `True` | `["V108", "V512", "V430", "V220", "V601"]` |

Sau vòng `while` (dừng vì `app` đã rỗng):
- Vòng `for` thứ nhất (dòng 10–11, `for time, code in app:`): `app` đang rỗng `[]` nên không chạy lần nào.
- Vòng `for` thứ hai (dòng 12–13, `for time, code in app:`): tiếp tục duyệt `app` (đang rỗng) nên không chạy lần nào; `("09:10", "V305")` trong `counter` không được đưa vào `result`.

Kết quả in ra: `V108, V512, V430, V220, V601`; số khách: `5`; ứng dụng: `0`, quầy: `1`.

## 2. Lỗi cùng giờ đặt

- Trong Python, phép so sánh hai tuple `app[0] <= counter[0]` (dòng 6) so từ phần tử đầu đến phần tử sau.
- Ở vòng 1, phần giờ đặt bằng nhau (`"07:05" == "07:05"`) nên Python so tiếp phần tử thứ hai là **mã vé**: `"V512" <= "V108"`. Vì `'5' > '1'`, biểu thức trả về `False` và rơi vào nhánh `else`, lấy `V108` lên trước `V512` dù mã vé không mang ý nghĩa thứ tự.
- **Cách sửa:** chỉ so sánh phần tử giờ đặt ở chỉ số `0`: `if app[i][0] <= counter[j][0]:`.

## 3. Lỗi bỏ sót khách

- **Dòng gây lỗi:** dòng 12 (`for time, code in app:`) bị lặp lại thay vì phải duyệt `counter` (`for time, code in counter:`). Do đó toàn bộ phần tử còn lại của `counter` (ở kịch bản là `V305`) bị bỏ qua.
- **Vì sao lỗi bỏ sót không lộ ra khi quầy hết vé trước ứng dụng:** vì khi `counter` rỗng trước `app`, quầy không còn vé nào để nối thêm. Tuy nhiên lỗi vẫn làm sai kết quả theo hướng khác: các vé còn lại của `app` bị duyệt **hai lần** và bị ghi trùng vào `result` (ví dụ `V501, V502, V503` thành `V501, V502, V503, V501, V502, V503`).

## 4. Lỗi sửa list vào và cách dùng chỉ số

- **Vì sao dòng in cuối ra `0` và `1`:** dòng 7 (`app.pop(0)`) và dòng 9 (`counter.pop(0)`) rút trực tiếp phần tử khỏi hai list gốc truyền vào. Qua 5 vòng lặp, `app` bị rút hết 3 lần (còn `0`), `counter` bị rút 2 lần (còn `1`).
- **Vì sao vé còn lại ở quầy đúng là `V305`:** vì `"09:10"` là giờ đặt muộn nhất (lớn hơn `"08:00"` của vé cuối bên `app`), nên `V601` bị rút trước làm `app` rỗng và vòng `while` dừng ngay khi `("09:10", "V305")` chưa từng được chọn.
- **Viết lại vòng lặp bằng hai chỉ số `i`, `j`:**

```python
i = 0
j = 0
while i < len(app) and j < len(counter):
    if app[i][0] <= counter[j][0]:
        result.append(app[i][1])
        i += 1
    else:
        result.append(counter[j][1])
        j += 1