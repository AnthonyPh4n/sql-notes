# 📝 Lecture: Data Types

## 1. Tại sao cần quan tâm đến data type?

- Khi **tạo bảng**, bạn phải chọn **kiểu dữ liệu cho từng cột**.
- Chọn sai sẽ gây ra lỗi dữ liệu, tốn dung lượng, hoặc sau này rất khó sửa.

## 2. Các nhóm data type chính

| Nhóm | Data type | Ví dụ |
| --- | --- | --- |
| **Boolean** | `BOOLEAN` | `true` / `false` |
| **Character** | `CHAR(n)`, `VARCHAR(n)`, `TEXT` | `'Ha Noi'` |
| **Numeric** | `SMALLINT`, `INTEGER`, `BIGINT`, `NUMERIC`, `REAL`, `DOUBLE PRECISION` | `42`, `3.14` |
| **Temporal** | `DATE`, `TIME`, `TIMESTAMP`, `TIMESTAMPTZ`, `INTERVAL` | `'2026-12-05'`, `'3 days'` |

**Ít gặp hơn:**

| Data type | Dùng để |
| --- | --- |
| `UUID` | Mã định danh duy nhất được sinh bằng thuật toán, dùng làm ID cho row |
| `ARRAY` | Lưu một mảng string, số… trong một ô |
| `JSON` / `JSONB` | Lưu dữ liệu dạng JSON |
| `hstore` | Cặp key-value |
| Network address, geometric | Địa chỉ IP, dữ liệu hình học |

📖 Docs: `postgresql.org/docs/current/datatype.html`

## 3. Các kiểu số nguyên

| Data type | Dung lượng | Phạm vi | Mô tả |
| --- | --- | --- | --- |
| `SMALLINT` | 2 bytes | -32,768 đến 32,767 | Phạm vi nhỏ |
| `INTEGER` | 4 bytes | khoảng ±2.1 tỷ | **Lựa chọn thông dụng** |
| `BIGINT` | 8 bytes | khoảng ±9.2 × 10¹⁸ | Phạm vi lớn |

👉 Phạm vi càng lớn thì **tốn càng nhiều dung lượng**.

## 4. Ví dụ tình huống: lưu số điện thoại nên dùng kiểu gì?

**Suy nghĩ ban đầu:** số điện thoại là số, vậy dùng kiểu numeric?

- `SMALLINT` thì **không đủ chữ số**.
- `BIGINT` thì đủ chỗ chứa…

**Nhưng câu trả lời đúng là: dùng kiểu text (`VARCHAR` / `TEXT`)**, vì:

1. **Không bao giờ tính toán** trên số điện thoại. Không ai cộng 2 số điện thoại với nhau.
2. **Số 0 ở đầu sẽ bị mất**: với kiểu số, `07` và `7` là như nhau, nhưng với số điện thoại thì khác hoàn toàn. Ví dụ: `0912345678` lưu kiểu số sẽ thành `912345678`.
3. Số điện thoại có thể chứa **ký tự không phải số**: `+84`, `-`, `(028)`, số nội bộ `ext. 123`.

> 💡 PostgreSQL **không có sẵn** data type cho số điện thoại, nhưng có thể cài thêm thư viện (extension) nếu cần.

## 5. Nguyên tắc chọn data type

1. **Tra docs** để biết giới hạn của từng kiểu.
2. **Google "best practice ... PostgreSQL"**. Hầu hết các vấn đề đều đã có người giải quyết rồi.
3. Tự hỏi: **"Mình có tính toán trên cột này không?"**. Không tính toán thì thường nên dùng text, kể cả khi trông giống số. Ví dụ: số điện thoại, mã bưu chính, CMND/CCCD, mã sinh viên.
4. **Nghĩ dài hạn**: lưu **nhiều thông tin hơn** sẽ an toàn hơn. Có thể bỏ bớt thông tin sau, nhưng **không thể quay lại thêm** thông tin chưa từng ghi (giống bài học về `TIMESTAMPTZ`).

## 6. Bổ sung cho phỏng vấn và Data Engineering

**(a) Tiền tệ phải dùng `NUMERIC`, KHÔNG dùng `REAL` / `DOUBLE PRECISION`**

```sql
SELECT 0.1::float + 0.2::float;     -- 0.30000000000000004 ❌ sai số dấu phẩy động
SELECT 0.1::numeric + 0.2::numeric; -- 0.3 ✅ chính xác tuyệt đối
```

- `NUMERIC(10, 2)` nghĩa là tổng cộng 10 chữ số, trong đó có 2 chữ số sau dấu phẩy. Hợp để lưu tiền.
- `REAL` / `DOUBLE` chạy nhanh hơn, hợp với **dữ liệu đo đạc** (nhiệt độ, tọa độ), nơi sai số rất nhỏ chấp nhận được.

**(b) `VARCHAR(n)` khác `TEXT` thế nào?**

- Trong PostgreSQL, **hiệu năng như nhau**. `VARCHAR(n)` chỉ thêm **giới hạn độ dài** (ràng buộc).
- `CHAR(n)` luôn **tự thêm khoảng trắng cho đủ n ký tự**, nên hầu như không ai dùng.

**(c) ID tự tăng:** `SERIAL` (cách cũ) hoặc `INTEGER GENERATED ALWAYS AS IDENTITY` (cách chuẩn mới). Sẽ học ở bài Primary Key.

**(d) Áp dụng cho Project 1 (dữ liệu thời tiết và chất lượng không khí):**

| Cột | Data type nên dùng | Lý do |
| --- | --- | --- |
| `observed_at` | `TIMESTAMPTZ` | Tránh lệch múi giờ |
| `temperature_c`, `pm25` | `NUMERIC(5,2)` hoặc `REAL` | Dữ liệu đo, có phần thập phân |
| `station_id`, `province_code` | `VARCHAR` / `TEXT` | Là mã định danh, không tính toán, có thể có số 0 ở đầu |
| `is_valid` | `BOOLEAN` | Cờ đánh dấu kết quả data quality |
| `raw_payload` | `JSONB` | Lưu nguyên response gốc từ API (tầng raw) |

> 💡 **Câu hỏi phỏng vấn:** "Lưu số tiền nên dùng FLOAT hay NUMERIC? Vì sao?", "Số điện thoại nên lưu bằng kiểu gì?", "JSON khác JSONB thế nào?" (JSONB lưu ở dạng binary, query nhanh hơn và đánh index được, nên thường dùng JSONB.)

➡️ Lecture tiếp theo: Primary Keys và Foreign Keys
