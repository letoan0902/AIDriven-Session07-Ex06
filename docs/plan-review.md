# Duyệt plan "Tìm phòng trống" theo spec

Spec đã duyệt: `docs/specs/room-search.md`. Plan của agent: `docs/plans/room-search-agent.md`. Plan tốt sau khi lập lại: `docs/plans/room-search.md`.

## 1. Đối chiếu hành vi trong spec với task trong plan (bản của agent)

| Điều trong spec | Task trong plan agent làm việc đó | Cách kiểm hiện tại | Vấn đề |
|---|---|---|---|
| HV1: màn Phòng họp có 4 ô (ngày, giờ bắt đầu, giờ kết thúc, số người) và nút "Tìm phòng trống" | Task 1 "Làm toàn bộ phần máy chủ và giao diện" | `chạy build` | Một task gộp cả 4 hành vi; "chạy build" chỉ báo biên dịch được, không kiểm có đủ 4 ô và nút |
| HV2: kết quả chỉ gồm phòng đủ sức chứa và không có lịch chưa hủy trùng giờ | Task 1 (gộp chung) | `chạy build` | Không có bước kiểm riêng; không đối chiếu được với tiêu chí nghiệm thu 1–3 |
| HV3: không phòng nào đạt thì hiện "Không còn phòng phù hợp" | Task 1 (gộp chung) | `chạy build` | Hành vi dễ bị bỏ sót vì nằm lẫn trong một task to; "chạy build" không kiểm được câu thông báo |
| HV4: bấm "Đặt phòng này" ở kết quả thì form có sẵn phòng/ngày/giờ đã tìm | Task 1 (gộp chung) | `chạy build` | Không có bước kiểm luồng chuyển sang form |
| (ngoài spec) | Task 2 "Thêm bộ lọc theo tầng và thiết bị" | `chạy build` | **Làm điều spec KHÔNG yêu cầu** (spec không nhắc tầng/thiết bị) → phải bỏ |
| (ngoài spec) | Task 3 "Làm đẹp giao diện" | `xem thấy ổn` | Không gắn với hành vi nào trong spec; "xem thấy ổn" không kiểm được |

## 2. Bốn câu duyệt plan (Lesson 04)

1. **Mỗi hành vi trong spec có một task làm không?** — Không rõ. Cả 4 hành vi bị gộp vào Task 1 "làm toàn bộ", nên không map 1-1 được; dễ sót HV3 (câu "Không còn phòng phù hợp") và HV4 (điền sẵn form).
2. **Có task nào làm điều spec không yêu cầu không?** — Có. Task 2 (lọc theo tầng/thiết bị) và Task 3 (làm đẹp) đều ngoài phạm vi spec → phải bỏ.
3. **Mỗi task có đủ nhỏ để đọc hết diff trong vài phút không?** — Không. Task 1 "làm toàn bộ máy chủ và giao diện" quá lớn; hỏng ở đâu cũng khó biết.
4. **Mỗi task có file sửa, kết quả mong đợi và cách kiểm làm được không?** — Không. File ghi chung chung ("server, src"), cách kiểm là "chạy build"/"xem thấy ổn" — không gắn với tiêu chí nghiệm thu nào, không chạy tay để nghiệm được.

Kết luận: không nhận plan này. Cần lập lại: mỗi hành vi một task, bỏ việc ngoài spec, mỗi task có cách kiểm bám tiêu chí nghiệm thu.

## 3. Thử một task trong plan mới (dry-run "cách kiểm", không viết code)

Chọn Task 2 của plan mới (lọc kết quả: đủ sức chứa + không trùng giờ). Theo cột "Cách kiểm" (bám tiêu chí nghiệm thu 1 và 3), các bước và dữ liệu:

- Dữ liệu mẫu (seed): phòng Sen (6), Trúc (10), Mai (20); lịch chưa hủy ngày 14/12: Sen 09:00–10:00 (Nam), Trúc 13:30–14:30 (Hà).
- Bước 1: mở màn Phòng họp, nhập Ngày = 14/12, Bắt đầu = 09:00, Kết thúc = 10:00, Số người = 4, bấm "Tìm phòng trống".
  - Mong đợi (tiêu chí 1): **không thấy Phòng Sen** (Sen bận 09:00–10:00), thấy Trúc và Mai.
- Bước 2: đổi Số người = 8, giữ nguyên các ô, bấm "Tìm phòng trống".
  - Mong đợi (tiêu chí 3): **không thấy Phòng Sen** (sức chứa 6 < 8), thấy Trúc (10) và Mai (20).
- Bước 3: đổi Bắt đầu = 10:00, Kết thúc = 11:00, Số người = 4.
  - Mong đợi (tiêu chí 2): **thấy cả ba phòng** (không lịch nào trùng 10:00–11:00).
→ Làm được bằng tay với dữ liệu mẫu, không cần code để biết task này nghiệm thế nào.
