# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

- Bàn số: Tự làm một mình
- Thành viên và ngành: Phan Văn Cường — HR / tuyển dụng; Lê Xuân Hạ — Giáo dục / AI tutor

## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng. Thêm hoặc xóa dòng cho vừa số ngành.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| HR / tuyển dụng (Phan Văn Cường) | Cao. Quyết định lọc, xếp hạng và loại ứng viên ảnh hưởng trực tiếp cơ hội việc làm và thu nhập. | Opportunity loss, dignity loss, financial loss. | Model/dữ liệu huấn luyện hoặc quy tắc lọc là giả thuyết; nguồn không công bố kiến trúc. | Cao. Trước khi loại hoặc gửi thư từ chối, recruiter xem lại hồ sơ, có quyền gạt và ghi lý do; dừng khi phát hiện thiên lệch. |
| Giáo dục / AI tutor (Lê Xuân Hạ) | Cao. Chấm điểm, xếp loại, phát hiện gian lận hoặc gợi ý học tập có thể ảnh hưởng trực tiếp tới học bổng, ký luật, vị thế và cơ hội học tập của học sinh/sinh viên. | Opportunity loss — dignity loss; Ofqual 2020 và case detector GPT. | Model hoặc output của detector; mô hình lỗi bắt đầu ở model và cách xử lý điểm số; mức này là giả thuyết case detector dùng perplexity. | Giáo viên hoặc hội đồng phải duyệt trước khi chấm hoặc quyết định kỷ luật; detector không được dùng làm căn cứ duy nhất, người học và gia đình được quyền khiếu nại. |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | HR / tuyển dụng và Giáo dục / AI tutor đều cao stakes, nhưng ở dữ liệu bàn hiện có thì mỗi ngành đều có thể ra quyết định trực tiếp về cơ hội dài hạn. | Amazon dừng công cụ tuyển dụng (Phan Văn Cường — HR); Ofqual 2020 (Lê Xuân Hạ — Giáo dục) |
| Harm nào hay lặp lại? | Mất cơ hội, tổn hại phẩm giá và rủi ro pháp lý/tài chính xuất hiện ở cả hai ngành. | Amazon lọc CV thiên lệch giới tính (Phan Văn Cường — HR); Ofqual 2020 và detector GPT (Lê Xuân Hạ — Giáo dục) |
| Layer nào hay bắt đầu lỗi? | Nguồn còn thiếu kiến trúc rõ ràng. Phần lớn điểm bắt đầu là model/dữ liệu huấn luyện hoặc quy tắc lọc/guardrail, chủ yếu ở mức giả thuyết. | Amazon model/dữ liệu huấn luyện (giả thuyết); Ofqual/detector GPT (giả thuyết) |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | Cả hai ngành đều cần review con người bắt buộc trước quyết định; HR phải ngăn loại trừ sai, giáo dục phải ngăn điểm/nhãn gian lận sai từ model detector. | Amazon và iTutorGroup (Phan Văn Cường — HR); Ofqual 2020 và detector GPT (Lê Xuân Hạ — Giáo dục) |
