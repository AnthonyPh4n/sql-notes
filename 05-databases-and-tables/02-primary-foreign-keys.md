# 📝 Lecture: Primary Keys và Foreign Keys

## 1. Primary Key (PK) là gì?

- Là **một cột (hoặc một nhóm cột)** dùng để **xác định duy nhất mỗi row** trong bảng.
- Có 2 điều kiện bắt buộc:
  - **Unique**: không có 2 row nào trùng giá trị.
  - **Not null**: row nào cũng phải có giá trị.
- Ví dụ: `customer_id` trong bảng `customer`, `payment_id` trong bảng `payment`.
- Trong pgAdmin, cột PK được đánh dấu **`[PK]`** ngay trong kết quả query.

**Tại sao không dùng `first_name` làm PK?** Vì nhiều người có thể **trùng tên**. Một số nguyên ID thì không bao giờ trùng.

> Sau này sẽ học kiểu `SERIAL`, giúp **tự động sinh ID tăng dần** mỗi khi thêm row mới.

## 2. Foreign Key (FK) là gì?

- Là **một cột (hoặc nhóm cột)** trong bảng này **trỏ đến Primary Key của bảng khác**.
- Dùng để **liên kết** các bảng với nhau.

| Thuật ngữ | Nghĩa | Ví dụ |
| --- | --- | --- |
| **Referencing table / child table** (bảng con) | Bảng **chứa** FK | `payment` |
| **Referenced table / parent table** (bảng cha) | Bảng **được** FK trỏ tới | `customer` |

- **Một bảng có thể có nhiều FK**, tùy vào việc nó liên quan tới bao nhiêu bảng khác.

**Ví dụ bảng `payment`:**

| Cột | Vai trò | Trỏ tới |
| --- | --- | --- |
| `payment_id` | **PK** của `payment` | – |
| `customer_id` | **FK** | `customer.customer_id` |
| `staff_id` | **FK** | `staff.staff_id` |
| `rental_id` | **FK** | `rental.rental_id` |

- Giá trị FK **được phép lặp lại** trong bảng con. Ví dụ: một khách có nhiều payment, nên `customer_id` xuất hiện nhiều lần trong bảng `payment`.

## 3. PK và FK là cột lý tưởng để JOIN

```sql
SELECT p.payment_id, c.first_name
FROM payment AS p
JOIN customer AS c ON p.customer_id = c.customer_id;   -- FK = PK
```

👉 Gặp database mới, muốn biết nên JOIN theo cột nào thì **tìm các cặp FK → PK**.

## 4. Xem FK trong pgAdmin

Kết quả query **chỉ hiện `[PK]`, không hiện FK**. Muốn xem FK:

1. **dvdrental → Schemas → public → Tables → payment → Constraints**
   - 🔑 Chìa khóa vàng: **Primary key** (`payment_pkey`)
   - 🔑🔑 Biểu tượng chìa đôi: **Foreign key** (ví dụ `payment_customer_id_fkey`)
2. Chọn một FK → mở tab **Dependencies**: hiện bảng và cột mà nó trỏ tới (`public.customer.customer_id`).
3. Hoặc **chuột phải vào FK → Properties → Columns**: cũng xem được bảng và cột được tham chiếu.

## 5. Bổ sung cho phỏng vấn và Data Engineering

**(a) FK đảm bảo tính toàn vẹn tham chiếu (referential integrity)**

```sql
INSERT INTO payment (customer_id, ...) VALUES (99999, ...);
-- ❌ ERROR: violates foreign key constraint
-- Không tạo được payment cho khách hàng không tồn tại
```

- FK **ngăn** việc tạo ra **orphan records** (bản ghi "mồ côi": trỏ tới thứ không tồn tại).
- Đây là cách làm ở tầng database, tốt hơn việc dùng FULL/LEFT JOIN + `IS NULL` để **kiểm tra sau khi lỗi đã xảy ra** (bài FULL OUTER JOIN).

**(b) Composite primary key (PK gồm nhiều cột)**

- Bảng `film_actor` không có ID riêng. PK của nó là **cặp `(actor_id, film_id)`**: một diễn viên đóng một phim thì chỉ được ghi 1 lần.
- Đồng thời, **mỗi cột trong cặp đó cũng là một FK**, trỏ tới `actor` và `film`.

**(c) Natural key và surrogate key**

| Loại | Ví dụ | Ưu / nhược |
| --- | --- | --- |
| **Natural key** (có ý nghĩa thực tế) | Email, CCCD, mã tỉnh | Dễ hiểu, nhưng **có thể thay đổi** (khách đổi email) |
| **Surrogate key** (ID tự sinh, không mang ý nghĩa) | `customer_id` 1, 2, 3… | Ổn định, không bao giờ đổi, nên thường được dùng làm PK |

**(d) Trong Data Warehouse:** nhiều data warehouse (BigQuery, Redshift, Snowflake) **không bắt buộc (enforce) FK**. Vì vậy dân DE phải **tự kiểm tra** bằng test. Ví dụ trong **dbt**:

```yaml
columns:
  - name: customer_id
    tests:
      - not_null
      - unique                     # kiểm tra PK
      - relationships:             # kiểm tra FK
          to: ref('dim_customer')
          field: customer_id
```

👉 Trong Project 1: `fact_weather.station_id` phải tồn tại trong `dim_station`. Đây đúng là kiểu test `relationships`.

> 💡 **Câu hỏi phỏng vấn:** "PK khác FK thế nào?", "Một bảng có mấy PK? Mấy FK?" (chỉ **1 PK**, có thể gồm nhiều cột; FK thì **bao nhiêu cũng được**), "Tại sao nên dùng surrogate key?", "Data warehouse không enforce FK thì đảm bảo dữ liệu đúng bằng cách nào?"

➡️ Lecture tiếp theo: Constraints
