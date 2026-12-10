# BETWEEN: lọc theo khoảng giá trị

**Cú pháp:**

```sql
WHERE value BETWEEN low AND high
```

| Cách viết | Tương đương với | Có lấy 2 đầu mút không |
| --- | --- | --- |
| `BETWEEN low AND high` | `value >= low AND value <= high` | **Có** (inclusive) |
| `NOT BETWEEN low AND high` | `value < low OR value > high` | **Không** (exclusive) |

Muốn thay đổi việc lấy hay không lấy đầu mút thì tự viết bằng `>`, `>=`, `<`, `<=`.

## Với số

```sql
SELECT COUNT(*) FROM payment
WHERE amount BETWEEN 8 AND 9;        -- 439 (toàn bộ là 8.99)
SELECT COUNT(*) FROM payment
WHERE amount NOT BETWEEN 8 AND 9;    -- 14157
```

## Với ngày

Ngày phải viết theo chuẩn **ISO 8601** `'YYYY-MM-DD'`, đặt trong **nháy đơn**:

```sql
SELECT * FROM payment
WHERE payment_date BETWEEN '2007-02-01' AND '2007-02-15';   -- 27 hàng, tất cả vào ngày 14/02
```

## ⚠️ Bẫy với timestamp

`payment_date` gồm cả ngày lẫn giờ. Khi viết `'2007-02-14'`, Postgres hiểu là `'2007-02-14 00:00:00'`, tức **0 giờ đầu ngày**.

```sql
WHERE payment_date BETWEEN '2007-02-01' AND '2007-02-14'
-- 0 hàng! Chỉ lấy đến 14/02 00:00:00, bỏ mất mọi giao dịch trong ngày 14
```

Ngược lại, `BETWEEN '2007-02-01' AND '2007-02-15'` lại **lấy thừa** các giao dịch xảy ra đúng lúc 15/02 00:00:00.

**Cách viết chuẩn (best practice): dùng khoảng nửa mở `>=` và `<`**

```sql
WHERE payment_date >= '2007-02-01'
  AND payment_date <  '2007-02-15'    -- lấy trọn ngày 1 đến hết ngày 14, không thừa không thiế
```
