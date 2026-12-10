# 📝 Lecture: CHECK Constraint

## 1. CHECK là gì?

- `CHECK` cho phép tạo **điều kiện tùy chỉnh** mà mọi giá trị trong cột **phải thỏa** thì mới được ghi vào bảng.
- Mỗi lần `INSERT` hoặc `UPDATE`, PostgreSQL kiểm tra điều kiện:
  - **Đúng** thì cho ghi.
  - **Sai** thì báo lỗi, **không ghi**.
- Điều kiện viết **giống hệt điều kiện trong `WHERE`**: `>`, `<`, `=`, `BETWEEN`, `IN`, `AND`, `OR`…

## 2. Ví dụ trên slide (phần đầu bị thiếu trong transcript)

```sql
CREATE TABLE example (
    ex_id      SERIAL PRIMARY KEY,
    age        SMALLINT CHECK (age > 21),
    parent_age SMALLINT CHECK (parent_age > age)
);
```

- `age > 21`: không nhận người **từ 21 tuổi trở xuống**.
- `parent_age > age`: tuổi bố mẹ **phải lớn hơn** tuổi của chính người đó.
- 👉 CHECK có thể **so với một hằng số** (21) **hoặc so với một cột khác** (`age`).

## 3. Ví dụ trong pgAdmin: bảng `employees`

```sql
CREATE TABLE employees (
    emp_id     SERIAL PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name  VARCHAR(50) NOT NULL,
    birthdate  DATE CHECK (birthdate > '1900-01-01'),
    hire_date  DATE CHECK (hire_date > birthdate),
    salary     INTEGER CHECK (salary > 0)
);
```

| Cột | CHECK | Loại so sánh |
| --- | --- | --- |
| `birthdate` | Sinh sau ngày 01/01/1900 | So với **một ngày cố định** |
| `hire_date` | Ngày vào làm phải **sau ngày sinh** | So với **một cột khác** |
| `salary` | Lương phải **lớn hơn 0** | So với **một số** |

## 4. Thử INSERT để thấy CHECK hoạt động

```sql
INSERT INTO employees (first_name, last_name, birthdate, hire_date, salary)
VALUES ('Jose', 'Portilla', '1899-11-03', '2010-01-01', 100);
-- ❌ ERROR: new row for relation "employees" violates check constraint
--    "employees_birthdate_check"
-- (sinh năm 1899, trước 1900)
```

Sửa năm sinh thành `'1990-11-03'` thì ✅ thành công.

```sql
INSERT INTO employees (first_name, last_name, birthdate, hire_date, salary)
VALUES ('Sammy', 'Smith', '1990-11-03', '2010-01-01', -100);
-- ❌ ERROR: ... violates check constraint "employees_salary_check"
-- (lương âm)
```

Bỏ dấu `-` thì ✅ thành công.

👉 Thông báo lỗi **ghi rõ tên constraint bị vi phạm** (`employees_birthdate_check`, `employees_salary_check`), nên biết ngay cột nào sai.

## 5. SERIAL vẫn tăng số khi INSERT bị lỗi

```sql
SELECT * FROM employees;
```

| emp\_id | first\_name | … |
| --- | --- | --- |
| **2** | Jose | … |
| **4** | Sammy | … |

- Lần insert **thứ 1 lỗi** (năm 1899) → **tiêu mất số 1**. Lần 2 thành công → Jose = **2**.
- Lần **thứ 3 lỗi** (lương âm) → **tiêu mất số 3**. Lần 4 thành công → Sammy = **4**.
- 👉 Sequence **không lấy lại số đã cấp**, kể cả khi INSERT thất bại. Vì vậy **không bao giờ dùng PK để đếm số row** (đã nhắc ở bài CREATE TABLE).

---

## 6. Phần mở rộng (giảng viên chưa nói)

**(a) ⚠️ CHECK cho phép NULL đi qua**

```sql
INSERT INTO employees (first_name, last_name, salary)
VALUES ('Ann', 'Lee', 500);
-- ✅ Vẫn thành công dù birthdate và hire_date đều là NULL!
```

- `NULL > '1900-01-01'` cho ra **"không biết"** chứ không phải **sai**, nên CHECK **cho qua**.
- Muốn bắt buộc phải có giá trị thì **kết hợp với NOT NULL**:

```sql
birthdate DATE NOT NULL CHECK (birthdate > '1900-01-01')
```

**(b) CHECK so sánh nhiều cột nên viết thành table constraint**

```sql
CREATE TABLE employees (
    ...
    birthdate DATE,
    hire_date DATE,
    CHECK (hire_date > birthdate)          -- table constraint, đặt ở cuối
);
```

- Theo chuẩn SQL, **column constraint chỉ nên tham chiếu tới chính cột đó**. CHECK nào liên quan tới **nhiều cột** thì nên viết thành **table constraint**.
- PostgreSQL vẫn chấp nhận cách viết trong bài, nhưng cách trên **rõ ràng hơn và chạy được ở nhiều database**.

**(c) Tự đặt tên cho constraint**

```sql
salary INTEGER CONSTRAINT salary_must_be_positive CHECK (salary > 0)
```

- Thông báo lỗi sẽ hiện tên **dễ hiểu hơn**, và sau này **xóa constraint theo tên** cũng dễ hơn (bài ALTER: `DROP CONSTRAINT salary_must_be_positive`).

**(d) Thêm CHECK vào bảng đã có dữ liệu**

```sql
ALTER TABLE employees ADD CONSTRAINT salary_max CHECK (salary < 1000000);
```

- Nếu dữ liệu cũ **đang vi phạm** điều kiện thì sẽ **báo lỗi**. Phải dọn dữ liệu cũ trước (giống bài ALTER).

**(e) Các mẫu CHECK hay dùng**

```sql
rating   INTEGER CHECK (rating BETWEEN 1 AND 5)
status   VARCHAR(20) CHECK (status IN ('active', 'inactive', 'banned'))
email    VARCHAR(250) CHECK (email LIKE '%@%')
discount NUMERIC CHECK (discount >= 0 AND discount <= 1)
```

**(f) Liên hệ với Data Engineering**

- CHECK là **data quality ở tầng database**: chặn dữ liệu sai **ngay từ lúc ghi vào**.
- Trong dbt, việc tương tự được làm bằng test **sau khi load**: `accepted_values`, `dbt_utils.accepted_range`, `dbt_utils.expression_is_true`.
- 👉 Trong Project 1: `pm25 >= 0`, `humidity BETWEEN 0 AND 100`, `temperature_c BETWEEN -50 AND 60`. API trả về giá trị vô lý (ví dụ `-999` cho dữ liệu bị thiếu) thì phải bắt được.

> 💡 **Câu hỏi phỏng vấn:** "CHECK có chặn được NULL không?", "CHECK nhiều cột nên đặt ở đâu?", "Tại sao ID bị nhảy số khi INSERT thất bại?", "Validate dữ liệu ở tầng database và ở tầng pipeline khác nhau thế nào?"

➡️ Section tiếp theo: Conditional Expressions and Procedures (CASE, COALESCE, CAST…)
