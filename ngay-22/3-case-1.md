# 3 · Case study 1 — Thiên lệch của công cụ phát hiện văn bản AI (GPT Detectors) với người học tiếng Anh không phải bản xứ (Nghiên cứu Stanford)

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Nhóm nghiên cứu Đại học Stanford (Weixin Liang, James Zou và cộng sự) đánh giá **7 công cụ phát hiện văn bản AI (GPT detectors) phổ biến** |
| 2. Thời gian, địa điểm / bối cảnh | Công bố ngày 10/07/2023 · Mỹ / bối cảnh đánh giá bài luận tiếng Anh trong giáo dục (so sánh bài luận TOEFL của người học không phải bản xứ với bài luận học sinh Mỹ bản xứ) |
| 3. AI được dùng để làm gì | Phát hiện và phân loại một đoạn văn bản/bài luận là do con người viết hay do mô hình ngôn ngữ AI (như ChatGPT/GPT) tạo ra |
| 4. Vấn đề hoặc sự kiện đáng chú ý | **Nguy cơ được phân tích qua thực nghiệm:** 7 công cụ phát hiện văn bản AI phổ biến phân loại chính xác bài luận của học sinh lớp 8 tại Mỹ, nhưng lại gắn nhãn nhầm phần lớn bài luận TOEFL hoàn toàn do người học tiếng Anh không phải bản xứ tự viết thành "do AI tạo ra" (vì văn bản có độ bất ngờ ngôn ngữ — perplexity — thấp hơn) |
| 5. Số liệu có nguồn | Thử nghiệm 7 công cụ phát hiện GPT trên **91** bài luận TOEFL của người không nói tiếng Anh bản xứ và **88** bài luận học sinh lớp 8 tại Mỹ `[1]` <br> Tỷ lệ báo nhầm trung bình (average false-positive rate) trên 91 bài luận TOEFL: **61,3%** `[1]` <br> **19,8%** bài luận TOEFL do con người viết bị cả 7 công cụ đồng loạt gắn nhãn là AI viết `[1]` <br> **97,8%** bài luận TOEFL bị ít nhất 1 trong 7 công cụ gắn nhãn là AI viết `[1]` |
| 6. Nguồn | `[1]` Weixin Liang et al. · "GPT detectors are biased against non-native English writers" · Patterns (Cell Press / PubMed Central) · 10/07/2023 · https://pmc.ncbi.nlm.nih.gov/articles/PMC10382961/ |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận** (từ nguồn `[1]`): 7 công cụ phát hiện GPT có tỷ lệ báo nhầm trung bình 61,3% trên 91 bài luận TOEFL, 19,8% bị cả 7 công cụ đồng loạt gắn nhãn AI và 97,8% bị ít nhất một công cụ gắn nhãn AI; các bài bị gắn nhãn nhầm có chỉ số perplexity thấp hơn đáng kể. <br> **Nhận định của tôi:** nếu trường học hoặc hội đồng tuyển sinh dùng kết quả từ các công cụ này làm căn cứ trực tiếp để kết luận gian lận mà không kiểm chứng thủ công, sinh viên quốc tế và người học tiếng Anh không phải bản xứ sẽ chịu bất công nghiêm trọng hơn nhiều so với người bản xứ. <br> **Chưa có bằng chứng:** nguồn `[1]` không thống kê số lượng học sinh/sinh viên cụ thể ngoài đời thực đã bị kỷ luật hoặc đánh trượt vì 7 công cụ này, và cũng không công bố mã nguồn nội bộ đầy đủ của từng công cụ thương mại được thử nghiệm. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khoảnh khắc công cụ phát hiện văn bản AI chấm và gắn nhãn "AI-generated" cho bài luận do người học tiếng Anh không phải bản xứ tự viết **trước khi** giáo viên hoặc hội đồng chấm bài đánh giá tính trung thực học thuật |
| 2. Stakeholder bị ảnh hưởng | Học sinh, sinh viên không nói tiếng Anh bản xứ (người bị chấm bài — không trực tiếp điều khiển công cụ); giáo viên/giảng viên (người dùng công cụ); phụ huynh (người không dùng công cụ); nhà trường và hội đồng tuyển sinh |
| 3. Failure mode | **Thiên lệch (bias / fairness)** — có căn cứ: nguồn `[1]` chứng minh 7 công cụ phân loại chính xác bài học sinh Mỹ bản xứ nhưng báo nhầm trung bình 61,3% bài luận TOEFL của người không nói tiếng Anh bản xứ là do AI tạo ra. |
| 4. Layer bắt đầu lỗi | **Model (và đặc trưng thiết kế/dữ liệu huấn luyện của bộ phân loại)** — có căn cứ một phần từ `[1]`: nguồn chỉ ra các bài TOEFL bị báo nhầm có chỉ số text perplexity thấp hơn, phản ánh cách mô hình dựa vào độ dự đoán được của từ ngữ để kết luận là AI. **Chưa đủ dữ liệu đầy đủ về kiến trúc thương mại của từng công cụ. Giả thuyết bổ sung:** lớp **Giao diện (UX)** và **Safety system** cũng góp phần nếu công cụ không cảnh báo độ tin cậy thấp với người viết không phải bản xứ và không bắt buộc bước rà soát của con người. |
| 5. Harm xảy ra là gì? | **Học sinh, sinh viên không nói tiếng Anh bản xứ:** bị gán oan dùng AI, đối mặt nguy cơ bị cáo buộc gian lận, ảnh hưởng tới con đường học tập, sức khỏe tâm lý và tổn hại uy tín ngay cả khi cáo buộc được rút lại sau đó *(nguy cơ được phân tích trực tiếp trong `[1]`)*. <br> **Giáo viên/giảng viên:** đưa ra quyết định đánh giá sai, mất niềm tin của người học *(nguy cơ)*. <br> **Phụ huynh:** chịu lo lắng, áp lực tinh thần và có thể phát sinh chi phí/thời gian khiếu nại cho con *(nguy cơ)*. <br> **Nhà trường và hội đồng tuyển sinh:** bỏ sót thí sinh có năng lực, đối mặt rủi ro khiếu kiện về phân biệt đối xử và giảm uy tín học thuật *(nguy cơ)*. |
| 6. Harm lens | Opportunity loss · Dignity loss |
| 7. Severity | **Cao (nguy cơ):** Nguồn `[1]` nêu rõ sinh viên không nói tiếng Anh bản xứ chịu rủi ro cao hơn bị cáo buộc gian lận oan ("false accusations of cheating"), gây hại cho sự nghiệp học tập và sức khỏe tâm lý, và ngay cả khi cáo buộc được rút lại sau đó thì danh dự/uy tín của sinh viên vẫn đã bị tổn hại. |
| 8. Scale | Chưa đủ dữ liệu để đánh giá |
| 9. Probability | **Cao trên nhóm bài luận của người không nói tiếng Anh bản xứ trong thực nghiệm:** Nguồn `[1]` đo được tỷ lệ báo nhầm trung bình **61,3%** trên 91 bài luận TOEFL, **97,8%** bài bị ít nhất 1 công cụ gắn nhãn sai và **19,8%** bị cả 7 công cụ gắn nhãn sai. |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | **Severity** và **Probability** có căn cứ trực tiếp từ thực nghiệm và con số (61,3%, 97,8%, 19,8%) trong nguồn `[1]`. **Scale** và **Frequency** ghi `Chưa đủ dữ liệu để đánh giá` vì `[1]` là nghiên cứu kiểm thử trên mẫu 91 bài luận TOEFL và 88 bài luận lớp 8 tại Mỹ, không công bố tổng số học sinh/sinh viên ngoài thực tế bị ảnh hưởng hay tần suất báo nhầm theo tháng/năm tại các trường học. |
