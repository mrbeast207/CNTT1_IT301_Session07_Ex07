# Phân tích lỗi gộp danh sách phát

- Sau lệnh nối thẳng `target.tail.next = source.head`:
  - `mine`: `ZM001 -> ZM002 -> ZM003 (tail cũ) -> ZM003 -> ZM004 -> ZM005 (shared.tail) -> None`
  - `shared`: `ZM003 -> ZM004 -> ZM005 -> None`
  - Các node `ZM003` (thứ hai), `ZM004`, `ZM005` đang nằm chung trên chuỗi liên kết từ `shared` nối sang `mine` (dùng chung node giữa hai danh sách).

- Vì sao `shared.add_last("ZM006")` làm `mine` có thêm `ZM006`: do `mine` bị nối thẳng vào chuỗi node của `shared` và `shared.tail` vẫn là node cuối `ZM005` của chuỗi đó, nên khi thêm vào cuối `shared`, node `ZM006` gắn ngay sau `ZM005` mà `mine` cũng đang đi qua.

- Trạng thái `mine.tail` và hậu quả khi gọi `mine.add_last("ZM007")`:
  - Sau lệnh nối cũ, `mine.tail` vẫn trỏ vào node `ZM003` (node cuối cũ của `mine`), không phải `ZM005`.
  - Nếu gọi `mine.add_last("ZM007")`, `ZM007` sẽ được gắn vào `ZM003.next`, làm đứt/ghi đè nhánh liên kết từ `ZM003` sang `ZM003 (thứ hai) -> ZM004 -> ZM005` trong `mine`, đồng thời `mine.tail` thành `ZM007`.
  - Còn `shared` vẫn đi từ `shared.head` (`ZM003`) qua `ZM004 -> ZM005 -> ZM006 -> None` nên không bị đổi phần đầu chuỗi đó, nhưng nếu `shared` thêm tiếp vào cuối thì lại nối sau `ZM006`.

- Cách đưa bài sang `target` cho độc lập: duyệt từng node của `source` và gọi `target.add_last(current.value)` vì `add_last` tự tạo `Node` mới riêng cho `target` và tự cập nhật `head`, `tail`, `size`.

- Kiểm tra trùng và tăng biến đếm: dùng `target.find(current.value) is None` để kiểm tra bài chưa có trong `target`; chỉ tăng biến đếm `added += 1` khi thật sự gọi `target.add_last(...)` (bỏ qua nếu đã tồn tại).

- Lỗi `AttributeError` khi `target` rỗng và trường hợp rỗng ở cách làm mới:
  - Code cũ gọi `target.tail.next`, khi `target` rỗng thì `target.tail` là `None` nên báo `AttributeError: 'NoneType' object has no attribute 'next'`.
  - Cách làm mới duyệt `source.head` và gọi `target.add_last(...)`, bên trong `add_last` đã xử lý sẵn `if self.head is None:` nên không cần viết nhánh xử lý rỗng riêng trong `append_all`.

- Độ phức tạp thời gian (với $n$ là số bài của `target`, $m$ là số bài của `source`):
  - Mỗi trong $m$ bài của `source` phải gọi `target.find(...)` duyệt qua tối đa $n$ bài của `target`, nên tốn khoảng $O(m \cdot n)$ (hoặc $O(m \cdot (n + m))$ tính cả phần `target` phình lên tối đa $n + m$).
  - Phần tốn nhất là vòng lặp kiểm tra trùng `target.find(...)` cho từng phần tử của `source`.

- Khi nào nối thẳng hai danh sách là chấp nhận được: khi hai danh sách không cần giữ độc lập với nhau, không cần lọc trùng, không dùng lại `source` sau khi gộp (hoặc chủ động hủy/không đụng tới `source` nữa), và có cập nhật đúng `target.tail` (nếu `source` không rỗng) cùng `target.size`.