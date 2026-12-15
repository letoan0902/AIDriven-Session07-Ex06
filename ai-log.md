# Nhật ký giao việc — Ex06

Họ tên: Lê Toàn · Lớp: AIDD · Ngày: 2026-12-15

> Ghi chú: Antigravity GUI không chạy được ở môi trường này, nên phần "giao agent lập lại plan" được làm trực tiếp theo đúng quy trình (đưa spec + nhận xét, yêu cầu mỗi hành vi một task, cấm việc ngoài spec). Bài không viết code.

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | "Lập lại plan cho spec Tìm phòng trống (`docs/specs/room-search.md`). Mỗi hành vi trong spec một task nhỏ; không làm điều spec không yêu cầu; mỗi task ghi file sửa, kết quả mong đợi và cách kiểm chạy/thao tác được bám tiêu chí nghiệm thu. Nhận xét plan cũ: gộp 'làm toàn bộ' một task, có task ngoài spec (lọc tầng/thiết bị, làm đẹp), cách kiểm 'chạy build'/'xem thấy ổn' không nghiệm được hành vi." | Plan mới 5 task (`docs/plans/room-search.md`): 4 hành vi + tiêu chí giờ, bỏ 2 task ngoài spec, mỗi task có cách kiểm bám TC1–TC4 | Đối chiếu từng hành vi ↔ task (`docs/plan-review.md`); dry-run task 2 bằng dữ liệu mẫu, ra đúng TC1/TC2/TC3 |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Task "lọc theo tầng và thiết bị" | Bỏ | Spec không yêu cầu; làm thừa dễ sinh lỗi và khó kiểm |
| Task "làm toàn bộ máy chủ và giao diện" | Tách thành các task nhỏ theo từng hành vi | Hỏng ở đâu còn biết; mỗi task kiểm riêng được |
| Cách kiểm "chạy build" / "xem thấy ổn" | Thay bằng thao tác bám tiêu chí nghiệm thu | "Build được" không có nghĩa là đúng hành vi |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- Lệch gì: plan ban đầu thêm task "lọc theo tầng và thiết bị" — điều spec không hề nhắc tới (tự mở rộng phạm vi), và gói mọi hành vi vào một task "làm toàn bộ".
- Phát hiện bằng cách nào: lập bảng đối chiếu từng hành vi/tiêu chí của spec với task trong plan (`docs/plan-review.md`) — thấy 2 task không map vào hành vi nào, và không hành vi nào có cách kiểm nghiệm được.
- Đã xử lý và kiểm lại ra sao: yêu cầu lập lại plan bám spec, bỏ việc ngoài phạm vi, mỗi task một hành vi + cách kiểm bám tiêu chí nghiệm thu. Kiểm lại bằng cách dry-run cách kiểm của một task trên dữ liệu mẫu (ra đúng kết quả mong đợi).
