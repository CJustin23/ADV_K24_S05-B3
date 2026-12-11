# Bàn giao: đổi giờ lịch đặt phòng

## Đã xong
- Giao diện form "Đổi giờ" trong `src/MyBookings.jsx`: đã có nút mở form nhập giờ `Từ`/`Đến`, kiểm tra thiếu giờ hoặc `endTime <= startTime` ở phía client.
- Các API nền đã có trong `server/index.js`: `GET /api/rooms`, `GET /api/bookings`, `POST /api/bookings`, `PATCH /api/bookings/:id/cancel`.

## Chưa xong / Lỗi phát hiện khi kiểm tra thực tế
Chức năng đổi giờ lịch ở màn "Lịch của tôi" **chưa hoàn thành**, cụ thể:
1. **Chưa lưu vào cơ sở dữ liệu**: `saveTimeChange` trong `src/MyBookings.jsx` mới chỉ cập nhật state tạm trên trình duyệt (`setBookings`), không gọi API backend. Khi tải lại trang, lịch quay về giờ cũ (`09:00–10:00`), đồng nghiệp vẫn thấy giờ cũ.
2. **Chưa thực hiện quy tắc hủy lịch cũ và tạo lịch mới**: Backend (`server/index.js`) chưa có endpoint đổi giờ. Kiểm tra bằng `npm run show:bookings` cho thấy dòng lịch cũ không được đánh dấu `cancelled_at` và không có dòng lịch mới được tạo.
3. **Chưa kiểm tra trùng giờ cùng phòng, cùng ngày**: Đổi giờ một lịch sang khung giờ đã có người đặt cùng phòng, cùng ngày (`Phòng Sen`, `2026-12-14`, `11:00–12:00`) không hề báo lỗi mà vẫn chấp nhận hiển thị trùng trên UI.

## Quyết định đã chốt
- Đổi giờ phải được lưu vào cơ sở dữ liệu (`server/data.db`).
- Đổi giờ không sửa dòng cũ: đánh dấu hủy lịch cũ (`cancelled_at`) và tạo lịch mới trong bảng `bookings` (chỉ thực hiện trong transaction khi không có xung đột giờ; nếu trùng giờ hoặc lỗi thì không được hủy lịch cũ).
- Giờ trùng cùng phòng, cùng ngày (so với các lịch chưa hủy khác, loại trừ chính lịch đang đổi giờ để không tự xung đột với giờ cũ của chính nó) thì backend trả lỗi (ví dụ HTTP 409) và UI giữ nguyên form đổi giờ kèm thông báo lỗi rõ ràng.
- Sau khi đổi giờ thành công, danh sách ở màn "Lịch của tôi" phải cập nhật đúng dữ liệu mới (bao gồm `id` mới để thao tác đổi giờ/hủy lịch tiếp theo hoạt động đúng).

## Việc tiếp theo
- **Làm ngay (ưu tiên trước)**: Hoàn thiện chức năng đổi giờ lịch ở màn "Lịch của tôi" theo đúng 3 quy tắc nghiệp vụ trên (`server/index.js` và `src/MyBookings.jsx`), kiểm tra `npm run build` sạch, kiểm chứng lại bằng thao tác trên web và `npm run show:bookings`.
- **Chưa làm ở lượt này**: Ô tìm kiếm cho danh sách ở màn "Lịch của tôi" (chỉ làm sau khi chức năng đổi giờ đã kiểm đủ 3 quy tắc).
