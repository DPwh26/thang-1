# Bandit Level 5 → 6

## Lệnh đã dùng
```bash
find .
find . -size 1033c
cat ./maybehere07/.file2
```

## Giải thích
- Dùng `find .` để liệt kê cấu trúc bên trong thư mục `inhere` và thấy có rất nhiều thư mục con `maybehere00` → `maybehere19`.
- Dùng `find . -size 1033c` để tìm từ thư mục hiện tại (`.`) trở xuống các file có kích thước chính xác `1033` byte theo yêu cầu đề bài, tìm ra đúng một file là `./maybehere07/.file2`.
- Dùng `cat ./maybehere07/.file2` để đọc mật khẩu.

## Lệnh / tùy chọn mới học
- `find .`: tìm kiếm file và thư mục đệ quy từ thư mục hiện tại (`.`).
- `-size 1033c`: lọc file theo kích thước; chữ `c` là đơn vị **byte**.
