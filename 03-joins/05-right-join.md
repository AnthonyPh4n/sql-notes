# 📝 Lecture: RIGHT OUTER JOIN (RIGHT JOIN)

## 1. RIGHT JOIN là gì?

- **RIGHT JOIN chính là LEFT JOIN nhưng đổi vị trí hai bảng.**
- Lấy **TẤT CẢ rows của bảng bên phải** (right table), cộng với phần khớp từ bảng trái.
- Row nào của bảng phải không khớp thì các cột của bảng trái sẽ là **NULL**.
- Rows **chỉ có ở bảng trái** sẽ **không xuất hiện**.
- `RIGHT OUTER JOIN` và `RIGHT JOIN` là **cùng một thứ**.

## 2. Cú pháp

```sql
SELECT *
FROM TableA               -- left table
RIGHT OUTER JOIN TableB   -- right table: lấy toàn bộ bảng này
ON TableA.col_match = TableB.col_match;
```

## 3. RIGHT JOIN = LEFT JOIN với hai bảng đổi chỗ

Hai query sau cho **cùng kết quả** (chỉ có thể khác thứ tự cột):

```sql
-- Cách 1: RIGHT JOIN
SELECT *
FROM TableA
RIGHT JOIN TableB
ON TableA.col_match = TableB.col_match;

-- Cách 2: LEFT JOIN, đổi thứ tự bảng
SELECT *
FROM TableB
LEFT JOIN TableA
ON TableA.col_match = TableB.col_match;
```

## 4. Ví dụ: Registrations RIGHT JOIN Logins

```sql
SELECT *
FROM Registrations
RIGHT JOIN Logins
ON Registrations.name = Logins.name;
```

| reg\_id | name | log\_id | name |
| --- | --- | --- | --- |
| 1 | Andrew | 2 | Andrew |
| 2 | Bob | 4 | Bob |
| null | null | 1 | Xavier |
| null | null | 3 | Yolanda |

- Toàn bộ Logins đều có mặt.
- **Charlie và David** (chỉ có ở Registrations) **không xuất hiện**.

## 5. RIGHT JOIN + WHERE: chỉ lấy rows riêng của bảng phải

```sql
SELECT *
FROM Registrations
RIGHT JOIN Logins
ON Registrations.name = Logins.name
WHERE Registrations.reg_id IS NULL;
```

| reg\_id | name | log\_id | name |
| --- | --- | --- | --- |
| null | null | 1 | Xavier |
| null | null | 3 | Yolanda |

- Ý nghĩa: Xavier và Yolanda **đến dự nhưng không đăng ký**.

## 6. Nên dùng LEFT hay RIGHT?

- Giảng viên nói: **dùng cái nào cũng được**. Hãy chọn theo cách bạn hình dung thứ tự các bảng trong đầu.
- 👉 **Thực tế đi làm:** đa số team **chỉ dùng LEFT JOIN**, khi cần thì đổi thứ tự bảng. Lý do:
  - Đọc query từ trên xuống thì dễ hiểu hơn: "bảng chính" luôn nằm ở `FROM`.
  - Khi JOIN nhiều bảng liên tiếp, trộn lẫn LEFT và RIGHT sẽ **rất khó đọc** và dễ sai.
- ⚠️ Nếu thấy **RIGHT JOIN khó hiểu**, nghĩa là bạn chưa nắm chắc LEFT JOIN. Hãy quay lại ôn LEFT JOIN trước.

## 7. Tổng kết các JOIN

| Loại | Kết quả | Đối xứng? |
| --- | --- | --- |
| INNER JOIN | Chỉ phần giao nhau | ✅ |
| FULL OUTER JOIN | Tất cả rows của cả 2 bảng | ✅ |
| FULL OUTER JOIN + `WHERE A.id IS NULL OR B.id IS NULL` | Chỉ phần không giao nhau | ✅ |
| LEFT JOIN | Toàn bộ A, cộng phần khớp từ B | ❌ |
| LEFT JOIN + `WHERE B.id IS NULL` | Chỉ những rows có ở A mà không có ở B | ❌ |
| RIGHT JOIN | Toàn bộ B, cộng phần khớp từ A | ❌ |
| RIGHT JOIN + `WHERE A.id IS NULL` | Chỉ những rows có ở B mà không có ở A | ❌ |

> 💡 **Câu hỏi phỏng vấn:** "RIGHT JOIN khác LEFT JOIN thế nào? Có thể chỉ dùng LEFT JOIN thay cho RIGHT JOIN được không?" → Được. Chỉ cần đổi thứ tự bảng là ra cùng kết quả, và trong thực tế nhiều team ưu tiên dùng LEFT JOIN cho dễ đọc.

➡️ Lecture tiếp theo: UNION
