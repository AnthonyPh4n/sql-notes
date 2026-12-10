# 📝 Lecture: AS clause (Alias)

## 1. AS dùng để làm gì?

- Tạo **alias**, tức là **tên thay thế** cho một column hoặc một kết quả, giúp **data output dễ đọc hơn**.
- Alias **không làm thay đổi** tên cột thật trong table, nó chỉ đổi tên hiển thị trong kết quả.

## 2. Cú pháp

```sql
SELECT column AS new_name FROM table;
SELECT SUM(column) AS new_name FROM table;   -- dùng với function
```

- `AS` đặt **ngay sau** column hoặc function mà bạn muốn đổi tên.

## 3. Ví dụ

| Query | Data output hiển thị |
| --- | --- |
| `SELECT amount AS rental_price FROM payment;` | `rental_price` thay vì `amount` |
| `SELECT SUM(amount) AS net_revenue FROM payment;` | `net_revenue` ≈ 61,312 |
| `SELECT COUNT(*) AS num_transactions FROM payment;` | `num_transactions` thay vì `count` (khó hiểu) |
| `SELECT customer_id, SUM(amount) AS total_spent FROM payment GROUP BY customer_id;` | `total_spent`: tổng tiền mỗi khách đã chi |

> 💡 Alias đặc biệt hữu ích khi dùng **aggregate function**. Output chỉ ghi `sum` hay `count` thì người khác xem sẽ không biết bạn đang tính cái gì.

## 4. ⚠️ Lỗi beginner hay mắc nhất

Alias được gán **ở giai đoạn SELECT**, mà SELECT chạy **sau** `WHERE` và `HAVING`. Vì vậy **không dùng được alias để lọc**.

```sql
-- ❌ SAI: lỗi "column total_spent does not exist"
SELECT customer_id, SUM(amount) AS total_spent
FROM payment
GROUP BY customer_id
HAVING total_spent > 100;

-- ✅ ĐÚNG: viết lại function gốc
SELECT customer_id, SUM(amount) AS total_spent
FROM payment
GROUP BY customer_id
HAVING SUM(amount) > 100;
```

```sql
-- ❌ SAI
SELECT customer_id, amount AS new_name
FROM payment
WHERE new_name > 2;

-- ✅ ĐÚNG: dùng tên cột gốc
SELECT customer_id, amount AS new_name
FROM payment
WHERE amount > 2;
```

Thứ tự thực thi (logical execution order):

```txt
FROM → WHERE → GROUP BY → HAVING → SELECT (alias được tạo ở đây) → ORDER BY → LIMIT
```

## 5. Bổ sung

- Chính xác hơn, alias được tạo **ở bước SELECT**. Do đó:
  - ✅ **ORDER BY dùng được alias**, vì nó chạy sau SELECT. Ví dụ: `ORDER BY total_spent DESC`.
  - ❌ **WHERE và HAVING không dùng được** alias.
- PostgreSQL cho phép `GROUP BY` theo alias, nhưng MySQL/Oracle thì khác nhau. Để code chạy được ở mọi nơi, nên **GROUP BY theo tên cột gốc**.

## 6. Liên hệ với JOIN

- Đặt alias cho **table**, giúp viết ngắn hơn. Ví dụ: `FROM payment AS p`.
- Phân biệt các cột **trùng tên** giữa các bảng.

> 💡 **Câu hỏi phỏng vấn:** "Tại sao không dùng được alias trong WHERE nhưng lại dùng được trong ORDER BY?" Trả lời bằng **logical execution order**.

➡️ Lecture tiếp theo: INNER JOIN
