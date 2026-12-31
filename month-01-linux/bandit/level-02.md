# Bandit Level 2 → 3

## Lệnh đã dùng
```bash
cat -- "--spaces in this filename--"
```

## Giải thích
- Tên file `--spaces in this filename--` có hai vấn đề: bắt đầu bằng `--` và có chứa dấu cách.
- Dấu `--` đứng trước tên file báo cho `cat` biết đã hết phần option/flag, mọi thứ phía sau đều được coi là tên file.
- Dấu ngoặc kép `"..."` bọc toàn bộ tên file lại để shell không tách phần có dấu cách thành nhiều tên file riêng.

## Lệnh / tùy chọn mới học
- `--`: đánh dấu kết thúc danh sách option của lệnh.
- `"..."`: bọc tên file có dấu cách thành một đối số duy nhất.
