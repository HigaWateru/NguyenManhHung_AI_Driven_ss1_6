# Trả lời bài N3 - Giữ phần đúng phạm vi, bỏ phần thừa

## Bảng quyết định xử lý từng tệp

| Tệp | Giữ hay bỏ | Lý do | Lệnh đã dùng |
|---|---|---|---|
| `src/tasks.js` | Giữ (đưa vào commit) | Đổi tên trường `due` thành `dueDate` ở các việc `T1`–`T3`, đúng phạm vi yêu cầu của chị Linh. | `git add src/filters.js src/tasks.js` và `git commit -m "Đổi tên trường ngày hạn thành dueDate"` |
| `src/filters.js` | Giữ (đưa vào commit) | Đổi tham chiếu `t.due` thành `t.dueDate` trong hàm `overdue`, đúng phạm vi yêu cầu. | `git add src/filters.js src/tasks.js` và `git commit -m "Đổi tên trường ngày hạn thành dueDate"` |
| `src/app.js` | Bỏ (khôi phục về commit cũ) | Agent tự ý thêm dòng `console.log('Ứng dụng Todo, bản 1.0.1');` nằm ngoài phạm vi đổi tên trường. | `git restore package.json src/app.js` |
| `package.json` | Bỏ (khôi phục về commit cũ) | Agent tự ý thêm trường `"version": "1.0.1"` nằm ngoài phạm vi đổi tên trường. | `git restore package.json src/app.js` |
| `src/tasks.backup.js` | Bỏ (xóa tệp thừa) | Tệp sao lưu chưa theo dõi (`??`) do agent tự tạo thừa, không thuộc phạm vi thay đổi. | `Remove-Item src/tasks.backup.js` |
| `data/tasks.json` (`data/`) | Giữ nguyên ngoài git | Dữ liệu thật của nhóm, đã được `.gitignore` bỏ qua (`!! data/`), không thêm vào git và không được xóa. | `git check-ignore -v data/tasks.json` và `git status --short --ignored` |

## Kiểm tra kết quả sau khi hoàn thành

- `git show --stat HEAD`:
```text
commit 712c35e948593391fe3775b85d80c28bdf8cc928
    Đổi tên trường ngày hạn thành dueDate

 src/filters.js | 2 +-
 src/tasks.js   | 6 +++---
 2 files changed, 4 insertions(+), 4 deletions(-)
```

- `git status --short --ignored`:
```text
!! data/
```

- `npm test`:
```text
ℹ tests 4
ℹ pass 4
ℹ fail 0
```
