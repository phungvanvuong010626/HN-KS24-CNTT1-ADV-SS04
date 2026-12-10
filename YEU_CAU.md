# Yêu cầu cho lệnh `undone`

Họ tên: Phùng Văn Vượng
Lớp: CNTT1

```text
Mục tiêu: Thêm lệnh `undone <số>` vào app Todo để mở lại một việc đã đánh dấu xong, đưa về trạng thái chưa xong.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal. Tệp chính là `todo.js` ở thư mục gốc, đang có ba lệnh `add`, `list`, `done`. Dữ liệu lưu trong `todos.json` cùng thư mục. Mỗi việc khi in có dạng `#<số> [ ] <tên>` hoặc `#<số> [x] <tên>`.

Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm. Không đổi tên hay đổi cách lưu của `todos.json`. Chỉ đổi trạng thái của đúng việc được chỉ định, giữ nguyên số và các việc khác. Ba lệnh cũ `add`, `list`, `done` phải giữ nguyên. Khi lỗi, in đúng một dòng lý do, thoát với mã 1 và giữ nguyên dữ liệu.

Tiêu chí hoàn thành:
- Có việc #1 "Đặt phòng họp" đã xong: `node todo.js undone 1` in `Đã mở lại #1: Đặt phòng họp`, thoát mã 0, sau đó `node todo.js list` in `#1 [ ] Đặt phòng họp`.
- Có việc #1 và #2 đều đã xong: `node todo.js undone 2` chỉ đổi #2 thành `[ ]`, `node todo.js list` vẫn giữ `#1 [x] ...`.
- Thiếu số hoặc số không hợp lệ: `node todo.js undone` và `node todo.js undone abc` đều in một dòng lỗi, thoát mã 1 và giữ nguyên `todos.json`.
- Số không có trong danh sách: `node todo.js undone 99` in một dòng lỗi, thoát mã 1 và giữ nguyên `todos.json`.
- Việc chưa xong: có việc #2 chưa xong, `node todo.js undone 2` in một dòng lỗi, thoát mã 1 và giữ nguyên `todos.json`.
- Ba lệnh cũ: `node todo.js add "A"`, `node todo.js done 1`, `node todo.js list` vẫn hoạt động và in đúng như trước.
```
