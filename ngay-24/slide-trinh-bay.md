# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

Đề xuất **Thử nghiệm nhỏ 6 tháng với 10 trung tâm** qua đối tác phân phối, giá **3.900.000 đồng/tháng** gồm 600 bài, vượt hạn mức 5.500 đồng/bài, vì kịch bản cơ sở có NPV +3,5 tỷ nhưng kịch bản xấu hết tiền ở tháng 17.

- ChấmNhanh chấm 1 bài viết tiếng Anh 250–300 từ theo 4 tiêu chí kèm nhận xét, chi phí 1.619 đồng/bài, bán khoảng 7.800 đồng/bài.
- Trung tâm lớn trả khoảng 57% chi phí giáo viên chấm bài; sau khi chia 20% cho đối tác, biên vẫn còn 55%.
- Mở rộng khi: tỷ lệ rời bỏ ≤ 4,5%/tháng và doanh thu bình quân sau chia ≥ 5 triệu/trung tâm.


## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 1.619 đồng | Sheet 1, B24 |
| Biên lợi nhuận gộp | 68,9% | Sheet 4, C7 |
| LTV ÷ CAC | 11,4 | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 2,9 | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 1,9 | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 4,7 | Sheet 4, D12 |
| NPV 24 tháng | 3.513,1 triệu đồng | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | −3.233,8 triệu đồng | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | 17 | Sheet 5, D47 |

Tiền mặt thấp nhất trong 24 tháng (sheet 5, dòng 46): cơ sở còn 1.727,1 triệu đồng, kịch bản xấu xuống −584,4 triệu đồng. Vì vậy chỉ thử nghiệm nhỏ, chưa mở rộng.

## Slide 3 · Rủi ro

**Biến nguy hiểm nhất: doanh thu bình quân.** Giảm 20% thì NPV mất 2,9 tỷ. Trung tâm lớn mang về 55% doanh thu; họ bỏ đi thì NPV còn khoảng −58 triệu. Doanh thu dễ tụt vì trung tâm nghỉ hè, đóng cửa, hoặc đối tác đòi tăng tỷ lệ chia.

**Luật xử lý:** NẾU doanh thu bình quân sau chia dưới 4,5 triệu/trung tâm, TRONG 2 tháng liên tiếp trên ít nhất 10 trung tâm, THÌ dừng ký thêm trung tâm mới và phỏng vấn các trung tâm lớn để thiết kế lại gói. KHÔNG THÌ không giảm phí cố định và không nhận đòi tăng tỷ lệ chia của đối tác.

**Mức cảnh báo (nguy = mức hoà vốn, sheet 5 dòng 72–77):**

| Chỉ số | Đáng lo | Nguy |
|---|---|---|
| Doanh thu bình quân sau chia / trung tâm | dưới 4,5 triệu | dưới 3,95 triệu |
| Tỷ lệ chia cho đối tác | trên 30% | trên 39,3% |
| Chi phí có một khách | trên 12 triệu | trên 16,5 triệu |

**Thử thêm (nâng cao, tính trên bản sao của file):**

| Trường hợp | Biên sau chia | NPV cơ sở | Kịch bản xấu hết tiền |
|---|---|---|---|
| Gốc | 55,1% | 3.513 triệu | tháng 17 |
| Gửi theo lô, giá token giảm 50% | 61,0% | 4.586 triệu | tháng 22 |
| Đối tác đòi chia 30% | 45,1% (đáng lo) | 1.697 triệu | tháng 15 |
| Cả hai | 51,0% | 2.770 triệu | tháng 17 |

Gửi theo lô nên làm ngay vì trung tâm chấp nhận nhận kết quả trong 24 giờ. Nếu đối tác đòi tăng tỷ lệ chia, chỉ nhượng khi đã chuyển sang gửi theo lô và không vượt 30%.


## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->
