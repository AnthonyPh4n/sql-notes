# 📝 Lecture: String Functions và Operators

## 1. Tài liệu tham khảo

- PostgreSQL docs: **String Functions and Operators**
- URL: `postgresql.org/docs/current/functions-string.html`
- Các nhóm chức năng: nối chuỗi (concatenation), đo độ dài, đổi chữ hoa/thường, tìm chuỗi con (substring), pattern matching và regular expression (mục 9.7), encoding…
- Nhắc lại: `LIKE` và `ILIKE` cùng với wildcard (`%`, `_`) cũng thuộc nhóm string operators.

> 💡 Không cần học thuộc hết. Hãy **biết tra docs** và nắm vững vài function hay dùng.

## 2. Các function trong bài

| Function / Operator | Ý nghĩa | Ví dụ | Kết quả |
| --- | --- | --- | --- |
| `LENGTH(str)` | Độ dài chuỗi | `LENGTH('Jared')` | 5 |
| `\|\|` | Nối chuỗi | `'Jared' \|\| 'Ely'` | JaredEly |
| `UPPER(str)` | Chuyển thành chữ HOA | `UPPER('Jared')` | JARED |
| `LOWER(str)` | Chuyển thành chữ thường | `LOWER('Jared')` | jared |
| `LEFT(str, n)` | Lấy **n ký tự đầu** | `LEFT('abcde', 2)` | ab |

- Ký tự `||` là 2 dấu gạch đứng (pipe), thường nằm ngay trên phím `\`.
- Trong docs, ví dụ hay dùng chuỗi cố định, nhưng bạn có thể **thay bằng tên cột**.

## 3. Ví dụ trên bảng `customer`

**(a) Độ dài tên:**

```sql
SELECT LENGTH(first_name) FROM customer;
```

**(b) Ghép họ và tên (full name):**

```sql
SELECT first_name || last_name FROM customer;
-- ❌ JaredEly: thiếu dấu cách, tên cột là ?column?

SELECT first_name || ' ' || last_name AS full_name
FROM customer;
-- ✅ Jared Ely
```

- Nối thêm chuỗi `' '` (có một dấu cách bên trong) ở giữa. Có thể thay bằng ký tự bất kỳ, ví dụ `'--'`.
- Nhớ đặt **alias** để không bị tên cột `?column?`.

**(c) Kết hợp function với nối chuỗi:**

```sql
SELECT UPPER(first_name) || ' ' || UPPER(last_name) AS full_name
FROM customer;
-- JARED ELY
```

**(d) Tạo email tự động: chữ cái đầu của tên + họ + @gmail.com, tất cả viết thường**

```sql
SELECT LOWER(LEFT(first_name, 1)) || LOWER(last_name) || '@gmail.com'
       AS custom_email
FROM customer;
-- Jared Ely → jely@gmail.com
```

Cách xây dựng từng bước (nên làm như vậy khi viết query phức tạp):

1. `first_name || last_name || '@gmail.com'` → [JaredEly@gmail.com](mailto:JaredEly@gmail.com)
2. Thay `first_name` bằng `LEFT(first_name, 1)` → [JEly@gmail.com](mailto:JEly@gmail.com)
3. Bọc `LOWER()` quanh từng phần → [jely@gmail.com](mailto:jely@gmail.com)
4. Đặt alias `AS custom_email`

## 4. ⚠️ Bẫy: nối chuỗi với NULL

```sql
SELECT 'Jared' || NULL;            -- NULL (cả chuỗi mất luôn!)
SELECT CONCAT('Jared', NULL);       -- 'Jared' (CONCAT bỏ qua NULL)
SELECT CONCAT_WS(' ', first_name, last_name) FROM customer;  -- nối có ký tự ngăn cách, bỏ qua NULL
```

- Khi cột **có thể chứa NULL** (ví dụ tên đệm), dùng `CONCAT()` hoặc `CONCAT_WS()` sẽ an toàn hơn `||`.

## 5. Một số function hay dùng khác

| Function | Ví dụ | Kết quả |
| --- | --- | --- |
| `TRIM(str)` | `TRIM('  Ha Noi  ')` | `'Ha Noi'` (bỏ khoảng trắng 2 đầu) |
| `INITCAP(str)` | `INITCAP('ho chi minh')` | `'Ho Chi Minh'` |
| `RIGHT(str, n)` | `RIGHT('abcde', 2)` | `'de'` |
| `SUBSTRING(str, start, len)` | `SUBSTRING('abcde', 2, 3)` | `'bcd'` |
| `REPLACE(str, from, to)` | `REPLACE('a-b-c', '-', '_')` | `'a_b_c'` |
| `SPLIT_PART(str, sep, n)` | `SPLIT_PART('jely@gmail.com', '@', 2)` | `'gmail.com'` |

## 6. Liên hệ với Data Engineering

- Dùng nhiều nhất ở bước **data cleaning** (tầng staging trong dbt): `TRIM`, `LOWER`, `REPLACE` để chuẩn hóa text.
  - Ví dụ trong Project 1: tên tỉnh có thể đến dưới các dạng `'Ha Noi'`, `'HA NOI '`, `'ha noi'`. Phải chuẩn hóa về một dạng thì mới JOIN hoặc GROUP BY đúng được.
- Dùng `SPLIT_PART` để tách domain từ email, hoặc tách thông tin từ chuỗi ID.
- Dùng `||` hoặc `CONCAT` để tạo **composite key**, ví dụ `station_id || '_' || date`.

> 💡 **Câu hỏi phỏng vấn:** "Nối chuỗi mà một cột bị NULL thì chuyện gì xảy ra? Xử lý thế nào?" → Dùng `||` thì cả kết quả thành NULL. Dùng `CONCAT()` hoặc `COALESCE(col, '')` để xử lý.

➡️ Lecture tiếp theo: SubQuery
