# 📝 Lecture: UNION

## 1. UNION là gì?

- `UNION` dùng để **kết hợp kết quả của 2 hoặc nhiều câu SELECT**.
- Hiểu đơn giản: **dán kết quả của query này chồng lên kết quả của query kia**.

## 2. UNION khác JOIN thế nào?

|  | JOIN | UNION |
| --- | --- | --- |
| Ghép theo chiều | **Ngang**: thêm cột | **Dọc**: thêm rows |
| Cần cột khớp (key) | ✅ Có, dùng `ON` | ❌ Không |
| Yêu cầu | Hai bảng có cột liên quan đến nhau | Các SELECT có **cấu trúc cột giống nhau** |

## 3. Cú pháp

```sql
SELECT column_name(s) FROM table1
UNION
SELECT column_name(s) FROM table2;
```

- Hai câu SELECT phải **logic** và **khớp nhau** để có thể xếp chồng lên nhau được.

## 4. Ví dụ: doanh số theo quý

**Sales2021\_Q1**

| name | amount |
| --- | --- |
| David | 100 |
| Claire | 50 |

**Sales2021\_Q2**

| name | amount |
| --- | --- |
| David | 200 |
| Claire | 100 |

```sql
SELECT * FROM Sales2021_Q1
UNION
SELECT * FROM Sales2021_Q2
ORDER BY name;
```

| name | amount |
| --- | --- |
| Claire | 50 |
| Claire | 100 |
| David | 100 |
| David | 200 |

- Dùng JOIN ở đây là **không hợp lý**, vì ta muốn **liệt kê tất cả các lần bán** trong nửa năm, chứ không phải ghép thông tin theo cột.
- Có thể nối **nhiều UNION liên tiếp**, ví dụ Q1 UNION Q2 UNION Q3 UNION Q4.
- Muốn sắp xếp thì đặt `ORDER BY` **ở cuối cùng**. Nó áp dụng cho **toàn bộ kết quả** sau khi đã gộp.

> Database dvdrental không có tình huống phù hợp để dùng UNION. Khóa học sẽ thực hành UNION sau, với một database khác.
