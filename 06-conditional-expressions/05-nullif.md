# 📝 Lecture: NULLIF

## 1. NULLIF là gì?

- `NULLIF` nhận **đúng 2 tham số**:
  - Nếu **2 giá trị bằng nhau** thì trả về **NULL**.
  - Nếu **khác nhau** thì trả về **tham số thứ nhất**.

```sql
NULLIF(arg1, arg2)
```

| Câu lệnh | Kết quả | Giải thích |
| --- | --- | --- |
| `NULLIF(10, 10)` | `NULL` | Bằng nhau → NULL |
| `NULLIF(10, 12)` | `10` | Khác nhau → trả về tham số đầu |

⚠️ **Thứ tự tham số có ý nghĩa**, vì khi khác nhau NULLIF luôn trả về **tham số thứ nhất**.

- Hữu ích khi một giá trị nào đó (thường là **0**) sẽ gây **lỗi** hoặc **kết quả không mong muốn**, và ta muốn đổi nó thành NULL.

## 2. Ví dụ: tính tỷ lệ nhân viên phòng A so với phòng B

**Bước 1: tạo bảng trong database thử nghiệm** (đừng sửa vào dvdrental)

```sql
CREATE TABLE depts (
    first_name VARCHAR(50),
    department VARCHAR(50)
);

INSERT INTO depts (first_name, department)
VALUES ('Vinton', 'A'),
       ('Lauren', 'A'),
       ('Claire', 'B');
```

> Trong video, giảng viên tạo bảng tên `depts` nhưng lại `INSERT INTO departments`. Khi tự làm, **dùng thống nhất một tên bảng**, nếu không sẽ bị lỗi `relation does not exist`.

**Bước 2: tính tỷ lệ A : B bằng SUM + CASE**

```sql
SELECT (
    SUM(CASE WHEN department = 'A' THEN 1 ELSE 0 END) /
    SUM(CASE WHEN department = 'B' THEN 1 ELSE 0 END)
) AS department_ratio
FROM depts;
-- 2 / 1 = 2
```

- Tử số đếm số người ở phòng A (= 2). Mẫu số đếm số người ở phòng B (= 1).

**Bước 3: phòng B không còn ai thì lỗi chia cho 0**

```sql
DELETE FROM depts WHERE department = 'B';
-- chạy lại câu SELECT ở bước 2:
-- ❌ ERROR: division by zero
```

**Bước 4: sửa bằng NULLIF**

```sql
SELECT (
    SUM(CASE WHEN department = 'A' THEN 1 ELSE 0 END) /
    NULLIF(SUM(CASE WHEN department = 'B' THEN 1 ELSE 0 END), 0)
) AS department_ratio
FROM depts;
-- NULL (không còn lỗi)
```

**Cách hoạt động:**

- Mẫu số **bằng 0** → `NULLIF(0, 0)` = **NULL** → `2 / NULL` = **NULL**.
- Mẫu số **khác 0** → NULLIF trả về **chính mẫu số** → chia bình thường.

👉 Kết quả **NULL** cho biết "không tính được, vì không có ai ở phòng B". Thông tin này **rõ ràng hơn** so với để cả query báo lỗi.

👉 Mẫu cần nhớ: **`a / NULLIF(b, 0)`**, dùng để tránh lỗi chia cho 0.

---

## 3. ⚠️ Bẫy (giảng viên chưa nói)

**(a) Ví dụ trong bài đang bị integer division**`SUM(CASE ... THEN 1 ELSE 0 END)` trả về **số nguyên**. Ví dụ trên ra đúng vì 2 / 1 = 2 chia hết. Nhưng nếu tính **tỷ lệ B so với A** thì `1 / 2` sẽ ra **0** chứ không phải 0.5.

```sql
SELECT (
    SUM(CASE WHEN department = 'B' THEN 1 ELSE 0 END)::NUMERIC /
    NULLIF(SUM(CASE WHEN department = 'A' THEN 1 ELSE 0 END), 0)
) AS ratio
FROM depts;
-- 0.5 ✅
```

👉 Khi tính **tỷ lệ**, gần như lúc nào cũng phải **ép tử số sang NUMERIC** (bài CAST).

**(b) Muốn ra 0 thay vì NULL thì kết hợp với COALESCE**

```sql
COALESCE(a / NULLIF(b, 0), 0)
```

- `NULLIF` đổi **0 → NULL** để tránh lỗi. `COALESCE` đổi **NULL → 0** để hiển thị.
- ⚠️ Cân nhắc kỹ: hiển thị 0 có thể **gây hiểu lầm** là "tỷ lệ bằng 0", trong khi thực tế là "không tính được".

**(c) Đổi chuỗi rỗng thành NULL (dọn dữ liệu)**

```sql
SELECT NULLIF(TRIM(email), '') AS email
FROM raw_customers;
```

- Dữ liệu từ form hoặc CSV hay có `''` (chuỗi rỗng) thay vì NULL. Đổi về NULL thì `COUNT(email)`, `COALESCE`, `IS NULL` mới hoạt động đúng.

**(d) Đổi giá trị đặc biệt (placeholder) thành NULL**

```sql
SELECT NULLIF(pm25, -999) AS pm25   -- API trả về -999 khi thiếu dữ liệu
FROM raw_air_quality;
```

- Nếu không đổi thì `AVG(pm25)` sẽ bị kéo xuống **rất sai**.

## 4. So sánh COALESCE và NULLIF

|  | COALESCE | NULLIF |
| --- | --- | --- |
| Số tham số | Bao nhiêu cũng được | Đúng 2 |
| Chiều chuyển | **NULL → giá trị** | **giá trị → NULL** |
| Dùng điển hình | `COALESCE(discount, 0)` | `a / NULLIF(b, 0)`, `NULLIF(col, '')` |

👉 Có thể xem hai hàm này là **"ngược nhau"**, và hay được **dùng cùng nhau**.

## 5. Liên hệ với Data Engineering

- **Tính chỉ số (metrics) an toàn trong dbt**: tỷ lệ chuyển đổi, % lỗi, tăng trưởng… Mẫu số luôn có thể bằng 0, nên **luôn bọc `NULLIF(..., 0)`**.
- **Làm sạch dữ liệu ở tầng staging**: đổi `''`, `'N/A'`, `-999` về NULL **trước khi** tính toán.
- 👉 Project 1: tính "% số giờ trong ngày có AQI vượt ngưỡng" bằng `SUM(CASE ...)::NUMERIC / NULLIF(COUNT(*), 0)`. Ngày nào trạm mất dữ liệu cả ngày thì kết quả là NULL thay vì làm cả pipeline bị lỗi.

> 💡 **Câu hỏi phỏng vấn:** "Làm sao tránh lỗi chia cho 0 trong SQL?", "COALESCE và NULLIF khác nhau thế nào?", "Vì sao tỷ lệ tính bằng SQL lại ra 0?" (integer division), "Dữ liệu có chuỗi rỗng thì xử lý thế nào?"

➡️ Lecture tiếp theo: Views
