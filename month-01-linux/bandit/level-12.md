# Bandit Level 12 → 13

## Lệnh đã dùng
```bash
mv
gzip/ bzip2/tar/xxd

```

## Giải thích
- file data.txt đề cho là file hexdump, dùng xxd -r data.txt data để convert sang binary file, sau đó dùng file data để xác định đó là file nén gì (.gz, .bz2, .tar) thì đổi tên tương ứng và dùng lệnh giải nén (-d hoặc -xf với tar) cho đến khi ra output cuối cùng 

## Lệnh / tùy chọn mới học
- xxd -r convert hexdump to binary
- gzip/bzip2 -d : decompress file
- tar -xf : extract file (-f read archive content from terminal)
