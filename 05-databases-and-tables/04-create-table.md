# 📝 Lecture: CREATE TABLE

## 1. Cú pháp đầy đủ

```sql
CREATE TABLE table_name (
    column_name TYPE column_constraint,
    column_name TYPE column_constraint,
    table_constraint table_constraint
) INHERITS existing_table_name;
```

- Khóa học hiện chỉ dùng **cú pháp đơn giản**: tên bảng + danh sách cột. `table_constraint` và `INHERITS` sẽ học sau.

**Cú pháp đơn giản hay dùng:**

```sql
CREATE TABLE players (
    player_id SERIAL PRIMARY KEY,
    age SMALLINT NOT NULL
);
```

Mỗi cột gồm **3 phần**: `tên_cột` + `KIỂU_DỮ_LIỆU` + `CONSTRAINT` (constraint thì không bắt buộc).

## 2. ⚠️ Lỗi dấu phẩy: lỗi beginner hay gặp nhất

- Các cột **ngăn cách nhau bằng dấu phẩy**.
- Cột **cuối cùng KHÔNG có dấu phẩy**.

```sql
CREATE TABLE t (
    a INTEGER,
    b INTEGER,      -- ❌ dấu phẩy thừa ở cột cuối
);
-- ERROR: syntax error at or near ")"

CREATE TABLE t (
    a INTEGER       -- ❌ thiếu dấu phẩy
    b INTEGER
);
-- ERROR: syntax error at or near "b"
```

👉 Gặp lỗi `syntax error at or near ...`, hãy **kiểm tra dấu phẩy ở dòng ngay phía trên** chỗ báo lỗi.

## 3. SERIAL: tự động sinh ID cho Primary Key

- `SERIAL` tạo ra một **sequence**, tức là một bộ đếm tự tăng 1, 2, 3…, và **tự điền giá trị cho cột** mỗi khi thêm row mới.
- 👉 Khi `INSERT`, **không cần tự điền ID**. PostgreSQL tự làm.
- **Xóa row thì ID KHÔNG bị đánh số lại:**
  - Có 1, 2, 3, 4, 5, 6, 7 → xóa row 4 → còn **1, 2, 3, 5, 6, 7**.
  - Khoảng trống đó cho biết **đã từng có row 4 bị xóa**.

| Kiểu | Dung lượng | Phạm vi |
| --- | --- | --- |
| `SMALLSERIAL` | 2 bytes | 1 đến 32,767 |
| `SERIAL` | 4 bytes | 1 đến khoảng 2.1 tỷ |
| `BIGSERIAL` | 8 bytes | 1 đến khoảng 9.2 × 10¹⁸ |

## 4. Ví dụ 1: bảng `account`

```sql
CREATE TABLE account (
    user_id    SERIAL PRIMARY KEY,
    username   VARCHAR(50) UNIQUE NOT NULL,
    password   VARCHAR(50) NOT NULL,
    email      VARCHAR(250) UNIQUE NOT NULL,
    created_on TIMESTAMP NOT NULL,
    last_login TIMESTAMP
);
```

| Cột | Lý do chọn constraint |
| --- | --- |
| `user_id` | `SERIAL PRIMARY KEY`: ID tự sinh, duy nhất |
| `username` | `UNIQUE NOT NULL`: bắt buộc có, không trùng với người khác |
| `password` | `NOT NULL`: bắt buộc có, nhưng **được trùng** với người khác |
| `email` | `UNIQUE NOT NULL`, giới hạn 250 ký tự vì email có thể dài |
| `created_on` | `NOT NULL`: lúc tạo tài khoản luôn có thời điểm tạo |
| `last_login` | **Không có NOT NULL**: tài khoản vừa tạo thì **chưa đăng nhập lần nào**, nên giá trị là NULL |

> 💡 Chọn constraint **tùy vào tình huống kinh doanh**, không có công thức chung. Với mỗi cột, hãy tự hỏi: "Có bắt buộc phải có không? Có được trùng không?"

