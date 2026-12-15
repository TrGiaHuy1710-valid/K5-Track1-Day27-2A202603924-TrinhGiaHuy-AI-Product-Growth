# Trạm 3 · Ngưỡng

**Sản phẩm:** ChấmNhanh · các số kinh tế dẫn từ Day24 `CS9_Workshop.xlsx`. Ngày kiểm tra nguồn: **15/12/2026**. Các mốc vận hành chưa có log thật được ghi là TỰ ĐO và sẽ thay sau khi có hai chu kỳ dữ liệu.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Tỷ lệ kích hoạt trung tâm | ≥70% | 50–69% | <50% | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 15/12/2026, dự kiến có mốc ngày 15/01/2027 | Kích hoạt là đèn sớm cho việc trung tâm có thật sự đưa ChấmNhanh vào lớp hay chỉ ký rồi bỏ. |
| L2 | Thời gian tới bài chấm đầu tiên | ≤7 ngày | 8–14 ngày | >14 ngày | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 15/12/2026, dự kiến có mốc ngày 15/01/2027 | Bài đầu tiên càng muộn thì càng khó hình thành thói quen và tăng rủi ro churn sớm. |
| O1 | Tỷ lệ giáo viên hoạt động hằng tuần | ≥70% | 50–69% | <50% | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 15/12/2026, dự kiến có mốc ngày 15/01/2027 | Giáo viên là người dùng trực tiếp; mức hoạt động thấp báo trước sản lượng và giữ chân trung tâm giảm. |
| O2 | Số bài chấm mỗi trung tâm hoạt động/tuần | ≥40 bài | 25–39 bài | <25 bài | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 15/12/2026, dự kiến có mốc ngày 15/01/2027 | Dưới 25 bài/tuần khó tạo giá trị đủ rõ cho gói tháng và khó thu phản hồi để cải thiện. |
| O3 | Tỷ lệ nhận bản nháp không cần sửa lớn | ≥85% | 75–84% | <75% | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 15/12/2026, dự kiến có mốc ngày 15/01/2027 | Dưới 75% khiến giáo viên phải làm lại nhiều, đi ngược lý do mua sản phẩm. |
| O4 | Chi phí AI mỗi bài chấm | ≤1.800đ | 1.801–2.200đ | >2.200đ | TỰ TÍNH: xem phép tính O4 | 2.200đ là trần chi phí để giữ biên tối thiểu 60% trên giá vượt 5.500đ/bài; xanh đặt thấp hơn để có đệm. |
| G1 | Tỷ lệ trung tâm còn hoạt động sau 30 ngày | ≥80% | 60–79% | <60% | TỰ ĐO: chưa có mốc, đo cohort từ 15/12/2026, dự kiến có mốc ngày 15/02/2027 | Giữ chân là kết quả trễ; dưới 60% cho thấy kích hoạt và giá trị chưa đủ bền. |
| G2 | Biên lợi nhuận gộp sau chia đối tác | ≥55,1% | 45,0–55,0% | <45,0% | TỰ TÍNH: xem phép tính G2 | Day24 ghi biên sau chia đối tác 55,1% là mức cơ sở; dưới 45% làm mất đệm cho hỗ trợ và sai số chi phí. |

## Phép tính TỰ TÍNH

### O4

- Giá bài vượt hạn mức từ Day24 = **5.500đ/bài**.
- Muốn biên gộp tối thiểu 60%: chi phí tối đa = `5.500 × (1 − 0,60) = 2.200đ/bài`.
- Chọn Xanh `≤1.800đ` để có đệm `2.200 − 1.800 = 400đ`; Vàng `1.801–2.200đ`; Đỏ `>2.200đ`.

### G2

- Day24 ghi biên gộp cơ sở trước/đồng thời với kịch bản chia đối tác là **68,9%**; biên sau chia đối tác trong bài định giá là **55,1%**.
- Chọn mốc xanh theo mức cơ sở đã có: `G2 xanh ≥ 55,1%`.
- Chọn mốc đỏ thấp hơn mức cơ sở 10,1 điểm phần trăm: `55,1% − 10,1% = 45,0%`; vì vậy `G2 đỏ <45,0%`, vùng còn lại là Vàng.
