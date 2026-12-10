# 📝 Lecture: COALESCE

## 1. COALESCE là gì?

- `COALESCE` nhận **bao nhiêu tham số cũng được**, và trả về **tham số ĐẦU TIÊN không phải NULL**.
- Nếu **tất cả** đều NULL thì trả về **NULL**.
- Tham số được xét **lần lượt từ trái sang phải**, thường là **tên các cột**.

```sql
COALESCE(arg1, arg2, arg3, ...)
```

## 2. Ví dụ đơn giản

| Câu lệnh | Kết quả | Giải thích |
| --- | --- | --- |
| `SELECT COALESCE(1, 2);` | `1` | 1 không NULL, trả về luôn |
| `SELECT COALESCE(NULL, 2, 3);` | `2` | Bỏ qua NULL, gặp 2 là giá trị khác NULL đầu tiên |
| `SELECT COALESCE(NULL, NULL);` | `NULL` | Tất cả đều NULL |

## 3. Ví dụ thực tế: tính giá cuối cùng sau giảm giá

**Bảng `products`:**

| item | price | discount |
| --- | --- | --- |
| A | 100 | 20 |
| B | 300 | NULL |
| C | 200 | 10 |

Item B **không có giảm giá**, nên `discount` là NULL.

**❌ Cách tính thông thường:**

```sql
SELECT item, (price - discount) AS final
FROM products;
```

| item | final |
| --- | --- |
| A | 80 |
| B | **NULL** ❌ |
| C | 190 |

👉 **Mọi phép toán với NULL đều cho ra NULL**: `300 - NULL = NULL`.

**✅ Dùng COALESCE:**

```sql
SELECT item, (price - COALESCE(discount, 0)) AS final
FROM products;
```

| item | final |
| --- | --- |
| A | 80 |
| B | **300** ✅ |
| C | 190 |

**Cách hoạt động của `COALESCE(discount, 0)`:**

- `discount` **có giá trị** (20, 10) thì trả về chính giá trị đó.
- `discount` là **NULL** thì chuyển sang tham số tiếp theo là **0**.

👉 Mẫu hay dùng nhất: **`COALESCE(cot, gia_tri_mac_dinh)`**, nghĩa là "nếu cột này NULL thì thay bằng giá trị này".

## 4. Vì sao không sửa luôn NULL thành 0 trong bảng?

- COALESCE **chỉ thay giá trị khi query**, **không làm thay đổi dữ liệu gốc** trong bảng.
- **NULL và 0 mang ý nghĩa khác nhau**:
  - `NULL`: **không có / chưa biết** (sản phẩm hiện không có chương trình giảm giá).
  - `0`: **có, và bằng 0** (có chương trình giảm giá nhưng mức giảm là 0đ).
- Giữ nguyên NULL trong bảng để không mất thông tin. Chỉ thay bằng giá trị khác **khi cần tính toán**.

---

## 5. ⚠️ Bẫy và bổ sung (giảng viên chưa nói)

**(a) Các tham số phải cùng (hoặc tương thích) kiểu dữ liệu**

```sql
SELECT COALESCE(discount, 'Không có');   -- ❌ lỗi: discount là số, 'Không có' là chuỗi
SELECT COALESCE(discount::text, 'Không có');   -- ✅ ép kiểu số sang chuỗi trước
```

`::text` / `CAST` sẽ học ở bài tiếp theo **(chưa học)**.

**(b) Thay NULL bằng 0 trước khi tính AVG sẽ làm thay đổi kết quả**

```sql
SELECT AVG(discount);                -- (20 + 10) / 2 = 15  → AVG bỏ qua NULL
SELECT AVG(COALESCE(discount, 0));   -- (20 + 0 + 10) / 3 = 10
```

👉 Hai câu cho **kết quả khác nhau**. Chọn câu nào là tùy ý nghĩa kinh doanh: "giảm giá trung bình **của những sản phẩm có giảm giá**", hay "giảm giá trung bình **trên tất cả sản phẩm**".

**(c) Kết hợp với LEFT JOIN: đổi NULL thành 0 cho những dòng không khớp**

```sql
-- Tổng tiền mỗi khách đã chi, khách chưa mua gì thì hiện 0 thay vì NULL
SELECT c.customer_id, COALESCE(SUM(p.amount), 0) AS total_spent
FROM customer AS c
LEFT JOIN payment AS p ON p.customer_id = c.customer_id
GROUP BY c.customer_id;
```

👉 Đây là **mẫu rất hay gặp** trên LeetCode và khi đi phỏng vấn.

**(d) Lấy giá trị dự phòng từ nhiều cột**

```sql
SELECT COALESCE(mobile_phone, home_phone, work_phone, 'Không có SĐT') AS contact
FROM customers;
```

→ Ưu tiên số di động; không có thì lấy số nhà; không có nữa thì lấy số cơ quan.

**(e) Ở MySQL hay gặp `IFNULL(a, b)`.** Hàm này giống `COALESCE(a, b)` nhưng chỉ nhận 2 tham số. `COALESCE` là **chuẩn SQL**, chạy được ở mọi database.

## 6. Liên hệ với Data Engineering

- Tầng **staging** trong dbt: điền giá trị mặc định, ví dụ `COALESCE(country, 'Unknown')`, `COALESCE(quantity, 0)`.
- Gộp dữ liệu từ nhiều nguồn: `COALESCE(api_value, backup_value)`, lấy nguồn chính trước rồi mới tới nguồn dự phòng.
- 👉 Project 1: trạm đo bị thiếu giá trị PM2.5 thì **giữ NULL** trong bảng raw. Chỉ dùng COALESCE khi **hiển thị** hoặc **tính toán** có chủ đích. Đừng tự biến NULL thành 0, vì như vậy sẽ làm sai chỉ số trung bình.

## 7. 🎯 LeetCode hay gặp

| Bài | Dùng COALESCE để |
| --- | --- |
| 1407. Top Travellers | `COALESCE(SUM(distance), 0)` sau LEFT JOIN: người chưa đi đâu thì hiện 0 |
| 577. Employee Bonus | Lọc `bonus < 1000 OR bonus IS NULL` (cần hiểu NULL) |
| 1251. Average Selling Price | `COALESCE(ROUND(...), 0)` cho sản phẩm chưa bán được cái nào |

> 💡 **Câu hỏi phỏng vấn:** "COALESCE làm gì? Khác ISNULL / IFNULL thế nào?", "Thay NULL bằng 0 trước khi tính AVG thì kết quả có đổi không? Vì sao?", "NULL khác 0 thế nào về mặt ý nghĩa?"

➡️ Lecture tiếp theo: CAST