## 5. Ví dụ 2: bảng `job` và bảng trung gian `account_job` (có Foreign Key)

```sql
CREATE TABLE job (
    job_id   SERIAL PRIMARY KEY,
    job_name VARCHAR(200) UNIQUE NOT NULL
);

CREATE TABLE account_job (
    user_id   INTEGER REFERENCES account(user_id),
    job_id    INTEGER REFERENCES job(job_id),
    hire_date TIMESTAMP
);
```

**Cú pháp Foreign Key:**

```sql
ten_cot INTEGER REFERENCES bang_cha(cot_pk)
```

⚠️ **Cột FK dùng `INTEGER`, KHÔNG dùng `SERIAL`:**

- `SERIAL` chỉ dùng cho **PK của chính bảng đó**, vì nó tự sinh số mới.
- Cột FK chỉ **lưu lại số đã có sẵn** ở bảng cha, nên dùng `INTEGER` (`SERIAL` thực chất cũng chỉ là integer).

## 6. Thao tác trong pgAdmin

1. **Tạo database riêng** để không làm hỏng dvdrental: Databases → chuột phải → **Create → Database** → đặt tên `learning` → Save.
2. Đóng Query Tool đang mở trên dvdrental (chuột phải vào tab → **Remove Panel**).
3. Chuột phải vào `learning` → **Query Tool**. **Kiểm tra tên database trên tab** trước khi chạy.
4. Chạy `CREATE TABLE` → kết quả: `CREATE TABLE. Query returned successfully`. Data Output sẽ trống vì đây không phải query lấy dữ liệu.
5. **Refresh** (chuột phải Tables → Refresh) thì mới thấy bảng mới.
6. Xem constraint: **learning → Schemas → public → Tables → account → Constraints**.

⚠️ **Chỉ chạy được 1 lần.** Chạy lại sẽ báo lỗi `relation "account" already exists`. Đây là cơ chế bảo vệ, để không vô tình ghi đè lên bảng đang có.

---

## 7. Phần mở rộng (giảng viên chưa nói)

### (a) Bảng `account_job` trong bài thiếu Primary Key

Trong bài, `account_job` **không có PK**, nên có thể thêm trùng lặp cùng một người với cùng một job nhiều lần. Cách đúng là dùng **composite PK** (table constraint):

```sql
CREATE TABLE account_job (
    user_id   INTEGER REFERENCES account(user_id),
    job_id    INTEGER REFERENCES job(job_id),
    hire_date TIMESTAMP,
    PRIMARY KEY (user_id, job_id)          -- table constraint
);
```

Đây chính là cấu trúc của bảng `film_actor` trong dvdrental.

### (b) Thứ tự tạo bảng: bảng cha trước, bảng con sau

- Phải tạo `account` và `job` **trước** `account_job`, vì FK phải trỏ tới một bảng **đã tồn tại**.
- Tạo sai thứ tự sẽ báo lỗi: `relation "account" does not exist`.

### (c) ID trong SERIAL có thể bị "nhảy số" vì nhiều lý do

- Không chỉ khi xóa row: **`INSERT` bị lỗi** (ví dụ vi phạm UNIQUE) **cũng tiêu mất 1 số**.
- 👉 **Đừng bao giờ dùng PK để đếm số row**, hay mặc định ID liên tục không có khoảng trống. Muốn đếm thì dùng `COUNT(*)`.

### (d) Cách viết mới thay cho SERIAL (chưa học)

```sql
user_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY
```

- Đây là **chuẩn SQL**, chạy được trên nhiều database. Từ PostgreSQL 10 trở đi được khuyên dùng thay cho `SERIAL`.

### (e) Các lệnh đi kèm hay gặp (chưa học)

```sql
CREATE TABLE IF NOT EXISTS account (...);  -- bảng có rồi thì bỏ qua, không báo lỗi
DROP TABLE IF EXISTS account;              -- xóa bảng (mất hết dữ liệu!)
```

