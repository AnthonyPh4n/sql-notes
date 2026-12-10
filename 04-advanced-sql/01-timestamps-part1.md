# 📝 Lecture: Timestamps và EXTRACT – Part 1: Lấy thông tin thời gian hiện tại

## 1. Lưu ý trước khi học

- Các function trong bài này **hữu ích khi TẠO bảng** hơn là khi query. Ví dụ: tự động ghi lại thời điểm một row được tạo ra.
- Phần tạo bảng sẽ học sau, nhưng nên biết trước các data type và function này.

## 2. Bốn data type chính về thời gian

| Data type | Chứa gì | Ví dụ |
| --- | --- | --- |
| `TIME` | Chỉ giờ (giờ, phút, giây) | `14:30:00` |
| `DATE` | Chỉ ngày (ngày, tháng, năm) | `2026-12-04` |
| `TIMESTAMP` | Ngày + giờ | `2026-12-04 14:30:00` |
| `TIMESTAMPTZ` | Ngày + giờ + **timezone** | `2026-12-04 14:30:00+07` |

## 3. ⚠️ Chọn data type phải nghĩ dài hạn

- Chỉ lưu đúng mức thông tin cần thiết. Ví dụ: bảng chấm công theo ca làm việc thì chỉ cần `TIME` (giờ vào, giờ ra), vì không ai đổi timezone giữa một ca.
- **Quy tắc quan trọng nhất:**
  - Có thể **BỎ bớt** thông tin sau này. Ví dụ: đang lưu `TIMESTAMPTZ`, sau thấy không cần timezone thì bỏ đi được.
  - Nhưng **KHÔNG THỂ THÊM lại** thông tin chưa từng ghi. Ví dụ: công ty mở rộng ra toàn cầu và cần timezone, nhưng dữ liệu cũ chưa bao giờ lưu timezone thì không có cách nào lấy lại được.

> 💡 Khi phân vân, hãy lưu **nhiều thông tin hơn** (ví dụ dùng `TIMESTAMPTZ`), vì sau này bỏ bớt thì dễ, còn thêm lại thì không thể.

## 4. Các lệnh và function

| Lệnh | Trả về | Kiểu dữ liệu |
| --- | --- | --- |
| `SHOW ALL;` | Toàn bộ runtime parameters (khoảng 300 cái), mỗi cái có name, setting, description | – |
| `SHOW TIMEZONE;` | Timezone hiện tại. Ví dụ: `US/Eastern`, `Asia/Saigon` | – |
| `SELECT NOW();` | Timestamp hiện tại, **có timezone** | `TIMESTAMPTZ` |
| `SELECT TIMEOFDAY();` | Giống `NOW()` nhưng ở dạng **chuỗi dễ đọc**. Ví dụ: `Fri Dec 04 21:03:00 2026 +07` | **text** |
| `SELECT CURRENT_TIME;` | Chỉ giờ hiện tại, có timezone | `TIME WITH TIME ZONE` |
| `SELECT CURRENT_DATE;` | Chỉ ngày hiện tại | `DATE` |

⚠️ **Những chỗ dễ nhầm cú pháp:**

- `SHOW` là một **lệnh riêng**, không viết `SELECT` trước nó.
- `NOW()` và `TIMEOFDAY()` **có dấu ngoặc** vì là function.
- `CURRENT_TIME` và `CURRENT_DATE` **không có dấu ngoặc**.
- Phần timezone hiển thị dạng lệch so với **GMT/UTC**. Ví dụ: `+07` là Việt Nam.

## 5. Bổ sung cho Data Engineering

- **Best practice:** lưu thời gian bằng **`TIMESTAMPTZ`**. PostgreSQL sẽ quy đổi và lưu nội bộ theo **UTC**, khi hiển thị thì đổi sang timezone của session. Nhờ vậy tránh được lỗi khi server và người dùng ở các múi giờ khác nhau.
- Trong Project 1 (dữ liệu thời tiết VN): Open-Meteo API trả về giờ theo timezone bạn yêu cầu. Nên lưu kiểu `TIMESTAMPTZ` để không bị lệch 7 tiếng khi so sánh với giờ UTC.
- Ứng dụng thực tế của `NOW()`: tạo cột `created_at TIMESTAMPTZ DEFAULT NOW()`, hoặc cột `loaded_at` để ghi thời điểm pipeline load dữ liệu.
- `NOW()` trả về **thời điểm bắt đầu transaction**, nên gọi nhiều lần trong cùng một transaction sẽ ra cùng một giá trị. Còn `TIMEOFDAY()` trả về thời gian thực tại đúng lúc gọi.

> 💡 **Câu hỏi phỏng vấn:** "TIMESTAMP khác TIMESTAMPTZ thế nào? Nên dùng cái nào để lưu thời gian sự kiện?" → TIMESTAMPTZ, vì nó lưu chuẩn theo UTC và tránh lỗi timezone.

➡️ Lecture tiếp theo: Timestamps và EXTRACT – Part 2 (dùng trong query)
