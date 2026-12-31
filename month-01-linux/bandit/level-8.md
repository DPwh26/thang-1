# Bandit Level 8 → 9

## Lệnh đã dùng
```bash
bandit8@bandit:~$ sort data.txt | uniq -u
EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl
```

## Giải thích
- File data.txt có nhiều dòng trùng nhau, dùng sort để xếp các dòng trùng nhau gần nhau sau đó dùng uniq -u để hiển thị những dòng uniques

## Lệnh / tùy chọn mới học
- uniq lọc theo dòng trùng ( 2 dòng kề nhau có nội dung giống nhau) nên chỉ uniq -u thì vẫn sót các dòng giống nhau nhưng vị trí nằm cách nhau
- sort xếp các dòng giống nhau kề nhau
