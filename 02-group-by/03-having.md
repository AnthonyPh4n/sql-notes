# HAVING: lọc theo kết quả aggregate

**`HAVING` lọc dữ liệu** ***sau khi*** **đã aggregate**, nên luôn đứng **sau `GROUP BY`**. Có thể hiểu HAVING là "WHERE dành cho kết quả của GROUP BY".

## WHERE và HAVING

|  | `WHERE` | `HAVING` |
| --- | --- | --- |
| Lọc cái gì | từng **hàng** | từng **nhóm** |
| Thời điểm | **trước** `GROUP BY` | **sau** `GROUP BY` |
| Dùng được aggregate (`SUM`, `COUNT`...) | ❌ | ✅ |

```sql
SELECT company, SUM(sales)
FROM finance_table
WHERE company != 'Google'      -- bỏ Google TRƯỚC khi gom nhóm
GROUP BY company
HAVING SUM(sales) > 1000;      -- chỉ giữ những công ty có tổng > 1000
```

Thứ tự thực thi: `FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT`

## Ví dụ trong bài

```sql
-- WHERE: loại vài khách cụ thể trước khi gom nhóm
SELECT customer_id, SUM(amount)
FROM payment
WHERE customer_id NOT IN (184, 87, 477)
GROUP BY customer_id;
-- HAVING: chỉ giữ những khách có tổng chi > 100
SELECT customer_id, SUM(amount)
FROM payment
GROUP BY customer_id
HAVING SUM(amount) > 100;
-- Số khách mỗi store, chỉ giữ store có > 300 khách
SELECT store_id, COUNT(customer_id)
FROM customer
GROUP BY store_id
HAVING COUNT(customer_id) > 300;    -- chỉ còn store 1 (326 khách)
```

- Phải viết lại cả biểu thức aggregate: `HAVING SUM(amount)`, không viết `HAVING amount`.
- `COUNT(*)` và `COUNT(customer_id)` cho cùng kết quả ở đây. Viết `COUNT(customer_id)` thì đọc lên rõ nghĩa "số khách" hơn.

---

## ⚠️ Điểm phỏng vấn

**1. "WHERE và HAVING khác nhau thế nào?"** (câu hỏi gần như chắc chắn gặp)

Mẫu trả lời: "WHERE lọc từng hàng trước khi GROUP BY nên không dùng được aggregate. HAVING lọc từng nhóm sau khi GROUP BY nên dùng được aggregate."

**2. Hiệu năng: lọc được bằng WHERE thì đừng dùng HAVING**

```sql
-- Kém: gom nhóm cả 599 khách rồi mới bỏ bớt
GROUP BY customer_id HAVING customer_id != 184
-- Tốt: bỏ hàng trước, nên có ít dữ liệu hơn để gom nhóm
WHERE customer_id != 184 GROUP BY customer_id
```

Hai câu cho cùng kết quả, nhưng WHERE giảm lượng dữ liệu **trước** bước GROUP BY vốn tốn tài nguyên. Trên bảng lớn hay trong Spark, khác biệt về tốc độ rất rõ. Postgres đôi khi tự tối ưu được, nhưng không nên dựa vào điều đó.

**3. Trong Postgres, HAVING không dùng được alias**

```sql
SELECT customer_id, SUM(amount) AS total
FROM payment
GROUP BY customer_id
HAVING total > 100;           -- LỖI: column "total" does not exist
HAVING SUM(amount) > 100;     -- ĐÚNG
```

Lý do: `HAVING` chạy **trước** `SELECT`, nên lúc đó alias chưa tồn tại. Ngược lại, `ORDER BY total` thì chạy được. MySQL cho phép dùng alias trong HAVING, nên đây là chỗ dễ nhầm khi chuyển giữa các database.

**4. HAVING có thể lọc theo aggregate không có trong SELECT**

```sql
SELECT customer_id, SUM(amount)
FROM payment
GROUP BY customer_id
HAVING COUNT(*) >= 40;        -- lọc theo số giao dịch nhưng hiển thị tổng tiền
```

**5. Ứng dụng trong DE: tìm bản ghi trùng (duplicate)**

```sql
SELECT email, COUNT(*)
FROM customer
GROUP BY email
HAVING COUNT(*) > 1;
```

Đây là một trong những câu data quality check được dùng nhiều nhất. Trong dbt, test `unique` thực chất chạy chính câu này.
