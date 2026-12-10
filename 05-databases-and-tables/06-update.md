# 📝 Lecture: UPDATE

## 1. UPDATE dùng để làm gì?

- `UPDATE` dùng để **thay đổi giá trị** của các cột trong những rows **đã có sẵn** trong bảng.

## 2. Cú pháp

```sql
UPDATE table_name
SET column1 = value1,
    column2 = value2
WHERE condition;
```

- `SET`: cột nào đổi thành giá trị gì. Đổi nhiều cột thì ngăn cách bằng dấu phẩy.
- `WHERE`: **chỉ những rows thỏa điều kiện** mới bị cập nhật.

## 3. Các kiểu UPDATE trong bài (database `learning`)

**(a) Cập nhật có điều kiện**

```sql
UPDATE account
SET last_login = CURRENT_TIMESTAMP
WHERE last_login IS NULL;
```

→ Chỉ những tài khoản **chưa từng đăng nhập** mới được cập nhật.

**(b) Cập nhật TẤT CẢ rows (không có WHERE)**

```sql
UPDATE account
SET last_login = CURRENT_TIMESTAMP;
```

→ **Mọi row** trong bảng đều bị ghi đè.

**(c) Lấy giá trị từ một cột khác trong cùng bảng**

```sql
UPDATE account
SET last_login = created_on;
```

→ `last_login` của mỗi row được đặt bằng `created_on` **của chính row đó**, giống đến từng phần nhỏ của giây.

**(d) UPDATE JOIN: lấy giá trị từ một bảng khác**

```sql
UPDATE account_job
SET hire_date = account.created_on
FROM account
WHERE account_job.user_id = account.user_id;
```

- Gọi là **UPDATE JOIN** dù **không dùng từ khóa `JOIN`**.
- `FROM account`: khai báo bảng thứ hai.
- `WHERE ... = ...`: **điều kiện ghép 2 bảng**, đóng vai trò giống `ON` trong JOIN.
- Cấu trúc chung:

```sql
UPDATE tableA
SET original_col = tableB.new_col
FROM tableB
WHERE tableA.id = tableB.id;
```

**(e) RETURNING: xem ngay những rows vừa bị thay đổi**

```sql
UPDATE account
SET last_login = CURRENT_TIMESTAMP
RETURNING email, created_on, last_login;
```

- Bình thường `UPDATE` **không hiện kết quả**, phải chạy thêm `SELECT` để kiểm tra.
- `RETURNING` trả về luôn các cột bạn chọn của **những rows bị ảnh hưởng**, không cần chạy `SELECT` thêm lần nữa. Viết `RETURNING *` thì lấy tất cả các cột.

---

## 4. ⚠️ Bẫy nguy hiểm nhất: QUÊN WHERE

```sql
UPDATE account SET password = 'abc';               -- ❌ đổi mật khẩu của TẤT CẢ mọi người!
UPDATE account SET password = 'abc' WHERE user_id = 1;  -- ✅ chỉ đổi của user 1
```

- Không có `WHERE` thì **toàn bộ bảng** bị thay đổi, và **không có nút Undo**.
- Ngoài thực tế, đây là một trong những lỗi gây sự cố production phổ biến nhất.

**Thói quen an toàn: chạy SELECT trước, rồi mới UPDATE**

```sql
-- Bước 1: xem những rows nào sẽ bị ảnh hưởng
SELECT * FROM account WHERE last_login IS NULL;

-- Bước 2: thấy đúng rồi thì giữ nguyên WHERE, đổi phần đầu thành UPDATE
UPDATE account SET last_login = CURRENT_TIMESTAMP WHERE last_login IS NULL;
```

## 5. Phần mở rộng (giảng viên chưa nói)

**(a) Cập nhật bằng công thức**

```sql
UPDATE film
SET rental_rate = rental_rate * 1.1     -- tăng giá 10%
WHERE rating = 'PG';
```

- Vế phải của `SET` có thể là **biểu thức**, dùng chính giá trị cũ của cột.

**(b) UPDATE cũng phải tuân theo constraint**

- Đổi `username` thành tên **đã có người dùng** thì vi phạm `UNIQUE`, báo lỗi.
- Đổi `user_id` trong `account_job` thành số **không tồn tại** thì vi phạm FK, báo lỗi.
- Đặt `email = NULL` thì vi phạm `NOT NULL`, báo lỗi.

**(c) UPDATE JOIN: mỗi loại database viết một kiểu**

| Database | Cú pháp |
| --- | --- |
| PostgreSQL | `UPDATE a SET ... FROM b WHERE a.id = b.id` |
| MySQL | `UPDATE a JOIN b ON a.id = b.id SET ...` |
| SQL Server | `UPDATE a SET ... FROM a JOIN b ON a.id = b.id` |

- Trên LeetCode, bài dạng UPDATE thường để chọn MySQL hoặc PostgreSQL, nên nhớ **đúng cú pháp của dialect đang chọn**.

**(d) ⚠️ UPDATE JOIN khi bảng B có nhiều row khớp**

- Nếu một row của A khớp với **nhiều row** của B, PostgreSQL chỉ lấy **một giá trị bất kỳ**, và **không báo lỗi**.
- 👉 Phải đảm bảo cột dùng để ghép ở bảng B là **duy nhất** (thường là PK).

**(e) Transaction giúp "undo" được (chưa học)**

```sql
BEGIN;
UPDATE account SET password = 'abc';   -- lỡ quên WHERE…
ROLLBACK;                              -- hủy, dữ liệu trở lại như cũ
-- Nếu đúng thì dùng COMMIT; để lưu lại
```

**(f) Liên hệ với Data Engineering**

- Trong data warehouse, người ta **hạn chế UPDATE** vì sẽ **mất lịch sử**. Ví dụ: khách đổi địa chỉ, ghi đè lên thì không còn biết địa chỉ cũ.
- Thay vào đó, thường **thêm row mới** kèm thời gian hiệu lực, gọi là **SCD Type 2 (Slowly Changing Dimension)**. Trong dbt có tính năng **snapshots** làm việc này.
- UPDATE hay gặp nhất trong pipeline là **upsert**: `INSERT ... ON CONFLICT ... DO UPDATE` (đã nhắc ở bài INSERT).

## 6. Liên quan LeetCode

- **627. Swap Salary**: đổi giá trị `'m'` thành `'f'` và ngược lại chỉ bằng **một câu UPDATE**. Bài này cần `CASE` **(chưa học)**:

```sql
UPDATE Salary
SET sex = CASE WHEN sex = 'm' THEN 'f' ELSE 'm' END;
```

- Bài kiểu này kiểm tra xem bạn có hiểu **UPDATE xử lý từng row một** và có biết dùng biểu thức trong `SET` hay không.

> 💡 **Câu hỏi phỏng vấn:** "Quên WHERE trong UPDATE thì sao? Làm sao phòng tránh?", "UPDATE dựa trên dữ liệu của bảng khác viết thế nào?", "Tại sao data warehouse hạn chế UPDATE? SCD Type 2 là gì?"

➡️ Lecture tiếp theo: DELETE
