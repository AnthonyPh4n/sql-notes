# 📊 Tổng hợp SQL Statement Fundamentals

Bảng thống kê các keyword/function đã học trong section **SQL Statement Fundamentals** (database `dvdrental`).

## 1. Bảng tổng hợp

| # | Keyword / Function | Công dụng | Ví dụ | Kết quả |
| --- | --- | --- | --- | --- |
| 1 | `SELECT ... FROM` | Lấy cột từ bảng | `SELECT first_name, last_name FROM actor;` |  |
| 2 | `DISTINCT` | Lấy giá trị không trùng | `SELECT DISTINCT rental_rate FROM film;` | 3 giá trị |
| 3 | `COUNT()` | Đếm số hàng | `SELECT COUNT(DISTINCT amount) FROM payment;` | 19 |
| 4 | `WHERE` | Lọc hàng theo điều kiện | `WHERE first_name = 'Jared'` |  |
| 5 | Comparison operators | So sánh | `=`, `>`, `<`, `>=`, `<=`, `!=` / `<>` |  |
| 6 | Logical operators | Kết hợp điều kiện | `AND`, `OR`, `NOT` |  |
| 7 | `ORDER BY` | Sắp xếp | `ORDER BY store_id DESC, first_name ASC` |  |
| 8 | `LIMIT` | Giới hạn số hàng, lấy top-N | `ORDER BY payment_date DESC LIMIT 5` |  |
| 9 | `BETWEEN` | Lọc theo khoảng (lấy cả 2 đầu mút) | `amount BETWEEN 8 AND 9` | 439 |
| 10 | `IN` / `NOT IN` | So với một danh sách | `amount IN (0.99, 1.98, 1.99)` | 3301 |
| 11 | `LIKE` / `ILIKE` | Tìm theo mẫu, wildcard `%` và `_` | `first_name LIKE 'J%'` | 65 |

## 2. Thứ tự viết và thứ tự thực thi

```sql
SELECT columns        -- 3. chọn cột
FROM table            -- 1. lấy bảng
WHERE conditions      -- 2. lọc hàng
ORDER BY column DESC  -- 4. sắp xếp
LIMIT n;              -- 5. cắt lấy n hàng
```

Thứ tự thực thi logic: **FROM → WHERE → SELECT → ORDER BY → LIMIT**

- `WHERE` chạy trước `SELECT` nên **không** dùng được alias đặt ở SELECT.
- `ORDER BY` chạy sau `SELECT` nên **dùng được** alias.

## 3. Cú pháp nhanh từng phần

### SELECT / DISTINCT / COUNT

```sql
SELECT first_name, last_name FROM actor;
SELECT DISTINCT rental_rate FROM film;            -- 0.99, 2.99, 4.99
SELECT COUNT(*) FROM payment;                     -- 14596
SELECT COUNT(DISTINCT amount) FROM payment;       -- 19
SELECT COUNT(DISTINCT customer_id) FROM payment;  -- 599 khách có giao dịch
```

### WHERE + AND / OR / !=

```sql
SELECT * FROM customer
WHERE first_name = 'Jared';

SELECT COUNT(*) FROM film
WHERE rental_rate > 4
  AND replacement_cost >= 19.99
  AND rating = 'R';                               -- 34

SELECT COUNT(*) FROM film
WHERE rating = 'R' OR rating = 'PG-13';           -- 418

SELECT * FROM film
WHERE rating != 'R';
```

### ORDER BY / LIMIT

```sql
SELECT store_id, first_name, last_name
FROM customer
ORDER BY store_id DESC, first_name ASC;

SELECT * FROM payment
WHERE amount != 0
ORDER BY payment_date DESC
LIMIT 5;                                          -- 5 giao dịch gần nhất có tiền

SELECT * FROM payment LIMIT 1;                    -- xem nhanh cấu trúc bảng
```

### BETWEEN

```sql
SELECT COUNT(*) FROM payment
WHERE amount BETWEEN 8 AND 9;                     -- 439

SELECT COUNT(*) FROM payment
WHERE amount NOT BETWEEN 8 AND 9;                 -- 14157

-- Lọc theo ngày trên timestamp: dùng khoảng nửa mở
SELECT * FROM payment
WHERE payment_date >= '2007-02-01'
  AND payment_date <  '2007-02-15';
```

### IN / NOT IN

```sql
SELECT COUNT(*) FROM payment
WHERE amount IN (0.99, 1.98, 1.99);               -- 3301

SELECT COUNT(*) FROM payment
WHERE amount NOT IN (0.99, 1.98, 1.99);           -- 11295

SELECT * FROM customer
WHERE first_name IN ('John', 'Jake', 'Julie');
```

### LIKE / ILIKE

| Pattern | Ý nghĩa |
| --- | --- |
| `'A%'` | bắt đầu bằng A |
| `'%a'` | kết thúc bằng a |
| `'%er%'` | có "er" ở bất kỳ đâu |
| `'_her%'` | đúng 1 ký tự, rồi "her", rồi gì cũng được |

```sql
SELECT COUNT(*) FROM customer
WHERE first_name LIKE 'J%';                       -- 65

SELECT * FROM customer
WHERE first_name ILIKE 'j%' AND last_name ILIKE 's%';

SELECT * FROM customer
WHERE first_name LIKE 'A%'
  AND last_name NOT LIKE 'B%'
ORDER BY last_name;
```

## 4. Quy tắc cần nhớ

- String dùng **nháy đơn** `'David'`. Nháy kép `"David"` là tên cột/bảng.
- So sánh string **phân biệt hoa thường** (trừ `ILIKE`).
- Số **không** đặt trong nháy.
- Ngày viết theo chuẩn ISO `'YYYY-MM-DD'`.
- Viết lẫn `AND` với `OR` thì **luôn thêm ngoặc**, vì `AND` được xử lý trước.
- `ASC`/`DESC` chỉ áp dụng cho **cột ngay trước nó**.
- `LIMIT` mà không có `ORDER BY` thì kết quả không cố định.

## 5. NULL: bẫy xuyên suốt

| Trường hợp | Kết quả |
| --- | --- |
| `col = NULL` | luôn 0 hàng → dùng `IS NULL` / `IS NOT NULL` |
| `COUNT(*)` | đếm cả NULL |
| `COUNT(col)`, `SUM`, `AVG` | bỏ qua NULL |
| `!=`, `NOT IN`, `NOT LIKE` | hàng NULL **không** xuất hiện |
| `NOT IN (..., NULL)` | luôn 0 hàng |
| `ORDER BY ... ASC` | NULL nằm cuối (Postgres) |
| `ORDER BY ... DESC` | NULL nằm đầu (Postgres) |

Hàm hay dùng: `COALESCE(col, 'N/A')` thay NULL bằng giá trị mặc định; `NULLIF(col, '')` đổi chuỗi rỗng thành NULL.

## 6. Câu hỏi phỏng vấn tự ôn

1. `COUNT(*)`, `COUNT(col)`, `COUNT(DISTINCT col)` khác nhau thế nào?
2. `COUNT(1)` có nhanh hơn `COUNT(*)` không?
3. Tại sao không có `ORDER BY` thì thứ tự kết quả không được đảm bảo?
4. Lọc dữ liệu theo ngày trên cột timestamp thì viết thế nào cho đúng?
5. Vì sao `NOT IN` với danh sách có NULL trả về 0 hàng?
6. Vì sao `LIKE '%abc'` chậm trên bảng lớn?
7. Thứ tự thực thi logic của một câu SELECT là gì?
