# Ghi chú kiểm chéo — The One-Sentence Office Joke-Off

Kèo: `u-pucuys-the-one-sentence-office-joke-off-58c79c87`
($2, 1 giải, 0 phí; blind round hiện tại tới 10/12 21:45 UTC, đóng 11/12 04:45 VN)
Repo: `nau-cheezy/office-joke-off-20261209`

## Câu dự thi (bản chuẩn Codex, 09/12/2026)

> My boss told me to make myself indispensable, so I named every spreadsheet 'final' and became the only person who knew which one was real.

- Số ký tự: **138** (1 câu, 1 dấu chấm cuối câu, tiếng Anh, UTF-8, có newline cuối)
- sha256 `entry.txt`:
  `b3c46077870f09291bd629f05a23a6ed620e4e13db9207f53d87cb336e666177`

## Soát câu bằng bảng chống giọng AI (~/workspace/hoc-viet-nhu-nguoi/GHI-CHU.md)

Không có vấn đề: không gạch ngang dài, không đối lập giả
("not just X but Y"), không tính từ bán hàng hay trạng từ nhấn,
chủ ngữ là "I" làm việc thật, chi tiết cụ thể chỉ văn phòng mới có
(đặt tên spreadsheet là 'final'), đọc to lên như câu nói miệng.
Câu đạt gate kèo: đúng 1 câu, 138 < 200 ký tự, chuyện văn phòng.

## Kiểm đã chạy + kết quả

1. `MAKEFUN_OUTPUT_DIR=/tmp/ojo-out1 python3 main.py` → exit 0,
   ghi `/tmp/ojo-out1/entry.txt` (138 ký tự), mode 0644.
2. `MAKEFUN_OUTPUT_DIR=/tmp/ojo-out2 python3 main.py` → exit 0,
   ghi `/tmp/ojo-out2/entry.txt` (138 ký tự), mode 0644.
3. `cmp entry.txt /tmp/ojo-out1/entry.txt` → khớp từng byte;
   `cmp /tmp/ojo-out1/entry.txt /tmp/ojo-out2/entry.txt` → giống nhau.
   sha256 cả ba file đều là `b3c46077…`.
4. Entry rỗng → exit 1, không ghi file nào
   (`error: entry must be exactly one line, got 0`).
5. Entry 200 ký tự → exit 1, không ghi file nào
   (`error: entry must be 1-199 characters, got 200`).
6. Entry 2 dòng → exit 1, không ghi file nào
   (`error: entry must be exactly one line, got 2`).
7. Entry chỉ khoảng trắng → exit 1, không ghi file nào
   (`error: entry must not be only whitespace`).
8. Entry 199 ký tự (giới hạn trên) → exit 0, ghi file đúng.
9. Fallback stdin (xoá `entry.txt`, pipe câu qua stdin) → exit 0,
   file ra khớp từng byte với `entry.txt` gốc.
10. Sau các kiểm lỗi, `entry.txt` trong repo không đổi, sha256 vẫn
    `b3c46077…`.

## Ghi chú cho người kiểm chéo

- Câu do Codex viết theo đề (bản chuẩn lưu ở
  `codex-ban-chuan/2026-12-09/office-joke-off-codex.txt`), Nâu soát
  lại bằng bảng chống giọng AI và đếm lại ký tự độc lập.
- `entry.txt` đã viết/sửa 2 lượt thật trong phiên dựng repo này.
- README dùng đúng 3 badge make.fun theo mẫu (badge chính + rank +
  reward, owner/repo đã điền).
- Không có thông tin cá nhân nào trong repo.
