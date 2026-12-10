# 📝 Section: Advanced SQL Topics (giới thiệu)

## Đặc điểm của section này

- Gồm nhiều chủ đề **không phụ thuộc lẫn nhau**, nên **không cần học theo thứ tự**.
- Đây là những phần chưa có chỗ phù hợp để đưa vào các section trước.

## Nội dung sẽ học

**1. Functions (các hàm có sẵn)**

| Nhóm | Dùng để làm gì |
| --- | --- |
| **Timestamps và `EXTRACT`** | Xử lý ngày giờ. Ví dụ: lấy ra năm, tháng, ngày trong tuần từ một timestamp |
| **Math functions** | Các phép toán và hàm toán học trên cột số |
| **String functions** | Xử lý chuỗi ký tự. Ví dụ: nối chuỗi, đổi chữ hoa/thường, cắt chuỗi |

**2. Subquery**

- **Query nằm bên trong một query khác**.

**3. Self-join**

- **Một bảng JOIN với chính nó**.

> 💡 **Liên quan đến Data Engineering:**
>
> - **Timestamp functions** dùng rất nhiều trong pipeline: lọc dữ liệu theo ngày, gom nhóm theo giờ hoặc tháng (Project 1 có dữ liệu thời tiết theo giờ).
> - **Subquery** là nền tảng để sau này học **CTE (`WITH`)**, kiểu viết được dùng khắp nơi trong **dbt**.
> - **Self-join** hay xuất hiện trong bài phỏng vấn, ví dụ: "tìm nhân viên và quản lý của họ" trong cùng một bảng `employees`.

➡️ Lecture tiếp theo: Timestamps và EXTRACT
