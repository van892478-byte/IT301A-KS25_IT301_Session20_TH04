# Phân tích và thiết kế: cước taxi Vinasun

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem bảng cước | Không nhập thêm | 4 dòng `Bậc <b> (<đến/trên>): <giá>/km` theo loại xe hiện tại | Không lỗi |
| 2. Chọn loại xe | `raw_car: str` (`"4"` hoặc `"7"`) | `Đang tính cho xe <4/7> chỗ` | Sai loại xe: `Loại xe phải là 4 hoặc 7` |
| 3. Tính cước một chuyến | `raw_km: str` | `<km> \| bậc <b> \| <cước>` | Sai định dạng / vượt biên (`0`, `1000`, `12.55`, `1,5`, `5.`): `Quãng đường phải từ 0.1 đến 999.9 km, tối đa một chữ số thập phân` |
| 4. Tính cước nhiều chuyến | `raw_trips: str` (cách nhau bằng `;`) | Từng chuyến `<km> \| bậc <b> \| <cước>` và `Tổng <n> chuyến: <cước>` | Rỗng: `Chưa nhập chuyến nào`; một chuyến sai: `Chuyến thứ <k>: <lỗi>` (không in tổng) |
| 5. Thoát | `"5"` | `Tạm biệt!` | Lựa chọn ngoài `1-5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình và menu phụ

1. Khởi tạo `car = "4"`.
2. Lặp vô hạn:
   - Hiển thị menu theo loại xe đang chọn bằng `show_menu(car)`.
   - Đọc `choice`:
     - `"1"`: gọi `show_table(car)`.
     - `"2"`: menu phụ chọn `"4"` hoặc `"7"` → gọi `check_car`, cập nhật `car`, in `Đang tính cho xe <4/7> chỗ`; bắt `ValueError` in `Lỗi: <thông báo>`.
     - `"3"`: nhập quãng đường → `parse_km` → `tier_of` → `fare` → in kết quả; bắt `ValueError` in `Lỗi: <thông báo>`.
     - `"4"`: nhập danh sách chuyến → `many_trips` → in từng chuyến và tổng; nếu có lỗi thì bắt `ValueError`, không in chuyến nào hay tổng.
     - `"5"`: in `Tạm biệt!` rồi `break`.
     - Khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 3. `bisect_left` hay `bisect_right`: bảng bậc

Quy tắc tính cước: **"đến 10 km"** bao gồm cả `10.0 km` (ngưỡng thuộc bậc dưới). Vì vậy ta chọn **`bisect_left(LIMITS, tenths)`**:
- `bisect_left` trả chỉ số đầu tiên có `LIMITS[i] >= tenths`, nên đúng ngưỡng (`10`, `100`, `300`) vẫn giữ nguyên bậc dưới (`0`, `1`, `2`).
- Nếu dùng `bisect_right`, giá trị đúng ngưỡng bị đẩy sang bậc tiếp theo (sai quy ước).

Bảng so sánh với `LIMITS = [10, 100, 300]`:

| Quãng đường | `tenths` | `bisect_left` (bậc 1..4) | `bisect_right` (bậc 1..4) |
|---|---|---|---|
| `1.0 km` | `10` | `0` (bậc **1** — đúng) | `1` (bậc 2 — sai) |
| `1.1 km` | `11` | `1` (bậc **2** — đúng) | `1` (bậc 2) |
| `10.0 km` | `100` | `1` (bậc **2** — đúng) | `2` (bậc 3 — sai) |
| `10.1 km` | `101` | `2` (bậc **3** — đúng) | `2` (bậc 3) |
| `30.0 km` | `300` | `2` (bậc **3** — đúng) | `3` (bậc 4 — sai) |
| `30.1 km` | `301` | `3` (bậc **4** — đúng) | `3` (bậc 4) |

## 4. Cước lũy tiến: giải thuật, chạy tay `12.5 km`

### Giải thuật `fare(car, tenths)`
- **B1:** Khởi tạo `total = 0`, `low = 0`.
- **B2:** Lần lượt xét từng ngưỡng `limit` ở chỉ số `index` trong `LIMITS`:
  - Nếu `tenths <= low` thì dừng.
  - Phần quãng đường nằm trong bậc: `d = min(tenths, limit) - low`.
  - Cộng `d * RATES[car][index] // 10` vào `total`, cập nhật `low = limit`.
- **B3:** Nếu `tenths > low`, cộng phần còn lại `(tenths - low) * RATES[car][len(LIMITS)] // 10`.
- **B4:** Trả về `total`.

### Chạy tay chuyến `12.5 km` (`tenths = 125`, xe 4 chỗ)
- Bậc 1 (`0 → 10`, giá `12.000đ/km`): `10 * 12000 // 10 = 12.000đ`.
- Bậc 2 (`10 → 100`, giá `15.800đ/km`): `90 * 15800 // 10 = 142.200đ`.
- Bậc 3 (`100 → 125`, giá `13.600đ/km`): `25 * 13600 // 10 = 34.000đ`.
- Tổng: `12.000 + 142.200 + 34.000 =` **`188.200đ`**.

### Vì sao lưu theo đơn vị `0,1 km` thay vì số thực (`float`)?
Số thực nhị phân không biểu diễn chính xác các số thập phân như `0.1`, `10.1`, `12.5 - 10.0`, dễ phát sinh sai số nhỏ (như `10.000000000000002`) làm so sánh ngưỡng hoặc nhân tiền bị lệch đồng. Lưu số nguyên `tenths` giúp mọi phép so sánh và tính tiền chính xác tuyệt đối.

## 5. Thêm bậc mới; Big-O

- **Khi thêm một bậc mới:**
  - Cách mới (dùng `LIMITS` và `RATES`): chỉ cần thêm 1 ngưỡng vào `LIMITS` và 1 đơn giá tương ứng vào `RATES["4"]`, `RATES["7"]` — **không phải sửa logic `tier_of` hay `fare`**.
  - Cách cũ (chuỗi `if ... elif`): phải sửa trực tiếp mã lệnh điều kiện ở nhiều nơi, dễ sót hoặc lệch dấu `<` / `<=`.
- **Big-O tra bậc `tier_of`:** với `B = len(LIMITS)` ngưỡng, `bisect_left` tốn **$O(\log B)$** thời gian và **$O(1)$** bộ nhớ phụ.
