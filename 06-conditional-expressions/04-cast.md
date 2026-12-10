# 📝 Lecture: CAST

## 1. CAST là gì?

- `CAST` dùng để **chuyển (ép) giá trị từ kiểu dữ liệu này sang kiểu khác**. Ví dụ: chuỗi `'5'` thành số nguyên `5`.
- ⚠️ **Không phải giá trị nào cũng ép được.** Việc chuyển đổi phải **hợp lý**:
  - `'5'` → INTEGER ✅ (chuỗi chứa chữ số)
  - `'five'` → INTEGER ❌ (SQL không hiểu được chữ tiếng Anh)

## 2. Hai cách viết

| Cách | Cú pháp | Ghi chú |
| --- | --- | --- |
| **CAST function** | `CAST(gia_tri AS kieu)` | **Chuẩn SQL**, chạy được trên mọi database |
| **CAST operator** | `gia_tri::kieu` | **Viết tắt, chỉ có trong PostgreSQL** |

```sql
SELECT CAST('5' AS INTEGER);        -- 5 (kiểu integer)
SELECT CAST('5' AS INTEGER) AS new_int;
SELECT '5'::INTEGER;                -- giống hệt dòng trên, viết gọn hơn
SELECT '10'::INTEGER;               -- 10
```

**Ép kiểu không hợp lệ thì báo lỗi:**

```sql
SELECT CAST('five' AS INTEGER);
-- ❌ ERROR: invalid input syntax for type integer: "five"
```

👉 Gặp lỗi này thì kiểm tra lại: **giá trị có ép được không**, và **có chọn đúng kiểu đích không**.

## 3. Thường dùng trên cột, không phải trên một giá trị đơn lẻ

```sql
-- Cột ngày bị lưu sai thành kiểu chuỗi → ép về timestamp
SELECT CAST(date_col AS TIMESTAMP)
FROM tbl;
```

## 4. Ví dụ thực tế: đếm số chữ số của `inventory_id`

**Câu hỏi:** mỗi `inventory_id` trong bảng `rental` có bao nhiêu chữ số?

- Với **số nguyên**, khó đếm chữ số bằng phép toán.
- Với **chuỗi**, đã có sẵn hàm `CHAR_LENGTH()` để đếm số ký tự.

```sql
-- ❌ Gọi hàm chuỗi trên cột số
SELECT CHAR_LENGTH(inventory_id) FROM rental;
-- ERROR: function char_length(integer) does not exist
-- HINT: You might need to add explicit type casts.

-- ✅ Ép sang chuỗi trước, rồi mới đếm
SELECT CHAR_LENGTH(CAST(inventory_id AS VARCHAR))
FROM rental;
-- hoặc
SELECT CHAR_LENGTH(inventory_id::VARCHAR)
FROM rental;
```

👉 **Bài học:** muốn dùng **hàm của một kiểu dữ liệu** (hàm chuỗi, hàm ngày…) trên cột thuộc kiểu khác thì **ép kiểu trước**. Lỗi có chữ *"explicit type casts"* chính là gợi ý cần dùng CAST.

---

## 5. Các trường hợp dùng CAST hay gặp

| Mục đích | Ví dụ | Kết quả |
| --- | --- | --- |
| Tránh integer division | `5::NUMERIC / 2` | `2.5` (thay vì `2`) |
| Chuỗi → ngày | `'2007-02-15'::DATE` | `2007-02-15` |
| Bỏ phần giờ của timestamp | `payment_date::DATE` | `2007-02-15` |
| Số → chuỗi (để nối chuỗi, đếm ký tự) | `42::TEXT` | `'42'` |
| Chuỗi → số | `'123'::INTEGER` | `123` |
| Dùng với COALESCE khi khác kiểu | `COALESCE(discount::TEXT, 'Không có')` |  |

```sql
-- Tỷ lệ phần trăm phim rating R, tránh integer division
SELECT ROUND(SUM(CASE WHEN rating = 'R' THEN 1 ELSE 0 END)::NUMERIC
             / COUNT(*) * 100, 2) AS pct_r
FROM film;
```

## 6. ⚠️ Bẫy (giảng viên chưa nói)

**(a) Ép số thập phân sang INTEGER là làm TRÒN, không phải cắt bỏ**

```sql
SELECT 2.7::INTEGER;    -- 3  (không phải 2!)
SELECT 2.5::INTEGER;    -- 3
SELECT TRUNC(2.7);      -- 2  ← muốn cắt bỏ phần thập phân thì dùng TRUNC
```

**(b) Thứ tự ưu tiên của `::` rất cao**

```sql
SELECT 5 / 2::NUMERIC;     -- 2.5  (2 được ép sang numeric trước, rồi mới chia)
SELECT (5 / 2)::NUMERIC;   -- 2    (5/2 = 2 tính trước, rồi mới ép) ❌
```

👉 Phải ép kiểu **trước khi chia**, đừng ép kết quả sau khi chia.

**(c) Chuỗi ngày không theo chuẩn ISO thì dùng hàm riêng (chưa học)**

```sql
SELECT '15/02/2007'::DATE;                  -- ⚠️ dễ lỗi hoặc bị hiểu sai ngày/tháng
SELECT TO_DATE('15/02/2007', 'DD/MM/YYYY'); -- ✅ chỉ rõ định dạng
```

`TO_DATE` là "ngược" của `TO_CHAR` (bài Timestamps).

**(d) Một dòng dữ liệu bẩn là cả query bị lỗi**<br>Chỉ cần **một row** có giá trị như `'abc'` trong cột thì `CAST(col AS INTEGER)` sẽ **lỗi toàn bộ query**. PostgreSQL không có `TRY_CAST` như SQL Server. Phải **làm sạch dữ liệu trước**, ví dụ lọc bằng regex `WHERE col ~ '^[0-9]+$'`.

## 7. Liên hệ với Data Engineering

- Dữ liệu từ API, CSV, JSON thường **đến dưới dạng chuỗi**. Tầng **staging** trong dbt có nhiệm vụ chính là **ép kiểu cho đúng**:

```sql
SELECT
    (raw ->> 'time')::TIMESTAMPTZ       AS observed_at,
    (raw ->> 'temperature_2m')::NUMERIC AS temperature_c,
    (raw ->> 'station_id')::TEXT        AS station_id
FROM raw_weather;
```

- 👉 Đúng mẫu bạn sẽ viết trong **Project 1** với dữ liệu Open-Meteo. (`->>` là toán tử lấy giá trị từ JSON, **chưa học**.)
- Trong code dbt dùng chung cho nhiều database, nên viết `CAST(... AS ...)` để code chạy được ở mọi nơi.

> 💡 **Câu hỏi phỏng vấn:** "CAST và `::` khác nhau thế nào?", "Vì sao `SELECT 1/2` trả về 0 và sửa thế nào?", "Ép 2.7 sang integer thì ra bao nhiêu?", "Một vài dòng dữ liệu bẩn làm CAST lỗi thì xử lý thế nào?"

➡️ Lecture tiếp theo: NULLIF
