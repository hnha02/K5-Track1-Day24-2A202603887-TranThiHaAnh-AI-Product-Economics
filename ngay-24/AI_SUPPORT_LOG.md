# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm, và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| NV0–NV3 · nhập số Đề 2 | Claude Code (Opus 5.5) nhập số của Đề 2 ChấmNhanh vào sheet 1, 2, cột Cơ sở sheet 3, ghi nguồn "Đề bài 2"; viết nháp B7, B8 sheet 2 | Cùng nhóm chọn Đề 2; cho AI nhập số; đọc lại lý do B7, B8 | Chạy `tom_tat.py` so số với nhóm; `kiem_nop_bai.py` báo sheet 1–3 đủ nguồn, B18, B19, B21, B22 đều "Đạt" |
| README, sheet 0 | AI điền mục 1 README theo thông tin tôi đưa; ghi "Chưa" ở B5:B10 | Cung cấp họ tên, mã học viên, lớp; xác nhận nhóm chưa có đầu vào nào từ buổi trước | `kiem_nop_bai.py` báo README đủ 5 dòng, sheet 0 đủ Có/Chưa |
| Phần A · ba báo cáo | AI soạn câu hỏi trắc nghiệm kèm đáp án cho Bài 1–3, rồi điền số C21:E31, C37:C51, C57:C70, lý do G7:G17 và nháp câu C75:C77 | Làm trắc nghiệm, đối chiếu đáp án với từng giao dịch, đồng ý cho AI điền | Mọi ô tự kiểm cột G báo "Đạt", G33 "đã ghi theo kỳ", G71 "ba báo cáo đã khớp"; tự đọc lại G7:G17 và C75:C77 |
| NV4 · sheet 7 | AI soạn trắc nghiệm cho 5 câu quyết định và câu mẫu từ số trong file, rồi điền A15–A27 | Chọn quyết định Thử nghiệm nhỏ; đọc lại 5 câu | `kiem_nop_bai.py`: đủ 5 câu, câu 4 đủ NẾU – TRONG – THÌ – KHÔNG THÌ. Bản đầu ~341 chữ; nhờ AI rút còn ~228 chữ, đọc lại sau khi rút |
| NV5 · 3 slide | AI viết 3 slide từ số trong file Excel và sheet 7 | Đọc lại, tập nói dưới 3 phút | `kiem_nop_bai.py`: Slide 1 có quyết định và giá; Slide 2 khớp file 9/9 dòng |
| Nâng cao Đề 2 | AI chạy thử trên bản sao file: (a) gửi theo lô giảm 50% giá token, (b) đối tác chia 30%, (a+b); thêm bảng kết quả vào Slide 3 | Chọn thêm kết quả vào Slide 3 | File nộp không bị sửa; số lấy từ Excel tính lại trên bản sao (B24 sheet 1, B32 sheet 2, dòng 44 và 47 sheet 5) |
