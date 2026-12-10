# 📝 Lecture: DELETE

## 1. DELETE dùng để làm gì?

- `DELETE` dùng để **xóa rows** khỏi bảng. Bảng vẫn còn, chỉ có dữ liệu bị xóa.

## 2. Cú pháp

**(a) Xóa theo điều kiện**

```sql
DELETE FROM table_name
WHERE row_id = 1;
```

**(b) DELETE JOIN: xóa dựa trên dữ liệu của bảng khác**

```sql
DELETE FROM tableA
USING tableB
WHERE tableA.id = tableB.id;
```

- Xóa những rows của **tableA** mà **có khớp** với tableB.
- Giống hệt tư duy **UPDATE JOIN**: `USING` khai báo bảng thứ hai, `WHERE` là điều kiện ghép.

**(c) Xóa TẤT CẢ rows**

```sql
DELETE FROM table_name;
```

**(d) RETURNING: xem những rows vừa bị xóa**

```sql
DELETE FROM table_name
WHERE condition
RETURNING col1, col2;
```

## 3. Ví dụ trên database `learning`

```sql
INSERT INTO job (job_name) VALUES ('Cowboy');   -- thêm job mới (job_id = 3)

DELETE FROM job
WHERE job_name = 'Cowboy'
RETURNING job_id, job_name;
```

| job\_id | job\_name |
| --- | --- |
| 3 | Cowboy |

- Chạy lại lần thứ 2 thì **không trả về gì**, vì Cowboy đã bị xóa ở lần đầu rồi, không còn row nào để xóa nữa.
- `SELECT * FROM job;` giờ chỉ còn Astronaut và President.

---

## 4. ⚠️ Bẫy nguy hiểm: quên WHERE

```sql
DELETE FROM job;                            -- ❌ XÓA SẠCH bảng
DELETE FROM job WHERE job_name = 'Cowboy';  -- ✅ chỉ xóa Cowboy
```

👉 Thói quen giống UPDATE: **chạy `SELECT ... WHERE ...` trước** để xem những row nào sẽ bị xóa, thấy đúng rồi mới đổi `SELECT *` thành `DELETE`.

## 5. Phần mở rộng (giảng viên chưa nói)

**(a) FK sẽ chặn việc xóa bảng cha**

```sql
DELETE FROM job WHERE job_name = 'Astronaut';
-- ❌ ERROR: update or delete on table "job" violates foreign key constraint
--    on table "account_job"
```

- Astronaut đang được `account_job` trỏ tới (Jose làm Astronaut), nên **không xóa được**.
- Cowboy xóa được vì **không có row nào trỏ tới nó**.
- Muốn xóa kèm luôn các row con thì khai báo FK với `ON DELETE CASCADE` **(chưa học)**. Cẩn thận: xóa 1 row cha có thể kéo theo xóa hàng nghìn row con.

**(b) Xóa xong, ID của SERIAL KHÔNG bị dùng lại**

- Xóa Cowboy (id 3), rồi thêm "Doctor", thì Doctor sẽ có **id = 4**, không phải 3.

**(c) DELETE, TRUNCATE và DROP khác nhau thế nào?**

| Lệnh | Xóa gì | Có WHERE? | Tốc độ | Bảng còn không? |
| --- | --- | --- | --- | --- |
| `DELETE FROM t WHERE ...` | **Một số rows** | ✅ | Chậm (xóa từng row) | ✅ Còn |
| `DELETE FROM t` | **Tất cả rows** | – | Chậm | ✅ Còn |
| `TRUNCATE t` | **Tất cả rows** | ❌ | **Rất nhanh** | ✅ Còn |
| `DROP TABLE t` | **Cả bảng**: cấu trúc lẫn dữ liệu | ❌ | Nhanh | ❌ **Mất luôn** |

**(d) Soft delete: cách hay dùng ngoài thực tế**

```sql
-- Không xóa thật, chỉ đánh dấu là đã xóa
UPDATE account SET is_deleted = TRUE WHERE user_id = 5;
-- Khi đọc dữ liệu thì lọc ra
SELECT * FROM account WHERE is_deleted = FALSE;
```

- Ưu điểm: **khôi phục được** dữ liệu, và giữ lại **lịch sử** để phân tích. Data Engineering rất chuộng cách này.

## 6. 🎯 LeetCode: 196. Delete Duplicate Emails

**Đề bài:** bảng `Person(id, email)`. Xóa các email bị trùng, **chỉ giữ lại row có `id` nhỏ nhất**.

Đây là bài kết hợp **DELETE JOIN + Self-join** (đã học):

```sql
-- PostgreSQL
DELETE FROM Person AS p1
USING Person AS p2
WHERE p1.email = p2.email
  AND p1.id > p2.id;
```

**Cách hiểu:**

- Ghép bảng `Person` **với chính nó** (self-join).
- Tìm những row `p1` mà **có một row `p2` khác cùng email nhưng id nhỏ hơn**, rồi xóa `p1`.
- Row có id nhỏ nhất **không có ai nhỏ hơn nó**, nên được giữ lại.

| id | email | Kết quả |
| --- | --- | --- |
| 1 | [john@ex.com](mailto:john@ex.com) | ✅ giữ (id nhỏ nhất) |
| 2 | [bob@ex.com](mailto:bob@ex.com) | ✅ giữ |
| 3 | [john@ex.com](mailto:john@ex.com) | ❌ xóa (có id 1 cùng email, mà 3 > 1) |

> Nếu LeetCode đang để **MySQL** thì cú pháp khác: `DELETE p1 FROM Person p1 JOIN Person p2 ON p1.email = p2.email AND p1.id > p2.id;`

> 💡 **Câu hỏi phỏng vấn:** "DELETE, TRUNCATE và DROP khác nhau thế nào?", "Làm sao xóa các row trùng lặp mà chỉ giữ lại một row?", "Xóa bảng cha khi còn bảng con trỏ tới thì chuyện gì xảy ra?", "Soft delete là gì? Khi nào nên dùng?"

➡️ Lecture tiếp theo: ALTER TABLE
