# Phân tích lỗi: gộp lịch nhiều bến

## 1. Chạy tay mã hiện tại với ba bến

| k   | Hai list đem trộn                                                                       | result sau vòng                                 |
| --- | --------------------------------------------------------------------------------------- | ----------------------------------------------- |
| 1   | `result` hiện tại `['05:30', '09:15', '22:00']` với `schedules[1]` `['06:00', '13:00']` | `['05:30', '06:00', '09:15', '13:00', '22:00']` |

Mã hiện tại không có vòng với `k = 2` vì `range(1, len(schedules) - 1)` với `len = 3` là `range(1, 2)`, chỉ sinh `k = 1`. Bến `schedules[2]` là An Sương `['07:00', '10:30', '23:00']` không bao giờ được trộn. Bến cuối luôn bị bỏ vì cận trên của `range` là `len(schedules) - 1`, nên `k` lớn nhất chỉ là `len(schedules) - 2`.

## 2. Các giá trị k theo số bến

`range(1, len(schedules) - 1)`:

| Số bến | `range(...)`  | Các giá trị `k` |
| ------ | ------------- | --------------- |
| 1      | `range(1, 0)` | không có        |
| 2      | `range(1, 1)` | không có        |
| 3      | `range(1, 2)` | `1`             |
| 4      | `range(1, 3)` | `1`, `2`        |

Với 1 bến, `result = schedules[0]` vẫn trả đúng nội dung nhưng là cùng object; với 2 bến, vòng không chạy nên bến thứ hai cũng không được trộn; với 3 bến chỉ trộn bến 2; với 4 bến trộn bến 2 và bến 3 nhưng bỏ bến 4.

## 3. Lỗi làm đổi lịch gốc

Khi chỉ có một bến, `result = schedules[0]` gán cùng một object list cho `result` và `schedules[0]`; không tạo bản sao. Vòng không chạy nên `result` chính là list lịch gốc của bến. Sau đó đoạn chạy thử gọi `board.append("21:00")`, append vào cùng object, nên `only` cũng có 21:00.

Với đúng 2 bến, `range(1, len(schedules)-1)` là `range(1,1)`, nên vòng không chạy; `result` vẫn alias `schedules[0]`. Nếu append vào kết quả thì lịch gốc bến đầu vẫn bị đổi. Vì vậy câu “không bị khi có từ hai bến trở lên” không đúng với đúng 2 bến; kịch bản hiện chỉ kiểm tra một bến nên chưa thấy trường hợp này.

Với 3 bến trở lên, `range(1, len-1)` có ít nhất `k = 1`; vòng chạy và `merge` trả list mới. Sau lần merge đầu, `result` không còn alias với `schedules[0]`, nên append vào `result` không làm đổi lịch gốc bến đầu. Tuy nhiên vòng vẫn bỏ bến cuối, nên 3 bến trở lên vẫn thiếu bến cuối. Sau khi sửa bằng `result=[]` và trộn mọi bến, mọi trường hợp trả list mới; với một bến, `merge([], schedules[0])` tạo list mới.

## 4. Lỗi ngày nghỉ lễ và giá trị khởi đầu đúng

Dòng gây `IndexError` là `result = schedules[0]` trong `merge_all`, khi `schedules` rỗng và `schedules[0]` truy cập phần tử không tồn tại.

Chọn `result = []` và duyệt `for k in range(len(schedules))` để trộn `schedules[k]` từng bến. Với list rỗng, vòng không chạy và trả `[]`; với một bến, `merge([], schedules[0])` trả list mới chứa mọi phần tử; với nhiều bến, mỗi vòng `merge` trả list mới và mọi bến đều được duyệt. `[]` là phần tử trung hòa của phép trộn: trộn `[]` với một list đã xếp trả bản sao có thứ tự đúng. Đây cũng làm ba lỗi cùng biến mất: không bỏ bến cuối, không alias lịch gốc, không truy cập phần tử khi không có bến.

## 5. Các lần gọi merge sau khi sửa

Ba bến của kịch bản:

