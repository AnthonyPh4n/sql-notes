# 📝 Lecture: Views

## 1. View là gì?

- Khi làm dự án, có những **câu query (nhiều bảng, nhiều điều kiện) phải viết đi viết lại**. Ví dụ: lần nào cũng phải JOIN bảng `customer` với `address`.
- **View** = **câu query được lưu lại với một cái tên**, rồi dùng như **một bảng ảo (virtual table)**:

```sql
SELECT * FROM ten_view;
```

- **"Ảo"** nghĩa là view **KHÔNG lưu dữ liệu**, nó chỉ **lưu câu query**. Mỗi lần gọi view, PostgreSQL **chạy lại câu query đó** trên dữ liệu mới nhất.
- View có thể **sửa (alter)**, **thay thế (replace)** và **xóa (drop)**.

## 2. Tạo view: CREATE VIEW

**Câu query hay dùng:** tên khách hàng kèm địa chỉ

```sql
SELECT first_name, last_name, address
FROM customer
INNER JOIN address
ON customer.address_id = address.address_id;
```

**Lưu thành view:**

```sql
CREATE VIEW customer_info AS
SELECT first_name, last_name, address
FROM customer
INNER JOIN address
ON customer.address_id = address.address_id;
```

→ Thông báo: `CREATE VIEW. Query returned successfully.`

**Dùng view như một bảng bình thường:**

```sql
SELECT * FROM customer_info;

-- Có thể viết thêm WHERE, ORDER BY, GROUP BY… lên trên view
SELECT * FROM customer_info
WHERE last_name LIKE 'S%'
ORDER BY first_name;
```

👉 Không bị nhân đôi dữ liệu trong database. Chỉ có **câu query** được lưu lại.

## 3. Sửa view: CREATE OR REPLACE VIEW

Thêm cột `district` vào view:

```sql
CREATE OR REPLACE VIEW customer_info AS
SELECT first_name, last_name, address, district
FROM customer
INNER JOIN address
ON customer.address_id = address.address_id;
```

```sql
SELECT * FROM customer_info;   -- giờ đã có thêm cột district
```

## 4. Đổi tên và xóa view

```sql
ALTER VIEW customer_info RENAME TO c_info;   -- đổi tên
SELECT * FROM customer_info;                  -- ❌ lỗi: không còn tên cũ nữa
SELECT * FROM c_info;                         -- ✅

DROP VIEW c_info;                             -- xóa view
DROP VIEW IF EXISTS c_info;                   -- không có view này thì bỏ qua, không lỗi
```

⚠️ `DROP VIEW` **chỉ xóa câu query đã lưu**, **không** xóa dữ liệu trong các bảng `customer` và `address`.

## 5. Tóm tắt cú pháp

| Mục đích | Cú pháp |
| --- | --- |
| Tạo | `CREATE VIEW ten AS SELECT ...;` |
| Sửa / thay thế | `CREATE OR REPLACE VIEW ten AS SELECT ...;` |
| Đổi tên | `ALTER VIEW ten RENAME TO ten_moi;` |
| Xóa | `DROP VIEW [IF EXISTS] ten;` |
| Dùng | `SELECT * FROM ten;` |

---

## 6. ⚠️ Bẫy và bổ sung (giảng viên chưa nói)

**(a) `CREATE OR REPLACE` chỉ được THÊM cột vào CUỐI**

```sql
-- View hiện tại: first_name, last_name, address, district
CREATE OR REPLACE VIEW customer_info AS
SELECT first_name, address FROM ...;
-- ❌ ERROR: cannot drop columns from view
```

- **Không được** bớt cột, đổi thứ tự cột hay đổi kiểu dữ liệu của cột cũ.
- Ví dụ trong bài chạy được vì `district` được thêm **vào cuối**.
- Muốn đổi nhiều thì: `DROP VIEW` rồi `CREATE VIEW` lại.

**(b) View KHÔNG làm query chạy nhanh hơn**

- View chỉ giúp **viết gọn**. Gọi view thì câu query gốc **vẫn chạy lại từ đầu**.
- Muốn **lưu sẵn kết quả** để đọc nhanh thì dùng **MATERIALIZED VIEW** (chưa học):

```sql
CREATE MATERIALIZED VIEW customer_info_mv AS SELECT ...;
REFRESH MATERIALIZED VIEW customer_info_mv;   -- phải tự làm mới khi dữ liệu thay đổi
```

|  | VIEW | MATERIALIZED VIEW |
| --- | --- | --- |
| Lưu gì | Câu query | **Kết quả** của câu query |
| Dữ liệu | Luôn mới nhất | Chỉ mới tới lần `REFRESH` gần nhất |
| Tốc độ đọc | Như chạy query gốc | **Nhanh** |

**(c) View giúp bảo mật và đơn giản hóa**

- Chỉ cho người dùng xem **một số cột**, ẩn cột nhạy cảm (lương, mật khẩu…).
- Data Analyst chỉ cần `SELECT * FROM view`, không cần biết JOIN phức tạp bên dưới.

**(d) Bảng gốc có view phụ thuộc thì không xóa cột được**

```sql
ALTER TABLE address DROP COLUMN district;
-- ❌ ERROR: cannot drop column ... because other objects depend on it
```

→ Đúng như bài DROP: phải dùng `CASCADE` (sẽ xóa luôn cả view), hoặc xóa view trước.

## 7. Liên hệ với Data Engineering (quan trọng)

- Trong **dbt**, mỗi model là một câu `SELECT`. dbt tự biến nó thành **view** hoặc **table** tùy cấu hình **materialization**:

```sql
-- models/staging/stg_customers.sql
{{ config(materialized='view') }}
SELECT customer_id, TRIM(first_name) AS first_name, ...
FROM {{ source('raw', 'customer') }}
```

| Materialization | Bản chất | Hay dùng cho |
| --- | --- | --- |
| `view` | VIEW | Tầng **staging** (nhẹ, luôn mới nhất) |
| `table` | Tạo bảng thật | Tầng **mart** cho dashboard đọc nhanh |
| `incremental` | Chỉ thêm dữ liệu mới | Bảng fact lớn |

👉 Project 1: `stg_weather` để dạng **view**, còn `fct_daily_weather` để dạng **table** cho Metabase đọc nhanh.

> 💡 **Câu hỏi phỏng vấn:** "View là gì? Có lưu dữ liệu không?", "View khác Materialized View thế nào?", "View có làm query nhanh hơn không?", "Trong dbt, khi nào chọn view, khi nào chọn table?"

➡️ Lecture tiếp theo: Import và Export
