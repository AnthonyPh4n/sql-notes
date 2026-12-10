# Tóm tắt bài giảng: Tổng quan về Cơ sở dữ liệu

## 1. Cơ sở dữ liệu là gì?

Cơ sở dữ liệu (CSDL) là hệ thống giúp người dùng **lưu trữ và tổ chức dữ liệu**. Nó đặc biệt hữu ích khi phải làm việc với **lượng dữ liệu lớn**.

**Ai dùng CSDL?** Gần như bất kỳ ai làm việc với dữ liệu:

- **Nhóm phân tích:** Marketing Analyst, Business Analyst, Sales/Sales Ops Analyst
- **Nhóm kỹ thuật:** Data Scientist, Software Engineer, Web Developer

## 2. Bảng tính và Cơ sở dữ liệu

| Tiêu chí | Bảng tính (Excel, Google Sheets) | Cơ sở dữ liệu |
| --- | --- | --- |
| Mục đích | Phân tích một lần, vẽ biểu đồ nhanh | Dùng lâu dài, lặp lại nhiều lần |
| Kích thước dữ liệu | Vừa phải | Cực lớn, dữ liệu quá nặng có thể làm Excel bị treo |
| Toàn vẹn dữ liệu | Thấp, ai cũng có thể bấm vào ô rồi sửa | Cao, không cho sửa tùy tiện |
| Kết hợp dữ liệu | Khó khi dữ liệu lớn | Nhanh |
| Tự động hóa | Hạn chế | Lưu và dùng lại các bước nhờ cú pháp SQL |
| Người dùng | Người chưa qua đào tạo cũng dùng được (nhấp đúp là mở) | Cần học SQL |
| Ứng dụng | Phân tích cá nhân | Làm nơi lưu và truy xuất dữ liệu (backend) cho web và app di động |

## 3. Từ khái niệm bảng tính sang khái niệm CSDL

| Bảng tính | Cơ sở dữ liệu |
| --- | --- |
| Tab (sheet) | **Bảng (Table)** |
| Cột | **Cột (Column)**: chứa một kiểu dữ liệu nhất định, ví dụ thời gian hoặc số đo |
| Hàng | **Hàng (Row)**: một điểm dữ liệu cụ thể |

➡️ Một CSDL gồm **nhiều bảng**, và mỗi bảng gồm **hàng và cột**. Có thể hình dung bảng trong CSDL như một bảng tính, chỉ là lớn đến mức không thể bấm xem từng ô.

Ví dụ trong bài là bảng tính Excel theo dõi đường huyết, có các cột Time và Measurements.

## 4. Các nền tảng CSDL phổ biến

- PostgreSQL ⭐ (khóa học dùng cái này)
- MySQL
- MS SQL Server Express
- Microsoft Access
- SQLite

**Lý do chọn PostgreSQL:**

1. Miễn phí
2. Mã nguồn mở, được dùng rộng rãi
3. Chạy được trên nhiều hệ điều hành (Windows, Mac…)
4. Dễ cài đặt và có thể dùng ngay

## ***5. SQL là gì?***

- **SQL (Structured Query Language)** là ngôn ngữ truy vấn có cấu trúc.
- Đây là cách ta "nói chuyện" với CSDL để **lấy dữ liệu ra** hoặc **đưa dữ liệu vào**.
- Cú pháp cơ bản:

```sql
SELECT column_name FROM table_name ORDER BY name;
```

- Phần lớn kiến thức trong khóa là **SQL chuẩn**, nên học xong có thể dùng ở nơi khác. Lệnh nào chỉ có trong PostgreSQL sẽ được ghi chú riêng.

**Các công cụ khác cũng dùng SQL:**

| Nhóm | Ví dụ |
| --- | --- |
| CSDL truyền thống | PostgreSQL, MySQL, Oracle, MS Access |
| Công cụ BI và phân tích | Looker, Periscope Data |
| Big Data (dữ liệu phân tán) | Hadoop với Hive, Google BigQuery, Presto (Facebook) |

## 6. Ý chính cần nhớ

1. CSDL dùng để lưu trữ và tổ chức dữ liệu lớn.
2. Bảng tính hợp cho việc nhỏ, nhanh và làm một lần. CSDL hợp khi dữ liệu lớn, cần độ tin cậy và phải dùng lại.
3. Tab tương ứng với bảng, còn cột và hàng giữ nguyên ý nghĩa.
4. Khóa học dùng PostgreSQL, nhưng kỹ năng SQL học được áp dụng cho rất nhiều hệ thống khác.

haian2003 password/ port 5432

## Ghi chú thêm

**Bảng tính (Spreadsheets)** phù hợp khi:

- **Phân tích một lần**: chỉ cần xử lý dữ liệu một lần, không phải làm đi làm lại.
- **Cần vẽ biểu đồ nhanh**: muốn trực quan hóa dữ liệu ngay.
- **Dữ liệu có kích thước vừa phải**: không quá lớn, khoảng vài chục nghìn đến vài trăm nghìn dòng. Excel giới hạn khoảng 1 triệu dòng mỗi sheet.
- **Người không chuyên cũng làm việc được với dữ liệu**: người chưa học lập trình hay SQL vẫn có thể xem và chỉnh sửa.

Slide này thường dùng để so sánh bảng tính với cơ sở dữ liệu hoặc các công cụ như Python và SQL. Khi dữ liệu lớn, phân tích lặp lại thường xuyên hoặc cần tự động hóa, người ta sẽ chuyển sang các công cụ đó.

**Cơ sở dữ liệu (Databases)** có những ưu điểm sau:

- **Toàn vẹn dữ liệu (Data Integrity)**: dữ liệu luôn chính xác và nhất quán nhờ các ràng buộc như khóa chính, khóa ngoại và kiểu dữ liệu. Ví dụ, không nhập được chữ vào cột số, cũng không tạo được đơn hàng cho khách hàng không có thật.
- **Xử lý được lượng dữ liệu cực lớn**: từ hàng triệu đến hàng tỷ dòng, vượt xa giới hạn của Excel.
- **Kết hợp nhanh nhiều bộ dữ liệu khác nhau**: dùng `JOIN` trong SQL để nối các bảng, ví dụ nối bảng khách hàng với bảng đơn hàng.
- **Tự động hóa các bước để tái sử dụng**: lưu truy vấn, view hoặc stored procedure để chạy lại nhiều lần mà không phải làm thủ công.
- **Cung cấp dữ liệu cho website và ứng dụng**: làm nơi lưu trữ phía sau (backend) cho web và app, cho phép nhiều người dùng truy cập cùng lúc.

Khi so với slide trước, bảng tính hợp cho việc nhanh, nhỏ và làm một lần. Cơ sở dữ liệu hợp khi dữ liệu lớn, cần độ tin cậy cao và phải dùng lại thường xuyên.
