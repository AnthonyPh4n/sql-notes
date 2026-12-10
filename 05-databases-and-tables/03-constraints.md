# 📝 Lecture: Constraints

## 1. Constraint là gì?

- **Constraints** là các **quy tắc áp lên cột** (hoặc lên cả bảng) để **ngăn dữ liệu không hợp lệ** được đưa vào database.
- Mục đích: đảm bảo dữ liệu **chính xác** và **đáng tin cậy**.
- Đây là phần lý thuyết cuối cùng trước khi bắt đầu viết `CREATE TABLE`.

## 2. Hai nhóm constraint

| Nhóm | Áp dụng lên | Ví dụ |
| --- | --- | --- |
| **Column constraint** | **Một cột** | `email` không được NULL |
| **Table constraint** | **Nhiều cột / cả bảng** | Cặp `(actor_id, film_id)` không được trùng |

## 3. Column constraints

| Constraint | Ý nghĩa | Ví dụ dùng |
| --- | --- | --- |
| `NOT NULL` | Cột **không được để trống** | `email` của khách hàng: bắt buộc phải có |
| `UNIQUE` | Mọi giá trị trong cột **phải khác nhau** | `customer_id`, `email`. Không dùng cho `first_name` vì nhiều người trùng tên |
| `PRIMARY KEY` | Xác định duy nhất mỗi row | `customer_id` |
| `FOREIGN KEY` | Giá trị phải **tồn tại trong cột của bảng khác** | `payment.customer_id` → `customer.customer_id` |
| `CHECK` | Giá trị phải **thỏa một điều kiện** | Giá phải lớn hơn 0, tuổi phải từ 18 trở lên |
| `EXCLUSION` | So sánh **2 row bất kỳ** theo một toán tử, thì **không được có cặp nào cho kết quả đúng hết** | Hiếm dùng, chưa cần hiểu sâu |

> Giảng viên nói: **chưa cần hiểu kỹ CHECK và EXCLUSION**. Bài sau viết code sẽ dễ hiểu hơn.

## 4. Table constraints

| Constraint | Ý nghĩa |
| --- | --- |
| `CHECK (dieu_kien)` | Kiểm tra điều kiện khi **thêm hoặc sửa** dữ liệu trên cả bảng |
| `REFERENCES` | Giá trị trong cột **phải tồn tại** ở một cột của bảng khác (chính là FK) |
| `UNIQUE (col1, col2, ...)` | **Tổ hợp** các cột phải không trùng nhau (từng cột riêng lẻ thì được trùng) |
| `PRIMARY KEY (col1, col2, ...)` | PK gồm **nhiều cột** (composite primary key) |

**Ví dụ `UNIQUE (col1, col2)`** với `UNIQUE (actor_id, film_id)`:

| actor\_id | film\_id |  |
| --- | --- | --- |
| 1 | 10 | ✅ |
| 1 | 20 | ✅ actor 1 trùng nhưng film khác |
| 2 | 10 | ✅ film 10 trùng nhưng actor khác |
| 1 | 10 | ❌ **trùng cả cặp** |

## 5. Hình dung cú pháp (sẽ học kỹ ở bài sau)

```sql
CREATE TABLE account (
    user_id    SERIAL PRIMARY KEY,               -- PK
    username   VARCHAR(50) UNIQUE NOT NULL,      -- không trùng, không trống
    email      VARCHAR(250) UNIQUE NOT NULL,
    age        INTEGER CHECK (age >= 18),        -- column CHECK
    created_on TIMESTAMP NOT NULL
);
```

## 6. Bổ sung cho phỏng vấn và Data Engineering

**(a) PRIMARY KEY = UNIQUE + NOT NULL**, và **mỗi bảng chỉ có 1 PK** (PK đó có thể gồm nhiều cột). Còn `UNIQUE` thì một bảng có thể có **nhiều**.

**(b) Bẫy: `UNIQUE` vẫn cho phép NHIỀU giá trị NULL**

- Trong PostgreSQL, NULL được coi là "không biết", nên hai giá trị NULL **không bị tính là trùng nhau**.
- Muốn bắt buộc phải có giá trị thì phải dùng **`UNIQUE NOT NULL`**.

**(c) `DEFAULT`** (chưa học): đặt giá trị mặc định khi không nhập giá trị cho cột.

```sql
created_on TIMESTAMPTZ DEFAULT NOW()
```

**(d) EXCLUSION có ví dụ thực tế ngay trong pgexercises:** bảng `cd.bookings` (đặt sân). Một sân **không được có 2 booking trùng giờ với nhau**. Đây là việc mà `UNIQUE` không làm được (vì giờ chỉ **chồng lấn** chứ không trùng hẳn), nên cần dùng EXCLUSION.

**(e) Constraint và dbt test**

| Trong database (constraint) | Trong dbt (test) |
| --- | --- |
| `NOT NULL` | `not_null` |
| `UNIQUE` | `unique` |
| `FOREIGN KEY` | `relationships` |
| `CHECK (...)` | `accepted_values`, `dbt_utils.expression_is_true` |

- **Constraint chặn dữ liệu xấu NGAY LÚC ghi** vào database. **dbt test phát hiện dữ liệu xấu SAU KHI đã load**.
- Trong data warehouse thường không enforce constraint, nên dbt test là lớp bảo vệ chính.
- 👉 Áp dụng cho Project 1: thêm `CHECK (pm25 >= 0)` hoặc test `not_null` cho `observed_at` để bắt dữ liệu lỗi từ API.

> 💡 **Câu hỏi phỏng vấn:** "PRIMARY KEY khác UNIQUE thế nào?", "UNIQUE có cho phép NULL không?", "Constraint khác data quality test như thế nào? Khi nào dùng cái nào?"

➡️ Lecture tiếp theo: CREATE TABLE
