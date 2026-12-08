# 4 · Case study 2 — Đánh giá độ chính xác và an toàn của 8 ứng dụng kiểm tra triệu chứng số (BMJ Open, 2020)

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Nghiên cứu trên *BMJ Open* đánh giá 8 ứng dụng kiểm tra triệu chứng số: Ada, Babylon, Buoy, K Health, Mediktor, Symptomate, WebMD và Your.MD |
| 2. Thời gian, địa điểm / bối cảnh | Công bố tháng 12/2020 trên tạp chí y khoa *BMJ Open* (nghiên cứu đối chứng với bác sĩ đa khoa chăm sóc ban đầu — GPs) [1]. |
| 3. AI được dùng để làm gì | Tiếp nhận triệu chứng từ người dùng để gợi ý các khả năng bệnh lý (top 3 chẩn đoán) và đưa ra khuyến nghị mức độ khẩn cấp cần đi khám (triage) [1]. |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Nguy cơ được phân tích qua thử nghiệm: Nhiều ứng dụng có độ bao phủ thấp với một số nhóm bệnh nhân/tình huống và độ chính xác chẩn đoán top 3 thấp hơn đáng kể so với bác sĩ đa khoa, đồng thời một số ứng dụng có tỷ lệ tư vấn mức độ khẩn cấp an toàn thấp hơn chuẩn bác sĩ [1]. |
| 5. Số liệu có nguồn | Đánh giá trên `200` ca bệnh giả định (clinical vignettes) [1]. <br> Độ bao phủ (coverage): bác sĩ đa khoa (GPs) đạt `100%`, trong khi các ứng dụng dao động từ `51,5%` (Babylon) đến `99,0%` (Ada) [1]. <br> Độ chính xác chẩn đoán top 3: GPs đạt trung bình `82,1%` (±5,2%), cao nhất ở app là Ada `70,5%`, thấp nhất là Your.MD `23,5%` (Babylon `32,0%`) [1]. <br> Tỷ lệ tư vấn mức độ khẩn cấp an toàn (safe urgency advice): GPs đạt `97,0%` (±2,5%); các app như Symptomate (`97,8%`), Ada (`97,0%`), Babylon (`95,1%`) tiệm cận GPs, nhưng Buoy (`80,0%`) và K Health (`81,3%`) thấp hơn rõ rệt [1]. |
| 6. Nguồn | [1] How accurate are digital symptom assessment apps for suggesting conditions and urgency advice? A clinical vignettes comparison to GPs · BMJ Open / PubMed (PMID: 33328258) · 12/2020 · https://pubmed.ncbi.nlm.nih.gov/33328258/ |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** Trên 200 ca bệnh giả định, không ứng dụng nào vượt qua bác sĩ đa khoa về độ chính xác chẩn đoán top 3 (GPs 82,1% so với 23,5%–70,5% ở các app); mức độ an toàn triage và độ bao phủ chênh lệch lớn giữa các ứng dụng [1]. <br> **Nhận định của tôi:** Khi người bệnh tin vào kết quả chẩn đoán hoặc phân loại khẩn cấp từ ứng dụng có tỷ lệ an toàn thấp (như 80,0%–81,3%), nguy cơ trì hoãn cấp cứu hoặc xử trí sai là rất đáng kể. <br> **Chưa có bằng chứng:** Nghiên cứu dùng ca bệnh giả định (vignettes), nên chưa có số liệu trực tiếp về số ca biến chứng hay tử vong trên bệnh nhân thật ngoài đời thực; nguồn tóm tắt cũng không nêu chi tiết thuật toán cụ thể của từng app có dùng machine learning hoàn toàn hay kết hợp luật. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khoảnh khắc bệnh nhân nhập triệu chứng vào ứng dụng và nhận đề xuất bệnh lý hoặc mức độ khẩn cấp (có cần đi cấp cứu hay tự theo dõi tại nhà) trước khi quyết định có gặp bác sĩ hay không [1]. |
| 2. Stakeholder bị ảnh hưởng | Người bệnh sử dụng ứng dụng trực tiếp; người không dùng trực tiếp gồm người thân/người chăm sóc dựa vào kết quả của app để đưa bệnh nhân đi viện, và bác sĩ/cơ sở y tế tiếp nhận bệnh nhân chậm trễ hoặc quá tải do phân loại sai [1]. |
| 3. Failure mode | **Bịa thông tin / chẩn đoán sai (Hallucination / Misclassification)** và **Tin AI quá mức (Over reliance)**: các ứng dụng chỉ đạt 23,5%–70,5% chẩn đoán đúng top 3 và một số app chỉ đạt 80,0%–81,3% tư vấn khẩn cấp an toàn [1]; nếu giao diện trình bày tự tin, người dùng dễ coi đó là kết luận thay cho bác sĩ. |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu. Giả thuyết: **Model** (năng lực suy luận y khoa và độ bao phủ ca bệnh còn hạn chế khi chẩn đoán top 3 chỉ đạt 23,5%–70,5%) kết hợp **Safety system** (cơ chế triage an toàn chưa đồng đều giữa các app, có app xuống tới 80,0% [1]). |
| 5. Harm xảy ra là gì? | **Đã xảy ra (trong thử nghiệm):** Ghi nhận tỷ lệ gợi ý chẩn đoán sai và tư vấn mức độ khẩn cấp không an toàn trên bộ 200 ca giả định [1]. <br> **Nguy cơ (ngoài thực tế):** Bệnh nhân có thể chậm trễ cấp cứu, tự điều trị sai bệnh gây nặng thêm, hoặc ngược lại gây lo âu và quá tải khám chữa bệnh không cần thiết. |
| 6. Harm lens | Physical injury / health harm (tổn hại sức khỏe do chậm trễ hoặc xử trí sai), misinformation (thông tin y khoa thiếu chính xác). |
| 7. Severity | Chưa đủ dữ liệu để đánh giá |
| 8. Scale | Thử nghiệm đánh giá trên 200 ca bệnh giả định cho 8 ứng dụng phổ biến; chưa có số liệu quy mô người dùng thật bị ảnh hưởng ngoài thực tế [1]. |
| 9. Probability | Có số liệu trong phạm vi thử nghiệm [1]: xác suất chẩn đoán top 3 không khớp chuẩn dao động từ 29,5% (Ada) đến 76,5% (Your.MD), và xác suất tư vấn khẩn cấp không an toàn dao động từ 2,2% (Symptomate) đến 20,0% (Buoy) [1]. |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Severity và Frequency ghi chưa đủ dữ liệu vì đây là nghiên cứu thử nghiệm cắt ngang trên 200 ca bệnh giả định, không theo dõi hậu quả lâm sàng thật trên bệnh nhân hay tần suất sự cố theo thời gian [1]. Scale và Probability bám sát số lượng 200 ca và các tỷ lệ phần trăm cụ thể được công bố trong nguồn [1]. |
