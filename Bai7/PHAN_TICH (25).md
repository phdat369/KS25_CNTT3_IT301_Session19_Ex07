# Phân tích lỗi: ô "Chuyến rẻ nhất"

## 1. Cây chia và các lần trộn của mã hiện tại

Dữ liệu ban đầu gồm 6 chuyến, đã được sắp xếp theo giờ khởi hành:

| Mã chuyến | Giờ khởi hành | Giá |
| ----------- | ---------------- | ---: |
| FT101       | 05:30            |  250 |
| FT108       | 06:30            |  290 |
| FT102       | 07:00            |  310 |
| FT103       | 09:15            |  250 |
| FT110       | 10:00            |  275 |
| FT105       | 13:00            |  290 |

Merge Sort chia danh sách thành hai nửa, sau đó tiếp tục chia cho đến khi mỗi phần chỉ còn một phần tử.

**Cây chia:**

**Các lần trộn của mã hiện tại:**

- Lần 1: Trộn FT108 (290) và FT102 (310).

  Vì 290 < 310 nên lấy FT108 trước.

  Kết quả: `[FT108, FT102]`
- Lần 2: Trộn FT101 (250) với `[FT108, FT102]`.

  Vì 250 < 290 nên lấy FT101 trước.

  Kết quả: `[FT101, FT108, FT102]`
- Lần 3: Trộn FT110 (275) và FT105 (290).

  Vì 275 < 290 nên lấy FT110 trước.

  Kết quả: `[FT110, FT105]`
- Lần 4: Trộn FT103 (250) với `[FT110, FT105]`.

  Vì 250 < 275 nên lấy FT103 trước.

  Kết quả: `[FT103, FT110, FT105]`
- Lần 5: Trộn hai nửa đã sắp xếp:

  `[FT101, FT108, FT102]` và `[FT103, FT110, FT105]`

  Kết quả trộn của mã hiện tại:

  `[FT103, FT101, FT110, FT105, FT108, FT102]`

Nguyên nhân là khi gặp hai chuyến có giá bằng nhau, chương trình lại lấy phần tử bên phải trước.

## 2. Lần trộn đưa FT103 lên trước

FT103 bị đưa lên trước FT101 ở **lần trộn cuối cùng**, khi ghép hai nửa danh sách.

Hai chuyến có cùng giá:

- FT101: 250 nghìn đồng, giờ 05:30.
- FT103: 250 nghìn đồng, giờ 09:15.

Phép so sánh trong mã hiện tại:

```python
if key(left[i]) < key(right[j]):
    result.append(left[i])
    i += 1
else:
    result.append(right[j])
    j += 1
```

Khi so sánh FT101 và FT103:

```python
250 < 250  # False
```

Điều kiện sai nên chương trình chạy vào `else`, lấy FT103 ở bên phải trước FT101 ở bên trái.

Đây là nguyên nhân trực tiếp khiến chuyến 09:15 đứng trước chuyến 05:30.

## 3. Tính ổn định và dấu so sánh

**Tính ổn định của thuật toán sắp xếp:**

Một thuật toán sắp xếp được gọi là ổn định nếu các phần tử có khóa bằng nhau vẫn giữ nguyên thứ tự tương đối như trong danh sách ban đầu.

Trong bài này, danh sách ban đầu đã được sắp xếp theo giờ khởi hành. Vì vậy, khi sắp xếp theo giá, các chuyến cùng giá phải giữ nguyên thứ tự giờ khởi hành.

Vòng trộn phải ưu tiên lấy phần tử bên trái khi hai khóa bằng nhau.

**Cách sửa:**

Thay dấu `<` bằng `<=`:

```python
if key(left[i]) <= key(right[j]):
    result.append(left[i])
    i += 1
else:
    result.append(right[j])
    j += 1
```

Khi hai chuyến có giá bằng nhau, điều kiện `<=` trả về True, chương trình lấy chuyến bên trái trước.

Nhờ đó, thứ tự ban đầu của các chuyến cùng giá được giữ nguyên và Merge Sort trở thành thuật toán sắp xếp ổn định.

## 4. Vì sao lỗi không lộ khi giá khác nhau

Khi tất cả các chuyến có giá khác nhau, không có trường hợp hai khóa bằng nhau.

Do đó, phép so sánh `<` luôn xác định được chuyến nào có giá thấp hơn và phần tử có giá thấp hơn luôn được lấy trước.

Việc lấy bên phải khi hai khóa bằng nhau chỉ xảy ra khi có giá trùng nhau.

Vì vậy, khi mọi chuyến khác giá nhau, lỗi mất tính ổn định không xuất hiện và kết quả vẫn đúng.

## 5. Lát cắt với k âm và cách sửa

Mã hiện tại:

```python
return [t[2] for t in ranked[:k]]
```

