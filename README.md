# 一緒 Issho — học tiếng Nhật cùng AI

Ghi chú học tiếng Nhật bằng tiếng Việt, theo giáo trình Marugoto và các khóa học đã tham gia. Đăng lên Vercel như một trang web tĩnh, có `llms.txt` để AI (ChatGPT, Claude…) đọc và cùng học.

## Nội dung

| Thư mục | Nội dung |
|---|---|
| `src/books/` | Ghi chú theo giáo trình: Marugoto A1, A2-1 (`bai-NN/`: từ vựng, kanji, ngữ pháp) |
| `src/courses/` | Từng khóa học: lịch học, bài test, Kiến thức bổ sung |
| `src/jlpt/` | Ôn tập theo cấp độ JLPT |

Khóa đang học: **Japanese N5 (JF A2-1.1), lớp JN5V_HCM26_07** ([Padlet](https://padlet.com/subaruu3308/n5-virtual-jn5v_hcm26_07-onl-s023uo219izkqdarem75)).

## Học cùng AI

Đưa cho AI địa chỉ trang web (hoặc `/llms.txt`), rồi hỏi, ví dụ:

- "Giải thích ngữ pháp Bài 15."
- "Tạo bài test trắc nghiệm A/B/C/D cho Bài 11–18."
- "Mình đã học bao nhiêu chữ kanji?"

## Cập nhật ghi chú

1. Sửa file `.md` (ghi chú) hoặc `.yml` (danh sách bài, mô tả).
2. Commit: hook tự chạy `scripts/build.py` để sinh lại `llms.txt` và các trang HTML, và chặn commit nếu có lỗi.
3. Push: Vercel đăng lại trang web.

## Cài đặt

```bash
git clone https://github.com/locchh/issho.git
cd issho
git config core.hooksPath scripts/hooks   # bật hook tự build khi commit
```

Cần Python 3 và PyYAML. Vercel không build gì: chỉ đăng thư mục `src/` (xem `vercel.json`).

Quy tắc chi tiết cho người và AI agent: [AGENTS.md](AGENTS.md).
