# 📝 Lecture: SELECT DISTINCT

## 1. DISTINCT dùng để làm gì?

- Khi một column có **giá trị trùng lặp** (duplicate values), `DISTINCT` giúp chỉ lấy ra các **giá trị duy nhất** (unique/distinct values) trong column đó.

## 2. Cú pháp

```sql
SELECT DISTINCT column FROM table;
-- hoặc thêm dấu ngoặc cho dễ đọc
SELECT DISTINCT(column) FROM table;
```

- `DISTINCT` đặt **ngay trước column** mà bạn muốn lấy giá trị unique.
- Có hay không có **dấu ngoặc `()`** thì query đều chạy như nhau. Dùng ngoặc chủ yếu để dễ đọc hơn khi xem lại query cũ.
- ⚠️ Sau này khi kết hợp với các function khác, ví dụ `COUNT(DISTINCT ...)`, thì **dấu ngoặc là bắt buộc** để biết function nào áp dụng lên cái gì.

## 3. Ví dụ minh họa: bảng `color` (khảo sát màu yêu thích)

| name | choice |
| --- | --- |
| David | Red |
| David | Green |
| ... | ... |

- `SELECT DISTINCT name FROM color;` sẽ trả về các tên không trùng lặp. Tên "David" chỉ xuất hiện 1 lần trong kết quả.
  - ⚠️ Kết quả này không cho biết "David" là một người nhập 2 lần (có thể đổi lựa chọn màu) hay là 2 người khác nhau trùng tên. Nó chỉ trả lời câu hỏi: "Có những tên nào xuất hiện trong cột?"
- `SELECT DISTINCT choice FROM color;` sẽ trả về các màu khác nhau đã được chọn. Câu hỏi này có ý nghĩa thực tế hơn.

> 💡 Khi dùng `DISTINCT`, hãy tự hỏi: câu hỏi kinh doanh mình đang muốn trả lời là gì?

## 4. Thực hành trên bảng `film` (dvdrental)

Xem bảng trước: `SELECT * FROM film;`

- Dùng  ở đây vẫn ổn vì `dvdrental` là toy database, dữ liệu nhỏ.
- Các cột trong bảng gồm: `film_id`, `title`, `description`, `release_year`, `language_id`, `rental_rate`, …

| Câu hỏi | Query | Kết quả |
| --- | --- | --- |
| Có bao nhiêu năm phát hành khác nhau? | `SELECT DISTINCT release_year FROM film;` | Chỉ có **2006** (tất cả phim đều ra năm 2006) |
| Có bao nhiêu mức giá thuê khác nhau? | `SELECT DISTINCT rental_rate FROM film;` | **3 mức:** 0.99, 2.99, 4.99 |

## 5. Lưu ý

- Nếu chưa dùng `ORDER BY`, thứ tự kết quả có thể khác nhau tùy máy hoặc hệ điều hành, vì PostgreSQL trả kết quả theo cách nó thấy hiệu quả nhất.
- Nên viết hoa `DISTINCT` vì nó là SQL keyword (pgAdmin cũng sẽ highlight nó).

> ➡️ Tiếp theo: Challenge về `SELECT DISTINCT`
