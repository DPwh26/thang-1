# Bandit Level 1 → 2

## Lệnh đã dùng
```bash
ls
cat ./-
```

## Giải thích
- Dùng `ls` thấy có một file tên là `-`.
- Không dùng `cat -` vì dấu `-` đứng một mình bị `cat` hiểu là đọc dữ liệu từ bàn phím (standard input) thay vì đọc file.
- Dùng `cat ./-` để chỉ rõ đường dẫn đến file `-` trong thư mục hiện tại (`.`), giúp hệ thống nhận diện đúng đó là một file.

## Lệnh / tùy chọn mới học
- `./<tên-file>`: chỉ đường dẫn tương đối của file trong thư mục hiện tại, dùng để tránh tên file bắt đầu bằng `-` bị hiểu nhầm thành option hoặc stdin.
