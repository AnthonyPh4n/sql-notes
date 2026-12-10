# 📝 Lecture: Self-join

## 1. Self-join là gì?

- **Self-join** là khi **một bảng được JOIN với chính nó**.
- Dùng để **so sánh các giá trị giữa các rows trong cùng một bảng**.
- Hình dung như **JOIN hai bản copy của cùng một bảng**. Thực tế SQL không copy bảng, nhưng xử lý như thể có hai bản.
- Được xếp vào phần nâng cao vì việc dùng nó **phụ thuộc vào cấu trúc bảng và câu hỏi cần giải**, nên ít gặp hơn INNER JOIN thông thường.

## 2. Cú pháp

- **Không có keyword riêng** cho self-join. Cú pháp giống hệt JOIN bình thường, chỉ khác là cùng một bảng xuất hiện ở cả hai vế.
- ⚠️ **BẮT BUỘC dùng alias cho bảng**, nếu không SQL không phân biệt được bạn đang nói tới "bản copy" nào (lỗi *ambiguous*).

```sql
SELECT tableA.col, tableB.col
FROM table AS tableA
JOIN table AS tableB
ON tableA.some_col = tableB.other_col;
```

- `tableA` và `tableB` thực chất **là cùng một bảng**, chỉ khác alias.

## 3. Ví dụ: nhân viên và người nhận báo cáo

**Bảng `employees`**

| emp\_id | name | report\_id |
| --- | --- | --- |
| 1 | Andrew | 3 |
| 2 | Bob | 3 |
| 3 | Charlie | 4 |
| 4 | David | 1 |

- `report_id` là `emp_id` **của người nhận báo cáo**. Ví dụ: Andrew (1) gửi báo cáo cho người có ID 3, tức là Charlie.

**Muốn có kết quả:**

| name | rep |
| --- | --- |
| Andrew | Charlie |
| Bob | Charlie |
| Charlie | David |
| David | Andrew |

```sql
SELECT emp.name, report.name AS rep
FROM employees AS emp
JOIN employees AS report
ON emp.report_id = report.emp_id;
```

- `emp`: bản copy đóng vai **người gửi báo cáo**.
- `report`: bản copy đóng vai **người nhận báo cáo**.
- Điều kiện JOIN: `report_id` của người gửi **bằng** `emp_id` của người nhận.
- Dùng `AS rep` để kết quả không bị hai cột cùng tên `name`.

## 4. Ví dụ trên dvdrental: các cặp phim có cùng độ dài

Ví dụ phim "Chamber Italian" dài 117 phút. Có 4 phim khác cũng dài 117 phút: Affair Prejudice, Graffiti Love, Magic Mallrats, Resurrection Silverado.

```sql
SELECT f1.title, f2.title, f1.length
FROM film AS f1
INNER JOIN film AS f2
ON f1.film_id != f2.film_id
AND f1.length = f2.length;
```

**Tại sao lại là `!=` chứ không phải `=` cho `film_id`?**

- Nếu viết `f1.film_id = f2.film_id`, mỗi phim sẽ chỉ **ghép với chính nó** (Chamber Italian – Chamber Italian). Kết quả vô nghĩa.
- Viết `f1.film_id != f2.film_id` nghĩa là ghép với **phim khác**, miễn là **cùng độ dài** (`f1.length = f2.length`).

## 5. ⚠️ Bổ sung cho phỏng vấn

**(a) `!=` sinh ra cặp bị trùng theo cả hai chiều**

- Kết quả sẽ có cả (Chamber Italian, Graffiti Love) **và** (Graffiti Love, Chamber Italian).
- Muốn mỗi cặp chỉ xuất hiện **1 lần** thì dùng **`<`** thay cho `!=`:

```sql
ON f1.film_id < f2.film_id
AND f1.length = f2.length
```

**(b) Muốn giữ cả những người không có quản lý thì dùng LEFT JOIN**

- Với INNER JOIN, nhân viên có `report_id` là NULL (ví dụ CEO) sẽ **bị mất** khỏi kết quả.

```sql
SELECT emp.name, report.name AS rep
FROM employees AS emp
LEFT JOIN employees AS report
ON emp.report_id = report.emp_id;   -- CEO vẫn hiện, rep = NULL
```

**(c) Câu phỏng vấn kinh điển:** "Tìm những nhân viên có lương cao hơn quản lý của họ"

```sql
SELECT e.name
FROM employees AS e
JOIN employees AS m ON e.manager_id = m.emp_id
WHERE e.salary > m.salary;
```

**(d) Self-join hay dùng khi:**

- Dữ liệu dạng **cây hoặc phân cấp** (hierarchy): nhân viên và quản lý, danh mục cha và con.
- Tìm **cặp records** có chung đặc điểm: cùng độ dài, cùng thành phố, cùng ngày.
- So sánh một row với row khác trong cùng bảng, ví dụ so với ngày hôm trước. Sau này sẽ có **window function** `LAG()` làm việc này gọn hơn.

> 💡 **Câu hỏi phỏng vấn:** "Self-join là gì? Tại sao bắt buộc phải dùng alias?", "Tìm nhân viên lương cao hơn quản lý", "Làm sao để không bị cặp trùng (A,B) và (B,A)?"

➡️ Section tiếp theo
