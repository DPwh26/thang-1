# Bandit Level 8 → 9

## Lệnh đã dùng
```bash
grep -w millionth data.txt
```

## Giải thích
- File `data.txt` có rất nhiều dòng nên dùng `grep` để lọc nhanh dòng chứa từ `millionth`.
- Dùng thêm cờ `-w` để chỉ chọn dòng chứa chính xác nguyên từ `millionth`, tránh khớp nhầm khi `millionth` nằm bên trong một từ khác.

## Lệnh / tùy chọn mới học
- `grep <từ-khóa> <file>`: tìm và in ra các dòng chứa từ khóa trong file.
- `-w`: chỉ khớp chính xác theo nguyên từ (word match).
