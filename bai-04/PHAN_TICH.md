# Phân tích và thiết kế: soát vé Lotte Cinema

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Quét vé | Lựa chọn `1`, mã vé (chuỗi), ví dụ ` lt1001 ` | `Mời vào, ghế F07.`; thêm `LT1001` vào `scanned`. | Quét trùng: `Lỗi: Vé LT1001 đã quét, ghế F07`. Vé lạ hoặc đã hoàn: `Lỗi: Vé không thuộc suất chiếu này: <MÃ>`. Không thay đổi dữ liệu khi lỗi. Sự kiện lớn vẫn tra cứu trực tiếp, không duyệt danh sách vé. |
| 2. Hoàn vé | Lựa chọn `2`, mã vé (chuỗi) | `Đã hoàn vé, ghế H10 được mở bán lại.` nếu hoàn `LT1005`; xóa vé khỏi `tickets`, không đổi `scanned`. | Vé đã quét: `Lỗi: Vé đã quét, không hoàn được`. Vé lạ hoặc đã hoàn: `Lỗi: Vé không thuộc suất chiếu này: <MÃ>`. |
| 3 → 1. Số khách đã vào | Lựa chọn `3`, rồi `1` (chuỗi) | `Đã vào k/n khách`, với `k` là số vé đã quét, `n` là số vé còn hiệu lực. | Sau khi hoàn vé, `n` giảm nhưng `k` không đổi. Chưa quét vé nào thì `k = 0`. |
| 3 → 2. Vé chưa vào | Lựa chọn `3`, rồi `2` (chuỗi) | `Chưa vào: LT1002 (F08), ...` theo thứ tự bán, bỏ qua vé đã quét hoặc đã hoàn. | Hết vé chưa vào thì in `Chưa vào: không có`. |
| 4. Thoát | Lựa chọn `4` (chuỗi), không hỏi thêm | `Đã vào k/n khách. Đóng cửa phòng chiếu!` rồi kết thúc. | Vẫn in số khách và thoát bình thường nếu chưa ai vào. |
| Lựa chọn khác | Ví dụ `9`, chữ hoặc dòng trống | Không thực hiện thao tác. | Menu chính: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` Menu phụ: `Lựa chọn không hợp lệ.` Sau đó trở về menu chính. |

## 2. Luồng chương trình

1. Khởi tạo `tickets = make_show()` và `scanned = set()`. Mọi mã trong `scanned` luôn còn trong `tickets`, vì vé đã quét không được hoàn.
2. In menu chính, đọc lựa chọn và bỏ khoảng trắng hai đầu. Với chức năng `1` hoặc `2`, đọc thêm mã vé rồi chuẩn hóa bằng `strip().upper()` trong hàm nghiệp vụ.
3. `scan()` tra ghế trong `tickets`, từ chối vé không còn hiệu lực hoặc đã quét. Nếu hợp lệ, thêm mã vào `scanned`, trả ghế và CLI in lời mời vào.
4. `refund()` kiểm tra vé còn hiệu lực và chưa quét, sau đó xóa mã khỏi `tickets` bằng `pop()` và trả ghế được mở bán lại.
5. Với chức năng `3`, hiển thị menu phụ và đọc một lựa chọn. In số khách từ `len(scanned)` và `len(tickets)`, hoặc duyệt `tickets` để liệt kê vé chưa quét theo thứ tự bán.
6. CLI bắt `ValueError` để in `Lỗi: <thông báo>` rồi tiếp tục. Sau khi xử lý xong một lựa chọn, in lại menu chính. Chọn `4` thì in số khách đã vào và kết thúc. Hàm nghiệp vụ không gọi `input()` hay `print()`.

## 3. Sau từng thao tác

Các lượt quét đầu lấy từ màn hình mẫu; các thao tác tiếp theo lấy từ kịch bản phím của `kiem_tra.py`.

| Thao tác | `scanned` | Số vé của suất | Kết quả |
|---|---|---|---|
| Bắt đầu | `set()` | 8 | Chưa có khách vào. |
| Quét `LT1001` | `{"LT1001"}` | 8 | Mời vào ghế F07. |
| Quét `lt1001` | `{"LT1001"}` | 8 | Báo vé đã quét, ghế F07. |
| Quét `LT2001` | `{"LT1001"}` | 8 | Báo vé không thuộc suất chiếu. |
| Quét `lt1003` | `{"LT1001", "LT1003"}` | 8 | Mời vào ghế G01. |
| Hoàn `LT1005` | `{"LT1001", "LT1003"}` | 7 | Ghế H10 được mở bán lại. |
| Hoàn `LT1003` | `{"LT1001", "LT1003"}` | 7 | Từ chối vì vé đã quét. |
| Thống kê `1` | `{"LT1001", "LT1003"}` | 7 | `Đã vào 2/7 khách`. |
| Thống kê `2` | `{"LT1001", "LT1003"}` | 7 | Chưa vào: `LT1002 (F08), LT1004 (G02), LT1006 (H11), LT1007 (A01), LT1008 (A02)`. |
| Thống kê `9` | `{"LT1001", "LT1003"}` | 7 | Lựa chọn menu phụ không hợp lệ. |
| Quét `LT1005` | `{"LT1001", "LT1003"}` | 7 | Báo vé không thuộc suất chiếu vì đã hoàn. |
| Chọn `8` ở menu chính | `{"LT1001", "LT1003"}` | 7 | Lựa chọn menu chính không hợp lệ. |
| Chọn `4` để thoát | `{"LT1001", "LT1003"}` | 7 | `Đã vào 2/7 khách. Đóng cửa phòng chiếu!` |

## 4. Dict, set và Big-O

- **`tickets` là dict:** Cần ánh xạ từ mã vé sang ghế, tra cứu và xóa theo mã trong `O(1)` trung bình. Dict giữ thứ tự thêm, nên xóa vé đã hoàn không làm đổi thứ tự bán của các vé còn lại.
- **`scanned` là set:** Chỉ cần biết mã đã quét hay chưa, không cần lưu ghế lần nữa hoặc giữ thứ tự quét. Kiểm tra và thêm mã có chi phí `O(1)` trung bình. Dùng list sẽ tốn `O(k)` khi tìm mã trong `k` vé đã quét, nhất là khi kiểm tra một vé mới.

Gọi `n` là số vé còn hiệu lực, `k` là số vé đã quét và `p = n - k` là số vé chưa vào. Bảng dưới tính tra cứu băm theo chi phí trung bình và coi độ dài mã và ghế là cố định. Nếu mã nhập dài `L` ký tự thì riêng bước chuẩn hóa của `scan()` và `refund()` tốn thêm `O(L)`.

| Hàm | Thời gian trung bình | Bộ nhớ phụ |
|---|---|---|
| `scan` | `O(1)`: tra ghế, kiểm tra và thêm mã vào set | `O(1)` mỗi lần gọi; set lưu tổng cộng `O(k)` mã |
| `refund` | `O(1)`: kiểm tra mã và xóa khỏi dict | `O(1)` |
| `arrived_line` | `O(1)`: đọc độ dài set và dict | `O(1)` |
| `not_arrived` | `O(n)`: duyệt dict một lần và tra set cho mỗi mã | `O(p)` cho danh sách kết quả |
