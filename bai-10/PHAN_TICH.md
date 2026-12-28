# Phân tích và thiết kế: bảng giờ xe trung chuyển

## 1. Input / Output

`times` là `list[str]` giờ `"HH:MM"` đã sắp tăng dần; các giờ trùng nhau biểu thị nhiều chuyến và phải được giữ đủ. Chuỗi giờ hợp lệ có thể so sánh theo thứ tự từ điển vì định dạng giờ luôn gồm hai chữ số.

| Hàm | Đầu vào | Trường hợp thường | Trường hợp biên / không hợp lệ |
|---|---|---|---|
| `next_departures(times, now, k)` | `times: list[str]`, `now: str`, `k: int` | Trả list mới gồm tối đa `k` chuyến có giờ `>= now`, theo thứ tự trong `times`. | `now` sai định dạng trả chuỗi `Giờ không hợp lệ: {now}`; `k <= 0` trả `[]`; nếu còn ít hơn `k` chuyến trả tất cả chuyến còn lại; list rỗng trả `[]`. Giờ trùng được giữ nguyên. |
| `board_line(times, now)` | `times: list[str]`, `now: str` | Trả `Chuyến kế tiếp: HH:MM` cho chuyến đầu tiên có giờ `>= now`. | `now` sai định dạng trả `Giờ không hợp lệ: {now}`; không còn chuyến hoặc list rỗng trả `Hết chuyến hôm nay`. |
| `departures_between(times, start, end)` | `times: list[str]`, `start: str`, `end: str` | Trả list mới gồm các chuyến trong đoạn đóng `[start, end]`. | Giờ `start` sai trả thông báo cho `start`; nếu không, giờ `end` sai trả thông báo cho `end`; nếu `start > end` trả `Khung giờ không hợp lệ: {start} - {end}`. Đoạn không có chuyến trả `[]`; nếu `start == end`, trả tất cả chuyến đúng giờ đó, kể cả giờ trùng. |

## 2. Chọn bisect_left hay bisect_right

| Nhu cầu | Chọn | Lý do |
|---|---|---|
| `next_departures` bắt đầu từ `now` | `bisect_left(times, now)` | Tìm vị trí đầu tiên `>= now`, nên chuyến đúng giờ chưa bị bỏ qua. |
| `board_line` lấy chuyến kế tiếp từ `now` | `bisect_left(times, now)` | Cùng quy ước đúng giờ vẫn còn; vị trí này cũng là chuyến đầu tiên nếu có giờ trùng. |
| `departures_between` biên trái `start` | `bisect_left(times, start)` | Bắt đầu tại vị trí đầu tiên `>= start`, bao gồm chuyến đúng `start` và mọi chuyến trùng. |
| `departures_between` biên phải `end` | `bisect_right(times, end)` | Trả vị trí đầu tiên `> end`; lát cắt dừng ngay sau chuyến cuối cùng bằng `end`, nên bao gồm cả chuyến đúng `end` và mọi chuyến trùng. |

Với list trong kịch bản chạy thử:

| Truy vấn | Kết quả |
|---|---|
| `board_line(times, "07:00")` | `Chuyến kế tiếp: 07:00` |
| `board_line(times, "13:00")` | `Chuyến kế tiếp: 13:00` |
| `board_line(times, "21:01")` | `Hết chuyến hôm nay` |
| `next_departures(times, "07:00", 3)` | `["07:00", "07:00", "08:45"]` |
| `next_departures(times, "13:00", 3)` | `["13:00", "16:20", "21:00"]` |
| `next_departures(times, "21:01", 3)` | `[]` |
| `departures_between(times, "07:00", "07:00")` | `["07:00", "07:00"]` |
| `departures_between(times, "13:00", "13:00")` | `["13:00"]` |
| `departures_between(times, "21:01", "21:01")` | `[]` |

## 3. Thiết kế từng bước và lưu đồ

### `next_departures(times, now, k)`

1. Kiểm tra `now` bằng `valid_time`; sai thì trả thông báo lỗi.
2. Nếu `k <= 0`, trả list rỗng.
3. Dùng `bisect_left` tìm chỉ số đầu tiên có giờ `>= now`.
4. Trả lát cắt từ chỉ số đó đến tối đa `k` phần tử. Lát cắt tạo list mới, không sửa `times`.

### `board_line(times, now)`

1. Kiểm tra `now`; sai thì trả thông báo lỗi.
2. Dùng `bisect_left` tìm chuyến đầu tiên có giờ `>= now`.
3. Nếu chỉ số bằng `len(times)`, trả `Hết chuyến hôm nay`; nếu không, trả chuỗi `Chuyến kế tiếp: {times[index]}`.

### `departures_between(times, start, end)`

