# Phân tích lỗi: kiểm tra bảng xếp hạng chuyến

## 1. Chạy tay mã hiện tại

Bảng máy chủ A:

| `k` | Cặp được so | Điều kiện `a[1] >= b[1]` | Kết quả |
|---:|---|---|---|
| 0 | FT101 (250) và FT103 (250) | `250 >= 250` là đúng | Trả về `Sai ở vị trí 1: FT101 đứng trước FT103`, dừng vòng lặp |

Bảng một chuyến:

| `k` | Cặp được so | Kết quả |
|---:|---|---|
| 0 | `ranking[0]` là FT102; `ranking[1]` không tồn tại | Phát sinh `IndexError: list index out of range` trước khi so sánh |

## 2. Lỗi báo sai bảng đúng

Dòng `if a[1] >= b[1]:` coi hai chuyến bằng giá là sai thứ tự. Đặc tả chỉ yêu cầu giá tăng dần; khi giá bằng nhau mới so giờ khởi hành. Vì vậy hai chuyến FT101 và FT103 của máy chủ A đang đúng thứ tự nhưng bị báo sai.

## 3. Lỗi IndexError

Dòng `for k in range(len(ranking)):` cho `k` chạy tới `len(ranking) - 1`, nhưng trong vòng lặp lại truy cập `ranking[k + 1]`. Ở phần tử cuối không có phần tử đứng sau nên phát sinh `IndexError`.

Máy chủ B và C không báo lỗi Python vì hàm đã gặp cặp vi phạm và `return` trước khi vòng lặp đi tới chỉ số cuối. Với bảng A, điều kiện sai cũng làm hàm `return` ngay ở cặp đầu nên lỗi chỉ số bị che khuất. Cần duyệt `range(len(ranking) - 1)` để chỉ xét các cặp kề nhau thực sự tồn tại.

## 4. Điều kiện còn thiếu

Nếu chỉ đổi `>=` thành `>`, máy chủ B không còn bị phát hiện: hai chuyến có cùng giá nên `250 > 250` là sai, trong khi giờ 09:15 đứng trước 05:30 là vi phạm. Điều kiện còn thiếu là so giờ khi hai giá bằng nhau.

## 5. Điều kiện đúng hai cách

Cách 1, so sánh tuple `(giá, giờ)`:

```python
if (a[1], a[0]) > (b[1], b[0]):
    return "Sai ở vị trí %d: %s đứng trước %s" % (k + 1, a[2], b[2])
```

Cách 2, dùng `if` lồng nhau:

```python
if a[1] > b[1] or (a[1] == b[1] and a[0] > b[0]):
    return "Sai ở vị trí %d: %s đứng trước %s" % (k + 1, a[2], b[2])
```

Chạy tay trên máy chủ B: cặp đầu có cùng giá 250; giờ 09:15 lớn hơn 05:30 nên cả hai cách đều trả `Sai ở vị trí 1: FT103 đứng trước FT101`. Trên máy chủ C, cặp FT101–FT108 đúng; cặp FT108 (290)–FT110 (275) sai về giá nên trả `Sai ở vị trí 2: FT108 đứng trước FT110`.

## 6. Lỗi và loại bảng bị ảnh hưởng

- Dùng `>=` thay vì xét giá rồi xét giờ: bảng đúng có hai chuyến cùng giá bị báo sai; nếu đổi thành `>` đơn thuần thì bảng sai giờ có cùng giá lại bị bỏ lọt.
- Dùng `range(len(ranking))` thay vì `range(len(ranking) - 1)`: bảng một chuyến gây `IndexError`; bảng rỗng không lỗi vì vòng lặp không chạy; bảng nhiều chuyến có thể cũng lỗi nếu chưa `return` ở cặp trước.
- Thiếu tiêu chí giờ khi giá bằng nhau: bảng sai giờ như máy chủ B không được phát hiện khi đã sửa phép so giá thành `>`.
- Bảng sai giá như máy chủ C vẫn được phát hiện bởi điều kiện giá lớn hơn giá kế tiếp.

## 7. Độ phức tạp, so với xếp lại

Với `n` chuyến, hàm xét tối đa `n - 1` cặp kề nhau, tức tối đa `n - 1` phép so sánh cặp. Thời gian là `O(n)`; bộ nhớ phụ là `O(1)` vì chỉ dùng một số biến và không tạo bảng mới.

Nếu dùng `sorted()` rồi so hai list, bước xếp tốn `O(n log n)`, bước so sánh hai list tốn thêm `O(n)`, tổng thời gian `O(n log n)` và cần `O(n)` bộ nhớ phụ cho list đã xếp. Kiểm tra trực tiếp các cặp vừa nhanh hơn vừa không làm thay đổi dữ liệu đầu vào.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `[]` | `Đúng thứ tự` | `Đúng thứ tự` |
| `[('07:00', 310, 'FT102'), ('07:00', 310, 'FT112')]` | `Đúng thứ tự` | `Đúng thứ tự` |
| `[('05:30', 250, 'FT101'), ('06:30', 275, 'FT102'), ('07:00', 290, 'FT103'), ('08:00', 280, 'FT104')]` | `Sai ở vị trí 3: FT103 đứng trước FT104` | `Sai ở vị trí 3: FT103 đứng trước FT104` |
| `[('09:15', 250, 'FT103'), ('05:30', 250, 'FT101'), ('10:00', 275, 'FT110')]` | `Sai ở vị trí 1: FT103 đứng trước FT101` | `Sai ở vị trí 1: FT103 đứng trước FT101` |
