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
> Người được phỏng vấn hôm nay sẽ thử prototype ở Day 19 → ghi lại tên + liên lạc trong [03-interview/interview-record.md](03-interview/interview-record.md).

## Cấu trúc repo

| Chặng | Thời gian | Câu hỏi trung tâm | File đầu ra |
|---|---|---|---|
| 1. Đặt giả thuyết | 60' | Pain nào có thể đứng sau solution? | [01-problem-hypothesis/individual-draft.md](01-problem-hypothesis/individual-draft.md) → [problem-hypothesis.md](01-problem-hypothesis/problem-hypothesis.md) · [solution-parking-lot.md](01-problem-hypothesis/solution-parking-lot.md) |
| 2. Chuẩn bị phỏng vấn | 30' | Hỏi gì để có evidence mà không pitch solution? | [02-conversation-guide/conversation-guide-v1.md](02-conversation-guide/conversation-guide-v1.md) |
| 3. Phỏng vấn | 45' | Có hỏi được một câu chuyện thật mà không dẫn dắt? | [03-interview/interview-record.md](03-interview/interview-record.md) · [practice-note.md](03-interview/practice-note.md) · `evidence/recordings/` |
| 4. Chỉnh guide & nộp | 15' | Cần sửa cách hỏi ở đâu? | [02-conversation-guide/conversation-guide-final.md](02-conversation-guide/conversation-guide-final.md) · [04-reflection/practice-reflection.md](04-reflection/practice-reflection.md) |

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
| Claude Code | Setup | Tạo cấu trúc folder và template trống | "Tạo folder lab ngày 17 theo đề bài" | Chỉ template; toàn bộ nội dung do nhóm/cá nhân tự điền |
| Claude Code | Trước Chặng 1 | Tư vấn chọn case; chép nguyên văn solution directive Case 6 vào README & problem-hypothesis | "Bạn thấy Case nào ổn nhất", "Tôi chọn case 6" | AI chỉ chép đề bài nguyên văn; quyết định chọn Case 6 là của mình |
| Claude Code | Chặng 1 | Rà soát individual-draft (chỗ viết lại solution thành problem, chốt sớm) | "Điền xong file individual rồi" | Nội dung draft do mình tự viết; AI chỉ nhận xét, mình tự quyết sửa gì |
| | | | | |
