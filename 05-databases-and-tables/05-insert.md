# 📝 Lecture: INSERT

## 1. INSERT dùng để làm gì?

- `INSERT` dùng để **thêm rows mới** vào bảng.

## 2. Cú pháp

**Cách 1: thêm giá trị trực tiếp**

```sql
INSERT INTO table_name (column1, column2, ...)
VALUES (value1, value2, ...);
```

**Cách 2: lấy dữ liệu từ bảng khác để thêm vào**

```sql
INSERT INTO table_name (column1, column2, ...)
SELECT column1, column2, ...
FROM another_table
WHERE condition;
```

## 3. ⚠️ Quy tắc phải nhớ

- Giá trị thêm vào **phải thỏa mọi constraint** của bảng:
  - Cột `NOT NULL` thì **bắt buộc phải có giá trị**.
  - Cột `UNIQUE` thì **không được trùng** với dữ liệu đã có.
  - Cột FK thì giá trị **phải tồn tại** ở bảng cha.
- Khi dùng cách 2 (INSERT … SELECT), các cột phải **khớp nhau về thứ tự và kiểu dữ liệu**.
- Cột **`SERIAL` không cần điền**, PostgreSQL tự sinh số tiếp theo.
- Cột **không có constraint** (như `last_login`) thì có thể bỏ qua, khi đó giá trị là **NULL**.

## 4. Ví dụ trên database `learning`

**(a) Thêm vào bảng `account`**

```sql
INSERT INTO account (username, password, email, created_on)
VALUES ('Jose', 'password', 'jose@mail.com', CURRENT_TIMESTAMP);
```

Kiểm tra lại: `SELECT * FROM account;`

| user\_id | username | password | email | created\_on | last\_login |
| --- | --- | --- | --- | --- | --- |
| 1 | Jose | password | [jose@mail.com](mailto:jose@mail.com) | 2026-12-05 21:48:… | NULL |

- `user_id = 1` **được tự sinh** nhờ SERIAL.
- `last_login` là **NULL**, vì không điền và cột không có `NOT NULL`.
- `CURRENT_TIMESTAMP`: thời điểm hiện tại, giống `NOW()` ở bài Timestamps. Đỡ phải tự gõ một chuỗi ngày giờ dài.

**(b) Thêm vào bảng `job`**

```sql
INSERT INTO job (job_name) VALUES ('Astronaut');
INSERT INTO job (job_name) VALUES ('President');
```

| job\_id | job\_name |
| --- | --- |
| 1 | Astronaut |
| 2 | President |

→ `job_id` **tự tăng** 1, 2…

**(c) Thêm vào bảng trung gian `account_job` (có FK)**

```sql
INSERT INTO account_job (user_id, job_id, hire_date)
VALUES (1, 1, CURRENT_TIMESTAMP);   -- Jose làm Astronaut
```

✅ Thành công, vì `user_id = 1` và `job_id = 1` **đều tồn tại**.

**(d) Thêm với FK không tồn tại thì bị chặn**

```sql
INSERT INTO account_job (user_id, job_id, hire_date)
VALUES (10, 10, CURRENT_TIMESTAMP);
-- ❌ ERROR: insert or update on table "account_job"
--    violates foreign key constraint "account_job_user_id_fkey"
```

👉 Đây là **lỗi đúng như mong muốn**: FK ngăn việc tạo liên kết tới user hoặc job **không có thật**.

---

## 5. Phần mở rộng (giảng viên chưa nói)

**(a) Thêm nhiều rows trong một câu lệnh**

```sql
INSERT INTO job (job_name)
VALUES ('Engineer'), ('Doctor'), ('Teacher');
```

- **Nhanh hơn nhiều** so với chạy 3 câu `INSERT` riêng lẻ. Dữ liệu lớn thì nên viết theo cách này.

**(b) Thứ tự giá trị phải khớp với thứ tự cột**

```sql
INSERT INTO account (username, email, ...)
VALUES ('jose@mail.com', 'Jose', ...);   -- ❌ chạy được nhưng dữ liệu bị đảo!
```

- Cả hai đều là chuỗi nên PostgreSQL **không báo lỗi**. Đây là loại lỗi nguy hiểm nhất: **sai mà im lặng**.

**(c) Luôn ghi rõ danh sách cột**

```sql
INSERT INTO job VALUES (3, 'Pilot');            -- ⚠️ không ghi tên cột
INSERT INTO job (job_name) VALUES ('Pilot');    -- ✅ nên viết thế này
```

- Không ghi tên cột thì phải điền **đủ tất cả các cột theo đúng thứ tự** khi tạo bảng. Nếu sau này bảng được thêm cột thì query sẽ bị lỗi.

**(d) Đừng tự điền giá trị cho cột SERIAL**

```sql
INSERT INTO job (job_id, job_name) VALUES (3, 'Pilot');   -- tự điền id = 3
INSERT INTO job (job_name) VALUES ('Chef');
-- ❌ Sequence vẫn đang ở số 3 → sinh ra id = 3 → lỗi trùng Primary Key!
```

- Nếu tự điền ID, sequence **không biết** điều đó, nên lần sau nó sinh ra số bị trùng.

**(e) String dùng nháy ĐƠN**

- `'Jose'` ✅
- `"Jose"` ❌: nháy kép là **tên cột**, nên sẽ bị lỗi `column "Jose" does not exist`.

**(f) Một số cú pháp hay dùng ngoài thực tế (chưa học)**

```sql
-- Trả lại ngay ID vừa được tạo
INSERT INTO job (job_name) VALUES ('Pilot') RETURNING job_id;

-- UPSERT: trùng thì bỏ qua (hoặc cập nhật) thay vì báo lỗi
INSERT INTO job (job_name) VALUES ('Pilot')
ON CONFLICT (job_name) DO NOTHING;
```

👉 `ON CONFLICT` **rất quan trọng trong Data Engineering**. Pipeline Airflow chạy lại nhiều lần (retry, backfill) thì **không được tạo dữ liệu trùng**. Đây chính là tính **idempotent**. Trong Project 1, khi load dữ liệu thời tiết theo giờ, bạn sẽ dùng `ON CONFLICT (station_id, observed_at) DO UPDATE ...`.

> 💡 **Câu hỏi phỏng vấn:** "Thêm 1 triệu rows thì nên làm thế nào cho nhanh?" (insert nhiều rows mỗi câu, hoặc dùng `COPY`), "Làm sao để chạy lại pipeline mà không bị trùng dữ liệu?" (`ON CONFLICT`, upsert, idempotent), "Vì sao không nên tự điền giá trị cho cột SERIAL?"

➡️ Lecture tiếp theo: UPDATE
