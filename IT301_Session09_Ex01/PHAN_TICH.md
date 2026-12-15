# Phân tích và thiết kế hàng chờ Viettel Post

## 1. Input và output

| Chức năng | Input | Output thường và trường hợp sai |
|---|---|---|
| Xem hàng | Không có | In chuỗi từ head đến None và số khách đang chờ |
| Lấy số | Không có | Thêm số kế tiếp ở tail, ví dụ VP005. Số lượt đã cấp không giảm khi khách bỏ về |
| Gọi khách | Không có | Lấy head và mời khách đến quầy. Hàng trống thì in `Không còn khách trong hàng chờ.` |
| Tra vị trí | Số thứ tự, không phân biệt chữ hoa thường | In vị trí tính từ 1 và số người phía trước. Sai dạng báo `Lỗi: Số thứ tự phải có dạng VP và 3 chữ số`; không tìm thấy báo `Lỗi: Không có số VPxxx trong hàng chờ` |
| Khách bỏ về | Số thứ tự | Xóa đúng node, kể cả tail. Sai dạng và không có số thì báo lỗi tương ứng như tra vị trí |
| Thoát | Chọn 6 | In `Bưu cục đóng cửa. Hẹn gặp lại!` rồi dừng |
| Menu | Lựa chọn ngoài 1-6 hoặc chữ | In `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` rồi hỏi lại |

## 2. Luồng chương trình

Tạo hàng mẫu bằng cách cấp 4 số. Sau đó hiện menu, đọc lựa chọn và chạy chức năng tương ứng. Lỗi dữ liệu được bắt tại menu nên chương trình vẫn tiếp tục. Chọn 6 thì kết thúc.

## 3. Sơ đồ head, tail

Ban đầu:

`head -> VP001 -> VP002 -> VP003 -> VP004 <- tail`

Gọi khách VP001, bỏ node head:

`head -> VP002 -> VP003 -> VP004 <- tail`

Lấy số VP005, nối sau tail:

`head -> VP002 -> VP003 -> VP004 -> VP005 <- tail`

Nếu khách cuối VP005 bỏ về, tail lùi lại VP004:

`head -> VP002 -> VP003 -> VP004 <- tail`

Nếu xóa node cuối, node trước đó thành tail và `tail.next = None`. Nếu lấy khách cuối bằng gọi số thì cả `head` và `tail` đều là None.

## 4. Trường hợp biên của remove_first và remove

| Phương thức | Trường hợp | Kết quả mong đợi |
|---|---|---|
| remove_first | Rỗng | Báo `IndexError("danh sách rỗng, không có phần tử để lấy")` |
| remove_first | Một node | Trả giá trị node; head và tail về None |
| remove_first | Nhiều node | Trả giá trị head; head chuyển sang node kế tiếp, tail giữ nguyên |
| remove | Rỗng | Trả False, head và tail vẫn None |
| remove | Một node, có giá trị | Trả True, head và tail về None |
| remove | Trúng head | Trả True, head chuyển sang node kế tiếp |
| remove | Trúng tail | Trả True, tail lùi về node trước và next của tail là None |
| remove | Không có giá trị | Trả False, hàng không đổi |

## 5. Big-O

Gọi n là số node trong hàng.

| Phương thức | Big-O | Lý do |
|---|---|---|
| add_last | O(1) | Có sẵn tail |
| remove_first | O(1) | Chỉ đổi head, có thể đổi tail |
| count | O(n) | Duyệt cả hàng |
| find | O(n) | Có thể phải tìm đến cuối |
| remove | O(n) | Tìm node cần xóa |
| take_ticket | O(1) | Tăng số lượt và gọi add_last |