1. Kiểm tra `start`; sai thì trả thông báo cho `start` trước.
2. Kiểm tra `end`; sai thì trả thông báo cho `end`.
3. Nếu `start > end`, trả thông báo khung giờ không hợp lệ.
4. Dùng `bisect_left` lấy biên đầu và `bisect_right` lấy biên cuối.
5. Trả lát cắt giữa hai chỉ số, bao gồm cả hai đầu và không sửa list gốc.

Lưu đồ `departures_between`:

```text
             +------------------+
             | Bắt đầu          |
             +--------+---------+
                      |
             +--------v---------+
             | start hợp lệ?    |
             +----+--------+----+
                Không      Có
                  |         |
      +-----------v--+   +--v---------------+
      | Trả lỗi start|   | end hợp lệ?      |
      +--------------+   +--+-----------+---+
                            Không        Có
                              |           |
                    +---------v--+    +---v-----------+
                    | Trả lỗi end|    | start > end?  |
                    +------------+    +---+--------+--+
                                        Có         Không
                                         |           |
                         +---------------v+    +----v----------------+
                         | Trả lỗi khung  |    | left = bisect_left  |
                         +----------------+    | right = bisect_right|
                                               +----+----------------+
                                                    |
                                               +----v--------+
                                               | Trả times   |
                                               | [left:right]|
                                               +-------------+
```

## 4. Bộ dữ liệu thử

Kết quả mong đợi được tính theo quy tắc đầu vào trước khi chạy. Các cột kết quả thực tế là đầu ra quan sát được khi gọi các hàm sau khi sửa.

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `board_line(TIMES, "07:00")` (đúng giờ) | `"Chuyến kế tiếp: 07:00"` | `"Chuyến kế tiếp: 07:00"` |
| `next_departures(TIMES, "07:00", 3)` (giờ trùng) | `["07:00", "07:00", "08:45"]` | `["07:00", "07:00", "08:45"]` |
| `departures_between(TIMES, "07:00", "07:00")` (hai biên bằng nhau, giờ trùng) | `["07:00", "07:00"]` | `["07:00", "07:00"]` |
| `board_line(TIMES, "21:01")` (sau chuyến cuối) | `"Hết chuyến hôm nay"` | `"Hết chuyến hôm nay"` |
| `board_line([], "06:00")` (list rỗng) | `"Hết chuyến hôm nay"` | `"Hết chuyến hôm nay"` |
| `next_departures(TIMES, "05:00", 0)` (`k` không dương) | `[]` | `[]` |
| `next_departures(TIMES, "20:00", 3)` (còn ít chuyến hơn `k`) | `["21:00"]` | `["21:00"]` |
| `board_line(TIMES, "7:00")` (giờ sai định dạng) | `"Giờ không hợp lệ: 7:00"` | `"Giờ không hợp lệ: 7:00"` |
| `departures_between(TIMES, "13:00", "07:00")` (khung ngược) | `"Khung giờ không hợp lệ: 13:00 - 07:00"` | `"Khung giờ không hợp lệ: 13:00 - 07:00"` |
| `departures_between(TIMES, "13:00", "12:60")` (end sai) | `"Giờ không hợp lệ: 12:60"` | `"Giờ không hợp lệ: 12:60"` |

Đã chạy cả kịch bản cuối tệp và 5 test có sẵn; bộ test bao gồm dữ liệu lớn 50.000 chuyến và 10.000 lần cập nhật bảng. Danh sách đầu vào được so sánh trước/sau các lệnh truy vấn để xác nhận không bị sửa.

## 5. Độ phức tạp

Gọi `n` là số giờ trong `times`, `k` là số phần tử tối đa yêu cầu trong `next_departures`, và `m` là số chuyến trong kết quả truy vấn khung.

| Hàm | Thời gian | Bộ nhớ kết quả |
|---|---|---|
| `next_departures` | `O(log n + min(k, n))`: tìm nhị phân, sau đó tạo lát cắt kết quả. | `O(min(k, n))` cho list trả về. |
| `board_line` | `O(log n)`; chỉ đọc một phần tử sau khi tìm. | `O(1)`. |
| `departures_between` | `O(log n + m)`: hai lần tìm nhị phân, sau đó tạo lát cắt `m` chuyến. | `O(m)` cho list trả về. |

Duyệt tuần tự để tìm chuyến kế tiếp tốn `O(n)` mỗi lần cập nhật; 10.000 lần tra có thể tốn `O(10.000n)`. Dùng `bisect` cho `board_line` tốn `O(log n)` mỗi lần, tương đương `O(10.000 log n)` cho 10.000 lần cập nhật. Việc tạo list kết quả vẫn cần thời gian tỉ lệ với số phần tử phải trả.