| Lần gọi | Hai list đem trộn                                                                 | Kết quả                                                                    | Số phép so sánh `<=` |
| ------- | --------------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------- |
| 1       | `[]` với `['05:30', '09:15', '22:00']`                                            | `['05:30', '09:15', '22:00']`                                              | 0                    |
| 2       | `['05:30', '09:15', '22:00']` với `['06:00', '13:00']`                            | `['05:30', '06:00', '09:15', '13:00', '22:00']`                            | 4                    |
| 3       | `['05:30', '06:00', '09:15', '13:00', '22:00']` với `['07:00', '10:30', '23:00']` | `['05:30', '06:00', '07:00', '09:15', '10:30', '13:00', '22:00', '23:00']` | 7                    |

Tổng 11 phép so sánh. Lần gọi đầu không cần so sánh vì một list rỗng. Nếu cách sửa dùng `result = schedules[0]` rồi loop từ 1, lần gọi đầu là merge bến 1/bến 2 và không có lần gọi rỗng; nhưng cách sửa đã chọn `[]` để bảo đảm list mới ở mọi trường hợp.

## 6. Số phép so sánh của trộn lần lượt

Gọi `merge` hai list có độ dài `a,b`. Trong vòng `while`, mỗi phép so sánh `left[i] <= right[j]` tương ứng một vòng. Trường hợp xấu nhất xảy ra khi một list chỉ hết sau khi phần tử cuối của nó được đưa ra; số so sánh nhiều nhất là `a+b-1`. Nếu một list rỗng thì 0.

Với k bến, mỗi bến m chuyến, trộn lần lượt:

- lần 1: m với m, tối đa `2m-1`;
- lần 2: 2m với m, tối đa `3m-1`;
- ...
- lần k-1: (k-1)m với m, tối đa `km-1`.

Tổng nhiều nhất:

`(2m-1)+(3m-1)+...+(km-1) = m*k(k+1)/2 - m - k + 1`.

Với k=3,m=50: `50*3*4/2 - 50 - 3 + 1 = 248`.

Với k=30,m=50: `50*30*31/2 - 50 - 30 + 1 = 23171`.

Đây là độ phức tạp O(k²m) theo số bến k và số chuyến mỗi bến m. Nếu tính theo tổng n=km, thì O(k n) hoặc O(n²/k), và cách trộn lần lượt có thể tệ khi k lớn.

## 7. So với nối rồi Merge sort

Nối mọi list thành một list độ dài n=km rồi gọi Merge sort: chi phí nối O(n), chi phí Merge sort O(n log n), nên tổng O(n log n) (thường ghi O(km log(km))). Bộ nhớ phụ tùy cách cài Merge sort, nhưng ít nhất có list nối và list kết quả.

Cách nối rồi Merge sort tốt hơn trộn lần lượt khi k đủ lớn hoặc các list có kích thước/độ dài làm trộn lần lượt tạo nhiều bản sao trung gian. Với k cố định và m lớn, trộn lần lượt có O(k²m) = O(k n), còn Merge sort O(n log n); so sánh `k n` với `n log n`, cách Merge sort tốt hơn khi `k > log n` (bỏ hằng số). Với k=30,m=50, n=1500, `log₂(1500) ≈ 10.55`, nên Merge sort lý thuyết tốt hơn trộn lần lượt. Tuy nhiên kết quả thực tế còn phụ thuộc hằng số, chi phí tạo list và dữ liệu.

## 8. Bộ dữ liệu thử

| Dữ liệu                                                 | Kết quả mong đợi              | Kết quả sau khi sửa           |
| ------------------------------------------------------- | ----------------------------- | ----------------------------- |
| `[]` (không bến)                                        | `[]`                          | `[]`                          |
| `[["08:00", "20:00"]]` (một bến)                        | `["08:00", "20:00"]`          | `["08:00", "20:00"]`          |
| `[["06:00"], ["05:00"]]` (hai bến)                      | `["05:00", "06:00"]`          | `["05:00", "06:00"]`          |
| `[["05:00", "07:00"], [], ["06:00"]]` (bến rỗng ở giữa) | `["05:00", "06:00", "07:00"]` | `["05:00", "06:00", "07:00"]` |

Các kết quả thật được tự chạy bằng `merge_all` sau khi sửa. Với một bến, thêm `"21:00"` vào list kết quả cũng không làm đổi `["08:00", "20:00"]` của bến gốc; test này được kiểm tra bởi `test_mot_ben_tra_list_moi`.
