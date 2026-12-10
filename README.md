# 📘 SQL Notes

Ghi chú tự học SQL / PostgreSQL bằng tiếng Việt (giữ thuật ngữ kỹ thuật bằng tiếng Anh), theo khóa *The Complete SQL Bootcamp* và bài tập trên [pgexercises](https://pgexercises.com) và LeetCode.

Mỗi bài gồm: cú pháp, ví dụ trên database `dvdrental`, các bẫy hay gặp, phần mở rộng cho Data Engineering và câu hỏi phỏng vấn.

## 🎯 Bắt đầu từ đây

- [📗 Cẩm nang SQL bằng ví dụ](cam-nang.md): mỗi lệnh một ví dụ, có bảng dữ liệu và kết quả chạy thật
- [🎯 Cheat sheet giải bài tập SQL](cheat-sheet.md): tóm tắt mọi thứ cần nhớ khi làm bài
- [Bài tập đã làm](exercises/bai-tap-da-lam.md)

## 📚 Mục lục

### 0. Tổng quan

- [Tóm tắt bài giảng: Tổng quan về Cơ sở dữ liệu](00-tong-quan/01-tong-quan-co-so-du-lieu.md)
- [Tổng quan về các Challenge (khóa SQL/PostgreSQL)](00-tong-quan/02-tong-quan-challenges.md)
- [CheatSheet cú pháp cơ bản](00-tong-quan/03-cheatsheet-co-ban.md)

### 1. SQL Statement Fundamentals

- [SQL Statement Fundamentals](01-sql-fundamentals/00-gioi-thieu.md)
- [SELECT Statement](01-sql-fundamentals/01-select.md)
- [SELECT DISTINCT](01-sql-fundamentals/02-select-distinct.md)
- [COUNT: đếm số hàng](01-sql-fundamentals/03-count.md)
- [WHERE (lọc hàng theo điều kiện)](01-sql-fundamentals/04-where.md)
- [ORDER BY: sắp xếp kết quả](01-sql-fundamentals/05-order-by.md)
- [LIMIT: giới hạn số hàng trả về](01-sql-fundamentals/06-limit.md)
- [BETWEEN: lọc theo khoảng giá trị](01-sql-fundamentals/07-between.md)
- [IN: kiểm tra giá trị có nằm trong một danh sách không](01-sql-fundamentals/08-in.md)
- [LIKE / ILIKE: tìm theo mẫu (pattern matching) trong string](01-sql-fundamentals/09-like-ilike.md)
- [📊 Tổng hợp SQL Statement Fundamentals](01-sql-fundamentals/10-tong-hop.md)

### 2. GROUP BY

- [Section 3: GROUP BY (giới thiệu)](02-group-by/00-gioi-thieu.md)
- [Aggregate Functions: gộp nhiều hàng thành 1 giá trị](02-group-by/01-aggregate-functions.md)
- [GROUP BY](02-group-by/02-group-by.md)
- [HAVING: lọc theo kết quả aggregate](02-group-by/03-having.md)

### 3. JOINs

- [JOINs (giới thiệu)](03-joins/00-gioi-thieu.md)
- [AS clause (Alias)](03-joins/01-as-alias.md)
- [INNER JOIN](03-joins/02-inner-join.md)
- [OUTER JOINs: FULL OUTER JOIN](03-joins/03-full-outer-join.md)
- [LEFT OUTER JOIN (LEFT JOIN)](03-joins/04-left-join.md)
- [RIGHT OUTER JOIN (RIGHT JOIN)](03-joins/05-right-join.md)
- [UNION](03-joins/06-union.md)

### 4. Advanced SQL

- [Advanced SQL Topics (giới thiệu)](04-advanced-sql/00-gioi-thieu.md)
- [Timestamps và EXTRACT – Part 1: Lấy thông tin thời gian hiện tại](04-advanced-sql/01-timestamps-part1.md)
- [Timestamps và EXTRACT – Part 2: Trích xuất và định dạng thời gian](04-advanced-sql/02-timestamps-part2-extract.md)
- [Mathematical Functions và Operators](04-advanced-sql/03-math-functions.md)
- [String Functions và Operators](04-advanced-sql/04-string-functions.md)
- [Subquery và EXISTS](04-advanced-sql/05-subquery-exists.md)
- [Self-join](04-advanced-sql/06-self-join.md)

### 5. Creating Databases and Tables

- [Data Types](05-databases-and-tables/01-data-types.md)
- [Primary Keys và Foreign Keys](05-databases-and-tables/02-primary-foreign-keys.md)
- [Constraints](05-databases-and-tables/03-constraints.md)
- [CREATE TABLE](05-databases-and-tables/04-create-table.md)
- [INSERT](05-databases-and-tables/05-insert.md)
- [UPDATE](05-databases-and-tables/06-update.md)
- [DELETE](05-databases-and-tables/07-delete.md)
- [ALTER TABLE](05-databases-and-tables/08-alter-table.md)
- [DROP (xóa cột)](05-databases-and-tables/09-drop.md)
- [CHECK Constraint](05-databases-and-tables/10-check-constraint.md)

### 6. Conditional Expressions and Procedures

- [CASE](06-conditional-expressions/01-case.md)
- [Challenge: CASE](06-conditional-expressions/02-case-challenge.md)
- [COALESCE](06-conditional-expressions/03-coalesce.md)
- [CAST](06-conditional-expressions/04-cast.md)
- [NULLIF](06-conditional-expressions/05-nullif.md)
- [Views](06-conditional-expressions/06-views.md)
- [Import và Export dữ liệu](06-conditional-expressions/07-import-export.md)

### 7. PostgreSQL với Python

- [PostgreSQL với Python (psycopg2)](07-python/01-psycopg2.md)

## 🛠️ Môi trường

- PostgreSQL + pgAdmin 4
- Database mẫu: `dvdrental`, `learning` (tự tạo khi học CREATE TABLE), schema `cd` của pgexercises

## 🗺️ Lộ trình

- [x] SELECT, WHERE, ORDER BY, LIMIT, BETWEEN, IN, LIKE
- [x] GROUP BY, HAVING, aggregate functions
- [x] JOINs, UNION
- [x] Timestamps, math/string functions, subquery, self-join
- [x] Data types, PK/FK, constraints, CREATE / INSERT / UPDATE / DELETE / ALTER / DROP, CHECK
- [x] CASE, COALESCE, CAST, NULLIF, Views, Import / Export
- [x] PostgreSQL với Python (psycopg2)
- [ ] Window functions, CTE
