# 4 · Case study 2 — Anh: thuật toán chuẩn hóa điểm A level 2020 của Ofqual

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Ofqual (cơ quan quản lý thi cử của Anh) · mô hình thống kê chuẩn hóa điểm "Direct Centre Performance" (DCP) |
| 2. Thời gian, địa điểm / bối cảnh | England, mùa hè 2020: kỳ thi bị hủy vì COVID-19, giáo viên nộp điểm đánh giá (CAG) và thứ hạng học sinh; kết quả A level công bố 13/08/2020 [1] |
| 3. AI được dùng để làm gì | Dự đoán phân bố điểm của từng trường theo thành tích lịch sử môn đó và năng lực đầu vào của khóa 2020, rồi điều chỉnh điểm giáo viên nộp [1] |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Đã xảy ra: nhiều điểm A level bị hạ so với điểm giáo viên đánh giá; ngày 17/08/2020 Ofqual đảo quyết định, trao điểm theo đánh giá của giáo viên và xin lỗi [2] |
| 5. Số liệu có nguồn | • 274.567 học sinh, 718.276 lượt đăng ký A level [1, Bảng 2.1]<br>• So với CAG: hạ 1 bậc 35,6%; hạ 2 bậc 3,3%; hạ từ 3 bậc 0,2%; giữ nguyên 58,7%; nâng 1 bậc 2,2% [1, Bảng 9.8]. Tôi tự cộng: khoảng 39,1% lượt bị hạ<br>• Tỷ lệ đạt A trở lên so với 2019: trường tư (independent) tăng 4,7 điểm phần trăm, trường công comprehensive tăng 2,0, khối sixth form/FE/tertiary tăng 0,3 [1, Bảng 9.10]<br>• Nhóm dưới 15 học sinh (tính cả dữ liệu hiện tại và lịch sử) được đặt trọng số cao hơn vào điểm giáo viên [1] |
| 6. Nguồn | [1] "Awarding GCSE, AS, A level, advanced extension awards and extended project qualifications in summer 2020: interim report" · Ofqual (GOV.UK) · 13/08/2020 · https://assets.publishing.service.gov.uk/media/5f3571778fa8f5173f593d61/6656-1_Awarding_GCSE__AS__A_level__advanced_extension_awards_and_extended_project_qualifications_in_summer_2020_-_interim_report.pdf<br>[2] "Statement from Roger Taylor, Chair, Ofqual" · Ofqual (GOV.UK) · 17/08/2020 · https://www.gov.uk/government/news/statement-from-roger-taylor-chair-ofqual |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** cách mô hình hoạt động và các tỷ lệ ở mục 5 [1]; Ofqual nói cách làm này gây "real anguish and damaged public confidence" và đã đảo quyết định [2]. Phân tích bình đẳng của chính Ofqual không thấy bằng chứng quy trình tạo thiên lệch theo nhóm kinh tế xã hội hay đặc điểm được bảo vệ [1].<br>**Nhận định của tôi:** gắn điểm cá nhân với lịch sử của trường khiến học sinh giỏi ở trường thành tích thấp khó vượt trần; ngoại lệ cho nhóm nhỏ có lợi hơn cho nơi lớp ít người, đây có thể là một lý do trường tư tăng điểm A nhiều hơn (suy luận, bảng 9.10 không chứng minh nguyên nhân).<br>**Chưa có bằng chứng:** điểm giáo viên hay điểm thuật toán gần năng lực thật hơn (không có kỳ thi để đối chiếu, và Ofqual nhận định CAG nhìn chung lạc quan [1]); số học sinh mất suất đại học. Đây là mô hình thống kê, nguồn không nói dùng machine learning. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Mô hình ghi đè điểm giáo viên bằng điểm tính theo phân bố của trường, ngay trước khi kết quả A level (căn cứ xét tuyển đại học) được phát cho học sinh ngày 13/08/2020 [1] |
| 2. Stakeholder bị ảnh hưởng | Học sinh bị hạ điểm; phụ huynh, gia đình (không dùng hệ thống); giáo viên và nhà trường; đại học tuyển sinh; Ofqual |
| 3. Failure mode | **Thiên lệch (bias / fairness)** theo loại trường và cỡ lớp. Căn cứ: nhóm nhỏ được tin điểm giáo viên nhiều hơn, nhóm lớn bị chuẩn hóa chặt; mức tăng điểm A khác nhau giữa trường tư (4,7) và sixth form/FE/tertiary (0,3) [1]. Lưu ý: Ofqual kết luận không có bằng chứng thiên lệch theo nhóm kinh tế xã hội [1]. |
| 4. Layer bắt đầu lỗi | **Model** (thiết kế mô hình thống kê). Căn cứ: [1] công bố mô hình dự đoán theo thành tích lịch sử của trường và có quy tắc riêng cho nhóm nhỏ. Việc coi thiết kế này là nơi lỗi bắt đầu là giả thuyết của tôi. |
| 5. Harm xảy ra là gì? | **Học sinh:** đã xảy ra việc nhận điểm thấp hơn đánh giá của giáo viên [1] và chịu lo âu [2]; nguy cơ lỡ suất đại học hoặc học bổng.<br>**Phụ huynh, gia đình:** nguy cơ chịu chi phí và áp lực khi phải đổi kế hoạch học tập.<br>**Giáo viên, trường:** đánh giá chuyên môn bị ghi đè (đã xảy ra); nguy cơ tốn công khiếu nại [2].<br>**Đại học:** nguy cơ xáo trộn tuyển sinh khi điểm đổi hai lần.<br>**Ofqual:** đã mất niềm tin công chúng, phải đảo quyết định và xin lỗi [2]. |
| 6. Harm lens | Opportunity loss (suất đại học) · Dignity loss (điểm cá nhân bị định theo lịch sử của trường) |
| 7. Severity | **Cao.** Ofqual thừa nhận cách làm "has also caused real anguish and damaged public confidence" [2], và điểm A level là kết quả chính thức của người học [1]. Mức độ được giảm bớt vì quyết định bị đảo sau 4 ngày. |
| 8. Scale | Mô hình áp cho 718.276 lượt A level của 274.567 học sinh [1]; khoảng 39,1% lượt bị hạ điểm (tôi cộng từ Bảng 9.8) [1] |
| 9. Probability | Trong đợt này, xác suất một lượt A level nhận điểm thấp hơn CAG khoảng 39,1% (35,6 + 3,3 + 0,2) [1]. Đây không phải tỷ lệ chấm sai, vì không biết điểm thật. |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Scale và Probability lấy trực tiếp từ bảng số của Ofqual [1]. Severity dựa trên lời thừa nhận ở [2]. Frequency không chấm được vì đây là một đợt cấp điểm duy nhất trong hoàn cảnh hủy thi, không có chuỗi lần lặp để tính tần suất. |
