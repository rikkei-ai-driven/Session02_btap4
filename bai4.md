# Bài 4: Không tin lời "đã xong"

Họ tên: Nguyễn Trọng Đăng Dương

Lớp: K24_CNTT1

## Phần A. Đối chiếu với hợp đồng

| Điều thấy | Bằng chứng | Quyết định | Vì sao |
|---|---|---|---|
| Lọc việc chưa xong và sắp xếp theo số tăng dần | `const open = data.tasks.filter(t => !t.done).sort((a, b) => a.id - b.id);` | Giữ | Đúng yêu cầu tìm việc chưa xong có số nhỏ nhất. |
| In đúng tên và số của việc tiếp theo | `Việc tiếp theo: #1: Đặt phòng họp` | Giữ | Nội dung đúng mẫu hợp đồng. |
| Đăng ký lệnh `next` | `const commands = { add, list, done, next };` | Giữ | Cho phép người dùng chạy lệnh `next`. |
| Cập nhật hướng dẫn sử dụng | `fail('Cách dùng: node todo.js add "<tên việc>" \| list \| done <số> \| next');` | Giữ | Hướng dẫn đã bổ sung lệnh mới. |
| In thêm dòng DEBUG | `DEBUG open = 2` | Loại bỏ | Hợp đồng không cho phép in thêm nội dung ngoài mẫu quy định khi chạy `next`. |
| Hàm `listOpen()` không được sử dụng | `function listOpen() {` | Loại bỏ | Hàm `next()` đã tự lọc danh sách việc chưa xong nên hàm này bị thừa. |
| Agent tự thêm tệp README.md | `- Thêm tệp README.md giải thích cách dùng ba lệnh cũ và lệnh mới.` | Loại bỏ | Hợp đồng chỉ cho phép sửa `todo.js`, không được thêm tệp khác. |
| Lệnh next bị lỗi khi mọi việc đã xong | `TypeError: Cannot read properties of undefined (reading 'id')` | Sửa | Khi không còn việc chưa xong, `task` là undefined nhưng chương trình vẫn truy cập `task.id`. |
| Chương trình thoát với mã lỗi khi hết việc | `exit=1` | Sửa | Hợp đồng yêu cầu in `Không còn việc nào chưa xong.` và thoát với mã 0. |
| Agent báo các test đều qua nhưng thiếu bằng chứng | `- Chạy thử, các test đều qua.` Trong kết quả chạy lại xuất hiện `TypeError: Cannot read properties of undefined (reading 'id')` | Sửa | Không có kết quả test chứng minh lời báo cáo và lần chạy thực tế vẫn phát sinh lỗi. |

## Phần B. Kết luận

Em quyết định trả lại bản agent giao vì vẫn còn lỗi khi không có việc chưa xong, in thừa dòng DEBUG và thêm tệp ngoài phạm vi yêu cầu.

Yêu cầu gửi lại cho agent: "Hãy sửa hàm `next()` trong `todo.js` để xử lý trường hợp danh sách việc chưa xong rỗng, xóa dòng DEBUG, loại bỏ hàm `listOpen()` không sử dụng và tệp README.md tự thêm. Chạy lại `node todo.js next` khi còn việc và khi mọi việc đã xong, bảo đảm chỉ in đúng mẫu hợp đồng, thoát với mã 0 và cung cấp kết quả chạy thực tế."

## Tự kiểm trước khi nộp

- [x] Mỗi dòng ở Phần A có bằng chứng cụ thể, không viết chung chung.
- [x] Cột Quyết định chỉ có ba chữ Giữ / Sửa / Loại bỏ.
- [x] Kết luận nói rõ nhận hay trả lại.