Trong Python, lát cắt với chỉ số âm được tính từ cuối danh sách.

Với 6 chuyến:

- `ranked[:-1]`: lấy tất cả phần tử trừ phần tử cuối, nên còn 5 chuyến.
- `ranked[:0]`: trả về danh sách rỗng `[]`.
- `ranked[:10]`: lấy tất cả 6 chuyến vì danh sách chỉ có 6 phần tử.

Do đó, khi khách nhập -1, chương trình vẫn hiển thị 5 chuyến thay vì danh sách rỗng.

**Cách sửa:** Kiểm tra k trước khi sắp xếp và cắt danh sách.

```python
def cheapest(trips, k):
    if k <= 0:
        return []

    ranked = merge_sort_by(trips, lambda t: t[1])
    return [t[2] for t in ranked[:k]]
```

Như vậy:

- `k <= 0`: trả về `[]`.
- `k` lớn hơn số chuyến: trả về tất cả mã chuyến.
- `k` hợp lệ: trả về đúng k chuyến rẻ nhất.

## 6. Dùng sorted thay thế

Có thể sử dụng:

```python
ranked = sorted(trips, key=lambda t: t[1])
```

Kết quả vẫn giữ đúng quy định cùng giá thì chuyến sớm hơn đứng trước.

Lý do: Hàm `sorted()` của Python sử dụng thuật toán sắp xếp ổn định. Các phần tử có cùng giá sẽ giữ nguyên thứ tự tương đối ban đầu.

Vì danh sách đầu vào đã được sắp xếp theo giờ khởi hành nên các chuyến cùng giá vẫn giữ thứ tự giờ khởi hành khi sắp xếp theo giá.

Tuy nhiên, trong bài tập này nhóm yêu cầu tự xây dựng `merge_sort_by()` để thực hành Merge Sort và tính ổn định, vì vậy nên sửa thuật toán tự viết thay vì thay bằng `sorted()`.

## 7. Độ phức tạp và ý tưởng khi k nhỏ

Gọi n là số chuyến xe.

Hàm `merge_sort_by()` có:

- Độ phức tạp thời gian: O(n log n), vì danh sách được chia thành log n mức và mỗi mức cần O(n) thao tác trộn.
- Bộ nhớ phụ: O(n) cho các danh sách trung gian khi trộn, cùng O(log n) ngăn xếp đệ quy.

Hàm `cheapest()` còn tạo danh sách mã chuyến có tối đa k phần tử, nên bộ nhớ cho kết quả là O(min(k, n)).

Tổng độ phức tạp:

- Thời gian: O(n log n).
- Bộ nhớ phụ: O(n).

**Ý tưởng tối ưu khi k rất nhỏ và n rất lớn:**

Không cần sắp xếp toàn bộ n chuyến. Có thể sử dụng Min/Max Heap phù hợp để chỉ giữ lại k chuyến có giá thấp nhất trong quá trình duyệt danh sách.

Cách này có thể giảm thời gian xuống O(n log k) và bộ nhớ xuống O(k), thay vì sắp xếp toàn bộ danh sách.

Cần đảm bảo xử lý ổn định khi các chuyến có cùng giá.

## 8. Bộ dữ liệu thử

Các trường hợp kiểm tra bổ sung:

| Dữ liệu                                                                        | Kết quả mong đợi | Kết quả sau khi sửa |
| -------------------------------------------------------------------------------- | -------------------- | ---------------------- |
| `cheapest(trips, 0)`                                                           | `[]`               | `[]`                 |
| `cheapest(trips, 10)`                                                          | 6 mã chuyến        | 6 mã chuyến          |
| `cheapest([], 3)`                                                              | `[]`               | `[]`                 |
| `cheapest([("05:00", 200, "A"), ("07:00", 200, "B"), ("09:00", 200, "C")], 3)` | `['A', 'B', 'C']`  | `['A', 'B', 'C']`    |

**Kết quả kiểm tra kịch bản chính sau khi sửa:**

```text
Ba chuyến rẻ nhất: ['FT101', 'FT103', 'FT110']
Hai chuyến rẻ nhất: ['FT101', 'FT103']
Khách nhập -1: []
Khách nhập 10: 6 chuyến
```

**Kết luận:**

Chương trình có hai lỗi chính:

1. Dùng dấu `<` trong vòng trộn khiến Merge Sort mất tính ổn định. Sửa thành `<=` để phần tử bên trái được ưu tiên khi hai khóa bằng nhau.
2. Không kiểm tra `k <= 0` trước khi cắt danh sách. Cần trả về `[]` ngay khi k không dương.

Sau khi sửa cả hai lỗi, chương trình đáp ứng đúng yêu cầu hiển thị chuyến rẻ nhất và không làm thay đổi danh sách `trips` ban đầu.
