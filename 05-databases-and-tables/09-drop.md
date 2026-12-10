# 📝 Lecture: DROP (xóa cột)

## 1. DROP COLUMN dùng để làm gì?

- **Xóa hoàn toàn một cột** khỏi bảng, kèm theo **toàn bộ dữ liệu** của cột đó.
- PostgreSQL **tự động xóa luôn** các index và constraint **gắn với cột đó**: CHECK, NOT NULL, UNIQUE…
- ⚠️ **KHÔNG tự xóa** những đối tượng khác **phụ thuộc** vào cột: **views, triggers, stored procedures** (sẽ học sau). Muốn xóa kèm những thứ đó thì phải thêm **`CASCADE`**.

## 2. Cú pháp

| Mục đích | Cú pháp |
| --- | --- |
| Xóa một cột | `ALTER TABLE t DROP COLUMN col;` |
| Xóa cột **kèm các đối tượng phụ thuộc** | `ALTER TABLE t DROP COLUMN col CASCADE;` |
| Xóa nếu cột **có tồn tại** (không báo lỗi) | `ALTER TABLE t DROP COLUMN IF EXISTS col;` |
| Xóa nhiều cột | `ALTER TABLE t DROP COLUMN col1, DROP COLUMN col2;` |

> ⚠️ Giảng viên nói xóa nhiều cột chỉ cần liệt kê tên cột. Thực tế trong PostgreSQL phải **lặp lại `DROP COLUMN` cho từng cột**. Viết `DROP COLUMN col1, col2` sẽ bị lỗi cú pháp.

## 3. Ví dụ trong bài

```sql
ALTER TABLE new_info DROP COLUMN people;
-- ✅ Thành công. SELECT * FROM new_info; không còn cột people nữa.

ALTER TABLE new_info DROP COLUMN people;   -- chạy lại lần 2
-- ❌ ERROR: column "people" of relation "new_info" does not exist

ALTER TABLE new_info DROP COLUMN IF EXISTS people;
-- ✅ Không báo lỗi, chỉ có thông báo (NOTICE):
--    column "people" of relation "new_info" does not exist, skipping
--    Query returned successfully.
```

👉 `IF EXISTS` biến **lỗi** (ERROR) thành **thông báo** (NOTICE), nên script vẫn chạy tiếp được.

---

## 4. Phần mở rộng (giảng viên chưa nói)

**(a) Có đối tượng phụ thuộc mà KHÔNG dùng CASCADE thì bị chặn**

```sql
ALTER TABLE account DROP COLUMN user_id;
-- ❌ ERROR: cannot drop column user_id of table account
--    because other objects depend on it
-- (vì FK của account_job đang trỏ tới account.user_id)

ALTER TABLE account DROP COLUMN user_id CASCADE;
-- ✅ Xóa cột, và XÓA LUÔN FK constraint ở bảng account_job
```

- Mặc định PostgreSQL dùng chế độ **`RESTRICT`**: thấy có thứ phụ thuộc thì **từ chối xóa**. Đây là cơ chế bảo vệ.
- `CASCADE` thì **xóa lan** sang tất cả những gì liên quan. ⚠️ **Rất nguy hiểm**: phải biết chắc nó sẽ xóa những gì rồi mới dùng.

**(b) DROP còn dùng để xóa CẢ BẢNG (chưa học)**

```sql
DROP TABLE new_info;                 -- xóa cả bảng: cấu trúc lẫn dữ liệu
DROP TABLE IF EXISTS new_info;       -- không báo lỗi nếu bảng không tồn tại
DROP TABLE job CASCADE;              -- xóa kèm các FK của bảng khác đang trỏ tới job
```

| Lệnh | Xóa gì |
| --- | --- |
| `DELETE FROM t` | Rows (giữ cột và bảng) |
| `ALTER TABLE t DROP COLUMN c` | **Một cột** (cùng dữ liệu của cột đó) |
| `TRUNCATE t` | Tất cả rows (giữ cột và bảng) |
| `DROP TABLE t` | **Cả bảng** |

**(c) Không có Undo**

- `DROP` xóa **vĩnh viễn**. Chỉ khôi phục được nếu có **backup** (ví dụ `pg_dump`), hoặc chạy trong transaction rồi `ROLLBACK` **(chưa học)**.

**(d) `IF EXISTS` và tính idempotent trong Data Engineering**

- Script chạy **nhiều lần vẫn ra cùng kết quả, không bị lỗi**: đây là tính **idempotent** (đã nhắc ở bài CREATE TABLE và INSERT).
- Hay gặp trong migration script, Docker init SQL, Airflow task:

```sql
DROP TABLE IF EXISTS staging_weather;
CREATE TABLE staging_weather (...);
```

- 👉 Trong Project 1, task nạp dữ liệu vào bảng staging thường theo mẫu **"drop rồi tạo lại"** như trên, hoặc dùng `TRUNCATE` rồi load lại.

> 💡 **Câu hỏi phỏng vấn:** "DELETE, TRUNCATE, DROP khác nhau thế nào?", "CASCADE và RESTRICT là gì?", "Tại sao script trong pipeline nên dùng `IF EXISTS` / `IF NOT EXISTS`?"

➡️ Lecture tiếp theo: CHECK constraint
