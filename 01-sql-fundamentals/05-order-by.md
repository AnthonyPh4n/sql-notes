# ORDER BY: sắp xếp kết quả

**Vấn đề:** cùng một query, Postgres có thể trả về các hàng theo thứ tự khác nhau giữa các lần chạy hoặc giữa các máy. Muốn thứ tự cố định thì phải dùng `ORDER BY`.

**Cú pháp:**

```sql
SELECT column1, column2
FROM table
WHERE conditions
ORDER BY column1 ASC/DESC;
```

- `ASC`: tăng dần. Đây là **mặc định** nếu bạn không ghi gì.
- `DESC`: giảm dần.
- String sắp theo bảng chữ cái, số sắp theo giá trị.
- `ORDER BY` đứng **cuối** câu query và được thực hiện gần như **sau cùng**: lấy bảng, lọc, chọn cột, rồi mới sắp xếp.
- Nên ghi rõ `ASC` dù đó là mặc định, để người đọc code biết bạn chủ ý sắp tăng dần.

## Ví dụ trong bài

```sql
SELECT * FROM customer ORDER BY first_name;          -- A → Z
SELECT * FROM customer ORDER BY first_name DESC;     -- Z → A
```

## ORDER BY nhiều cột

Dùng khi cột đầu có giá trị trùng: sắp theo cột 1 trước, **trong nhóm có cùng giá trị cột 1** thì sắp tiếp theo cột 2.

```sql
SELECT store_id, first_name, last_name
FROM customer
ORDER BY store_id DESC, first_name ASC;
```

Kết quả: store 2 lên trước, trong mỗi store thì tên xếp A → Z.

Ví dụ trên slide: `ORDER BY company, sales` sắp ra Apple (Andrew 100, Zach 300), rồi Google (Claire 200, David 500), rồi Xerox.

## Sắp xếp theo cột không có trong SELECT

```sql
SELECT first_name, last_name
FROM customer
ORDER BY store_id, first_name;
```

Câu này vẫn chạy được, nhưng thường nên SELECT luôn cột dùng để sắp xếp, để người xem kết quả hiểu được logic.

---

## Những điểm hay bị hỏi khi phỏng vấn

**1. Tại sao không có `ORDER BY` thì thứ tự không được đảm bảo?**

Bảng trong SQL về lý thuyết là một **tập hợp (set)**, không có thứ tự. Postgres trả hàng theo cách nào nhanh nhất lúc đó: thứ tự lưu trên đĩa, index, xử lý song song... Sau khi UPDATE thì vị trí lưu của hàng có thể thay đổi. Ví dụ, `customer_id` 524 xuất hiện đầu tiên chính là do hàng đó từng bị update. **Muốn có thứ tự thì phải yêu cầu bằng `ORDER BY`.**

**2. `ASC`/`DESC` chỉ áp dụng cho cột ngay trước nó**

```sql
ORDER BY store_id, first_name DESC
-- nghĩa là: store_id ASC, first_name DESC
```

Không phải cả hai cột đều DESC. Đây là lỗi rất phổ biến.

**3. NULL nằm ở đâu khi sắp xếp?**

Trong Postgres, NULL được coi là **lớn nhất**:

- `ASC` thì NULL nằm **cuối**.
- `DESC` thì NULL nằm **đầu**.

Muốn đổi thì thêm `NULLS FIRST` hoặc `NULLS LAST`. Database khác có thể xử lý ngược lại, ví dụ MySQL coi NULL là nhỏ nhất.

**4. Thứ tự thực thi logic đầy đủ đến hiện tại**

`FROM → WHERE → SELECT → ORDER BY`

Vì `ORDER BY` chạy **sau** `SELECT`, nên nó dùng được alias đặt ở `SELECT`. Còn `WHERE` chạy trước `SELECT` nên không dùng được alias.

**5. Sắp xếp có giá trị trùng thì thứ tự giữa các hàng trùng vẫn ngẫu nhiên**

`ORDER BY store_id` thì trong cùng store 1, các hàng vẫn có thể đổi chỗ giữa các lần chạy. Điều này rất quan trọng với `LIMIT` ở bài sau và với **pagination** (phân trang). Nên thêm một cột duy nhất làm "tie-breaker", ví dụ `ORDER BY store_id, customer_id`.

**6. Hiệu năng:** sắp xếp bảng lớn khá tốn tài nguyên (CPU, RAM, có khi phải ghi tạm ra đĩa). Trong DE, chỉ `ORDER BY` khi thật sự cần.
