# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

- Bàn số: Chưa được cung cấp
- Thành viên và ngành: Phan Văn Cường — HR / tuyển dụng; Lê Xuân Hạ — Giáo dục / AI tutor

## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng. Thêm hoặc xóa dòng cho vừa số ngành.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| HR / tuyển dụng (Phan Văn Cường) | Cao. Quyết định lọc, xếp hạng và loại ứng viên ảnh hưởng trực tiếp cơ hội việc làm và thu nhập. | Opportunity loss, dignity loss, financial loss. | Model/dữ liệu huấn luyện hoặc quy tắc lọc là giả thuyết; nguồn không công bố kiến trúc. | Cao. Trước khi loại hoặc gửi thư từ chối, recruiter xem lại hồ sơ, có quyền gạt và ghi lý do; dừng khi phát hiện thiên lệch. |
| Giáo dục / AI tutor (Lê Xuân Hạ) | Cao. Chấm điểm, xếp loại hoặc phát hiện gian lận có thể ảnh hưởng tới học bổng, kỷ luật và cơ hội học tập của học sinh/sinh viên. | Opportunity loss · Dignity loss (Ofqual 2020 và case GPT detector). | Model là giả thuyết ở case Ofqual: mô hình được tối ưu cho phân phối điểm chung. Model có căn cứ một phần ở case detector: detector dựa vào perplexity. | Giáo viên hoặc hội đồng thi duyệt trước khi công bố điểm; detector không phải căn cứ duy nhất cho kỷ luật, người học được giải trình trước khi ghi nhận vi phạm. |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Cả HR / tuyển dụng và Giáo dục / AI tutor đều cao stakes vì kết quả có thể ảnh hưởng trực tiếp tới cơ hội việc làm hoặc học tập; thông tin hiện có chưa đủ để xếp ngành nào cao hơn. | Amazon dừng công cụ tuyển dụng (Phan Văn Cường — HR); Ofqual 2020 (Lê Xuân Hạ — Giáo dục) |
| Harm nào hay lặp lại? | Mất cơ hội (opportunity loss) và tổn hại phẩm giá (dignity loss) xuất hiện trong cả hai ngành. | Amazon lọc CV thiên lệch giới tính (Phan Văn Cường — HR); Ofqual 2020 và GPT detector (Lê Xuân Hạ — Giáo dục) |
| Layer nào hay bắt đầu lỗi? | Case cho thấy model có thể là layer liên quan, nhưng không đủ bằng chứng để kết luận chung: Ofqual là giả thuyết; detector có căn cứ một phần từ phương pháp perplexity; case HR cũng chưa công bố kiến trúc. | Amazon (model/dữ liệu huấn luyện, giả thuyết); Ofqual 2020 (model, giả thuyết); GPT detector (model, căn cứ một phần) |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | Cả hai ngành đều cần người duyệt trước quyết định có hệ quả lớn: recruiter trước khi loại ứng viên; giáo viên/hội đồng thi trước khi công bố điểm hoặc ghi nhận vi phạm từ detector. | Amazon và iTutorGroup (Phan Văn Cường — HR); Ofqual 2020 và GPT detector (Lê Xuân Hạ — Giáo dục) |
