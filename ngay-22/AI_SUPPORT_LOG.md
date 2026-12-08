# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-submission.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Gợi ý và hoàn thiện Industry Risk Snapshot | Đề xuất 4 nội dung đánh giá rủi ro cho ngành Y tế / chatbot sức khỏe theo khung của đề và NĐ 356/2025, QĐ 33/2026. | Chốt phạm vi ngành Y tế / health assistant và rà soát lại các nhóm bị ảnh hưởng, quy trình human review. | Đối chiếu từng dòng với [docs/03-industry-snapshot.md](../docs/03-industry-snapshot.md) và RUBRIC.md để đảm bảo đủ đánh giá + lý do. |
| Tìm case và viết Brief Case + Harm Map (Case 1 & Case 2) | Tìm kiếm case NEDA Tessa (2023) và nghiên cứu BMJ Open (2020), tóm tắt bảng Brief Case 7 mục và Harm Map 11 trường. | Chọn lọc 2 case cùng ngành Y tế, yêu cầu tách rõ bằng chứng và giả thuyết. | Kiểm tra trực tiếp URL nguồn (The Guardian, AI Incident Database, PubMed 33328258), đối chiếu từng con số (`500–1.000 calo/ngày`, `200 ca`, các tỷ lệ %) và giữ nguyên `Chưa đủ dữ liệu để đánh giá` ở các trường thiếu số liệu. |
| Tổng hợp Bảng của cả bàn (Mục 6) | Góp ý cấu trúc và hỗ trợ gom ý tưởng từ bài làm của các thành viên trong bàn thành bản nháp báo cáo cho Phần A, Phần B. | Thảo luận cùng bàn (Lê Tuấn Đạt, Đỗ Thanh Mai), rà soát nội dung và chốt kết luận chung cho 4 câu hỏi. | Tự đối chiếu lại đúng case 1 và Snapshot của từng thành viên (`Uber ATG Tempe 2018`, `Optum`, `Chatbot Tessa`), chỉnh lại diễn đạt và chạy `scripts/kiem_nop_bai.py` kiểm tra hình thức. |
