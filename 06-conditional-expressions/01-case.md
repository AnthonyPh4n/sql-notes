# 📝 Lecture: CASE

## 1. CASE là gì?

- `CASE` cho phép **trả về giá trị khác nhau tùy theo điều kiện**, giống `IF / ELSE` trong Python, C++, JavaScript.
- Kết quả của CASE là **một cột mới** trong kết quả query. Hãy hình dung **CASE như một cột tự định nghĩa**, nằm trong `SELECT`.
- Có **2 cách viết**: **general CASE** và **CASE expression**. Nhiều trường hợp hai cách cho cùng kết quả.

## 2. General CASE: linh hoạt nhất

```sql
CASE
    WHEN condition1 THEN result1
    WHEN condition2 THEN result2
    ELSE some_other_result
END
```

- Sau `WHEN` là **một điều kiện bất kỳ** (giống điều kiện trong `WHERE`): `=`, `<`, `>`, `BETWEEN`, `IN`, `LIKE`, `AND`, `OR`…
- `ELSE`: giá trị trả về khi **không điều kiện nào đúng**.
- `END`: kết thúc khối CASE, bắt buộc phải có.

**Ví dụ với bảng `test` (cột `a` có giá trị 1, 2):**

```sql
SELECT a,
       CASE WHEN a = 1 THEN 'one'
            WHEN a = 2 THEN 'two'
            ELSE 'other'
       END AS label
FROM test;
```

| a | label |
| --- | --- |
| 1 | one |
| 2 | two |

- Không đặt alias thì tên cột mặc định là **`case`**, nên luôn đặt alias bằng `AS` sau `END`.

## 3. CASE expression: gọn hơn, chỉ so sánh BẰNG

```sql
CASE expression
    WHEN value1 THEN result1
    WHEN value2 THEN result2
    ELSE some_other_result
END
```

- Ghi biểu thức (thường là **tên một cột**) **một lần** ngay sau `CASE`, rồi sau mỗi `WHEN` chỉ cần ghi **giá trị**.
- Chỉ dùng được để kiểm tra **bằng nhau** (`=`).

```sql
SELECT a,
       CASE a WHEN 1 THEN 'one'
              WHEN 2 THEN 'two'
              ELSE 'other'
       END AS label
FROM test;
```

|  | General CASE | CASE expression |
| --- | --- | --- |
| Sau `WHEN` là | **Điều kiện** (`a > 4`, `a BETWEEN 5 AND 10`) | **Giá trị** (`1`, `2`) |
| Kiểm tra được | Mọi loại điều kiện | Chỉ phép **bằng** |
| Khi nào dùng | Khoảng giá trị, nhiều cột, điều kiện phức tạp | Đối chiếu từng giá trị cụ thể |

## 4. Ví dụ trên dvdrental

**(a) Phân hạng khách hàng (general CASE)**<br>Khách có ID càng nhỏ thì càng là khách lâu năm (vì ID là SERIAL).

```sql
SELECT customer_id,
       CASE
           WHEN (customer_id <= 100) THEN 'Premium'
           WHEN (customer_id BETWEEN 100 AND 200) THEN 'Plus'
           ELSE 'Normal'
       END AS customer_class
FROM customer;
```

- Giữa các `WHEN` **không có dấu phẩy**.
- Giá trị trả về có thể là chuỗi hoặc số.

**(b) Kết quả bốc thăm (CASE expression)**<br>Khách số 2 thắng giải nhất, khách số 5 giải nhì, còn lại không trúng.

```sql
SELECT customer_id,
       CASE customer_id
           WHEN 2 THEN 'Winner'
           WHEN 5 THEN 'Second Place'
           ELSE 'Normal'
       END AS raffle_results
FROM customer;
```

→ Chỉ kiểm tra bằng nhau, nên CASE expression **gọn hơn**: không phải viết lặp lại `customer_id = ...`.

**(c) ⭐ SUM + CASE: đếm theo nhiều nhóm, mỗi nhóm một cột**

```sql
SELECT
    SUM(CASE rental_rate WHEN 0.99 THEN 1 ELSE 0 END) AS bargains,
    SUM(CASE rental_rate WHEN 2.99 THEN 1 ELSE 0 END) AS regular,
    SUM(CASE rental_rate WHEN 4.99 THEN 1 ELSE 0 END) AS premium
FROM film;
```

| bargains | regular | premium |
| --- | --- | --- |
| 341 | 323 | 336 |

**Cách hoạt động:**

1. Với mỗi phim, `CASE` trả về **1** nếu đúng mức giá, **0** nếu không.
2. `SUM` cộng dồn các số 1, tức là **đếm** số phim ở mức giá đó.

