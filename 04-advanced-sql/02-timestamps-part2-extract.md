# 📝 Lecture: Timestamps và EXTRACT – Part 2: Trích xuất và định dạng thời gian

## Ba function chính của bài

| Function | Dùng để làm gì | Kiểu trả về |
| --- | --- | --- |
| `EXTRACT()` | Lấy **một thành phần** của ngày giờ (năm, tháng, quý…) | Số |
| `AGE()` | Tính **thời gian đã trôi qua** từ một timestamp đến hiện tại | `INTERVAL` |
| `TO_CHAR()` | **Định dạng** ngày giờ (hoặc số) thành chuỗi | Text |

## 1. EXTRACT()

```sql
EXTRACT(field FROM date_col)
```

- Các `field` hay dùng: `YEAR`, `MONTH`, `DAY`, `WEEK`, `QUARTER`. Ngoài ra còn `DOW` (ngày trong tuần), `HOUR`…
- Nên viết hoa `field` cho dễ đọc, và **luôn đặt alias** cho cột kết quả.

```sql
SELECT EXTRACT(YEAR FROM payment_date) AS year
FROM payment;            -- 2007

SELECT EXTRACT(MONTH FROM payment_date) AS pay_month
FROM payment;            -- 2 (tháng 2)

SELECT EXTRACT(QUARTER FROM payment_date) AS pay_quarter
FROM payment;            -- 1 (quý 1 gồm tháng 1, 2, 3)
```

> 💡 Rất hữu ích cho báo cáo kinh doanh, ví dụ doanh thu theo tháng hoặc theo quý (kết hợp với `GROUP BY`).

## 2. AGE()

```sql
SELECT AGE(payment_date)
FROM payment;
-- Ví dụ: 13 years 1 mon 5 days 01:34:13.0056
```

- Tính khoảng cách **từ timestamp đó đến lúc chạy query**, nên mỗi lần chạy sẽ ra kết quả khác nhau.
- Ví dụ: timestamp năm 2000, chạy query vào năm 2020 thì kết quả là `20 years`.

## 3. TO\_CHAR()

```sql
TO_CHAR(date_col, 'mau_dinh_dang')
```

- Là function **chuyển kiểu dữ liệu sang text** nói chung, không chỉ dành cho timestamp. Nó cũng dùng được để định dạng số.
- Mẫu định dạng (template pattern) xem tại PostgreSQL docs, mục **Data Type Formatting Functions**.

**Một số pattern hay dùng:**

| Pattern | Ý nghĩa | Ví dụ |
| --- | --- | --- |
| `YYYY` | Năm, 4 chữ số | 2007 |
| `YY` | Năm, 2 chữ số cuối | 07 |
| `MONTH` | Tên tháng đầy đủ, viết hoa | FEBRUARY |
| `Month` | Tên tháng, viết hoa chữ đầu | February |
| `mon` | Tên tháng viết tắt, chữ thường | feb |
| `MM` | Tháng dạng số | 02 |
| `DD` | Ngày dạng số | 15 |
| `HH24` / `MI` / `SS` | Giờ (24h) / phút / giây | 14 / 30 / 05 |

**Ví dụ trên bảng `payment`:**

```sql
SELECT TO_CHAR(payment_date, 'MONTH-YYYY') FROM payment;  -- FEBRUARY -2007
SELECT TO_CHAR(payment_date, 'mon/dd/YYYY') FROM payment; -- feb/15/2007
SELECT TO_CHAR(payment_date, 'MM/DD/YYYY') FROM payment;  -- 02/15/2007 (kiểu Mỹ)
SELECT TO_CHAR(payment_date, 'DD-MM-YYYY') FROM payment;  -- 15-02-2007 (kiểu châu Âu)
SELECT TO_CHAR(payment_date, 'DD/MM/YYYY') FROM payment;  -- 15/02/2007 (kiểu Việt Nam)
```

- Các ký tự ngoài pattern như `/`, `-`, dấu cách sẽ được **giữ nguyên**, nên bạn có thể tự sắp xếp định dạng theo ý muốn.

## 4. ⚠️ Những lỗi hay gặp

- **`MM` là tháng, `MI` mới là phút.** Rất dễ nhầm khi format giờ.
- `MONTH` tự **thêm khoảng trắng** cho đủ 9 ký tự (`FEBRUARY ` có dấu cách thừa). Muốn bỏ thì thêm tiền tố **`FM`**: `TO_CHAR(payment_date, 'FMMonth YYYY')` → `February 2007`.
- Kết quả của `TO_CHAR` là **text**, nên **không sort hay tính toán đúng như ngày được**. Ví dụ: `'02/15/2007'` khi sắp xếp sẽ so sánh từng ký tự, không theo thời gian.
  - 👉 Chỉ dùng `TO_CHAR` ở **bước hiển thị cuối cùng**. Khi tính toán thì giữ nguyên kiểu timestamp.

## 5. Bổ sung cho Data Engineering

- Để gom nhóm theo tháng hoặc ngày, dân DE hay dùng **`DATE_TRUNC`** hơn là `EXTRACT`:

```sql
SELECT DATE_TRUNC('month', payment_date) AS month, SUM(amount)
FROM payment
GROUP BY 1
ORDER BY 1;
```

- Kết quả **vẫn là timestamp** (ví dụ `2007-02-01 00:00:00`), nên sort đúng và không bị lẫn giữa tháng 2 năm 2007 với tháng 2 năm 2008. Nếu dùng `EXTRACT(MONTH ...)` thì chỉ ra số `2`, mất thông tin năm.
- Trong Project 1: dùng `DATE_TRUNC('day', ...)` để tính nhiệt độ trung bình theo ngày, hoặc `EXTRACT(HOUR ...)` để phân tích AQI theo giờ trong ngày.

> 💡 **Câu hỏi phỏng vấn:** "Tính doanh thu theo tháng thì dùng EXTRACT hay DATE\_TRUNC? Vì sao?" → DATE\_TRUNC, vì giữ được cả năm và vẫn là kiểu timestamp nên sort đúng.

➡️ Lecture tiếp theo: Timestamps Challenge