- Hay dùng trong **script tự động**: Docker init script, Airflow, CI/CD. Script chạy lại nhiều lần mà không bị lỗi gọi là **idempotent**, một khái niệm rất quan trọng trong Data Engineering.

### (f) Lưu mật khẩu (thực tế)

Bài chỉ minh họa cú pháp. Ngoài thực tế **không bao giờ lưu mật khẩu dạng chữ thường (plain text)**, mà phải lưu **hash** (bcrypt, argon2). Vì hash dài nên cột cũng phải dài hơn 50 ký tự, thường dùng `TEXT`.

---

## 8. 🎯 CREATE TABLE trên LeetCode: dùng thế nào?

Bài SQL trên LeetCode **hiếm khi bắt bạn viết `CREATE TABLE`**, nhưng **luôn cho sẵn schema**, và bạn **phải đọc hiểu được** nó.

**Mỗi bài LeetCode có 2 phần:**

**① Nút "SQL Schema"** (cạnh đề bài): chứa câu lệnh tạo bảng.

```sql
Create table If Not Exists Employee (id int, salary int);
Truncate table Employee;
insert into Employee (id, salary) values ('1', '100');
```

**② Mô tả bảng trong đề**

```txt
Table: Employee
+-------------+------+
| Column Name | Type |
+-------------+------+
| id          | int  |
| salary      | int  |
+-------------+------+
id is the primary key (column with unique values) for this table.
```

**Đọc schema để biết những gì?**

| Thông tin trong đề | Suy ra khi viết query |
| --- | --- |
| "**id is the primary key**" | `id` không trùng, nên **không cần `DISTINCT`** khi đếm theo `id` |
| Không nói cột nào là PK, hoặc ghi "**may contain duplicate rows**" | Có thể có row trùng, nên **cân nhắc `DISTINCT`** |
| "**X is a foreign key to table Y**" | Đây là **cột để JOIN** |
| "**(a, b) is the primary key**" | Tổ hợp (a, b) không trùng, nhưng **từng cột riêng thì có thể trùng** |
| Cột có thể **NULL** | Cẩn thận với `=`, `NOT IN`, `COUNT(col)` |
| Kiểu `date` hay `varchar` | Có cần ép kiểu hoặc dùng hàm ngày giờ không |

**Ví dụ:** bài *"Second Highest Salary"* cho biết `id` là PK, **nhưng `salary` thì có thể trùng**. Vì vậy phải dùng `DISTINCT salary` thì mới lấy đúng mức lương cao **thứ hai**. Nhiều người bị sai chính ở chỗ này.

**Trên một số nền tảng khác** (như bài `CREATE TABLE videos` hôm trước bạn làm), đề bài **sẽ bắt bạn viết `CREATE TABLE`**. Khi đó:

- Đọc kỹ yêu cầu về **tên bảng, tên cột, kiểu dữ liệu** (chỉ cần sai một chữ là bị chấm sai).
- Đề không yêu cầu constraint thì **không cần thêm**.

## 9. ✅ Bài tập tự luyện

Viết `CREATE TABLE` cho hệ thống đăng ký môn học:

- `sinh_vien`: mssv (PK, tự tăng), họ tên (bắt buộc), email (không trùng, bắt buộc), ngày sinh.
- `mon_hoc`: mã môn (PK, tự tăng), tên môn (không trùng, bắt buộc), số tín chỉ (bắt buộc, từ 1 đến 4).
- `dang_ky`: mssv (FK), mã môn (FK), ngày đăng ký, điểm. **Một sinh viên không được đăng ký trùng một môn.**

Gợi ý: "từ 1 đến 4" thì dùng `CHECK`, còn "không được đăng ký trùng" thì dùng composite PK.

> 💡 **Câu hỏi phỏng vấn:** "SERIAL là gì? Vì sao ID bị nhảy số?", "Tại sao cột FK dùng INTEGER chứ không dùng SERIAL?", "Bảng trung gian nên đặt PK thế nào?", "Thế nào là idempotent khi chạy script tạo bảng?"

➡️ Lecture tiếp theo: INSERT
