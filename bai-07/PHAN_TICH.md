# Phân tích lỗi: ô "Chuyến rẻ nhất"

## 1. Cây chia và các lần trộn của mã hiện tại

Dữ liệu đầu vào (mã chuyến kèm giá nghìn đồng):
[FT101(250), FT108(290), FT102(310), FT103(250), FT110(275), FT105(290)] (n = 6, mid = n // 2).

### Cây chia (từ trên xuống)
### Từng lần trộn và kết quả của mã hiện tại (dùng dấu <)

| Thứ tự trộn | Nửa trái (left) | Nửa phải (right) | Kết quả trộn (mã cũ) |
|---|---|---|---|
| 1 | [FT108(290)] | [FT102(310)] | [FT108(290), FT102(310)] |
| 2 | [FT101(250)] | [FT108(290), FT102(310)] | [FT101(250), FT108(290), FT102(310)] |
| 3 | [FT110(275)] | [FT105(290)] | [FT110(275), FT105(290)] |
| 4 | [FT103(250)] | [FT110(275), FT105(290)] | [FT103(250), FT110(275), FT105(290)] |
| 5 (gốc) | [FT101(250), FT108(290), FT102(310)] | [FT103(250), FT110(275), FT105(290)] | [FT103(250), FT101(250), FT110(275), FT105(290), FT108(290), FT102(310)] |

## 2. Lần trộn đưa FT103 lên trước

- Lần trộn gây sai: lần trộn thứ 5 (mức gốc) khi trộn:
  - left = [FT101(250), FT108(290), FT102(310)]
  - right = [FT103(250), FT110(275), FT105(290)]
- Phép so sánh quyết định (dòng 12 mã gốc):
  if key(left[i]) < key(right[j]):
  - Ngay bước đầu (i = 0, j = 0), so sánh 250 < 250 → False. Do đó hàm nhảy sang nhánh else và chọn right[0] là FT103(250) đưa vào result trước FT101(250).
  - Tương tự ở cặp cùng giá 290 (i = 1, j = 2), so sánh 290 < 290 → False, nên FT105(290) (13:00) cũng bị đưa lên trước FT108(290) (06:30).

## 3. Tính ổn định và dấu so sánh

- Phát biểu tính ổn định (stability): Một thuật toán sắp xếp được gọi là ổn định nếu với mọi cặp phần tử có khóa so sánh bằng nhau, thứ tự tương đối của chúng sau khi sắp xếp giống hệt thứ tự ban đầu trước khi sắp xếp.
- Vì sao dấu < làm mất tính ổn định?
  Trong Merge sort, mọi phần tử trong left đều đứng trước mọi phần tử trong right trong mảng ban đầu. Khi key(left[i]) == key(right[j]), nếu dùng điều kiện < thì điều kiện sai và vòng trộn rơi vào nhánh else, lấy phần tử ở right trước left → đảo ngược thứ tự ban đầu của các phần tử bằng khóa.
- Cần sửa ở đâu trong vòng trộn?
  Ở dòng 12 của merge_sort_by, phải đổi < thành <= để khi khóa bằng nhau luôn ưu tiên lấy phần tử từ left trước:
  python
  if key(left[i]) <= key(right[j]):
  

## 4. Vì sao lỗi không lộ khi giá khác nhau

Khi mọi chuyến có giá đôi một khác nhau, không bao giờ xảy ra trường hợp key(left[i]) == key(right[j]). Khi đó hai biểu thức key(left[i]) < key(right[j]) và key(left[i]) <= key(right[j]) luôn cho kết quả giống hệt nhau, nên thứ tự đầu ra vẫn đúng dù thuật toán thực chất không ổn định.

## 5. Lát cắt với k âm và cách sửa

- Với k = -1: trong Python, lát cắt có chỉ số âm đếm từ cuối list, nên ranked[:-1] lấy mọi phần tử trừ phần tử cuối (5 chuyến đầu tiên). Với kết quả ranked bị lỗi ổn định của mã cũ, [t[2] for t in ranked[:-1]] trả về ['FT103', 'FT101', 'FT110', 'FT105', 'FT108'] (5 mã, bỏ FT102(310)).
- Với k = 0: ranked[:0] trả về list rỗng [] (chỉ tình cờ đúng với đặc tả).
- Cách sửa: thêm điều kiện chặn ngay đầu hàm cheapest (trước khi gọi merge_sort_by để vừa đúng đặc tả vừa khỏi tốn công sắp xếp khi k <= 0):
  python
  def cheapest(trips, k):
      if k <= 0:
          return []
      ranked = merge_sort_by(trips, lambda t: t[1])
      return [t[2] for t in ranked[:k]]
  

## 6. Dùng sorted thay thế

- Có giữ quy định "cùng giá thì chuyến sớm trước" không?
  Có.
- Vì sao?
  Python dùng thuật toán Timsort cho sorted() (và list.sort()), và Timsort luôn ổn định (stable). Vì trips ban đầu đã xếp sẵn theo thứ tự giờ trong ngày, nên khi gọi sorted(trips, key=lambda t: t[1]), các chuyến có cùng giá sẽ giữ nguyên thứ tự giờ ban đầu (chuyến sớm hơn vẫn đứng trước). (Trong bài này vẫn tự cài merge_sort_by theo yêu cầu không dùng sort(), sorted().)

## 7. Độ phức tạp và ý tưởng khi k nhỏ

Gọi n là số chuyến trong trips.

- Thời gian của cheapest(trips, k):
  - Nếu k <= 0: O(1) (trả [] ngay sau khi sửa).
  - Nếu k > 0: merge_sort_by chia đôi list log2(n) tầng, mỗi tầng trộn tốn O(n) → O(n log n) trong mọi trường hợp (tốt nhất, trung bình, xấu nhất). Sau đó cắt min(k, n) phần tử tốn O(min(k, n)) ≤ O(n). Tổng vẫn là O(n log n).
- Bộ nhớ phụ của cheapest(trips, k): O(n) — do các lát cắt a[:mid], a[mid:] và mảng result trong mỗi bước trộn (dù xếp chồng đệ quy sâu O(log n), tổng bộ nhớ tại một thời điểm bị chi phối bởi O(n) phần tử của các mảng tạm/kết quả).
- Ý tưởng ít việc hơn khi k rất nhỏ (ví dụ k = 3) và n lớn:
  - Dùng max-heap kích thước k (trong Python là heapq với khóa (-giá, -chỉ_số_ban_đầu) để vừa lấy k chuyến rẻ nhất vừa giữ ổn định theo giờ), duyệt trips một lượt → thời gian O(n log k) và bộ nhớ phụ O(k).
  - Hoặc chạy k lượt Selection sort trên bản sao (chỉ khi k rất nhỏ) → O(k × n) so sánh, tránh xếp hết n chuyến.

## 8. Bộ dữ liệu thử

Dùng danh sách gốc TRIPS = [("05:30", 250, "FT101"), ("06:30", 290, "FT108"), ("07:00", 310, "FT102"), ("09:15", 250, "FT103"), ("10:00", 275, "FT110"), ("13:00", 290, "FT105")].

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| 1. k = 0: cheapest(TRIPS, 0) | [] | [] — Đạt |
| 2. k lớn hơn số chuyến: cheapest(TRIPS, 10) | ['FT101', 'FT103', 'FT110', 'FT108', 'FT105', 'FT102'] (đủ 6 chuyến, giữ thứ tự giờ khi cùng giá) | ['FT101', 'FT103', 'FT110', 'FT108', 'FT105', 'FT102'] — Đạt |
| 3. List rỗng: cheapest([], 3) | [] | [] — Đạt |
| 4. Ba chuyến cùng giá: [("06:00", 200, "FT201"), ("08:00", 200, "FT202"), ("11:00", 200, "FT203")] với k = 3 và k = 2 | k = 3: ['FT201', 'FT202', 'FT203']; k = 2: ['FT201', 'FT202'] | k = 3: ['FT201', 'FT202', 'FT203']; k = 2: ['FT201', 'FT202'] — Đạt |
