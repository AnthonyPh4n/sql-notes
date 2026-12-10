# 📝 Lecture: Subquery và EXISTS

## 1. Subquery là gì?

- **Subquery** là một **query nằm bên trong một query khác**, được đặt trong dấu ngoặc `( )`.
- Nó cho phép dùng **kết quả của query này** làm đầu vào cho query kia, nên chỉ cần viết **một lần** thay vì phải chạy 2 query riêng rồi tự chép số ra.
- **Subquery trong ngoặc chạy trước**, sau đó query bên ngoài dùng kết quả của nó.

## 2. Ví dụ mở đầu: học sinh có điểm cao hơn điểm trung bình

**Nếu không dùng subquery** thì phải làm 2 bước:

1. `SELECT AVG(grade) FROM test_scores;` → ra 70, chép con số ra.
2. `SELECT student, grade FROM test_scores WHERE grade > 70;`

**Dùng subquery** thì chỉ cần 1 query:

```sql
SELECT student, grade
FROM test_scores
WHERE grade > (SELECT AVG(grade) FROM test_scores);
```

- Ưu điểm: **tự động cập nhật**. Dữ liệu trong bảng thay đổi thì điểm trung bình cũng được tính lại, không cần sửa con số bằng tay.

## 3. Subquery trả về 1 giá trị: dùng toán tử so sánh

```sql
SELECT title, rental_rate
FROM film
WHERE rental_rate > (SELECT AVG(rental_rate) FROM film);   -- AVG = 2.98
```

- Subquery trả về **đúng 1 giá trị** (scalar), nên dùng được `=`, `>`, `<`, `>=`, `<=`, `!=`.

## 4. Subquery trả về nhiều giá trị: dùng IN

**Ví dụ minh họa:** học sinh có tên trong bảng `honor_roll_table`

```sql
SELECT student, grade
FROM test_scores
WHERE student IN (SELECT student FROM honor_roll_table);
```

**Ví dụ trên dvdrental:** tên các phim được trả lại trong khoảng 29/05/2005 đến 30/05/2005

Bước 1: bảng `rental` không có `film_id`, nên phải JOIN với `inventory` qua cột `inventory_id`:

```sql
SELECT inventory.film_id
FROM rental
INNER JOIN inventory ON inventory.inventory_id = rental.inventory_id
WHERE return_date BETWEEN '2005-05-29' AND '2005-05-30';
```

Bước 2: dùng kết quả đó làm subquery cho `IN`:

```sql
SELECT film_id, title
FROM film
WHERE film_id IN (
    SELECT inventory.film_id
    FROM rental
    INNER JOIN inventory ON inventory.inventory_id = rental.inventory_id
    WHERE return_date BETWEEN '2005-05-29' AND '2005-05-30'
)
ORDER BY film_id;
```

- Subquery **có thể chứa JOIN** bên trong.
- `return_date` chỉ có ở bảng `rental`, nên không cần ghi `rental.return_date`.
- `ORDER BY` đặt **ở cuối cùng, bên ngoài dấu ngoặc** của subquery.

> ⭐ **Quy tắc:** subquery trả về **1 giá trị** thì dùng `=`, `>`, `<`. Trả về **nhiều giá trị** (một cột, nhiều rows) thì dùng **`IN`**. Nếu dùng `=` với subquery nhiều giá trị sẽ bị lỗi: *more than one row returned by a subquery*.

## 5. EXISTS: kiểm tra subquery có trả về row nào không

```sql
SELECT column_name
FROM table_name
WHERE EXISTS (SELECT column_name FROM table_name WHERE condition);
```

- `EXISTS` trả về **TRUE** nếu subquery có **ít nhất 1 row**, ngược lại trả về **FALSE**.
- Nó **không quan tâm subquery trả về giá trị gì**, chỉ quan tâm **có row hay không**.

**Ví dụ:** tìm khách hàng có **ít nhất 1 payment lớn hơn 11\$**

