# Phân tích và thiết kế: lộ trình Ahamove

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Không cần nhập | In lộ trình dạng `1. <điểm 1> -> 2. <điểm 2> -> ...` | Lộ trình rỗng in: Lộ trình đang trống. |
| 2 | Vị trí chèn (str -> int, 1 đến n + 1), tên điểm dừng (str) | Đã chèn vào vị trí <i> (dịch <k> điểm). | Lỗi: Vị trí phải là số nguyên / Lỗi: Vị trí phải từ 1 đến <n + 1> / Lỗi: Tên điểm dừng phải có từ 1 đến 40 ký tự (lộ trình giữ nguyên) |
| 3 | Vị trí xóa (str -> int, 1 đến n) | Đã xóa <tên> (dịch <k> điểm). | Lỗi: Vị trí phải là số nguyên / Lỗi: Vị trí phải từ 1 đến <n> (lộ trình rỗng báo Vị trí phải từ 1 đến 0) |
| 4 (2 thao tác) | Thao tác 1-2 (str); chọn 2 nhập thêm vị trí k (str -> int) | 1: Đã đảo ngược (<k> lần đổi chỗ).; 2: Đã xoay (<k> lần đổi chỗ). | Vị trí k sai báo lỗi của read_pos hoặc rotate_route; k = 1 giữ nguyên (0 lần đổi chỗ); chọn thao tác sai in: Lựa chọn không hợp lệ. |
| Menu chính | Lựa chọn 1-5 (str) | Chạy đúng chức năng; chọn 5 in Chúc tài xế giao hàng thuận lợi! rồi dừng | Nhập sai (chữ, số ngoài 1-5, Enter trống) in: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. rồi hỏi lại |

## 2. Luồng chương trình

1. Khởi tạo lộ trình 5 điểm mẫu bằng make_route().
2. Chạy vòng lặp while True:
   - In menu chính 1-5 và đọc lựa chọn của người dùng.
   - Chọn 1: gọi show_route() để in toàn bộ điểm dừng nối nhau bằng " -> ".
   - Chọn 2: đọc vị trí bằng read_pos(), nhập tên điểm dừng rồi gọi insert_stop(); sai thì bắt ValueError và in "Lỗi: <thông báo>".
   - Chọn 3: đọc vị trí bằng read_pos(), gọi remove_stop() xóa điểm và in số điểm đã dịch; sai thì in "Lỗi: <thông báo>".
   - Chọn 4: hiện menu phụ (1 đảo ngược, 2 bắt đầu từ điểm thứ k). Chọn 1 gọi reverse_route(); chọn 2 đọc k và gọi rotate_route(); nhập sai báo "Lựa chọn không hợp lệ.".
   - Chọn 5: in lời chúc rồi break thoát chương trình.
   - Nhập khác 1-5: báo lựa chọn không hợp lệ rồi quay lại menu.

## 3. Số điểm phải dịch

Với lộ trình có n điểm dừng:

| Thao tác | Vị trí 1 | Giữa | Cuối | Big-O |
|---|---|---|---|---|
| Chèn | n | khoảng n / 2 | 0 (chèn ở vị trí n + 1) | O(n) |
| Xóa | n - 1 | khoảng n / 2 | 0 (xóa ở vị trí n) | O(n) |

Nhận xét: chèn ở cuối và xóa ở cuối đều không phải dịch điểm nào (O(1)), còn chèn hoặc xóa ở đầu/giữa đều tốn thời gian tuyến tính O(n).

## 4. Xoay bằng ba lần đảo

Chạy tay `rotate_route(route, 3)` trên 5 điểm mẫu ban đầu `[Kho Quận 1, Chợ Bến Thành, Nhà thờ Đức Bà, Landmark 81, Thảo Điền]` (đoạn đầu là chỉ số 0..1, đoạn sau là chỉ số 2..4):

| Bước | Lộ trình sau bước |
|---|---|
| Đảo đoạn đầu | `[Chợ Bến Thành, Kho Quận 1, Nhà thờ Đức Bà, Landmark 81, Thảo Điền]` |
| Đảo đoạn sau | `[Chợ Bến Thành, Kho Quận 1, Thảo Điền, Landmark 81, Nhà thờ Đức Bà]` |
| Đảo cả list | `[Nhà thờ Đức Bà, Landmark 81, Thảo Điền, Kho Quận 1, Chợ Bến Thành]` |

Vì sao ba lần đảo cho đúng kết quả: chia danh sách thành hai khối A (gồm k - 1 điểm đầu) và B (từ điểm thứ k đến cuối), tức `A + B`. Đảo riêng A và riêng B thành `A_đảo + B_đảo`. Khi đảo cả danh sách ở bước 3, thứ tự hai khối đổi sang trước-sau thành B đứng trước A, đồng thời từng khối bị đảo lần thứ hai nên quay lại đúng thứ tự ban đầu, ra đúng `B + A`.

Số lần đổi chỗ, bộ nhớ phụ:
- Số lần đổi chỗ theo n: đảo đoạn đầu tốn `(k - 1) // 2` lần, đảo đoạn sau tốn `(n - k + 1) // 2` lần, đảo cả list tốn `n // 2` lần; cộng lại khoảng `n` lần đổi chỗ (tối đa n lần -> thời gian O(n)). Ví dụ trên 5 điểm mẫu với k = 3 tốn 1 + 1 + 2 = 4 lần đổi chỗ; với 200.000 điểm và k = 100.001 tốn 200.000 lần đổi chỗ.
- Bộ nhớ phụ: cách ba lần đảo sửa trực tiếp tại chỗ, chỉ dùng thêm vài biến chỉ số và biến tạm nên bộ nhớ phụ là O(1). Trong khi đó cách cắt lát (`route[k-1:] + route[:k-1]`) phải tạo các list mới chứa toàn bộ n phần tử nên tốn thêm bộ nhớ phụ O(n).
