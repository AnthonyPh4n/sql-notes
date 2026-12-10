# 📝 Lecture: WHERE (lọc hàng theo điều kiện)

## Các ví dụ trong bài

**1. Lọc theo string**

```sql
SELECT * FROM customer
WHERE first_name = 'Jared';
```

- String dùng nháy đơn và **phân biệt hoa thường** (`'Jared'` khác `'jared'`).
- pgAdmin tự đóng dấu nháy cho bạn. Dấu `;` là tuỳ chọn khi chỉ chạy một câu.

**2. Lọc theo số và kết hợp `AND`**

```sql
SELECT * FROM film WHERE rental_rate > 4
  AND replacement_cost >= 19.99
  AND rating = 'R';
```

- `rental_rate` chỉ có 3 giá trị: 0.99, 2.99 và 4.99. Bạn có thể kiểm tra bằng `SELECT DISTINCT rental_rate FROM film;`.
- Số thì so sánh trực tiếp, **không cần nháy**.
- Chỉ viết `WHERE` **một lần**, các điều kiện sau nối bằng `AND`/`OR`.
- Mẹo: mỗi điều kiện viết một dòng cho dễ đọc và dễ comment bớt khi debug.

**3. Kết hợp với `COUNT`**

```sql
SELECT COUNT(*) FROM film WHERE rental_rate > 4
  AND replacement_cost >= 19.99
  AND rating = 'R';                 -- 34
```

Thứ tự logic: `FROM` lấy bảng, `WHERE` lọc còn 34 hàng, rồi `COUNT` đếm.

**4. `OR`**

```sql
SELECT COUNT(*) FROM film WHERE rating = 'R' OR rating = 'PG-13';   -- 418
```

**5. Khác (`!=`)**

```sql
SELECT * FROM film WHERE rating != 'R';
```

Kết quả gồm G, PG, PG-13, NC-17, tức là mọi rating trừ R.

**Mẹo từ bài:** pgAdmin tô màu khác nhau cho keyword, string và số. Nếu thấy màu lạ, ví dụ string không đổi màu, thì có thể bạn đang quên dấu nháy.

---

## Những bẫy hay gặp khi phỏng vấn

**1. Viết lẫn `AND` với `OR` mà không có ngoặc**

```sql
-- Ý định: phim R hoặc PG-13, giá thuê > 4
WHERE rating = 'R' OR rating = 'PG-13' AND rental_rate > 4          -- SAI
WHERE (rating = 'R' OR rating = 'PG-13') AND rental_rate > 4        -- ĐÚNG
```

Vì `AND` được xử lý trước `OR`, câu đầu thực ra lấy **mọi phim R**, cộng thêm phim PG-13 có giá trên 4. Bạn chạy `COUNT(*)` cả hai câu để thấy kết quả khác nhau.

**2. `!=` bỏ qua các hàng có NULL**

`WHERE rating != 'R'` **không** trả về những hàng có `rating` là NULL, vì NULL so sánh với bất cứ thứ gì đều cho ra "không biết". Muốn giữ cả NULL thì viết:

```sql
WHERE rating != 'R' OR rating IS NULL
```

**3. Cột `rating` không phải text thường mà là kiểu ENUM `mpaa_rating`**

ENUM chỉ nhận đúng 5 giá trị đã định nghĩa sẵn. Nếu gõ sai, ví dụ `'PG13'` thiếu gạch ngang, Postgres sẽ **báo lỗi** `invalid input value for enum` chứ không âm thầm trả về 0 hàng. Đây là một ưu điểm của ENUM về mặt data quality.

**4. Viết nhiều `OR` cùng một cột thì gọn hơn bằng `IN`**

`rating IN ('R', 'PG-13')` tương đương câu ở mục 4. Bạn sẽ học `IN` ở các bài sau.
