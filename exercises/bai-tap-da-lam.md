# 🏋️ Bài tập đã làm

Lời giải các bài tập đã làm trong quá trình học, kèm lỗi đã gặp và bài học rút ra.

## dvdrental (challenge trong khóa học)

### Gửi email khuyến mãi cho khách hàng

```sql
SELECT first_name, last_name, email
FROM customer;
```

### Có bao nhiêu payment diễn ra vào thứ Hai? → 2948

```sql
SELECT COUNT(*)
FROM payment
WHERE EXTRACT(DOW FROM payment_date) = 1;   -- DOW: 0 = CN, 1 = T2
```

- `DAY` là ngày trong tháng, `DOW` mới là thứ trong tuần.
- Cách khác: `TO_CHAR(payment_date, 'FMDay') = 'Monday'`. Phải có `FM`, nếu không `'Day'` trả về `'Monday   '` (thừa khoảng trắng) và query ra 0.

## pgexercises (schema `cd`)

> Bảng nằm trong schema `cd`, nên phải viết `cd.members`, `cd.facilities`, `cd.bookings`.

### Facilities thu phí hội viên, phí nhỏ hơn 1/50 chi phí bảo trì tháng

```sql
SELECT facid, name, membercost, monthlymaintenance
FROM cd.facilities
WHERE membercost > 0
  AND membercost < monthlymaintenance / 50;
```

### Hội viên tham gia từ đầu tháng 9/2012 trở đi

```sql
SELECT memid, surname, firstname, joindate
FROM cd.members
WHERE joindate >= '2012-09-01';
```

- So sánh trực tiếp với mốc thời gian, không tách năm/tháng bằng `EXTRACT` (dễ sót các năm sau và không dùng được index).

### 10 họ đầu tiên, không trùng

```sql
SELECT DISTINCT surname
FROM cd.members
ORDER BY surname
LIMIT 10;
```

- Lỗi đã gặp: viết `FROM members` (thiếu schema) → `relation "members" does not exist`.

### Giờ bắt đầu các booking sân tennis ngày 2012-09-21

```sql
SELECT b.starttime AS start, f.name AS name
FROM cd.bookings AS b
INNER JOIN cd.facilities AS f ON b.facid = f.facid
WHERE b.starttime >= '2012-09-21'
  AND b.starttime <  '2012-09-22'
  AND f.name LIKE 'Tennis Court%'
ORDER BY b.starttime;
```

- Lỗi đã gặp: thiếu điều kiện "tennis" → lấy thừa mọi facility.
- Lỗi đã gặp: `LIKE '%Tennis%'` khớp nhầm cả **Table Tennis**. Dùng `'Tennis Court%'`.

### Giờ bắt đầu các booking của hội viên tên David Farrell

```sql
SELECT b.starttime
FROM cd.bookings AS b
INNER JOIN cd.members AS m ON b.memid = m.memid
WHERE m.firstname = 'David'
  AND m.surname = 'Farrell';
```

Cách khác bằng subquery (có thể có nhiều người cùng tên nên dùng `IN`):

```sql
SELECT starttime
FROM cd.bookings
WHERE memid IN (
    SELECT memid FROM cd.members
    WHERE firstname = 'David' AND surname = 'Farrell'
);
```

## Assessment Test 3: tạo bảng `teachers`

```sql
CREATE TABLE teachers (
    teacher_id      SERIAL PRIMARY KEY,
    first_name      VARCHAR(45) NOT NULL,
    last_name       VARCHAR(45) NOT NULL,
    homeroom_number SMALLINT,          -- số phòng thuần số, nhỏ; có chữ (A101) thì dùng VARCHAR
    department      VARCHAR(45),
    email           VARCHAR(250) UNIQUE,   -- VARCHAR(20) quá ngắn cho email
    phone           VARCHAR(20) UNIQUE     -- chuỗi: giữ số 0 đầu, có +84, không tính toán
);
```

Cách chọn data type cho mỗi cột:

1. Là chữ hay số? Có tính toán trên nó không?
2. Dài tối đa bao nhiêu? Ước lượng rộng tay.
3. Có bắt buộc phải có không? → `NOT NULL`.
4. Có được trùng với người khác không? → `UNIQUE`.

## 📌 Bài tự luyện (chưa làm)

Viết `CREATE TABLE` cho hệ thống đăng ký môn học:

- `sinh_vien`: mssv (PK, tự tăng), họ tên (bắt buộc), email (không trùng, bắt buộc), ngày sinh.
- `mon_hoc`: mã môn (PK, tự tăng), tên môn (không trùng, bắt buộc), số tín chỉ (bắt buộc, từ 1 đến 4).
- `dang_ky`: mssv (FK), mã môn (FK), ngày đăng ký, điểm. Một sinh viên không được đăng ký trùng một môn.
