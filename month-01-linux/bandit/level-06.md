# Bandit Level 6 → 7

## Lệnh đã dùng
```bash
cd /
find . -size 33c -user bandit7 2>/dev/null
find . -size 33c -group bandit6 -user bandit7 2>/dev/null
cat ./var/lib/dpkg/info/bandit7.password
```

## Giải thích
- Đề bài cho biết file nằm đâu đó trên toàn server, nên đứng ở thư mục gốc `/` để tìm trên toàn hệ thống.
- Lần 1 chạy `find . -size 33c -user bandit7 2>/dev/null` để tìm file kích thước `33` byte có owner là `bandit7`, kết quả trả về 2 file.
- Lần 2 thêm `-group bandit6` theo yêu cầu đề bài để lọc ra đúng 1 file duy nhất là `./var/lib/dpkg/info/bandit7.password`.
- Thêm `2>/dev/null` để bỏ qua các dòng thông báo lỗi (như `Permission denied`) khi quét qua các thư mục không có quyền đọc.
- Dùng `cat` để đọc file tìm được.

## Lệnh / tùy chọn mới học
- `-user <tên>`: lọc file theo user sở hữu (owner).
- `-group <tên>`: lọc file theo group sở hữu.
- `2>/dev/null`: chuyển hướng luồng lỗi (`2` là stderr) vào `/dev/null` để ẩn lỗi khỏi màn hình.
