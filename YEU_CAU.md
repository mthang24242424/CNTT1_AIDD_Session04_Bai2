# Yêu cầu cho lệnh `undone`

Họ tên: Nguyễn Mạnh Thắng
Lớp: CNTT1

Nhiệm vụ: viết khung bốn phần cho lệnh mới `undone <số>`, dựa trên `HOP_DONG.md` (hợp đồng app Todo hiện tại) và đề bài bên dưới. Việc giao cho agent làm ở Bài 3.

## Việc cần làm (đề bài)

Thêm lệnh `undone <số>`: mở lại một việc đã đánh dấu xong, để nó trở lại chưa xong.

- Làm được: in `Đã mở lại #<số>: <tên việc>`, việc đó trở lại `[ ]` khi `list`.
- Chỉ đổi đúng việc được chỉ định, các việc khác giữ nguyên.
- Không làm được thì in **một dòng** nêu lý do, thoát với mã 1 và giữ nguyên dữ liệu. Có bốn trường hợp: thiếu số, số không hợp lệ (ví dụ `abc`), số không có trong danh sách, việc đó chưa xong.
- Ba lệnh cũ `add`, `list`, `done` phải chạy y như trước.
- Chỉ sửa `todo.js`. Không cài gói npm, không đổi tên hay đổi cách lưu của `todos.json`.

## Khung yêu cầu

```text
Mục tiêu: Thêm lệnh `undone <số>` vào app Todo để mở lại một việc đã đánh dấu xong: việc đó trở lại `[ ]`, số việc và các việc khác giữ nguyên.

Bối cảnh: Tệp chính `todo.js` (Node 22, chỉ dùng mô-đun có sẵn của Node) đang có ba lệnh: `add "<tên>"`, `list`, `done <số>`. Dữ liệu lưu trong `todos.json` cùng thư mục, mỗi việc có `id`, `title`, `done`. Hàm `fail(message)` sẵn có: in một dòng lỗi rồi thoát mã 1; hàm `done` là mẫu để viết `undone` (kiểm tra số, tìm việc, đổi `done`).

Ràng buộc: Chỉ sửa `todo.js`, không đụng tệp nào khác. Không cài gói npm, không đổi tên hay cách lưu của `todos.json`. Ba lệnh `add`, `list`, `done` chạy và in đúng y như trước. `undone` chỉ đổi `done` của đúng việc được chỉ định. Khi không làm được: in đúng một dòng lý do, thoát mã 1, không ghi gì vào `todos.json`.

Tiêu chí hoàn thành:
- `node todo.js add "Việc A"` rồi `node todo.js done 1` rồi `node todo.js undone 1` in đúng `Đã mở lại #1: Việc A`, và `node todo.js list` hiện `#1 [ ] Việc A`.
- `node todo.js undone 2` khi #2 chưa xong và #1 đã xong: chỉ #1 đổi, `node todo.js list` hiện `#1 [ ] ...` và `#2 [ ] ...` đúng trạng thái cũ.
- `node todo.js undone abc` (số không hợp lệ) và `node todo.js undone 99` (số không có trong danh sách) mỗi lệnh in đúng một dòng lý do, thoát mã 1, `todos.json` giữ nguyên.
- `node todo.js undone` (thiếu số) cũng in đúng một dòng lý do, thoát mã 1, dữ liệu giữ nguyên.
- `node todo.js add "B"`, `node todo.js list`, `node todo.js done 1` vẫn in đúng như trước khi có undone, không dòng in thừa.
```

## Tự kiểm

- [x] Mục tiêu chỉ một việc.
- [x] Bối cảnh cho agent biết tệp nào, lệnh nào đang có, dữ liệu lưu ở đâu.
- [x] Ràng buộc nêu rõ cái gì không được đụng tới.
- [x] Mỗi tiêu chí là một lệnh gõ được cộng kết quả mong đợi.
- [x] Đủ bốn trường hợp lỗi và cả lệnh cũ.
