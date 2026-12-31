# Bandit Level 11 → 12

## Lệnh đã dùng
```bash
bandit11@bandit:~$ tr 'a-zA-Z' 'n-za-mN-ZA-M' < data.txt
```

## Giải thích
- dữ liệu trong file được rot13 , lệnh tr (transalate) ở trên chuyển các kí tự 'a-z' thành 'n-za-m', tương tự với uppercase, < truyền nội dung file

## Lệnh / tùy chọn mới học
- tr 'a-z' 'n-za-m' là dịch kí tự , < truyền nội dung file
