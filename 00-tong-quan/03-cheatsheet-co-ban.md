# 📝 CheatSheet cú pháp cơ bản

Tóm tắt từ ảnh cheat sheet của khóa học.

## 1. SELECT statements (truy vấn dữ liệu)

| Cú pháp | Ý nghĩa |
| --- | --- |
| `SELECT * FROM tbl` | Lấy **tất cả** rows và columns của bảng |
| `SELECT c1, c2 FROM tbl` | Lấy cột c1, c2 của tất cả rows |
| `SELECT c1, c2 FROM tbl WHERE conditions ORDER BY c1 ASC, c2 DESC` | Lọc theo điều kiện, sắp xếp c1 **tăng dần**, c2 **giảm dần** |
| `SELECT DISTINCT c1, c2 FROM tbl` | Lấy các rows **không trùng lặp** theo c1, c2 |
| `SELECT c1, aggregate(expr) FROM tbl GROUP BY c1` | Gom nhóm theo c1 rồi áp dụng **aggregate function** (SUM, COUNT, AVG, MIN, MAX…) |
| `SELECT c1, aggregate(expr) AS c2 FROM tbl GROUP BY c1 HAVING c2 > v` | Đặt **alias** c2 cho kết quả aggregate, rồi lọc **các nhóm** có c2 > v |

> 💡 **WHERE vs HAVING:** `WHERE` lọc **từng row trước** khi gom nhóm, còn `HAVING` lọc **các nhóm sau** khi đã `GROUP BY`.
>
> ⚠️ Riêng trong **PostgreSQL**, `HAVING` không dùng được alias (`c2`). Phải viết lại cả biểu thức: `HAVING aggregate(expr) > v`.

## 2. Thay đổi dữ liệu (INSERT / UPDATE / DELETE)

| Cú pháp | Ý nghĩa |
| --- | --- |
| `INSERT INTO tbl(c1, c2, ...) VALUES(v1, v2, ...)` | Thêm dữ liệu mới vào bảng |
| `INSERT INTO tbl(c1, c2, ...) SELECT c1, c2 FROM tbl2 WHERE conditions` | Copy dữ liệu từ tbl2 sang tbl |
| `UPDATE t SET c1 = v1, c2 = v2 WHERE conditions` | Sửa dữ liệu trong bảng |
| `DELETE FROM tbl WHERE conditions` | Xóa các records thỏa điều kiện |
| `TRUNCATE TABLE tbl` | Xóa **toàn bộ** dữ liệu, giữ lại cấu trúc bảng |

> ⚠️ Nếu quên `WHERE` thì `UPDATE`/`DELETE` sẽ áp dụng cho **toàn bộ bảng**.

## 3. Table statements (cấu trúc bảng)

| Cú pháp | Ý nghĩa |
| --- | --- |
| `CREATE TABLE tbl( c1 datatype(length), c2 datatype(length), ..., PRIMARY KEY(c1) )` | Tạo bảng với **primary key** là c1 |
| `DROP TABLE tbl` | Xóa hẳn bảng khỏi database |
| `ALTER TABLE tbl ADD COLUMN c1 datatype(length)` | Thêm cột c1 |
| `ALTER TABLE tbl DROP COLUMN c1` | Xóa cột c1 |

> 💡 **DELETE vs TRUNCATE vs DROP:**
>
> - `DELETE` xóa một số rows (có `WHERE`), chạy chậm hơn.
> - `TRUNCATE` xóa hết rows, giữ lại bảng, chạy nhanh.
> - `DROP` xóa luôn cả bảng.

## 4. JOIN statements

| Cú pháp | Kết quả trả về |
| --- | --- |
| `SELECT * FROM tbl1 INNER JOIN tbl2 ON join-conditions` | Chỉ các rows **khớp ở cả hai** bảng |
| `SELECT * FROM tbl1 LEFT JOIN tbl2 ON join-conditions` | Toàn bộ tbl1, cộng với phần khớp từ tbl2 (không khớp thì là NULL) |
| `SELECT * FROM tbl1 RIGHT JOIN tbl2 ON join-conditions` | Toàn bộ tbl2, cộng với phần khớp từ tbl1 |
| `SELECT * FROM tbl1 FULL OUTER JOIN tbl2 ON join-conditions` | Toàn bộ rows của **cả hai** bảng, chỗ không khớp thì là NULL |

> ⚠️ **Lỗi trong ảnh gốc:** dòng cuối cùng ghi `RIGHT JOIN`, nhưng phần mô tả lại là full outer join. Cú pháp đúng phải là **`FULL OUTER JOIN`**.
