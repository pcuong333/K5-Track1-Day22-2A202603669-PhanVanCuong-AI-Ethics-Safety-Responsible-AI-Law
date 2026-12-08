# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

- Bàn số: Tự làm một mình
- Thành viên và ngành: Phan Văn Cường — HR / tuyển dụng

## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng. Thêm hoặc xóa dòng cho vừa số ngành.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| HR / tuyển dụng (Phan Văn Cường) | Cao. Quyết định lọc, xếp hạng và loại ứng viên ảnh hưởng trực tiếp cơ hội việc làm và thu nhập. | Opportunity loss, dignity loss, financial loss. | Model/dữ liệu huấn luyện hoặc quy tắc lọc là giả thuyết; nguồn không công bố kiến trúc. | Cao. Trước khi loại hoặc gửi thư từ chối, recruiter xem lại hồ sơ, có quyền gạt và ghi lý do; dừng khi phát hiện thiên lệch. |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Trong dữ liệu bàn hiện có, HR / tuyển dụng là cao stakes vì một kết quả AI có thể trực tiếp làm mất cơ hội việc làm. Đây là kết luận chỉ dựa trên bài tự làm. | Amazon dừng công cụ tuyển dụng (Phan Văn Cường — HR); iTutorGroup bị EEOC xử lý (Phan Văn Cường — HR) |
| Harm nào hay lặp lại? | Mất cơ hội tuyển dụng, tổn hại phẩm giá và rủi ro pháp lý/tài chính xuất hiện ở cả hai case. | Amazon lọc CV thiên lệch giới tính (Phan Văn Cường — HR); iTutorGroup loại ứng viên theo tuổi (Phan Văn Cường — HR) |
| Layer nào hay bắt đầu lỗi? | Hai nguồn không công bố kiến trúc, nên không đủ căn cứ xác định. Model/dữ liệu huấn luyện hoặc quy tắc lọc/guardrail chỉ là giả thuyết. | Amazon model/dữ liệu huấn luyện (giả thuyết); iTutorGroup quy tắc lọc hoặc model (giả thuyết) |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | HR / tuyển dụng cần review con người bắt buộc trước loại trừ, kiểm tra theo nhóm và quyền dừng hệ thống. | Amazon (review thiếu/không rõ); iTutorGroup (không đủ người can thiệp trước khi loại theo tuổi) |
