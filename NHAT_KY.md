# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

(Xem `../VI_DU_NHAT_KY.md` để biết mức chi tiết mong đợi.)

- Họ tên: Phùng Văn Vượng
- Lớp: CNTT1
- Chế độ đã dùng trong Antigravity (Fast hay Planning): ...
- Cài đặt hỏi trước đã bật: ...
- Ngày làm: 2026-12-10

## 1. Các lệnh đã chạy, kết quả đọc được

Ghi theo thứ tự thực hiện. Cột "Lệnh" chép nguyên lệnh trong dấu backtick, cột "Kết quả" chép dòng quan trọng nhất.

| Bước | Lệnh | Kết quả |
|---|---|---|
| Trước khi giao: bản lưu | `node todo.js list > ../ban_luu.txt` | `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo` |
| Sau khi agent xong: bộ kiểm tra | `node kiem_tra.js` | `8/8 tình huống đạt.` (mã thoát 0) |
| Chạy thật: mở lại việc #1 | `node todo.js undone 1` | `Đã mở lại #1: Đặt phòng họp` |
| Chạy thật: xem danh sách | `node todo.js list` | `#1 [ ] Đặt phòng họp` và `#2 [ ] Gửi lịch demo` |
| Chạy thật: trường hợp lỗi | `node todo.js undone 2` | `Việc #2 chưa xong.` (mã thoát 1) |
| Khôi phục dữ liệu về bước 3 | `node todo.js done 1` | `Đã xong #1: Đặt phòng họp` |
| Sau khi agent xong: bản sau | `node todo.js list > ../ban_sau.txt` | `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo` |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Không in gì (mã thoát 0, hai bản giống hệt nhau) |
| Xem agent đã sửa gì | `git diff --stat` | `todo.js | 20 +++++++++++++++++---` (1 file changed, 17 insertions(+), 3 deletions(-)) |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy `node kiem_tra.js` | Đạt 8/8 tình huống: lệnh cũ (`add`, `list`, `done`), mở lại việc #1, `list` hiện `[ ]`, chỉ sửa việc chỉ định, và đủ 4 tình huống lỗi (`99`, `abc`, thiếu số, việc chưa xong). |
| Diff (tệp nào bị đổi) | Chạy `git status --short` và `git diff --stat` | Chỉ có `todo.js` thay đổi (`M todo.js`, `+17/-3`), không có tệp thừa nào được tạo. |
| Tự chạy app | Chạy `node todo.js undone 1`, `node todo.js list`, `node todo.js undone 2`, khôi phục `done 1` rồi so `../ban_luu.txt` với `../ban_sau.txt` | `undone 1` mở lại đúng việc #1; `undone 2` báo lỗi một dòng `Việc #2 chưa xong.` với mã thoát 1; sau khi `done 1`, `git diff --no-index` giữa hai bản lưu không có khác biệt. |

## 3. Quyết định

Mỗi chỗ đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| `todo.js` thêm lệnh `undone` và hàm dùng chung `loadTask` | Giữ | Đúng phạm vi `YEU_CAU.md`, tránh lặp logic kiểm tra số việc với `done`, qua 8/8 tình huống của `kiem_tra.js`. |
| Không thấy tệp thừa hay thay đổi ngoài `todo.js` | Giữ | `git status --short` chỉ hiện `M todo.js`; `todos.json` đã được `.gitignore` bỏ qua. |

## 4. Số liệu

- Số lượt em gửi cho agent: 1
- Bộ kiểm tra ngay khi agent báo xong: 8/8
- Bộ kiểm tra sau khi em xử lý: 8/8
- Agent có sửa tệp nào ngoài `todo.js` không: Không
