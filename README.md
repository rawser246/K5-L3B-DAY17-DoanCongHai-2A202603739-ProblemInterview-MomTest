# Lab Ngày 17 — Reverse Solution → Pain/JTBD · Problem Interview (The Mom Test)

- **Tên nhóm:** …………………………………
- **Thành viên (2 người):** Đoàn Công Hải (2A202603739) · ………………… (MSSV: …………)
- **Case đã chọn:** ☐ Case 1 ☐ Case 2 ☐ Case 3 ☐ Case 4 ☐ Case 5 ☑ Case 6 — Meeting notes: Biên bản và chia việc tự động ☐ Use case tự chọn (làn mở)
- **Solution directive (nguyên văn):**
  > Khi nhóm họp online, AI vào cuộc họp để ghi âm và chép lời. Khi cuộc họp kết thúc, AI dùng bản chép lời để: 1. Viết biên bản tóm tắt các ý chính và quyết định. 2. Nhận ra ai nhận việc gì, hạn khi nào. 3. Gửi biên bản và danh sách việc vào nhóm chat. 4. Nhắc từng người trước hạn.
  >
  > | Thành phần | Solution đã mô tả |
  > |---|---|
  > | Trigger | Cuộc họp kết thúc |
  > | Input | Ghi âm và bản chép lời cuộc họp |
  > | AI action | Tóm tắt, nhận ra việc và người phụ trách |
  > | Output | Biên bản và danh sách việc trong nhóm chat, kèm nhắc việc |
  > | User control | Thành viên sửa biên bản và danh sách việc ngay trong nhóm chat |
  >
  > **Người phù hợp để phỏng vấn:** trong bảy ngày gần đây đã họp nhóm (học hoặc làm việc), rồi sau đó phải theo dõi ai làm việc gì.

> Case, nhóm và các đầu ra hôm nay được dùng xuyên suốt tới **Day 18** và **lab Day 19**.
> Người được phỏng vấn hôm nay sẽ thử prototype ở Day 19 → trong repo chỉ ghi mã ẩn danh (P1, P2) ở [interview-record-Hai.md](03-interview/interview-record-Hai.md) · [interview-record-Lam.md](03-interview/interview-record-Lam.md); tên + liên lạc lưu riêng ngoài repo (repo public).

## Cấu trúc repo

| Chặng | Thời gian | Câu hỏi trung tâm | File đầu ra |
|---|---|---|---|
| 1. Đặt giả thuyết | 60' | Pain nào có thể đứng sau solution? | [individual-draft-Hai.md](01-problem-hypothesis/individual-draft-Hai.md) · [individual-draft-Lam.md](01-problem-hypothesis/individual-draft-Lam.md) → [problem-hypothesis.md](01-problem-hypothesis/problem-hypothesis.md) · [solution-parking-lot.md](01-problem-hypothesis/solution-parking-lot.md) |
| 2. Chuẩn bị phỏng vấn | 30' | Hỏi gì để có evidence mà không pitch solution? | [02-conversation-guide/conversation-guide-v1.md](02-conversation-guide/conversation-guide-v1.md) |
| 3. Phỏng vấn | 45' | Có hỏi được một câu chuyện thật mà không dẫn dắt? | [interview-record-Hai.md](03-interview/interview-record-Hai.md) · [interview-record-Lam.md](03-interview/interview-record-Lam.md) · [practice-note-Hai.md](03-interview/practice-note-Hai.md) · [practice-note-Lam.md](03-interview/practice-note-Lam.md) · `evidence/recordings/` |
| 4. Chỉnh guide & nộp | 15' | Cần sửa cách hỏi ở đâu? | [02-conversation-guide/conversation-guide-final.md](02-conversation-guide/conversation-guide-final.md) · [practice-reflection-Hai.md](04-reflection/practice-reflection-Hai.md) · [practice-reflection-Lam.md](04-reflection/practice-reflection-Lam.md) |

## Luật của bài lab (checklist)

