# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

- Họ tên: Nguyễn Mạnh Thắng
- Lớp: CNTT1
- Chế độ đã dùng trong Antigravity (Fast hay Planning): dùng AI Kiro (trong Kiro IDE) thay cho Antigravity theo xác nhận của người làm bài; khung giao nguyên văn, người làm bài soát `git diff` từng dòng thay cho Accept/Reject
- Cài đặt hỏi trước đã bật: người làm bài trực tiếp xem từng dòng diff của `todo.js` trước khi quyết định Giữ
- Ngày làm: 10/12/2026

## 1. Các lệnh đã chạy, kết quả đọc được

Ghi theo thứ tự thực hiện. Cột "Lệnh" chép nguyên lệnh trong dấu backtick, cột "Kết quả" chép dòng quan trọng nhất.

| Bước | Lệnh | Kết quả |
|---|---|---|
| Trước khi giao: bản lưu | `node todo.js add` x2, `node todo.js done 1`, `node todo.js list > ../ban_luu.txt` | `#1 [x] Đặt phòng họp` / `#2 [ ] Gửi lịch demo` (tạo bằng `cmd /c` để ra UTF-8, PowerShell `>` ghi UTF-16 gây diff nhị phân) |
| Sau khi agent xong: bộ kiểm tra | `node kiem_tra.js` | 8/8 đạt (trước khi có undone: 5/8) |
| Sau khi agent xong: bản sau | `node todo.js undone 1`, `node todo.js done 1`, `node todo.js list > ../ban_sau.txt` | sau khi đưa dữ liệu về trạng thái bước 3: `#1 [x] Đặt phòng họp` / `#2 [ ] Gửi lịch demo` |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | không in gì — hai bản giống nhau |
| Xem agent đã sửa gì | `git diff --stat` | chỉ `todo.js`, +14/−2 dòng |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | chạy `node kiem_tra.js` | 8/8 tình huống đạt: 4 tình huống undone đúng (mở lại, list hiện `[ ]`, chỉ đụng đúng việc, lỗi việc chưa xong) + 4 tình huống cũ |
| Diff (tệp nào bị đổi) | `git status --short`, `git diff --stat` | chỉ ` M todo.js`; không tệp lạ, không tệp ngoài `todo.js`, không dòng debug |
| Tự chạy app | `node todo.js undone 1`, `node todo.js list`, `node todo.js undone abc` | in `Đã mở lại #1: Đặt phòng họp`; `list` hiện `#1 [ ]` (đúng: #1 mở lại, #2 không đụng); lỗi in đúng một dòng `Số việc không hợp lệ: "abc".` |

## 3. Quyết định

Mỗi chỗ đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Agent chỉ thêm hàm `undone` vào `todo.js` theo đúng mẫu `done`, không đụng tệp khác | Giữ | đúng ràng buộc "chỉ sửa todo.js", diff gọn +14/−2 |
| Dòng "Cách dùng" được cập nhật thêm `undone <số>` | Giữ | hướng dẫn dùng đủ 4 lệnh khi gõ sai, không phải dòng in thừa |
| Không thấy chỗ hỏng | Giữ | Bằng chứng: 8/8 (đủ 4 trường hợp lỗi: thiếu số, `abc`, `99`, việc chưa xong — mỗi lỗi 1 dòng, thoát mã 1, `todos.json` giữ nguyên); `add`/`list`/`done` in y như trước; `git diff --no-index` giữa bản lưu và bản sau không in gì |

## 4. Số liệu

- Số lượt em gửi cho agent: 1 (giao khung 1 lần, agent làm đúng ngay, không cần gửi câu sửa)
- Bộ kiểm tra ngay khi agent báo xong: 8/8
- Bộ kiểm tra sau khi em xử lý: 8/8 (không cần xử lý thêm)
- Agent có sửa tệp nào ngoài `todo.js` không: không (`git status --short` chỉ hiện ` M todo.js`)

## Kết quả lệnh `git log --oneline`

```text
265a867 Thêm lệnh undone
19dd54b Yêu cầu: lệnh undone
b334ea4 Điểm xuất phát
```
