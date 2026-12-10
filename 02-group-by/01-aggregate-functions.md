# Aggregate Functions: gộp nhiều hàng thành 1 giá trị

**Ý tưởng:** nhận **nhiều input** và trả về **một output**. Các hàm này có trong mọi database SQL lớn.

| Function | Trả về |
| --- | --- |
| `AVG(col)` | giá trị trung bình |
| `COUNT(col)` / `COUNT(*)` | số hàng |
| `MAX(col)` | giá trị lớn nhất |
| `MIN(col)` | giá trị nhỏ nhất |
| `SUM(col)` | tổng |

**Quy tắc:** aggregate function chỉ được dùng trong **`SELECT`** hoặc **`HAVING`**, không dùng được trong `WHERE`.

## Ví dụ trên bảng `film`

```sql
SELECT MIN(replacement_cost) FROM film;          -- 9.99
SELECT MAX(replacement_cost) FROM film;          -- 29.99
SELECT MAX(replacement_cost), MIN(replacement_cost) FROM film;   -- chạy được: cả hai đều trả về 1 giá trị
SELECT COUNT(*) FROM film;                       -- 1000
SELECT AVG(replacement_cost) FROM film;          -- 19.9840000...SELECT ROUND(AVG(replacement_cost), 2) FROM film;   -- 19.98
SELECT SUM(replacement_cost) FROM film;          -- 19984
```

**Kiểm tra chéo:** SUM = AVG × COUNT, tức 19.984 × 1000 = 19984 ✔. Giảng viên nói nhầm thành "19.94".

## `ROUND(value, n)`

- Tham số 1 là giá trị cần làm tròn, tham số 2 là số chữ số sau dấu phẩy.
- `AVG` trả về số có rất nhiều chữ số thập phân, nên thường bọc thêm `ROUND`.

## Không trộn aggregate với cột thường

```sql
SELECT film_id, MAX(replacement_cost) FROM film;   -- LỖI
```

Lý do: `MAX` trả về **1 hàng**, còn `film_id` có **1000 hàng**, Postgres không biết ghép chúng thế nào. Muốn hiện thêm cột khác thì phải dùng **GROUP BY** (bài tiếp theo).

---

## ⚠️ Điểm phỏng vấn

**1. Đọc hiểu thông báo lỗi kinh điển**

```txt
column "film.film_id" must appear in the GROUP BY clause or be used in an aggregate function
```

Bạn sẽ gặp lỗi này rất nhiều. Ý nghĩa: mọi cột trong SELECT phải hoặc nằm trong `GROUP BY`, hoặc được bọc trong một aggregate function.

**2. Không dùng aggregate trong `WHERE`**

```sql
WHERE replacement_cost > AVG(replacement_cost)   -- LỖI
```

`WHERE` chạy **trước** khi aggregate được tính. Muốn so sánh với giá trị trung bình thì dùng **subquery** (Section 6).

**3. Aggregate bỏ qua NULL** (trừ `COUNT(*)`)

`AVG` của `10, 20, NULL` là 15, không phải 10. Nếu muốn coi NULL là 0 thì viết `AVG(COALESCE(col, 0))`.

**4. `ROUND` trong Postgres có thể báo lỗi với kiểu số thực (float)**

`ROUND(x, 2)` chỉ nhận kiểu `numeric`. Nếu cột là `double precision`, bạn sẽ gặp lỗi `function round(double precision, integer) does not exist`. Cách sửa là ép kiểu: `ROUND(x::numeric, 2)`. `replacement_cost` vốn đã là `numeric` nên trong bài không bị lỗi.

**5. `MIN`/`MAX` dùng được với cả string và date**, không chỉ với số. Ví dụ `MAX(payment_date)` cho ra giao dịch gần nhất. Trong DE, câu này hay dùng để lấy mốc **watermark** cho incremental load.
