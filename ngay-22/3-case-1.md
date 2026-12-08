# 3 · Case study 1 — Chatbot Tessa của National Eating Disorders Association (NEDA)

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | National Eating Disorders Association (NEDA) / Chatbot Tessa |
| 2. Thời gian, địa điểm / bối cảnh | Tháng 5/2023 tại Hoa Kỳ, khi NEDA đóng cửa đường dây nóng do nhân viên và tình nguyện viên vận hành để chuyển sang dùng chatbot tự động Tessa hỗ trợ người gặp vấn đề về rối loạn ăn uống [1][2]. |
| 3. AI được dùng để làm gì | Trò chuyện tự động trên nền tảng trực tuyến của NEDA nhằm cung cấp hỗ trợ, thông tin phòng ngừa và hướng dẫn liên quan đến hình ảnh cơ thể và rối loạn ăn uống [1][2]. |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Đã xảy ra: Ngay sau khi triển khai, người dùng và nhà hoạt động (như Sharon Maxwell) phát hiện Tessa đưa ra các lời khuyên giảm cân và ăn kiêng gây hại cho người mắc rối loạn ăn uống, dẫn đến việc NEDA phải tạm ngừng và gỡ bỏ chatbot vào ngày 31/05/2023 [1][2]. |
| 5. Số liệu có nguồn | Khuyến nghị mức thâm hụt calo `500 đến 1.000 calo/ngày` kèm cân nặng hàng tuần và đo lường cơ thể trong phản hồi của chatbot dành cho người tìm hỗ trợ rối loạn ăn uống [1][2]. |
| 6. Nguồn | [1] US eating disorder helpline takes down AI chatbot over harmful advice · The Guardian · 31/05/2023 · https://www.theguardian.com/technology/2023/may/31/eating-disorder-hotline-union-ai-chatbot-harm <br> [2] Report 3103 & 3129 (Tessa / NEDA incident) · AI Incident Database · truy cập 08/12/2026 · https://incidentdatabase.ai/reports/3103/ |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** NEDA đã triển khai chatbot Tessa khi chuyển đổi từ đường dây nóng có nhân viên sang tự động hóa; chatbot đã đưa ra lời khuyên thâm hụt 500–1.000 calo/ngày, cân hàng tuần và bị gỡ bỏ ngày 31/05/2023 sau phản ánh của người dùng [1][2]. <br> **Nhận định của tôi:** Việc cắt bỏ đội ngũ con người và không có lớp kiểm duyệt an toàn đủ chặt cho bối cảnh rối loạn ăn uống làm tăng mạnh nguy cơ lời khuyên gây hại đến trực tiếp nhóm dễ tổn thương. <br> **Chưa có bằng chứng:** Nguồn công khai chưa công bố tổng số người dùng đã nhận lời khuyên sai, tỷ lệ lỗi trên tổng lượt hội thoại, hay chi tiết kiến trúc mô hình/quy tắc bên trong Tessa. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khoảnh khắc người đang gặp rối loạn ăn uống tìm sự hỗ trợ tâm lý/dinh dưỡng và chatbot Tessa tự động trả lời bằng hướng dẫn cắt giảm calo và theo dõi cân nặng mà không có nhân viên chuyên môn kiểm duyệt trước [1][2]. |
| 2. Stakeholder bị ảnh hưởng | Người dùng trực tiếp (người mắc hoặc có nguy cơ rối loạn ăn uống tìm đến NEDA); người không dùng trực tiếp gồm người thân/gia đình người bệnh, cộng đồng bệnh nhân mất kênh hỗ trợ con người, và nhân viên/tình nguyện viên đường dây nóng bị thay thế [1]. |
| 3. Failure mode | **Lời khuyên gây hại (Harmful advice)** và **Không chuyển người (Escalation failure)**: nguồn [1][2] cho thấy Tessa khuyên người dùng thâm hụt 500–1.000 calo/ngày, cân hàng tuần và đo cơ thể — những chỉ dẫn trái ngược với phục hồi rối loạn ăn uống — trong khi không chuyển người dùng tới chuyên viên con người [1]. |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu. Giả thuyết: **Safety system** và **System message và grounding**, vì nguồn [1] dẫn phản hồi của NEDA cho rằng hệ thống đã cung cấp thông tin "gây hại và không liên quan đến chương trình", cho thấy thiếu bộ lọc chặn nội dung giảm cân/calo và thiếu ranh giới từ chối trong bối cảnh rối loạn ăn uống. |
| 5. Harm xảy ra là gì? | **Đã xảy ra:** Người dùng nhận phải nội dung kích thích hành vi rối loạn ăn uống (được chia sẻ công khai); NEDA phải đóng bot và mất niềm tin từ cộng đồng và nhân viên đường dây nóng [1]. <br> **Nguy cơ:** Các chuyên gia và nhà hoạt động cảnh báo lời khuyên thâm hụt calo kiểu này có thể làm bệnh nặng thêm hoặc đe dọa tính mạng người bệnh nếu họ làm theo [1]. |
| 6. Harm lens | Physical injury / health harm (tổn hại sức khỏe thể chất và tâm lý), misinformation (thông tin sai lệch y khoa). |
| 7. Severity | Cao / Nghiêm trọng — nguồn [1] ghi nhận lời khuyên thâm hụt 500–1.000 calo/ngày cho người rối loạn ăn uống bị đánh giá là có thể gây hại nghiêm trọng đến tính mạng, buộc NEDA phải gỡ bỏ hệ thống khẩn cấp [1]. |
| 8. Scale | Chưa đủ dữ liệu để đánh giá |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Severity chấm ở mức Cao/Nghiêm trọng dựa trên mô tả hậu quả tiềm ẩn và việc NEDA phải ngừng hoạt động khẩn cấp trong nguồn [1]. Scale, Probability và Frequency ghi chưa đủ dữ liệu vì nguồn [1][2] không công bố tổng số lượt người dùng tương tác với Tessa, tỷ lệ câu trả lời lỗi hay tần suất sự cố theo thời gian trước khi bị gỡ bỏ. |