- [ ] Không cho interviewee xem solution directive (problem interview, không phải concept interview)
- [ ] Hỏi về quá khứ cụ thể — "lần gần nhất" thay vì "thường thì" / "bạn có muốn"
- [ ] Mỗi người phỏng vấn 1 người **ngoài nhóm**; không dùng câu trả lời của thành viên nhóm làm evidence
- [ ] Ghi **facts trước, diễn giải sau** — tách lời nói/hành vi/workaround khỏi kết luận nhóm
- [ ] Không bảo vệ giả thuyết — evidence làm yếu giả thuyết cũng có giá trị
- [ ] **Không tuyên bố validated**

## Lỗi thường gặp (tự rà trước khi nộp)

- [ ] Viết lại solution dưới dạng problem
- [ ] Chọn một actor / một pain quá sớm
- [ ] Đưa tên feature vào câu hỏi phỏng vấn
- [ ] Hỏi ý kiến / dự đoán tương lai thay vì tình huống đã xảy ra
- [ ] Coi lời khen là bằng chứng
- [ ] Tuyên bố validated sau 3 cuộc phỏng vấn
- [ ] Dùng AI tạo/làm sạch evidence đến mức không phân biệt được lời user với diễn giải

## Khai báo sử dụng AI

> Được phép: gợi ý diễn đạt, rà soát câu hỏi dẫn dắt.
> Không được phép: tạo interview data, bịa quote, suy diễn chi tiết user chưa nói, viết reflection thay cho việc tự nghe lại.

| Công cụ | Dùng ở chặng nào | Mục đích cụ thể | Prompt / cách dùng | Phần nào là của AI, phần nào tự làm |
|---|---|---|---|---|
| Claude Code | Setup & Trước Chặng 1 | Tạo sẵn mấy thư mục, file mẫu với chép nguyên văn đề bài Case 6 cho đỡ mất công copy tay | Nhờ dựng khung thư mục bài lab rồi chép nguyên văn phần mô tả Case 6 vào README | AI tạo cấu trúc file trống và chép lại đề bài; mình với Lam tự bàn và chọn Case 6 |
| Claude Code / Antigravity | Chặng 1 (Nháp cá nhân) | Gợi ý cách diễn đạt cho 2 bản nháp cá nhân, rồi nhờ soi xem chỗ nào lỡ viết ngược solution thành problem | Nhờ lên khung ý nháp cho Case 6 trước, xong nhờ bắt lỗi mấy chỗ câu chữ nghe hơi hướng giải pháp hoặc dễ dẫn dắt | AI gợi ý khung ý và chỉ ra mấy chỗ dễ bị dẫn dắt; tụi mình tự đọc lại, thấy chỗ nào không hợp thì sửa hoặc bỏ |
| Antigravity | Chặng 1 (Bản nhóm) | Gộp nháp của Hải với Lam thành `problem-hypothesis.md`, tách rõ từng pain con với tiêu chí bác bỏ | Đưa 2 bản nháp cá nhân vào nhờ gộp lại và chia lại bảng bằng chứng cho gọn dễ theo dõi | AI sắp xếp lại cấu trúc và gom ý cho gọn; tụi mình tự chốt lại giả thuyết nào giữ để đem đi hỏi |
| Antigravity | Chặng 2 | Soi lại bộ câu hỏi trong `conversation-guide-v1.md` xem có bị hỏi ý kiến hay gợi ý sẵn đáp án không | Nhờ rà lỗi Mom Test ở các câu hỏi chính và follow-up (nhất là Q2–Q5), xong cập nhật lại bảng tự rà soát | AI chỉ ra mấy chỗ hỏi bị đóng hoặc liệt kê sẵn lựa chọn và gợi ý cách hỏi mở hơn; tụi mình tự chỉnh lại cho thuận miệng rồi dùng bản này đi phỏng vấn |
| Antigravity | Chặng 3 | Nhờ đối chiếu lại 2 file ghi âm thật (`P1-Hai-2026-12-01.m4a`, `P2-Lam-2026-12-01.m4a`) để chép quote đúng timestamp và bắt lỗi phỏng vấn | Gửi 2 file ghi âm thật nhờ gỡ băng theo mốc thời gian, tách riêng phần Facts với Diễn giải và che tên người thật | Hải với Lam tự đi phỏng vấn người ngoài nhóm, tự nghe lại ghi âm để rút kinh nghiệm và kiểm tra lại từng quote trước khi chốt |
