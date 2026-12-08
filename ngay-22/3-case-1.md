# 3 · Case study 1 — Amazon dừng công cụ tuyển dụng bằng AI

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Amazon · công cụ nội bộ dùng AI để chấm và xếp hạng CV |
| 2. Thời gian, địa điểm / bối cảnh | Dự án bắt đầu vào khoảng 2014; nhóm dự án giải tán khoảng đầu 2017, tại Mỹ; công cụ được thử nghiệm trong tuyển dụng kỹ thuật [1] |
| 3. AI được dùng để làm gì | Chấm CV theo thang 1–5 sao và xếp hạng ứng viên để hỗ trợ tuyển dụng |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Đã xảy ra: model được báo cáo hạ điểm CV có từ "women's" và CV của người tốt nghiệp hai trường đại học nữ [1] |
| 5. Số liệu có nguồn | Công cụ được huấn luyện trên 10 năm hồ sơ nộp vào Amazon; phần lớn hồ sơ là của nam — Reuters, 10/10/2018 [1] |
| 6. Nguồn | [1] Jeffrey Dastin, "Amazon scraps secret AI recruiting tool that showed bias against women", Reuters, 10/10/2018, https://www.reuters.com/article/us-amazon-com-jobs-automation-insight-idUSKCN1MK08G |
| 7. Phân biệt bằng chứng và nhận định | Đã xác nhận: model hạ điểm CV có từ "women's" và CV của ứng viên tốt nghiệp trường nữ; Amazon đã dừng dự án [1]. Nhận định của tôi: nếu danh sách xếp hạng được dùng rộng mà không kiểm tra theo giới tính, ứng viên nữ có thể bị giảm cơ hội phỏng vấn; đây là suy luận, không phải Reuters xác nhận tỷ lệ loại cụ thể. Chưa có bằng chứng: không công bố số ứng viên bị ảnh hưởng, số lần sai kết quả và liệu recruiter từng loại ai chỉ dựa trên điểm model [1] |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khi công cụ chấm CV bằng điểm 1–5 hoặc thứ hạng trước khi recruiter đọc hồ sơ, hoặc khi danh sách kết quả được dùng để quyết định ai được phỏng vấn |
| 2. Stakeholder bị ảnh hưởng | Ứng viên nữ; ứng viên thuộc trường nữ hoặc có kinh nghiệm liên quan; recruiter; Amazon |
| 3. Failure mode | Thiên lệch (bias/fairness) — Reuters mô tả model hạ điểm CV chứa "women's" và CV tốt nghiệp trường nữ [1] |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu. Giả thuyết: model và dữ liệu huấn luyện vì nguồn mô tả hệ quả của dữ liệu lịch sử phần lớn là của nam; nguồn không công bố kiến trúc hoặc quy trình grounding [1] |
| 5. Harm xảy ra là gì? | Ứng viên: đã xảy ra hành vi hạ điểm đối với một số loại CV; nguy cơ mất cơ hội phỏng vấn hoặc tuyển dụng. Recruiter: nguy cơ nhận danh sách đã lệch mà không biết. Amazon: nguy cơ pháp lý và tổn hại uy tín; nguồn không xác nhận thiệt hại cụ thể |
| 6. Harm lens | Opportunity loss · Dignity loss |
| 7. Severity | Cao: model hạ điểm yếu tố liên quan giới tính, trực tiếp chạm cơ hội việc làm [1] |
| 8. Scale | Chưa đủ dữ liệu để đánh giá |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Scale thiếu số ứng viên và phạm vi hồ sơ bị ảnh hưởng. Probability thiếu tỷ lệ hoặc dữ liệu kiểm thử. Frequency thiếu số lần sai trong thời gian sử dụng. Severity được dẫn bằng mô tả thiên lệch trong nguồn [1] |
