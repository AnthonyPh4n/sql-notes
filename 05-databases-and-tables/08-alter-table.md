# 📝 Lecture: ALTER TABLE

## 1. ALTER TABLE dùng để làm gì?

- **Thay đổi cấu trúc** của một bảng **đã tồn tại**, mà **không cần xóa đi tạo lại**.
- Làm được rất nhiều việc:
  - Thêm, xóa, đổi tên **cột**
  - Đổi **kiểu dữ liệu** của cột
  - Đặt hoặc bỏ **giá trị mặc định** (DEFAULT)
  - Thêm hoặc bỏ **constraint** (NOT NULL, CHECK…)
  - Đổi tên **bảng**

> 💡 Khác biệt với các bài trước: `INSERT` / `UPDATE` / `DELETE` thay đổi **dữ liệu (rows)**, còn `ALTER` thay đổi **cấu trúc (cột, constraint)**.

## 2. Cú pháp chung

```sql
ALTER TABLE table_name action;
```

| Mục đích | Cú pháp |
| --- | --- |
| Đổi tên bảng | `ALTER TABLE t RENAME TO new_name;` |
| Đổi tên cột | `ALTER TABLE t RENAME COLUMN old TO new;` |
| Thêm cột | `ALTER TABLE t ADD COLUMN col TYPE;` |
| Xóa cột | `ALTER TABLE t DROP COLUMN col;` |
| Đặt giá trị mặc định | `ALTER TABLE t ALTER COLUMN col SET DEFAULT value;` |
| Bỏ giá trị mặc định | `ALTER TABLE t ALTER COLUMN col DROP DEFAULT;` |
| Thêm NOT NULL | `ALTER TABLE t ALTER COLUMN col SET NOT NULL;` |
| Bỏ NOT NULL | `ALTER TABLE t ALTER COLUMN col DROP NOT NULL;` |
| Thêm constraint | `ALTER TABLE t ADD CONSTRAINT ten_constraint CHECK (...);` |

👉 Quy tắc nhớ: **`SET` là thêm, `DROP` là bỏ**.

## 3. Ví dụ trong bài

**Tạo bảng để thực hành:**

```sql
CREATE TABLE information (
    info_id SERIAL PRIMARY KEY,
    title   VARCHAR(500) NOT NULL,
    person  VARCHAR(50) NOT NULL UNIQUE
);
```

**(a) Đổi tên bảng**

```sql
ALTER TABLE information RENAME TO new_info;
SELECT * FROM information;   -- ❌ ERROR: relation "information" does not exist
SELECT * FROM new_info;      -- ✅ phải dùng tên mới
```

**(b) Đổi tên cột**

```sql
ALTER TABLE new_info RENAME COLUMN person TO people;
```

**(c) Bỏ constraint NOT NULL**

```sql
INSERT INTO new_info (title) VALUES ('some new title');
-- ❌ ERROR: null value in column "people" violates not-null constraint

ALTER TABLE new_info ALTER COLUMN people DROP NOT NULL;

INSERT INTO new_info (title) VALUES ('some new title');
-- ✅ Chạy được, people = NULL
```

- Thay đổi này áp dụng **vĩnh viễn** cho bảng, không chỉ cho một lần INSERT.

📖 Quên cú pháp thì tra docs: tìm **"PostgreSQL ALTER TABLE"**, phần **Synopsis** liệt kê đầy đủ mọi biến thể.

---

## 4. ⚠️ Đính chính: bỏ UNIQUE KHÔNG làm giống NOT NULL

Giảng viên nói `ALTER COLUMN ... DROP` dùng được cho **mọi loại constraint, kể cả UNIQUE**. Điều này **không chính xác**.

| Constraint | Cách bỏ |
| --- | --- |
| `NOT NULL` | `ALTER TABLE t ALTER COLUMN col DROP NOT NULL;` |
| `DEFAULT` | `ALTER TABLE t ALTER COLUMN col DROP DEFAULT;` |
| `UNIQUE`, `CHECK`, `PRIMARY KEY`, `FOREIGN KEY` | `ALTER TABLE t DROP CONSTRAINT ten_constraint;` |

```sql
ALTER TABLE new_info ALTER COLUMN people DROP UNIQUE;          -- ❌ lỗi cú pháp
ALTER TABLE new_info DROP CONSTRAINT information_person_key;   -- ✅
```

- `UNIQUE`, `CHECK`, PK, FK là các **constraint có tên riêng**, nên phải xóa **theo tên**.
- Tên constraint mà PostgreSQL tự đặt theo dạng `bang_cot_key` (UNIQUE), `bang_cot_fkey` (FK), `bang_pkey` (PK), `bang_cot_check` (CHECK).
- ⚠️ **Đổi tên bảng hoặc cột thì tên constraint KHÔNG tự đổi theo.** Vì vậy constraint vẫn tên là `information_person_key`.
- Xem tên constraint ở pgAdmin: **Table → Constraints**, hoặc dùng query `pg_constraint` (bài trước).

## 5. Phần mở rộng (giảng viên chưa nói)

**(a) Thêm cột NOT NULL vào bảng ĐÃ CÓ dữ liệu**

```sql
ALTER TABLE new_info ADD COLUMN status VARCHAR(20) NOT NULL;
-- ❌ ERROR: column "status" contains null values
-- Các row cũ chưa có giá trị cho cột mới

ALTER TABLE new_info ADD COLUMN status VARCHAR(20) NOT NULL DEFAULT 'active';
-- ✅ Các row cũ được tự điền 'active'
```

**(b) Thêm constraint khi dữ liệu cũ đang vi phạm**

```sql
ALTER TABLE new_info ALTER COLUMN people SET NOT NULL;
-- ❌ Lỗi, vì đã có row people = NULL (row 'some new title')
```

👉 Phải **dọn dữ liệu cũ trước** (dùng `UPDATE` hoặc `DELETE`), rồi mới thêm được constraint.

**(c) Đổi kiểu dữ liệu (chưa học)**

```sql
ALTER TABLE new_info ALTER COLUMN title TYPE TEXT;
ALTER TABLE t ALTER COLUMN price TYPE NUMERIC USING price::numeric;  -- đổi kiểu kèm cách chuyển đổi
```

**(d) Liên hệ với Data Engineering: schema evolution và migration**

- Ngoài thực tế, cấu trúc bảng **luôn thay đổi theo thời gian**: API trả về thêm trường mới, đổi tên trường…
- Thay đổi trên production phải được ghi thành **migration script** (Alembic, Flyway, Liquibase), có **version** và chạy qua **CI**, **không ai gõ `ALTER` bằng tay**.
- `ALTER` trên bảng lớn có thể **khóa bảng** (lock) trong lúc chạy và làm pipeline bị treo.
- 👉 Trong Project 1: nếu Open-Meteo thêm trường mới, bạn cần `ADD COLUMN` ở tầng raw và cập nhật dbt model. Đây là ví dụ thực tế của **schema evolution**.

> 💡 **Câu hỏi phỏng vấn:** "ALTER khác UPDATE thế nào?", "Thêm cột NOT NULL vào bảng đã có dữ liệu thì làm sao?", "Bỏ UNIQUE constraint như thế nào?", "Schema evolution là gì? Xử lý ra sao trong pipeline?"

➡️ Lecture tiếp theo: DROP
