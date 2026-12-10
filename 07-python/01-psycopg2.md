# 📝 Lecture: PostgreSQL với Python (psycopg2)

## 1. psycopg2 là gì?

- **psycopg2** là thư viện Python dùng để **kết nối và chạy SQL trên PostgreSQL** từ code Python.
- Giảng viên dùng **Jupyter Notebook** để minh họa, nhưng dùng IDE nào cũng được (VS Code, PyCharm…).
- Cài đặt (xem lecture trước):

```bash
pip install psycopg2-binary
```

## 2. Bốn bước cơ bản

```py
import psycopg2 as pg2

# 1. Kết nối tới database
secret = 'mat_khau_cua_ban'
conn = pg2.connect(database='dvdrental', user='postgres', password=secret)

# 2. Tạo cursor
cur = conn.cursor()

# 3. Chạy câu SQL
cur.execute('SELECT * FROM payment')

# 4. Lấy kết quả
cur.fetchone()       # 1 row đầu tiên → tuple
cur.fetchmany(10)    # 10 rows tiếp theo → list các tuple
cur.fetchall()       # tất cả rows còn lại (cẩn thận với bảng lớn!)

# 5. Đóng kết nối khi xong
conn.close()
```

| Thành phần | Ý nghĩa |
| --- | --- |
| `pg2.connect(...)` | Mở kết nối. Cần `database`, `user` (mặc định là `postgres`), `password` (đặt lúc cài PostgreSQL) |
| `conn.cursor()` | **Cursor**: "con trỏ" dùng để duyệt qua các records, giống một iterator |
| `cur.execute('...')` | Gửi **câu SQL dạng chuỗi** tới database |
| `fetchone / fetchmany(n) / fetchall` | Lấy 1 / n / tất cả rows của kết quả |
| `conn.close()` | Đóng kết nối |

## 3. Dữ liệu trả về

- Trả về dạng **list các tuple**, mỗi tuple là một row:

```py
cur.execute('SELECT * FROM payment')
data = cur.fetchmany(10)

data[0]          # row đầu tiên: (17503, 341, 2, 1520, Decimal('7.99'), datetime.datetime(2007, 2, 15, ...))
data[0][4]       # cột thứ 5 của row đầu: Decimal('7.99')

payment_id, customer_id, *rest = data[0]   # tuple unpacking
```

- Kiểu dữ liệu được tự chuyển sang kiểu Python: `TIMESTAMP` → `datetime`, `NUMERIC` → `Decimal`…

⚠️ **Cursor giống một iterator: đọc đến đâu, hết đến đó.** Gọi `fetchone()` rồi `fetchmany(10)` thì 10 rows đó bắt đầu **từ row thứ 2**. Muốn đọc lại từ đầu thì phải **`execute` lại** câu query, đúng như giảng viên làm trong video.

## 4. ⚠️ Cảnh báo của giảng viên: đừng ghép chuỗi để tạo câu SQL

```py
# ❌ NGUY HIỂM: ghép chuỗi
table = input('Nhập tên bảng: ')
cur.execute('SELECT * FROM ' + table)
# Người dùng nhập: "payment; DROP TABLE payment" → mất luôn bảng!
```

- Lỗi này gọi là **SQL Injection**, một lỗ hổng bảo mật kinh điển.
- Giảng viên khuyên: viết **cả câu SQL thành một chuỗi hoàn chỉnh** và **kiểm tra kỹ** trước khi chạy.

---

## 5. Phần mở rộng (giảng viên chưa nói, nhưng BẮT BUỘC phải biết khi đi làm)

**(a) ✅ Cách đúng để truyền giá trị: parameterized query**

```py
customer_id = 341
cur.execute(
    'SELECT * FROM payment WHERE customer_id = %s AND amount > %s',
    (customer_id, 5)          # tuple tham số, psycopg2 tự escape an toàn
)
```

