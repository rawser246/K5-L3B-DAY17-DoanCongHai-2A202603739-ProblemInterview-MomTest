# Chặng 1 · Problem Hypothesis (bản nhóm)

> Trạng thái: **HYPOTHESIS — chưa kiểm chứng.** Đầu vào cho lab Day 19.

## Solution directive (nguyên văn) — Case 6 · Meeting notes: Biên bản và chia việc tự động

> Khi nhóm họp online, AI vào cuộc họp để ghi âm và chép lời. Khi cuộc họp kết thúc, AI dùng bản chép lời để: 1. Viết biên bản tóm tắt các ý chính và quyết định. 2. Nhận ra ai nhận việc gì, hạn khi nào. 3. Gửi biên bản và danh sách việc vào nhóm chat. 4. Nhắc từng người trước hạn.

| Thành phần | Solution đã mô tả |
|---|---|
| Trigger | Cuộc họp kết thúc |
| Input | Ghi âm và bản chép lời cuộc họp |
| AI action | Tóm tắt, nhận ra việc và người phụ trách |
| Output | Biên bản và danh sách việc trong nhóm chat, kèm nhắc việc |
| User control | Thành viên sửa biên bản và danh sách việc ngay trong nhóm chat |

**Người phù hợp để phỏng vấn:** trong bảy ngày gần đây đã họp nhóm (học hoặc làm việc), rồi sau đó phải theo dõi ai làm việc gì.

## Reverse: Solution → Assumptions

| # | Giả định ẩn trong solution | Loại (user / tình huống / job / pain / workaround) | Nếu sai thì solution sụp ở đâu? | Rủi ro (H/M/L) |
|---|---|---|---|---|
| A1 | Nhóm **họp online** (thay vì gặp trực tiếp hoặc chỉ nhắn tin, không họp) | tình huống | Không có cuộc gọi trực tuyến để ghi âm và chép lời, đầu vào của solution không tồn tại | H |
| A2 | **Việc và thời hạn được giao ngay trong cuộc họp** (thay vì họp chỉ để bàn, còn chia việc qua chat) | tình huống | Bản chép lời cuộc họp không có danh sách việc và deadline rõ ràng để trích xuất | H |
| A3 | Nguyên nhân chính gây trễ việc là do **quên** hoặc **hiểu nhầm** sau họp (chứ không phải do quá tải, thiếu ưu tiên hay không muốn làm) | pain | Nhắc việc trước hạn không giải quyết được gốc rễ vấn đề, chỉ tạo thêm thông báo gây phiền | H |
| A4 | Sau họp, nhóm thực sự có nhu cầu xem lại những gì đã chốt và đầu việc (thay vì không ghi gì vẫn xoay kịp/ổn) | workaround | Không có pain đủ lớn để người dùng đọc hay sửa kết quả sau cuộc họp | H |
| A5 | Nhóm trao đổi qua một nhóm chat chung và gặp khó khăn khi theo dõi tiến độ (trôi tin nhắn hoặc ngại nhắc đồng đội) | user / pain | Nhóm đã quen dùng công cụ quản lý task riêng (Notion, Trello…) hoặc thoải mái trao đổi trực tiếp | M |
| A6 | Thành viên chấp nhận việc bị nhắc công khai/tự động và sẵn sàng phản hồi | job / tình huống | Mọi người bỏ qua tin nhắn nhắc tự động hoặc thấy áp lực bị giám sát, làm xấu không khí nhóm | M |

## Actor & tình huống (giữ nhiều phương án, chưa chốt sớm)

| Actor | Tình huống cụ thể | Tần suất ước đoán | Vì sao đưa vào |
|---|---|---|---|
| Người điều phối / nhóm trưởng (Team lead / PM) | Sau buổi họp nhóm, cần theo dõi tiến độ các đầu việc của thành viên đến khi hoàn thành | 1–3 lần/tuần | Chịu trách nhiệm kết quả chung, dễ gặp áp lực ngại "đòi nợ" tiến độ hoặc phải gánh việc thay |
| Thành viên nhận việc (đặc biệt người tham gia nhiều nhóm hoặc ít nói lúc họp) | Bắt đầu làm phần việc của mình sau buổi họp nhưng không chắc chắn phạm vi hoặc hạn nộp | 1–3 lần/tuần | Kiểm chứng pain nhớ sai, làm trùng việc và tâm lý ngại hỏi lại trên nhóm chung |
| Người hay bị nhắc / hay trễ việc | Nhận việc trong nhóm nhưng thường sát hạn mới làm hoặc bị người khác phải nhắn giục | Hàng tuần | Giúp kiểm chứng trực tiếp giả định A3 (trễ do quên hay do quá tải/thiếu động lực) |
| Người ghi chép trong buổi họp (nếu nhóm có phân công) | Vừa tham gia thảo luận trong cuộc họp vừa ghi lại các quyết định và đầu việc cho cả nhóm | 1–2 lần/tuần | Kiểm chứng xem nhóm có thực sự tồn tại nhu cầu và gánh nặng ghi chép sau họp hay không |

## Problem Hypothesis

> **[Actor]** khi **[tình huống cụ thể]** gặp khó khăn **[pain]**, hiện đang **[workaround]**, dẫn tới **[hệ quả / chi phí: thời gian, tiền, rủi ro]**.

