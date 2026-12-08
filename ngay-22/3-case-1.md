# 3 · Case study 1 — Wisconsin: thuật toán cảnh báo bỏ học DEWS gắn nhãn "nguy cơ cao"

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Wisconsin Department of Public Instruction (DPI) · Dropout Early Warning System (DEWS), một tập hợp thuật toán machine learning |
| 2. Thời gian, địa điểm / bối cảnh | Bang Wisconsin (Mỹ), thí điểm từ 2012; The Markup công bố điều tra ngày 27/04/2023. Trường nhận dự đoán cho học sinh lớp 6–9, kèm màu xanh, vàng, đỏ cạnh tên từng em [1][2] |
| 3. AI được dùng để làm gì | Dự đoán khả năng tốt nghiệp đúng hạn từ điểm thi, chuyên cần, kỷ luật, diện hỗ trợ bữa trưa, chủng tộc…; dưới ngưỡng 78,5 (gồm biên sai số) thì gắn nhãn "high risk" [1][2] |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Đã xảy ra: phần lớn dự đoán "không tốt nghiệp đúng hạn" là báo động giả; phân tích nội bộ năm 2021 của DPI cho thấy báo động giả cao hơn rõ rệt với học sinh da đen và gốc Tây Ban Nha [1][2] |
| 5. Số liệu có nguồn | • 74% học sinh bị dự đoán không tốt nghiệp đúng hạn thực tế vẫn tốt nghiệp đúng hạn, theo kiểm thử tháng 3/2021 của DPI [1]<br>• Tỷ lệ báo động giả của học sinh da đen cao hơn học sinh da trắng 42 điểm phần trăm [2]<br>• Học sinh gốc Tây Ban Nha cao hơn học sinh da trắng 18 điểm phần trăm [2]<br>• Hơn 32.000 học sinh, bằng 15% học sinh lớp 6–9 toàn bang, bị gắn "high risk" trong năm học 2020–21 [1]<br>• Dự đoán được đưa ra 2 lần mỗi năm học [1] |
| 6. Nguồn | [1] "False Alarm: How Wisconsin Uses Race and Income to Label Students 'High Risk'" · The Markup (đồng đăng với Chalkbeat) · 27/04/2023, cập nhật 11/05/2023 · https://themarkup.org/machine-learning/2023/04/27/false-alarm-how-wisconsin-uses-race-and-income-to-label-students-high-risk<br>[2] "Takeaways from Our Investigation into Wisconsin's Racially Inequitable Dropout Algorithm" · The Markup · 27/04/2023 · https://themarkup.org/the-breakdown/2023/04/27/takeaways-from-our-investigation-into-wisconsins-racially-inequitable-dropout-algorithm |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** DEWS dùng chủng tộc làm một đầu vào; các tỷ lệ ở mục 5; nhiều cán bộ trường nói được tập huấn rất ít hoặc không được tập huấn [1]. Một nghiên cứu của nhóm UC Berkeley (được [1] dẫn) không tìm thấy bằng chứng dự đoán DEWS làm thay đổi khả năng tốt nghiệp đúng hạn.<br>**Nhận định của tôi:** một hệ thống sai phần lớn khi báo "nguy cơ" mà không cải thiện được kết quả thì người bị gắn nhãn chịu rủi ro nhưng không nhận lại lợi ích rõ ràng; nhãn đỏ cạnh tên dễ khiến giáo viên đặt kỳ vọng thấp ngay từ đầu.<br>**Chưa có bằng chứng:** học sinh cụ thể nào bị xếp lớp, kỷ luật hay đối xử khác chỉ vì nhãn DEWS; tỷ lệ báo động giả gốc của từng nhóm (slide của DPI chỉ nêu mức chênh) [2]; tình trạng sử dụng DEWS sau bài điều tra. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Đầu năm học, cán bộ trường mở danh sách và thấy nhãn đỏ "high risk" cạnh tên một học sinh mới, trước khi gặp hoặc tìm hiểu em đó [1] |
| 2. Stakeholder bị ảnh hưởng | Học sinh bị gắn nhãn (nhất là học sinh da đen, gốc Tây Ban Nha); học sinh cần giúp nhưng không bị gắn nhãn; phụ huynh, gia đình (không dùng sản phẩm); giáo viên và cán bộ trường; DPI |
| 3. Failure mode | **Thiên lệch (bias / fairness).** Căn cứ: báo động giả cao hơn 42 điểm phần trăm với học sinh da đen và 18 điểm phần trăm với học sinh gốc Tây Ban Nha so với học sinh da trắng [2] |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu để khẳng định. Giả thuyết: **Model** (kể cả dữ liệu huấn luyện), vì nguồn mô tả mô hình học từ dữ liệu lịch sử và dùng chủng tộc, diện hỗ trợ bữa trưa làm đầu vào [2]. Giả thuyết phụ: **Giao diện (UX)**, vì nhãn màu đỏ hiện cạnh tên trong khi người đọc ít được tập huấn cách diễn giải [1][2] |
| 5. Harm xảy ra là gì? | **Học sinh bị gắn nhãn:** đã xảy ra việc bị gắn nhãn sai ở tỷ lệ cao [1]; tổn hại tới động lực và phẩm giá (một cựu học sinh nói cảm giác như người ta đã biết trước mình sẽ thất bại [1]; mức độ phổ biến chưa đo được).<br>**Học sinh cần giúp nhưng không bị gắn nhãn:** nguy cơ bị bỏ sót khi trường dồn nguồn lực theo điểm DEWS.<br>**Phụ huynh, gia đình:** nguy cơ bị tiếp cận, đánh giá dựa trên nhãn mà không biết nhãn từ đâu ra.<br>**Giáo viên, cán bộ:** nguy cơ định kiến sớm và phân bổ sai thời gian, nguồn lực [1].<br>**DPI:** đã bị báo chí công khai chỉ ra chênh lệch; nguy cơ pháp lý và mất niềm tin. |
| 6. Harm lens | Dignity loss (bị gắn nhãn theo đặc điểm không kiểm soát được) · Opportunity loss (nguy cơ) |
| 7. Severity | **Trung bình.** Nguồn [1] nêu nhãn có thể làm lệch cách giáo viên nhìn học sinh và phân bổ sai nguồn lực, và có học sinh mô tả cảm giác "destined to fail". Không xếp Cao vì [1] dẫn nghiên cứu không thấy bằng chứng dự đoán làm thay đổi tỷ lệ tốt nghiệp đúng hạn. |
| 8. Scale | Hơn 32.000 học sinh (15% học sinh lớp 6–9 toàn bang) bị gắn "high risk" trong năm học 2020–21 [1]. Đây là số bị gắn nhãn, không phải số bị gắn sai. |
| 9. Probability | Khi DEWS báo một học sinh sẽ không tốt nghiệp đúng hạn, 74% trường hợp là sai, theo kiểm thử 2021 của DPI [1] |
| 10. Frequency | Dự đoán chạy 2 lần mỗi năm học, từ 2012 [1], nên sai lệch lặp lại theo chu kỳ. Số báo động giả của từng đợt: chưa được công bố. |
| 11. Vì sao? | Probability và Scale có số trực tiếp từ DPI qua [1]; Frequency dựa trên lịch chạy mô tả ở [1]. Severity là đánh giá của tôi dựa trên hậu quả được [1] mô tả; còn thiếu dữ liệu theo dõi xem học sinh bị gắn nhãn sai có bị đối xử khác hay không. |
