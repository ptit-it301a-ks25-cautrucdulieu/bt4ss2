# Phân tích lỗi: báo cáo bảng giá làm đảo lộn gian hàng trên Shopee

Sinh viên thực hiện: **Đỗ Hoàng Sơn**  
Mã sinh viên: **PTIT-HCM-066**  
Môn học: **[IT301A-KS25] Cấu trúc dữ liệu & giải thuật**  

---

## 1. Dòng lệnh làm đổi thứ tự niêm yết; cách sửa; bộ nhớ phụ

- **Dòng lệnh gây lỗi:**
  Trong hàm `top_prices`, dòng lệnh:
  ```python
  prices.sort(reverse=True)
  ```
  Phương thức `list.sort()` thực hiện sắp xếp **tại chỗ (in-place)**, trực tiếp thay đổi thứ tự các phần tử trong danh sách `prices` gốc. Do màn hình gian hàng sử dụng chính danh sách này để hiển thị theo thứ tự người bán niêm yết, việc sắp xếp tại chỗ làm danh sách bị đảo lộn theo thứ tự giảm dần.

- **Cách sửa:**
  Sử dụng hàm tích hợp `sorted()` của Python để tạo ra một bản sao mới đã được sắp xếp mà không tác động hay làm biến đổi danh sách `prices` gốc:
  ```python
  return sorted(prices, reverse=True)[:k]
  ```

- **Bộ nhớ phụ:**
  Sau khi sửa, hàm `top_prices` có bộ nhớ phụ là **$O(n)$** vì `sorted(prices)` tạo ra một danh sách mới chứa toàn bộ $n$ phần tử của `prices`.

---

## 2. Chuyện gì xảy ra với ranked = prices.sort(reverse=True)

Nếu viết:
```python
ranked = prices.sort(reverse=True)
return ranked[:k]
```
- **Hiện tượng xảy ra:**
  Chương trình sẽ dừng đột ngột và ném ra ngoại lệ:
  ```plaintext
  TypeError: 'NoneType' object is not subscriptable
  ```
- **Nguyên nhân:**
  Trong Python, phương thức `.sort()` là một thao tác in-place (thay đổi tại chỗ) và hàm này luôn trả về giá trị `None`. Do đó, biến `ranked` sẽ có giá trị là `None`. Khi gọi thao tác cắt lát `ranked[:k]`, Python cố gắng truy cập phần tử trên đối tượng `None` dẫn đến lỗi `TypeError`.
  Đồng thời, danh sách `prices` gốc vẫn bị thay đổi thứ tự niêm yết tại chỗ trước khi lỗi xảy ra.

---

## 3. Bản sao trong average_price

- **Dung lượng tạo thêm:**
  Dòng `copy = prices[:]` sử dụng cú pháp lát cắt toàn bộ danh sách (slice), tạo ra một bản sao nông (shallow copy) của toàn bộ danh sách `prices`. Với một gian hàng có $100.000$ sản phẩm, dòng này sẽ tạo thêm đúng **$100.000$ phần tử mới** trong bộ nhớ heap.
- **Sự cần thiết:**
  Hàm hoàn toàn **KHÔNG cần** bản sao này. Việc tính toán giá trung bình chỉ cần duyệt đọc tuần tự (read-only) các giá trị trong danh sách để cộng dồn vào tổng và lấy số lượng phần tử `len(prices)`. Thao tác đọc không hề làm thay đổi cấu trúc hay giá trị của `prices`.
- **Bộ nhớ phụ trước và sau khi sửa:**
  - **Trước khi sửa:** $O(n)$ do phải cấp phát thêm một danh sách $n$ phần tử (`copy`).
  - **Sau khi sửa:** $O(1)$ vì chỉ sử dụng các biến đơn biến thiên độc lập (`total`, biến con trỏ lặp) mà không tạo bất kỳ cấu trúc dữ liệu mảng nào.

---

## 4. ZeroDivisionError và cách sửa

- **Nguyên nhân lỗi:**
  Khi một gian hàng mới chưa có sản phẩm nào, danh sách `prices` truyền vào là rỗng `[]`, do đó `len(prices) == 0`.
  Phép toán:
  ```python
  return total / len(prices)
  ```
  sẽ tương đương với `0 / 0`, gây ra lỗi chia cho 0 (`ZeroDivisionError: division by zero`).
- **Cách sửa:**
  Thêm điều kiện kiểm tra danh sách rỗng ở đầu hàm:
  ```python
  if not prices:
      return None
  ```
  Nếu danh sách rỗng (hoặc `len(prices) == 0`), hàm trả về ngay `None` theo đúng yêu cầu nghiệp vụ.

---

## 5. discounted = prices có tạo list mới không; lệnh làm giảm giá niêm yết

- **Lệnh `discounted = prices` có tạo list mới không?**
  **Không.** Trong Python, biến chỉ đóng vai trò là một định danh (tên tham chiếu) trỏ tới vùng nhớ của đối tượng. Phép gán `discounted = prices` chỉ đơn thuần gán thêm một nhãn tên mới cùng trỏ đến chung một đối tượng danh sách duy nhất trên bộ nhớ với `prices`. Không có bất kỳ bản sao hay danh sách mới nào được tạo ra.
- **Lệnh làm giảm giá niêm yết:**
  Lệnh trong vòng lặp:
  ```python
  discounted[i] = discounted[i] * (100 - percent) // 100
  ```
  Bởi vì `discounted` và `prices` cùng trỏ đến một vùng nhớ danh sách, thao tác gán giá trị tại chỉ số `[i]` thông qua tên `discounted[i]` làm thay đổi trực tiếp giá trị phần tử thứ `i` của danh sách `prices` gốc. Kết quả là toàn bộ giá niêm yết của gian hàng bị giảm đi sau khi gọi hàm.

---

## 6. Cách viết cheapest_after_discount với bộ nhớ phụ O(1)

- **Cách viết tối ưu:**
  ```python
  def cheapest_after_discount(prices, percent):
      if not prices:
          return None
      min_val = None
      for p in prices:
          discounted_val = p * (100 - percent) // 100
          if min_val is None or discounted_val < min_val:
              min_val = discounted_val
      return min_val
  ```
- **Vì sao không cần tạo list giá sau giảm?**
  - Nghiệp vụ của hàm chỉ yêu cầu tìm ra **một giá trị duy nhất** là giá thấp nhất của gian hàng sau khi áp dụng chiết khấu (một giá trị số nguyên đơn lẻ).
  - Không có yêu cầu hiển thị toàn bộ bảng giá hay lưu lại danh sách giá sau giảm.
  - Do đó, ta chỉ cần sử dụng một biến nhớ tích lũy `min_val` để theo dõi giá trị nhỏ nhất qua từng bước duyệt. Mọi giá trị trung gian được tính toán tức thời và không cần lưu lại, giúp tiết kiệm bộ nhớ với độ phức tạp không gian chỉ là $O(1)$.

---

## 7. Bảng độ phức tạp sau khi sửa

| Hàm | Thời gian | Bộ nhớ phụ | Ghi chú |
|---|---|---|---|
| `top_prices` | $O(n \log n)$ | $O(n)$ | Thuật toán Timsort của Python tạo bản sao sắp xếp mới |
| `average_price` | $O(n)$ | $O(1)$ | Duyệt một lượt qua $n$ phần tử, chỉ dùng biến tổng |
| `cheapest_after_discount` | $O(n)$ | $O(1)$ | Duyệt một lượt qua $n$ phần tử, cập nhật giá trị nhỏ nhất |
