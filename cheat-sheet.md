# 🎯 Cheat sheet giải bài tập SQL

Tóm tắt những gì cần nhớ để giải challenge, tính đến bài **PostgreSQL với Python** (hết khóa SQL Bootcamp) (database `dvdrental`, `learning` và pgexercises). Chi tiết từng bài xem trong các thư mục của repo.

## Mục lục

1. [Quy trình giải một bài](#1-quy-trình-giải-một-bài)
2. [Từ khóa trong đề → SQL](#2-từ-khóa-trong-đề--sql)
3. [Khung query và thứ tự thực thi](#3-khung-query-và-thứ-tự-thực-thi)
4. [WHERE hay HAVING?](#4-where-hay-having)
5. [Chọn loại JOIN](#5-chọn-loại-join)
6. [Các bảng dvdrental hay dùng](#6-các-bảng-dvdrental-hay-dùng)
7. [Ngày giờ](#7-ngày-giờ)
8. [Toán và chuỗi](#8-toán-và-chuỗi)
9. [Subquery](#9-subquery)
10. [Self-join](#10-self-join)
11. [Tạo và thay đổi bảng](#11-tạo-và-thay-đổi-bảng-từng-lệnh-kèm-ví-dụ)
12. [CASE](#12-case)
13. [Checklist bẫy trước khi nộp](#13-checklist-bẫy-trước-khi-nộp)
14. [Mẫu query hay gặp](#14-mẫu-query-hay-gặp)
15. [Chưa học](#15-chưa-học-sẽ-bổ-sung-sau)

## 1. Quy trình giải một bài

1. **Đọc đề, gạch chân từ khóa**: hỏi "bao nhiêu", "top", "mỗi", "chưa từng"…
2. **Tìm bảng**: dữ liệu nằm ở bảng nào? Có cần ghép nhiều bảng không?
3. **Xem cột**: chạy `SELECT * FROM table LIMIT 5;` để nhìn tên cột và dữ liệu thật.
4. **Viết từng bước**: FROM, rồi WHERE, rồi GROUP BY, rồi SELECT. Chạy thử sau mỗi bước.
5. **Kiểm tra kết quả**: số rows có hợp lý không? Có bị lặp, bị thiếu, hoặc dính NULL không?

## 2. Từ khóa trong đề → SQL

| Đề bài nói | Dùng |
| --- | --- |
| How many / bao nhiêu | `COUNT(*)` |
| How many unique / khác nhau | `COUNT(DISTINCT col)` |
| List unique values / các giá trị khác nhau | `SELECT DISTINCT col` |
| Total / tổng | `SUM(col)` |
| Average / trung bình | `AVG(col)`, thường kèm `ROUND(..., 2)` |
| Highest, lowest / cao nhất, thấp nhất | `MAX` / `MIN`, hoặc `ORDER BY ... LIMIT 1` |
| Top 5 / 10 most… | `ORDER BY ... DESC LIMIT 5` |
| Per / each / by (mỗi khách, mỗi tháng) | `GROUP BY` |
| Có tổng/số lượng lớn hơn X | `HAVING SUM(...) > X` hoặc `HAVING COUNT(*) > X` |
| Between X and Y | `BETWEEN X AND Y` (lấy cả 2 đầu mút) |
| One of these values | `IN (...)` |
| Starts with / contains / ends with | `LIKE 'A%'`, `LIKE '%er%'`, `LIKE '%a'`; không phân biệt hoa thường thì dùng `ILIKE` |
| Kèm tên, email (thông tin ở bảng khác) | `INNER JOIN` |
| Chưa từng / không có (never, not in) | `LEFT JOIN ... WHERE b.id IS NULL` |
| Vào thứ Hai, trong tháng 5, năm 2007 | `EXTRACT(DOW / MONTH / YEAR FROM col)` |
| Thời gian đã trôi qua | `AGE(col)` |
| Định dạng ngày để hiển thị | `TO_CHAR(col, 'DD/MM/YYYY')` |
| Ghép chuỗi, tạo email | `\|\|`, `LOWER`, `UPPER`, `LEFT(col, n)` |
| Phần trăm, tỷ lệ | `ROUND(a / b * 100, 2)`, chú ý integer division |
| Nhỏ hơn 1/50 của cột khác (so sánh 2 cột) | `WHERE a < b / 50` (tính toán thẳng trong WHERE) |
| Cao hơn / thấp hơn mức trung bình | Scalar subquery: `WHERE col > (SELECT AVG(col) FROM t)` |
| Nằm trong danh sách lấy từ bảng khác | `WHERE col IN (SELECT col FROM t2 WHERE ...)` |
| Có ít nhất một… (at least one) | `WHERE EXISTS (SELECT 1 FROM t2 WHERE t2.id = t1.id AND ...)` |
| Không có… (an toàn với NULL) | `WHERE NOT EXISTS (...)` |
| Các cặp có chung đặc điểm / nhân viên và quản lý | Self-join: `FROM t AS a JOIN t AS b ON ...` |
| Gắn nhãn theo điều kiện (hạng, nhóm, mức) | `CASE WHEN ... THEN ... ELSE ... END` |
| Đếm nhiều nhóm, mỗi nhóm một cột (pivot) | `SUM(CASE WHEN ... THEN 1 ELSE 0 END)` |
| Tỷ lệ rows thỏa điều kiện | `AVG(CASE WHEN ... THEN 1 ELSE 0 END)` |
| Ô trống thì thay bằng 0 / giá trị mặc định | `COALESCE(col, 0)` |
| Tránh lỗi chia cho 0 | `a / NULLIF(b, 0)` |
| Đổi kiểu dữ liệu | `CAST(col AS kieu)` hoặc `col::kieu` |
| Query hay dùng, muốn gọi lại như một bảng | `CREATE VIEW ten AS SELECT ...` |

## 3. Khung query và thứ tự thực thi

```sql
SELECT   cols, AGG(col) AS alias   -- 5. chọn cột, tạo alias
FROM     table_a AS a              -- 1. lấy bảng
JOIN     table_b AS b ON a.key = b.key
WHERE    dieu_kien_tung_row        -- 2. lọc row
GROUP BY cols                      -- 3. gom nhóm
HAVING   dieu_kien_tren_AGG        -- 4. lọc nhóm
ORDER BY alias DESC                -- 6. sắp xếp (dùng được alias)
LIMIT    n;                        -- 7. lấy n rows
```

Thứ tự thực thi: **FROM → JOIN → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT**

Hệ quả cần nhớ:

- Alias **không** dùng được trong `WHERE` và `HAVING`. **Dùng được** trong `ORDER BY`.
- Aggregate **không** dùng được trong `WHERE`, phải dùng `HAVING`.
- Cột trong `SELECT` mà không nằm trong aggregate thì **phải có trong `GROUP BY`**.

Câu nhớ thứ tự viết: **"Sáng Phải Uống Ghé Hàng Order Liền"** (SELECT, FROM, WHERE, GROUP BY, HAVING, ORDER BY, LIMIT).

## 4. WHERE hay HAVING?

Tự hỏi: **"Điều kiện này lọc từng ROW hay từng NHÓM?"**

|  | WHERE | HAVING |
| --- | --- | --- |
| Lọc | Từng row | Từng nhóm |
| Chạy | Trước `GROUP BY` | Sau `GROUP BY` |
| Dùng `SUM`, `COUNT`, `AVG`… | ❌ | ✅ |

- Có aggregate trong điều kiện → `HAVING`. Còn lại → `WHERE`.
- Điều kiện nào đặt được ở `WHERE` thì đặt ở `WHERE` (lọc sớm nên chạy nhanh hơn).

```sql
SELECT customer_id, SUM(amount) AS total_spent
FROM payment
WHERE amount >= 2              -- từng payment
GROUP BY customer_id
HAVING SUM(amount) > 100;      -- từng khách
```

`GROUP BY` khác `DISTINCT`: không có aggregate thì kết quả giống nhau; nhưng chỉ `GROUP BY` mới tính toán được trên từng nhóm (`COUNT`, `SUM`…).

## 5. Chọn loại JOIN

Tự hỏi: **"Những rows không khớp, mình có muốn giữ lại không?"**

| Loại | Trả về | Khi nào dùng |
| --- | --- | --- |
| `INNER JOIN` | Chỉ phần khớp ở cả 2 bảng | Lấy thêm thông tin từ bảng khác (tên, email…) |
| `LEFT JOIN` | Toàn bộ bảng trái + phần khớp từ bảng phải | Giữ hết bảng chính, kể cả khi không có dữ liệu bên kia |
| `LEFT JOIN` + `WHERE b.id IS NULL` | Có ở A, không có ở B | "Phim không có trong kho", "khách chưa từng mua" |
| `RIGHT JOIN` | Toàn bộ bảng phải | Hiếm dùng, đổi chỗ 2 bảng rồi dùng LEFT JOIN |
| `FULL OUTER JOIN` | Tất cả rows của cả 2 bảng | Đối chiếu 2 bảng |
| `FULL OUTER JOIN` + `WHERE a.id IS NULL OR b.id IS NULL` | Phần không khớp | Kiểm tra 2 bảng có lệch nhau không |

Lưu ý khi JOIN:

- **Bảng trái = bảng sau FROM.** Với LEFT/RIGHT JOIN, đổi thứ tự bảng sẽ đổi kết quả.
- Cột có ở cả 2 bảng thì **phải ghi rõ** `table.col`, nếu không sẽ bị lỗi *ambiguous*.
- Dùng alias bảng cho gọn: `FROM payment AS p JOIN customer AS c ON p.customer_id = c.customer_id`.
- JOIN 1-nhiều sẽ **nhân rows** (1 khách có 30 payments thì ra 30 rows).
- Kiểm tra NULL bằng `IS NULL`, **không** dùng `= NULL`.
- `UNION` không phải JOIN: JOIN ghép **ngang** (thêm cột), UNION nối **dọc** (thêm rows).

## 6. Các bảng dvdrental hay dùng

| Bảng | Cột chính | Nối với |
| --- | --- | --- |
| `customer` | `customer_id`, `first_name`, `last_name`, `email`, `address_id` | `payment`, `rental`, `address` |
| `payment` | `payment_id`, `customer_id`, `amount`, `payment_date` | `customer` |
| `rental` | `rental_id`, `inventory_id`, `customer_id`, `rental_date`, `return_date` | `inventory`, `customer` |
| `inventory` | `inventory_id`, `film_id`, `store_id` | `film`, `rental` |
| `film` | `film_id`, `title`, `rating`, `rental_rate`, `replacement_cost`, `length` | `inventory`, `film_actor`, `film_category` |
| `actor` | `actor_id`, `first_name`, `last_name` | `film_actor` |
| `film_actor` | `actor_id`, `film_id` | Bảng trung gian giữa `actor` và `film` |
| `address` | `address_id`, `district`, `city_id` | `customer`, `city` |

Chuỗi nối hay gặp:

- Khách ↔ phim đã thuê: `customer → rental → inventory → film`
- Diễn viên ↔ phim: `actor → film_actor → film`
- Khách ↔ khu vực: `customer → address → city → country`

## 7. Ngày giờ

```sql
EXTRACT(YEAR FROM payment_date)      -- 2007
EXTRACT(MONTH FROM payment_date)     -- 2
EXTRACT(QUARTER FROM payment_date)   -- 1
EXTRACT(DAY FROM payment_date)       -- ngày trong THÁNG: 1–31
EXTRACT(DOW FROM payment_date)       -- thứ trong TUẦN: 0 = CN, 1 = T2, …, 6 = T7
AGE(payment_date)                    -- 13 years 1 mon 5 days …
TO_CHAR(payment_date, 'DD/MM/YYYY')  -- 15/02/2007
DATE_TRUNC('month', payment_date)    -- 2007-02-01 00:00:00, dùng để GROUP BY theo tháng
```

- `DAY` = ngày trong tháng. `DOW` = thứ trong tuần (W = Week).
- `TO_CHAR` với `Day` / `Month` **tự thêm khoảng trắng đến đủ 9 ký tự**. Muốn so sánh thì dùng `'FMDay'` hoặc tốt hơn là `EXTRACT(DOW ...)`.
- `MM` = tháng, `MI` = phút.
- Lọc theo khoảng ngày trên timestamp: `col >= '2007-02-01' AND col < '2007-02-15'` (khoảng nửa mở, không bọc function quanh cột).

```sql
-- How many payments occurred on a Monday?  → 2948
SELECT COUNT(*)
FROM payment
WHERE EXTRACT(DOW FROM payment_date) = 1;
```

## 8. Toán và chuỗi

| Mục đích | Cú pháp |
| --- | --- |
| Làm tròn | `ROUND(x, 2)` |
| Phần trăm | `ROUND(rental_rate / replacement_cost * 100, 2)` |
| Chia lấy dư | `a % b` |
| Tránh chia cho 0 | `a / NULLIF(b, 0)` |
| Ép kiểu (cast) | `5::numeric / 2` hoặc `CAST(5 AS numeric) / 2` |
| Độ dài chuỗi | `LENGTH(col)` |
| Nối chuỗi | `first_name \|\| ' ' \|\| last_name` |
| Hoa / thường | `UPPER(col)`, `LOWER(col)` |
| n ký tự đầu / cuối | `LEFT(col, n)`, `RIGHT(col, n)` |
| Bỏ khoảng trắng | `TRIM(col)` |

```sql
-- Tạo email: chữ cái đầu tên + họ + @gmail.com
SELECT LOWER(LEFT(first_name, 1)) || LOWER(last_name) || '@gmail.com' AS custom_email
FROM customer;
```

## 9. Subquery

Subquery trong ngoặc **chạy trước**, query ngoài dùng kết quả của nó.

| Subquery trả về | Dùng với | Ví dụ |
| --- | --- | --- |
| 1 giá trị (scalar) | `=`, `>`, `<`… | `WHERE rental_rate > (SELECT AVG(rental_rate) FROM film)` |
| 1 cột, nhiều rows | `IN`, `NOT IN` | `WHERE film_id IN (SELECT film_id FROM inventory ...)` |
| Có / không có row (correlated) | `EXISTS`, `NOT EXISTS` | `WHERE EXISTS (SELECT 1 FROM payment AS p WHERE p.customer_id = c.customer_id AND amount > 11)` |

```sql
-- Phim có giá thuê cao hơn trung bình (AVG = 2.98)
SELECT title, rental_rate
FROM film
WHERE rental_rate > (SELECT AVG(rental_rate) FROM film);

-- Tên các phim được trả trong khoảng ngày (subquery có JOIN bên trong)
SELECT film_id, title
FROM film
WHERE film_id IN (
    SELECT i.film_id
    FROM rental AS r
    JOIN inventory AS i ON i.inventory_id = r.inventory_id
    WHERE r.return_date >= '2005-05-29' AND r.return_date < '2005-05-31'
)
ORDER BY film_id;

-- Khách có ít nhất 1 payment > 11$  → 8 khách
SELECT first_name, last_name
FROM customer AS c
WHERE EXISTS (
    SELECT 1 FROM payment AS p
    WHERE p.customer_id = c.customer_id AND amount > 11
);
```

- Subquery nhiều giá trị mà dùng `=` sẽ lỗi *more than one row returned by a subquery*.
- `ORDER BY` đặt ở cuối, **bên ngoài** ngoặc của subquery.
- Chỉ cần **lọc** thì dùng `IN` / `EXISTS` (không nhân rows). Cần **lấy thêm cột** thì dùng `JOIN`.
- "Có ở A mà không có ở B": ưu tiên `NOT EXISTS` hoặc `LEFT JOIN ... IS NULL`, tránh `NOT IN` khi có thể có NULL.
- Lồng nhiều tầng khó đọc thì viết lại bằng CTE: `WITH ten AS (...) SELECT ...`.

## 10. Self-join

Một bảng JOIN với chính nó. Không có keyword riêng, nhưng **bắt buộc đặt 2 alias khác nhau**.

```sql
-- Nhân viên và người nhận báo cáo (cùng bảng employees)
SELECT emp.name, report.name AS rep
FROM employees AS emp
JOIN employees AS report
ON emp.report_id = report.emp_id;

-- Các cặp phim có cùng độ dài
SELECT f1.title, f2.title, f1.length
FROM film AS f1
INNER JOIN film AS f2
ON f1.film_id != f2.film_id      -- ghép với phim KHÁC, không ghép với chính nó
AND f1.length = f2.length;
```

- `=` trên ID thì mỗi row chỉ ghép với chính nó. Dùng `!=` để ghép với row khác.
- `!=` sinh ra cả (A, B) lẫn (B, A). Muốn mỗi cặp xuất hiện 1 lần thì dùng `<`.
- Muốn giữ cả người không có quản lý (CEO, `report_id` là NULL) thì dùng `LEFT JOIN`.
- Bài phỏng vấn kinh điển: nhân viên có lương cao hơn quản lý → `JOIN employees AS m ON e.manager_id = m.emp_id WHERE e.salary > m.salary`.

## 11. Tạo và thay đổi bảng: từng lệnh kèm ví dụ

| Nhóm | Lệnh | Tác động lên |
| --- | --- | --- |
| Tạo / sửa cấu trúc (DDL) | `CREATE`, `ALTER`, `DROP` | Bảng, cột, constraint |
| Thao tác dữ liệu (DML) | `INSERT`, `UPDATE`, `DELETE` | Rows |

Các ví dụ dùng chung 3 bảng trong database `learning`: `account` (tài khoản), `job` (công việc), `account_job` (ai làm việc gì).

### 11.1 Data types hay dùng

| Kiểu | Dùng cho | Ví dụ cột |
| --- | --- | --- |
| `SERIAL` | ID tự tăng cho PK | `user_id SERIAL PRIMARY KEY` |
| `INTEGER` / `SMALLINT` / `BIGINT` | Số nguyên, cột FK | `age SMALLINT`, `job_id INTEGER` |
| `NUMERIC(p, s)` | Tiền, số cần chính xác tuyệt đối | `price NUMERIC(10, 2)` |
| `VARCHAR(n)` / `TEXT` | Chuỗi; số điện thoại, mã số cũng lưu dạng này | `email VARCHAR(250)`, `phone VARCHAR(20)` |
| `BOOLEAN` | Đúng / sai | `is_active BOOLEAN` |
| `DATE` / `TIMESTAMP` / `TIMESTAMPTZ` | Ngày, ngày giờ, ngày giờ có múi giờ | `birthdate DATE`, `created_on TIMESTAMP` |

- Cột không dùng để tính toán (số điện thoại, CCCD, mã số) thì lưu bằng chuỗi, để không mất số 0 ở đầu.
- Tiền dùng `NUMERIC`, không dùng `REAL` / `DOUBLE` (bị sai số dấu phẩy động).
- Email nên để rộng tay (`VARCHAR(250)`); `VARCHAR(20)` sẽ lỗi với email dài.

### 11.2 Primary Key và Foreign Key

|  | Primary Key (PK) | Foreign Key (FK) |
| --- | --- | --- |
| Ý nghĩa | "Tôi là ai?": định danh duy nhất mỗi row | "Tôi thuộc về ai?": trỏ tới PK của bảng khác |
| Được trùng? | ❌ | ✅ |
| Được NULL? | ❌ | ✅ (trừ khi thêm NOT NULL) |
| Số lượng mỗi bảng | Đúng 1 (có thể gồm nhiều cột) | Bao nhiêu cũng được |
| Nằm ở | Bảng cha | Bảng con |

Ví dụ trên dvdrental: `payment.customer_id` (FK, được lặp) trỏ tới `customer.customer_id` (PK, không lặp). Khi JOIN: `ON con.fk = cha.pk`.

```sql
-- Xem PK/FK bằng SQL
SELECT conname, contype, pg_get_constraintdef(oid)
FROM pg_constraint
WHERE conrelid = 'payment'::regclass;
-- contype: p = PK, f = FK, u = UNIQUE, c = CHECK
```

### 11.3 Constraints

| Constraint | Ví dụ | Chặn được |
| --- | --- | --- |
| `NOT NULL` | `username VARCHAR(50) NOT NULL` | Để trống username |
| `UNIQUE` | `email VARCHAR(250) UNIQUE` | Hai người cùng email |
| `PRIMARY KEY` | `user_id SERIAL PRIMARY KEY` | ID trùng hoặc trống |
| `REFERENCES` (FK) | `user_id INTEGER REFERENCES account(user_id)` | Trỏ tới user không tồn tại |
| `CHECK` | `salary INTEGER CHECK (salary > 0)` | Lương âm |
| `UNIQUE (a, b)` | `UNIQUE (user_id, job_id)` | Trùng cả cặp |
| `PRIMARY KEY (a, b)` | `PRIMARY KEY (user_id, job_id)` | PK gồm 2 cột (bảng trung gian) |

- PK = UNIQUE + NOT NULL.
- `UNIQUE` và `CHECK` đều **cho NULL đi qua**. Muốn bắt buộc có giá trị thì thêm `NOT NULL`.

### 11.4 CREATE TABLE

```sql
CREATE TABLE account (
    user_id    SERIAL PRIMARY KEY,
    username   VARCHAR(50) UNIQUE NOT NULL,
    password   VARCHAR(50) NOT NULL,
    email      VARCHAR(250) UNIQUE NOT NULL,
    created_on TIMESTAMP NOT NULL,
    last_login TIMESTAMP                -- không NOT NULL: tài khoản mới chưa đăng nhập
);

CREATE TABLE job (
    job_id   SERIAL PRIMARY KEY,
    job_name VARCHAR(200) UNIQUE NOT NULL
);

CREATE TABLE account_job (
    user_id   INTEGER REFERENCES account(user_id),   -- FK dùng INTEGER, không dùng SERIAL
    job_id    INTEGER REFERENCES job(job_id),
    hire_date TIMESTAMP,
    PRIMARY KEY (user_id, job_id)                     -- mỗi người gắn với mỗi việc 1 lần
);
```

- Các cột cách nhau bằng dấu phẩy, **cột cuối không có dấu phẩy**.
- Tạo **bảng cha trước** (`account`, `job`), bảng con sau (`account_job`).
- Chạy lại lần 2 sẽ lỗi `relation "account" already exists`.

### 11.5 INSERT

```sql
-- Thêm 1 row (không điền user_id vì SERIAL tự sinh)
INSERT INTO account (username, password, email, created_on)
VALUES ('Jose', 'password', 'jose@mail.com', CURRENT_TIMESTAMP);

-- Thêm nhiều rows trong 1 câu
INSERT INTO job (job_name)
VALUES ('Astronaut'), ('President');

-- Thêm vào bảng có FK: user 1 và job 1 phải tồn tại
INSERT INTO account_job (user_id, job_id, hire_date)
VALUES (1, 1, CURRENT_TIMESTAMP);

-- Lấy dữ liệu từ bảng khác để thêm vào
INSERT INTO job (job_name)
SELECT DISTINCT title FROM old_jobs WHERE title IS NOT NULL;
```

- Luôn ghi rõ danh sách cột. Thứ tự giá trị phải khớp thứ tự cột.
- Vi phạm constraint thì báo lỗi. Ví dụ `VALUES (10, 10, ...)` khi không có user 10 → `violates foreign key constraint`.

### 11.6 UPDATE

```sql
-- Sửa có điều kiện
UPDATE account
SET last_login = CURRENT_TIMESTAMP
WHERE last_login IS NULL;

-- Sửa nhiều cột, dùng công thức từ giá trị cũ
UPDATE employees
SET salary = salary * 1.1,
    last_name = UPPER(last_name)
WHERE emp_id = 2;

-- UPDATE JOIN: lấy giá trị từ bảng khác
UPDATE account_job
SET hire_date = account.created_on
FROM account
WHERE account_job.user_id = account.user_id;

-- RETURNING: xem ngay những rows vừa bị sửa
UPDATE account
SET last_login = CURRENT_TIMESTAMP
RETURNING email, last_login;
```

- Chạy `SELECT ... WHERE ...` trước để xem rows nào sẽ bị sửa, đúng rồi mới đổi thành UPDATE.
- Quên `WHERE` thì **toàn bộ bảng** bị sửa.

### 11.7 DELETE

```sql
-- Xóa có điều kiện, xem lại rows vừa xóa
DELETE FROM job
WHERE job_name = 'Cowboy'
RETURNING job_id, job_name;

-- DELETE JOIN: xóa rows của A có khớp với B
DELETE FROM account_job
USING job
WHERE account_job.job_id = job.job_id
  AND job.job_name = 'President';

-- Xóa email trùng, giữ id nhỏ nhất (LeetCode 196, self-join)
DELETE FROM Person AS p1
USING Person AS p2
WHERE p1.email = p2.email
  AND p1.id > p2.id;
```

- Không xóa được row cha khi còn row con trỏ tới (lỗi FK).
- Xóa xong, ID của SERIAL **không được dùng lại**.

### 11.8 ALTER TABLE

```sql
ALTER TABLE information RENAME TO new_info;                    -- đổi tên bảng
ALTER TABLE new_info RENAME COLUMN person TO people;           -- đổi tên cột
ALTER TABLE account ADD COLUMN phone VARCHAR(20);              -- thêm cột
ALTER TABLE account ADD COLUMN status VARCHAR(20) NOT NULL DEFAULT 'active';
ALTER TABLE new_info ALTER COLUMN people DROP NOT NULL;        -- bỏ NOT NULL
ALTER TABLE new_info ALTER COLUMN people SET NOT NULL;         -- thêm NOT NULL
ALTER TABLE account ALTER COLUMN status SET DEFAULT 'active';
ALTER TABLE employees ADD CONSTRAINT salary_max CHECK (salary < 1000000);
ALTER TABLE employees DROP CONSTRAINT salary_max;              -- UNIQUE/CHECK/PK/FK bỏ theo tên
```

- `SET` là thêm, `DROP` là bỏ.
- `NOT NULL` và `DEFAULT` sửa qua `ALTER COLUMN`. `UNIQUE`, `CHECK`, PK, FK phải xóa qua `DROP CONSTRAINT ten`.
- Đổi tên bảng hoặc cột thì tên constraint **không tự đổi theo**.

### 11.9 DROP

```sql
ALTER TABLE new_info DROP COLUMN people;                 -- xóa 1 cột
ALTER TABLE new_info DROP COLUMN IF EXISTS people;       -- không có thì bỏ qua, không lỗi
ALTER TABLE t DROP COLUMN a, DROP COLUMN b;              -- nhiều cột: lặp lại DROP COLUMN
ALTER TABLE account DROP COLUMN user_id CASCADE;         -- xóa kèm thứ phụ thuộc (cẩn thận!)
DROP TABLE IF EXISTS new_info;                           -- xóa cả bảng
```

| Lệnh | Xóa gì | Bảng còn? |
| --- | --- | --- |
| `DELETE FROM t WHERE ...` | Một số rows | ✅ |
| `TRUNCATE t` | Tất cả rows, rất nhanh | ✅ |
| `ALTER TABLE t DROP COLUMN c` | Một cột | ✅ |
| `DROP TABLE t` | Cả bảng | ❌ |

### 11.10 CHECK

```sql
CREATE TABLE employees (
    emp_id     SERIAL PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name  VARCHAR(50) NOT NULL,
    birthdate  DATE CHECK (birthdate > '1900-01-01'),   -- so với ngày cố định
    hire_date  DATE CHECK (hire_date > birthdate),      -- so với cột khác
    salary     INTEGER CHECK (salary > 0)               -- so với số
);
```

- Điều kiện viết giống trong `WHERE`. INSERT bị lỗi vẫn tiêu mất 1 số của SERIAL.
- CHECK liên quan nhiều cột nên viết thành table constraint ở cuối bảng.

## 12. CASE

```sql
-- General CASE: điều kiện bất kỳ sau WHEN
SELECT customer_id,
       CASE
           WHEN customer_id <= 100 THEN 'Premium'
           WHEN customer_id BETWEEN 100 AND 200 THEN 'Plus'
           ELSE 'Normal'
       END AS customer_class
FROM customer;

-- CASE expression: chỉ so sánh BẰNG
SELECT customer_id,
       CASE customer_id
           WHEN 2 THEN 'Winner'
           WHEN 5 THEN 'Second Place'
           ELSE 'Normal'
       END AS raffle_results
FROM customer;

-- Pivot: đếm nhiều nhóm, mỗi nhóm một cột
SELECT
    SUM(CASE rental_rate WHEN 0.99 THEN 1 ELSE 0 END) AS bargains,   -- 341
    SUM(CASE rental_rate WHEN 2.99 THEN 1 ELSE 0 END) AS regular,
    SUM(CASE rental_rate WHEN 4.99 THEN 1 ELSE 0 END) AS premium
FROM film;
```

- CASE dừng ở **WHEN đầu tiên đúng**: viết điều kiện hẹp trước, rộng sau.
- Không có `ELSE` thì trả về NULL. Các giá trị sau `THEN` phải cùng kiểu dữ liệu.
- Luôn đặt alias sau `END`, nếu không tên cột là `case`.
- Dùng được trong `SELECT`, `ORDER BY`, `GROUP BY`, `UPDATE ... SET`.

## 13. Checklist bẫy trước khi nộp

- [ ] String dùng **nháy đơn** `'Monday'`. Nháy kép là tên cột/bảng.
- [ ] So sánh string **phân biệt hoa thường** (trừ `ILIKE`).
- [ ] Trộn `AND` với `OR` thì **thêm ngoặc**.
- [ ] `NULL` phải dùng `IS NULL` / `IS NOT NULL`.
- [ ] `COUNT(*)` đếm cả NULL. `COUNT(col)` bỏ qua NULL.
- [ ] `NOT IN (..., NULL)` luôn trả về 0 row.
- [ ] `'abc' || NULL` = NULL. Dùng `CONCAT()` nếu cột có thể NULL.
- [ ] Chia 2 số nguyên bị mất phần thập phân: `5 / 2 = 2`. Sửa: `5.0 / 2` hoặc `5::numeric / 2`.
- [ ] `LIMIT` mà không có `ORDER BY` thì kết quả không cố định.
- [ ] Đề hỏi "top N" thì nhớ `DESC`.
- [ ] Cột trùng tên giữa các bảng thì ghi `table.col`.
- [ ] Đặt alias cho cột tính toán, để không bị tên `?column?`.
- [ ] Subquery trả về nhiều rows thì dùng `IN`, không dùng `=`.
- [ ] Self-join phải có 2 alias, và kiểm tra có cần `!=` / `<` trên ID không.
- [ ] Bảng có tên schema (ví dụ `cd.facilities` trong pgexercises) thì phải ghi đủ `schema.table`.
- [ ] `LIKE '%Tennis%'` dễ khớp nhầm (Table Tennis). Xem dữ liệu thật rồi chọn pattern hẹp nhất.
- [ ] `UPDATE` / `DELETE` luôn có `WHERE`. Chạy `SELECT` với cùng `WHERE` trước.
- [ ] `CREATE TABLE`: cột cuối không có dấu phẩy. Bảng cha tạo trước bảng con.
- [ ] Cột FK dùng `INTEGER`, không dùng `SERIAL`. Không tự điền giá trị cho cột SERIAL.
- [ ] CASE: thứ tự WHEN quan trọng, nhớ `END` và alias.
- [ ] Đọc schema trên LeetCode: cột nào là PK (không trùng), cột nào có thể trùng (cần `DISTINCT`), cột nào là FK (dùng để JOIN).

## 14. Mẫu query hay gặp

```sql
-- Top 5 khách chi tiêu nhiều nhất, kèm tên
SELECT c.first_name, c.last_name, SUM(p.amount) AS total_spent
FROM payment AS p
INNER JOIN customer AS c ON p.customer_id = c.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name
ORDER BY total_spent DESC
LIMIT 5;

-- Khách có từ 40 giao dịch trở lên
SELECT customer_id, COUNT(*)
FROM payment
GROUP BY customer_id
HAVING COUNT(*) >= 40;

-- Phim không có trong kho
SELECT f.film_id, f.title
FROM film AS f
LEFT JOIN inventory AS i ON i.film_id = f.film_id
WHERE i.film_id IS NULL;

-- Doanh thu theo tháng
SELECT DATE_TRUNC('month', payment_date) AS month, SUM(amount) AS revenue
FROM payment
GROUP BY 1
ORDER BY 1;
```

## 15. Chưa học (sẽ bổ sung sau)

- [x] SELECT, WHERE, ORDER BY, LIMIT, BETWEEN, IN, LIKE
- [x] GROUP BY, HAVING, aggregate functions
- [x] JOIN, UNION
- [x] Timestamps, math, string functions, subquery, self-join
- [x] Data types, PK / FK, constraints, CREATE, INSERT, UPDATE, DELETE, ALTER, DROP, CHECK
- [x] CASE, `COALESCE`, `CAST`, `NULLIF`, Views, Import / Export
- [x] PostgreSQL với Python (psycopg2)
- [ ] Window functions, CTE (`WITH`)
