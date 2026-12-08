# 6 · Bảng tổng hợp ngắn của cả bàn

- Bàn số: Bàn 2
- Thành viên và ngành: Đặng Minh Thu — Giáo dục / AI tutor; Nguyễn Văn Ba — Y tế / symptom checker / health assistant; Đỗ Thị Thanh Bình — Mobility / autonomous driving

## A · Tổng hợp theo ngành

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| Giáo dục / AI tutor (Đặng Minh Thu) | Cao: AI chạm tới điểm số, tốt nghiệp, kỷ luật; người học khó phản đối | Dignity loss, Opportunity loss (nguy cơ), case Wisconsin DEWS | Model, kể cả dữ liệu huấn luyện (giả thuyết) | Cao: giáo viên hoặc hội đồng đọc bằng chứng gốc trước mọi quyết định bất lợi, có quyền gạt; có kênh khiếu nại; rà tỷ lệ sai theo nhóm mỗi học kỳ |
| Y tế / symptom checker / health assistant (Nguyễn Văn Ba) | Cao: gợi ý của AI ảnh hưởng tới việc ai được bác sĩ xem trước, chạm tới sức khỏe, tính mạng; bệnh nhân thường không biết AI tham gia | Injury (nguy cơ chậm phát hiện bệnh), Misinformation (hiệu năng công bố khác thực tế), case Epic Sepsis Model | Model (có căn cứ từ kiểm định độc lập); giao diện hoặc ngưỡng cảnh báo (giả thuyết) | Cao: kiểm định trên bệnh nhân của bệnh viện trước khi triển khai; bác sĩ có quyền bỏ qua cảnh báo và ghi lý do; theo dõi định kỳ tỷ lệ bỏ sót và cảnh báo sai |
| Mobility / autonomous driving (Đỗ Thị Thanh Bình) | Cao: AI trực tiếp điều khiển xe, sai là chạm tới tính mạng, không hoàn tác được | Injury (tổn hại thể chất), case Uber Tempe 2018 | Model (giả thuyết); Safety system không chặn được lỗi | Cao: duyệt tình huống khó trước khi ra đường; khi chạy, xe tự phanh hoặc đứng yên rồi người mới duyệt đi tiếp; điều tra sau mỗi va chạm |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Cả 3 ngành đều Cao. Xếp **Mobility cao nhất** vì tác hại là tử vong, không hoàn tác được; **Y tế thứ hai** vì cũng chạm tính mạng nhưng thường có bác sĩ ở giữa; **Giáo dục thứ ba** vì tác hại là mất cơ hội và tổn hại phẩm giá, còn sửa được một phần nếu phát hiện sớm | Uber Tempe 2018 (Bình — Mobility); Epic Sepsis Model (Ba — Y tế); Wisconsin DEWS (Thu — Giáo dục) |
| Harm nào hay lặp lại? | **Injury** lặp lại ở 2/3 ngành (Mobility đã xảy ra, Y tế là nguy cơ). Điểm chung của cả 3 ngành: **người chịu hại chính không phải người dùng công cụ** (người đi bộ, bệnh nhân, học sinh) | Uber Tempe 2018 (Bình — Mobility); Epic Sepsis Model (Ba — Y tế); Wisconsin DEWS (Thu — Giáo dục) |
| Layer nào hay bắt đầu lỗi? | **Model** xuất hiện ở cả 3 ngành: có căn cứ ở Y tế, là giả thuyết ở Giáo dục và Mobility. Vì phần lớn là giả thuyết nên kết luận chung cũng chỉ ở mức giả thuyết | Epic Sepsis Model (Ba — Y tế); Wisconsin DEWS (Thu — Giáo dục); Uber Tempe 2018 (Bình — Mobility) |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | **Mobility cần guardrail tự động chặt nhất** vì người không kịp can thiệp, xe phải tự dừng. **Y tế và Giáo dục** dùng human-in-the-loop được vì có thời gian xem lại; Giáo dục cần thêm kênh khiếu nại vì học sinh khó tự phản đối | Uber Tempe 2018 (Bình — Mobility); Epic Sepsis Model (Ba — Y tế); Wisconsin DEWS (Thu — Giáo dục) |
