# Phân tích lỗi: đối soát hai khoản đặt cọc

## 1. Chạy tay mã hiện tại (khoản chuyển 700)

| j | amounts[j] | seen lúc tra | need | Có trong seen? |
|---|---|---|---|---|
| 0 | 900 | [900] | -200 | Không |
| 1 | 350 | [900, 350] | 350 | Có (index = 1) → trả ((1, 1), 2) |

## 2. Lỗi ghép một đơn với chính nó

- **Dòng gây lỗi:** seen.append(amounts[j]) đặt trước if need in seen:.
- **Trái giải thuật:** Sai thứ tự **B4 (tra trước) → B5 (ghi sau)** nên phần tử tự nhìn thấy chính mình trong seen.
- **Vì sao 1500 và 1600 không lộ lỗi:** Không có đơn nào đứng trước cặp hợp lệ có giá trị bằng transfer / 2 (750 với 1500; 800 với 1600).

## 3. Vì sao một vòng lặp mà vẫn O(n²)

- Với seen là list, need in seen phải dò tuần tự. Với n = 60.000 không có cặp khớp (append trước khi tra):
  $$1 + 2 + \dots + 60\,000 = \frac{60\,000 \times 60\,001}{2} = 1\,800\,030\,000 \text{ phép so (}\approx 1{,}8 \text{ tỉ)}$$
- Một vòng for chạy n lần, mỗi lần tra mất tới O(n) nên tổng vẫn là O(n²).

## 4. Ghi gì vào từ điển

- Ghi seen[amounts[j]] = j (**số tiền → vị trí**) vì kế toán và report cần đúng cặp chỉ số (i, j) gốc trong sổ; nếu chỉ lưu số tiền thì không lấy lại được i trong O(1).

## 5. Chạy tay sau khi sửa (khoản chuyển 700)

| j | amounts[j] | need | seen lúc tra | Có trong seen? |
|---|---|---|---|---|
| 0 | 900 | -200 | {} | Không |
| 1 | 350 | 350 | {900: 0} | Không |
| 2 | 1250 | -550 | {900: 0, 350: 1} | Không |
| 3 | 600 | 100 | {900: 0, 350: 1, 1250: 2} | Không |
| 4 | 350 | 350 | {900: 0, 350: 1, 1250: 2, 600: 3} | Có (seen[350] = 1) |

- Dừng ở **j = 4**, trả về **((1, 4), 5)**.

## 6. Sổ có nhiều đơn cùng số tiền

- Khi j = 4, seen[350] là **1**.
- Nếu có ba đơn 350 (ở vị trí a < b < c) với khoản chuyển 700, hàm dừng ngay khi gặp đơn thứ hai và trả cặp **(a, b)**.

## 7. Độ phức tạp, so với hai con trỏ

- **Sau khi sửa:** Thời gian trung bình **O(n)**, bộ nhớ phụ **O(n)**.
- **Vì sao không dùng hai con trỏ:** Phải sắp xếp mảng (O(n log n)) và sẽ làm mất vị trí gốc của đơn trong sổ.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| [], 1500 (sổ rỗng) | (None, 0) | (None, 0) |
| [900], 1800 (một đơn) | (None, 1) | (None, 1) |
| [900, 350, 1250, 600, 350, 800], 700 (hai đơn cùng số tiền) | ((1, 4), 5) | ((1, 4), 5) |
| [900, 350, 1250, 600, 350, 800], 1800 (gấp đôi một đơn duy nhất) | (None, 6) | (None, 6) |
| [900, 350, 1250, 600, 350, 800], 5000 (không có cặp) | (None, 6) | (None, 6) |
