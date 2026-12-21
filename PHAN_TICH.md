# Phân tích và thiết kế: thẻ thành viên WinMart

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Tra điểm | Số điện thoại (`str`) | `Thành viên <số>: <điểm> điểm` | Bẫy 1: chuẩn hóa trước khi tra nên vẫn tìm đúng. Bẫy 2: `Lỗi: Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0`. Bẫy 4 / không tồn tại: `Lỗi: Không có thành viên <số>`. |
| 2. Đăng ký thành viên | Số điện thoại (`str`) | `Đã đăng ký <số>, điểm: 0` | Bẫy 1: trùng sau khi chuẩn hóa báo `Lỗi: Số điện thoại đã là thành viên`. Bẫy 2: `Lỗi: Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0`. |
| 3. Tích điểm theo hóa đơn | Số điện thoại (`str`), số tiền hóa đơn (`str` -> chuyển `int`) | `Cộng <điểm_cộng> điểm. Tổng: <tổng> điểm` | Bẫy 2: lỗi SĐT. Bẫy 3: `Lỗi: Số tiền phải là số nguyên từ 1000 trở lên` (không cộng điểm). Bẫy 4: `Lỗi: Không có thành viên <số>`. |
| 4. Đổi điểm | Số điện thoại (`str`), số điểm đổi (`str` -> chuyển `int`) | `Đổi điểm thành công. Còn lại: <còn_lại> điểm` | Bẫy 2: lỗi SĐT. Bẫy 3: `Lỗi: Số điểm đổi phải là số nguyên dương` hoặc `Lỗi: Không đủ điểm (hiện có <điểm>)` (không trừ điểm). Bẫy 4: `Lỗi: Không có thành viên <số>`. |
| 5. Hủy thẻ | Số điện thoại (`str`) | `Đã hủy thẻ <số> (<điểm> điểm bị hủy)` | Bẫy 2: lỗi SĐT. Bẫy 4 / không tồn tại: `Lỗi: Không có thành viên <số>`. |
| 6. Thoát | Lựa chọn `"6"` | `Đang có <số_lượng> thành viên. Tạm biệt!` | Nhập ngoài `1`–`6`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` |

## 2. Luồng chương trình

1. Khởi tạo `members = make_members()`.
2. Lặp vô hạn:
   - In menu bằng `show_menu()`.
   - Đọc `choice = input("Chọn chức năng (1-6): ").strip()`.
   - Dùng `try ... except ValueError as error:` bọc xử lý chức năng:
     - `1`: nhập SĐT -> gọi `find_member(members, text)` -> in điểm.
     - `2`: nhập SĐT -> gọi `register(members, text)` -> in xác nhận đăng ký.
     - `3`: nhập SĐT, nhập số tiền -> gọi `add_points(members, text, amount_text)` -> in điểm cộng và tổng.
     - `4`: nhập SĐT, nhập số điểm -> gọi `redeem(members, text, points_text)` -> in điểm còn lại.
     - `5`: nhập SĐT -> gọi `cancel(members, text)` -> in số điểm bị hủy.
     - `6`: in `Đang có {len(members)} thành viên. Tạm biệt!` rồi `break`.
     - Trường hợp khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.`.
   - Nếu bắt được `ValueError`: in `f"Lỗi: {error}"` rồi quay lại menu.

## 3. Dict hay list

- **Độ phức tạp mỗi lần tra:**
  - `dict`: **O(1)** trung bình (tính hash của khóa SĐT và truy cập thẳng vào ô băm, không dùng vòng lặp duyệt).
  - `list`: **O(n)** (duyệt tuần tự từng phần tử cho đến khi gặp SĐT hoặc hết danh sách).
- **Ước lượng số phép so sánh cho 100.000 lần tra trên 200.000 thành viên:**
  - `dict`: khoảng **100.000** phép kiểm tra (~1 phép/lần tra) -> xong rất nhanh (dưới 0.1 giây).
  - `list`: trung bình ~100.000 phép so sánh/lần tra (nếu không tìm thấy là 200.000) -> tổng cộng khoảng **10.000.000.000 đến 20.000.000.000 (10–20 tỷ)** phép so sánh, quá chậm so với giới hạn 2 giây.

## 4. Chuẩn hóa số điện thoại

- Phải gọi `normalize_phone(text)` trước khi kiểm tra và tra/lưu trong `dict` vì khóa trong `dict` được so khớp chính xác từng ký tự.
- Nếu bỏ bước chuẩn hóa, các chuỗi `"0912 345 678"`, `"0912.345.678"` và `"0912345678"` sẽ bị coi là **3 khóa khác nhau**, dẫn đến:
  - Không tìm thấy thành viên đã tồn tại (báo nhầm không có thành viên).
  - Tạo trùng nhiều thẻ cho cùng một số điện thoại khi đăng ký.