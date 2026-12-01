# learnJapanese — Ứng dụng kiểm tra từ vựng tiếng Nhật (Offline / Local)

Trang web HTML thuần (không cần server, không cần kết nối mạng) hỗ trợ tải file `.json` từ vựng, lưu trữ dài hạn trong trình duyệt (`localStorage`, giới hạn an toàn `4 MB`) và kiểm tra trắc nghiệm bằng chuột hoặc bàn phím.

## Cách sử dụng
1. Mở file `index.html` trực tiếp bằng trình duyệt (Chrome / Edge / Firefox).
2. Chọn hoặc kéo-thả 1 hoặc nhiều file `.json` chứa từ vựng vào vùng tải lên.
3. Tick chọn các bộ từ muốn kiểm tra → bấm **Bắt đầu kiểm tra**.
4. Thao tác bàn phím:
   - `1`–`4` hoặc `↑` / `↓`: chọn đáp án (chưa chấm ngay).
   - `Enter`: xác nhận đáp án, và nhấn `Enter` lần nữa sau khi trả lời đúng để sang câu tiếp theo.

## Cấu trúc file JSON
```json
{
  "title": "Tuần 01 — Động từ thể ます & Sinh hoạt hàng ngày",
  "words": [
    {
      "kana": "おきます",
      "kanji": "起きます",
      "pos": "Động từ",
      "meaning": "Thức dậy"
    }
  ]
}
```
- Bắt buộc: `kana`, `meaning` (chuỗi không rỗng; mỗi bộ cần tối thiểu **4 nghĩa khác nhau**).
- Tùy chọn: `kanji`, `pos`.
