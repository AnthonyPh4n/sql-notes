# 📝 Lecture: GROUP BY

## GROUP BY (phần 1): lý thuyết

**GROUP BY** dùng để tính aggregate **theo từng category** (nhóm).

### Cách hoạt động

```txt
category | value            category | SUM | AVG | COUNT
A        | 10               A        | 15  | 7.5 | 2
A        | 5        →       B        | 6   | 3   | 2
B        | 2                C        | 18  | 9   | 2
B        | 4
C        | 12
C        | 6
```

1. Chọn một **cột category** để chia nhóm.
2. **Tách bảng** theo từng giá trị của cột đó (nhóm A, nhóm B, nhóm C).
3. Áp dụng aggregate function cho **từng nhóm**, mỗi nhóm cho ra **1 hàng** kết quả.

**Category không nhất thiết là chữ.** Cột số cũng có thể coi là category, ví dụ `rental_rate` chỉ có 3 giá trị 0.99, 2.99, 4.99, hoặc hạng vé 1, 2, 3.

### Cú pháp

```sql
SELECT category_col, AGG(data_col)
FROM table
WHERE conditions          -- (tuỳ chọn) lọc hàng TRƯỚC khi gom nhóm
GROUP BY category_col
ORDER BY AGG(data_col) DESC
LIMIT 5;
```

`GROUP BY` đứng **ngay sau `FROM`**, hoặc **ngay sau `WHERE`** nếu có WHERE.

### ⭐ Quy tắc quan trọng nhất

> Mỗi cột trong `SELECT` phải **hoặc** nằm trong `GROUP BY`, **hoặc** được bọc trong một aggregate function.

```sql
SELECT company, division, SUM(sales)
FROM finance_table
WHERE division IN ('marketing', 'transport')
GROUP BY company, division;
```

- `company` và `division` không có aggregate, nên **phải** có trong `GROUP BY`.
- `sales` đã được bọc trong `SUM`, nên **không** cần đưa vào `GROUP BY`.
- Kết quả: tổng doanh số theo từng division của từng company.
- `GROUP BY` nhiều cột tạo nhóm theo **tổ hợp** các giá trị, giống cách `ORDER BY` nhiều cột.

### `WHERE` không được dùng kết quả aggregate

```sql
WHERE SUM(sales) > 1000   -- SAI → để lọc theo aggregate phải dùng HAVING (bài sau)
```

### Sắp xếp theo kết quả aggregate

```sql
SELECT company, SUM(sales)
FROM finance_table
GROUP BY company
ORDER BY SUM(sales) DESC
LIMIT 5;                  -- top 5 công ty có doanh số cao nhất
```

## GROUP BY (phần 2): thực hành trên bảng `payment`

**Cột dạng số vẫn có thể là category.** `customer_id` và `staff_id` là số, nhưng thực chất chúng giống "tên" của khách và nhân viên, nên coi là category được.

### 1. GROUP BY đơn giản nhất (tương đương DISTINCT)

```sql
SELECT customer_id
FROM payment
GROUP BY customer_id
ORDER BY customer_id;
```

Câu này cho cùng kết quả với `SELECT DISTINCT customer_id`. Cách viết này ít dùng trong thực tế.

### 2. GROUP BY kết hợp aggregate (cách dùng phổ biến)

```sql
-- Khách nào chi nhiều tiền nhất?SELECT customer_id, SUM(amount)
FROM payment
GROUP BY customer_id
ORDER BY SUM(amount) DESC;
-- Khách nào có nhiều giao dịch nhất?SELECT customer_id, COUNT(amount)
FROM payment
GROUP BY customer_id
ORDER BY COUNT(amount) DESC;      -- customer 148: 45 giao dịch
```

- `SUM` trả lời câu hỏi **tổng số tiền**.
- `COUNT` trả lời câu hỏi **số lần giao dịch**.
- **Mẹo đọc query:** đọc GROUP BY thành chữ **"per"** (theo từng). Ví dụ: "tổng amount **per** customer\_id".

### 3. GROUP BY nhiều cột

```sql
SELECT staff_id, customer_id, SUM(amount)
FROM payment
GROUP BY staff_id, customer_id
ORDER BY customer_id;
```

- Mỗi tổ hợp (nhân viên, khách) là một nhóm. Kết quả là tổng tiền **per staff per customer**.
- Ví dụ: customer 1 chi 60.85 với staff 1 và 53.85 với staff 2.
- Thứ tự các cột trong `SELECT` chỉ ảnh hưởng cách hiển thị. Thông thường nên viết `SELECT` theo cùng thứ tự với `GROUP BY`.
- `ORDER BY` chọn theo câu hỏi bạn cần trả lời: theo customer, theo staff, hay theo tổng tiền.

### 4. GROUP BY theo ngày (cột timestamp)

```sql
SELECT DATE(payment_date), SUM(amount)
FROM payment
GROUP BY DATE(payment_date)
ORDER BY SUM(amount) DESC;        -- ngày có doanh thu cao nhất
```

- `payment_date` có giờ, phút, giây. Nếu GROUP BY trực tiếp thì gần như **mỗi giao dịch thành một nhóm riêng**, kết quả vô nghĩa.
- `DATE()` cắt bỏ phần giờ, chỉ giữ `YYYY-MM-DD`, nên GROUP BY sẽ ra kết quả theo từng ngày.
