# LIKE / ILIKE: tìm theo mẫu (pattern matching) trong string

Dùng khi cần tìm theo **mẫu** thay vì so sánh bằng chính xác. Ví dụ: email đuôi `@gmail.com`, tên bắt đầu bằng chữ A.

**2 wildcard (ký tự đại diện):**

| Wildcard | Khớp với |
| --- | --- |
| `%` | **bất kỳ chuỗi ký tự nào**, kể cả **0 ký tự** |
| `_` | **đúng 1 ký tự** |

**Các mẫu hay dùng:**

| Pattern | Ý nghĩa | Ví dụ khớp |
| --- | --- | --- |
| `'A%'` | bắt đầu bằng A | Anna, Alex |
| `'%a'` | kết thúc bằng a | Anna, Julia |
| `'%er%'` | có "er" ở bất kỳ đâu | Jennifer, Kimberly, Heather |
| `'_her%'` | đúng 1 ký tự, rồi "her", rồi gì cũng được | Cheryl, Theresa, Sherry |
| `'Mission Impossible _'` | đúng 1 ký tự ở cuối | Mission Impossible 1 |
| `'Version#__'` | đúng 2 ký tự ở cuối | Version#A4, Version#B7 |

**LIKE và ILIKE:**

- `LIKE`: **phân biệt** hoa thường.
- `ILIKE`: **không phân biệt** hoa thường.
- `NOT LIKE` / `NOT ILIKE`: lấy phần ngược lại.

## Ví dụ trong bài

```sql
SELECT COUNT(*) FROM customer WHERE first_name LIKE 'J%';                         -- 65
SELECT * FROM customer
WHERE first_name LIKE 'J%' AND last_name LIKE 'S%'; -- 5 người (Julie Sanchez, Jeffrey Spear...)
SELECT * FROM customer
WHERE first_name ILIKE 'j%' AND last_name ILIKE 's%';  -- cùng kết quả, không quan tâm hoa thường
SELECT * FROM customer
WHERE first_name LIKE '_her%';                      -- Cheryl, Theresa, Sherry, Sherri
SELECT * FROM customer
WHERE first_name LIKE 'A%'
  AND last_name NOT LIKE 'B%'
ORDER BY last_name;
```

Postgres còn hỗ trợ **regex** đầy đủ: `~` (phân biệt hoa thường) và `~*` (không phân biệt). Xem trong tài liệu Postgres, mục *Pattern Matching*.

---

## ⚠️ Điểm phỏng vấn

**1. Hiệu năng: `%` ở đầu pattern làm chậm truy vấn**

- `LIKE 'abc%'` có thể dùng index, vì database biết phải bắt đầu tìm từ đâu.
- `LIKE '%abc'` hoặc `'%abc%'` **không dùng được B-tree index thông thường**, nên phải quét toàn bộ bảng (full table scan).
- Muốn tìm nhanh kiểu `%...%` trên bảng lớn thì dùng extension `pg_trgm` với index GIN, hoặc full-text search.

**2. `ILIKE` chỉ có trong Postgres.** Database khác viết `LOWER(col) LIKE 'abc%'`. Nên biết cả hai cách viết.

**3. Tìm chính ký tự `%` hoặc `_` thì phải escape bằng `\`:**

```sql
WHERE email LIKE '%\_%'    -- email có chứa dấu gạch dưới thật
```

Nếu không escape thì `_` sẽ khớp với mọi ký tự. Lỗi này hay gặp khi tìm theo email hoặc mã sản phẩm.

**4. NULL:** `NULL LIKE 'A%'` cho ra NULL, nên hàng NULL không xuất hiện ở cả `LIKE` lẫn `NOT LIKE`. Đây là quy tắc chung đã gặp ở `!=` và `NOT IN`.

**5. Bối cảnh DE:** LIKE và regex hay dùng khi làm sạch hoặc phân loại dữ liệu text: lọc log theo mẫu, tách domain email, kiểm tra định dạng mã, số điện thoại.
