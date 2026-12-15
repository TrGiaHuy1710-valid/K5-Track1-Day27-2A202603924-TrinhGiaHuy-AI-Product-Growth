# Trạm 5 · Operating Dashboard

**Trạng thái số:** Các giá trị có nhãn **Giả định tháng 1** là số luyện tập vì Bài D không có Khối 2. Không dùng chúng như kết quả khách hàng thật.

- Sản phẩm: **ChấmNhanh**
- Loại: **B2B2C**
- Cập nhật: **15/12/2026**
- ĐÈN BẬT TRƯỚC: **L1 · Tỷ lệ kích hoạt trung tâm · hiện 60% (giả định tháng 1) · VÀNG**

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Tỷ lệ kích hoạt trung tâm | Giả định tháng 1: 6/10 = 60% | ≥70% / 50–69% / <50% | TỰ ĐO · kế hoạch đo từ 15/12/2026 | G1 · 30 ngày | VÀNG |
| BÁO SỚM | L2 | Thời gian tới bài chấm đầu tiên | Giả định tháng 1: 10 ngày trung vị | ≤7 ngày / 8–14 ngày / >14 ngày | TỰ ĐO · kế hoạch đo từ 15/12/2026 | G1 · 30 ngày | VÀNG |
| BÁO SỚM | O1 | Tỷ lệ giáo viên hoạt động hằng tuần | Giả định tháng 1: 65% | ≥70% / 50–69% / <50% | TỰ ĐO · kế hoạch đo từ 15/12/2026 | O2 · 1–2 tuần | VÀNG |
| VẬN HÀNH | O2 | Số bài chấm mỗi trung tâm hoạt động/tuần | Giả định tháng 1: 42 bài | ≥40 / 25–39 / <25 bài | TỰ ĐO · kế hoạch đo từ 15/12/2026 | G1 · 30 ngày | XANH |
| VẬN HÀNH | O3 | Tỷ lệ nhận bản nháp không cần sửa lớn | Giả định tháng 1: 82% | ≥85% / 75–84% / <75% | TỰ ĐO · QA mẫu 50 bài từ 15/12/2026 | G1 · 30 ngày | VÀNG |
| VẬN HÀNH | O4 | Chi phí AI mỗi bài chấm | Day24: 1.619đ/bài | ≤1.800 / 1.801–2.200 / >2.200đ | TỰ TÍNH · phép tính O4 | G2 · 1 tháng | XANH |
| KẾT QUẢ | G1 | Tỷ lệ trung tâm còn hoạt động sau 30 ngày | XÁM · chưa có cohort đủ 30 ngày | ≥80% / 60–79% / <60% | TỰ ĐO · cohort đầu có số 15/02/2027 | — | XÁM |
| KẾT QUẢ | G2 | Biên lợi nhuận gộp sau chia đối tác | Day24: 55,1% cơ sở | ≥55,1% / 45,0–55,0% / <45,0% | TỰ TÍNH · phép tính G2 | — | XANH |

## 5 luật (⏹ = luật ngừng)

1. **Luật 1 — L1:** NẾU kích hoạt `<50%` TRONG 2 tuần và ≥5 trung tâm THÌ sửa onboarding và gọi lại trung tâm chưa gửi bài KHÔNG THÌ không tăng quảng cáo/ký thêm trung tâm.
2. **Luật 2 — L2 ⏹:** NẾU thời gian tới bài đầu tiên `>14 ngày` TRONG 2 cohort và mỗi cohort ≥5 trung tâm THÌ tạm dừng mở rộng, onboarding 1:1 và đo lại sau 14 ngày KHÔNG THÌ không coi hợp đồng đã ký là activation.
3. **Luật 3 — O3 ⏹:** NẾU tỷ lệ nhận nháp không sửa lớn `<75%` TRONG 2 tuần và QA ≥50 bài THÌ dừng gửi nhận xét AI tự động, chuyển 100% giáo viên duyệt và sửa prompt KHÔNG THÌ không bỏ bước giáo viên kiểm tra.
4. **Luật 4 — O4:** NẾU chi phí AI `>2.200đ/bài` TRONG 2 chu kỳ và mẫu ≥500 bài THÌ giới hạn độ dài, chuyển model rẻ hơn và rà gọi lại KHÔNG THÌ không tăng giá hoặc cắt kiểm tra để che chi phí.
5. **Luật 5 — G2 ⏹:** NẾU biên sau chia đối tác `<45,0%` TRONG 2 tháng và đã đối chiếu cùng mẫu số THÌ dừng mở rộng kênh, chạy lại gói giá và giữ pilot đạt biên KHÔNG THÌ không ký thêm chiết khấu.

- GUARDRAIL: Khi đẩy O2 lên, O3 không được dưới 75% và O4 không được trên 2.200đ/bài; vi phạm thì không tính là tăng trưởng.
- LUẬT CHẠY ĐẦU TIÊN: **Luật 1**, vì L1 đang giả định 60% (VÀNG), thấp hơn XANH 70%; nếu xuống dưới 50% trong 2 tuần thì sửa onboarding và cấm tăng quảng cáo.

## Cổng 90 ngày

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L1 · kích hoạt trung tâm | ≥70% trên ≥10 trung tâm pilot | CRM + log bài chấm đầu tiên, cohort có ngày ký và ngày dùng | FIX: sửa onboarding trong 14 ngày, chưa ký thêm trung tâm |
| Ngày 60 | O3 · nhận nháp không sửa lớn | ≥85% trên ≥100 bài QA | QA sheet có mẫu bài, nhãn sửa và người rà | PIVOT: thu hẹp sang giáo viên duyệt 100%, sửa prompt/tiêu chí trước khi tăng volume |
| Ngày 90 | G1 · giữ trung tâm 30 ngày | ≥80% trên ≥10 trung tâm cohort | Báo cáo cohort từ CRM và log sử dụng | KILL: dừng mở rộng kênh và không đầu tư thêm acquisition cho đến khi xác định nguyên nhân |

- KILL CRITERIA: **Nếu đến 15/03/2027 G1 <60% trên ít nhất 10 trung tâm hoặc G2 <45,0% trong 2 tháng liên tiếp, KILL việc mở rộng ChấmNhanh và không tăng CAC.**

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| G1 · trung tâm còn hoạt động sau 30 ngày | CRM có ngày ký, ngày dùng và log gửi bài theo cohort | 15/02/2027, sau cohort đầu đủ 30 ngày |
| L1, L2, O1, O2, O3 · chỉ số adoption/vận hành thật | Log onboarding, timestamp job, tài khoản giáo viên và QA nhãn sửa; tối thiểu 2 chu kỳ | 15/01/2027 |
