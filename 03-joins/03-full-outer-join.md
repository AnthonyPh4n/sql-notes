# 📝 Lecture: OUTER JOINs: FULL OUTER JOIN

## 1. OUTER JOIN là gì?

- **OUTER JOIN** quyết định cách xử lý những **rows chỉ có ở một trong hai bảng**.
- Khác với **INNER JOIN**, vốn chỉ lấy rows có ở **cả hai bảng**.
- Thứ tự sẽ học trong series này:
  1. **FULL OUTER JOIN**: dễ nhất.
  2. **LEFT OUTER JOIN**: khó nhất với beginner.
  3. **RIGHT OUTER JOIN**: chỉ là LEFT JOIN đảo ngược.
- Mỗi loại sẽ học thêm cách kết hợp với **WHERE** để lọc tiếp kết quả.

## 2. Nhắc lại ví dụ

| Registrations (reg\_id, name) | Logins (log\_id, name) |
| --- | --- |
| 1 Andrew | 1 Xavier |
| 2 Bob | 2 Andrew |
| 3 Charlie | 3 Yolanda |
| 4 David | 4 Bob |

- Có ở cả 2 bảng: **Andrew, Bob**
- Chỉ có ở Registrations: **Charlie, David**
- Chỉ có ở Logins: **Xavier, Yolanda**

## 3. FULL OUTER JOIN: lấy TẤT CẢ

- Lấy **mọi rows từ cả hai bảng**, dù khớp hay không khớp.
- Chỗ nào không có dữ liệu tương ứng thì SQL tự điền **NULL**.

```sql
SELECT *
FROM Registrations
FULL OUTER JOIN Logins
ON Registrations.name = Logins.name;
```

| reg\_id | name | log\_id | name |
| --- | --- | --- | --- |
| 1 | Andrew | 2 | Andrew |
| 2 | Bob | 4 | Bob |
| 3 | Charlie | null | null |
| 4 | David | null | null |
| null | null | 1 | Xavier |
| null | null | 3 | Yolanda |

- **Đối xứng (symmetrical):** đổi thứ tự bảng thì kết quả vẫn giống nhau.

## 4. FULL OUTER JOIN + WHERE: ngược lại với INNER JOIN

Mục đích: chỉ lấy những rows **chỉ có ở MỘT bảng**, tức là bỏ phần giao nhau.

```sql
SELECT *
FROM Registrations
FULL OUTER JOIN Logins
ON Registrations.name = Logins.name
WHERE Registrations.reg_id IS NULL
   OR Logins.log_id IS NULL;
```

| reg\_id | name | log\_id | name |
| --- | --- | --- | --- |
| 3 | Charlie | null | null |
| 4 | David | null | null |
| null | null | 1 | Xavier |
| null | null | 3 | Yolanda |

- Hiểu theo thứ tự: **JOIN xong trước**, sau đó **WHERE lọc tiếp** trên bảng kết quả.
- Andrew và Bob bị loại vì cả `reg_id` lẫn `log_id` của họ đều khác NULL.
- Nên kiểm tra NULL trên **cột ID**, tức là cột luôn có giá trị nếu row đó tồn tại trong bảng.

⚠️ Kiểm tra NULL phải dùng **`IS NULL`**, **không dùng `= NULL`**. Viết `= NULL` sẽ không trả về row nào.

## 5. Thực hành: kiểm tra "privacy policy" trên dvdrental

**Tình huống:** chính sách mới yêu cầu:

- Mọi payment đều phải gắn với một customer hiện có.
- Không lưu thông tin của customer chưa từng thanh toán lần nào.

```sql
SELECT *
FROM customer
FULL OUTER JOIN payment
ON customer.customer_id = payment.customer_id
WHERE customer.customer_id IS NULL
   OR payment.payment_id IS NULL;
```

- Kết quả **rỗng**, nghĩa là **tuân thủ chính sách**: không có row nào chỉ thuộc về một bảng.
- ⚠️ `customer_id` có ở cả 2 bảng, nên phải ghi rõ `customer.customer_id`. Nếu không sẽ bị lỗi *ambiguous*.

## 6. Vì sao COUNT DISTINCT không đủ để chứng minh?

```sql
SELECT COUNT(DISTINCT customer_id) FROM payment;   -- 599
SELECT COUNT(DISTINCT customer_id) FROM customer;  -- 599
```

- Hai bảng có **số lượng bằng nhau** nhưng **chưa chắc là cùng các ID**. Ví dụ: bảng này có 599 ID là chữ, bảng kia có 599 ID là số.
- Cách đúng để kiểm tra là **FULL OUTER JOIN + WHERE IS NULL**, vì nó so sánh **từng giá trị**.

> 💡 Bài học: "đếm bằng nhau" ≠ "khớp nhau". Đây là tư duy quan trọng khi làm **data validation** trong pipeline Data Engineering.

## 7. Tóm tắt nhanh

| Loại | Kết quả |
| --- | --- |
| INNER JOIN | Chỉ phần **giao nhau** |
| FULL OUTER JOIN | **Tất cả** rows của cả 2 bảng, chỗ thiếu điền NULL |
| FULL OUTER JOIN + `WHERE a.id IS NULL OR b.id IS NULL` | Chỉ phần **không giao nhau**, ngược lại với INNER JOIN |

> 💡 **Câu hỏi phỏng vấn:** "Làm sao tìm các records có ở bảng A hoặc bảng B nhưng không có ở cả hai?" hoặc "Làm sao kiểm tra hai bảng có khớp nhau hoàn toàn không?" Trả lời: **FULL OUTER JOIN + WHERE IS NULL**.

➡️ Lecture tiếp theo: LEFT OUTER JOIN
