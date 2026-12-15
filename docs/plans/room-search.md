# Plan: Tìm phòng trống (lập lại theo spec)

Bám `docs/specs/room-search.md`: mỗi hành vi một task nhỏ, không làm việc ngoài spec, mỗi task có file sửa + kết quả mong đợi + cách kiểm chạy/thao tác được (gắn tiêu chí nghiệm thu).

| Task | File sẽ sửa | Kết quả mong đợi | Cách kiểm (làm được) |
|---|---|---|---|
| 1. Thêm 4 ô (ngày, giờ bắt đầu, giờ kết thúc, số người) và nút "Tìm phòng trống" ở màn Phòng họp (HV1) | `src/Rooms.jsx` | Màn Phòng họp có đủ 4 ô nhập và nút "Tìm phòng trống" | Mở web màn Phòng họp → thấy 4 ô + nút |
| 2. Lọc phòng: chỉ phòng đủ sức chứa và không có lịch chưa hủy trùng giờ (HV2) | `server/index.js` (thêm route tìm phòng), `server/db.js` (truy vấn) | Trả về danh sách phòng đủ chỗ và trống giờ | Tìm 14/12 09:00–10:00, 4 người → KHÔNG thấy Sen (TC1); đổi 10:00–11:00 → thấy cả ba (TC2); đổi 8 người → KHÔNG thấy Sen (TC3) |
| 3. Khi không phòng nào đạt thì hiện "Không còn phòng phù hợp" (HV3) | `src/Rooms.jsx` | Kết quả rỗng hiện đúng câu đó | Tìm điều kiện không phòng nào đạt (vd 8 người vào giờ mọi phòng ≥10 đều bận) → thấy "Không còn phòng phù hợp" |
| 4. Bấm "Đặt phòng này" ở kết quả → form điền sẵn phòng/ngày/giờ đã tìm (HV4) | `src/Rooms.jsx`, `src/BookingForm.jsx` | Chuyển sang form với phòng, ngày, giờ đúng như vừa tìm | Tìm rồi bấm "Đặt phòng này" ở một kết quả → form hiện đúng phòng/ngày/giờ |
| 5. Chặn khi giờ kết thúc không sau giờ bắt đầu (TC4) | `src/Rooms.jsx` (kiểm trước khi gọi API) | Báo lỗi tiếng Việt, không tìm | Nhập Kết thúc ≤ Bắt đầu → thấy báo lỗi (TC4) |

Ngoài phạm vi (ĐÃ BỎ so với plan cũ): lọc theo tầng/thiết bị (spec không yêu cầu), "làm đẹp giao diện" (không gắn hành vi nào). Mỗi task đọc hết diff trong vài phút.
