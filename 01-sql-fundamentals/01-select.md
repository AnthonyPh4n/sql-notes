# 📝 Lecture: SELECT Statement

## 1. SELECT là gì?

- Là **statement phổ biến nhất** trong SQL, dùng để **lấy dữ liệu từ một table** trong database.
- Về sau sẽ kết hợp SELECT với các statement khác để viết **queries phức tạp hơn**.

## 2. Cú pháp cơ bản

```sql
SELECT column_name FROM table_name;
```

| Mục đích | Cú pháp |
| --- | --- |
| Lấy 1 column | `SELECT c1 FROM table_1;` |
| Lấy nhiều columns (ngăn cách bằng dấu phẩy) | `SELECT c1, c3 FROM table_1;` |
| Lấy **tất cả** columns | `SELECT * FROM table_1;` |

- Columns **không cần theo thứ tự gốc** trong bảng. Kết quả hiển thị theo đúng thứ tự bạn viết.
  - Ví dụ: `SELECT last_name, first_name FROM actor;` sẽ hiện cột `last_name` trước.
- Dữ liệu vẫn **khớp đúng theo từng row** dù bạn đổi thứ tự cột.

## 3. PostgreSQL đọc query "ngược"

- Nó xác định **table** (`FROM`) trước, sau đó mới lấy **column** (`SELECT`).
- Database thì đã được xác định sẵn từ lúc bạn mở **Query Tool** trên database đó.

## 4. ⚠️ Hạn chế dùng `SELECT *`

- Dùng `SELECT *` sẽ query **toàn bộ** dữ liệu, làm tăng **traffic giữa database server và application**, khiến việc lấy kết quả **chậm hơn**.
- **Best practice:** chỉ chọn những columns bạn thực sự cần. Chỉ dùng `*` khi thật sự muốn lấy cả bảng.

## 5. Quy ước viết code (convention)

| Quy ước | Bắt buộc? | Lợi ích |
| --- | --- | --- |
| **Viết hoa SQL keywords** (`SELECT`, `FROM`) | ❌ Không, viết thường vẫn chạy | Dễ phân biệt keywords với tên column/table |
| **Dấu chấm phẩy `;`** cuối query | ❌ Không, bỏ đi vẫn chạy | Đánh dấu rõ chỗ **kết thúc query**, nhất là khi chia sẻ code cho người khác |

## 6. Thao tác trong pgAdmin

1. **Servers** → chọn đúng version PostgreSQL đã restore `dvdrental` (trong video là PostgreSQL 12).
2. Click chuột phải vào database **dvdrental** → **Query Tool**.
3. Gõ query trong **Query Editor**, chạy bằng **F5** (Windows), xem kết quả ở **Data Output**.
4. Xem danh sách bảng: **dvdrental → Schemas → public → Tables** (có **15 tables**), expand từng bảng để xem columns.

**Một số công cụ hữu ích:**

- **Scratch Pad:** nơi nháp và thử query.
- **Query History:** xem lại các query đã chạy, có thể **Copy to Query Editor** để chạy lại hoặc sửa.

## 7. Ví dụ đã chạy trên `dvdrental`

```sql
SELECT * FROM actor;                     -- actor_id, first_name, last_name, last_update
SELECT first_name FROM actor;
SELECT first_name, last_name FROM actor;
SELECT last_name, first_name FROM actor; -- đổi thứ tự cột
SELECT * FROM city;                      -- city_id, city, country_id, last_update
```

> 💡 **Tiếp theo:** sẽ có challenges về SELECT. Đây là dạng dễ, chỉ cần làm lại những gì vừa học.
