# LIMIT: giới hạn số hàng trả về

**Cú pháp:**

```sql
SELECT columns FROM table WHERE conditions ORDER BY column DESC LIMIT n;
```

- `LIMIT` nằm **cuối cùng** câu query và được **thực thi sau cùng**: lọc, sắp xếp xong rồi mới cắt lấy n hàng.
- Thứ tự logic: `FROM → WHERE → SELECT → ORDER BY → LIMIT`

**2 công dụng chính:**

**1. Xem nhanh cấu trúc bảng** (tên cột, kiểu dữ liệu, dữ liệu mẫu):

```sql
SELECT * FROM payment LIMIT 1;
```

**2. Top-N** (kết hợp với `ORDER BY`):

```sql
-- 5 giao dịch gần nhất có phát sinh tiền
SELECT * FROM payment
WHERE amount != 0
ORDER BY payment_date DESC
LIMIT 5;
```

- `ASC` cho ra các hàng cũ nhất hoặc nhỏ nhất.
- `DESC` cho ra các hàng mới nhất hoặc lớn nhất.

**Ghi chú:**

- `payment_date` có kiểu `timestamp without time zone`, định dạng `YYYY-MM-DD HH:MM:SS`. Đây là chuẩn **ISO**, không phải kiểu Mỹ như giảng viên nói.
- Dữ liệu `payment` trải từ **2007-02-14 đến 2007-05-14**.
