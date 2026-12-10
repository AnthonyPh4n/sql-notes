# 📝 Lecture: Mathematical Functions và Operators

## 1. Tài liệu tham khảo

- PostgreSQL docs: **Mathematical Functions and Operators**
- URL: `postgresql.org/docs/current/functions-math.html`
- Gồm 3 nhóm:
  - **Mathematical Operators**: `+`, `-`, `*`, `/`, `%`… Đây là nhóm **dùng nhiều nhất** trong các query kinh doanh.
  - **Mathematical Functions**: `ROUND`, `ABS`, `CBRT` (căn bậc 3), `EXP`, `LOG`, `POWER`…
  - **Random và trigonometric functions**: `RANDOM()`, `SIN`, `COS`… Ít dùng, tra docs khi cần.

> 💡 Khi cần một phép toán phức tạp, hãy **tra docs trước**. Rất có thể PostgreSQL đã có sẵn function cho việc đó.

## 2. Các operator cơ bản

| Operator | Ý nghĩa | Ví dụ | Kết quả |
| --- | --- | --- | --- |
| `+` | Cộng | `2 + 3` | 5 |
| `-` | Trừ | `2 - 3` | -1 |
| `*` | Nhân | `2 * 3` | 6 |
| `/` | Chia | `5.0 / 2` | 2.5 |
| `%` | Chia lấy dư | `5 % 4` | 1 |
| `^` | Lũy thừa | `2 ^ 3` | 8 |

- Có thể tính toán **giữa các cột với nhau**, hoặc giữa cột với một hằng số.

## 3. Ví dụ trên bảng `film`

**(a) Giá thuê bằng bao nhiêu % chi phí thay thế đĩa?**

```sql
SELECT ROUND(rental_rate / replacement_cost, 4) * 100 AS percent_cost
FROM film;
-- 33.29, 24.96, ...
```

Các bước biến đổi:

1. `rental_rate / replacement_cost` → `0.332916…` (quá nhiều chữ số thập phân)
2. `ROUND(..., 2)` → `0.33`
3. `* 100` → `33` (%)
4. Đổi thành `ROUND(..., 4)` rồi `* 100` → `33.29` (%), chi tiết hơn

**(b) Tiền đặt cọc bằng 10% chi phí thay thế:**

```sql
SELECT 0.1 * replacement_cost AS deposit
FROM film;
```

> 💡 Luôn đặt **alias** cho cột tính toán. Nếu không, tên cột sẽ chỉ là `?column?`, rất khó hiểu.

## 4. ⚠️ Những cái bẫy hay gặp

**(a) Chia hai số nguyên sẽ bị mất phần thập phân (integer division)**

```sql
SELECT 5 / 2;      -- 2   (không phải 2.5!)
SELECT 5 / 2.0;    -- 2.5
SELECT 5::numeric / 2;  -- 2.5 (ép kiểu bằng ::)
```

- Ví dụ trên bảng `film` không bị lỗi này vì `rental_rate` và `replacement_cost` có kiểu `numeric`. Nhưng khi chia hai cột `INTEGER` (ví dụ tính tỷ lệ `COUNT` / `COUNT`) thì **rất dễ ra 0** mà không biết.

**(b) Chia cho 0 sẽ báo lỗi**

```sql
SELECT a / NULLIF(b, 0) FROM t;   -- b = 0 thì trả về NULL thay vì báo lỗi
```

**(c) Thứ tự làm tròn và nhân 100 cho kết quả khác nhau**

- `ROUND(x, 2) * 100` → `33.00` (mất độ chính xác)
- `ROUND(x * 100, 2)` → `33.29` (nên dùng cách này)

## 5. Liên hệ với Data Engineering

- Tính các chỉ số (metrics) trong dbt: tỷ lệ phần trăm, chênh lệch, tăng trưởng.
- Ví dụ trong Project 1: đổi đơn vị nhiệt độ `temp_c * 9 / 5 + 32`, hoặc tính % số giờ AQI vượt ngưỡng trong ngày (chỗ này phải để ý **integer division**).

> 💡 **Câu hỏi phỏng vấn:** "Tại sao `SELECT 1/2` trả về 0? Sửa thế nào?" → Vì đây là phép chia hai số nguyên. Sửa bằng cách ép kiểu, ví dụ `1::numeric / 2` hoặc `1.0 / 2`.

➡️ Lecture tiếp theo: String Functions và Operators
