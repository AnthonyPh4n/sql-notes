# 📝 Lecture: INNER JOIN

## 1. JOIN là gì?

- **JOIN** dùng để **kết hợp nhiều tables** lại với nhau.
- Có nhiều loại JOIN vì cần quyết định **xử lý thế nào với những rows chỉ có ở một bảng**.

## 2. Ví dụ minh họa: hội nghị ngành cho thuê phim

Giả sử mọi tên đều unique (không ai trùng tên).

| Registrations (reg\_id, name) | Logins (log\_id, name) |
| --- | --- |
| 1 Andrew | 1 Xavier |
| 2 Bob | 2 Andrew |
| 3 Charlie | 3 Yolanda |
| 4 David | 4 Bob |

- **Andrew, Bob:** vừa đăng ký vừa đến → có ở **cả 2 bảng**.
- **Charlie, David:** đăng ký nhưng không đến → chỉ có ở Registrations.
- **Xavier, Yolanda:** quên đăng ký nhưng vẫn đến → chỉ có ở Logins.

> 💡 Mẹo nhớ: Registrations là **A, B, C, D**. Hai người "lạc loài" bên Logins là **X, Y**.

## 3. INNER JOIN trả về gì?

- Chỉ những rows **khớp ở CẢ HAI bảng**, tức là phần giao nhau của Venn diagram.
- Với ví dụ trên, kết quả là **Andrew và Bob**.

## 4. Cú pháp

```sql
SELECT *
FROM TableA
INNER JOIN TableB
ON TableA.col_match = TableB.col_match;
```

```sql
SELECT *
FROM Registrations
INNER JOIN Logins
ON Registrations.name = Logins.name;
```

| reg\_id | name | log\_id | name |
| --- | --- | --- | --- |
| 1 | Andrew | 2 | Andrew |
| 2 | Bob | 4 | Bob |

⚠️ Khi dùng `SELECT *`, cột `name` bị **lặp 2 lần**, vì cả 2 bảng đều có cột này.

## 5. Chọn cột cụ thể và xử lý cột trùng tên

```sql
SELECT reg_id, Logins.name, log_id
FROM Registrations
INNER JOIN Logins
ON Registrations.name = Logins.name;
```

- Cột **chỉ có ở 1 bảng** (như `reg_id`, `log_id`): không cần ghi tên bảng.
- Cột **có ở cả 2 bảng** (như `name`): **phải ghi rõ** `table.column`. Nếu không, PostgreSQL sẽ báo lỗi *ambiguous* vì không biết bạn muốn lấy cột của bảng nào.

## 6. INNER JOIN có tính đối xứng (symmetrical)

- Đổi thứ tự bảng (`FROM A JOIN B` ↔ `FROM B JOIN A`) hay đổi hai vế của `ON` thì **kết quả vẫn giống nhau**. Thứ tự rows hoặc cột có thể khác.
- ⚠️ Tính chất này **chỉ đúng với INNER JOIN**. LEFT/RIGHT JOIN thì thứ tự bảng có ảnh hưởng.

## 7. JOIN = INNER JOIN

- Trong PostgreSQL, viết `JOIN` không có chữ `INNER` thì mặc định là **INNER JOIN**.
- Giảng viên khuyên nên **viết đầy đủ `INNER JOIN`** để code rõ ràng hơn.

## 8. Thực hành trên dvdrental: `payment` + `customer`

Mục tiêu: lấy thông tin khách hàng (tên, email) gắn với từng payment.

```sql
SELECT *
FROM payment
INNER JOIN customer
ON payment.customer_id = customer.customer_id;
```

```sql
SELECT payment_id, payment.customer_id, first_name
FROM payment
INNER JOIN customer
ON payment.customer_id = customer.customer_id;
```

- `payment_id`: chỉ có ở bảng `payment`, nên không cần ghi tên bảng.
- `customer_id`: có ở **cả 2 bảng**, nên phải ghi `payment.customer_id`.
- `first_name`: chỉ có ở bảng `customer`. Viết `customer.first_name` cũng được nhưng không bắt buộc.

👉 Vì đây là INNER JOIN, **khách hàng chưa từng thanh toán sẽ không xuất hiện** trong kết quả.

## 9. Lưu ý về cột dùng để JOIN

- Hai cột trong `ON` **không bắt buộc cùng tên**. Ví dụ `customer_id` bên này và `c_id` bên kia vẫn được, miễn là chúng **cùng mang một ý nghĩa**.
- Database thiết kế tốt thường đặt tên giống nhau, nhưng bạn vẫn nên **tự kiểm tra lại**.

## 10. Bổ sung cho phỏng vấn

- **Venn diagram dễ gây hiểu lầm:** nếu cột join có **giá trị lặp lại**, INNER JOIN có thể sinh ra **nhiều rows hơn** cả hai bảng ban đầu. Ví dụ: 1 customer có 30 payments thì sẽ ra 30 rows, thông tin customer lặp lại 30 lần.
- Trong thực tế, nên dùng **table alias** cho gọn:

```sql
SELECT p.payment_id, p.customer_id, c.first_name
FROM payment AS p
INNER JOIN customer AS c
ON p.customer_id = c.customer_id;
```

> 💡 **Câu hỏi phỏng vấn:** "INNER JOIN trả về gì? Đổi thứ tự bảng có ảnh hưởng không? Vì sao kết quả JOIN có thể nhiều rows hơn bảng gốc?"

➡️ Lecture tiếp theo: FULL OUTER JOIN
