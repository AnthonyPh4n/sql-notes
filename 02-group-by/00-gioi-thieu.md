# Section 3: GROUP BY (giới thiệu)

**Mục tiêu của section:** học cách **gom nhóm dữ liệu (aggregate)** và áp dụng hàm lên từng nhóm, để biết dữ liệu **phân bố theo từng category** ra sao.

**Lộ trình bài học:**

| # | Bài | Nội dung |
| --- | --- | --- |
| 1 | Aggregate functions | Các hàm tổng hợp, **chưa** dùng GROUP BY |
| 2 | GROUP BY (phần 1) | Lý thuyết |
| 3 | GROUP BY (phần 2) | Thực hành trong pgAdmin |
| 4 | Challenge | Bài tập GROUP BY |
| 5 | HAVING | Lọc dữ liệu **sau khi** đã GROUP BY |
| 6 | Challenge | Bài tập HAVING |

**Ý chính trước khi học:**

- **Aggregate function** gộp nhiều hàng thành **1 giá trị**, ví dụ `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`. Bạn đã gặp `COUNT` rồi.
- **GROUP BY** chia bảng thành các nhóm, rồi tính aggregate cho **từng nhóm**. Ví dụ: tổng tiền theo từng khách hàng, số phim theo từng rating.
- **WHERE** lọc **hàng** trước khi gom nhóm, còn **HAVING** lọc **nhóm** sau khi gom. CheatSheet trong Notion của bạn đã có ý này.

Đây là section quan trọng nhất của course với DE, vì báo cáo và data mart nào cũng dựa trên GROUP BY.
