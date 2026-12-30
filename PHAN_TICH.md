# Phân tích lỗi: bộ đối chiếu của tính năng ghép hai dịch vụ

## 1. brute với bộ 2

Bộ 2 có dữ liệu `prices = [480]`, `budget = 960`.

Trong hàm brute ban đầu, vòng lặp thứ hai bắt đầu từ `j = i`. Khi `i = 0`, `j = 0`, chương trình kiểm tra `480 + 480 = 960` và trả về `(0, 0)`.

Đây là kết quả sai vì chỉ có một dịch vụ, không được ghép một dịch vụ với chính nó.

Cách sửa là cho vòng lặp thứ hai bắt đầu từ `i + 1`:

```python
for j in range(i + 1, len(prices)):
```

Như vậy, `j` luôn lớn hơn `i`, bảo đảm hai dịch vụ được chọn là hai phần tử khác nhau.

## 2. Bộ 5: hai cặp đúng

Bộ 5 có dữ liệu:

`prices = [400, 100, 500, 200]`, `budget = 600`.

Có hai cặp hợp lệ:

- `(0, 3)`: 400 + 200 = 600.
- `(1, 2)`: 100 + 500 = 600.

Hàm brute trả về `(0, 3)` vì đây là cặp đầu tiên tìm thấy.

Hàm find_hash trả về `(1, 2)`. Đây cũng là đáp án đúng.

Lỗi của is_valid ban đầu là so sánh trực tiếp `result == brute(...)`. Cách này chỉ chấp nhận cặp đầu tiên mà brute tìm thấy, khiến một cặp khác nhưng hợp lệ bị đánh dấu sai.

Cách sửa là kiểm tra tính hợp lệ của cặp kết quả thay vì yêu cầu nó phải giống hệt kết quả của brute.

## 3. Ba điều kiện của một cặp hợp lệ

Một cặp `(i, j)` hợp lệ phải thỏa mãn ba điều kiện:

| **Điều kiện** | **Kết quả sai bị loại (ví dụ)** |
| ------------- | ------------------------------- |
| Hai chỉ số nằm trong phạm vi danh sách | `(1, 4)` với danh sách có 4 phần tử |
| Chỉ số đầu nhỏ hơn chỉ số sau | `(3, 0)` hoặc `(0, 0)` |
| Tổng hai giá tại hai vị trí bằng budget | `(0, 1)` với giá 400 và 100, budget 600 |

Trong hàm is_valid, các điều kiện được kiểm tra bằng:

```python
return 0 <= i < j < len(prices) and prices[i] + prices[j] == budget
```

Ngoài ra, cần kiểm tra result có đúng dạng một cặp gồm hai số nguyên hay không trước khi lấy hai chỉ số.

## 4. Trường hợp không có cặp

Nếu brute trả về None, nghĩa là không tồn tại hai phần tử khác nhau có tổng bằng budget.

Khi đó, kết quả của hàm cần kiểm tra chỉ hợp lệ nếu cũng trả về None.

Nếu brute tìm được một cặp hợp lệ nhưng hàm cần kiểm tra trả về None thì kết quả đó không hợp lệ.

Điều này được xử lý bằng:

```python
if expected is None:
    return result is None

if result is None:
    return False
```

## 5. adjacent_only sau khi sửa

Hàm adjacent_only chỉ kiểm tra hai phần tử đứng cạnh nhau.

Ở bộ 6:

`prices = [100, 500, 300, 400]`, `budget = 500`.

Cặp hợp lệ là giá trị 100 ở vị trí 0 và 400 ở vị trí 3.

Hai phần tử này không đứng cạnh nhau nên adjacent_only không tìm được cặp và trả về None.

Vì vậy, bộ đối chiếu xác định adjacent_only sai ở bộ 6.

Nếu bỏ bộ 6, adjacent_only sẽ vượt qua các bộ còn lại. Điều này cho thấy một bộ dữ liệu đơn lẻ hoặc một tập dữ liệu thiếu trường hợp phù hợp có thể không phát hiện được lỗi của thuật toán.

## 6. Hai bộ dữ liệu bổ sung

Có thể bổ sung hai bộ dữ liệu để kiểm tra kỹ hơn:

- `([100, 200], 300)`: kiểm tra trường hợp có một cặp hợp lệ.
- `([300], 600)`: kiểm tra trường hợp một phần tử không được ghép với chính nó.

Hai bộ này giúp phát hiện lỗi liên quan đến việc ghép một phần tử với chính nó và kiểm tra điều kiện chỉ số.

## 7. Chi phí của bộ đối chiếu

Hàm brute sử dụng hai vòng lặp lồng nhau để xét các cặp phần tử.

Với danh sách có n phần tử, độ phức tạp thời gian của brute là O(n²).

Hàm is_valid gọi brute để xác định có tồn tại cặp hợp lệ hay không, sau đó kiểm tra kết quả được trả về. Vì vậy, độ phức tạp thời gian của is_valid cũng là O(n²).

Hàm cross_check kiểm tra m bộ dữ liệu. Nếu mỗi bộ có tối đa n phần tử thì độ phức tạp thời gian là O(m × n²).

Do sử dụng thuật toán vét cạn, bộ đối chiếu phù hợp với các bộ dữ liệu kiểm thử nhỏ. Không nên dùng nó để kiểm tra dữ liệu quá lớn vì thời gian thực hiện có thể tăng nhanh.

## 8. Kết quả cross_check sau khi sửa

| **Hàm** | **Các bộ sai** |
| ------- | -------------- |
| find_hash | [] |
| adjacent_only | [6] |
| brute | [] |

Kết quả cho thấy find_hash vượt qua tất cả các bộ dữ liệu kiểm thử.

Hàm adjacent_only sai ở bộ 6 vì chỉ kiểm tra hai phần tử đứng cạnh nhau.

Hàm brute sau khi sửa trả về kết quả đối chiếu đúng cho tất cả các bộ dữ liệu.