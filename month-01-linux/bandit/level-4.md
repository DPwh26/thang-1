# Bandit Level 4 → 5

## Lệnh đã dùng
```bash
ls
for i in {0..10}; do cat ./"-file0$i" echo; done
```

*(Phiên bản gọn và đúng cú pháp hơn: `for i in {0..9}; do cat ./"-file0$i"; echo; done`)*

## Giải thích
- Trong thư mục `inhere` có 10 file từ `-file00` đến `-file09`, trong đó chỉ có một file chứa chuỗi đọc được (mật khẩu), các file còn lại là dữ liệu nhị phân.
- Dùng vòng lặp `for` cho biến `$i` chạy qua từng số để đọc lần lượt tất cả các file thay vì gõ tay từng lệnh `cat`.
- Dùng `./"-file0$i"` (tương tự level 1 → 2) để tên file bắt đầu bằng `-` không bị `cat` hiểu nhầm là option.
- Thêm `echo` với mục đích in xuống dòng để tách nội dung các file cho dễ nhìn.
- **Lưu ý rút ra sau khi chạy:**
  - Trong thư mục chỉ có `-file00` → `-file09`, nên chỉ cần `{0..9}`; dùng `{0..10}` khiến lần lặp cuối đọc `./-file010` không tồn tại và báo `No such file or directory`.
  - Do thiếu dấu `;` giữa `cat ./"-file0$i"` và `echo`, lệnh `cat` hiểu nhầm `echo` là một tên file thứ hai nên báo `cat: echo: No such file or directory` (cần thêm `;` trước `echo` để `echo` chạy như một lệnh riêng).

## Lệnh / tùy chọn mới học
- `for i in {0..9}; do ...; done`: vòng lặp trong bash để lặp qua một dãy giá trị.
- `$i`: lấy giá trị hiện tại của biến `i` trong vòng lặp.
- `echo`: in ra màn hình (chạy riêng không tham số để in một dòng trống).
