# 📝 Lecture: Import và Export dữ liệu

## 1. Chức năng Import / Export là gì?

- Tính năng của **pgAdmin**, dùng để:
  - **Import**: đưa dữ liệu từ file **.csv** hoặc **.txt** **vào một bảng ĐÃ CÓ SẴN**.
  - **Export**: xuất dữ liệu của một bảng **ra file .csv / .txt**.
- Bên dưới, pgAdmin thực chất chạy lệnh **`COPY`** của PostgreSQL. Tài liệu tham khảo: `postgresql.org/docs/current/sql-copy.html`.

## 2. ⚠️ Ba lưu ý quan trọng

**① Không phải file nào cũng import được**<br>Sai định dạng, file có macro, sai kiểu dữ liệu, cột bị lệch… đều khiến import thất bại. Khi đó phải **sửa lại file** hoặc **sửa lại bảng** cho khớp nhau.

**② Phải cung cấp ĐÚNG 100% đường dẫn file**<br>Sai đường dẫn thì pgAdmin không tìm thấy file. Trên Windows, xem đường dẫn đầy đủ bằng cách: chuột phải vào file → **Properties** → mục **Location**.

**③ ⭐ Import KHÔNG tự tạo bảng** (hiểu lầm phổ biến nhất của beginner)

- PostgreSQL và pgAdmin **không thể tự tạo bảng từ file CSV hay Excel**.
- Phải **`CREATE TABLE` trước**, với các cột **khớp với file CSV** (số cột, thứ tự cột, kiểu dữ liệu), rồi mới import.

## 3. Các bước Import

**Bước 1: chuẩn bị file CSV**

- Tạo bảng tính (Excel / Google Sheets), ví dụ 3 cột `a, b, c` với 3 dòng `1,2,3`, `4,5,6`, `7,8,9`.
- **Lưu / tải về dạng .csv** (comma separated values).
- Đổi tên file **không có dấu cách**, ví dụ `simple_table.csv`.
- Ghi lại **đường dẫn đầy đủ** của file.

**Bước 2: tạo bảng khớp với file** (dùng database thử nghiệm như `testme`)

```sql
CREATE TABLE simple (
    a INTEGER,
    b INTEGER,
    c INTEGER
);

SELECT * FROM simple;   -- bảng trống, chưa có row nào
```

**Bước 3: import trong pgAdmin**

1. Refresh database → **Schemas → public → Tables** → chuột phải vào bảng `simple` → **Import/Export Data…**
2. Gạt công tắc sang **Import**.
3. **Filename**: bấm `…` để chọn file, hoặc **gõ tay đường dẫn đầy đủ** nếu không thấy file.
4. **Format**: `csv`.
5. Tab **Columns**: bỏ những cột có trong file nhưng **không có trong bảng** (nếu có).
6. Tab **Options**:
   - **Header: Yes** → bỏ qua dòng đầu tiên (tên cột `a, b, c`), để không bị chèn tên cột vào làm dữ liệu.
   - **Delimiter**: `,` (dấu phẩy).
   - **Quote**: mặc định là `"`. Đổi sang `'` nếu chuỗi trong file dùng nháy đơn.
   - **Escape**: ký tự thoát, file đơn giản thì không cần quan tâm.
7. Bấm **OK** → thông báo *"Successfully completed"*.

```sql
SELECT * FROM simple;
```

| a | b | c |
| --- | --- | --- |
| 1 | 2 | 3 |
| 4 | 5 | 6 |
| 7 | 8 | 9 |

👉 Bị lỗi thì **khả năng cao nhất là sai đường dẫn file**. Hãy kiểm tra lại thật kỹ.

## 4. Các bước Export

