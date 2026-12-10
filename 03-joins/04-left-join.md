# 📝 Lecture: LEFT OUTER JOIN (LEFT JOIN)

## 1. LEFT JOIN trả về gì?

- Lấy **TẤT CẢ rows của bảng bên trái** (left table).
- Row nào **có khớp** với bảng bên phải thì ghép thêm dữ liệu của bảng phải vào.
- Row nào **không khớp** thì các cột của bảng phải sẽ là **NULL**.
- Rows **chỉ có ở bảng phải** sẽ **không xuất hiện** trong kết quả.
- `LEFT OUTER JOIN` và `LEFT JOIN` là **cùng một thứ**.

## 2. Bảng nào là bảng "trái"?

- **Left table = bảng đứng sau `FROM`**, tức là bảng được viết trước.
- Right table = bảng đứng sau `LEFT JOIN`.

```sql
SELECT *
FROM TableA              -- left table
LEFT OUTER JOIN TableB   -- right table
ON TableA.col_match = TableB.col_match;
```

⚠️ **KHÔNG đối xứng (non-symmetrical):** đổi thứ tự bảng thì **kết quả sẽ khác**. Đây là điểm khác biệt lớn nhất so với INNER JOIN và FULL OUTER JOIN.

## 3. Ví dụ: Registrations LEFT JOIN Logins

```sql
SELECT *
FROM Registrations
LEFT OUTER JOIN Logins
ON Registrations.name = Logins.name;
```

| reg\_id | name | log\_id | name |
| --- | --- | --- | --- |
| 1 | Andrew | 2 | Andrew |
| 2 | Bob | 4 | Bob |
| 3 | Charlie | null | null |
| 4 | David | null | null |
|  |  |  |  |

- Toàn bộ Registrations (A, B, C, D) đều có mặt.
- **Xavier và Yolanda** (chỉ có ở Logins) **không xuất hiện**.

## 4. LEFT JOIN + WHERE: chỉ lấy rows riêng của bảng trái

Mục đích: tìm rows **có ở A nhưng KHÔNG có ở B**.

```sql
SELECT *
FROM Registrations
LEFT OUTER JOIN Logins
ON Registrations.name = Logins.name
WHERE Logins.log_id IS NULL;
```

| reg\_id | name | log\_id | name |
| --- | --- | --- | --- |
| 3 | Charlie | null | null |
| 4 | David | null | null |

- Cột của bảng phải là NULL, nghĩa là row đó **không tìm thấy bên B**, chỉ thuộc về A.
- Ý nghĩa: Charlie và David **đăng ký nhưng không đến**.

## 5. Thực hành trên dvdrental: `film` + `inventory`

- `film`: thông tin phim (`film_id`, `title`, `description`, …).
- `inventory`: mỗi row là **một bản DVD** (`inventory_id`, `film_id`, `store_id`).
- Quan hệ: **1 film có thể có 0 hoặc nhiều rows trong inventory**. Một phim có thể có nhiều bản, nằm ở 1 hoặc cả 2 cửa hàng.

```sql
SELECT film.film_id, title, inventory_id, store_id
FROM film
LEFT JOIN inventory
ON inventory.film_id = film.film_id;
```

- `film_id` có ở cả 2 bảng, nên **phải ghi rõ tên bảng**.
- `title`, `inventory_id`, `store_id` chỉ có ở 1 bảng, nên không cần ghi.
- Ví dụ trong kết quả: "Academy Dinosaur" có nhiều bản ở cả store 1 và store 2.

**Tìm những phim có thông tin nhưng KHÔNG có trong kho:**

```sql
SELECT film.film_id, title, inventory_id, store_id
FROM film
LEFT JOIN inventory
ON inventory.film_id = film.film_id
WHERE inventory.film_id IS NULL;
```

- Ví dụ trong kết quả: "Alice Fantasia" có trong bảng `film` nhưng **không có bản nào ở cửa hàng nào**.
- 👉 Trả lời được câu hỏi của khách: "Cửa hàng nào có phim X?" → "Hiện tại không có."
- `NULL` hay `null` đều được, viết hoa cho dễ đọc.

## 6. Tóm tắt các JOIN đã học

| Loại | Kết quả | Đối xứng? |
| --- | --- | --- |
| INNER JOIN | Chỉ phần giao nhau | ✅ |
| FULL OUTER JOIN | Tất cả rows của cả 2 bảng | ✅ |
| FULL OUTER JOIN + WHERE IS NULL | Chỉ phần không giao nhau | ✅ |
| LEFT JOIN | Toàn bộ A, cộng phần khớp từ B | ❌ |
| LEFT JOIN + `WHERE B.id IS NULL` | Chỉ những rows có ở A mà không có ở B | ❌ |

## 7. Bổ sung cho phỏng vấn

**(a) Kiểm tra NULL nên dùng cột nào?**<br>Dùng **cột của bảng phải mà chắc chắn không bao giờ NULL** nếu row tồn tại, thường là cột khóa (key). Ví dụ: `inventory.film_id` hoặc `inventory.inventory_id`.

**(b) Lọc trong `ON` khác với lọc trong `WHERE`** (câu hỏi kinh điển)

```sql
-- Điều kiện đặt trong WHERE: lọc SAU khi join, nên phim không có bản ở store 1 bị loại luôn
-- (LEFT JOIN thực chất trở thành INNER JOIN)
SELECT film.film_id, title, store_id
FROM film
LEFT JOIN inventory ON inventory.film_id = film.film_id
WHERE inventory.store_id = 1;

-- Điều kiện đặt trong ON: vẫn giữ ĐỦ mọi phim, phim nào không có bản ở store 1 thì store_id = NULL
SELECT film.film_id, title, store_id
FROM film
LEFT JOIN inventory ON inventory.film_id = film.film_id
                   AND inventory.store_id = 1;
```

**(c) Cách viết khác để tìm "có ở A mà không có ở B"** (anti-join): dùng `NOT EXISTS`. Bạn sẽ học ở phần subquery.

> 💡 **Câu hỏi phỏng vấn:** "LEFT JOIN khác INNER JOIN thế nào?", "Làm sao tìm khách hàng chưa từng mua hàng?" (LEFT JOIN + IS NULL), "Đặt điều kiện trong ON khác gì với đặt trong WHERE khi dùng LEFT JOIN?"

➡️ Lecture tiếp theo: RIGHT OUTER JOIN
