# 📝 Challenge: CASE

## Đề bài

- Đếm và so sánh **số lượng phim theo từng rating**, chỉ lấy 3 loại: **R**, **PG** và **PG-13**.
- Dùng **CASE** trên database `dvdrental` để tạo lại bảng kết quả, trong đó **mỗi rating là một cột**:

| r | pg | pg13 |
| --- | --- | --- |
| 195 | 194 | 223 |

## Gợi ý

Xem lại ví dụ **SUM + CASE expression** ở bài trước (đếm số phim theo `rental_rate`). Bài này làm y hệt, chỉ đổi cột `rental_rate` thành cột `rating`.

## ✅ Lời giải

```sql
SELECT
    SUM(CASE rating WHEN 'R'     THEN 1 ELSE 0 END) AS r,
    SUM(CASE rating WHEN 'PG'    THEN 1 ELSE 0 END) AS pg,
    SUM(CASE rating WHEN 'PG-13' THEN 1 ELSE 0 END) AS pg13
FROM film;
```

## Giải thích

1. Dùng **CASE expression** (`CASE rating WHEN ...`), vì chỉ cần **so sánh bằng** cột `rating` với từng giá trị.
2. Mỗi phim: đúng rating đang xét thì trả về **1**, sai thì trả về **0**.
3. `SUM` cộng dồn các số 1, tức là **đếm** số phim có rating đó.
4. Mỗi khối `SUM(CASE ...)` là **một cột riêng**, nên giữa các khối phải có **dấu phẩy**.
5. Cách làm từng bước giống giảng viên: viết xong cột `r`, chạy thử ra **195**, rồi copy khối đó, đổi giá trị và alias cho `pg` và `pg13`.

⚠️ **Lưu ý:**

- Giá trị rating là **chuỗi**, nên phải dùng **nháy đơn** và **viết đúng hoa thường**: `'PG-13'`, không phải `'pg-13'` hay `'PG13'`.
- Alias không viết được `pg-13`, vì dấu `-` sẽ bị hiểu là phép trừ. Vì vậy mới đặt là `pg13`.

## Cách khác: so sánh với GROUP BY

```sql
SELECT rating, COUNT(*)
FROM film
WHERE rating IN ('R', 'PG', 'PG-13')
GROUP BY rating;
```

| rating | count |
| --- | --- |
| R | 195 |
| PG | 194 |
| PG-13 | 223 |

|  | SUM + CASE | GROUP BY |
| --- | --- | --- |
| Kết quả | **1 hàng, nhiều cột** (dạng ngang) | **Nhiều hàng, 2 cột** (dạng dọc) |
| Gọi là | **Pivot** (xoay bảng) | Gom nhóm thông thường |
| Khi nào dùng | Báo cáo cần so sánh ngang, dashboard | Liệt kê, phân tích tiếp |

👉 Đề yêu cầu **mỗi rating là một cột**, nên phải dùng SUM + CASE. Đây là lý do mẫu này rất hay gặp khi làm báo cáo.

## Mở rộng (chưa học)

PostgreSQL có cách viết gọn hơn bằng `FILTER`:

```sql
SELECT
    COUNT(*) FILTER (WHERE rating = 'R')     AS r,
    COUNT(*) FILTER (WHERE rating = 'PG')    AS pg,
    COUNT(*) FILTER (WHERE rating = 'PG-13') AS pg13
FROM film;
```

`FILTER` chỉ có trong PostgreSQL. `SUM(CASE ...)` thì chạy được trên **mọi database** (MySQL, SQL Server…), nên phỏng vấn và LeetCode thường dùng cách này.

> 💡 **Câu hỏi phỏng vấn:** "Làm sao chuyển kết quả GROUP BY từ dạng dọc sang dạng ngang (pivot) bằng SQL thuần?" → Dùng `SUM(CASE WHEN ... THEN 1 ELSE 0 END)` cho từng cột.

➡️ Lecture tiếp theo: COALESCE