- Dùng `%s` làm chỗ giữ giá trị, rồi truyền giá trị trong **tham số thứ hai**. **Không** dùng f-string hay `%` của Python.
- ⚠️ Cách này **chỉ áp dụng cho giá trị**, không dùng được cho **tên bảng / tên cột**. Muốn truyền tên bảng an toàn thì dùng module `psycopg2.sql` (chưa học).

**(b) ⚠️ INSERT / UPDATE / DELETE phải gọi `commit()`, nếu không sẽ mất dữ liệu**

```py
cur.execute(
    'INSERT INTO job (job_name) VALUES (%s)',
    ('Data Engineer',)        # tuple 1 phần tử phải có dấu phẩy!
)
conn.commit()                 # ← quên dòng này thì đóng kết nối là dữ liệu biến mất
```

- psycopg2 **mặc định mở một transaction**. Không `commit()` thì mọi thay đổi **bị hủy** khi đóng kết nối.
- Gặp lỗi thì gọi `conn.rollback()` để hủy thay đổi.

**(c) Dùng `with` để tự động commit / đóng cursor**

```py
with pg2.connect(database='dvdrental', user='postgres', password=secret) as conn:
    with conn.cursor() as cur:
        cur.execute('SELECT COUNT(*) FROM payment')
        print(cur.fetchone()[0])   # 14596
# Thoát khối with của conn: tự commit (hoặc rollback nếu có lỗi)
# Lưu ý: KHÔNG tự đóng conn, vẫn cần conn.close()
```

**(d) ⚠️ Không bao giờ viết mật khẩu thẳng trong code**

```py
import os
conn = pg2.connect(
    host=os.getenv('PG_HOST', 'localhost'),
    database=os.getenv('PG_DB'),
    user=os.getenv('PG_USER'),
    password=os.getenv('PG_PASSWORD'),   # đọc từ biến môi trường / file .env
)
```

- Đặt mật khẩu trong file `.env` và **thêm `.env` vào `.gitignore`**.
- Đẩy mật khẩu lên GitHub (kể cả repo private) là **lỗi nghiêm trọng**. Nhà tuyển dụng xem repo của bạn sẽ để ý chi tiết này.

**(e) Đọc thẳng vào pandas DataFrame**

```py
import pandas as pd
df = pd.read_sql('SELECT * FROM payment LIMIT 100', conn)
```

**(f) Nạp dữ liệu nhanh: COPY từ Python**

```py
with open('data.csv') as f:
    cur.copy_expert('COPY simple FROM STDIN WITH (FORMAT csv, HEADER true)', f)
conn.commit()
```

- Nhanh hơn rất nhiều so với `INSERT` từng dòng (đúng như bài Import/Export).

**(g) Thư viện mới hơn:** **psycopg 3** (`pip install "psycopg[binary]"`, `import psycopg`) là phiên bản kế nhiệm. Cú pháp gần giống, nhưng nhiều dự án vẫn đang dùng psycopg2.

## 6. Liên hệ với Data Engineering

Đây là **cầu nối giữa SQL và pipeline**:

- **Script ETL**: Python gọi API → xử lý dữ liệu → ghi vào Postgres (`INSERT` / `COPY`).
- **Airflow**: `PostgresHook` bên trong cũng dùng psycopg2 để chạy SQL trong các task.
- 👉 Project 1: task Airflow gọi Open-Meteo API → lưu file lên S3/MinIO → dùng psycopg2 `COPY` dữ liệu vào bảng raw → dbt biến đổi tiếp. Nhớ áp dụng: **parameterized query**, **`commit()`**, **biến môi trường cho mật khẩu**, **`ON CONFLICT` để chạy lại không bị trùng**.

> 💡 **Câu hỏi phỏng vấn:** "SQL Injection là gì? Phòng tránh thế nào trong Python?", "Vì sao INSERT bằng psycopg2 mà không thấy dữ liệu trong bảng?" (quên `commit()`), "Nạp 1 triệu rows từ Python vào Postgres thế nào cho nhanh?" (`COPY` thay vì `INSERT` từng dòng), "Quản lý mật khẩu database trong code thế nào?"

➡️ Hết khóa học 🎉
