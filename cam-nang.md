# 📗 Cẩm nang SQL bằng ví dụ

Mỗi mục gồm: **dùng để làm gì** (1 câu) → **câu query** → **bảng kết quả**.
Mọi ví dụ đều dùng chung 4 bảng nhỏ bên dưới, và **đã được chạy thật trên PostgreSQL 16**. Kết quả in ra là kết quả thật của câu query.

> Muốn tự chạy thử: copy đoạn `CREATE TABLE` / `INSERT` ở [Phụ lục](#phụ-lục-tạo-dữ-liệu-mẫu) vào pgAdmin (nên dùng một database riêng, ví dụ `learning`).

## Mục lục

- [0. Dữ liệu mẫu](#0-dữ-liệu-mẫu)
- [1. Truy vấn cơ bản](#1-truy-vấn-cơ-bản): SELECT, DISTINCT, COUNT, WHERE, ORDER BY, LIMIT, BETWEEN, IN, LIKE, NULL
- [2. Gom nhóm](#2-gom-nhóm): aggregate, GROUP BY, HAVING
- [3. Ghép bảng](#3-ghép-bảng): AS, INNER / LEFT / RIGHT / FULL JOIN, UNION
- [4. Hàm ngày giờ, toán, chuỗi](#4-hàm-ngày-giờ-toán-chuỗi)
- [5. Subquery và self-join](#5-subquery-và-self-join)
- [6. Tạo và thay đổi bảng](#6-tạo-và-thay-đổi-bảng): data types, PK / FK, constraints, CREATE, INSERT, UPDATE, DELETE, ALTER, DROP, CHECK
- [7. Biểu thức điều kiện](#7-biểu-thức-điều-kiện): CASE, COALESCE, CAST, NULLIF, VIEW
- [8. Import / Export và Python](#8-import--export-và-python)
- [9. Thứ tự thực thi: bức tranh tổng thể](#9-thứ-tự-thực-thi-bức-tranh-tổng-thể)

---

## 0. Dữ liệu mẫu

Một cửa hàng nhỏ có 4 bảng. Hãy nhìn kỹ các bảng này trước, vì mọi ví dụ phía dưới đều dựa vào chúng.

**`khach_hang`**: 5 khách. Bình **không có email**. Dũng và Anh **chưa mua gì**.

```sql
SELECT * FROM khach_hang;
```

**Kết quả:**

| khach_id | ten | thanh_pho | email | ngay_dang_ky |
| --- | --- | --- | --- | --- |
| 1 | An | HCM | an@gmail.com | 2024-01-03 |
| 2 | Bình | Hà Nội | NULL | 2024-01-15 |
| 3 | Chi | HCM | chi@yahoo.com | 2024-02-20 |
| 4 | Dũng | Đà Nẵng | dung@gmail.com | 2024-03-05 |
| 5 | Anh | Hà Nội | anh@gmail.com | 2024-03-18 |

**`don_hang`**: 6 đơn. Đơn 106 thuộc về **khách số 9, một khách không tồn tại** trong bảng `khach_hang` (dùng để minh họa JOIN).

```sql
SELECT * FROM don_hang;
```

**Kết quả:**

| don_id | khach_id | so_tien | ngay_mua |
| --- | --- | --- | --- |
| 101 | 1 | 200.00 | 2024-01-05 09:30:00 |
| 102 | 1 | 150.00 | 2024-02-10 14:00:00 |
| 103 | 2 | 300.00 | 2024-02-12 20:15:00 |
| 104 | 3 | 50.00 | 2024-03-01 08:00:00 |
| 105 | 1 | 120.00 | 2024-03-04 19:45:00 |
| 106 | 9 | 80.00 | 2024-03-06 10:00:00 |

**`san_pham`**: Giày và Bút **không có giảm giá** (`giam_gia` là NULL).

```sql
SELECT * FROM san_pham;
```

**Kết quả:**

| sp_id | ten | danh_muc | gia | giam_gia |
| --- | --- | --- | --- | --- |
| 1 | Áo | Thời trang | 100.00 | 20.00 |
| 2 | Giày | Thời trang | 300.00 | NULL |
| 3 | Sách | Giáo dục | 200.00 | 10.00 |
| 4 | Bút | Giáo dục | 20.00 | NULL |

**`nhan_vien`**: `quan_ly_id` trỏ tới `nv_id` của người quản lý. Hà là sếp lớn nhất nên **không có quản lý**.

```sql
SELECT * FROM nhan_vien;
```

**Kết quả:**

| nv_id | ten | quan_ly_id | luong |
| --- | --- | --- | --- |
| 1 | Hà | NULL | 3000 |
| 2 | Khoa | 1 | 2000 |
| 3 | Lan | 1 | 3500 |
| 4 | Minh | 2 | 1500 |

---

## 1. Truy vấn cơ bản

### SELECT: chọn cột

**Dùng để:** lấy ra những cột cần xem từ một bảng.

```sql
SELECT ten, thanh_pho
FROM khach_hang;
```

**Kết quả:**

| ten | thanh_pho |
| --- | --- |
| An | HCM |
| Bình | Hà Nội |
| Chi | HCM |
| Dũng | Đà Nẵng |
| Anh | Hà Nội |

💡 `SELECT *` lấy tất cả các cột. Chỉ nên dùng khi xem nhanh dữ liệu.

### DISTINCT: bỏ giá trị trùng

**Dùng để:** xem một cột có **những giá trị khác nhau nào**.

```sql
SELECT DISTINCT thanh_pho
FROM khach_hang;
```

**Kết quả:**

| thanh_pho |
| --- |
| Đà Nẵng |
| Hà Nội |
| HCM |

💡 5 khách nhưng chỉ có 3 thành phố, vì HCM và Hà Nội bị lặp lại.

### COUNT: đếm

**Dùng để:** đếm số rows, hoặc số giá trị khác NULL / khác nhau.

```sql
SELECT COUNT(*)                  AS so_khach,
       COUNT(email)              AS co_email,
       COUNT(DISTINCT thanh_pho) AS so_thanh_pho
FROM khach_hang;
```

**Kết quả:**

| so_khach | co_email | so_thanh_pho |
| --- | --- | --- |
| 5 | 4 | 3 |

💡 `COUNT(email)` ra 4 chứ không phải 5, vì **bỏ qua NULL** (Bình không có email).

### WHERE: lọc từng row

**Dùng để:** chỉ giữ những rows thỏa điều kiện.

```sql
SELECT don_id, khach_id, so_tien
FROM don_hang
WHERE so_tien >= 150;
```

**Kết quả:**

| don_id | khach_id | so_tien |
| --- | --- | --- |
| 101 | 1 | 200.00 |
| 102 | 1 | 150.00 |
| 103 | 2 | 300.00 |

**Kết hợp nhiều điều kiện bằng AND / OR** (nhớ thêm ngoặc khi trộn AND với OR):

```sql
SELECT ten, thanh_pho
FROM khach_hang
WHERE (thanh_pho = 'HCM' OR thanh_pho = 'Hà Nội')
  AND email IS NOT NULL;
```

**Kết quả:**

| ten | thanh_pho |
| --- | --- |
| An | HCM |
| Chi | HCM |
| Anh | Hà Nội |

### ORDER BY: sắp xếp

**Dùng để:** sắp xếp kết quả tăng dần (`ASC`, mặc định) hoặc giảm dần (`DESC`).

```sql
SELECT don_id, so_tien
FROM don_hang
ORDER BY so_tien DESC;
```

**Kết quả:**

| don_id | so_tien |
| --- | --- |
| 103 | 300.00 |
| 101 | 200.00 |
| 102 | 150.00 |
| 105 | 120.00 |
| 106 | 80.00 |
| 104 | 50.00 |

### LIMIT: lấy N rows đầu

**Dùng để:** lấy top N. Gần như luôn đi cùng `ORDER BY`.

```sql
SELECT don_id, so_tien
FROM don_hang
ORDER BY so_tien DESC
LIMIT 2;
```

**Kết quả:**

| don_id | so_tien |
| --- | --- |
| 103 | 300.00 |
| 101 | 200.00 |

💡 Đây là mẫu **"top 2 đơn hàng giá trị nhất"**.

### BETWEEN: lọc theo khoảng

**Dùng để:** lấy giá trị nằm trong một khoảng, **tính cả hai đầu mút**.

```sql
SELECT don_id, so_tien
FROM don_hang
WHERE so_tien BETWEEN 100 AND 200;
```

**Kết quả:**

| don_id | so_tien |
| --- | --- |
| 101 | 200.00 |
| 102 | 150.00 |
| 105 | 120.00 |

💡 200 và 150 đều được lấy, vì BETWEEN bao gồm cả hai đầu. Với cột thời gian, nên dùng `>= ... AND < ...` thay cho BETWEEN.

### IN: so với một danh sách

**Dùng để:** viết gọn cho nhiều điều kiện `=` nối bằng `OR`.

```sql
SELECT ten, thanh_pho
FROM khach_hang
WHERE thanh_pho IN ('Hà Nội', 'Đà Nẵng');
```

**Kết quả:**

| ten | thanh_pho |
| --- | --- |
| Bình | Hà Nội |
| Dũng | Đà Nẵng |
| Anh | Hà Nội |

### LIKE / ILIKE: tìm theo mẫu

**Dùng để:** tìm chuỗi theo mẫu. `%` = bất kỳ chuỗi nào, `_` = đúng 1 ký tự. `ILIKE` không phân biệt hoa thường.

```sql
SELECT ten, email
FROM khach_hang
WHERE email LIKE '%@gmail.com';
```

**Kết quả:**

| ten | email |
| --- | --- |
| An | an@gmail.com |
| Dũng | dung@gmail.com |
| Anh | anh@gmail.com |

```sql
SELECT ten
FROM khach_hang
WHERE ten ILIKE 'a%';
```

**Kết quả:**

| ten |
| --- |
| An |
| Anh |

💡 `ILIKE 'a%'` vẫn tìm ra "An" và "Anh" dù chữ A viết hoa.

### NULL: IS NULL / IS NOT NULL

**Dùng để:** tìm ô trống. **Không dùng được `= NULL`**.

```sql
SELECT ten
FROM khach_hang
WHERE email IS NULL;
```

**Kết quả:**

| ten |
| --- |
| Bình |

```sql
SELECT ten
FROM khach_hang
WHERE email = NULL;
```

**Kết quả:** *(0 row)*

| ten |
| --- |

💡 Viết `= NULL` **không báo lỗi nhưng ra 0 row**. Đây là bẫy rất hay gặp.

---

## 2. Gom nhóm

### Aggregate functions: gộp nhiều rows thành 1 giá trị

**Dùng để:** tính tổng, trung bình, lớn nhất, nhỏ nhất trên cả cột.

```sql
SELECT SUM(so_tien)           AS tong,
       ROUND(AVG(so_tien), 2) AS trung_binh,
       MIN(so_tien)           AS nho_nhat,
       MAX(so_tien)           AS lon_nhat
FROM don_hang;
```

**Kết quả:**

| tong | trung_binh | nho_nhat | lon_nhat |
| --- | --- | --- | --- |
| 900.00 | 150.00 | 50.00 | 300.00 |

### GROUP BY: tính cho từng nhóm

**Dùng để:** trả lời câu hỏi có chữ **"mỗi / từng / theo"**. Ví dụ: **mỗi khách** mua bao nhiêu đơn, tổng bao nhiêu tiền?

```sql
SELECT khach_id,
       COUNT(*)     AS so_don,
       SUM(so_tien) AS tong_tien
FROM don_hang
GROUP BY khach_id
ORDER BY khach_id;
```

**Kết quả:**

| khach_id | so_don | tong_tien |
| --- | --- | --- |
| 1 | 3 | 470.00 |
| 2 | 1 | 300.00 |
| 3 | 1 | 50.00 |
| 9 | 1 | 80.00 |

💡 Hình dung: các đơn được bỏ vào từng "rổ" theo `khach_id`, rồi mỗi rổ được tính `COUNT` và `SUM`. Khách 1 có 3 đơn: 200 + 150 + 120 = 470.

### HAVING: lọc các nhóm

**Dùng để:** lọc **sau khi** đã gom nhóm, theo kết quả aggregate. `WHERE` không làm được việc này.

```sql
SELECT khach_id, SUM(so_tien) AS tong_tien
FROM don_hang
GROUP BY khach_id
HAVING SUM(so_tien) > 200
ORDER BY khach_id;
```

**Kết quả:**

| khach_id | tong_tien |
| --- | --- |
| 1 | 470.00 |
| 2 | 300.00 |

**WHERE và HAVING trong cùng một câu:**

```sql
SELECT khach_id, COUNT(*) AS so_don_lon
FROM don_hang
WHERE so_tien >= 100          -- lọc từng ĐƠN trước
GROUP BY khach_id
HAVING COUNT(*) >= 2;         -- rồi lọc từng KHÁCH
```

**Kết quả:**

| khach_id | so_don_lon |
| --- | --- |
| 1 | 3 |

💡 Khách 1 có 3 đơn ≥ 100 nên được giữ lại. Khách 2 chỉ có 1 đơn nên bị loại.

---

## 3. Ghép bảng

![Sơ đồ Venn các loại JOIN](assets/join-types.svg)

*A = `khach_hang`, B = `don_hang`. Phần tô màu là những rows được trả về. Dòng "→" là kết quả với dữ liệu mẫu ở mục 0.*

### AS: đặt tên thay thế (alias)

**Dùng để:** đặt tên dễ hiểu cho cột tính toán, hoặc đặt tên ngắn cho bảng.

```sql
SELECT ten AS ten_san_pham,
       gia * 2 AS gia_gap_doi
FROM san_pham AS sp;
```

**Kết quả:**

| ten_san_pham | gia_gap_doi |
| --- | --- |
| Áo | 200.00 |
| Giày | 600.00 |
| Sách | 400.00 |
| Bút | 40.00 |

### INNER JOIN: chỉ lấy phần khớp ở cả hai bảng

**Dùng để:** ghép thêm thông tin từ bảng khác. Ví dụ: đơn hàng kèm **tên khách**.

```sql
SELECT d.don_id, k.ten, d.so_tien
FROM don_hang AS d
INNER JOIN khach_hang AS k ON d.khach_id = k.khach_id
ORDER BY d.don_id;
```

**Kết quả:**

| don_id | ten | so_tien |
| --- | --- | --- |
| 101 | An | 200.00 |
| 102 | An | 150.00 |
| 103 | Bình | 300.00 |
| 104 | Chi | 50.00 |
| 105 | An | 120.00 |

💡 Đơn 106 (khách 9 không tồn tại) **bị loại**. Dũng và Anh (chưa mua gì) **cũng không có mặt**.

### LEFT JOIN: giữ toàn bộ bảng bên trái

**Dùng để:** lấy **tất cả** khách hàng, ai có đơn thì kèm thông tin đơn.

```sql
SELECT k.ten, d.don_id, d.so_tien
FROM khach_hang AS k
LEFT JOIN don_hang AS d ON d.khach_id = k.khach_id
ORDER BY k.khach_id, d.don_id;
```

**Kết quả:**

| ten | don_id | so_tien |
| --- | --- | --- |
| An | 101 | 200.00 |
| An | 102 | 150.00 |
| An | 105 | 120.00 |
| Bình | 103 | 300.00 |
| Chi | 104 | 50.00 |
| Dũng | NULL | NULL |
| Anh | NULL | NULL |

💡 Dũng và Anh vẫn xuất hiện, phần đơn hàng của họ là **NULL**.

### LEFT JOIN + IS NULL: có ở A nhưng không có ở B

**Dùng để:** trả lời câu hỏi **"ai chưa từng…"**. Ví dụ: khách **chưa mua lần nào**.

```sql
SELECT k.ten
FROM khach_hang AS k
LEFT JOIN don_hang AS d ON d.khach_id = k.khach_id
WHERE d.don_id IS NULL;
```

**Kết quả:**

| ten |
| --- |
| Anh |
| Dũng |

### RIGHT JOIN: giữ toàn bộ bảng bên phải

**Dùng để:** giống LEFT JOIN nhưng giữ bảng **sau** chữ JOIN. Thực tế người ta thường đổi chỗ hai bảng rồi dùng LEFT JOIN.

```sql
SELECT d.don_id, d.khach_id, k.ten
FROM khach_hang AS k
RIGHT JOIN don_hang AS d ON d.khach_id = k.khach_id
ORDER BY d.don_id;
```

**Kết quả:**

| don_id | khach_id | ten |
| --- | --- | --- |
| 101 | 1 | An |
| 102 | 1 | An |
| 103 | 2 | Bình |
| 104 | 3 | Chi |
| 105 | 1 | An |
| 106 | 9 | NULL |

💡 Đơn 106 vẫn có mặt nhưng `ten` là NULL, vì khách 9 không tồn tại.

### FULL OUTER JOIN: lấy tất cả từ cả hai bên

**Dùng để:** đối chiếu hai bảng, xem cái gì khớp, cái gì bị lệch.

```sql
SELECT k.khach_id AS khach_trong_ds, k.ten, d.don_id, d.khach_id AS khach_tren_don
FROM khach_hang AS k
FULL OUTER JOIN don_hang AS d ON d.khach_id = k.khach_id
ORDER BY k.khach_id, d.don_id;
```

**Kết quả:**

| khach_trong_ds | ten | don_id | khach_tren_don |
| --- | --- | --- | --- |
| 1 | An | 101 | 1 |
| 1 | An | 102 | 1 |
| 1 | An | 105 | 1 |
| 2 | Bình | 103 | 2 |
| 3 | Chi | 104 | 3 |
| 4 | Dũng | NULL | NULL |
| 5 | Anh | NULL | NULL |
| NULL | NULL | 106 | 9 |

### FULL OUTER JOIN + IS NULL: chỉ lấy phần lệch

**Dùng để:** kiểm tra chất lượng dữ liệu: những dòng **chỉ có ở một bên**.

```sql
SELECT k.ten, d.don_id
FROM khach_hang AS k
FULL OUTER JOIN don_hang AS d ON d.khach_id = k.khach_id
WHERE k.khach_id IS NULL OR d.don_id IS NULL;
```

**Kết quả:**

| ten | don_id |
| --- | --- |
| NULL | 106 |
| Anh | NULL |
| Dũng | NULL |

💡 Kết quả gồm khách chưa có đơn (Dũng, Anh) và đơn "mồ côi" (106).

### UNION / UNION ALL: nối kết quả theo chiều dọc

**Dùng để:** chồng kết quả của hai câu SELECT lên nhau. `UNION` **bỏ trùng**, `UNION ALL` **giữ nguyên tất cả**.

```sql
SELECT khach_id FROM khach_hang
UNION
SELECT khach_id FROM don_hang
ORDER BY khach_id;
```

**Kết quả:**

| khach_id |
| --- |
| 1 |
| 2 |
| 3 |
| 4 |
| 5 |
| 9 |

```sql
SELECT 'khach_hang' AS nguon, khach_id FROM khach_hang WHERE khach_id <= 2
UNION ALL
SELECT 'don_hang', khach_id FROM don_hang WHERE khach_id <= 2;
```

**Kết quả:**

| nguon | khach_id |
| --- | --- |
| khach_hang | 1 |
| khach_hang | 2 |
| don_hang | 1 |
| don_hang | 1 |
| don_hang | 2 |
| don_hang | 1 |

💡 JOIN ghép **ngang** (thêm cột). UNION nối **dọc** (thêm rows).

---

## 4. Hàm ngày giờ, toán, chuỗi

### Thời gian hiện tại

**Dùng để:** lấy thời điểm đang chạy query. Kết quả **thay đổi mỗi lần chạy**, nên ở đây không in kết quả.

```sql
SELECT NOW();           -- ngày + giờ + múi giờ (TIMESTAMPTZ)
SELECT CURRENT_DATE;    -- chỉ ngày
SELECT CURRENT_TIME;    -- chỉ giờ
SELECT TIMEOFDAY();     -- dạng chuỗi dễ đọc
SHOW TIMEZONE;          -- múi giờ đang dùng
```

### EXTRACT: lấy một phần của ngày giờ

**Dùng để:** tách ra năm, tháng, quý, ngày, thứ trong tuần…

```sql
SELECT don_id, ngay_mua,
       EXTRACT(MONTH FROM ngay_mua)   AS thang,
       EXTRACT(QUARTER FROM ngay_mua) AS quy,
       EXTRACT(DAY FROM ngay_mua)     AS ngay_trong_thang,
       EXTRACT(DOW FROM ngay_mua)     AS thu_trong_tuan
FROM don_hang
WHERE don_id IN (101, 102, 105);
```

**Kết quả:**

| don_id | ngay_mua | thang | quy | ngay_trong_thang | thu_trong_tuan |
| --- | --- | --- | --- | --- | --- |
| 101 | 2024-01-05 09:30:00 | 1 | 1 | 5 | 5 |
| 102 | 2024-02-10 14:00:00 | 2 | 1 | 10 | 6 |
| 105 | 2024-03-04 19:45:00 | 3 | 1 | 4 | 1 |

💡 `DOW`: 0 = Chủ nhật, 1 = Thứ Hai, …, 6 = Thứ Bảy. Ngày 05/01/2024 là thứ Sáu nên ra 5.

### AGE: khoảng thời gian đã trôi qua

**Dùng để:** tính "đã bao lâu". `AGE(mốc_sau, mốc_trước)`. Nếu chỉ truyền 1 tham số thì mốc sau là ngày hiện tại.

```sql
SELECT ten, ngay_dang_ky,
       AGE('2024-12-31', ngay_dang_ky) AS da_dang_ky_duoc
FROM khach_hang;
```

**Kết quả:**

| ten | ngay_dang_ky | da_dang_ky_duoc |
| --- | --- | --- |
| An | 2024-01-03 | 11 mons 28 days |
| Bình | 2024-01-15 | 11 mons 16 days |
| Chi | 2024-02-20 | 10 mons 11 days |
| Dũng | 2024-03-05 | 9 mons 26 days |
| Anh | 2024-03-18 | 9 mons 13 days |

### TO_CHAR: định dạng ngày giờ thành chuỗi

**Dùng để:** hiển thị ngày theo định dạng mong muốn.

```sql
SELECT don_id,
       TO_CHAR(ngay_mua, 'DD/MM/YYYY')      AS kieu_viet_nam,
       TO_CHAR(ngay_mua, 'HH24:MI')         AS gio_phut,
       TO_CHAR(ngay_mua, 'FMDay, FMMonth')  AS ten_thu_thang
FROM don_hang
WHERE don_id IN (101, 103);
```

**Kết quả:**

| don_id | kieu_viet_nam | gio_phut | ten_thu_thang |
| --- | --- | --- | --- |
| 101 | 05/01/2024 | 09:30 | Friday, January |
| 103 | 12/02/2024 | 20:15 | Monday, February |

💡 `MM` là tháng, `MI` là phút. `FM` bỏ khoảng trắng thừa sau tên thứ / tên tháng.

### DATE_TRUNC: làm tròn thời gian để gom nhóm

**Dùng để:** tính doanh thu **theo tháng**, theo ngày…

```sql
SELECT DATE_TRUNC('month', ngay_mua) AS thang,
       SUM(so_tien)                  AS doanh_thu
FROM don_hang
GROUP BY 1
ORDER BY 1;
```

**Kết quả:**

| thang | doanh_thu |
| --- | --- |
| 2024-01-01 00:00:00 | 200.00 |
| 2024-02-01 00:00:00 | 450.00 |
| 2024-03-01 00:00:00 | 250.00 |

### Phép toán

**Dùng để:** tính toán trên cột: `+ - * /`, `%` (chia lấy dư), `ROUND`…

```sql
SELECT ten, gia, giam_gia,
       gia - giam_gia                      AS gia_sau_giam,
       ROUND(giam_gia / gia * 100, 1)      AS phan_tram_giam
FROM san_pham;
```

**Kết quả:**

| ten | gia | giam_gia | gia_sau_giam | phan_tram_giam |
| --- | --- | --- | --- | --- |
| Áo | 100.00 | 20.00 | 80.00 | 20.0 |
| Giày | 300.00 | NULL | NULL | NULL |
| Sách | 200.00 | 10.00 | 190.00 | 5.0 |
| Bút | 20.00 | NULL | NULL | NULL |

💡 Giày và Bút ra **NULL**, vì `300 - NULL = NULL`. Cách sửa nằm ở mục [COALESCE](#coalesce-thay-null-bằng-giá-trị-khác).

### Hàm chuỗi

**Dùng để:** nối chuỗi, đổi hoa thường, cắt chuỗi, đo độ dài…

```sql
SELECT ten,
       LENGTH(ten)                                     AS do_dai,
       UPPER(ten)                                      AS viet_hoa,
       ten || ' - ' || thanh_pho                       AS ten_va_tp,
       LOWER(LEFT(ten, 1)) || khach_id || '@shop.vn'   AS email_moi
FROM khach_hang;
```

**Kết quả:**

| ten | do_dai | viet_hoa | ten_va_tp | email_moi |
| --- | --- | --- | --- | --- |
| An | 2 | AN | An - HCM | a1@shop.vn |
| Bình | 4 | BÌNH | Bình - Hà Nội | b2@shop.vn |
| Chi | 3 | CHI | Chi - HCM | c3@shop.vn |
| Dũng | 4 | DŨNG | Dũng - Đà Nẵng | d4@shop.vn |
| Anh | 3 | ANH | Anh - Hà Nội | a5@shop.vn |

---

## 5. Subquery và self-join

### Subquery trả về 1 giá trị

**Dùng để:** so sánh với một con số tính từ chính dữ liệu. Ví dụ: đơn hàng **lớn hơn mức trung bình**.

```sql
SELECT don_id, so_tien
FROM don_hang
WHERE so_tien > (SELECT AVG(so_tien) FROM don_hang);
```

**Kết quả:**

| don_id | so_tien |
| --- | --- |
| 101 | 200.00 |
| 103 | 300.00 |

💡 Subquery trong ngoặc chạy trước, ra trung bình là 150. Sau đó câu ngoài lọc các đơn > 150.

### Subquery trả về nhiều giá trị: IN

**Dùng để:** lọc theo một danh sách lấy từ bảng khác. Ví dụ: khách **có ít nhất một đơn từ 150 trở lên**.

```sql
SELECT ten
FROM khach_hang
WHERE khach_id IN (SELECT khach_id FROM don_hang WHERE so_tien >= 150);
```

**Kết quả:**

| ten |
| --- |
| An |
| Bình |

### EXISTS / NOT EXISTS

**Dùng để:** kiểm tra "có tồn tại ít nhất một dòng liên quan hay không".

```sql
SELECT k.ten
FROM khach_hang AS k
WHERE NOT EXISTS (
    SELECT 1 FROM don_hang AS d
    WHERE d.khach_id = k.khach_id
);
```

**Kết quả:**

| ten |
| --- |
| Anh |
| Dũng |

💡 Cùng kết quả với LEFT JOIN + IS NULL ở mục 3: những khách chưa mua lần nào.

### Self-join: một bảng JOIN với chính nó

**Dùng để:** so sánh các rows trong cùng một bảng. Ví dụ: mỗi nhân viên kèm **tên quản lý**.

```sql
SELECT nv.ten AS nhan_vien, ql.ten AS quan_ly
FROM nhan_vien AS nv
LEFT JOIN nhan_vien AS ql ON nv.quan_ly_id = ql.nv_id
ORDER BY nv.nv_id;
```

**Kết quả:**

| nhan_vien | quan_ly |
| --- | --- |
| Hà | NULL |
| Khoa | Hà |
| Lan | Hà |
| Minh | Khoa |

**Bài phỏng vấn kinh điển:** nhân viên có lương **cao hơn quản lý của mình**.

```sql
SELECT nv.ten, nv.luong, ql.ten AS quan_ly, ql.luong AS luong_quan_ly
FROM nhan_vien AS nv
JOIN nhan_vien AS ql ON nv.quan_ly_id = ql.nv_id
WHERE nv.luong > ql.luong;
```

**Kết quả:**

| ten | luong | quan_ly | luong_quan_ly |
| --- | --- | --- | --- |
| Lan | 3500 | Hà | 3000 |

---

## 6. Tạo và thay đổi bảng

> Các ví dụ trong mục này đều được chạy rồi **hủy (rollback)**, nên dữ liệu mẫu không bị thay đổi.

### Data types: chọn kiểu dữ liệu

| Dữ liệu | Kiểu nên dùng | Vì sao |
| --- | --- | --- |
| ID tự tăng | `SERIAL` | Tự sinh 1, 2, 3… |
| Số lượng, tuổi | `INTEGER` / `SMALLINT` | Số nguyên |
| Tiền | `NUMERIC(10, 2)` | Chính xác tuyệt đối, không sai số |
| Tên, email | `VARCHAR(n)` / `TEXT` | Chuỗi |
| Số điện thoại, CCCD | `VARCHAR(20)` | Không tính toán, giữ được số 0 ở đầu |
| Đúng / sai | `BOOLEAN` | |
| Ngày / ngày giờ | `DATE` / `TIMESTAMP` / `TIMESTAMPTZ` | |

```sql
SELECT '0912345678'::VARCHAR AS luu_dang_chuoi,
       '0912345678'::BIGINT  AS luu_dang_so;
```

**Kết quả:**

| luu_dang_chuoi | luu_dang_so |
| --- | --- |
| 0912345678 | 912345678 |

💡 Lưu số điện thoại bằng kiểu số thì **mất số 0 ở đầu**.

### CREATE TABLE + PRIMARY KEY + FOREIGN KEY + constraints

**Dùng để:** tạo bảng mới với các quy tắc bảo vệ dữ liệu.

```sql
CREATE TABLE lop (
    lop_id  SERIAL PRIMARY KEY,                -- PK: không trùng, không NULL
    ten_lop VARCHAR(20) UNIQUE NOT NULL        -- không trùng, bắt buộc có
);

CREATE TABLE sinh_vien (
    sv_id   SERIAL PRIMARY KEY,
    ho_ten  VARCHAR(50) NOT NULL,
    email   VARCHAR(100) UNIQUE,
    diem    NUMERIC(4, 2) CHECK (diem BETWEEN 0 AND 10),   -- CHECK: điểm từ 0 đến 10
    lop_id  INTEGER REFERENCES lop(lop_id)                  -- FK: phải là lớp có thật
);

INSERT INTO lop (ten_lop) VALUES ('21CĐT1'), ('21CĐT2');
INSERT INTO sinh_vien (ho_ten, email, diem, lop_id)
VALUES ('Nguyễn An', 'an@tdtu.vn', 8.5, 1),
       ('Trần Bình', 'binh@tdtu.vn', 7.0, 2);

SELECT * FROM sinh_vien;
```

**Kết quả:**

| sv_id | ho_ten | email | diem | lop_id |
| --- | --- | --- | --- | --- |
| 1 | Nguyễn An | an@tdtu.vn | 8.50 | 1 |
| 2 | Trần Bình | binh@tdtu.vn | 7.00 | 2 |

💡 Không cần điền `sv_id`, vì `SERIAL` tự sinh.

**Constraint chặn dữ liệu sai:** mỗi lệnh bên dưới đều bị từ chối.

```sql
CREATE TABLE lop (lop_id SERIAL PRIMARY KEY, ten_lop VARCHAR(20) UNIQUE NOT NULL);
CREATE TABLE sinh_vien (sv_id SERIAL PRIMARY KEY, ho_ten VARCHAR(50) NOT NULL,
                        diem NUMERIC(4,2) CHECK (diem BETWEEN 0 AND 10),
                        lop_id INTEGER REFERENCES lop(lop_id));
INSERT INTO lop (ten_lop) VALUES ('21CĐT1');

INSERT INTO sinh_vien (ho_ten, diem, lop_id) VALUES ('Lê Chi', 8, 99);   -- lớp 99 không tồn tại
```

**Kết quả:** ❌ `ERROR:  insert or update on table "sinh_vien" violates foreign key constraint "sinh_vien_lop_id_fkey"`

```sql
CREATE TABLE sinh_vien (sv_id SERIAL PRIMARY KEY, ho_ten VARCHAR(50) NOT NULL,
                        diem NUMERIC(4,2) CHECK (diem BETWEEN 0 AND 10));
INSERT INTO sinh_vien (ho_ten, diem) VALUES ('Lê Chi', 12);   -- điểm 12 > 10
```

**Kết quả:** ❌ `ERROR:  new row for relation "sinh_vien" violates check constraint "sinh_vien_diem_check"`

```sql
CREATE TABLE sinh_vien (sv_id SERIAL PRIMARY KEY, ho_ten VARCHAR(50) NOT NULL);
INSERT INTO sinh_vien (ho_ten) VALUES (NULL);   -- thiếu họ tên
```

**Kết quả:** ❌ `ERROR:  null value in column "ho_ten" of relation "sinh_vien" violates not-null constraint`

### INSERT: thêm rows

**Dùng để:** thêm dữ liệu mới. Luôn ghi rõ danh sách cột.

```sql
INSERT INTO san_pham (sp_id, ten, danh_muc, gia, giam_gia)
VALUES (5, 'Mũ', 'Thời trang', 80, NULL),
       (6, 'Vở', 'Giáo dục',   15, 2)
RETURNING *;
```

**Kết quả:**

| sp_id | ten | danh_muc | gia | giam_gia |
| --- | --- | --- | --- | --- |
| 5 | Mũ | Thời trang | 80.00 | NULL |
| 6 | Vở | Giáo dục | 15.00 | 2.00 |

💡 `RETURNING *` hiện ngay những rows vừa thêm, không cần chạy SELECT lại.

### UPDATE: sửa dữ liệu

**Dùng để:** thay đổi giá trị của các rows đang có. **Luôn có WHERE.**

```sql
UPDATE san_pham
SET gia = gia * 1.1           -- tăng giá 10%
WHERE danh_muc = 'Giáo dục'
RETURNING ten, gia;
```

**Kết quả:**

| ten | gia |
| --- | --- |
| Sách | 220.00 |
| Bút | 22.00 |

### DELETE: xóa rows

**Dùng để:** xóa những rows thỏa điều kiện. **Luôn có WHERE.**

```sql
DELETE FROM don_hang
WHERE khach_id NOT IN (SELECT khach_id FROM khach_hang)   -- xóa đơn "mồ côi"
RETURNING *;
```

**Kết quả:**

| don_id | khach_id | so_tien | ngay_mua |
| --- | --- | --- | --- |
| 106 | 9 | 80.00 | 2024-03-06 10:00:00 |

### ALTER TABLE: sửa cấu trúc bảng

**Dùng để:** thêm, xóa, đổi tên cột; thêm hoặc bỏ constraint, mà không cần tạo lại bảng.

```sql
ALTER TABLE khach_hang ADD COLUMN so_dien_thoai VARCHAR(20);
ALTER TABLE khach_hang RENAME COLUMN thanh_pho TO tinh_thanh;

SELECT * FROM khach_hang WHERE khach_id <= 2;
```

**Kết quả:**

| khach_id | ten | tinh_thanh | email | ngay_dang_ky | so_dien_thoai |
| --- | --- | --- | --- | --- | --- |
| 1 | An | HCM | an@gmail.com | 2024-01-03 | NULL |
| 2 | Bình | Hà Nội | NULL | 2024-01-15 | NULL |

### DROP: xóa cột hoặc xóa cả bảng

**Dùng để:** xóa hẳn một cột (`ALTER TABLE ... DROP COLUMN`) hoặc cả bảng (`DROP TABLE`).

```sql
ALTER TABLE khach_hang DROP COLUMN email;
SELECT * FROM khach_hang WHERE khach_id <= 2;
```

**Kết quả:**

| khach_id | ten | thanh_pho | ngay_dang_ky |
| --- | --- | --- | --- |
| 1 | An | HCM | 2024-01-03 |
| 2 | Bình | Hà Nội | 2024-01-15 |

```sql
DROP TABLE IF EXISTS bang_tam;          -- xóa cả bảng, không lỗi nếu bảng không tồn tại
```

| Lệnh | Xóa gì | Bảng còn không? |
| --- | --- | --- |
| `DELETE FROM t WHERE ...` | Một số rows | ✅ |
| `TRUNCATE t` | Tất cả rows | ✅ |
| `ALTER TABLE t DROP COLUMN c` | Một cột | ✅ |
| `DROP TABLE t` | Cả bảng | ❌ |

### CHECK: điều kiện tự đặt

**Dùng để:** buộc giá trị phải thỏa một điều kiện, kể cả so sánh giữa hai cột.

```sql
ALTER TABLE san_pham
ADD CONSTRAINT giam_gia_hop_le CHECK (giam_gia < gia);

UPDATE san_pham SET giam_gia = 500 WHERE ten = 'Áo';   -- giảm 500 cho món giá 100
```

**Kết quả:** ❌ `ERROR:  new row for relation "san_pham" violates check constraint "giam_gia_hop_le"`

---

## 7. Biểu thức điều kiện

### CASE: IF / ELSE trong SQL

**Dùng để:** gắn nhãn theo điều kiện. Ví dụ: phân hạng đơn hàng theo giá trị.

```sql
SELECT don_id, so_tien,
       CASE
           WHEN so_tien >= 200 THEN 'Lớn'
           WHEN so_tien >= 100 THEN 'Vừa'
           ELSE 'Nhỏ'
       END AS hang_don
FROM don_hang;
```

**Kết quả:**

| don_id | so_tien | hang_don |
| --- | --- | --- |
| 101 | 200.00 | Lớn |
| 102 | 150.00 | Vừa |
| 103 | 300.00 | Lớn |
| 104 | 50.00 | Nhỏ |
| 105 | 120.00 | Vừa |
| 106 | 80.00 | Nhỏ |

💡 CASE dừng ở **WHEN đầu tiên đúng**. Đơn 200 thỏa cả `>= 200` lẫn `>= 100`, nên được gán là 'Lớn'.

**CASE expression** (chỉ so sánh bằng):

```sql
SELECT ten,
       CASE thanh_pho
           WHEN 'HCM'    THEN 'Miền Nam'
           WHEN 'Hà Nội' THEN 'Miền Bắc'
           ELSE 'Miền Trung'
       END AS mien
FROM khach_hang;
```

**Kết quả:**

| ten | mien |
| --- | --- |
| An | Miền Nam |
| Bình | Miền Bắc |
| Chi | Miền Nam |
| Dũng | Miền Trung |
| Anh | Miền Bắc |

**SUM + CASE (pivot):** đếm theo nhóm, mỗi nhóm thành một cột.

```sql
SELECT SUM(CASE WHEN thanh_pho = 'HCM'     THEN 1 ELSE 0 END) AS hcm,
       SUM(CASE WHEN thanh_pho = 'Hà Nội'  THEN 1 ELSE 0 END) AS ha_noi,
       SUM(CASE WHEN thanh_pho = 'Đà Nẵng' THEN 1 ELSE 0 END) AS da_nang
FROM khach_hang;
```

**Kết quả:**

| hcm | ha_noi | da_nang |
| --- | --- | --- |
| 2 | 2 | 1 |

### COALESCE: thay NULL bằng giá trị khác

**Dùng để:** trả về giá trị **khác NULL đầu tiên**. Hay dùng nhất: `COALESCE(cot, 0)`.

```sql
SELECT ten, gia, giam_gia,
       gia - COALESCE(giam_gia, 0)            AS gia_sau_giam,
       COALESCE(giam_gia::TEXT, 'Không giảm') AS ghi_chu
FROM san_pham;
```

**Kết quả:**

| ten | gia | giam_gia | gia_sau_giam | ghi_chu |
| --- | --- | --- | --- | --- |
| Áo | 100.00 | 20.00 | 80.00 | 20.00 |
| Giày | 300.00 | NULL | 300.00 | Không giảm |
| Sách | 200.00 | 10.00 | 190.00 | 10.00 |
| Bút | 20.00 | NULL | 20.00 | Không giảm |

💡 So với mục "Phép toán" ở trên: Giày và Bút giờ đã có giá sau giảm, không còn NULL.

**LEFT JOIN + COALESCE:** khách chưa mua thì hiện 0 thay vì NULL.

```sql
SELECT k.ten, COALESCE(SUM(d.so_tien), 0) AS tong_chi_tieu
FROM khach_hang AS k
LEFT JOIN don_hang AS d ON d.khach_id = k.khach_id
GROUP BY k.khach_id, k.ten
ORDER BY k.khach_id;
```

**Kết quả:**

| ten | tong_chi_tieu |
| --- | --- |
| An | 470.00 |
| Bình | 300.00 |
| Chi | 50.00 |
| Dũng | 0 |
| Anh | 0 |

### CAST / `::`: đổi kiểu dữ liệu

**Dùng để:** chuyển kiểu để tính toán hoặc dùng được hàm của kiểu khác.

```sql
SELECT 5 / 2                   AS chia_so_nguyen,
       5::NUMERIC / 2          AS sau_khi_ep_kieu,
       CAST('2024-03-06' AS DATE) AS chuoi_thanh_ngay,
       LENGTH(12345::TEXT)     AS so_chu_so,
       2.7::INTEGER            AS lam_tron;
```

**Kết quả:**

| chia_so_nguyen | sau_khi_ep_kieu | chuoi_thanh_ngay | so_chu_so | lam_tron |
| --- | --- | --- | --- | --- |
| 2 | 2.5000000000000000 | 2024-03-06 | 5 | 3 |

💡 PostgreSQL hiển thị `2.5000000000000000` (nhiều chữ số thập phân), dùng `ROUND(..., 2)` nếu muốn gọn. `5 / 2 = 2` vì là phép chia **số nguyên**. Ép một vế sang `NUMERIC` thì ra 2.5. Ép 2.7 sang INTEGER là **làm tròn** thành 3, không phải cắt bỏ.

```sql
SELECT CAST('năm' AS INTEGER);
```

**Kết quả:** ❌ `ERROR:  invalid input syntax for type integer: "năm"`

### NULLIF: biến một giá trị thành NULL

**Dùng để:** tránh lỗi chia cho 0 (`a / NULLIF(b, 0)`), hoặc đổi chuỗi rỗng `''` thành NULL.

```sql
SELECT SUM(CASE WHEN thanh_pho = 'HCM' THEN 1 ELSE 0 END) /
       SUM(CASE WHEN thanh_pho = 'Cần Thơ' THEN 1 ELSE 0 END) AS ti_le
FROM khach_hang;
```

**Kết quả:** ❌ `ERROR:  division by zero`

```sql
SELECT SUM(CASE WHEN thanh_pho = 'HCM' THEN 1 ELSE 0 END) /
       NULLIF(SUM(CASE WHEN thanh_pho = 'Cần Thơ' THEN 1 ELSE 0 END), 0) AS ti_le
FROM khach_hang;
```

**Kết quả:**

| ti_le |
| --- |
| NULL |

💡 Không có khách nào ở Cần Thơ nên mẫu số bằng 0. Có NULLIF thì ra **NULL** thay vì làm cả query bị lỗi.

### VIEW: lưu câu query thành bảng ảo

**Dùng để:** đặt tên cho một câu query hay dùng, rồi gọi lại như một bảng.

```sql
CREATE VIEW doanh_thu_khach AS
SELECT k.ten, COUNT(d.don_id) AS so_don, COALESCE(SUM(d.so_tien), 0) AS tong_tien
FROM khach_hang AS k
LEFT JOIN don_hang AS d ON d.khach_id = k.khach_id
GROUP BY k.khach_id, k.ten;

SELECT * FROM doanh_thu_khach
WHERE so_don > 0
ORDER BY tong_tien DESC;
```

**Kết quả:**

| ten | so_don | tong_tien |
| --- | --- | --- |
| An | 3 | 470.00 |
| Bình | 1 | 300.00 |
| Chi | 1 | 50.00 |

💡 View **không lưu dữ liệu**, chỉ lưu câu query. Mỗi lần gọi, câu query được chạy lại trên dữ liệu mới nhất.

```sql
CREATE OR REPLACE VIEW doanh_thu_khach AS ...;   -- sửa (chỉ được thêm cột vào cuối)
ALTER VIEW doanh_thu_khach RENAME TO dt_khach;    -- đổi tên
DROP VIEW IF EXISTS dt_khach;                     -- xóa view (không mất dữ liệu bảng gốc)
```

---

## 8. Import / Export và Python

### Import / Export file CSV

**Dùng để:** nạp dữ liệu từ file CSV vào bảng **đã tạo sẵn**, hoặc xuất bảng ra file.

```sql
-- 1. Tạo bảng khớp với các cột trong file (import KHÔNG tự tạo bảng)
CREATE TABLE simple (a INTEGER, b INTEGER, c INTEGER);

-- 2a. Bấm chuột: chuột phải bảng → Import/Export Data → Import → chọn file, Header = Yes, Delimiter = ,
-- 2b. Hoặc dùng lệnh:
COPY simple FROM 'C:/data/simple_table.csv' WITH (FORMAT csv, HEADER true);

-- Xuất ra file
COPY simple TO 'C:/data/simple_export.csv' WITH (FORMAT csv, HEADER true);
```

```text
simple_table.csv          bảng simple sau khi import
a,b,c                     | a | b | c |
1,2,3          ───►       | 1 | 2 | 3 |
4,5,6                     | 4 | 5 | 6 |
7,8,9                     | 7 | 8 | 9 |
```

### Python + psycopg2

**Dùng để:** chạy SQL từ code Python. Đây là cầu nối giữa SQL và pipeline dữ liệu.

```python
import os
import psycopg2

conn = psycopg2.connect(
    host="localhost", dbname="learning", user="postgres",
    password=os.getenv("PG_PASSWORD"),          # không viết mật khẩu thẳng trong code
)
cur = conn.cursor()

# Đọc dữ liệu: truyền giá trị bằng %s (chống SQL injection)
cur.execute("SELECT ten, so_tien FROM don_hang d JOIN khach_hang k USING (khach_id) WHERE so_tien >= %s", (150,))
print(cur.fetchall())
# [('An', Decimal('200.00')), ('An', Decimal('150.00')), ('Bình', Decimal('300.00'))]

# Ghi dữ liệu: nhớ commit()
cur.execute("INSERT INTO khach_hang (khach_id, ten) VALUES (%s, %s)", (6, "Giang"))
conn.commit()

conn.close()
```

💡 Ba điều phải nhớ: dùng `%s` thay vì ghép chuỗi, `commit()` sau khi INSERT / UPDATE / DELETE, và đọc mật khẩu từ biến môi trường.

---

## 9. Thứ tự thực thi: bức tranh tổng thể

Thứ tự **viết** khác với thứ tự PostgreSQL **chạy**:

```text
Thứ tự viết:   SELECT → FROM → WHERE → GROUP BY → HAVING → ORDER BY → LIMIT
Thứ tự chạy:   FROM/JOIN → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT

  ① FROM / JOIN  : lấy bảng, ghép bảng
  ② WHERE        : lọc từng row
  ③ GROUP BY     : bỏ các row vào từng "rổ"
  ④ HAVING       : lọc từng rổ
  ⑤ SELECT       : chọn cột, tính toán, đặt alias
  ⑥ ORDER BY     : sắp xếp (dùng được alias)
  ⑦ LIMIT        : cắt lấy N rows
```

Một câu dùng đủ cả 7 bước:

```sql
SELECT k.thanh_pho,
       COUNT(*)          AS so_don,
       SUM(d.so_tien)    AS doanh_thu
FROM don_hang AS d
JOIN khach_hang AS k ON k.khach_id = d.khach_id     -- ①
WHERE d.ngay_mua >= '2024-02-01'                      -- ② chỉ tính đơn từ tháng 2
GROUP BY k.thanh_pho                                  -- ③
HAVING SUM(d.so_tien) >= 100                          -- ④
ORDER BY doanh_thu DESC                               -- ⑥ dùng alias được
LIMIT 5;                                              -- ⑦
```

**Kết quả:**

| thanh_pho | so_don | doanh_thu |
| --- | --- | --- |
| HCM | 3 | 320.00 |
| Hà Nội | 1 | 300.00 |

💡 Vì SELECT (bước ⑤) chạy **sau** WHERE và HAVING, nên alias như `doanh_thu` **không dùng được** trong WHERE / HAVING, nhưng **dùng được** trong ORDER BY.

---

## Phụ lục: tạo dữ liệu mẫu

Copy toàn bộ đoạn này vào pgAdmin để tự chạy lại mọi ví dụ trong cẩm nang:

```sql
CREATE TABLE khach_hang (
    khach_id     INTEGER PRIMARY KEY,
    ten          VARCHAR(50),
    thanh_pho    VARCHAR(50),
    email        VARCHAR(100),
    ngay_dang_ky DATE
);
INSERT INTO khach_hang VALUES
 (1, 'An',   'HCM',     'an@gmail.com',   '2024-01-03'),
 (2, 'Bình', 'Hà Nội',  NULL,             '2024-01-15'),
 (3, 'Chi',  'HCM',     'chi@yahoo.com',  '2024-02-20'),
 (4, 'Dũng', 'Đà Nẵng', 'dung@gmail.com', '2024-03-05'),
 (5, 'Anh',  'Hà Nội',  'anh@gmail.com',  '2024-03-18');

CREATE TABLE don_hang (
    don_id   INTEGER PRIMARY KEY,
    khach_id INTEGER,
    so_tien  NUMERIC(10, 2),
    ngay_mua TIMESTAMP
);
INSERT INTO don_hang VALUES
 (101, 1, 200, '2024-01-05 09:30'),
 (102, 1, 150, '2024-02-10 14:00'),
 (103, 2, 300, '2024-02-12 20:15'),
 (104, 3,  50, '2024-03-01 08:00'),
 (105, 1, 120, '2024-03-04 19:45'),
 (106, 9,  80, '2024-03-06 10:00');

CREATE TABLE san_pham (
    sp_id     INTEGER PRIMARY KEY,
    ten       VARCHAR(50),
    danh_muc  VARCHAR(50),
    gia       NUMERIC(10, 2),
    giam_gia  NUMERIC(10, 2)
);
INSERT INTO san_pham VALUES
 (1, 'Áo',   'Thời trang', 100, 20),
 (2, 'Giày', 'Thời trang', 300, NULL),
 (3, 'Sách', 'Giáo dục',   200, 10),
 (4, 'Bút',  'Giáo dục',    20, NULL);

CREATE TABLE nhan_vien (
    nv_id      INTEGER PRIMARY KEY,
    ten        VARCHAR(50),
    quan_ly_id INTEGER,
    luong      INTEGER
);
INSERT INTO nhan_vien VALUES
 (1, 'Hà',   NULL, 3000),
 (2, 'Khoa', 1,    2000),
 (3, 'Lan',  1,    3500),
 (4, 'Minh', 2,    1500);
```