1. **Người điều phối nhóm** khi **cần theo dõi các đầu việc của thành viên sau buổi họp** gặp khó khăn **ngại phải nhắn giục từng người vì sợ mất hòa khí hoặc tỏ ra kiểm soát, đồng thời thông tin đã chốt dễ bị trôi trong nhóm chat**, hiện đang **tự ghi chú rời rạc, ghim tin nhắn hoặc đợi gần sát hạn mới nhắn hỏi riêng từng người**, dẫn tới **mất công theo dõi, căng thẳng trong nhóm hoặc phải tự làm bù phần việc bị trễ**.
2. **Thành viên nhận việc (đặc biệt khi tham gia nhiều nhóm song song)** khi **bắt tay vào làm phần việc được giao sau cuộc họp** gặp khó khăn **nhớ sai, lẫn lộn giữa ý mới bàn với việc đã chốt và ngại hỏi lại trên nhóm chung vì sợ bị đánh giá thiếu tập trung**, hiện đang **tự đoán để làm, nhắn hỏi riêng một người khác hoặc đợi buổi họp sau mới xác nhận**, dẫn tới **làm trùng việc, làm lệch yêu cầu hoặc dồn việc sát hạn**.
3. **Thành viên kiêm ghi chép trong lúc họp** *(phương án thay thế)* khi **vừa đóng góp ý kiến vừa tổng hợp những gì nhóm thống nhất** gặp khó khăn **bị phân tâm trong lúc thảo luận và mất thêm thời gian sắp xếp lại nội dung sau họp**, hiện đang **ghi nhanh ra note cá nhân rồi gõ lại gửi vào nhóm chat (hoặc bỏ không ghi)**, dẫn tới **bỏ sót ý quan trọng hoặc mỗi người hiểu một kiểu về kết quả cuộc họp**.

## JTBD Hypothesis

> Khi **[tình huống]**, tôi muốn **[động lực / việc cần làm]**, để **[kết quả mong đợi]**.

1. Khi **kết thúc một buổi họp nhóm và mọi người bắt đầu tự triển khai phần việc của mình**, tôi muốn **cả nhóm đều nắm đúng việc cần làm và hoàn thành kịp tiến độ mà không cần tôi phải đóng vai "người xấu" đi giục từng người**, để **nhóm đạt mục tiêu chung đúng hạn, giữ được hòa khí và tôi không phải gánh việc thay người khác**.
2. Khi **được phân công việc trong một buổi thảo luận có nhiều ý kiến đan xen**, tôi muốn **biết chắc chắn phạm vi việc của mình và thời hạn cụ thể mà không phải ngại ngùng hỏi đi hỏi lại**, để **tự tin làm đúng ngay từ đầu, tránh làm trùng hoặc trễ hạn ảnh hưởng đến cả nhóm**.

## Tiêu chí: bằng chứng nào sẽ làm giả thuyết MẠNH lên / YẾU đi?

| Giả thuyết / Giả định | Bằng chứng ủng hộ trông như thế nào | Bằng chứng bác bỏ trông như thế nào |
|---|---|---|
| A1 (Họp online) | Nhóm thực sự họp qua cuộc gọi trực tuyến (Meet, Zoom, Teams…) ít nhất 1 lần trong 7 ngày qua | Nhóm gặp trực tiếp hoặc chỉ trao đổi qua tin nhắn, không họp online |
| A2 (Giao việc trong họp) | Đầu việc và hạn nộp được chốt trực tiếp bằng lời trong lúc họp | Cuộc họp chỉ để bàn ý tưởng, còn việc và hạn được chia lại qua nhóm chat sau đó |
| A3 (Trễ do quên) | Người trễ việc kể rằng họ hoàn toàn quên hoặc nhầm hạn vì không nhớ lúc họp | Người trễ việc biết rõ hạn và việc cần làm, nhưng trễ vì quá tải, bận môn/việc khác hoặc thiếu động lực |
| PH1a (Điều phối ngại nhắc) | Người điều phối kể lần gần nhất đã chần chừ không nhắn giục vì ngại mất hòa khí, hoặc tự làm bù sát hạn | Người điều phối nhắn nhắc thẳng trên nhóm/nhắn riêng rất thoải mái, không thấy áp lực tâm lý |
| PH1b (Trôi thông tin trong chat) | Đã phải mất công cuộn tìm tin nhắn cũ, ghim tin, hoặc lập bảng/note riêng để khỏi trôi đầu việc | Việc được quản lý sẵn trên công cụ riêng (Trello, Notion…) hoặc nhóm chat ít tin nhắn nên không bị trôi |
| PH2a (Nhớ sai / lẫn bàn-chốt) | Thành viên kể được lần gần nhất làm sai hoặc làm trùng phần người khác vì nhớ nhầm nội dung cuộc họp | Kết thúc họp mọi người đều nắm rõ ai làm gì, chưa từng hiểu lệch hay làm trùng |
| PH2b (Ngại hỏi lại trên nhóm) | Thành viên kể từng nhắn riêng hỏi một người bạn khác (hoặc tự đoán) vì ngại hỏi trên nhóm chung | Thành viên hỏi thẳng ngay trên nhóm chung mỗi khi không rõ, không thấy ngại |
| PH3 (Phân tâm khi vừa họp vừa ghi) | Có người được phân công ghi chú và kể lại việc bị lỡ mạch thảo luận hoặc mất công tổng hợp sau họp | Nhóm chưa từng phân công ai ghi chép và không thấy nhu cầu phải lưu lại nội dung cuộc họp |

## Tự rà soát

- [x] Hypothesis không chứa tên/tính năng của solution
- [x] Có ≥ 2 actor hoặc ≥ 2 pain đang cân nhắc
- [x] Mỗi hypothesis có thể bị bác bỏ bằng phỏng vấn