1. Chuột phải vào bảng → **Import/Export Data…** (mặc định đang là **Export**).
2. Chọn các cột muốn xuất (không bắt buộc xuất hết).
3. **Filename**: đường dẫn đầy đủ **cộng tên file mới**, ví dụ `C:\Users\An\Downloads\mynew.csv`.
4. Chọn delimiter, quote, **encoding** nếu cần.
5. **OK** → file mới xuất hiện trong thư mục đã chọn.

---

## 5. Phần mở rộng (giảng viên chưa nói)

**(a) Viết bằng lệnh SQL thay vì bấm chuột (chưa học)**

```sql
-- Đường dẫn là đường dẫn trên MÁY CHỦ PostgreSQL
COPY simple FROM 'C:/data/simple_table.csv' WITH (FORMAT csv, HEADER true);
COPY simple TO   'C:/data/mynew.csv'        WITH (FORMAT csv, HEADER true);
```

- Lỗi hay gặp trên Windows: **`permission denied`**. Nguyên nhân là dịch vụ PostgreSQL không có quyền đọc thư mục `Downloads` của bạn. Cách xử lý: chuyển file vào thư mục khác như `C:\data`, hoặc dùng `\copy` trong psql, vì lệnh này đọc file trên **máy của bạn** chứ không phải máy chủ. pgAdmin Import thực chất cũng hoạt động theo cách này.

**(b) Tiếng Việt bị lỗi font khi import**

- Lưu CSV ở dạng **UTF-8**: trong Excel chọn **Save As → CSV UTF-8 (Comma delimited)**.
- Khi import, đặt **Encoding = UTF8**.

**(c) Import 2 lần thì bị trùng dữ liệu**

- Import **không kiểm tra trùng**: chạy lại sẽ **thêm lần nữa** toàn bộ các dòng.
- Muốn import lại thì `TRUNCATE simple;` trước. Hoặc bảng có PK thì sẽ bị lỗi trùng khóa, nhờ vậy mà phát hiện được.

**(d) Các lỗi import hay gặp**

| Lỗi | Nguyên nhân |
| --- | --- |
| `invalid input syntax for type integer: "a"` | Quên bật **Header**, nên dòng tên cột bị đọc như dữ liệu |
| `extra data after last expected column` | File có **nhiều cột hơn** bảng, hoặc dùng sai delimiter |
| `missing data for column "c"` | File có **ít cột hơn** bảng |
| `invalid input syntax for type date` | Định dạng ngày trong file không khớp (`15/02/2007` và `2007-02-15`) |

## 6. Liên hệ với Data Engineering

- Ngoài thực tế, **không ai import bằng cách bấm chuột** trong pipeline. Thay vào đó dùng:
  - Lệnh **`COPY`** hoặc `\copy` trong script.
  - **Python**: `pandas.read_csv()` rồi `df.to_sql()`. Cách này **có thể tự tạo bảng** từ các cột của DataFrame, nhưng kiểu dữ liệu tự đoán thường **không chuẩn**.
  - **Airflow**: một task tải file về, một task chạy `COPY` vào bảng.
- Pattern hay dùng: load vào bảng **raw / staging với tất cả cột kiểu `TEXT`** (gần như không bao giờ lỗi), sau đó **dùng `CAST` trong dbt** để chuyển sang kiểu đúng (bài CAST).
- 👉 Project 1: dữ liệu Open-Meteo được tải về → lưu vào object storage → nạp vào Postgres bằng `COPY` (nhanh hơn `INSERT` từng dòng rất nhiều) → dbt biến đổi tiếp.

> 💡 **Câu hỏi phỏng vấn:** "Làm sao nạp một file CSV lớn vào PostgreSQL nhanh nhất?" (`COPY`), "`COPY` khác `\copy` thế nào?", "Import lại nhiều lần mà không bị trùng dữ liệu thì làm thế nào?" (TRUNCATE trước khi load, hoặc upsert bằng `ON CONFLICT`), "Vì sao nên load vào bảng staging toàn cột TEXT trước?"

➡️ Lecture tiếp theo: (hết section Conditional Expressions and Procedures)
