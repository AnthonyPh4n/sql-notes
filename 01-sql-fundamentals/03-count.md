# COUNT: đếm số hàng

**Công dụng:** trả về **số hàng** (rows) thỏa điều kiện của query.

```sql
SELECT COUNT(*) FROM payment;        -- 14596
SELECT COUNT(amount) FROM payment;   -- 14596
```

**1. COUNT là function, bắt buộc phải có dấu ngoặc `()`**

- `SELECT COUNT * FROM payment;` sẽ lỗi.
- Bản dịch ghi "Count **không** cần dấu ngoặc" là **sai**. Ý gốc của giảng viên là count **cần** dấu ngoặc.

**2. `COUNT(*)` và `COUNT(column)`**

- Giảng viên nói hai cách cho cùng kết quả vì các cột trong một bảng có cùng số hàng.
- `COUNT(*)` là cách phổ biến nhất.
- Viết tên cột, ví dụ `COUNT(amount)`, thì sau này đọc lại dễ nhớ mình đang trả lời câu hỏi gì.

**3. Kết hợp với DISTINCT để đếm giá trị duy nhất**

```sql
SELECT DISTINCT amount FROM payment;          -- liệt kê các amount duy nhất
SELECT COUNT(DISTINCT amount) FROM payment;   -- đếm có bao nhiêu amount duy nhất: 19
```

- Thứ tự logic: DISTINCT bỏ trùng trước, sau đó COUNT đếm số hàng còn lại.
- Ví dụ trong bài: tên David bị trùng, DISTINCT bỏ bớt còn 3 tên, nên COUNT ra 3.
- COUNT chỉ cho biết **bao nhiêu**. Muốn biết **là những giá trị nào** thì dùng `SELECT DISTINCT`.
- Phải viết `COUNT(DISTINCT amount)`. Viết thiếu ngoặc như `COUNT DISTINCT amount` sẽ lỗi.

**Lý do dùng COUNT thay vì cuộn xuống đếm:** bảng thực tế có thể có hàng triệu dòng, nên phải để database đếm thay mình.

---

## ⚠️ Điểm bài giảng chưa nói, rất hay bị hỏi khi phỏng vấn

"`COUNT(*)` và `COUNT(column)` luôn giống nhau" chỉ đúng khi cột **không có NULL**:

| Cách viết | Đếm cái gì |
| --- | --- |
| `COUNT(*)` | tất cả các hàng, **kể cả** hàng có NULL |
| `COUNT(column)` | chỉ những hàng mà cột đó **khác NULL** |
| `COUNT(DISTINCT column)` | số giá trị khác nhau, **bỏ qua** NULL |

Bạn tự kiểm chứng trên `dvdrental`:

```sql
SELECT COUNT(*), COUNT(address2) FROM address;
```

Hai con số sẽ khác nhau. Bạn thử chạy rồi tự giải thích lý do nhé.

**Câu hỏi phỏng vấn có thể gặp:**

1. `COUNT(*)`, `COUNT(col)` và `COUNT(DISTINCT col)` khác nhau thế nào?
2. Làm sao đếm số khách hàng có ít nhất 1 giao dịch trong bảng `payment`? (Gợi ý: dùng DISTINCT trên cột nào?)
3. `COUNT(1)` khác gì `COUNT(*)`? (Trong Postgres, kết quả và performance gần như như nhau.)
