# 4 · Case study 2 — iTutorGroup bị EEOC xử lý vì loại trừ ứng viên theo tuổi

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | iTutorGroup · phần mềm phỏng vấn và quy trình thuật toán trong tuyển dụng gia sư trực tuyến |
| 2. Thời gian, địa điểm / bối cảnh | EEOC nộp đơn năm 2020, công ty đồng ý chốt vụ tranh chấp năm 2023, tại Mỹ; quy trình tuyển dụng tự động đánh giá ứng viên gia sư trực tuyến [1][2] |
| 3. AI được dùng để làm gì | Phần mềm phỏng vấn có thể loại trừ ứng viên trước khi nhân sự xem hồ sơ; quy trình quy tắc có thể loại theo độ tuổi |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Đã xảy ra theo cáo buộc của EEOC: phần mềm tự động loại ứng viên trên 55 tuổi và công ty ngừng xem xét một số ứng viên trên 60 tuổi [1][2] |
| 5. Số liệu có nguồn | iTutorGroup đồng ý bồi thường 365.000 USD để giải quyết vụ EEOC — EEOC, 12/09/2023 [1] |
| 6. Nguồn | [1] EEOC, "iTutorGroup Agrees to Pay $365,000 to Resolve EEOC Discrimination Suit", 12/09/2023, https://www.eeoc.gov/newsroom/itutorgroup-agrees-pay-365000-resolve-eeoc-discrimination-suit <br> [2] EEOC, "EEOC Sues iTutorGroup for Discrimination Against Older Job Applicants", 12/05/2022, https://www.eeoc.gov/newsroom/eeoc-sues-itutorgroup-discrimination-against-older-job-applicant |
| 7. Phân biệt bằng chứng và nhận định | Đã xác nhận: EEOC cho rằng quy trình tự động loại ứng viên theo tuổi và công ty đạt thỏa thuận 365.000 USD [1][2]. Nhận định của tôi: ứng viên bị loại ngoài tay người tuyển dụng có thể mất cơ hội phỏng vấn, việc làm và chịu tổn hại phẩm giá. Chưa có bằng chứng: nguồn công khai không cho biết tổng số ứng viên bị loại, tỷ lệ sai và kiến trúc thuật toán cụ thể [1][2] |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khi phần mềm phỏng vấn hoặc quy trình quy tắc tự động loại ứng viên dựa trên tuổi trước khi con người xem xét hồ sơ |
| 2. Stakeholder bị ảnh hưởng | Ứng viên trên 55 hoặc 60 tuổi; các ứng viên bị loại; nhân sự tuyển dụng; iTutorGroup |
| 3. Failure mode | Thiên lệch (bias/fairness) — EEOC mô tả tự động loại ứng viên lớn tuổi [1][2] |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu. Giả thuyết: model hoặc quy tắc lọc/safety system. EEOC mô tả phần mềm tuyển dụng tự động nhưng không công bố kiến trúc [1][2] |
| 5. Harm xảy ra là gì? | Ứng viên: đã xảy ra loại trừ theo cáo buộc của EEOC, dẫn đến mất cơ hội phỏng vấn và việc làm. iTutorGroup: đã giải quyết bằng 365.000 USD và gánh rủi ro pháp lý [1]. Nhân sự: nguy cơ tin rằng quy trình đã loại hợp lệ mà không xem xét lại |
| 6. Harm lens | Opportunity loss · Dignity loss · Financial loss |
| 7. Severity | Cao: mất cơ hội việc làm do phân loại theo tuổi; vụ việc đã dẫn đến thỏa thuận tài chính 365.000 USD [1] |
| 8. Scale | Chưa đủ dữ liệu để đánh giá |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Scale thiếu tổng số ứng viên bị ảnh hưởng. Probability thiếu tỷ lệ ứng viên bị loại sai trong tất cả hồ sơ. Frequency thiếu thời gian hoặc số lần hệ thống loại trong một khoảng. Severity dựa trên cáo buộc đã xảy ra, mất cơ hội việc làm và mức giải quyết tài chính [1][2] |