```sql
SELECT first_name, last_name
FROM customer AS c
WHERE EXISTS (
    SELECT *
    FROM payment AS p
    WHERE p.customer_id = c.customer_id
      AND amount > 11
);
-- 8 khách hàng
```

- Với **mỗi khách hàng** trong bảng `customer`, subquery kiểm tra bảng `payment` xem khách đó có payment nào trên 11\$ không.
- Subquery dùng `c.customer_id` của query bên ngoài. Loại này gọi là **correlated subquery** (subquery tương quan).

**Làm ngược lại:** khách hàng **không có** payment nào trên 11\$

```sql
WHERE NOT EXISTS ( ...cùng subquery... )
```

## 6. Ba dạng subquery đã học

| Dạng | Subquery trả về | Dùng với | Ví dụ |
| --- | --- | --- | --- |
| Scalar subquery | 1 giá trị | `=`, `>`, `<`… | `> (SELECT AVG(...))` |
| Multi-row subquery | 1 cột, nhiều rows | `IN`, `NOT IN` | `IN (SELECT film_id ...)` |
| Correlated subquery | Có hoặc không có row | `EXISTS`, `NOT EXISTS` | `EXISTS (SELECT ... WHERE p.id = c.id)` |

## 7. ⚠️ Bẫy và bổ sung cho phỏng vấn

**(a) BETWEEN với timestamp**`BETWEEN '2005-05-29' AND '2005-05-30'` thực chất là từ `05-29 00:00` đến `05-30 00:00`. Vì vậy kết quả **gần như chỉ có ngày 29**, đúng như giảng viên nhận xét. Muốn lấy trọn cả ngày 30:

```sql
WHERE return_date >= '2005-05-29' AND return_date < '2005-05-31'
```

**(b) `NOT IN` gặp NULL thì trả về 0 row, còn `NOT EXISTS` thì an toàn**

- Nếu subquery của `NOT IN` có **dù chỉ 1 giá trị NULL**, toàn bộ query sẽ trả về **0 row**.
- `NOT EXISTS` không bị lỗi này, nên **ưu tiên dùng `NOT EXISTS`** khi cần tìm "có ở A mà không có ở B".

**(c) Subquery + IN khác gì JOIN?**

- **JOIN có thể làm nhân rows**: một phim được trả 3 lần sẽ xuất hiện 3 lần trong kết quả.
- **IN và EXISTS thì không nhân rows**: mỗi phim chỉ xuất hiện 1 lần, dù được trả bao nhiêu lần.
- 👉 Chỉ cần **lọc** (có hay không) thì dùng `IN` hoặc `EXISTS`. Cần **lấy thêm cột** từ bảng kia thì dùng `JOIN`.

**(d) Trong EXISTS, viết `SELECT *` hay `SELECT 1` đều được**, vì EXISTS chỉ kiểm tra có row hay không. Nhiều người viết `SELECT 1` cho rõ ý.

**(e) Liên hệ với Data Engineering:** subquery lồng nhiều tầng sẽ rất khó đọc. Trong thực tế (đặc biệt là **dbt**), người ta viết bằng **CTE** (`WITH ... AS (...)`) để tách thành từng bước có đặt tên:

```sql
WITH returned_films AS (
    SELECT i.film_id
    FROM rental AS r
    JOIN inventory AS i ON i.inventory_id = r.inventory_id
    WHERE r.return_date >= '2005-05-29' AND r.return_date < '2005-05-31'
)
SELECT film_id, title
FROM film
WHERE film_id IN (SELECT film_id FROM returned_films);
```

> 💡 **Câu hỏi phỏng vấn:** "IN và EXISTS khác nhau thế nào?", "Vì sao NOT IN có thể trả về rỗng?", "Khi nào dùng subquery, khi nào dùng JOIN?", "Correlated subquery là gì?"

➡️ Lecture tiếp theo: Self-join