- Kết quả nằm **trên một hàng, mỗi nhóm một cột**. Dùng `GROUP BY` thì ra **nhiều hàng**, không trình bày được theo kiểu này.
- Mẫu **`SUM(CASE WHEN ... THEN 1 ELSE 0 END)`** được dùng **rất phổ biến**.

(Kết quả 323 và 336 lấy theo dữ liệu dvdrental chuẩn. Giảng viên chỉ nói con số 341.)

---

## 5. ⚠️ Bẫy và bổ sung (giảng viên chưa nói)

**(a) CASE dừng ở WHEN ĐẦU TIÊN đúng, nên thứ tự các WHEN rất quan trọng**<br>Trong ví dụ (a), `customer_id = 100` thỏa cả `<= 100` lẫn `BETWEEN 100 AND 200`. Vì WHEN đầu tiên đúng trước, nên khách 100 là **Premium**.

```sql
-- ❌ Sai thứ tự: khách 50 thỏa ngay điều kiện đầu, nên thành 'Plus' hết
CASE WHEN customer_id <= 200 THEN 'Plus'
     WHEN customer_id <= 100 THEN 'Premium'   -- không bao giờ chạy tới
END
```

👉 Viết các điều kiện **hẹp hoặc chặt nhất trước**, rồi mới tới điều kiện rộng.

**(b) Không có ELSE thì trả về NULL**

```sql
CASE WHEN a = 1 THEN 'one' END   -- a = 2 → NULL
```

**(c) Các giá trị sau THEN phải cùng kiểu dữ liệu**

```sql
CASE WHEN a = 1 THEN 'one' ELSE 0 END   -- ❌ lỗi: trộn chuỗi với số
```

**(d) Viết khác: COUNT + CASE không có ELSE**

```sql
COUNT(CASE WHEN rental_rate = 0.99 THEN 1 END) AS bargains
```

- Không có ELSE thì giá trị là NULL, mà `COUNT(col)` **bỏ qua NULL**, nên kết quả giống `SUM(... ELSE 0)`.

**(e) CASE dùng được ở nhiều chỗ, không chỉ trong SELECT**

```sql
-- Trong ORDER BY: sắp xếp theo thứ tự tự định nghĩa
ORDER BY CASE rating WHEN 'G' THEN 1 WHEN 'PG' THEN 2 ELSE 3 END;

-- Trong GROUP BY: gom nhóm theo nhãn tự tạo
SELECT CASE WHEN length < 60 THEN 'short' ELSE 'long' END AS film_len, COUNT(*)
FROM film
GROUP BY film_len;

-- Trong UPDATE (LeetCode 627 – Swap Salary)
UPDATE Salary SET sex = CASE sex WHEN 'm' THEN 'f' ELSE 'm' END;
```

**(f) Liên hệ với Data Engineering**

- **Gắn nhãn (bucketing)** trong dbt: chia nhiệt độ thành `'cold' / 'mild' / 'hot'`, chia AQI thành `'Tốt' / 'Trung bình' / 'Kém'`. 👉 Project 1 chắc chắn sẽ dùng.
- **Chuẩn hóa dữ liệu bẩn:** `CASE WHEN status IN ('Y', 'yes', '1') THEN TRUE ELSE FALSE END`.
- **Pivot (xoay bảng)** bằng `SUM(CASE ...)` như ví dụ (c).

## 6. 🎯 LeetCode hay gặp

| Bài | Dùng CASE để |
| --- | --- |
| 627. Swap Salary | Đổi giá trị bằng CASE trong UPDATE |
| 1179. Reformat Department Table | Pivot: `SUM(CASE WHEN month = 'Jan' THEN revenue END) AS Jan_Revenue` |
| 1393. Capital Gain/Loss | `SUM(CASE WHEN operation = 'Buy' THEN -price ELSE price END)` |
| 1934. Confirmation Rate | `AVG(CASE WHEN action = 'confirmed' THEN 1 ELSE 0 END)` để tính tỷ lệ |

> 💡 **Mẹo:** `AVG(CASE WHEN điều_kiện THEN 1 ELSE 0 END)` cho ra **tỷ lệ phần trăm** số rows thỏa điều kiện. Dạng này rất hay gặp khi phỏng vấn.

> 💡 **Câu hỏi phỏng vấn:** "General CASE khác CASE expression thế nào?", "Nhiều WHEN cùng đúng thì CASE trả về gì?", "Làm sao đếm nhiều nhóm và trình bày mỗi nhóm một cột (pivot)?", "CASE không có ELSE thì trả về gì?"

➡️ Lecture tiếp theo: CASE Challenge
